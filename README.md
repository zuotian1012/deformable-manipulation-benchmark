# Deformable Manipulation Benchmark

[简体中文](README.zh-CN.md) · [Upstream demo](#run-the-upstream-demo) · [Experiment design](#experiment-design) · [Metrics](#metrics)

**If a Franka Panda can lift a piece of cloth, can it still hold on when we refine the cloth mesh?** This project studies how contact friction, mesh resolution and initial placement affect the success and cost of a cloth lift in Isaac Lab with Newton.

> **Status · Protocol draft.** This repository contains the study design and instructions for trying the Isaac Lab demo. The benchmark runner, trained policies and experimental results are pending.

## Task

A 20 × 20 cm cloth rests across two supports. The robot approaches the raised fold, closes its fingers, lifts the cloth and holds it for one second. A successful trial requires the **cloth itself** to rise and stay elevated. Tracking the wrist alone would count empty grasps.

The starting point is [`Isaac-Lift-Cloth-Franka`](https://github.com/isaac-sim/IsaacLab/blob/19dd25953fe35d63c8a98fab34f2acef639cb3b9/source/isaaclab_tasks/isaaclab_tasks/core/lift/config/franka_soft/franka_cloth_env_cfg.py). The `newton_mjwarp_vbd_proxy` preset couples MJWarp for the robot and supports with Newton's VBD solver for the cloth. The first controller will use scripted inverse kinematics and gripper commands.

## Run the upstream demo

Check the [system requirements](https://github.com/isaac-sim/IsaacLab/blob/19dd25953fe35d63c8a98fab34f2acef639cb3b9/docs/source/isaaclab/installation.rst) and install [uv](https://docs.astral.sh/uv/getting-started/installation/). From a directory outside this repository, clone the Isaac Lab revision used to design the protocol.

```bash
git clone https://github.com/isaac-sim/IsaacLab.git
cd IsaacLab
git checkout --detach 19dd25953fe35d63c8a98fab34f2acef639cb3b9
uv run isaaclab list_envs --keyword Isaac-Lift-Cloth-Franka --show_presets
uv run python scripts/environments/state_machine/lift_franka_soft.py --task Isaac-Lift-Cloth-Franka --num_envs 1 --num_steps 300 --viz newton physics=newton_mjwarp_vbd_proxy
```

The first command after checkout should list the cloth task and its presets. The second opens the Newton viewer for one scripted trial. Omit `--viz newton` for a headless run. The [upstream script](https://github.com/isaac-sim/IsaacLab/blob/19dd25953fe35d63c8a98fab34f2acef639cb3b9/scripts/environments/state_machine/lift_franka_soft.py) defaults to a soft beam, so keep the cloth task argument. It releases the object after lifting. The benchmark will add a timed hold and scoring before release. These commands were checked against source only.

## Experiment design

**Pilot plan · 7 conditions × 30 paired seeds = 210 episodes.** Run one shared baseline, then change one factor at a time. Keep the controller, target, cloth dimensions, material density, control rate and solver settings fixed except for the factor under test.

| Factor | Baseline | Two variants | Interpretation |
| --- | ---: | ---: | --- |
| Newton soft-contact friction (`soft_contact_mu`) | 10 | 5, 15 | This scene-level setting can also affect contact with the supports. |
| Cloth mesh (`edge_refinement`) | 8 | 4, 16 | Record the actual vertex and triangle counts, then verify that the meshes differ. |
| Initial X offset | 0 mm | −30, +30 mm | Translate the cloth and both supports together relative to the robot. |

For each seed from `100` through `129`, sample a Y offset uniformly from −20 to +20 mm and a support gap uniformly from 10–30 mm. Save the sampled values and replay the same pair in all seven conditions. Fix the lift target in the robot frame at `(0.40, 0.00, 0.35) m`. Reserve separate seeds for tuning the controller and checking the proposed thresholds.

## Metrics

Use simulation time and a 10 s episode limit. Measure height relative to the cloth's settled, pre-approach position. Weight each triangle centroid by its rest area to make the height metric comparable across meshes.

| Measure | Proposed definition |
| --- | --- |
| Grasp success | After closing, the cloth touches both fingers and its mean height stays at least 20 mm above baseline for 0.2 s. |
| Lift success | After a grasp, the cloth's area-weighted mean height rises by at least 100 mm. |
| **Hold success** | The primary outcome. From the first lift, maintain at least 100 mm of height gain and bilateral contact for 1.0 s. |
| Slip proxy | Track the same material point nearest the finger midpoint at hold onset. Report its displacement in the gripper frame over a completed hold, in mm. Report drops separately. |
| Completion time | Time from approach onset to the end of a successful hold, in simulated seconds. |
| Throughput | Aggregate environment control steps per wall-clock second after warm-up, with rendering off and a fixed environment count. |

Report each success rate over all 30 scheduled trials per condition, including timeouts and numerical failures. Show counts, 95% Wilson intervals and the paired change from baseline in percentage points. Report sample counts with conditional metrics. Save each seed, resolved configuration, software revisions, GPU, gripper trajectory, cloth heights and failure reason so a failed trial can be replayed.

## Roadmap

- [ ] Reproduce the upstream demo and save a single grasp–lift–hold trace.
- [ ] Test the scorer on empty grasps, partial lifts, drops and successful holds.
- [ ] Run the paired pilot and publish per-trial data, failure cases and success versus throughput curves.
- [ ] Compare PyTorch PPO policies trained with and without domain randomization on held-out conditions. Extend the sweeps to stiffness and solver substeps.

[Isaac Lab deformables](https://github.com/isaac-sim/IsaacLab/blob/19dd25953fe35d63c8a98fab34f2acef639cb3b9/docs/source/concepts/deformables.rst) · [VBD tuning](https://github.com/isaac-sim/IsaacLab/blob/19dd25953fe35d63c8a98fab34f2acef639cb3b9/docs/source/how-to/solver_tuning_vbd.rst) · [Newton](https://github.com/newton-physics/newton)
