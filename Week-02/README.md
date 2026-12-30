# Week 02 – ROS 2 Publisher and Subscriber

**Date:** 28 December 2026 – 3 January 2027

## 1. Objectives

- To understand topic-based communication in ROS 2.
- To implement periodic message publishing using a timer.
- To create a subscriber node to receive published messages.
- To monitor topics using ROS 2 command-line tools.
- To investigate the behaviour of a late-joining subscriber.

## 2. Introduction

ROS 2 topics provide a communication mechanism that allows
nodes to exchange messages. A publisher sends messages
to a topic, while a subscriber receives messages from
the corresponding topic.

In this activity, Python was used to implement a publisher
and subscriber using the std_msgs/msg/String message type.

### 2.1 Basic Concepts

| Component | Description |
|-----------|-------------|
| Publisher | Sends messages to a topic. |
| Subscriber | Receives messages from a topic. |
| Topic | A named communication channel between nodes. |
| Message | Data transmitted through a topic. |
| Timer | Triggers a callback at regular intervals. |
| Callback | A function executed in response to an event. |
| QoS | Policies that control message delivery behaviour. |

### 2.2 System Configuration

| Parameter | Configuration |
|-----------|---------------|
| Operating System | Ubuntu 22.04.5 LTS |
| ROS 2 Distribution | Humble Hawksbill |
| Programming Language | Python |
| Code Editor | Visual Studio Code |
| Package Name | week2_pubsub |
| Publisher Node | publisher_node |
| Subscriber Node | subscriber_node |
| Topic Name | /chatter |
| Message Type | std_msgs/msg/String |
| Publishing Interval | 1 second |
| Publishing Frequency | 1 Hz |
| Queue Depth | 10 |

### 2.3 Communication Flow

```mermaid
flowchart TD
    A[Timer - 1 second] --> B[Publisher Node]
    B --> C[Publish Message]
    C --> D[Topic - /chatter]
    D --> E[Subscriber Node]
    E --> F[Display Received Message]
```

## 3. Package Creation

A Python package named `week2_pubsub` was created inside
the existing ROS 2 workspace using the following commands.

```bash
cd ~/ros2_ws/src
ros2 pkg create --build-type ament_python week2_pubsub --dependencies rclpy std_msgs --license Apache-2.0
```

### 3.1 Dependencies

| Dependency | Function |
|------------|----------|
| rclpy | Provides the ROS 2 Python client library. |
| std_msgs | Provides standard message types, including String. |

### 3.2 Package Structure

| File | Function |
|------|----------|
| publisher_node.py | Publishes messages periodically. |
| subscriber_node.py | Receives and displays messages. |
| setup.py | Registers executable entry points. |
| setup.cfg | Configures executable installation paths. |
| package.xml | Contains package information and dependencies. |
| __init__.py | Identifies the Python package. |

<img width="1253" height="1503" alt="image" src="https://github.com/user-attachments/assets/3fe0a257-e651-43e7-8c32-a8f13c90cd2f" />

**Figure 1: ROS 2 package structure in Visual Studio Code**

## 4. Publisher Node Implementation

### 4.1 Source Code

A publisher node was created to publish a numbered
Hello World message every second.

```python
import rclpy
from rclpy.node import Node
from std_msgs.msg import String


class PublisherNode(Node):

    def __init__(self):
        super().__init__('publisher_node')

        self.publisher_ = self.create_publisher(
            String, 'chatter', 10)

        self.timer = self.create_timer(
            1.0, self.timer_callback)

        self.count = 1

    def timer_callback(self):
        msg = String()
        msg.data = f'Hello World {self.count}'

        self.publisher_.publish(msg)
        self.get_logger().info(f'Publishing: {msg.data}')

        self.count += 1


def main(args=None):
    rclpy.init(args=args)
    node = PublisherNode()
    rclpy.spin(node)
    node.destroy_node()
    rclpy.shutdown()


if __name__ == '__main__':
    main()
```

### 4.2 Code Explanation

| Code | Function |
|------|----------|
| create_publisher() | Creates a publisher for the chatter topic. |
| create_timer() | Triggers the callback every second. |
| timer_callback() | Creates and publishes a message. |
| msg.data | Stores the message content. |
| publish(msg) | Publishes the message to the topic. |
| get_logger().info() | Displays the published message. |
| self.count += 1 | Increments the message counter. |
| rclpy.spin() | Keeps the node active and processes callbacks. |

### 4.3 Working Principle

A timer triggers the callback function every second.
A String message containing a sequential number is
generated and published to the `/chatter` topic.
The published message is also displayed in the terminal.

**Figure 2: Periodic message publishing at 1 Hz**

## 5. Subscriber Node Implementation

### 5.1 Source Code

A subscriber node was created to receive messages
published through the `/chatter` topic.

```python
import rclpy
from rclpy.node import Node
from std_msgs.msg import String


class SubscriberNode(Node):

    def __init__(self):
        super().__init__('subscriber_node')

        self.subscription = self.create_subscription(
            String,
            'chatter',
            self.listener_callback,
            10)

    def listener_callback(self, msg):
        self.get_logger().info(f'Received: {msg.data}')


def main(args=None):
    rclpy.init(args=args)
    node = SubscriberNode()
    rclpy.spin(node)
    node.destroy_node()
    rclpy.shutdown()


if __name__ == '__main__':
    main()
```

### 5.2 Code Explanation

| Code | Function |
|------|----------|
| create_subscription() | Creates a subscription to the specified topic. |
| String | Specifies the expected message type. |
| chatter | Specifies the topic name. |
| listener_callback | Processes incoming messages. |
| msg.data | Retrieves the received message content. |
| get_logger().info() | Displays the received message. |
| rclpy.spin() | Keeps the node active and processes callbacks. |

### 5.3 Working Principle

The subscriber listens to the `/chatter` topic.
Whenever a message is received, the listener callback
is executed and the message is displayed in the terminal.
A timer is unnecessary because the callback is triggered
by incoming messages.

## 6. Package Configuration and Compilation

### 6.1 Executable Configuration

The setup.py file was modified to register both
executable entry points.

```python
entry_points={
    'console_scripts': [
        'publisher = week2_pubsub.publisher_node:main',
        'subscriber = week2_pubsub.subscriber_node:main',
    ],
},
```

### 6.2 Package Compilation

```bash
cd ~/ros2_ws
colcon build --packages-select week2_pubsub
source install/setup.bash
```

The package was built using Colcon. The workspace
environment was then sourced to make the installed
executables available to ROS 2.

## 7. Node Execution and Topic Monitoring

### 7.1 Publisher Execution

```bash
ros2 run week2_pubsub publisher
```

### 7.2 Subscriber Execution

```bash
source ~/ros2_ws/install/setup.bash
ros2 run week2_pubsub subscriber
```

### 7.3 Publisher and Subscriber Logs

### 7.4 Topic List

### 7.5 Topic Echo

### 7.6 Topic Information and Frequency

## 8. Topic Discussion Question

## 9. Problems Encountered and Solutions

## 10. Conclusion
