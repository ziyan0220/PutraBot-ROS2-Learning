# Week 01 - ROS 2 Environment Setup

**Date:** 21 December – 27 December 2026

## 1. Objectives
- To set up a robotics development environment using Ubuntu and ROS 2 Humble.
- To understand the basic concepts and applications of ROS 2.
- To create and build ROS 2 workspaces and packages.
- To develop and execute ROS 2 nodes using Python and C++.
- To learn basic GitHub operations for documentation and version control.

## 2. Ubuntu Installation
Ubuntu was installed using the dual-boot method alongside Windows.
This allows both operating systems to be used independently on
the same laptop.

### Installation Method
- Dual Boot (Windows and Ubuntu)

### Ubuntu Version Verification

The following command was executed in the terminal to verify
the installed Ubuntu version.

`lsb_release -a`

### Result

## 3. ROS 2 Humble Installation
### 3.1 Introduction to ROS 2

Robot Operating System 2 (ROS 2) is an open-source framework
that provides software libraries and tools for developing
robotic applications. It enables different components of
a robotic system to communicate with each other.

### 3.2 Basic Concepts of ROS 2

| Component | Description |
|-----------|-------------|
| Node | A program unit that performs a specific task. |
| Topic | A communication channel between nodes. |
| Publisher | A node component that sends messages. |
| Subscriber | A node component that receives messages. |
| Workspace | A directory for developing ROS 2 packages. |
| Package | A collection of related code and configuration files. |

### 3.3 ROS 2 Version Verification

The following command can be used to check the active ROS 2 distribution.

`echo $ROS_DISTRO`

### 3.4 Turtlesim Demonstration

Turtlesim was used to demonstrate basic communication
between ROS 2 nodes. The turtle was controlled using
the keyboard arrow keys.

Terminal 1:

`ros2 run turtlesim turtlesim_node`

Terminal 2:

`ros2 run turtlesim turtle_teleop_key`

Terminal 3:

`ros2 node list`
### 3.5 Working Principle of Turtlesim

The teleop node receives keyboard input and publishes
velocity commands to the `/turtle1/cmd_vel` topic.
The turtlesim node subscribes to this topic and moves
the turtle according to the received commands.

| Component | Name |
|-----------|------|
| Package | turtlesim |
| Publisher Node | /teleop_turtle |
| Subscriber Node | /turtlesim |
| Topic | /turtle1/cmd_vel |
| Message Type | geometry_msgs/msg/Twist |

### 3.6 Results
<img width="786" height="533" alt="Screenshot from 2026-12-25 16-42-49" src="https://github.com/user-attachments/assets/b74b462d-6140-45d4-a7c2-23ed419f1501" />

**Figure 1: Ubuntu and ROS 2 version verification**

- Operating System: Ubuntu 22.04.5 LTS
- Codename: Jammy
- ROS 2 Distribution: Humble Hawksbill

<img width="1470" height="1582" alt="Screenshot from 2026-12-25 16-58-58" src="https://github.com/user-attachments/assets/eed18c71-1c8c-4ea9-8dbc-f332418a731f" />

**Figure 2: Turtlesim demonstration and ROS 2 node verification**

The turtle was successfully controlled using the keyboard
arrow keys. The `ros2 node list` command confirmed that
both `/teleop_turtle` and `/turtlesim` nodes were running.

A warning message was displayed when the turtle reached
the boundary of the simulation environment.

### 3.7 Topic Monitoring and Analysis

<img width="1470" height="1582" alt="image" src="https://github.com/user-attachments/assets/0102255b-1da5-487a-b3b5-c44db90d07f6" />

The following command was executed to monitor the velocity
commands published by the keyboard control node.

`ros2 topic echo /turtle1/cmd_vel`

**Figure 3: Real-time monitoring of velocity commands**

The linear and angular velocity values were observed
when different arrow keys were pressed.

| Key | Linear.x | Angular.z | Movement |
|-----|----------|-----------|----------|
| Up | 2.0 | 0.0 | Forward |
| Down | -2.0 | 0.0 | Backward |
| Left | 0.0 | 2.0 | Turn left |
| Right | 0.0 | -2.0 | Turn right |

This experiment demonstrated how velocity commands are
transmitted between ROS 2 nodes through a topic.


## 4. Workspace and Package Creation
### 4.1 ROS 2 Workspace

A ROS 2 workspace is a directory used to organise,
develop and build ROS 2 packages.

### 4.2 ROS 2 Package

A ROS 2 package is a basic organisational unit that
contains source code, dependencies and configuration
files required for a robotic application.

### 4.3 Workspace Creation

### 4.4 Package Creation

### 4.5 Compilation and Results

## 5. Python Node

## 6. C++ Node

## 7. Problems Encountered and Solutions

## 8. Conclusion
