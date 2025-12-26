# Quickstart Guide: Gazebo & Unity Digital Twin Module

## Prerequisites

- Node.js v18 or higher
- npm or yarn package manager
- Access to existing Docusaurus project (my-book/)
- Basic familiarity with Gazebo and Unity concepts

## Extension Process

1. **Create the module directory**:
   ```bash
   mkdir -p my-book/docs/module-2
   ```

2. **Create the four required documentation files**:
   - `my-book/docs/module-2/intro.md`
   - `my-book/docs/module-2/physics-gravity-collisions.md`
   - `my-book/docs/module-2/unity-rendering-hri.md`
   - `my-book/docs/module-2/sensor-simulation.md`

3. **Update sidebar configuration** in `my-book/sidebars.ts` to include the new module.

4. **Add content to each file** with proper Docusaurus frontmatter, code snippets, SDF examples, Unity setup instructions, diagrams, and references to current Gazebo and Unity Robotics documentation.

5. **Verify the site builds correctly**:
   ```bash
   cd my-book
   npm run build
   ```

## Content Creation Guidelines

1. Each markdown file should include proper frontmatter with title, description, and sidebar_position
2. Use triple backticks for code snippets with appropriate language identifiers (xml for SDF, csharp for Unity C#, etc.)
3. Include practical examples and step-by-step instructions
4. Add references to official Gazebo and Unity documentation
5. Test changes by running `npm start` and viewing the site at http://localhost:3000

## Building for Production

```bash
cd my-book
npm run build
```

The built site will be available in the `build/` directory and can be deployed to any static hosting service.