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

### 4.3 Workspace Creation### 

A ROS 2 workspace named `ros2_ws` was created to organise
and manage ROS 2 packages.

The following commands were executed in the terminal:

```bash
mkdir -p ~/ros2_ws/src
cd ~/ros2_ws
ls
```

| Command | Description |
|---------|-------------|
| mkdir -p | Creates the required directories, including parent directories. |
| cd | Changes the current working directory. |
| ls | Displays the contents of the directory. |

The `src` directory was created to store the source code
of ROS 2 packages.

<img width="786" height="533" alt="image" src="https://github.com/user-attachments/assets/b04fca3c-be5f-4ff9-adba-18c26bbd69d1" />

**Figure 4: ROS 2 workspace creation**


### 4.4 Package Creation


A Python package named `my_py_pkg` was created inside
the src directory using the following commands:

```bash
cd ~/ros2_ws/src
ros2 pkg create --build-type ament_python my_py_pkg --dependencies rclpy
```

| Parameter | Description |
|-----------|-------------|
| ros2 pkg create | Creates a new ROS 2 package. |
| --build-type | Specifies the package build type. |
| ament_python | Specifies a Python-based ROS 2 package. |
| my_py_pkg | Name of the package. |
| --dependencies | Specifies the required dependencies. |
| rclpy | ROS 2 Python client library. |

The package was successfully created with the following
files and directories:

| File/Directory | Function |
|----------------|----------|
| my_py_pkg/ | Stores Python source code. |
| package.xml | Contains package information and dependencies. |
| setup.py | Configures package installation and executable entry points. |
| setup.cfg | Specifies installation paths for executable scripts. |
| resource/ | Contains the package marker for ROS 2 package discovery. |
| test/ | Stores testing scripts. |

<img width="948" height="1019" alt="image" src="https://github.com/user-attachments/assets/82e221ee-d20f-4e47-96bd-d8b9ec078eae" />

**Figure 5: Python package creation**

### 4.5 Compilation and Results

The Python package was successfully built using Colcon,
a build tool commonly used in ROS 2 development.

```bash
cd ~/ros2_ws
colcon build --packages-select my_py_pkg
ls
```

The terminal displayed the following result:

```text
Summary: 1 package finished [1.03s]
```

After the build process, four directories were present
in the workspace.

| Directory | Function |
|-----------|----------|
| build | Stores intermediate build files. |
| install | Stores installed packages and environment setup files. |
| log | Stores build logs. |
| src | Stores package source code. |

The result confirmed that the Python package was
successfully built without any reported build errors.

<img width="786" height="533" alt="Screenshot from 2026-12-25 17-29-49" src="https://github.com/user-attachments/assets/7637d970-5a2b-4f73-ae0d-49b8d27fe90d" />

**Figure 6: Successful build of the Python package**

## 5. Python Node

### 5.1 Source Code

A Python node named `python_node` was developed using
the rclpy library to display a "Hello World!" message.

```python
import rclpy
from rclpy.node import Node


def main(args=None):
    rclpy.init(args=args)

    node = Node('python_node')

    node.get_logger().info('Hello World!')

    rclpy.spin(node)

    node.destroy_node()
    rclpy.shutdown()


if __name__ == '__main__':
    main()
```

### 5.2 Code Explanation

| Function | Description |
|----------|-------------|
| import rclpy | Imports the ROS 2 Python client library. |
| rclpy.init() | Initialises the ROS 2 communication environment. |
| Node() | Creates a ROS 2 node with a specified name. |
| get_logger().info() | Displays an informational message in the terminal. |
| rclpy.spin() | Keeps the node running and processes callbacks. |
| destroy_node() | Destroys the node and releases its resources. |
| rclpy.shutdown() | Shuts down the ROS 2 context. |

### 5.3 Node Configuration

The setup.py file was modified to register the executable
entry point for the Python node.

```python
entry_points={
    'console_scripts': [
        'python_node = my_py_pkg.python_node:main',
    ],
},
```

### 5.4 Node Execution

The workspace environment was sourced before executing
the Python node.

Terminal 1:

```bash
cd ~/ros2_ws
source install/setup.bash
ros2 run my_py_pkg python_node
```

Terminal 2:

```bash
ros2 node list
```

### 5.5 Results and Verification

<img width="731" height="981" alt="Screenshot from 2026-12-25 17-44-14" src="https://github.com/user-attachments/assets/d6417b5d-cf7f-4286-a680-130ae41cad1f" />

**Figure 7: Python node execution and node name verification**

The Python node was successfully executed and displayed
the message "Hello World!" in the first terminal.
The command `ros2 node list` was executed in another
terminal and returned `/python_node`, confirming that
the node was active and discoverable within the ROS 2
environment.

## 6. C++ Node

### 6.1 Package Creation

A C++ package named `my_cpp_pkg` was created using
ament_cmake with rclcpp as its dependency.

```bash
cd ~/ros2_ws/src
ros2 pkg create --build-type ament_cmake my_cpp_pkg --dependencies rclcpp --license Apache-2.0
```

### 6.2 Source Code

A C++ source file named `cpp_node.cpp` was created
inside the src directory of the package.

```cpp
#include <memory>
#include "rclcpp/rclcpp.hpp"

int main(int argc, char * argv[])
{
    rclcpp::init(argc, argv);

    auto node = std::make_shared<rclcpp::Node>("cpp_node");

    RCLCPP_INFO(node->get_logger(), "Hello World!");

    rclcpp::spin(node);

    rclcpp::shutdown();

    return 0;
}
```

### 6.3 Code Explanation

| Function | Description |
|----------|-------------|
| rclcpp::init() | Initialises the ROS 2 communication environment. |
| std::make_shared | Creates a shared pointer to the node. |
| RCLCPP_INFO() | Displays an informational message. |
| rclcpp::spin() | Keeps the node running and processes callbacks. |
| rclcpp::shutdown() | Shuts down the ROS 2 context. |

### 6.4 CMakeLists.txt Configuration

The CMakeLists.txt file was modified to define the
executable, specify dependencies and configure installation.

```cmake
add_executable(cpp_node src/cpp_node.cpp)
ament_target_dependencies(cpp_node rclcpp)

install(TARGETS
  cpp_node
  DESTINATION lib/${PROJECT_NAME}
)
```

### 6.5 Compilation and Execution

Terminal 1:

```bash
cd ~/ros2_ws
colcon build --packages-select my_cpp_pkg
source install/setup.bash
ros2 run my_cpp_pkg cpp_node
```

Terminal 2:

```bash
ros2 node list
```

### 6.6 Results and Verification


**Figure 8: C++ node execution and node name verification**

The C++ package was successfully compiled and executed.
The message "Hello World!" was displayed in the first
terminal. The node name `/cpp_node` was verified using
the `ros2 node list` command in another terminal.

## 7. Problems Encountered and Solutions

| Problem Encountered | Cause | Solution |
|---------------------|-------|----------|
| colcon: command not found | Colcon was unavailable in the terminal. | Installed python3-colcon-common-extensions. |
| my_py_pkg: command not found | A directory name was entered as a command. | Used cd my_py_pkg to enter the directory. |
| Empty setup.py file | The file was opened from the wrong directory. | Navigated to the correct package directory before editing. |
| Turtlesim wall collision warning | The turtle reached the simulation boundary. | Changed the direction of movement using the keyboard. |
| Empty node list | No active nodes were detected. | Executed the node before checking the node list. |

## 8. Conclusion

Throughout the first week, a robotics development
environment was successfully established using Ubuntu
22.04.5 LTS and ROS 2 Humble. The fundamental concepts
of ROS 2, including nodes, topics, publishers and
subscribers, were explored through the Turtlesim
simulation.

A ROS 2 workspace was created, and both Python and C++
packages were developed and built using Colcon.
The nodes were successfully executed and verified
using ROS 2 commands.

Furthermore, practical experience was gained in Linux
terminal commands, package configuration, troubleshooting
and GitHub documentation. These activities provided
a foundation for further learning in robotics development.

## 9.0 Additional Exploration - GG Bond Drawing

Terminal 1:

```bash
ros2 run turtlesim turtlesim_node
```

Terminal 2:

```bash
cd ~/Downloads
python3 pig.py
```
<img width="749" height="1562" alt="image" src="https://github.com/user-attachments/assets/245cfbce-1dd0-410f-9695-911fe899be3a" />

**Figure 9: Automated GG Bond drawing using ROS 2 Turtlesim**


