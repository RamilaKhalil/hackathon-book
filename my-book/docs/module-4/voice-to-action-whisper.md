---
title: Voice-to-Action with Whisper
sidebar_position: 2
description: Implementing speech recognition and command interpretation using OpenAI Whisper
keywords: [Whisper, speech recognition, voice commands, AI, robotics, natural language]
---

# Voice-to-Action with Whisper

In this chapter, we'll explore how to implement voice-to-action systems using OpenAI's Whisper for speech recognition and natural language processing for command interpretation. This technology enables humanoid robots to understand and respond to spoken commands, making human-robot interaction more intuitive and natural.

## Overview of Voice-to-Action Systems

**Voice-to-Action** systems bridge the gap between natural human speech and robotic action execution. The system typically involves:

- **Speech Recognition**: Converting spoken language to text
- **Natural Language Understanding**: Interpreting the meaning of commands
- **Action Mapping**: Converting interpreted commands to robot actions
- **Feedback Generation**: Providing confirmation or error responses

## OpenAI Whisper for Speech Recognition

**Whisper** is OpenAI's automatic speech recognition (ASR) system trained on a large dataset of diverse audio. It provides excellent performance across multiple languages and accents.

### Installing Whisper
```bash
pip install openai-whisper
# Or for GPU acceleration
pip install openai-whisper[cuda]
```

### Basic Whisper Usage
```python
import whisper

# Load model (options: tiny, base, small, medium, large)
model = whisper.load_model("small")

# Transcribe audio
result = model.transcribe("path/to/audio.wav")
print(result["text"])
```

## Integrating Whisper with ROS 2

### Creating a Speech Recognition Node
```python
import rclpy
from rclpy.node import Node
import whisper
import numpy as np
import sounddevice as sd
from std_msgs.msg import String
from audio_common_msgs.msg import AudioData

class VoiceToActionNode(Node):
    def __init__(self):
        super().__init__('voice_to_action_node')

        # Initialize Whisper model
        self.model = whisper.load_model("small")

        # Audio buffer for continuous listening
        self.audio_buffer = []

        # Subscribe to audio input
        self.audio_sub = self.create_subscription(
            AudioData, '/audio_input', self.audio_callback, 10)

        # Publish recognized commands
        self.command_pub = self.create_publisher(
            String, '/voice_commands', 10)

        # Timer for processing audio chunks
        self.process_timer = self.create_timer(2.0, self.process_audio)

    def audio_callback(self, msg):
        # Add audio data to buffer
        audio_data = np.frombuffer(msg.data, dtype=np.int16)
        self.audio_buffer.extend(audio_data)

        # Limit buffer size to prevent overflow
        if len(self.audio_buffer) > 44100 * 5:  # 5 seconds at 44.1kHz
            self.audio_buffer = self.audio_buffer[-44100 * 2:]  # Keep last 2 seconds

    def process_audio(self):
        if len(self.audio_buffer) > 44100 * 0.5:  # At least 0.5 seconds of audio
            # Convert to appropriate format for Whisper
            audio_array = np.array(self.audio_buffer, dtype=np.float32)
            audio_array /= np.max(np.abs(audio_array))  # Normalize

            # Save temporary audio file for Whisper
            import tempfile
            import soundfile as sf

            with tempfile.NamedTemporaryFile(suffix='.wav', delete=False) as temp_file:
                sf.write(temp_file.name, audio_array, 16000)  # Whisper expects 16kHz

                # Transcribe the audio
                result = self.model.transcribe(temp_file.name)
                recognized_text = result["text"].strip()

                if recognized_text:  # Only publish if we got text
                    self.get_logger().info(f"Recognized: {recognized_text}")

                    # Publish the recognized command
                    cmd_msg = String()
                    cmd_msg.data = recognized_text
                    self.command_pub.publish(cmd_msg)

                    # Clear buffer after processing
                    self.audio_buffer = []
```

## Natural Language Command Processing

### Command Parser
```python
import re
from dataclasses import dataclass
from typing import Optional, Dict, Any

@dataclass
class RobotCommand:
    action: str
    parameters: Dict[str, Any]
    confidence: float

class CommandInterpreter:
    def __init__(self):
        # Define command patterns
        self.command_patterns = {
            'move': [
                r'move (?P<direction>forward|backward|left|right) (?P<distance>[\d.]+) meters?',
                r'go (?P<direction>forward|backward|left|right) (?P<distance>[\d.]+) meters?',
                r'walk (?P<direction>forward|backward|left|right) (?P<distance>[\d.]+) meters?',
            ],
            'turn': [
                r'turn (?P<direction>left|right) (?P<angle>[\d.]+) degrees?',
                r'rotate (?P<direction>left|right) (?P<angle>[\d.]+) degrees?',
                r'pivot (?P<direction>left|right) (?P<angle>[\d.]+) degrees?',
            ],
            'arm': [
                r'raise (?P<arm>left|right) arm',
                r'lift (?P<arm>left|right) arm',
                r'move (?P<arm>left|right) arm (?P<position>up|down|forward|back)',
            ],
            'stop': [
                r'stop',
                r'freeze',
                r'hold position',
            ],
            'greet': [
                r'hello',
                r'hi',
                r'greetings',
                r'say hello',
            ],
            'follow': [
                r'follow me',
                r'come with me',
                r'follow (?P<target>.+)',
            ],
        }

    def parse_command(self, text: str) -> Optional[RobotCommand]:
        text_lower = text.lower().strip()

        for action, patterns in self.command_patterns.items():
            for pattern in patterns:
                match = re.search(pattern, text_lower)
                if match:
                    return RobotCommand(
                        action=action,
                        parameters=match.groupdict(),
                        confidence=0.9  # High confidence for pattern match
                    )

        # If no pattern matches, return None
        return None
```

## Audio Capture and Processing

### Audio Input Node
```python
import rclpy
from rclpy.node import Node
import pyaudio
import numpy as np
from audio_common_msgs.msg import AudioData

class AudioInputNode(Node):
    def __init__(self):
        super().__init__('audio_input_node')

        # Audio parameters
        self.rate = 16000  # Whisper expects 16kHz
        self.chunk = 1024
        self.format = pyaudio.paInt16
        self.channels = 1

        # Publisher for audio data
        self.audio_pub = self.create_publisher(
            AudioData, '/audio_input', 10)

        # Initialize PyAudio
        self.audio = pyaudio.PyAudio()

        # Start audio stream
        self.stream = self.audio.open(
            format=self.format,
            channels=self.channels,
            rate=self.rate,
            input=True,
            frames_per_buffer=self.chunk,
            stream_callback=self.audio_callback
        )

        self.get_logger().info("Audio input node started")

    def audio_callback(self, in_data, frame_count, time_info, status):
        # Publish audio data
        audio_msg = AudioData()
        audio_msg.data = in_data
        self.audio_pub.publish(audio_msg)

        return (None, pyaudio.paContinue)

    def destroy_node(self):
        super().destroy_node()
        self.stream.stop_stream()
        self.stream.close()
        self.audio.terminate()
```

## Voice Command Execution Pipeline

### Complete Voice-to-Action System
```python
class VoiceActionSystem(Node):
    def __init__(self):
        super().__init__('voice_action_system')

        # Initialize components
        self.whisper_model = whisper.load_model("small")
        self.command_interpreter = CommandInterpreter()

        # Audio buffer
        self.audio_buffer = []

        # Subscriptions and publishers
        self.audio_sub = self.create_subscription(
            AudioData, '/audio_input', self.audio_callback, 10)

        self.command_pub = self.create_publisher(
            String, '/parsed_commands', 10)

        self.robot_cmd_pub = self.create_publisher(
            String, '/robot_commands', 10)

        # Timer for processing
        self.process_timer = self.create_timer(2.0, self.process_audio)

        # Voice activity detection threshold
        self.vad_threshold = 0.01

    def audio_callback(self, msg):
        # Convert audio data to numpy array
        audio_data = np.frombuffer(msg.data, dtype=np.int16).astype(np.float32)
        audio_data /= 32768.0  # Normalize to [-1, 1]

        # Voice activity detection
        if np.max(np.abs(audio_data)) > self.vad_threshold:
            self.audio_buffer.extend(audio_data)

        # Limit buffer size
        max_buffer_size = int(16000 * 3)  # 3 seconds at 16kHz
        if len(self.audio_buffer) > max_buffer_size:
            self.audio_buffer = self.audio_buffer[-int(16000 * 2):]  # Keep last 2 seconds

    def process_audio(self):
        if len(self.audio_buffer) > int(16000 * 0.5):  # At least 0.5 seconds
            # Convert buffer to appropriate format
            audio_array = np.array(self.audio_buffer, dtype=np.float32)

            # Transcribe using Whisper
            # For Whisper, we need to save to temporary file or use in-memory processing
            import tempfile
            import soundfile as sf

            with tempfile.NamedTemporaryFile(suffix='.wav', delete=False) as temp_file:
                sf.write(temp_file.name, audio_array, 16000)

                try:
                    result = self.model.transcribe(temp_file.name)
                    recognized_text = result["text"].strip()

                    if recognized_text and len(recognized_text) > 3:  # Filter out short noise
                        self.get_logger().info(f"Recognized: {recognized_text}")

                        # Interpret the command
                        command = self.command_interpreter.parse_command(recognized_text)
                        if command:
                            self.get_logger().info(f"Parsed command: {command}")

                            # Publish parsed command
                            cmd_msg = String()
                            cmd_msg.data = f"{command.action} {command.parameters}"
                            self.command_pub.publish(cmd_msg)

                            # Execute robot command
                            self.execute_robot_command(command)

                        # Clear buffer after successful processing
                        self.audio_buffer = []

                except Exception as e:
                    self.get_logger().error(f"Whisper transcription error: {e}")

    def execute_robot_command(self, command: RobotCommand):
        """Execute the parsed command on the robot"""
        if command.action == 'move':
            # Publish move command to robot controller
            cmd_msg = String()
            cmd_msg.data = f"move_{command.parameters.get('direction', 'forward')}_{command.parameters.get('distance', '1.0')}"
            self.robot_cmd_pub.publish(cmd_msg)
        elif command.action == 'turn':
            # Publish turn command
            cmd_msg = String()
            cmd_msg.data = f"turn_{command.parameters.get('direction', 'left')}_{command.parameters.get('angle', '90')}"
            self.robot_cmd_pub.publish(cmd_msg)
        # Add more command types as needed
```

## Performance Optimization

### Real-time Processing Considerations
- **Model Selection**: Use smaller Whisper models for real-time applications
- **Audio Preprocessing**: Implement voice activity detection to reduce processing load
- **Batch Processing**: Process audio in chunks to balance latency and accuracy
- **GPU Acceleration**: Utilize GPU for faster Whisper inference

### Optimized Whisper Usage
```python
class OptimizedWhisperNode(Node):
    def __init__(self):
        super().__init__('optimized_whisper_node')

        # Use smaller model for faster processing
        self.model = whisper.load_model("tiny")

        # Enable GPU if available
        import torch
        if torch.cuda.is_available():
            self.model = self.model.cuda()
            self.get_logger().info("Using GPU for Whisper processing")

        # Configure for faster processing
        self.options = whisper.DecodingOptions(
            language='en',
            without_timestamps=True,
            fp16=torch.cuda.is_available()
        )
```

## Integration with Humanoid Robot Control

### Command Mapping to Robot Actions
```python
class RobotCommandMapper(Node):
    def __init__(self):
        super().__init__('robot_command_mapper')

        # Subscribe to parsed voice commands
        self.voice_cmd_sub = self.create_subscription(
            String, '/parsed_commands', self.voice_cmd_callback, 10)

        # Robot control publishers
        self.cmd_vel_pub = self.create_publisher(
            Twist, '/cmd_vel', 10)
        self.joint_cmd_pub = self.create_publisher(
            JointState, '/joint_commands', 10)

    def voice_cmd_callback(self, msg):
        command_str = msg.data
        # Parse and execute robot-specific commands
        self.execute_command(command_str)

    def execute_command(self, command_str):
        # Map voice commands to robot actions
        if 'move forward' in command_str:
            self.move_forward()
        elif 'turn left' in command_str:
            self.turn_left()
        elif 'raise right arm' in command_str:
            self.raise_arm('right')
        # Add more mappings as needed
```

## Best Practices

1. **Noise Reduction**: Implement audio preprocessing to reduce background noise
2. **Context Awareness**: Consider conversation context for better command interpretation
3. **Feedback Mechanisms**: Provide audio/visual feedback when commands are recognized
4. **Error Handling**: Gracefully handle unrecognized or ambiguous commands
5. **Privacy**: Implement privacy controls for audio processing
6. **Latency**: Optimize for low-latency response to maintain natural interaction

## Summary

In this chapter, you've learned about implementing voice-to-action systems:
- Using OpenAI Whisper for speech recognition
- Processing and interpreting natural language commands
- Integrating audio capture with ROS 2
- Mapping voice commands to robot actions
- Optimizing for real-time performance

These capabilities enable humanoid robots to understand and respond to spoken commands, making human-robot interaction more intuitive. In the next chapter, we'll explore cognitive planning using large language models.