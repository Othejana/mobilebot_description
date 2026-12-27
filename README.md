# Differential Drive Mobile Robot

ROS 2 differential-drive robot with Gazebo simulation, RViz visualization, keyboard control and odometry.

## Requirements

- Ubuntu 22.04 (or WSL2)
- ROS 2 Humble
- Ignition Gazebo Fortress

Install the required ROS packages if needed:

```bash
sudo apt install ros-humble-xacro ros-humble-robot-state-publisher \
  ros-humble-joint-state-publisher-gui ros-humble-rviz2 \
  ros-humble-ros-gz-sim ros-humble-ros-gz-bridge \
  ros-humble-teleop-twist-keyboard
```

## 1. Clone and build

```bash
source /opt/ros/humble/setup.bash
mkdir -p ~/workshop_24_ws/src
cd ~/workshop_24_ws/src
git clone https://github.com/Othejana/mobilebot_description.git
cd ~/workshop_24_ws
colcon build --packages-select mobilebot_description
source install/setup.bash
```

If the package is already in your workspace, skip the clone command.

## 2. Launch the simulation

```bash
ros2 launch mobilebot_description bringup.launch.xml
```

Gazebo and RViz will open. Ensure RViz uses `odom` as its Fixed Frame.

## 3. Control the robot

Open a new terminal:

```bash
source /opt/ros/humble/setup.bash
source ~/workshop_24_ws/install/setup.bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard
```

| Key | Action |
| --- | --- |
| i | Forward |
| , | Reverse |
| j | Turn left |
| l | Turn right |
| k | Stop |

Keep the keyboard-control terminal focused. Press Ctrl+C to exit.

Stop the simulation before launching the RViz-only view:

```bash
ros2 launch mobilebot_description display.launch.xml
```
