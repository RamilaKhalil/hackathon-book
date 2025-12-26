# Physical AI & Humanoid Robotics Course

This repository contains the educational materials for the Physical AI & Humanoid Robotics Course, focusing on ROS 2 fundamentals and applications.

## Project Structure

```
my-book/                 # Docusaurus site root
├── docs/                # Documentation files
│   └── module-1/        # Module 1 documentation
│       ├── intro.md     # Introduction to module
│       ├── nodes-topics-services.md      # Chapter 1: ROS 2 Nodes, Topics, and Services
│       ├── python-rclpy-bridge.md        # Chapter 2: Bridging Python Agents to ROS Controllers
│       └── urdf-humanoids.md             # Chapter 3: URDF for Humanoid Robots
├── src/
├── static/
├── docusaurus.config.ts # Site configuration
├── package.json         # Project dependencies
├── sidebars.ts          # Navigation configuration
└── README.md            # This file
```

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

## Course Content

The course covers three main areas:

1. **ROS 2 Fundamentals**: Understanding Nodes, Topics, and Services
2. **Python-ROS Integration**: Bridging AI agents with ROS controllers using rclpy
3. **URDF for Humanoid Robots**: Creating robot descriptions for humanoid applications

## Implementation Details

This project was created following the implementation plan in `specs/001-ros2-robotics-module/` and includes:

- Docusaurus site with classic template
- Site title configured as "Physical AI & Humanoid Robotics Course"
- Dedicated docs folder structure for Module 1
- Sidebar navigation for easy course progression
- Four documentation files with proper Docusaurus frontmatter
- Code snippets and examples throughout the content
- References to official ROS 2 documentation

## Original Docusaurus Information

This website is built using [Docusaurus](https://docusaurus.io/), a modern static website generator.

### Installation

```bash
yarn
```

### Local Development

```bash
yarn start
```

This command starts a local development server and opens up a browser window. Most changes are reflected live without having to restart the server.

### Build

```bash
yarn build
```

This command generates static content into the `build` directory and can be served using any static contents hosting service.

### Deployment

Using SSH:

```bash
USE_SSH=true yarn deploy
```

Not using SSH:

```bash
GIT_USER=<Your GitHub username> yarn deploy
```

If you are using GitHub pages for hosting, this command is a convenient way to build the website and push to the `gh-pages` branch.
