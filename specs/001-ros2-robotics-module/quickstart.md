# Quickstart Guide: Physical AI & Humanoid Robotics Course

## Prerequisites

- Node.js v18 or higher
- npm or yarn package manager
- Git for version control

## Setup Instructions

1. **Install Docusaurus CLI globally**:
   ```bash
   npm install -g @docusaurus/core@latest
   ```

2. **Initialize the Docusaurus project**:
   ```bash
   npx create-docusaurus@latest my-book classic
   cd my-book
   ```

3. **Configure site settings** in `docusaurus.config.js`:
   - Update `title` to "Physical AI & Humanoid Robotics Course"
   - Update `tagline` to "Learn ROS 2 fundamentals for humanoid robotics"
   - Update `organizationName` and `projectName` as needed

4. **Create the module directory**:
   ```bash
   mkdir -p docs/module-1
   ```

5. **Create the four required documentation files**:
   - `docs/module-1/intro.md`
   - `docs/module-1/nodes-topics-services.md`
   - `docs/module-1/python-rclpy-bridge.md`
   - `docs/module-1/urdf-humanoids.md`

6. **Update sidebar configuration** in `sidebars.js` to include the new module.

7. **Start the development server**:
   ```bash
   npm start
   ```

## Development Workflow

1. Edit the markdown files in `docs/module-1/`
2. Use triple backticks for code snippets with appropriate language identifiers
3. Add frontmatter to each file with title, description, and sidebar position
4. Test changes by viewing the site at http://localhost:3000
5. Commit changes when satisfied

## Building for Production

```bash
npm run build
```

The built site will be available in the `build/` directory and can be deployed to any static hosting service.