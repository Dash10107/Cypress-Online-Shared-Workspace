# Contributing to Cypress Online Shared Workspace

Thank you for your interest in contributing to Cypress Online Shared Workspace! We welcome contributions from the community and are grateful for any help you can provide.

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [How to Contribute](#how-to-contribute)
- [Development Setup](#development-setup)
- [Coding Guidelines](#coding-guidelines)
- [Submitting Changes](#submitting-changes)
- [Reporting Bugs](#reporting-bugs)
- [Suggesting Enhancements](#suggesting-enhancements)
- [Pull Request Process](#pull-request-process)
- [Community](#community)

## Code of Conduct

By participating in this project, you are expected to uphold our Code of Conduct:

- Be respectful and inclusive
- Welcome newcomers and help them get started
- Be patient and constructive in discussions
- Focus on what is best for the community
- Show empathy towards other community members

## Getting Started

Before you begin:

- Make sure you have [Node.js](https://nodejs.org/) (v16+) installed
- Familiarize yourself with [TypeScript](https://www.typescriptlang.org/)
- Review the [README.md](README.md) to understand the project
- Check the [existing issues](https://github.com/Dash10107/Cypress-Online-Shared-Workspace/issues) to see what needs work

## How to Contribute

There are many ways to contribute to Cypress Online Shared Workspace:

- 🐛 **Report bugs** - Help us identify and fix issues
- 💡 **Suggest features** - Share ideas for new functionality
- 📝 **Improve documentation** - Help others understand the project
- 🔧 **Submit bug fixes** - Fix issues and improve stability
- ✨ **Add new features** - Implement new functionality
- 🎨 **Improve UI/UX** - Enhance the user interface and experience
- ⚡ **Optimize performance** - Make the application faster and more efficient
- ✅ **Write tests** - Improve test coverage

## Development Setup

### 1. Fork and Clone

Fork the repository and clone it to your local machine:

```bash
git clone https://github.com/YOUR_USERNAME/Cypress-Online-Shared-Workspace.git
cd Cypress-Online-Shared-Workspace
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Set Up Environment Variables

Copy the example environment file and configure it:

```bash
cp .env.example .env.local
```

Fill in the required environment variables in `.env.local`.

### 4. Run the Development Server

```bash
npm run dev
```

The application will be available at [http://localhost:3000](http://localhost:3000).

### 5. Build the Project

To ensure your changes don't break the build:

```bash
npm run build
```

### 6. Run the Linter

Check your code for style issues:

```bash
npm run lint
```

## Coding Guidelines

### TypeScript

- Use TypeScript for all new code
- Define proper types and interfaces
- Avoid using `any` when possible
- Use meaningful variable and function names

### Code Style

- Follow the existing code style in the project
- Use ESLint to check your code: `npm run lint`
- Use 2 spaces for indentation
- Use single quotes for strings
- Add semicolons at the end of statements

### Component Guidelines

- Use functional components with hooks
- Keep components small and focused
- Use proper prop types
- Add meaningful comments for complex logic
- Follow the existing folder structure in `src/components`

### File Organization

```
src/
├── app/              # Next.js app router pages
├── components/       # React components
│   ├── landing-page/ # Landing page components
│   ├── sidebar/      # Sidebar components
│   └── ui/           # Reusable UI components
├── lib/              # Utility functions and helpers
│   ├── constants.ts  # Application constants
│   ├── utils.ts      # Utility functions
│   └── supabase/     # Supabase related code
├── middleware.ts     # Next.js middleware
└── pages/            # Additional pages
```

### Commit Messages

Write clear and meaningful commit messages:

- Use the present tense ("Add feature" not "Added feature")
- Use the imperative mood ("Move cursor to..." not "Moves cursor to...")
- Limit the first line to 72 characters or less
- Reference issues and pull requests liberally after the first line

Examples:
```
Add real-time collaboration feature
Fix workspace deletion bug
Update README with new installation steps
Refactor sidebar component for better performance
```

## Submitting Changes

### Before You Submit

1. **Test your changes** - Make sure everything works as expected
2. **Run the linter** - `npm run lint` should pass without errors
3. **Build the project** - `npm run build` should succeed
4. **Update documentation** - If your changes affect the README or other docs, update them
5. **Check for conflicts** - Make sure your branch is up to date with the main branch

### Creating a Branch

Create a descriptive branch name:

```bash
git checkout -b feature/add-dark-mode
git checkout -b fix/workspace-loading-issue
git checkout -b docs/update-contributing-guide
```

### Making Changes

1. Make your changes in your branch
2. Test thoroughly
3. Commit your changes with clear messages
4. Push to your fork

```bash
git add .
git commit -m "Add dark mode toggle to settings"
git push origin feature/add-dark-mode
```

## Reporting Bugs

When reporting bugs, please include:

- **Description** - A clear and concise description of the bug
- **Steps to Reproduce** - Detailed steps to reproduce the issue
- **Expected Behavior** - What you expected to happen
- **Actual Behavior** - What actually happened
- **Screenshots** - If applicable, add screenshots
- **Environment** - Browser, OS, Node.js version, etc.
- **Additional Context** - Any other relevant information

### Bug Report Template

```markdown
**Describe the bug**
A clear and concise description of what the bug is.

**To Reproduce**
Steps to reproduce the behavior:
1. Go to '...'
2. Click on '....'
3. Scroll down to '....'
4. See error

**Expected behavior**
A clear and concise description of what you expected to happen.

**Screenshots**
If applicable, add screenshots to help explain your problem.

**Environment:**
 - OS: [e.g. Windows, macOS, Linux]
 - Browser: [e.g. Chrome, Firefox, Safari]
 - Node.js Version: [e.g. 18.0.0]
 - npm Version: [e.g. 9.0.0]

**Additional context**
Add any other context about the problem here.
```

## Suggesting Enhancements

We love new ideas! When suggesting enhancements:

- **Use a clear and descriptive title**
- **Provide a detailed description** of the suggested enhancement
- **Explain why this enhancement would be useful**
- **List any alternatives** you've considered
- **Add mockups or examples** if applicable

## Pull Request Process

### 1. Create a Pull Request

- Fill in the pull request template
- Link any related issues
- Provide a clear description of the changes
- Add screenshots for UI changes

### 2. Code Review

- Be open to feedback and suggestions
- Respond to comments promptly
- Make requested changes
- Keep the discussion focused and professional

### 3. Merge Requirements

Your pull request will be merged once:

- ✅ All CI checks pass
- ✅ Code review is approved
- ✅ No merge conflicts
- ✅ Documentation is updated (if needed)
- ✅ Tests pass (if applicable)

### Pull Request Template

```markdown
## Description
A clear and concise description of what this PR does.

## Type of Change
- [ ] Bug fix (non-breaking change which fixes an issue)
- [ ] New feature (non-breaking change which adds functionality)
- [ ] Breaking change (fix or feature that would cause existing functionality to not work as expected)
- [ ] Documentation update

## Related Issues
Fixes #(issue number)

## How Has This Been Tested?
Describe the tests you ran to verify your changes.

## Screenshots (if applicable)
Add screenshots to show the changes.

## Checklist
- [ ] My code follows the style guidelines of this project
- [ ] I have performed a self-review of my own code
- [ ] I have commented my code, particularly in hard-to-understand areas
- [ ] I have made corresponding changes to the documentation
- [ ] My changes generate no new warnings
- [ ] The build passes locally with my changes
- [ ] Any dependent changes have been merged and published
```

## Community

### Getting Help

- 📖 Read the [README.md](README.md)
- 🐛 Check [existing issues](https://github.com/Dash10107/Cypress-Online-Shared-Workspace/issues)
- 💬 Start a [discussion](https://github.com/Dash10107/Cypress-Online-Shared-Workspace/discussions) (if available)
- 📧 Contact the maintainer: [Dash10107](https://github.com/Dash10107)

### Recognition

Contributors will be recognized in the following ways:

- Listed in the project's contributors
- Mentioned in release notes for significant contributions
- Your GitHub profile will be linked in the repository

## Tech Stack

This project is built with:

- **Framework:** Next.js 14
- **Language:** TypeScript
- **Styling:** Tailwind CSS
- **UI Components:** Radix UI
- **Database:** Supabase (PostgreSQL)
- **ORM:** Drizzle ORM
- **Real-time:** Socket.io
- **Forms:** React Hook Form
- **Validation:** Zod
- **Rich Text Editor:** Quill

## License

By contributing to Cypress Online Shared Workspace, you agree that your contributions will be licensed under the [MIT License](LICENSE).

---

Thank you for contributing to Cypress Online Shared Workspace! Your efforts help make this project better for everyone. 🚀

_Empowering collaboration, one workspace at a time._
