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
