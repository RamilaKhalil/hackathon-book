# AI/Spec-Driven Book with Embedded RAG Chatbot

This project creates an AI-powered educational book with an embedded RAG (Retrieval-Augmented Generation) chatbot that provides interactive learning experiences. The system combines structured documentation with intelligent search and response capabilities.

## Project Structure

```
my-book/
├── docs/                   # Educational content (50-100 pages)
│   ├── module-1/           # ROS 2 fundamentals
│   │   ├── intro.md
│   │   ├── nodes-topics-services.md
│   │   ├── python-rclpy-bridge.md
│   │   └── urdf-humanoids.md
│   ├── module-2/           # Gazebo & Unity simulation
│   │   ├── intro.md
│   │   ├── physics-gravity-collisions.md
│   │   ├── unity-rendering-hri.md
│   │   └── sensor-simulation.md
│   ├── module-3/           # NVIDIA Isaac AI-robot brain
│   │   ├── intro.md
│   │   ├── isaac-sim-photorealistic.md
│   │   ├── isaac-ros-vslam-navigation.md
│   │   ├── nav2-bipedal-planning.md
│   │   ├── footstep-planning.md
│   │   ├── perception-integration.md
│   │   ├── system-integration.md
│   │   ├── tutorials.md
│   │   ├── validation-qa.md
│   │   └── conclusion.md
│   └── module-4/           # Vision-Language-Action systems
│       ├── intro.md
│       ├── voice-to-action.md
│       ├── cognitive-planning.md
│       ├── capstone-integration.md
│       └── conclusion.md
├── specs/                  # Module specifications
│   ├── 001-ros2-robotics-module/
│   ├── 002-gazebo-unity-digital-twin/
│   ├── 003-nvidia-isaac-module/
│   └── 004-vla-module/
├── src/                    # Source code for chatbot and APIs
├── .specify/               # Spec-Kit Plus configuration
├── .specify/memory/        # Project constitution and memory
├── docusaurus.config.ts    # Docusaurus configuration
├── sidebars.ts             # Navigation configuration
├── package.json            # Project dependencies
└── README.md               # This file
```

## Technical Stack

- **Documentation**: Docusaurus site with Markdown content
- **AI Integration**: OpenAI Agents/ChatKit SDKs
- **Backend API**: FastAPI for chatbot services
- **Database**: Neon Serverless Postgres for structured data
- **Vector Storage**: Qdrant Cloud Free Tier for RAG functionality
- **Deployment**: GitHub Pages for static site hosting

## Modules

### Module 1: The Robotic Nervous System (ROS 2)
- ROS 2 Nodes, Topics, and Services
- Bridging Python Agents to ROS Controllers via rclpy
- URDF for Humanoid Robot Descriptions

### Module 2: The Digital Twin (Gazebo & Unity)
- Physics Simulation, Gravity, and Collision Detection
- Unity Rendering and Human-Robot Interaction
- Sensor Simulation and Data Processing

### Module 3: The AI-Robot Brain (NVIDIA Isaac™)
- NVIDIA Isaac Sim: Photorealistic Simulation and Synthetic Data Generation
- Isaac ROS: Hardware-Accelerated VSLAM and Navigation
- Nav2: Path Planning for Bipedal Humanoid Movement

### Module 4: Vision-Language-Action (VLA)
- Voice-to-Action: Using OpenAI Whisper and Speech Processing
- Cognitive Planning: Translating Natural Language into ROS 2 Action Sequences
- Capstone Integration: Building the Autonomous Humanoid

## Features

- **Interactive Learning**: Embedded RAG chatbot for real-time Q&A
- **Multimodal Content**: Text, code examples, diagrams, and interactive elements
- **AI-Powered Search**: Vector-based search across all content
- **Real-time Responses**: <5s response time for chatbot queries
- **100% Accuracy**: Validated responses on book content and selected text

## Development Process

This project follows a spec-driven development approach using Spec-Kit Plus:

1. **Specification**: Define requirements and architecture
2. **Implementation**: Build components based on specifications
3. **Integration**: Connect all components into a cohesive system
4. **Validation**: Test functionality and performance
5. **Deployment**: Deploy to GitHub Pages with embedded chatbot

## Setup Instructions

1. Install dependencies:
   ```bash
   cd my-book
   npm install
   ```

2. Start the development server:
   ```bash
   npm start
   ```

3. The site will be available at http://localhost:3000

## Getting Started

1. Clone the repository
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the development server:
   ```bash
   npm start
   ```
4. Build for production:
   ```bash
   npm run build
   ```

## Contributing

This project follows the constitution and standards defined in `.specify/memory/constitution.md`. All contributions must align with the specified technical stack and constraints.

## Deployment

The site is deployed to GitHub Pages with the embedded RAG chatbot functionality. The chatbot connects to the vector database to provide accurate responses based on the book content.

## Performance Requirements

- Chatbot response time: <5 seconds
- Query accuracy: 100% on 10 test queries
- Zero deployment or integration errors
- All content must be accessible and searchable
