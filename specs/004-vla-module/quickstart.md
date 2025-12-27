# Module 4: VLA Module - Quick Start Guide

## Overview

This quick start guide will help you set up and run the Vision-Language-Action (VLA) system for humanoid robotics applications. Follow these steps to get your VLA system running quickly with voice processing, cognitive planning, and robotic action execution.

## Prerequisites

### Hardware Requirements
- NVIDIA GPU with CUDA support (recommended: RTX 3080 or higher)
- Microphone for voice input
- Camera for computer vision
- Adequate CPU and RAM for real-time processing
- Internet connection for API access

### Software Requirements
- Ubuntu 22.04 LTS
- ROS 2 Humble Hawksbill
- Python 3.8 or higher
- OpenAI API access
- Docker for containerized components

## Installation Steps

### Step 1: Install System Dependencies

```bash
# Update system packages
sudo apt update && sudo apt upgrade -y

# Install basic dependencies
sudo apt install python3-pip python3-dev python3-venv build-essential -y
sudo apt install portaudio19-dev libasound-dev libsndfile1-dev -y
sudo apt install ffmpeg libavcodec-dev libavformat-dev libavutil-dev -y

# Install ROS 2 Humble
sudo apt install software-properties-common -y
sudo add-apt-repository universe
sudo apt update
sudo apt install ros-humble-desktop ros-humble-cv-bridge ros-humble-tf2-tools -y
sudo apt install python3-rosdep python3-rosinstall python3-rosinstall-generator -y

# Source ROS
source /opt/ros/humble/setup.bash
echo "source /opt/ros/humble/setup.bash" >> ~/.bashrc
```

### Step 2: Set Up Python Environment

```bash
# Create project directory
mkdir -p ~/vla_project/src
cd ~/vla_project

# Create virtual environment
python3 -m venv venv
source venv/bin/activate

# Upgrade pip
pip install --upgrade pip

# Install basic Python packages
pip install openai sounddevice pyaudio librosa webrtcvad
pip install rclpy cv2 numpy scipy
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118
```

### Step 3: Install OpenAI and Audio Processing Libraries

```bash
# Install OpenAI library
pip install openai

# Install audio processing libraries
pip install pyaudio sounddevice soundfile
pip install webrtcvad py-webrtcvad
pip install librosa

# Install additional audio utilities
pip install scipy scikit-learn
```

### Step 4: Create VLA Project Structure

```bash
# Create the project structure
mkdir -p ~/vla_project/src/vla_nodes
mkdir -p ~/vla_project/src/vla_nodes/voice_processor
mkdir -p ~/vla_project/src/vla_nodes/planning_module
mkdir -p ~/vla_project/src/vla_nodes/vision_processor
mkdir -p ~/vla_project/src/vla_nodes/action_executor

# Create package.xml for each module
cat > ~/vla_project/src/vla_nodes/package.xml << EOF
<?xml version="1.0"?>
<?xml-model href="http://download.ros.org/schema/package_format3.xsd" schematypens="http://www.w3.org/2001/XMLSchema"?>
<package format="3">
  <name>vla_nodes</name>
  <version>0.0.1</version>
  <description>Vision-Language-Action nodes for humanoid robotics</description>
  <maintainer email="user@todo.todo">User</maintainer>
  <license>Apache-2.0</license>

  <depend>rclpy</depend>
  <depend>std_msgs</depend>
  <depend>sensor_msgs</depend>
  <depend>geometry_msgs</depend>

  <test_depend>ament_copyright</test_depend>
  <test_depend>ament_flake8</test_depend>
  <test_depend>ament_pep257</test_depend>
  <test_depend>python3-pytest</test_depend>

  <export>
    <build_type>ament_python</build_type>
  </export>
</package>
EOF

# Create setup.py
cat > ~/vla_project/src/vla_nodes/setup.py << EOF
from setuptools import find_packages, setup

package_name = 'vla_nodes'

setup(
    name=package_name,
    version='0.0.1',
    packages=find_packages(exclude=['test']),
    data_files=[
        ('share/ament_index/resource_index/packages',
            ['resource/' + package_name]),
        ('share/' + package_name, ['package.xml']),
    ],
    install_requires=['setuptools'],
    zip_safe=True,
    maintainer='User',
    maintainer_email='user@todo.todo',
    description='Vision-Language-Action nodes for humanoid robotics',
    license='Apache-2.0',
    tests_require=['pytest'],
    entry_points={
        'console_scripts': [
            'voice_processor = vla_nodes.voice_processor:main',
            'planning_module = vla_nodes.planning_module:main',
            'vision_processor = vla_nodes.vision_processor:main',
            'action_executor = vla_nodes.action_executor:main',
        ],
    },
)
EOF
```

## Basic Setup and Configuration

### Step 1: Set Up OpenAI API Configuration

```bash
# Create API configuration
mkdir -p ~/vla_project/config
cat > ~/vla_project/config/api_config.yaml << EOF
openai:
  api_key: "YOUR_OPENAI_API_KEY_HERE"
  model: "gpt-4-turbo"
  voice_model: "whisper-1"
  temperature: 0.3
  max_tokens: 1000

voice_processing:
  sample_rate: 16000
  channels: 1
  chunk_size: 1024
  voice_activity_threshold: 0.5
  max_recording_duration: 10.0
EOF

# Note: Replace "YOUR_OPENAI_API_KEY_HERE" with your actual OpenAI API key
```

### Step 2: Create Voice Processing Node

```bash
# Create voice processing module
cat > ~/vla_project/src/vla_nodes/vla_nodes/voice_processor.py << 'EOF'
import rclpy
from rclpy.node import Node
from std_msgs.msg import String
import openai
import sounddevice as sd
import numpy as np
import queue
import threading
import time
import yaml
import os

class VoiceProcessorNode(Node):
    def __init__(self):
        super().__init__('voice_processor')

        # Load configuration
        config_path = os.path.expanduser("~/vla_project/config/api_config.yaml")
        with open(config_path, 'r') as file:
            config = yaml.safe_load(file)

        # Initialize OpenAI
        openai.api_key = config['openai']['api_key']

        # Audio settings
        self.sample_rate = config['voice_processing']['sample_rate']
        self.channels = config['voice_processing']['channels']
        self.chunk_size = config['voice_processing']['chunk_size']
        self.max_recording_duration = config['voice_processing']['max_recording_duration']

        # Audio recording state
        self.is_recording = False
        self.recording_thread = None
        self.audio_queue = queue.Queue()

        # Publishers and subscribers
        self.command_pub = self.create_publisher(String, 'voice_commands', 10)

        # Timer for processing audio
        self.timer = self.create_timer(0.1, self.process_audio)

        self.get_logger().info("Voice Processor Node initialized")

    def audio_callback(self, indata, frames, time, status):
        """Callback for audio input"""
        if status:
            self.get_logger().info(f"Audio status: {status}")

        # Add audio data to queue
        audio_data = indata.copy()
        self.audio_queue.put(audio_data)

    def start_recording(self):
        """Start audio recording"""
        if self.is_recording:
            return

        self.is_recording = True
        self.stream = sd.InputStream(
            samplerate=self.sample_rate,
            channels=self.channels,
            callback=self.audio_callback,
            blocksize=self.chunk_size
        )
        self.stream.start()

    def stop_recording(self):
        """Stop audio recording"""
        if self.is_recording and hasattr(self, 'stream'):
            self.stream.stop()
            self.stream.close()
            self.is_recording = False

    def process_audio(self):
        """Process audio data for voice activity"""
        if not self.audio_queue.empty():
            # Simple voice activity detection based on amplitude
            audio_chunk = self.audio_queue.queue[-1]  # Get most recent chunk
            amplitude = np.mean(np.abs(audio_chunk))

            if amplitude > 0.01:  # Voice activity threshold
                self.get_logger().info(f"Voice activity detected: {amplitude:.4f}")
                self.start_recording()
            else:
                if self.is_recording:
                    self.stop_recording()

    def transcribe_audio(self, audio_data):
        """Transcribe audio using OpenAI Whisper"""
        try:
            # For demo purposes, we'll simulate transcription
            # In a real implementation, you would save audio and call Whisper API
            return "Move to the kitchen and pick up the red cup"
        except Exception as e:
            self.get_logger().error(f"Transcription error: {e}")
            return None

def main(args=None):
    rclpy.init(args=args)
    node = VoiceProcessorNode()

    try:
        rclpy.spin(node)
    except KeyboardInterrupt:
        pass
    finally:
        node.stop_recording()
        node.destroy_node()
        rclpy.shutdown()

if __name__ == '__main__':
    main()
EOF
```

### Step 3: Create Planning Module Node

```bash
# Create planning module
cat > ~/vla_project/src/vla_nodes/vla_nodes/planning_module.py << 'EOF'
import rclpy
from rclpy.node import Node
from std_msgs.msg import String
import openai
import json
import yaml
import os

class PlanningModuleNode(Node):
    def __init__(self):
        super().__init__('planning_module')

        # Load configuration
        config_path = os.path.expanduser("~/vla_project/config/api_config.yaml")
        with open(config_path, 'r') as file:
            config = yaml.safe_load(file)

        # Initialize OpenAI
        openai.api_key = config['openai']['api_key']
        self.model = config['openai']['model']

        # Subscribers
        self.command_sub = self.create_subscription(
            String, 'voice_commands', self.command_callback, 10)

        # Publishers
        self.plan_pub = self.create_publisher(String, 'cognitive_plans', 10)
        self.status_pub = self.create_publisher(String, 'planning_status', 10)

        # System context for robotic planning
        self.system_prompt = """
        You are an AI assistant specialized in robotic task planning. Your role is to interpret natural language commands and decompose them into sequences of robotic actions.

        Available robot capabilities:
        - Navigation: move_to_location(location_name)
        - Manipulation: pick_object(object_name), place_object(object_name, location)
        - Perception: detect_object(object_name), look_at(location)
        - Interaction: open_object(object_name), close_object(object_name)
        - Communication: speak(text)

        Always respond in JSON format with the following structure:
        {
            "actions": [
                {
                    "action": "action_name",
                    "parameters": {"param_name": "param_value"},
                    "description": "Brief description of the action"
                }
            ],
            "confidence": 0.0-1.0,
            "reasoning": "Explanation of your planning process"
        }

        If the command is unclear or unsafe, return an empty actions array.
        """

        self.get_logger().info("Planning Module Node initialized")

    def command_callback(self, msg):
        """Handle incoming voice commands"""
        command_text = msg.data
        self.get_logger().info(f"Received command: {command_text}")

        # Publish status
        status_msg = String()
        status_msg.data = f"Planning for command: {command_text}"
        self.status_pub.publish(status_msg)

        # Plan the task using OpenAI
        plan = self.plan_task(command_text)

        if plan:
            # Publish the plan
            plan_msg = String()
            plan_msg.data = json.dumps(plan)
            self.plan_pub.publish(plan_msg)

            self.get_logger().info(f"Plan published: {json.dumps(plan, indent=2)}")

    def plan_task(self, command: str) -> dict:
        """Plan a task based on natural language command"""
        try:
            response = openai.ChatCompletion.create(
                model=self.model,
                messages=[
                    {"role": "system", "content": self.system_prompt},
                    {"role": "user", "content": f"Command: {command}\nPlease decompose this command into executable robotic actions."}
                ],
                temperature=0.3,
                response_format={"type": "json_object"}
            )

            content = response.choices[0].message.content
            plan = json.loads(content)

            return plan

        except json.JSONDecodeError as e:
            self.get_logger().error(f"Error parsing LLM response: {e}")
            return None
        except Exception as e:
            self.get_logger().error(f"Error in LLM planning: {e}")
            return None

def main(args=None):
    rclpy.init(args=args)
    node = PlanningModuleNode()

    try:
        rclpy.spin(node)
    except KeyboardInterrupt:
        pass
    finally:
        node.destroy_node()
        rclpy.shutdown()

if __name__ == '__main__':
    main()
EOF
```

### Step 4: Create Vision Processing Node

```bash
# Create vision processing module
cat > ~/vla_project/src/vla_nodes/vla_nodes/vision_processor.py << 'EOF'
import rclpy
from rclpy.node import Node
from sensor_msgs.msg import Image
from vision_msgs.msg import Detection2DArray
from std_msgs.msg import String
from cv_bridge import CvBridge
import cv2
import numpy as np
import yaml
import os

class VisionProcessorNode(Node):
    def __init__(self):
        super().__init__('vision_processor')

        # Initialize OpenCV bridge
        self.cv_bridge = CvBridge()

        # Simple color-based object detection for demonstration
        self.object_colors = {
            'red_cup': ([0, 0, 150], [10, 10, 255]),  # BGR ranges
            'blue_bottle': ([100, 50, 50], [130, 100, 100]),
            'green_book': ([50, 100, 50], [100, 130, 100]),
            'white_paper': ([200, 200, 200], [255, 255, 255])
        }

        # Publishers
        self.detection_pub = self.create_publisher(Detection2DArray, 'object_detections', 10)
        self.debug_pub = self.create_publisher(Image, 'vision_debug', 10)

        # Subscribers
        self.image_sub = self.create_subscription(
            Image, 'camera/image_raw', self.image_callback, 10)
        self.command_sub = self.create_subscription(
            String, 'vision_commands', self.command_callback, 10)

        self.get_logger().info("Vision Processor Node initialized")

    def image_callback(self, msg):
        """Process incoming images"""
        try:
            # Convert ROS Image to OpenCV
            cv_image = self.cv_bridge.imgmsg_to_cv2(msg, desired_encoding='bgr8')
        except Exception as e:
            self.get_logger().error(f"Error converting image: {e}")
            return

        # Detect objects
        detections = self.detect_objects(cv_image)

        # Publish detections
        detection_msg = Detection2DArray()
        detection_msg.header = msg.header
        detection_msg.detections = detections
        self.detection_pub.publish(detection_msg)

        # Publish debug image
        debug_image = self.draw_detections(cv_image, detections)
        debug_msg = self.cv_bridge.cv2_to_imgmsg(debug_image, encoding='bgr8')
        debug_msg.header = msg.header
        self.debug_pub.publish(debug_msg)

    def detect_objects(self, image):
        """Detect objects in the image"""
        detections = []

        # Convert to HSV for better color detection
        hsv = cv2.cvtColor(image, cv2.COLOR_BGR2HSV)

        for obj_name, (lower, upper) in self.object_colors.items():
            # Create mask for object color
            lower_hsv = np.array([lower[2], lower[1], lower[0]])  # Convert BGR to HSV
            upper_hsv = np.array([upper[2], upper[1], upper[0]])

            # Adjust for HSV color space
            if lower_hsv[0] < 10 and upper_hsv[0] > 170:
                # Handle red color wrap-around in HSV
                mask1 = cv2.inRange(hsv, lower_hsv, np.array([179, upper_hsv[1], upper_hsv[2]]))
                mask2 = cv2.inRange(hsv, np.array([0, lower_hsv[1], lower_hsv[2]]), upper_hsv)
                mask = cv2.bitwise_or(mask1, mask2)
            else:
                mask = cv2.inRange(hsv, lower_hsv, upper_hsv)

            # Find contours
            contours, _ = cv2.findContours(mask, cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)

            for contour in contours:
                area = cv2.contourArea(contour)
                if area > 500:  # Minimum area threshold
                    # Get bounding box
                    x, y, w, h = cv2.boundingRect(contour)

                    # Create detection message (simplified)
                    detection = type('Detection', (), {})()
                    detection.id = obj_name
                    detection.x = x + w/2
                    detection.y = y + h/2
                    detection.width = w
                    detection.height = h
                    detection.confidence = 0.8  # Fixed for demo

                    detections.append(detection)

        return detections

    def draw_detections(self, image, detections):
        """Draw detection boxes on image for debugging"""
        result_image = image.copy()

        for detection in detections:
            x = int(detection.x - detection.width/2)
            y = int(detection.y - detection.height/2)
            w = int(detection.width)
            h = int(detection.height)

            cv2.rectangle(result_image, (x, y), (x + w, y + h), (0, 255, 0), 2)

        return result_image

    def command_callback(self, msg):
        """Handle vision commands"""
        command = msg.data
        self.get_logger().info(f"Vision command received: {command}")

def main(args=None):
    rclpy.init(args=args)
    node = VisionProcessorNode()

    try:
        rclpy.spin(node)
    except KeyboardInterrupt:
        pass
    finally:
        node.destroy_node()
        rclpy.shutdown()

if __name__ == '__main__':
    main()
EOF
```

### Step 5: Create Action Execution Node

```bash
# Create action execution module
cat > ~/vla_project/src/vla_nodes/vla_nodes/action_executor.py << 'EOF'
import rclpy
from rclpy.node import Node
from std_msgs.msg import String
from geometry_msgs.msg import PoseStamped
from nav_msgs.msg import Path
from rclpy.action import ActionClient
from move_base_msgs.action import MoveBase
from control_msgs.action import FollowJointTrajectory
from sensor_msgs.msg import JointState
import json

class ActionExecutorNode(Node):
    def __init__(self):
        super().__init__('action_executor')

        # Action clients
        self.nav_client = ActionClient(self, MoveBase, 'move_base')
        self.manipulation_client = ActionClient(self, FollowJointTrajectory, 'joint_trajectory_controller')

        # Publishers
        self.status_pub = self.create_publisher(String, 'action_status', 10)
        self.speech_pub = self.create_publisher(String, 'robot_speech', 10)

        # Subscribers
        self.plan_sub = self.create_subscription(
            String, 'cognitive_plans', self.plan_callback, 10)

        # Current robot state
        self.robot_state = {
            'location': 'unknown',
            'carrying_object': None,
            'battery_level': 100.0,
            'gripper_state': 'open'
        }

        self.get_logger().info("Action Executor Node initialized")

    def plan_callback(self, msg):
        """Handle incoming cognitive plans"""
        try:
            plan = json.loads(msg.data)
            self.get_logger().info(f"Received plan: {plan}")

            # Execute the plan
            self.execute_plan(plan)
        except json.JSONDecodeError:
            self.get_logger().error("Invalid JSON in plan message")

    def execute_plan(self, plan):
        """Execute a planned sequence of actions"""
        if 'actions' not in plan:
            self.get_logger().error("Invalid plan format")
            return

        actions = plan['actions']
        self.get_logger().info(f"Executing plan with {len(actions)} actions")

        for i, action in enumerate(actions):
            self.get_logger().info(f"Executing action {i+1}/{len(actions)}: {action}")

            # Publish execution status
            status_msg = String()
            status_msg.data = f"Executing action {i+1}/{len(actions)}: {action.get('description', action.get('action', 'unknown'))}"
            self.status_pub.publish(status_msg)

            # Execute the action
            success = self.execute_action(action)

            if not success:
                self.get_logger().error(f"Action execution failed: {action}")
                break

            # Small delay between actions for safety
            time.sleep(0.5)

        self.get_logger().info("Plan execution completed")

    def execute_action(self, action_data):
        """Execute a single action from the plan"""
        action_type = action_data['action']
        parameters = action_data.get('parameters', {})

        self.get_logger().info(f"Executing action: {action_type} with parameters: {parameters}")

        if action_type == 'move_to_location':
            return self.execute_navigation(parameters)
        elif action_type == 'pick_object':
            return self.execute_manipulation_pick(parameters)
        elif action_type == 'place_object':
            return self.execute_manipulation_place(parameters)
        elif action_type == 'detect_object':
            return self.execute_perception_detect(parameters)
        elif action_type == 'speak':
            return self.execute_communication_speak(parameters)
        else:
            self.get_logger().warn(f"Unknown action type: {action_type}")
            return False

    def execute_navigation(self, params):
        """Execute navigation action"""
        try:
            # Wait for action server
            if not self.nav_client.wait_for_server(timeout_sec=5.0):
                self.get_logger().error("Navigation server not available")
                return False

            # Create goal
            goal = MoveBase.Goal()

            # In a real implementation, you would look up the location coordinates
            # For demonstration, we'll use a simple mapping
            location_coords = {
                'kitchen': {'x': 1.0, 'y': 2.0, 'theta': 0.0},
                'living_room': {'x': 3.0, 'y': 1.0, 'theta': 1.57},
                'bedroom': {'x': 5.0, 'y': 3.0, 'theta': 3.14},
                'office': {'x': 2.0, 'y': 4.0, 'theta': -1.57}
            }

            location_name = params.get('location', 'unknown')
            if location_name in location_coords:
                coords = location_coords[location_name]
                goal.target_pose.header.frame_id = 'map'
                goal.target_pose.header.stamp = self.get_clock().now().to_msg()
                goal.target_pose.pose.position.x = coords['x']
                goal.target_pose.pose.position.y = coords['y']
                goal.target_pose.pose.position.z = 0.0

                # Convert theta to quaternion
                from math import sin, cos
                theta = coords['theta']
                goal.target_pose.pose.orientation.z = sin(theta / 2.0)
                goal.target_pose.pose.orientation.w = cos(theta / 2.0)
            else:
                self.get_logger().error(f"Unknown location: {location_name}")
                return False

            # Send goal (for demo, we'll just return True)
            # In a real implementation: self.nav_client.send_goal_async(goal)
            return True

        except Exception as e:
            self.get_logger().error(f"Navigation execution error: {e}")
            return False

    def execute_manipulation_pick(self, params):
        """Execute object pick action"""
        try:
            object_name = params.get('object', 'unknown')
            self.get_logger().info(f"Attempting to pick {object_name}")

            # In a real implementation, you would:
            # 1. Navigate to the object
            # 2. Detect the object using computer vision
            # 3. Plan grasp trajectory
            # 4. Execute grasp with manipulator

            # For this demo, we'll simulate the action
            # Update robot state to indicate carrying an object
            self.robot_state['carrying_object'] = object_name
            self.robot_state['gripper_state'] = 'closed'

            return True

        except Exception as e:
            self.get_logger().error(f"Pick execution error: {e}")
            return False

    def execute_manipulation_place(self, params):
        """Execute object place action"""
        try:
            object_name = params.get('object', self.robot_state.get('carrying_object', 'unknown'))
            location = params.get('location', 'unknown')

            self.get_logger().info(f"Attempting to place {object_name} at {location}")

            # In a real implementation, you would:
            # 1. Navigate to the target location
            # 2. Plan placement trajectory
            # 3. Execute placement with manipulator

            # For this demo, we'll simulate the action
            # Update robot state to indicate no longer carrying an object
            self.robot_state['carrying_object'] = None
            self.robot_state['gripper_state'] = 'open'

            return True

        except Exception as e:
            self.get_logger().error(f"Place execution error: {e}")
            return False

    def execute_perception_detect(self, params):
        """Execute object detection action"""
        try:
            object_name = params.get('object', 'unknown')
            self.get_logger().info(f"Attempting to detect {object_name}")

            # In a real implementation, you would trigger vision system
            # For this demo, we'll return True
            return True

        except Exception as e:
            self.get_logger().error(f"Detection execution error: {e}")
            return False

    def execute_communication_speak(self, params):
        """Execute speech action"""
        try:
            text = params.get('text', '')
            self.get_logger().info(f"Speaking: {text}")

            # Publish speech command
            speech_msg = String()
            speech_msg.data = text
            self.speech_pub.publish(speech_msg)

            return True

        except Exception as e:
            self.get_logger().error(f"Speech execution error: {e}")
            return False

def main(args=None):
    rclpy.init(args=args)
    node = ActionExecutorNode()

    try:
        rclpy.spin(node)
    except KeyboardInterrupt:
        pass
    finally:
        node.destroy_node()
        rclpy.shutdown()

if __name__ == '__main__':
    main()
EOF
```

## Running Your First VLA System

### Step 1: Build the ROS Package

```bash
cd ~/vla_project
source /opt/ros/humble/setup.bash
colcon build --packages-select vla_nodes
source install/setup.bash
```

### Step 2: Run the Complete VLA System

```bash
# Terminal 1: Launch voice processor
source ~/vla_project/install/setup.bash
ros2 run vla_nodes voice_processor

# Terminal 2: Launch planning module
source ~/vla_project/install/setup.bash
ros2 run vla_nodes planning_module

# Terminal 3: Launch vision processor
source ~/vla_project/install/setup.bash
ros2 run vla_nodes vision_processor

# Terminal 4: Launch action executor
source ~/vla_project/install/setup.bash
ros2 run vla_nodes action_executor
```

### Step 5: Test the System

```bash
# In another terminal, simulate a voice command
source ~/vla_project/install/setup.bash
echo "Move to the kitchen and pick up the red cup" | ros2 topic pub /voice_commands std_msgs/String "data: 'Move to the kitchen and pick up the red cup'"
```

## Basic Troubleshooting

### Common Issues and Solutions

#### Issue 1: OpenAI API Configuration
**Symptoms**: Planning module fails with API errors
**Solutions**:
1. Verify API key is correctly set in config file
2. Check internet connection
3. Verify OpenAI account has sufficient credits

#### Issue 2: Audio Processing Problems
**Symptoms**: Voice processor doesn't detect speech
**Solutions**:
1. Check microphone permissions: `pactl info`
2. Verify audio device is working: `arecord -l`
3. Test audio recording separately

#### Issue 3: ROS 2 Communication Issues
**Symptoms**: Nodes don't communicate with each other
**Solutions**:
1. Verify ROS 2 installation: `ros2 topic list`
2. Check if nodes are running: `ros2 node list`
3. Verify topic names match between publishers/subscribers

## Performance Optimization

### Resource Monitoring

```bash
# Monitor system resources
htop
nvidia-smi  # If using NVIDIA GPU
```

### ROS 2 Topic Monitoring

```bash
# Check topic rates
ros2 topic hz /voice_commands
ros2 topic hz /cognitive_plans
```

## Next Steps

After completing this quick start guide, you should have:

1. ✅ VLA system components running
2. ✅ Voice processing pipeline operational
3. ✅ LLM-based planning system working
4. ✅ Vision processing pipeline operational
5. ✅ Action execution system functional

Now you can proceed to explore more advanced features:

- Integrating with actual humanoid robot hardware
- Improving voice recognition accuracy
- Enhancing computer vision capabilities
- Adding more complex action sequences
- Implementing safety validation systems

## Resources

- [OpenAI API Documentation](https://platform.openai.com/docs/)
- [ROS 2 Documentation](https://docs.ros.org/)
- [Computer Vision Libraries](https://opencv.org/)
- [Speech Processing Libraries](https://github.com/wiseman/PyAudio)