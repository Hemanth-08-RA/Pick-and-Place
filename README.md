# UR3 Robot Arm ROS 2 / Gazebo Pick-and-Place Simulation

This repository contains the ROS 2 Humble workspace for a pick-and-place simulation featuring a Universal Robots **UR3 arm** equipped with a **Robotiq Hand-E parallel gripper** on top of a static robot stand. The simulation uses **MoveIt 2** for motion planning and the **IFRA Link Attacher** plugin to grasp and transfer a small cube (box) on a table.

![Simulation Setup](media/simulation_screenshot.png)

---

## 🛠️ Prerequisites & Installation

This setup has been developed and tested on **Ubuntu 22.04 LTS** running **ROS 2 Humble** and **Gazebo Classic 11**.

### 1. Install System Dependencies
Install required development and test tools:
```bash
sudo apt update
sudo apt install -y libpoco-dev ros-humble-ros-testing
```

### 2. Build the Workspace
Navigate to your workspace directory and compile the ROS 2 packages using `colcon`:
```bash
cd /path/to/ifra_ws
source /opt/ros/humble/setup.bash
colcon build --symlink-install
```

---

## 🚀 How to Run the Simulation

To execute the pick-and-place operation, you will need to open **two terminal windows**.

### Step 1: Start Gazebo + MoveIt 2 (Terminal 1)
This command launches Gazebo Classic, spawns the UR3 arm, the table, and the box, and initializes the MoveIt 2 controllers:
```bash
cd /path/to/ifra_ws
source /opt/ros/humble/setup.bash
source install/setup.bash
ros2 launch ros2srrc_launch moveit2.launch.py package:=ros2srrc_ur3 config:=ur3_3
```
*Wait a few seconds for the Gazebo GUI and RViz window to open.*

### Step 2: Run the Pick-and-Place Script (Terminal 2)
In a new terminal, execute the YAML sequence player. This will plan and execute the pick-and-place operation:
```bash
cd /path/to/ifra_ws
source /opt/ros/humble/setup.bash
source install/setup.bash
ros2 run ros2srrc_execution ExecuteProgram.py package:=ros2srrc_execution program:=ur3_pick_place
```

---

## 🔄 Resettng the Cube (To Run Again)

If you want to rerun the pick-and-place sequence without restarting the whole simulator, you can reset the box back to its starting position on the table by running the following commands in a new terminal:

```bash
cd /path/to/ifra_ws
source /opt/ros/humble/setup.bash
source install/setup.bash

# 1. Delete the displaced box
ros2 service call /delete_entity gazebo_msgs/srv/DeleteEntity "{name: 'box'}"

# 2. Re-spawn the box at its initial position
ros2 run ros2srrc_execution SpawnObject.py --package objectpose_gazebo --urdf box.urdf --name box --x 0.0 --y 0.35 --z 0.415
```

---

## 🧹 Clean Up / Shutdown

To cleanly close all Gazebo servers, MoveIt nodes, and GUI windows, run the following cleanup command:
```bash
killall -9 gzserver gzclient rviz2 robot_state_publisher move_group move robmove robpose static_transform_publisher
```

---

## 📂 Packages Included
* **`IFRA_LinkAttacher`**: The Gazebo plugin providing dynamic links attachment/detachment.
* **`ros2_SimRealRobotControl`**: The core package containing configuration definitions, execution programs, and launch controllers.
* **`ros2_RobotiqGripper`**: Gripper service interfaces.
* **`IFRA_ObjectPose` & `IFRA_LinkPose`**: Publishers tracking positions of models and links in the simulation environment.
