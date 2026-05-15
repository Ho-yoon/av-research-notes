# ROS2 Architecture for Autonomous Driving

## Why ROS2 (not ROS1)

| Feature | ROS1 | ROS2 |
|---------|------|------|
| DDS middleware | Custom (roscore) | DDS (Fast-DDS, CycloneDDS) |
| Real-time | Poor | Possible with RTOS |
| Security | None | SROS2 |
| QoS control | Limited | Full DDS QoS |
| Windows support | No | Yes |

## Node Communication Patterns

```
Publisher/Subscriber (async):
  lidar_node → /sensing/lidar → perception_node

Client/Server (sync, short-lived):
  planner → /reset_scenario (srv) → scenario_manager

Action (async, long-running, with feedback):
  navigation_client → /navigate_to_pose → navigation_server
                                            ↑ feedback: distance_remaining
```

## DDS QoS Profiles

Relevant to sensor topics:

```yaml
sensor_data:
  reliability: BEST_EFFORT   # can drop packets, low latency
  durability: VOLATILE        # don't buffer for late subscribers
  history: KEEP_LAST(10)

control_command:
  reliability: RELIABLE       # guaranteed delivery
  durability: VOLATILE
  history: KEEP_LAST(1)       # only latest command matters
```

## TF2 Frame Tree

```
map (fixed world frame)
 └── odom (drift-free over short term)
      └── base_link (robot body)
           ├── lidar_link
           ├── camera_link
           └── imu_link
```

Key invariant: never publish a transform that goes *against* the tree direction.
All transforms: parent → child only.

## rosbag2 Usage

```bash
# Record
ros2 bag record /sensing/lidar /localization/odom /planning/path

# Replay
ros2 bag play my_bag/ --rate 0.5

# Info
ros2 bag info my_bag/

# Convert
ros2 bag convert -i my_bag/ -o converted/ -f mcap
```

## Experiment: QoS Mismatch Debugging

**Problem**: /sensing/lidar subscriber receives no messages.
**Diagnosis**: `ros2 topic info --verbose /sensing/lidar` showed QoS incompatibility.
  - Publisher: BEST_EFFORT
  - Subscriber: RELIABLE
  - RELIABLE subscriber cannot receive BEST_EFFORT publisher.
**Fix**: Changed subscriber to BEST_EFFORT for sensor topics.

Implementation: `ros2-autonomous-driving-stack/src/av_bringup/config/qos.yaml`
