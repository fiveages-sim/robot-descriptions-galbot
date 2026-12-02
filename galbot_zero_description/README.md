# Galbot Zero Description

This package contains the description files for Galbot Zero humanoid. Source assets are tracked with [RoboHanger_code](https://github.com/chen01yx/RoboHanger_code). Default end effector is the gripper (`type:=gripper`).

WBC uses `config/ocs2/mobile_base_tcp.info` (17 DOF, Pinocchio order body_lift | left×7 | right×7 | head×2) with a differential chassis (`vx`, `omega`). Default mode is body vertical on a mobile base with head gaze (`HM_DUAL_RELATIVE_MOBILE_BASE`, `HEAD_GAZE`). Head tracking uses `head_pitch_link`; gaze uses `head_camera_optical_frame`. Drive wheels and casters stay fixed (`enable_wheel_joints:=false`).

![Galbot Zero](../.images/galbot_zero.png)

## 1. Build

```bash
cd ~/ros2_ws
colcon build --packages-up-to galbot_zero_description --symlink-install
```

## 2. Visualize

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch robot_common_launch manipulator.launch.py robot:=galbot_zero
```

| Argument | Description |
|----------|-------------|
| `type:=gripper` | Gripper on both arms (default) |
| `type:=none` | Arms only, no end effector |
| `enable_wheel_joints:=true` | Unlock drive wheels and casters |

### Component

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch robot_common_launch component.launch.py robot:=galbot_zero type:=chassis
```

| `type` | Description |
|--------|-------------|
| `chassis` | Differential chassis |
| `body` | Lift column and head |

## 3. Control

* Split-body

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch ocs2_arm_controller split_body.launch.py robot:=galbot_zero
```

* Full-body WBC

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch ocs2_arm_controller full_body.launch.py robot:=galbot_zero
```

* Full-body WBC + Isaac

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch ocs2_arm_controller full_body.launch.py robot:=galbot_zero hardware:=isaac
```

## 4. Isaac Navigation

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch robot_common_launch navigation_isaac_gt.launch.py robot:=galbot_zero map:=warehouse_multiple_shelfs nav2_profile:=map_only
```
