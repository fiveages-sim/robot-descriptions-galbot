# Galbot S1 Description

This package contains the description files for Galbot S1 humanoid. Source assets are tracked with [Galbot S1 Description](https://github.com/GalaxyGeneralRobotics/galbot_s1_description). Default end effector is GE103-in.

WBC uses `config/ocs2/mobile_base_tcp.info` (17 DOF, Pinocchio order body | head×2 | left×7 | right×7) with a virtual omni base. Default mode is `HM_DUAL_RELATIVE_MOBILE_BASE`. Steer and drive joints stay fixed (`enable_wheel_joints:=false`).

![Galbot S1](../.images/galbot_s1.png)

## 1. Build

```bash
cd ~/ros2_ws
colcon build --packages-up-to galbot_s1_description --symlink-install
```

## 2. Visualize

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch robot_common_launch manipulator.launch.py robot:=galbot_s1
```

| Argument | Description |
|----------|-------------|
| `collider:=convex_decomposition` | Decomposed collision meshes (default) |
| `collider:=simple` | Simple collision |
| `enable_wheel_joints:=true` | Unlock chassis steer/drive joints |

### Component

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch robot_common_launch component.launch.py robot:=galbot_s1 type:=chassis
```

| `type` | Description |
|--------|-------------|
| `chassis` | Omni chassis |
| `body` | Lift column + torso / head |
| `arm` | Dual arms |
| `left_gripper` / `right_gripper` | GE103-in |

## 3. Control

* Full-body WBC

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch ocs2_arm_controller full_body.launch.py robot:=galbot_s1
```

* Full-body WBC + Isaac

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch ocs2_arm_controller full_body.launch.py robot:=galbot_s1 hardware:=isaac
```

* Official OCS2 mobile manipulator

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch robot_common_launch manipulator_ocs2.launch.py robot_name:=galbot_s1
```

## 4. Isaac Navigation

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch robot_common_launch navigation_isaac_gt.launch.py robot:=galbot_s1 map:=german_poc nav2_profile:=map_only
```
