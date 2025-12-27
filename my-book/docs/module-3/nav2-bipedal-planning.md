---
title: Nav2 for Bipedal Planning
sidebar_position: 4
description: Configuring Navigation2 for humanoid robot locomotion and path planning
keywords: [Navigation2, Nav2, path planning, bipedal, humanoid, locomotion, robotics]
---

# Nav2 for Bipedal Planning

In this chapter, we'll explore how to configure Navigation2 (Nav2) for humanoid robot locomotion and path planning. Unlike wheeled robots, humanoid robots require special considerations for bipedal locomotion, including footstep planning, balance maintenance, and dynamic walking patterns.

## Overview of Navigation2 for Humanoid Robots

**Navigation2** is the ROS 2 navigation stack that provides path planning, obstacle avoidance, and navigation capabilities. For humanoid robots, Nav2 must be adapted to handle:

- **Bipedal Locomotion**: Walking patterns instead of wheeled motion
- **Footstep Planning**: Discrete step placement rather than continuous motion
- **Balance Constraints**: Maintaining stability during navigation
- **Dynamic Walking**: Adapting gait patterns based on terrain

## Nav2 Architecture for Humanoid Robots

### Core Components
- **Global Planner**: Generates optimal path considering humanoid kinematics
- **Local Planner**: Controls immediate footstep placement and balance
- **Controller**: Manages walking patterns and balance feedback
- **Costmap**: Represents terrain traversability for bipedal locomotion

### Humanoid-Specific Modifications
```yaml
# Example Nav2 configuration for humanoid robot
bt_navigator:
  ros__parameters:
    use_sim_time: true
    global_frame: map
    robot_base_frame: base_link
    odom_topic: /odom
    bt_loop_duration: 10
    default_server_timeout: 20
    enable_groot_monitoring: true
    groot_zmq_publisher_port: 1666
    groot_zmq_server_port: 1667
    # Humanoid-specific behavior tree
    default_nav_to_pose_bt_xml: "humanoid_nav_to_pose.xml"
    default_nav_through_poses_bt_xml: "humanoid_nav_through_poses.xml"
```

## Footstep Planning Integration

### Basic Footstep Planner
```python
import rclpy
from rclpy.node import Node
from nav_msgs.msg import Path
from geometry_msgs.msg import PoseStamped
from humanoid_msgs.msg import FootstepArray, Footstep

class HumanoidFootstepPlanner(Node):
    def __init__(self):
        super().__init__('humanoid_footstep_planner')

        # Subscribe to global path from Nav2
        self.path_sub = self.create_subscription(
            Path, '/plan', self.path_callback, 10)

        # Publish footstep plan
        self.footstep_pub = self.create_publisher(
            FootstepArray, '/footstep_plan', 10)

    def path_callback(self, msg):
        # Convert global path to footstep plan
        footstep_array = self.generate_footsteps(msg.poses)
        self.footstep_pub.publish(footstep_array)

    def generate_footsteps(self, path_poses):
        footsteps = FootstepArray()

        # Generate footsteps along the path
        for i, pose in enumerate(path_poses):
            if i % 5 == 0:  # Generate footsteps every 5 poses for example
                footstep = Footstep()
                footstep.pose = pose.pose
                footstep.foot_id = 'left' if i % 10 == 0 else 'right'
                footstep.support_region = self.calculate_support_region(pose.pose)
                footsteps.footsteps.append(footstep)

        return footsteps
```

### Footstep Planning Algorithms
```cpp
// Example C++ footstep planning (pseudo-code)
class FootstepPlanner {
public:
    FootstepPlan planFootsteps(const Path& global_path,
                              const RobotState& current_state) {
        FootstepPlan plan;

        // Calculate step width and length based on robot kinematics
        double step_width = calculateStepWidth(current_state);
        double step_length = calculateStepLength(current_state);

        // Generate footsteps along the path
        for (const auto& waypoint : global_path.poses) {
            if (shouldPlaceFootstep(waypoint, plan)) {
                auto footstep = generateFootstep(waypoint, step_width, step_length);
                plan.footsteps.push_back(footstep);
            }
        }

        return plan;
    }

private:
    bool shouldPlaceFootstep(const Pose& waypoint, const FootstepPlan& plan) {
        // Logic to determine when to place next footstep
        if (plan.footsteps.empty()) return true;

        auto last_footstep = plan.footsteps.back();
        double distance = calculateDistance(waypoint, last_footstep.pose);
        return distance > min_step_distance_;
    }
};
```

## Humanoid-Specific Costmap Configuration

### Terrain Classification
```yaml
# Costmap configuration for humanoid navigation
local_costmap:
  ros__parameters:
    global_frame: odom
    robot_base_frame: base_link
    update_frequency: 10.0
    publish_frequency: 10.0
    resolution: 0.05
    inflation_radius: 1.0

    # Humanoid-specific plugins
    plugins: ["static_layer", "obstacle_layer", "inflation_layer", "terrain_layer"]

    static_layer:
      plugin: "nav2_costmap_2d::StaticLayer"
      map_subscribe_transient_local: true

    obstacle_layer:
      plugin: "nav2_costmap_2d::ObstacleLayer"
      enabled: true
      observation_sources: scan
      scan:
        topic: /scan
        max_obstacle_height: 2.0
        clearing: true
        marking: true
        data_type: "LaserScan"

    terrain_layer:
      plugin: "nav2_terrain_costmap::TerrainLayer"
      # Humanoid-specific terrain analysis
      max_walkable_slope: 0.3  # Maximum slope in radians
      min_step_height: 0.1     # Minimum step height to avoid
      max_step_height: 0.2     # Maximum step height to step over
      max_gap_width: 0.3       # Maximum gap width to step over
```

## Bipedal Controller Integration

### Walking Controller Node
```python
import rclpy
from rclpy.node import Node
from geometry_msgs.msg import Twist
from humanoid_msgs.msg import WalkingGoal, WalkingState
from std_msgs.msg import Bool

class BipedalController(Node):
    def __init__(self):
        super().__init__('bipedal_controller')

        # Subscribe to Nav2 velocity commands
        self.cmd_vel_sub = self.create_subscription(
            Twist, '/cmd_vel_nav', self.cmd_vel_callback, 10)

        # Publish walking commands
        self.walking_goal_pub = self.create_publisher(
            WalkingGoal, '/walking_goal', 10)

        # Subscribe to walking state
        self.walking_state_sub = self.create_subscription(
            WalkingState, '/walking_state', self.walking_state_callback, 10)

        # Balance control
        self.balance_pub = self.create_publisher(
            Bool, '/balance_control', 10)

    def cmd_vel_callback(self, msg):
        # Convert Nav2 velocity to walking parameters
        walking_goal = WalkingGoal()
        walking_goal.x_velocity = msg.linear.x
        walking_goal.y_velocity = msg.linear.y
        walking_goal.theta_velocity = msg.angular.z

        # Apply humanoid-specific constraints
        walking_goal = self.apply_bipedal_constraints(walking_goal)

        self.walking_goal_pub.publish(walking_goal)

    def apply_bipedal_constraints(self, goal):
        # Apply maximum velocity limits for stable walking
        max_linear_vel = 0.5  # m/s
        max_angular_vel = 0.3 # rad/s

        goal.x_velocity = min(max(goal.x_velocity, -max_linear_vel), max_linear_vel)
        goal.y_velocity = min(max(goal.y_velocity, -max_linear_vel), max_linear_vel)
        goal.theta_velocity = min(max(goal.theta_velocity, -max_angular_vel), max_angular_vel)

        return goal
```

## Balance and Stability Considerations

### Center of Mass Management
```python
class BalanceController(Node):
    def __init__(self):
        super().__init__('balance_controller')

        # Subscribe to IMU and force/torque sensors
        self.imu_sub = self.create_subscription(
            Imu, '/imu/data', self.imu_callback, 10)
        self.ft_sensor_sub = self.create_subscription(
            WrenchStamped, '/l_foot/force_torque', self.ft_callback, 10)

        # Publish balance corrections
        self.balance_cmd_pub = self.create_publisher(
            Twist, '/balance_cmd', 10)

    def imu_callback(self, msg):
        # Monitor robot orientation for balance
        roll, pitch, yaw = self.quaternion_to_euler(msg.orientation)

        # Check if robot is tilting beyond safe limits
        if abs(pitch) > self.max_pitch_threshold:
            self.apply_balance_correction(pitch)

    def apply_balance_correction(self, pitch_error):
        # Generate corrective commands to restore balance
        balance_cmd = Twist()
        balance_cmd.linear.x = -pitch_error * self.pitch_gain
        self.balance_cmd_pub.publish(balance_cmd)
```

## Humanoid Navigation Behavior Trees

### Custom Behavior Tree for Humanoid Navigation
```xml
<!-- humanoid_nav_to_pose.xml -->
<root main_tree_to_execute="MainTree">
    <BehaviorTree ID="MainTree">
        <PipelineSequence name="NavigateWithRecovery">
            <ComputePathToPose goal="{goal}" path="{path}" planner_id="GridBased"/>
            <Fallback name="FootstepPlanningFallback">
                <GenerateFootsteps path="{path}" footsteps="{footsteps}"/>
                <RecoveryNode number_of_retries="2" name="FootstepRecovery">
                    <ClearFootsteps/>
                    <RecomputePath path="{path}"/>
                </RecoveryNode>
            </Fallback>
            <Fallback name="WalkingFallback">
                <FollowFootsteps footsteps="{footsteps}" speed="{speed}"/>
                <RecoveryNode number_of_retries="3" name="WalkingRecovery">
                    <Spin spin_dist="1.57"/>
                    <Backup backup_dist="0.15"/>
                    <ClearEntireCostmap name="ClearLocalCostmap-2"/>
                </RecoveryNode>
            </Fallback>
            <GoalReached goal="{goal}" path="{path}"/>
        </PipelineSequence>
    </BehaviorTree>
</root>
```

## Simulation and Testing

### Gazebo Simulation Setup
```xml
<!-- Example Gazebo world for humanoid navigation -->
<sdf version="1.7">
  <world name="humanoid_navigation">
    <include>
      <uri>model://ground_plane</uri>
    </include>
    <include>
      <uri>model://sun</uri>
    </include>

    <!-- Add obstacles and terrain features -->
    <model name="stairs">
      <pose>5 0 0 0 0 0</pose>
      <include>
        <uri>model://stairs</uri>
      </include>
    </model>

    <model name="ramp">
      <pose>-5 0 0 0 0 1.57</pose>
      <include>
        <uri>model://ramp</uri>
      </include>
    </model>

    <!-- Humanoid robot model -->
    <include>
      <uri>model://humanoid_robot</uri>
    </include>
  </world>
</sdf>
```

## Performance Optimization

### Computational Considerations
- **Footstep Planning**: Optimize for real-time performance
- **Balance Control**: High-frequency control loops (100Hz+)
- **Path Smoothing**: Smooth paths for natural walking motion
- **Terrain Analysis**: Efficient terrain classification

### Multi-Threaded Architecture
```python
import threading
import queue

class MultiThreadedHumanoidNavigator:
    def __init__(self):
        # Separate threads for different navigation tasks
        self.path_planning_queue = queue.Queue()
        self.footstep_planning_queue = queue.Queue()
        self.balance_control_queue = queue.Queue()

        # Start worker threads
        self.path_thread = threading.Thread(target=self.path_worker)
        self.footstep_thread = threading.Thread(target=self.footstep_worker)
        self.balance_thread = threading.Thread(target=self.balance_worker)

        self.path_thread.start()
        self.footstep_thread.start()
        self.balance_thread.start()
```

## Best Practices

1. **Safety First**: Implement emergency stop and balance recovery
2. **Gradual Progression**: Start with simple paths and increase complexity
3. **Terrain Analysis**: Classify terrain before attempting navigation
4. **Balance Monitoring**: Continuously monitor robot stability
5. **Fallback Strategies**: Implement multiple recovery behaviors
6. **Calibration**: Ensure accurate kinematic calibration for footstep planning

## Summary

In this chapter, you've learned about Nav2 configuration for humanoid robot navigation:
- Footstep planning algorithms and integration
- Humanoid-specific costmap configuration
- Balance and stability considerations
- Behavior tree modifications for bipedal navigation
- Performance optimization techniques

These capabilities enable humanoid robots to navigate complex environments while maintaining balance and stability. The combination of visual SLAM for localization and Nav2 with footstep planning for navigation provides a complete autonomous navigation solution for humanoid robots.