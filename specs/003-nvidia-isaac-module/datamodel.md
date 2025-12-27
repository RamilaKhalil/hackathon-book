# Module 3: Isaac Module - Data Model

## Overview

This document describes the data models and architecture for the NVIDIA Isaac ecosystem integration, covering Isaac Sim, Isaac ROS, and Nav2 for humanoid robotics applications.

## Core Data Models

### 1. Robot State Model

```yaml
RobotState:
  timestamp: float
  position:
    x: float
    y: float
    z: float
  orientation:
    qx: float
    qy: float
    qz: float
    qw: float
  joint_states:
    - name: string
      position: float
      velocity: float
      effort: float
  sensors:
    - type: string
      data: object
      timestamp: float
  battery_level: float
  status: string
```

### 2. Perception Data Model

```yaml
PerceptionData:
  timestamp: float
  sensor_id: string
  sensor_type: string
  detections:
    - object_id: string
      class: string
      confidence: float
      bounding_box:
        x: float
        y: float
        width: float
        height: float
      position_3d:
        x: float
        y: float
        z: float
  point_cloud:
    points:
      - x: float
      - y: float
      - z: float
    colors:
      - r: float
      - g: float
      - b: float
  semantic_segmentation:
    labels: array
    confidence_map: array
```

### 3. Navigation Plan Model

```yaml
NavigationPlan:
  plan_id: string
  start_time: float
  goal_pose:
    position:
      x: float
      y: float
      z: float
    orientation:
      qx: float
      qy: float
      qz: float
      qw: float
  waypoints:
    - position:
        x: float
        y: float
        z: float
      orientation:
        qx: float
        qy: float
        qz: float
        qw: float
      action: string
  path:
    poses:
      - position:
          x: float
          y: float
          z: float
        orientation:
          qx: float
          qy: float
          qz: float
          qw: float
    header:
      frame_id: string
      stamp: float
  estimated_duration: float
  confidence: float
```

### 4. Simulation State Model

```yaml
SimulationState:
  timestamp: float
  physics_state:
    gravity:
      x: float
      y: float
      z: float
    time_step: float
    fixed_step: float
  objects:
    - name: string
      type: string
      position:
        x: float
        y: float
        z: float
      orientation:
        qx: float
        qy: float
        qz: float
        qw: float
      velocity:
        linear:
          x: float
          y: float
          z: float
        angular:
          x: float
          y: float
          z: float
  lights:
    - name: string
      type: string
      position:
        x: float
        y: float
        z: float
      color:
        r: float
        g: float
        b: float
      intensity: float
  cameras:
    - name: string
      position:
        x: float
        y: float
        z: float
      orientation:
        qx: float
        qy: float
        qz: float
        qw: float
      parameters:
        fov: float
        width: int
        height: int
        near: float
        far: float
```

### 5. USD Asset Model

```yaml
USDAsset:
  asset_id: string
  name: string
  version: string
  file_path: string
  type: string  # "robot", "environment", "object", "scene"
  metadata:
    author: string
    created: string
    modified: string
    description: string
    tags: array
  geometry:
    meshes: array
    materials: array
    textures: array
  joints:
    - name: string
      type: string
      parent: string
      child: string
      limits:
        lower: float
        upper: float
      drive:
        stiffness: float
        damping: float
  sensors:
    - name: string
      type: string
      position:
        x: float
        y: float
        z: float
      orientation:
        qx: float
        qy: float
        qz: float
        qw: float
```

## Data Flow Architecture

### 1. Perception Pipeline Data Flow

```
Sensor Data → Preprocessing → Feature Extraction → Object Detection →
Tracking → State Estimation → Perception Output
```

### 2. Navigation Pipeline Data Flow

```
Goal Definition → Path Planning → Local Planning → Control Commands →
Robot Execution → State Feedback
```

### 3. Simulation Pipeline Data Flow

```
Scene Definition → Physics Simulation → Rendering → Sensor Simulation →
Data Output
```

## API Data Structures

### Isaac Sim API Models

```python
class IsaacSimRobot:
    def __init__(self, name: str, usd_path: str):
        self.name = name
        self.usd_path = usd_path
        self.position = [0.0, 0.0, 0.0]
        self.orientation = [0.0, 0.0, 0.0, 1.0]
        self.joint_positions = {}
        self.sensors = []
        self.status = "idle"

class IsaacSimEnvironment:
    def __init__(self, name: str, usd_path: str):
        self.name = name
        self.usd_path = usd_path
        self.objects = []
        self.lights = []
        self.cameras = []
        self.physics_properties = {}
```

### Isaac ROS API Models

```python
class IsaacROSPipeline:
    def __init__(self, pipeline_id: str):
        self.pipeline_id = pipeline_id
        self.nodes = []
        self.connections = []
        self.status = "stopped"
        self.performance_metrics = {}
        self.error_state = None

class IsaacROSPerceptionOutput:
    def __init__(self):
        self.timestamp = 0.0
        self.detections = []
        self.point_cloud = None
        self.depth_map = None
        self.odometry = None
        self.imu_data = None
```

### Nav2 API Models

```python
class Nav2Goal:
    def __init__(self, pose, behavior_tree="default"):
        self.pose = pose
        self.behavior_tree = behavior_tree
        self.planner_id = "GridBased"
        self.controller_id = "FollowPath"
        self.goal_checker_id = "goal_checker"
        self.path = None

class Nav2Costmap:
    def __init__(self, name: str, resolution: float):
        self.name = name
        self.resolution = resolution
        self.width = 0
        self.height = 0
        self.origin = [0.0, 0.0, 0.0]
        self.data = []
        self.layers = []
```

## Database Schema

### Robot Configuration Database

```sql
CREATE TABLE robot_configurations (
    id SERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    description TEXT,
    urdf_path VARCHAR(500),
    sdf_path VARCHAR(500),
    isaac_usd_path VARCHAR(500),
    joint_limits JSONB,
    sensor_configurations JSONB,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE robot_states (
    id SERIAL PRIMARY KEY,
    robot_id INTEGER REFERENCES robot_configurations(id),
    timestamp DOUBLE PRECISION,
    position_x DOUBLE PRECISION,
    position_y DOUBLE PRECISION,
    position_z DOUBLE PRECISION,
    orientation_qx DOUBLE PRECISION,
    orientation_qy DOUBLE PRECISION,
    orientation_qz DOUBLE PRECISION,
    orientation_qw DOUBLE PRECISION,
    joint_positions JSONB,
    sensor_data JSONB,
    status VARCHAR(50)
);
```

### Navigation History Database

```sql
CREATE TABLE navigation_history (
    id SERIAL PRIMARY KEY,
    robot_id INTEGER REFERENCES robot_configurations(id),
    start_pose JSONB,
    goal_pose JSONB,
    path JSONB,
    start_time TIMESTAMP,
    end_time TIMESTAMP,
    duration DOUBLE PRECISION,
    success BOOLEAN,
    failure_reason VARCHAR(255),
    metrics JSONB
);
```

## Message Formats

### ROS 2 Message Types

```python
# Isaac Perception Message
std_msgs/Header header
sensor_msgs/PointCloud2 point_cloud
vision_msgs/Detection2DArray detections
geometry_msgs/PoseStamped pose_estimate
std_msgs/Float32Array confidence_scores

# Isaac Navigation Message
std_msgs/Header header
nav_msgs/Path global_path
geometry_msgs/PoseStamped current_pose
geometry_msgs/TwistStamped current_velocity
std_msgs/Float32Array progress_metrics
```

## Performance Metrics Model

```yaml
PerformanceMetrics:
  timestamp: float
  system_metrics:
    cpu_usage: float
    memory_usage: float
    gpu_usage: float
    gpu_memory: float
  perception_metrics:
    detection_rate: float
    tracking_accuracy: float
    processing_time: float
  navigation_metrics:
    path_accuracy: float
    execution_time: float
    success_rate: float
  simulation_metrics:
    frame_rate: float
    physics_accuracy: float
    rendering_time: float
  network_metrics:
    latency: float
    bandwidth: float
    packet_loss: float
```

## Configuration Model

```yaml
IsaacSystemConfig:
  simulation:
    physics:
      time_step: float
      solver_type: string
      substeps: int
    rendering:
      resolution:
        width: int
        height: int
      anti_aliasing: int
      max_lights: int
  perception:
    visual_slam:
      enable_occupancy_map: bool
      occupancy_map_resolution: float
      max_range: float
    stereo_processing:
      enable_rectification: bool
      correlation_window_size: int
      disparity_range: int
  navigation:
    costmap:
      resolution: float
      inflation_radius: float
      observation_range: float
    planner:
      max_vel_x: float
      max_vel_theta: float
      min_speed_xy: float
```

## Summary

This data model provides the foundation for the Isaac ecosystem integration, ensuring consistent data representation across Isaac Sim, Isaac ROS, and Nav2 components. The modular design allows for extensibility while maintaining compatibility with the NVIDIA Isaac platform standards.