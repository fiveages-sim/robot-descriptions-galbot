# Galbot One Description

This package contains the description files for Galbot One humanoid. The origin models could be found at [RoboHanger_code](https://github.com/chen01yx/RoboHanger_code). Default end effector is Hitbot (`type:=hitbot`).

WBC uses `config/ocs2/mobile_base_tcp.info` (20 DOF, Pinocchio order body×4 | left×7 | right×7 | head×2) with a virtual omni base. Default mode is body vertical on a mobile base with head gaze (`HM_DUAL_RELATIVE_MOBILE_BASE`, `HEAD_GAZE`). Wheel joints stay fixed (`enable_wheel_joints:=false`).

![Galbot One](../.images/galbot_one.png)

## 1. Build

```bash
cd ~/ros2_ws
colcon build --packages-up-to galbot_one_description --symlink-install
```

## 2. Visualize

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch robot_common_launch manipulator.launch.py robot:=galbot_one
```

| Argument | Description |
|----------|-------------|
| `type:=hitbot` | Hitbot gripper on both arms (default) |
| `type:=galbot_gripper` / `suction_cup` / `none` | Same end effector on both arms |
| `left_type:=` / `right_type:=` | Mixed end effectors, for example `left_type:=hitbot right_type:=suction_cup` |
| `collider:=simple` | Simple collision (default) |
| `enable_wheel_joints:=true` | Unlock chassis wheel joints |

### Component

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch robot_common_launch component.launch.py robot:=galbot_one type:=chassis
```

| `type` | Description |
|--------|-------------|
| `base` | Chassis + body |
| `chassis` | Omni chassis |
| `wheel` | Single wheel |
| `body` | Torso and head |
| `arm` | Dual arms |

## 3. Control

* Full-body WBC

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch ocs2_arm_controller full_body.launch.py robot:=galbot_one
```

* Full-body WBC + Isaac

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch ocs2_arm_controller full_body.launch.py robot:=galbot_one hardware:=isaac
```

* Official OCS2 mobile manipulator

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch robot_common_launch manipulator_ocs2.launch.py robot_name:=galbot_one
```

End-effector arguments from the visualize table apply to these launches as well.

## 4. Isaac Navigation

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch robot_common_launch navigation_isaac_gt.launch.py robot:=galbot_one map:=warehouse_multiple_shelfs nav2_profile:=map_only
```
