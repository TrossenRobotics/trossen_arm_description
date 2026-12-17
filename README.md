# Trossen Arm Description

URDF descriptions for Trossen Robots.

## Setup

The package must live in a colcon workspace.

```bash
mkdir -p ~/ros2_ws/src
cd ~/ros2_ws/src
git clone https://github.com/TrossenRobotics/trossen_arm_description.git

source /opt/ros/humble/setup.bash
cd ~/ros2_ws
colcon build --symlink-install
source install/setup.bash
```

## Visualize

```bash
ros2 launch trossen_arm_description display.launch.py robot_model:=wxpro
```

`robot_model` is one of `wxai`, `wxpro`, `wxcore`, `wxheavy`, `glide_left`, `glide_right`, `mobile_ai`, `stationary_ai`, `workbench`, `rivet`.

To generate urdf description from xacro description

```bash
cd ~/ros2_ws/src/trossen_arm_description
xacro urdf/wxpro.urdf.xacro -o urdf/generated/wxpro.urdf
```
