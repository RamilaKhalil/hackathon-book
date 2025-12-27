# Module 4: VLA Module - Data Model

## Overview

This document describes the data models and architecture for the Vision-Language-Action (VLA) system, covering voice processing, cognitive planning, and robotic action execution for humanoid robotics applications.

## Core Data Models

### 1. Voice Command Model

```yaml
VoiceCommand:
  id: string
  timestamp: float
  audio_data: string  # Base64 encoded audio
  transcription: string
  confidence: float
  language: string
  source: string  # "microphone", "file", "stream"
  processing_status: string  # "pending", "processing", "completed", "failed"
  error_message: string  # Optional
  user_context: object  # User-specific context
  environment_context: object  # Environment-specific context
```

### 2. Cognitive Plan Model

```yaml
CognitivePlan:
  plan_id: string
  timestamp: float
  original_command: string
  interpreted_intent: string
  action_sequence:
    - action_type: string
      parameters: object
      description: string
      estimated_duration: float
      dependencies: array
      confidence: float
  context:
    location: string
    objects: array
    robot_state: object
    user_preferences: object
  reasoning: string
  confidence: float
  status: string  # "planned", "executing", "completed", "failed"
```

### 3. Action Execution Model

```yaml
ActionExecution:
  execution_id: string
  plan_id: string
  action_index: int
  action_type: string
  parameters: object
  start_time: float
  end_time: float
  status: string  # "pending", "running", "success", "failed", "cancelled"
  result: object
  error_message: string  # Optional
  execution_log: array
  safety_status: string  # "safe", "warning", "unsafe"
  feedback: object
```

### 4. Vision Perception Model

```yaml
VisionPerception:
  perception_id: string
  timestamp: float
  image_data: string  # Base64 encoded image or reference
  detected_objects:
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
      properties: object
  scene_description: string
  spatial_relationships: array
  confidence: float
  processing_time: float
```

### 5. Robot State Model

```yaml
RobotState:
  timestamp: float
  location:
    x: float
    y: float
    z: float
    frame_id: string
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
  manipulation_state:
    gripper_state: string  # "open", "closed", "partially_open"
    carrying_object: string  # Object ID or null
    end_effector_pose:
      position:
        x: float
        y: float
        z: float
      orientation:
        qx: float
        qy: float
        qz: float
        qw: float
  navigation_state:
    status: string  # "idle", "navigating", "paused", "error"
    current_goal: object
    path_progress: float
  battery_level: float
  system_status: string
```

## Data Flow Architecture

### 1. Voice Processing Pipeline Data Flow

```
Audio Input → Preprocessing → Voice Activity Detection → Speech Recognition →
Natural Language Processing → Intent Extraction → Command Interpretation →
Cognitive Planning → Action Sequence
```

### 2. Vision Processing Pipeline Data Flow

```
Camera Input → Image Preprocessing → Object Detection → Feature Extraction →
Scene Understanding → Spatial Reasoning → Perception Output
```

### 3. Action Execution Pipeline Data Flow

```
Action Sequence → Task Decomposition → Motion Planning → Control Execution →
Sensor Feedback → State Update → Next Action
```

## API Data Structures

### Voice Processing API Models

```python
class VoiceProcessor:
    def __init__(self, api_key: str):
        self.api_key = api_key
        self.model = "whisper-1"
        self.supported_languages = ["en", "es", "fr", "de", "ja"]
        self.sampling_rate = 16000
        self.channels = 1
        self.audio_buffer = []
        self.is_listening = False

class VoiceCommandResult:
    def __init__(self):
        self.transcription = ""
        self.confidence = 0.0
        self.language = ""
        self.duration = 0.0
        self.word_timestamps = []
        self.segments = []
        self.status = "success"
        self.error_message = ""
```

### LLM Planning API Models

```python
class LLMPlanner:
    def __init__(self, api_key: str, model: str = "gpt-4-turbo"):
        self.api_key = api_key
        self.model = model
        self.temperature = 0.3
        self.max_tokens = 1000
        self.system_prompt = ""
        self.conversation_history = []
        self.context_window = 4096

class PlanningResult:
    def __init__(self):
        self.actions = []
        self.reasoning = ""
        self.confidence = 0.0
        self.execution_time = 0.0
        self.context_used = {}
        self.safety_check_passed = True
        self.error_message = ""
```

### Vision Processing API Models

```python
class VisionProcessor:
    def __init__(self):
        self.model_type = "yolo"  # or "detectron2", "openvino", etc.
        self.confidence_threshold = 0.5
        self.nms_threshold = 0.4
        self.image_size = [640, 480]
        self.classes = []
        self.colors = []
        self.device = "cuda"  # or "cpu"

class VisionResult:
    def __init__(self):
        self.objects = []
        self.bounding_boxes = []
        self.confidences = []
        self.class_ids = []
        self.segmentation_mask = None
        self.depth_map = None
        self.processing_time = 0.0
        self.status = "success"
        self.error_message = ""
```

## Database Schema

### Voice Command Database

```sql
CREATE TABLE voice_commands (
    id SERIAL PRIMARY KEY,
    command_text TEXT NOT NULL,
    transcription TEXT,
    confidence FLOAT,
    language VARCHAR(10),
    audio_reference VARCHAR(500),
    processing_status VARCHAR(20),
    created_at TIMESTAMP DEFAULT NOW(),
    processed_at TIMESTAMP,
    user_id INTEGER,
    session_id VARCHAR(100),
    metadata JSONB
);

CREATE TABLE cognitive_plans (
    id SERIAL PRIMARY KEY,
    command_id INTEGER REFERENCES voice_commands(id),
    intent TEXT,
    action_sequence JSONB,
    reasoning TEXT,
    confidence FLOAT,
    status VARCHAR(20),
    created_at TIMESTAMP DEFAULT NOW(),
    executed_at TIMESTAMP,
    execution_result JSONB
);
```

### Vision Perception Database

```sql
CREATE TABLE vision_perceptions (
    id SERIAL PRIMARY KEY,
    image_reference VARCHAR(500),
    detected_objects JSONB,
    scene_description TEXT,
    confidence FLOAT,
    processing_time FLOAT,
    created_at TIMESTAMP DEFAULT NOW(),
    robot_state JSONB,
    environment_context JSONB
);

CREATE TABLE object_detections (
    id SERIAL PRIMARY KEY,
    perception_id INTEGER REFERENCES vision_perceptions(id),
    object_class VARCHAR(100),
    confidence FLOAT,
    bounding_box JSONB,
    position_3d JSONB,
    created_at TIMESTAMP DEFAULT NOW()
);
```

## Message Formats

### ROS 2 Message Types

```python
# Voice Command Message
std_msgs/Header header
std_msgs/String command_text
std_msgs/String transcription
std_msgs/Float32 confidence
std_msgs/String language
std_msgs/String processing_status

# Cognitive Plan Message
std_msgs/Header header
actionlib_msgs/GoalID plan_id
std_msgs/String original_command
std_msgs/String interpreted_intent
std_msgs/Float32 confidence
std_msgs/String status
std_msgs/StringArray action_sequence
geometry_msgs/PoseArray waypoints

# Vision Perception Message
std_msgs/Header header
sensor_msgs/Image image
vision_msgs/Detection2DArray detections
std_msgs/String scene_description
std_msgs/Float32 confidence
geometry_msgs/PoseStamped camera_pose
```

## Performance Metrics Model

```yaml
PerformanceMetrics:
  timestamp: float
  voice_processing:
    transcription_accuracy: float
    processing_time: float
    success_rate: float
  planning_metrics:
    plan_generation_time: float
    plan_success_rate: float
    safety_compliance: float
  vision_metrics:
    detection_accuracy: float
    processing_fps: float
    object_recognition_rate: float
  action_metrics:
    execution_success_rate: float
    action_completion_time: float
    safety_incidents: int
  system_metrics:
    cpu_usage: float
    memory_usage: float
    gpu_usage: float
    gpu_memory: float
    response_time: float
```

## Configuration Model

```yaml
VLAConfiguration:
  voice_processing:
    api_key: string
    model: string
    language: string
    confidence_threshold: float
    voice_activity_threshold: float
    max_recording_duration: float
  llm_planning:
    api_key: string
    model: string
    temperature: float
    max_tokens: int
    system_prompt: string
    safety_prompt: string
  vision_processing:
    model_type: string
    confidence_threshold: float
    nms_threshold: float
    image_size:
      width: int
      height: int
    device: string
  action_execution:
    max_velocity: float
    max_acceleration: float
    safety_margin: float
    timeout_duration: float
    retry_attempts: int
  system:
    response_timeout: float
    error_recovery: bool
    logging_level: string
    api_rate_limits: object
```

## State Management Model

```yaml
VLAState:
  current_session:
    session_id: string
    start_time: float
    status: string
    active_command: string
    current_plan: object
    execution_context: object
  robot_state:
    location: object
    orientation: object
    joint_states: array
    manipulation_state: object
    navigation_state: object
    battery_level: float
  environment_state:
    objects: array
    locations: array
    obstacles: array
    lighting_conditions: object
  user_context:
    preferences: object
    history: array
    permissions: array
  system_state:
    components_status: object
    resource_usage: object
    error_state: object
    safety_status: string
```

## Summary

This data model provides the foundation for the Vision-Language-Action system, ensuring consistent data representation across voice processing, cognitive planning, vision perception, and action execution components. The modular design allows for extensibility while maintaining compatibility with the ROS 2 and AI service ecosystems.