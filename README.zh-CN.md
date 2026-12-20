# 柔性物体操作评测

[English](README.md) · [运行官方演示](#运行官方演示) · [实验设计](#实验设计) · [评测指标](#评测指标)

**如果 Franka Panda 能成功抬起一块布料，加密布料网格后，同一套策略还能夹稳它吗？** 本项目基于 Isaac Lab 和 Newton，研究接触摩擦、网格分辨率和初始位置对操作成功率及计算成本的影响。

> **当前进度 · 评测方案草案。** 仓库已提供实验设计和 Isaac Lab 官方演示的运行说明。自动化评测程序、训练好的策略和实验结果尚未发布。

## 任务

一块 20 × 20 cm 的布料搭在两个支撑块上。机械臂接近布料隆起处，闭合夹爪，抬升布料并保持一秒。评测追踪**布料本身的高度**，避免把夹爪空抓后上升的情况计为成功。

项目以 [`Isaac-Lift-Cloth-Franka`](https://github.com/isaac-sim/IsaacLab/blob/19dd25953fe35d63c8a98fab34f2acef639cb3b9/source/isaaclab_tasks/isaaclab_tasks/core/lift/config/franka_soft/franka_cloth_env_cfg.py) 为基础。`newton_mjwarp_vbd_proxy` 预设使用 MJWarp 模拟机械臂和支撑块，使用 Newton VBD 模拟布料，并通过代理耦合两个求解器。第一版计划使用脚本状态机，通过逆运动学控制末端位姿，并控制夹爪开合。

## 运行官方演示

先确认设备满足 [系统要求](https://github.com/isaac-sim/IsaacLab/blob/19dd25953fe35d63c8a98fab34f2acef639cb3b9/docs/source/isaaclab/installation.rst)，并安装 [uv](https://docs.astral.sh/uv/getting-started/installation/)。在本仓库以外的目录中执行以下命令，获取设计评测方案时查阅的 Isaac Lab 源码版本。

```bash
git clone https://github.com/isaac-sim/IsaacLab.git
cd IsaacLab
git checkout --detach 19dd25953fe35d63c8a98fab34f2acef639cb3b9
uv run isaaclab list_envs --keyword Isaac-Lift-Cloth-Franka --show_presets
uv run python scripts/environments/state_machine/lift_franka_soft.py --task Isaac-Lift-Cloth-Franka --num_envs 1 --num_steps 300 --viz newton physics=newton_mjwarp_vbd_proxy
```

切换版本后，第一条 `uv` 命令应列出布料任务及可用预设，第二条会打开 Newton 可视化窗口，执行一次脚本演示。无界面运行时可去掉 `--viz newton`。[官方脚本](https://github.com/isaac-sim/IsaacLab/blob/19dd25953fe35d63c8a98fab34f2acef639cb3b9/scripts/environments/state_machine/lift_franka_soft.py) 默认操作柔性梁，请保留指定布料任务的 `--task` 参数。演示会在抬升后松开夹爪，后续评测将在松开前加入定时保持与评分。以上命令已对照源码核查，尚未在本机运行仿真。

## 实验设计

**首轮计划用 7 组条件、每组 30 个配对随机种子，共执行 210 次试验。** 三个变量共用一个基准组，每次只改变一个变量。除当前研究的变量外，控制策略、目标位置、布料尺寸、材料密度、控制频率和求解器设置均保持一致。

| 变量 | 基准值 | 两个扰动值 | 需要控制或记录的细节 |
| --- | ---: | ---: | --- |
| Newton 软接触摩擦 `soft_contact_mu` | 10 | 5、15 | 该参数作用于整个场景，也可能改变布料与支撑块的接触。 |
| 布料网格细化参数 `edge_refinement` | 8 | 4、16 | 记录实际顶点数和三角形数，确认三档网格确有差异。 |
| 初始 X 方向偏移 | 0 mm | −30、+30 mm | 让布料和两个支撑块一起相对机器人平移。 |

选用 `100` 至 `129` 共 30 个种子。每个种子分别在 −20 至 +20 mm 范围内均匀采样 Y 方向偏移，在 10 至 30 mm 范围内均匀采样支撑块间隙。保存这两个值，在七组条件中逐一复用。抬升目标固定在机器人坐标系的 `(0.40, 0.00, 0.35) m`。控制器调试和阈值校验使用另外的种子。

## 评测指标

每次试验最长 10 秒，按仿真时间计。以机械臂接近前、布料静置后的高度为基准。计算布料平均高度时，按各三角形在未变形时的面积对其重心高度加权，便于跨网格比较。

| 指标 | 拟定判据 |
| --- | --- |
| 抓取成功 | 闭爪后，布料同时接触两指，平均高度上升至少 20 mm，两项条件连续满足 0.2 秒。 |
| 抬升成功 | 抓取成功后，布料平均高度相对基准上升至少 100 mm。 |
| **保持成功** | 主指标。从首次达到抬升阈值起，高度增量保持在至少 100 mm且持续接触两指，连续满足 1.0 秒。 |
| 滑移估计 | 在保持开始时在布料上选取离两指中点最近的点，跟踪同一点在夹爪坐标系中的位移，以 mm 计。仅统计完整保持阶段，掉落另计。 |
| 完成时间 | 从开始接近到成功保持结束的仿真秒数。 |
| 仿真吞吐量 | 关闭渲染、固定并行环境数并完成预热后，所有环境每秒实际完成的控制步数总和。 |

每组成功率的分母固定为 30，超时和数值异常也计入失败。报告成功次数、95% Wilson 置信区间，以及相对基准组的配对成功率变化（百分点）。仅在部分试验上计算的指标需列出样本数。为便于复现失败案例，每次保存种子、实际生效的配置、软件版本、GPU 型号、夹爪轨迹、布料高度和失败原因。

## 开发路线

- [ ] 复现官方演示，保存一条完整的抓取、抬升和保持轨迹。
- [ ] 用空抓、抬升不足、中途掉落和保持成功四类案例测试评分逻辑。
- [ ] 完成首轮配对试验，发布逐次记录、失败案例和成功率与吞吐量的对比曲线。
- [ ] 基于 PyTorch 和 PPO 比较常规训练与域随机化训练的策略在未见条件下的表现，并将实验变量扩展到材料刚度和求解器子步数。

[Isaac Lab 柔性物体文档](https://github.com/isaac-sim/IsaacLab/blob/19dd25953fe35d63c8a98fab34f2acef639cb3b9/docs/source/concepts/deformables.rst) · [VBD 求解器调参指南](https://github.com/isaac-sim/IsaacLab/blob/19dd25953fe35d63c8a98fab34f2acef639cb3b9/docs/source/how-to/solver_tuning_vbd.rst) · [Newton](https://github.com/newton-physics/newton)
