# AV Research Notes

Personal research notes, paper summaries, and experiment logs for autonomous driving development.

> This repository is a living document — not polished for production.
> It links back to implementation repositories where relevant.

## Structure

```
fundamentals/       Core platform knowledge (Linux, ROS2, Docker, Git, C++)
papers/             Paper reviews organized by topic
experiments/        Personal experiment notes with actual results
references/         Dataset and tool references
```

## Implementations (linked repositories)

| Topic | Notes | Implementation |
|-------|-------|----------------|
| ROS2 architecture | `fundamentals/ros2-architecture.md` | `ros2-autonomous-driving-stack` |
| EKF localization | `experiments/tf2-debugging.md` | `localization-sensor-fusion-lab` |
| Planning & control | `papers/planning/frenet-planning.md` | `planning-control-lab` |
| CAN interface | `fundamentals/embedded-can.md` | `vehicle-interface-embedded-can` |
| CARLA simulation | `papers/simulation/carla.md` | `simulation-validation-scenario-lab` |
| EMMA / world model | `papers/end-to-end/emma.md` | `world-model-end-to-end-driving-lab` |

## What makes these notes valuable

```
Good:
  ✓ Concept explanation linked to code
  ✓ Direct experiment results (numbers)
  ✓ Failure cases with root cause
  ✓ References cited

Bad:
  ✗ Lecture copy-paste
  ✗ day1.md / day2.md format
  ✗ Definitions without examples
  ✗ No code or experiment
```
