# Module 3: Isaac Module - Quick Start Guide

## Overview

This quick start guide will help you set up and run the NVIDIA Isaac ecosystem including Isaac Sim, Isaac ROS, and Nav2 for humanoid robotics applications. Follow these steps to get your Isaac-based robot system running quickly.

## Prerequisites

### Hardware Requirements
- NVIDIA GPU with RTX support (recommended: RTX 3080 or higher)
- 12GB+ VRAM for optimal performance
- CUDA-compatible GPU driver installed

### Software Requirements
- Ubuntu 22.04 LTS
- ROS 2 Humble Hawksbill
- Docker and NVIDIA Container Toolkit
- CUDA 11.8 or higher

## Installation Steps

### Step 1: Install NVIDIA GPU Drivers and CUDA

```bash
# Update system packages
sudo apt update && sudo apt upgrade -y

# Install NVIDIA drivers
sudo apt install nvidia-driver-535 nvidia-utils-535 -y

# Install CUDA toolkit
wget https://developer.download.nvidia.com/compute/cuda/12.3.0/local_installers/cuda_12.3.0_545.23.06_linux.run
sudo sh cuda_12.3.0_545.23.06_linux.run

# Add CUDA to PATH (add to ~/.bashrc)
echo 'export PATH=/usr/local/cuda/bin:$PATH' >> ~/.bashrc
echo 'export LD_LIBRARY_PATH=/usr/local/cuda/lib64:$LD_LIBRARY_PATH' >> ~/.bashrc
source ~/.bashrc
```

### Step 2: Install Docker and NVIDIA Container Toolkit

```bash
# Install Docker
sudo apt install docker.io -y
sudo usermod -aG docker $USER

# Install NVIDIA Container Toolkit
distribution=$(. /etc/os-release;echo $ID$VERSION_ID)
curl -s -L https://nvidia.github.io/nvidia-docker/gpgkey | sudo apt-key add -
curl -s -L https://nvidia.github.io/nvidia-docker/$distribution/nvidia-docker.list | sudo tee /etc/apt/sources.list.d/nvidia-docker.list

sudo apt update
sudo apt install -y nvidia-container-toolkit
sudo nvidia-ctk runtime configure --runtime=docker
sudo systemctl restart docker
```

### Step 3: Install Isaac Sim

```bash
# Download Isaac Sim from NVIDIA Developer website
# Follow the installation guide at: https://docs.omniverse.nvidia.com/isaacsim/latest/installation_guide/index.html

# Verify installation
python -c "import omni; print('Isaac Sim is ready!')"
```

### Step 4: Install Isaac ROS Packages

```bash
# Create ROS workspace
mkdir -p ~/isaac_ros_ws/src
cd ~/isaac_ros_ws

# Clone Isaac ROS repositories
git clone -b ros2 https://github.com/NVIDIA-ISAAC-ROS/isaac_ros_visual_slam.git src/isaac_ros_visual_slam
git clone -b ros2 https://github.com/NVIDIA-ISAAC-ROS/isaac_ros_stereo_image_proc.git src/isaac_ros_stereo_image_proc
git clone -b ros2 https://github.com/NVIDIA-ISAAC-ROS/isaac_ros_image_pipeline.git src/isaac_ros_image_pipeline
git clone -b ros2 https://github.com/NVIDIA-ISAAC-ROS/isaac_ros_common.git src/isaac_ros_common

# Install dependencies
rosdep install --from-paths src --ignore-src -r -y

# Build the workspace
colcon build --symlink-install
source install/setup.bash
```

### Step 5: Install Nav2

```bash
# Install Nav2 packages
sudo apt install ros-humble-navigation2 ros-humble-nav2-bringup -y

# Verify installation
ros2 launch nav2_bringup navigation_launch.py use_sim_time:=false
```

## Basic Setup and Configuration

### Step 1: Set Up Isaac Sim Environment

```bash
# Launch Isaac Sim
isaac-sim

# Create a basic scene with the following Python script
# basic_scene.py
import omni
from omni.isaac.core import World
from omni.isaac.core.utils.stage import add_reference_to_stage
from omni.isaac.core.utils.prims import create_prim

# Initialize the world
world = World(stage_units_in_meters=1.0)

# Add a ground plane
create_prim(
    prim_path="/World/GroundPlane",
    prim_type="Plane",
    position=[0, 0, 0],
    scale=[10, 10, 1]
)

# Add lighting
create_prim(
    prim_path="/World/Light",
    prim_type="DistantLight",
    position=[0, 0, 5],
    attributes={"color": [0.9, 0.9, 0.9], "intensity": 3000}
)

# Reset the world to see the changes
world.reset()
```

### Step 2: Configure Isaac ROS Perception Pipeline

```bash
# Create a launch file for perception
# perception_pipeline.launch.py
from launch import LaunchDescription
from launch.actions import DeclareLaunchArgument
from launch.substitutions import LaunchConfiguration
from launch_ros.actions import Node

def generate_launch_description():
    use_sim_time = DeclareLaunchArgument(
        'use_sim_time',
        default_value='false',
        description='Use simulation time'
    )

    # Isaac ROS Visual SLAM node
    visual_slam_node = Node(
        package='isaac_ros_visual_slam',
        executable='visual_slam_node',
        parameters=[{
            'use_sim_time': LaunchConfiguration('use_sim_time'),
            'enable_occupancy_map': True,
            'occupancy_map_width': 20.0,
            'occupancy_map_height': 20.0,
        }],
        remappings=[
            ('/visual_slam/camera/left/image_rect', '/camera/left/image_rect'),
            ('/visual_slam/camera/right/image_rect', '/camera/right/image_rect'),
            ('/visual_slam/imu', '/imu/data'),
        ]
    )

    # Isaac ROS Stereo Image Proc
    stereo_rectify_node = Node(
        package='isaac_ros_stereo_image_proc',
        executable='isaac_ros_stereo_rectify_node',
        parameters=[{
            'use_sim_time': LaunchConfiguration('use_sim_time'),
            'width': 640,
            'height': 480,
        }]
    )

    return LaunchDescription([
        use_sim_time,
        visual_slam_node,
        stereo_rectify_node
    ])
```

### Step 3: Configure Nav2 for Humanoid Navigation

```bash
# Create Nav2 configuration for humanoid robots
# config/humanoid_nav2_params.yaml
amcl:
  ros__parameters:
    use_sim_time: false
    alpha1: 0.2
    alpha2: 0.2
    alpha3: 0.2
    alpha4: 0.2
    alpha5: 0.2
    base_frame_id: "base_link"
    global_frame_id: "map"
    odom_frame_id: "odom"
    scan_topic: "/scan"
    initial_pose:
      x: 0.0
      y: 0.0
      z: 0.0
      yaw: 0.0

controller_server:
  ros__parameters:
    use_sim_time: false
    controller_frequency: 20.0
    min_x_velocity_threshold: 0.001
    min_y_velocity_threshold: 0.5
    min_theta_velocity_threshold: 0.001
    progress_checker_plugin: "progress_checker"
    goal_checker_plugin: "goal_checker"
    controller_plugins: ["FollowPath"]

    FollowPath:
      plugin: "dwb_core::DWBLocalPlanner"
      debug_trajectory_details: True
      min_vel_x: 0.0
      min_vel_y: 0.0
      max_vel_x: 0.3  # Reduced for humanoid stability
      max_vel_y: 0.0
      max_vel_theta: 0.2  # Slower rotation for balance
      min_speed_xy: 0.0
      max_speed_xy: 0.3
      acc_lim_x: 1.0
      acc_lim_y: 0.0
      acc_lim_theta: 1.5
      decel_lim_x: -1.0
      decel_lim_y: 0.0
      decel_lim_theta: -1.5
      vx_samples: 10
      vy_samples: 0
      vtheta_samples: 20
      sim_time: 2.0
      linear_granularity: 0.1
      angular_granularity: 0.05
      transform_tolerance: 0.2
      xy_goal_tolerance: 0.3
      yaw_goal_tolerance: 0.2
      stateful: True
```

## Running Your First Isaac System

### Step 1: Launch Isaac Sim with a Humanoid Robot

```bash
# Run the Isaac Sim with your basic scene
# In Isaac Sim, run the basic_scene.py script
```

### Step 2: Launch Isaac ROS Perception

```bash
# Source your ROS workspace
source ~/isaac_ros_ws/install/setup.bash

# Launch the perception pipeline
ros2 launch your_package perception_pipeline.launch.py
```

### Step 3: Launch Navigation Stack

```bash
# Launch the navigation stack with humanoid configuration
ros2 launch nav2_bringup navigation_launch.py \
  params_file:=~/isaac_ros_ws/src/your_package/config/humanoid_nav2_params.yaml
```

### Step 4: Send Navigation Commands

```bash
# In another terminal, use RViz or command line to send navigation goals
# Using command line:
ros2 run nav2_msgs action_client --goal_pose --x 2.0 --y 2.0 --z 0.0 --w 1.0
```

## Basic Troubleshooting

### Common Issues and Solutions

#### Issue 1: GPU Memory Problems
**Symptoms**: Isaac Sim crashes or Isaac ROS nodes fail with CUDA errors
**Solutions**:
1. Check GPU memory usage: `nvidia-smi`
2. Reduce image resolution in Isaac ROS nodes
3. Close other GPU-intensive applications
4. Increase system swap space if needed

#### Issue 2: Perception Pipeline Not Working
**Symptoms**: No SLAM output, empty point clouds
**Solutions**:
1. Verify camera calibration
2. Check sensor topics are publishing: `ros2 topic echo /camera/left/image_rect`
3. Ensure proper TF frames exist: `ros2 run tf2_tools view_frames`
4. Check Isaac ROS node status: `ros2 component list`

#### Issue 3: Navigation Not Working
**Symptoms**: Robot doesn't move, navigation fails frequently
**Solutions**:
1. Verify localization: Check AMCL pose
2. Ensure proper costmap configuration
3. Check robot footprint parameters
4. Validate sensor data quality

## Performance Optimization

### GPU Utilization Check

```bash
# Monitor GPU usage
watch -n 1 nvidia-smi
```

### ROS2 Topic Rate Check

```bash
# Check topic rates
ros2 topic hz /visual_slam/pose
ros2 topic hz /scan
```

## Next Steps

After completing this quick start guide, you should have:

1. ✅ Isaac Sim running with a basic scene
2. ✅ Isaac ROS perception pipeline operational
3. ✅ Nav2 navigation stack configured for humanoid robots
4. ✅ Basic navigation commands working

Now you can proceed to explore more advanced features:

- Creating custom USD assets for humanoid robots
- Implementing footstep planning for bipedal locomotion
- Integrating perception data with navigation
- Building complete autonomous humanoid systems

## Resources

- [Isaac Sim Documentation](https://docs.omniverse.nvidia.com/isaacsim/latest/isaacsim_guide.html)
- [Isaac ROS Documentation](https://nvidia-isaac-ros.github.io/)
- [Nav2 Documentation](https://navigation.ros.org/)
- [ROS 2 Documentation](https://docs.ros.org/)