# Mobilebot — ROS 2 Humble / Ignition Gazebo Fortress

Corrected package for the differential-drive robot with a passive swivelling front caster. The original chassis, wheel dimensions, masses, joint axes, macros and passive caster geometry have been retained.

## Replace the previous package safely

1. Stop the existing Gazebo / RViz and keyboard teleoperation launches with Ctrl+C.
2. Download the corrected ZIP to Windows. In File Explorer, copy the ZIP to `C:\Users\Public`. It is available in WSL as `/mnt/c/Users/Public/mobilebot_description_corrected.zip`.
3. In a fresh Ubuntu (WSL) terminal:

```bash
source /opt/ros/humble/setup.bash
cd ~/workshop_24_ws
backup="$HOME/mobilebot_description_backup_$(date +%Y%m%d_%H%M%S)"
mv src/mobilebot_description "$backup"
unzip /mnt/c/Users/Public/mobilebot_description_corrected.zip -d src
rm -rf build/mobilebot_description install/mobilebot_description
colcon build --packages-select mobilebot_description
source install/setup.bash
ros2 pkg prefix mobilebot_description
```

The old source package, including any accidentally nested build directories, remains in the backup outside the workspace. Only the generated build and install directories for this package are cleared. Do not delete the other packages in the workspace.

If you need the prerequisites:

```bash
sudo apt install ros-humble-xacro ros-humble-robot-state-publisher \
  ros-humble-joint-state-publisher-gui ros-humble-rviz2 \
  ros-humble-ros-gz-sim ros-humble-ros-gz-bridge \
  ros-humble-teleop-twist-keyboard liburdfdom-tools
```

## Verify the installed description before starting

```bash
pkg=$(ros2 pkg prefix mobilebot_description)/share/mobilebot_description
xacro "$pkg/urdf/mobilebot.urdf.xacro" > /tmp/mobilebot.urdf
check_urdf /tmp/mobilebot.urdf
ign sdf -p /tmp/mobilebot.urdf > /tmp/mobilebot.sdf
grep -E '<plugin ' /tmp/mobilebot.sdf
```

Check that the converted SDF contains DiffDrive, JointStatePublisher and OdometryPublisher. This is important: seeing all three systems in the Xacro or URDF is not enough to confirm that they reach Gazebo through the URDF-to-SDF converter. The joint-state and odometry plugins explicitly use the Fortress (Gazebo 6) library filenames.

## Launch and control

In terminal 1:

```bash
ros2 launch mobilebot_description bringup.launch.xml
```

This starts Gazebo, spawns the robot, starts the bridge and opens RViz with its fixed frame set to `odom`. It does not start the manual joint-state GUI, because Gazebo is the source of joint states.

In terminal 2:

```bash
source /opt/ros/humble/setup.bash
source ~/workshop_24_ws/install/setup.bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard --ros-args -p speed:=0.2 -p turn:=1.0
```

Use i forward, comma reverse, j/l turn, k stop. Keep the terminal focused and stop the robot before exiting.

For visual inspection alone, run `ros2 launch mobilebot_description display.launch.xml` instead. It uses the separate RViz configuration with `base_link` as fixed frame and starts the joint slider GUI. Do not launch both setups together.

## Verification

In a third terminal, after sourcing the same workspace:

```bash
ign topic -l
ros2 node list
ros2 topic list
timeout 8s ros2 topic echo /joint_states --once
timeout 8s ros2 topic echo /odom --once
ros2 run tf2_ros tf2_echo odom base_link --ros-args -p use_sim_time:=true
```

Expected Gazebo topics include /joint_states, /odom, /odom_tf, /wheel_odom, /wheel_odom_tf and /world/empty/clock. The Gazebo /cmd_vel endpoint is a subscriber; it might not be listed until a publisher connects.

Expected ROS topics include /clock, /cmd_vel, /joint_states, /odom, /tf and /robot_description. The joint-state message should contain both driven wheel joints, the caster swivel and the caster rolling joint. The odometry message should have frame_id odom and child_frame_id base_link. The TF echo should provide a changing pose as the robot drives. Stop each continuous command with Ctrl+C. Brief initial RViz TF warnings while Gazebo and the bridge start are normal; persistent warnings are not.

### Bridge mapping

| ROS topic | Gazebo topic | Direction |
|---|---|---|
| /cmd_vel | /cmd_vel | ROS to Gazebo |
| /clock | /world/empty/clock | Gazebo to ROS |
| /joint_states | /joint_states | Gazebo to ROS |
| /odom | /odom | Gazebo to ROS |
| /tf | /odom_tf | Gazebo to ROS |

DiffDrive's wheel-based odometry is kept on separate Gazebo topics so it cannot conflict with the dedicated pose-based OdometryPublisher. The latter provides the planar odometry and TF used by RViz.

## If joint states or odometry are still missing

- If the converted SDF does not include all three systems, send the output of the SDF plugin check above.
- If the SDF has all systems but a Gazebo topic is missing, inspect the launch terminal for failed plugin loads and check the installed libraries:

```bash
find /usr/lib -name '*joint-state-publisher-system*.so*' -o \
  -name '*odometry-publisher-system*.so*'
```

- If Gazebo topics exist but ROS topics do not, inspect the bridge node and configuration:

```bash
ros2 node list
ros2 param get /mobilebot_bridge config_file
ros2 topic info /joint_states -v
ros2 topic info /odom -v
```

Send the launch errors and the command outputs; that distinguishes a plugin-load failure from a bridge failure or a stale overlay.

## What changed

- Separate Gazebo extensions for each system; explicit Fortress library names for the joint-state and odometry systems; explicit list of all four published joints.
- Preserved your valid five-channel YAML bridge configuration, and named the bridge node for diagnostics.
- RViz now has a single RobotModel with transient-local robot-description QoS, an odom fixed frame and odometry arrows. Collision visualization is disabled. A separate base_link configuration preserves the independent display launch.
- Added runtime dependency declarations and enabled verbose Gazebo startup logs.

## Validation limits

The provided package was inspected and its XML/YAML, naming, frame chain, plugin configuration and dimensional consistency were checked locally. ROS 2 / Gazebo Fortress are not installed in the checking environment, so the actual Xacro processor, SDF conversion, plugin loading, ROS bridge transport and physics simulation still need to be tested on your WSL installation. The previous package already contained all three plugins; the exact runtime cause of the missing joint-state topics is not established by its files alone.
