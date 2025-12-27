---
title: Cognitive Planning with Large Language Models
sidebar_position: 3
description: Using LLMs for high-level task planning and reasoning in humanoid robotics
keywords: [LLM, large language model, cognitive planning, task planning, AI, robotics, reasoning]
---

# Cognitive Planning with Large Language Models

In this chapter, we'll explore how to use Large Language Models (LLMs) for cognitive planning in humanoid robotics. LLMs can decompose high-level goals into executable action sequences, enabling robots to perform complex tasks through natural language interaction and sophisticated reasoning.

## Overview of LLM-Based Cognitive Planning

**Cognitive Planning** with LLMs involves using artificial intelligence to understand high-level goals and generate detailed action plans. This approach enables humanoid robots to:

- Interpret complex natural language commands
- Decompose tasks into primitive actions
- Reason about object affordances and spatial relationships
- Handle unexpected situations through replanning
- Learn from interaction and improve over time

## LLM Integration Architecture

### Core Components
- **Natural Language Interface**: Parses high-level commands
- **Task Decomposer**: Breaks down tasks into subtasks
- **Action Planner**: Maps subtasks to executable actions
- **World Model**: Maintains knowledge about the environment
- **Execution Monitor**: Tracks plan execution and handles failures

### Example Architecture
```python
import rclpy
from rclpy.node import Node
from std_msgs.msg import String
from geometry_msgs.msg import Pose
from humanoid_msgs.msg import TaskPlan, TaskStep

class CognitivePlannerNode(Node):
    def __init__(self):
        super().__init__('cognitive_planner')

        # LLM client (using OpenAI API as example)
        import openai
        self.openai_client = openai.OpenAI(api_key='your-api-key')

        # Subscriptions and publishers
        self.goal_sub = self.create_subscription(
            String, '/high_level_goals', self.goal_callback, 10)

        self.task_plan_pub = self.create_publisher(
            TaskPlan, '/task_plan', 10)

        self.feedback_pub = self.create_publisher(
            String, '/planning_feedback', 10)

        # World model and object database
        self.world_model = WorldModel()
        self.object_database = ObjectDatabase()

    def goal_callback(self, msg):
        """Process high-level goal and generate task plan"""
        goal_description = msg.data
        self.get_logger().info(f"Received goal: {goal_description}")

        # Generate task plan using LLM
        task_plan = self.generate_task_plan(goal_description)

        if task_plan:
            self.task_plan_pub.publish(task_plan)
            self.get_logger().info("Published task plan")
        else:
            feedback_msg = String()
            feedback_msg.data = f"Failed to generate plan for goal: {goal_description}"
            self.feedback_pub.publish(feedback_msg)

    def generate_task_plan(self, goal_description):
        """Use LLM to generate detailed task plan"""
        # Construct prompt with context
        prompt = self.construct_planning_prompt(goal_description)

        try:
            response = self.openai_client.chat.completions.create(
                model="gpt-4-turbo",  # or gpt-3.5-turbo for faster responses
                messages=[
                    {"role": "system", "content": self.get_system_prompt()},
                    {"role": "user", "content": prompt}
                ],
                temperature=0.1,  # Low temperature for consistent planning
                max_tokens=1000,
                response_format={"type": "json_object"}  # Request JSON output
            )

            # Parse the response
            plan_json = response.choices[0].message.content
            task_plan = self.parse_plan_json(plan_json)

            return task_plan

        except Exception as e:
            self.get_logger().error(f"LLM planning error: {e}")
            return None
```

## Task Decomposition with LLMs

### Planning Prompt Engineering
```python
def construct_planning_prompt(self, goal_description):
    """Construct detailed prompt for LLM-based planning"""

    # Current world state
    current_state = self.world_model.get_current_state()

    # Available actions
    available_actions = self.get_available_actions()

    # Object affordances
    object_info = self.object_database.get_object_info()

    prompt = f"""
    You are an expert task planner for a humanoid robot. Your goal is to decompose high-level commands into executable action sequences.

    Current world state:
    {current_state}

    Available robot capabilities:
    {available_actions}

    Object information:
    {object_info}

    High-level goal: {goal_description}

    Please generate a detailed task plan in JSON format with the following structure:
    {{
        "goal": "original goal description",
        "plan_steps": [
            {{
                "step_id": 0,
                "action": "action_name",
                "parameters": {{"param1": "value1", "param2": "value2"}},
                "description": "Human-readable description",
                "preconditions": ["condition1", "condition2"],
                "expected_outcomes": ["outcome1", "outcome2"]
            }}
        ],
        "estimated_duration": "time_estimate",
        "potential_obstacles": ["obstacle1", "obstacle2"]
    }}

    The plan should be detailed, executable, and consider the robot's physical constraints and the environment.
    """

    return prompt

def get_system_prompt(self):
    """System prompt to guide LLM behavior"""
    return """
    You are an expert cognitive planner for humanoid robots. Your role is to decompose high-level goals into detailed, executable action sequences.

    Guidelines:
    1. Always consider the physical constraints of a humanoid robot
    2. Include preconditions that must be met before each action
    3. Specify expected outcomes for monitoring execution
    4. Consider safety and stability throughout the plan
    5. Break complex tasks into simple, executable steps
    6. Account for object affordances and spatial relationships
    7. Include error recovery considerations where appropriate
    """
```

## World Model Integration

### Maintaining World State
```python
class WorldModel:
    def __init__(self):
        self.objects = {}  # Object poses, properties
        self.rooms = {}    # Room layouts
        self.robot_pose = Pose()
        self.navigation_map = None

    def update_object_pose(self, object_id, pose):
        """Update object pose from perception system"""
        if object_id not in self.objects:
            self.objects[object_id] = {}
        self.objects[object_id]['pose'] = pose
        self.objects[object_id]['last_seen'] = self.get_current_time()

    def get_reachable_objects(self, robot_pose, max_distance=2.0):
        """Get objects within reach of the robot"""
        reachable = []
        for obj_id, obj_data in self.objects.items():
            distance = self.calculate_distance(robot_pose, obj_data['pose'])
            if distance <= max_distance:
                reachable.append(obj_id)
        return reachable

    def get_current_state(self):
        """Get current world state as string for LLM context"""
        state_str = f"""
        Robot pose: {self.robot_pose}
        Objects in environment: {list(self.objects.keys())}
        Available rooms: {list(self.rooms.keys())}
        Robot capabilities: [navigation, manipulation, perception]
        """
        return state_str
```

## Object Database and Affordances

### Object Affordance System
```python
class ObjectDatabase:
    def __init__(self):
        self.object_types = {
            'cup': {
                'affordances': ['grasp', 'lift', 'pour'],
                'properties': {'graspable': True, 'pourable': True, 'size': 'small'},
                'default_pose': 'upright'
            },
            'chair': {
                'affordances': ['sit_on', 'push', 'navigate_around'],
                'properties': {'sit_on': True, 'movable': True, 'size': 'medium'},
                'default_pose': 'upright'
            },
            'door': {
                'affordances': ['open', 'close', 'navigate_through'],
                'properties': {'openable': True, 'hinged': True},
                'default_pose': 'closed'
            }
        }

    def get_object_info(self):
        """Get information about known objects"""
        info = []
        for obj_type, attrs in self.object_types.items():
            info.append(f"{obj_type}: {attrs['affordances']} - {attrs['properties']}")
        return "\n".join(info)

    def get_applicable_actions(self, object_type, robot_capabilities):
        """Get actions applicable to object type"""
        if object_type in self.object_types:
            affordances = self.object_types[object_type]['affordances']
            # Filter by robot capabilities
            applicable = [action for action in affordances if self.robot_can_perform(action, robot_capabilities)]
            return applicable
        return []
```

## Plan Execution and Monitoring

### Plan Execution Node
```python
class PlanExecutorNode(Node):
    def __init__(self):
        super().__init__('plan_executor')

        # Subscription to task plans
        self.plan_sub = self.create_subscription(
            TaskPlan, '/task_plan', self.plan_callback, 10)

        # Action execution publishers
        self.nav_pub = self.create_publisher(
            PoseStamped, '/move_base_simple/goal', 10)
        self.manip_pub = self.create_publisher(
            JointState, '/joint_commands', 10)

        # Execution monitoring
        self.current_plan = None
        self.current_step = 0
        self.plan_timer = None

    def plan_callback(self, msg):
        """Execute received task plan"""
        self.current_plan = msg
        self.current_step = 0
        self.execute_next_step()

    def execute_next_step(self):
        """Execute the next step in the plan"""
        if self.current_step >= len(self.current_plan.steps):
            # Plan completed
            self.get_logger().info("Task plan completed successfully")
            self.current_plan = None
            return

        step = self.current_plan.steps[self.current_step]
        self.get_logger().info(f"Executing step {self.current_step}: {step.action}")

        # Check preconditions
        if not self.check_preconditions(step):
            self.handle_precondition_failure(step)
            return

        # Execute action
        success = self.execute_action(step)

        if success:
            # Move to next step
            self.current_step += 1
            # Schedule next step execution
            self.plan_timer = self.create_timer(0.1, self.execute_next_step)
        else:
            self.handle_action_failure(step)

    def execute_action(self, step):
        """Execute a single action step"""
        action_name = step.action
        params = step.parameters

        if action_name == 'navigate_to':
            return self.execute_navigation(params)
        elif action_name == 'grasp_object':
            return self.execute_grasp(params)
        elif action_name == 'place_object':
            return self.execute_place(params)
        # Add more action types as needed

        return False

    def check_preconditions(self, step):
        """Check if preconditions are met for step execution"""
        # Check robot state, object availability, etc.
        for precondition in step.preconditions:
            if not self.evaluate_precondition(precondition):
                return False
        return True
```

## LLM-Based Plan Refinement

### Dynamic Plan Adjustment
```python
class PlanRefiner:
    def __init__(self, llm_client):
        self.llm_client = llm_client

    def refine_plan(self, original_plan, execution_feedback):
        """Refine plan based on execution feedback"""
        prompt = f"""
        Original plan: {original_plan}

        Execution feedback: {execution_feedback}

        Please suggest modifications to the plan to handle the encountered issues.
        Consider alternative approaches, recovery actions, or plan modifications.

        Return the refined plan in the same JSON format.
        """

        try:
            response = self.llm_client.chat.completions.create(
                model="gpt-4-turbo",
                messages=[
                    {"role": "system", "content": "You are an expert plan refiner for humanoid robots. Adapt plans based on execution feedback."},
                    {"role": "user", "content": prompt}
                ],
                response_format={"type": "json_object"}
            )

            refined_plan = response.choices[0].message.content
            return self.parse_plan_json(refined_plan)

        except Exception as e:
            print(f"Plan refinement error: {e}")
            return original_plan  # Return original if refinement fails
```

## Multi-Modal Integration

### Combining LLM with Perception
```python
class MultiModalPlanner:
    def __init__(self, llm_client, perception_client):
        self.llm_client = llm_client
        self.perception_client = perception_client

    def generate_perception_guided_plan(self, goal_description):
        """Generate plan using both LLM reasoning and real-time perception"""

        # Get current scene understanding from perception
        scene_description = self.perception_client.get_scene_description()

        # Combine with LLM planning
        prompt = f"""
        Goal: {goal_description}

        Current scene: {scene_description}

        Generate a detailed task plan that considers the current visual scene.
        Include specific object references and spatial relationships based on the scene.
        """

        response = self.llm_client.chat.completions.create(
            model="gpt-4-turbo",
            messages=[
                {"role": "system", "content": "You are a multi-modal task planner that combines language understanding with visual scene analysis."},
                {"role": "user", "content": prompt}
            ],
            response_format={"type": "json_object"}
        )

        return response.choices[0].message.content
```

## Performance Optimization

### Caching and Planning Efficiency
```python
from functools import lru_cache
import hashlib

class OptimizedCognitivePlanner:
    def __init__(self):
        self.plan_cache = {}
        self.max_cache_size = 100

    @lru_cache(maxsize=50)
    def get_cached_plan(self, goal_hash):
        """Get cached plan for repeated goals"""
        return self.plan_cache.get(goal_hash)

    def generate_plan_with_cache(self, goal_description):
        """Generate plan with caching for efficiency"""
        goal_hash = hashlib.md5(goal_description.encode()).hexdigest()

        # Check cache first
        cached_plan = self.get_cached_plan(goal_hash)
        if cached_plan:
            self.get_logger().info("Using cached plan")
            return cached_plan

        # Generate new plan
        new_plan = self.generate_task_plan(goal_description)

        # Cache the plan
        if len(self.plan_cache) < self.max_cache_size:
            self.plan_cache[goal_hash] = new_plan

        return new_plan
```

## Safety and Error Handling

### Safe Planning Considerations
```python
class SafeCognitivePlanner:
    def __init__(self):
        self.safety_rules = [
            "robot_must_maintain_balance",
            "avoid_collisions_with_obstacles",
            "check_object_stability_before_manipulation",
            "maintain_safe_distance_from_humans"
        ]

    def validate_plan_safety(self, plan):
        """Validate that plan adheres to safety rules"""
        for step in plan.steps:
            if not self.check_step_safety(step):
                return False
        return True

    def check_step_safety(self, step):
        """Check if individual step is safe to execute"""
        # Check balance constraints
        if 'walk' in step.action:
            return self.check_balance_feasibility(step)

        # Check collision constraints
        if 'navigate' in step.action:
            return self.check_navigation_safety(step)

        # Check manipulation safety
        if 'grasp' in step.action:
            return self.check_manipulation_safety(step)

        return True
```

## Best Practices

1. **Prompt Engineering**: Carefully design prompts for consistent, reliable planning
2. **Context Management**: Provide sufficient context for informed decision-making
3. **Validation**: Validate plans before execution for safety and feasibility
4. **Monitoring**: Continuously monitor execution and handle failures gracefully
5. **Caching**: Cache common plans for efficiency
6. **Fallbacks**: Implement fallback strategies for plan failures
7. **Human Oversight**: Allow human intervention when needed

## Summary

In this chapter, you've learned about cognitive planning with LLMs:
- Integrating LLMs with robot planning systems
- Task decomposition and plan generation
- World model integration for contextual planning
- Plan execution and monitoring
- Multi-modal planning combining vision and language
- Safety considerations and error handling

These capabilities enable humanoid robots to perform complex tasks through high-level goal specification and intelligent planning. In the next chapter, we'll integrate all components in a capstone autonomous humanoid system.