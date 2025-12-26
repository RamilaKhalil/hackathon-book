---
title: Simulating Physics, Gravity, and Collisions in Gazebo
sidebar_position: 2
description: Understanding physics simulation in Gazebo for humanoid robotics applications
keywords: [gazebo, physics, gravity, collisions, simulation, robotics, sdf]
---

# Simulating Physics, Gravity, and Collisions in Gazebo

In this chapter, we'll explore the fundamentals of physics simulation in Gazebo. Understanding these concepts is crucial for creating realistic robot environments and testing humanoid robotics applications in simulation.

## Gazebo Physics Engine Overview

Gazebo uses a physics engine to simulate the motion and interaction of objects in a 3D environment. The physics engine handles:
- Gravity and its effects on objects
- Collision detection between objects
- Joint constraints and forces
- Material properties and friction

### Available Physics Engines

Gazebo supports multiple physics engines, including:
- **ODE (Open Dynamics Engine)**: Default physics engine, suitable for most applications
- **Bullet**: Good for complex collision scenarios
- **DART**: Advanced physics simulation with better stability

## Setting Up Physics in World Files

Physics properties are configured in SDF (Simulation Description Format) world files. Here's a basic example:

```xml
<?xml version="1.0"?>
<sdf version="1.7">
  <world name="physics_example">
    <!-- Physics engine configuration -->
    <physics type="ode">
      <max_step_size>0.001</max_step_size>
      <real_time_factor>1</real_time_factor>
      <real_time_update_rate>1000</real_time_update_rate>
      <gravity>0 0 -9.8</gravity>
    </physics>

    <!-- Models and objects -->
    <include>
      <uri>model://ground_plane</uri>
    </include>

    <include>
      <uri>model://sun</uri>
    </include>

    <!-- A simple box model -->
    <model name="box">
      <pose>0 0 0.5 0 0 0</pose>
      <link name="link">
        <collision name="collision">
          <geometry>
            <box>
              <size>1 1 1</size>
            </box>
          </geometry>
        </collision>
        <visual name="visual">
          <geometry>
            <box>
              <size>1 1 1</size>
            </box>
          </geometry>
        </visual>
        <inertial>
          <mass>1.0</mass>
          <inertia>
            <ixx>0.166667</ixx>
            <ixy>0</ixy>
            <ixz>0</ixz>
            <iyy>0.166667</iyy>
            <iyz>0</iyz>
            <izz>0.166667</izz>
          </inertia>
        </inertial>
      </link>
    </model>
  </world>
</sdf>
```

## Gravity Configuration

Gravity is a fundamental aspect of physics simulation. In Gazebo, gravity is defined as a vector in the world frame (x, y, z) in m/s²:

```xml
<gravity>0 0 -9.8</gravity>
```

This represents Earth's gravity (9.8 m/s²) pointing in the negative Z direction (downward).

### Custom Gravity Examples

```xml
<!-- Lunar gravity (1/6 of Earth's) -->
<gravity>0 0 -1.63</gravity>

<!-- No gravity -->
<gravity>0 0 0</gravity>

<!-- Different direction (e.g., for tilted worlds) -->
<gravity>-2.5 0 -8.0</gravity>
```

## Collision Detection

Collision detection is essential for realistic physics simulation. Gazebo uses collision elements to determine when objects interact:

```xml
<collision name="collision">
  <geometry>
    <box>
      <size>0.5 0.5 0.5</size>
    </box>
  </geometry>
  <!-- Surface properties -->
  <surface>
    <friction>
      <ode>
        <mu>1.0</mu>
        <mu2>1.0</mu2>
      </ode>
    </friction>
    <bounce>
      <restitution_coefficient>0.1</restitution_coefficient>
      <threshold>100000</threshold>
    </bounce>
    <contact>
      <ode>
        <soft_cfm>0</soft_cfm>
        <soft_erp>0.2</soft_erp>
        <kp>10000000</kp>
        <kd>1</kd>
        <max_vel>0.01</max_vel>
        <min_depth>0</min_depth>
      </ode>
    </contact>
  </surface>
</collision>
```

## Practical Example: Simple Physics Scene

Let's create a more complex example with multiple objects and different physics properties:

```xml
<?xml version="1.0"?>
<sdf version="1.7">
  <world name="complex_physics">
    <physics type="ode">
      <max_step_size>0.001</max_step_size>
      <real_time_factor>1</real_time_factor>
      <real_time_update_rate>1000</real_time_update_rate>
      <gravity>0 0 -9.8</gravity>
    </physics>

    <include>
      <uri>model://ground_plane</uri>
    </include>

    <include>
      <uri>model://sun</uri>
    </include>

    <!-- A bouncy ball -->
    <model name="bouncy_ball">
      <pose>2 0 2 0 0 0</pose>
      <link name="link">
        <collision name="collision">
          <geometry>
            <sphere>
              <radius>0.1</radius>
            </sphere>
          </geometry>
          <surface>
            <bounce>
              <restitution_coefficient>0.8</restitution_coefficient>
              <threshold>100000</threshold>
            </bounce>
          </surface>
        </collision>
        <visual name="visual">
          <geometry>
            <sphere>
              <radius>0.1</radius>
            </sphere>
          </geometry>
          <material>
            <ambient>1 0 0 1</ambient>
            <diffuse>1 0 0 1</diffuse>
          </material>
        </visual>
        <inertial>
          <mass>0.1</mass>
          <inertia>
            <ixx>0.0004</ixx>
            <ixy>0</ixy>
            <ixz>0</ixz>
            <iyy>0.0004</iyy>
            <iyz>0</iyz>
            <izz>0.0004</izz>
          </inertia>
        </inertial>
      </link>
    </model>

    <!-- A box with high friction -->
    <model name="high_friction_box">
      <pose>-2 0 1 0 0 0</pose>
      <link name="link">
        <collision name="collision">
          <geometry>
            <box>
              <size>0.5 0.5 0.5</size>
            </box>
          </geometry>
          <surface>
            <friction>
              <ode>
                <mu>2.0</mu>
                <mu2>2.0</mu2>
              </ode>
            </friction>
          </surface>
        </collision>
        <visual name="visual">
          <geometry>
            <box>
              <size>0.5 0.5 0.5</size>
            </box>
          </geometry>
          <material>
            <ambient>0 0 1 1</ambient>
            <diffuse>0 0 1 1</diffuse>
          </material>
        </visual>
        <inertial>
          <mass>1.0</mass>
          <inertia>
            <ixx>0.083333</ixx>
            <ixy>0</ixy>
            <ixz>0</ixz>
            <iyy>0.083333</iyy>
            <iyz>0</iyz>
            <izz>0.083333</izz>
          </inertia>
        </inertial>
      </link>
    </model>
  </world>
</sdf>
```

## Humanoid Robot Physics Considerations

When simulating humanoid robots, special attention must be paid to:

1. **Joint Limits**: Ensure joints have realistic limits
2. **Inertial Properties**: Accurate mass distribution is crucial
3. **Contact Stability**: Proper friction and contact parameters
4. **Balance**: Realistic center of mass positioning

### Example: Humanoid Joint Configuration

```xml
<joint name="left_knee" type="revolute">
  <parent>left_thigh</parent>
  <child>left_shin</child>
  <pose>0 0 -0.5 0 0 0</pose>
  <axis>
    <xyz>1 0 0</xyz>
    <limit>
      <lower>-2.094</lower>  <!-- -120 degrees -->
      <upper>0.785</upper>   <!-- 45 degrees -->
      <effort>100</effort>
      <velocity>3</velocity>
    </limit>
    <dynamics>
      <damping>1.0</damping>
      <friction>0.1</friction>
    </dynamics>
  </axis>
</joint>
```

## Best Practices for Physics Simulation

1. **Time Step**: Use appropriate time steps (typically 0.001s) for stability
2. **Real-time Factor**: Balance simulation speed with accuracy
3. **Collision Meshes**: Use simplified meshes for collision detection
4. **Inertial Properties**: Calculate accurate inertial tensors
5. **Parameter Tuning**: Test and adjust physics parameters iteratively

## Summary

In this chapter, you've learned about physics simulation in Gazebo:
- How to configure physics engines and gravity
- Collision detection and surface properties
- Practical examples of physics configurations
- Considerations for humanoid robot simulation

These concepts form the foundation for realistic simulation environments. In the next chapter, we'll explore high-fidelity rendering and human-robot interaction in Unity.

For more detailed information about physics simulation in Gazebo, please refer to the [official Gazebo documentation](https://gazebosim.org/docs).