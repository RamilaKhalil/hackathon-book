---
title: ROS 2 Nodes, Topics, and Services
sidebar_position: 2
description: Understanding the fundamental communication patterns in ROS 2
keywords: [ROS 2, nodes, topics, services, communication, robotics]
---

# ROS 2 Nodes, Topics, and Services

In this chapter, we'll explore the fundamental communication patterns in ROS 2. Understanding these concepts is crucial for developing any ROS 2-based application, especially for humanoid robotics where multiple systems need to coordinate seamlessly.

## Nodes

A **Node** is the fundamental unit of computation in ROS 2. It's an executable that uses ROS 2 to communicate with other nodes. Nodes are designed to be modular, allowing complex robotic applications to be built from smaller, reusable components.

### Creating a Node

Here's a basic example of a ROS 2 node in Python:

```python
import rclpy
from rclpy.node import Node

class MinimalPublisher(Node):

    def __init__(self):
        super().__init__('minimal_publisher')
        self.publisher_ = self.create_publisher(String, 'topic', 10)
        timer_period = 0.5  # seconds
        self.timer = self.create_timer(timer_period, self.timer_callback)
        self.i = 0

    def timer_callback(self):
        msg = String()
        msg.data = 'Hello World: %d' % self.i
        self.publisher_.publish(msg)
        self.get_logger().info('Publishing: "%s"' % msg.data)
        self.i += 1

def main(args=None):
    rclpy.init(args=args)
    minimal_publisher = MinimalPublisher()
    rclpy.spin(minimal_publisher)
    minimal_publisher.destroy_node()
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```

## Topics and Publishers/Subscribers

**Topics** enable asynchronous message passing between nodes. Any number of nodes can publish messages to a topic, and any number of nodes can subscribe to a topic to receive messages.

### Publisher Example

```python
import rclpy
from rclpy.node import Node
from std_msgs.msg import String

class Talker(Node):

    def __init__(self):
        super().__init__('talker')
        self.publisher = self.create_publisher(String, 'chatter', 10)
        timer_period = 1.0  # seconds
        self.timer = self.create_timer(timer_period, self.timer_callback)

    def timer_callback(self):
        msg = String()
        msg.data = 'Hello World: %d' % self.get_clock().now().nanoseconds
        self.publisher.publish(msg)
        self.get_logger().info('Publishing: "%s"' % msg.data)

def main(args=None):
    rclpy.init(args=args)
    talker = Talker()
    try:
        rclpy.spin(talker)
    except KeyboardInterrupt:
        pass
    finally:
        talker.destroy_node()
        rclpy.shutdown()
```

### Subscriber Example

```python
import rclpy
from rclpy.node import Node
from std_msgs.msg import String

class Listener(Node):

    def __init__(self):
        super().__init__('listener')
        self.subscription = self.create_subscription(
            String,
            'chatter',
            self.listener_callback,
            10)
        self.subscription  # prevent unused variable warning

    def listener_callback(self, msg):
        self.get_logger().info('I heard: "%s"' % msg.data)

def main(args=None):
    rclpy.init(args=args)
    listener = Listener()
    try:
        rclpy.spin(listener)
    except KeyboardInterrupt:
        pass
    finally:
        listener.destroy_node()
        rclpy.shutdown()
```

## Services

**Services** enable synchronous request/response communication between nodes. Unlike topics, services provide a direct communication channel where one node sends a request and waits for a response.

### Service Example

```python
# Service definition (add to srv/AddTwoInts.srv)
int64 a
int64 b
---
int64 sum
```

```python
# Service server
import rclpy
from rclpy.node import Node
from example_interfaces.srv import AddTwoInts

class MinimalService(Node):

    def __init__(self):
        super().__init__('minimal_service')
        self.srv = self.create_service(AddTwoInts, 'add_two_ints', self.add_two_ints_callback)

    def add_two_ints_callback(self, request, response):
        response.sum = request.a + request.b
        self.get_logger().info('Incoming request\na: %d b: %d' % (request.a, request.b))
        return response

def main(args=None):
    rclpy.init(args=args)
    minimal_service = MinimalService()
    try:
        rclpy.spin(minimal_service)
    except KeyboardInterrupt:
        pass
    finally:
        minimal_service.destroy_node()
        rclpy.shutdown()
```

## Actions

For long-running tasks, ROS 2 provides **Actions**, which are similar to services but with feedback and goal management capabilities.

## ROS 2 Communication in Humanoid Robotics

In humanoid robotics, these communication patterns are essential for coordinating complex behaviors:

- **Nodes** represent different subsystems (navigation, perception, manipulation, etc.)
- **Topics** enable continuous data flow (sensor data, motor commands)
- **Services** handle discrete operations (changing modes, requesting specific actions)
- **Actions** manage long-running behaviors (walking, grasping)

## Best Practices

1. **Modularity**: Keep nodes focused on a single responsibility
2. **Naming**: Use consistent and descriptive names for topics and services
3. **Quality of Service**: Configure appropriate QoS settings for your application
4. **Error Handling**: Implement proper error handling and recovery mechanisms

For more detailed information about ROS 2 communication patterns, please refer to the [official ROS 2 documentation](https://docs.ros.org/en/humble/Concepts/About-Topics.html).

## Summary

In this chapter, you've learned about the fundamental communication patterns in ROS 2:
- Nodes as the basic computational units
- Topics for asynchronous message passing
- Services for synchronous request/response communication
- Actions for long-running tasks with feedback

These concepts form the foundation of all ROS 2 applications and are especially critical for coordinating the complex behaviors required in humanoid robotics. In the next chapter, we'll explore how to bridge Python-based AI agents with ROS controllers.