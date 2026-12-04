# Unit 0 Rover — ROS 2 Jazzy Visualization & Keyboard Control

A ROS 2 Jazzy project for visualizing and testing the Unit 0 rover model using **URDF, RViz2, TF2, JointState, odometry, and keyboard input**.

This project is designed as a lightweight robotics development prototype. It does **not** require Gazebo: the robot can be visualized and its programmed kinematic motion can be inspected directly in RViz2.

> **Project status:** RViz visualization and scripted kinematic control prototype — not a physics simulation.

---

## Contents

- [Project Overview](#project-overview)
- [Robot Model](#robot-model)
- [What Works Without Gazebo](#what-works-without-gazebo)
- [Keyboard Controls](#keyboard-controls)
- [Software Requirements](#software-requirements)
- [Workspace Setup](#workspace-setup)
- [Running the Project](#running-the-project)
- [ROS 2 Topics and Frames](#ros-2-topics-and-frames)
- [What This Project Does Not Simulate](#what-this-project-does-not-simulate)
- [Recommended Next Development Steps](#recommended-next-development-steps)
- [Project Structure](#project-structure)

---

## Project Overview

The project contains two main components:

1. **`unit_0.urdf`** — describes the rover's links, visual geometry, collision geometry, materials, wheel joints, and articulated flipper joints.
2. **`unit0_key_rviz_sim.py`** — provides keyboard commands, updates a simple kinematic motion model, and publishes joint states, odometry, TF, and a path for RViz2.

The Python controller uses a 20 Hz update period (`dt = 0.05 s`). It updates the rover's planar position and heading from commanded linear and angular velocities. Flipper targets are approached gradually at a configured angular speed.

## Robot Model

The URDF describes a rover with:

- A box-shaped main chassis and top plate.
- A vertical mast.
- Four visualized 775 motor representations.
- Four main wheels.
- Four articulated flipper arms.
- Four flipper-end wheels.
- Revolute flipper joints and continuous wheel joints.
- Right-side flipper joints linked to their corresponding left-side joints using URDF mimic relationships.

The dimensions and geometry are defined in metres in the URDF. They are a model representation and should be checked against the final CAD design before being treated as manufacturing dimensions.

## What Works Without Gazebo

RViz2 is a 3D visualization tool, not a physics engine. Even without Gazebo, this project can provide useful development and testing capabilities.

| Capability | What you can do |
|---|---|
| Robot visualization | Inspect the rover's URDF geometry and overall arrangement in 3D. |
| TF2 visualization | Inspect the `odom` to `base_footprint` transform published by the controller. |
| Joint-state testing | Send wheel and flipper positions through `/joint_states` and visualize articulated parts. |
| Keyboard control | Test the programmed forward, reverse, turning, flipper-target, and emergency-stop commands. |
| Kinematic motion | Observe the rover's calculated planar position and heading as commands are applied. |
| Odometry | Publish the calculated pose on `/odom`. |
| Path visualization | Publish a rolling trajectory on `/unit0_path` for display in RViz2. |
| ROS 2 integration | Develop and inspect the message and frame interfaces that can later connect to hardware. |

### Important distinction: calculated motion vs. physical motion

The controller calculates motion using commanded velocities:

- `x` and `y` are updated from linear velocity and heading.
- `yaw` is updated from angular velocity.
- Wheel joint angles are incremented using the programmed wheel-speed approximation.
- Flipper angles move gradually toward their target angles.

This is **open-loop kinematic motion**. The published odometry is calculated by the script; it is not measured by encoders or an IMU. RViz2 displays the resulting model state, but does not calculate whether the rover could physically move that way.

### What value does this provide?

You can use this project to:

- Check the robot's visual structure and joint arrangement before hardware assembly.
- Debug URDF link and joint names.
- Understand ROS 2 topics, messages, and coordinate frames.
- Prototype keyboard-control behavior.
- Test the software interface for wheel and flipper commands.
- Develop a foundation for later integration with motor drivers, encoders, an IMU, and real robot hardware.

---

## Keyboard Controls

Run the controller in a terminal that has keyboard focus.

| Key | Command | Behavior |
|---|---|---|
| `W` | Forward | Sets linear velocity to `+0.35 m/s` and angular velocity to `0`. |
| `S` | Backward | Sets linear velocity to `-0.35 m/s` and angular velocity to `0`. |
| `A` | Turn left | Sets linear velocity to `+0.10 m/s` and angular velocity to `+0.90 rad/s`. |
| `D` | Turn right | Sets linear velocity to `+0.10 m/s` and angular velocity to `-0.90 rad/s`. |
| `T` | Flipper target 1 | Sets both front and rear flipper targets to `+0.65 rad`. |
| `G` | Flipper target 2 | Sets both front and rear flipper targets to `-0.65 rad`. |
| `F` | Reset flippers | Sets both flipper targets to `0 rad`. |
| `H` | Emergency stop | Sets linear and angular velocity to zero. |
| `Ctrl+C` | Quit | Exits the keyboard controller. |

**Note:** The movement command remains active until another movement command or `H` is pressed. This is not key-release-based teleoperation. The `H` command stops the programmed base motion; it is not a certified hardware emergency-stop circuit.

The flipper controller uses a maximum target-approach speed of `0.55 rad/s`.

---

## Software Requirements

- Ubuntu with ROS 2 Jazzy installed.
- Python 3.
- RViz2.
- `robot_state_publisher`.
- `tf2_ros` (provided by the ROS 2 installation).
- `nav_msgs`, `geometry_msgs`, and `sensor_msgs`.
- `check_urdf` for optional URDF validation.

Install the commonly required ROS packages if they are not already installed:

```bash
sudo apt update
sudo apt install ros-jazzy-rviz2 \
                 ros-jazzy-robot-state-publisher \
                 ros-jazzy-joint-state-publisher \
                 ros-jazzy-xacro \
                 liburdfdom-tools
```

---

## Workspace Setup

The commands below use the workspace layout from the supplied files:

```text
~/unit0_ws/
└── src/
    └── unit0_description/
        ├── urdf/
        │   └── unit_0.urdf
        └── scripts/
            └── unit0_key_rviz_sim.py
```

Create the directories:

```bash
mkdir -p ~/unit0_ws/src/unit0_description/urdf
mkdir -p ~/unit0_ws/src/unit0_description/scripts
```

Place the two project files in their corresponding directories:

- `unit_0.urdf` → `urdf/`
- `unit0_key_rviz_sim.py` → `scripts/`

Make the Python script executable:

```bash
chmod +x ~/unit0_ws/src/unit0_description/scripts/unit0_key_rviz_sim.py
```

Check that the URDF is valid:

```bash
check_urdf ~/unit0_ws/src/unit0_description/urdf/unit_0.urdf
```

Check Python syntax:

```bash
python3 -m py_compile \
  ~/unit0_ws/src/unit0_description/scripts/unit0_key_rviz_sim.py
```

---

## Running the Project

Open separate terminals for the following processes. Run the ROS setup command in each terminal.

### Terminal 1 — Start ROS 2 and robot_state_publisher

```bash
source /opt/ros/jazzy/setup.bash

python3 -c 'import yaml, pathlib; u=pathlib.Path.home()/"unit0_ws/src/unit0_description/urdf/unit_0.urdf"; pathlib.Path("/tmp/u0.yaml").write_text(yaml.safe_dump({"/**":{"ros__parameters":{"robot_description":u.read_text()}}}))'

ros2 run robot_state_publisher robot_state_publisher \
  --ros-args --params-file /tmp/u0.yaml
```

This loads the URDF into `robot_state_publisher`, which publishes the robot's fixed and joint-dependent transforms.

### Terminal 2 — Start RViz2

```bash
source /opt/ros/jazzy/setup.bash
rviz2
```

In RViz2:

1. Set **Fixed Frame** to `odom`.
2. Add a **RobotModel** display.
3. Add a **TF** display to inspect coordinate frames.
4. Add a **Path** display and set its topic to `/unit0_path`.
5. If the robot is not visible, check the RViz2 display status and the ROS topics.

### Terminal 3 — Start the keyboard controller

```bash
source /opt/ros/jazzy/setup.bash
python3 ~/unit0_ws/src/unit0_description/scripts/unit0_key_rviz_sim.py
```

Use the keyboard controls listed above. Keep this terminal active so it can receive key presses.

---

## ROS 2 Topics and Frames

### Published topics

| Topic | Message type | Purpose |
|---|---|---|
| `/joint_states` | `sensor_msgs/msg/JointState` | Publishes wheel and flipper joint positions. |
| `/odom` | `nav_msgs/msg/Odometry` | Publishes the controller's calculated rover pose. |
| `/unit0_path` | `nav_msgs/msg/Path` | Publishes a rolling history of calculated poses. |

`robot_state_publisher` uses the robot description and joint states to publish the robot link transforms.

### Coordinate frames

| Frame | Purpose |
|---|---|
| `odom` | World-like reference frame used by the controller. |
| `base_footprint` | Rover base reference frame. |
| URDF link frames | Frames for the chassis, wheels, flippers, and other model links. |

The controller broadcasts the transform from `odom` to `base_footprint`.

---

## What This Project Does Not Simulate

Because there is no physics engine in this setup, the following capabilities are not provided by the current files:

- Gravity, mass, inertia, and realistic rigid-body dynamics.
- Wheel-ground friction, slipping, traction, or terrain interaction.
- Collision detection and physical collision response.
- Motor torque, current draw, acceleration limits, or battery behavior.
- Physical loading and force on the flippers.
- Sensor measurements from simulated cameras, LiDAR, IMU, or encoders.
- Autonomous navigation, obstacle avoidance, or SLAM.

The URDF includes visual and collision geometry, but collision geometry alone does not produce physical collision behavior in RViz2.

---

## Recommended Next Development Steps

The project can grow into a more complete rover software stack without changing everything at once.

1. **Improve the robot model:** Compare the URDF with the rover's CAD model and verify link dimensions, joint origins, axes, and limits.
2. **Separate control from visualization:** Create a dedicated ROS 2 controller node that accepts velocity and flipper commands.
3. **Add realistic odometry inputs:** Integrate wheel encoder feedback and an IMU instead of relying only on commanded velocities.
4. **Add hardware interfaces:** Connect ROS 2 commands to the actual motor controller and actuator electronics, with appropriate safety checks.
5. **Add sensors:** Integrate camera, depth, LiDAR, or other sensors as required by the rover.
6. **Add simulation later if needed:** Use Gazebo or another physics simulator when testing traction, collisions, terrain traversal, actuator forces, or sensor behavior.

A useful next milestone is to make the same ROS 2 command interface work with both the current RViz prototype and the physical rover. This helps keep visualization, control logic, and hardware integration separate.

---

## Project Structure

```text
unit0_description/
├── urdf/
│   └── unit_0.urdf
└── scripts/
    └── unit0_key_rviz_sim.py
```

## License

Add your chosen open-source license before publishing or accepting contributions. If you are unsure, review the implications of licenses such as MIT, Apache-2.0, and GPL-3.0 before selecting one.
