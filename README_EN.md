[中文](README.md) | [English](README_EN.md)

# Gazebo Differential-Drive Robot Simulation

A differential-drive robot simulation built with **ROS 2 Humble** and **Gazebo Sim Fortress**, supporting keyboard teleoperation, SLAM mapping, AMCL localization, and autonomous navigation with Nav2.

## Demo

[Watch the demonstration on Bilibili](https://www.bilibili.com/video/BV1kLMy6JEPc/?vd_source=10acb7bb4ea6ccbe0d60d3fa561b9ab2)

## Requirements

- Ubuntu 22.04
- ROS 2 Humble
- Gazebo Sim Fortress
- Nav2
- slam_toolbox

## Installation

```bash
git clone https://github.com/5683925/Gazebo.git
cd Gazebo
colcon build
source install/setup.bash
```

## Usage

Run the following commands in separate terminals:

```bash
# Launch Gazebo
ros2 launch my_robot_gazebo gazebo_sim.launch.py

# Keyboard teleoperation
ros2 run teleop_twist_keyboard teleop_twist_keyboard

# Start SLAM mapping
ros2 launch my_robot_gazebo slam.launch.py

# Save the map
ros2 run nav2_map_server map_saver_cli -f src/my_robot_gazebo/maps/my_map

# Launch autonomous navigation
ros2 launch my_robot_gazebo navigation.launch.py

# Open RViz
rviz2 -d $(ros2 pkg prefix nav2_bringup)/share/nav2_bringup/rviz/nav2_default_view.rviz
```

## Notes

- For rendering issues in a virtual machine, run:

  ```bash
  export LIBGL_ALWAYS_SOFTWARE=1
  ```

- After launching navigation, set the robot's initial pose using **2D Pose Estimate** in RViz, then select a destination with **Nav2 Goal**. This step is required after each restart.
- Mapping artifacts caused by spurious obstacle points were reduced by adjusting the wheel heights and adding friction parameters to the caster wheel.

## Roadmap

- Add camera sensors and image-topic bridging
- Support multi-robot simulation with namespace isolation
- Create custom warehouse and corridor environments
- Deploy the system on a real robot using a Raspberry Pi 5, RPLIDAR A1, and a differential-drive chassis

The long-term goal is to validate the navigation stack in real-world environments and establish a complete **Sim-to-Real** workflow.
