# Galbot G1 (Golf) Description

This package contains the description files for Galbot G1 (Golf) humanoid. Source assets are tracked with [Galbot Golf Description](https://github.com/GalaxyGeneralRobotics/galbot_one_golf_description). Default end effector is the Galbot gripper (`type:=galbot_gripper`).

WBC uses `config/ocs2/mobile_base_tcp.info` (21 DOF, Pinocchio order body×5 | head×2 | left×7 | right×7) with a virtual omni base. Default mode is body vertical on a mobile base with head gaze (`HM_DUAL_RELATIVE_MOBILE_BASE`, `HEAD_GAZE`). Wheel joints stay fixed (`enable_wheel_joints:=false`).

![Galbot Golf](../.images/galbot_golf.png)

## 1. Build

```bash
cd ~/ros2_ws
colcon build --packages-up-to galbot_golf_description --symlink-install
```

## 2. Visualize

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch robot_common_launch manipulator.launch.py robot:=galbot_golf
```

| Argument | Description |
|----------|-------------|
| `type:=galbot_gripper` | Galbot gripper on both arms (default) |
| `type:=hitbot` / `suction_cup` / `none` | Same end effector on both arms |
| `left_type:=` / `right_type:=` | Mixed end effectors, for example `left_type:=hitbot right_type:=suction_cup` |
| `collider:=simple` | Simple collision (default) |
| `enable_wheel_joints:=true` | Unlock chassis wheel joints |

### Component

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch robot_common_launch component.launch.py robot:=galbot_golf type:=body
```

| `type` | Description |
|--------|-------------|
| `body` | Torso |
| `head` | Head |

## 3. Control

* Full-body WBC

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch ocs2_arm_controller full_body.launch.py robot:=galbot_golf
```

* Full-body WBC + Isaac

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch ocs2_arm_controller full_body.launch.py robot:=galbot_golf hardware:=isaac
```

* Official OCS2 mobile manipulator

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch robot_common_launch manipulator_ocs2.launch.py robot_name:=galbot_golf
```

End-effector arguments from the visualize table apply to these launches as well.

## 4. Isaac Navigation

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch robot_common_launch navigation_isaac_gt.launch.py robot:=galbot_golf map:=warehouse_multiple_shelfs nav2_profile:=map_only
```
