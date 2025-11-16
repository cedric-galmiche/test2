# CLAUDE.md - AI Assistant Guide

This document provides comprehensive guidance for AI assistants working on this repository. It covers codebase structure, development workflows, conventions, and best practices.

---

## Table of Contents

1. [Repository Overview](#repository-overview)
2. [Codebase Structure](#codebase-structure)
3. [Development Workflow](#development-workflow)
4. [Git Conventions](#git-conventions)
5. [Code Conventions](#code-conventions)
6. [Testing Strategy](#testing-strategy)
7. [Common Tasks](#common-tasks)
8. [Troubleshooting](#troubleshooting)
9. [AI Assistant Guidelines](#ai-assistant-guidelines)

---

## Repository Overview

**Repository**: cedric-galmiche/test2
**Status**: New/Empty repository
**Primary Language**: TBD
**Framework/Stack**: TBD

### Purpose
[To be filled: Brief description of what this project does and its main goals]

### Key Dependencies
[To be filled: List major dependencies and their purposes]

---

## Codebase Structure

```
/
├── src/              # Source code (to be created)
├── tests/            # Test files (to be created)
├── docs/             # Documentation (to be created)
├── config/           # Configuration files (to be created)
└── CLAUDE.md         # This file
```

### Directory Descriptions

**src/** - Main application source code
**tests/** - Unit tests, integration tests, and test utilities
**docs/** - Project documentation and guides
**config/** - Configuration files for different environments

### Key Files to Know
[To be filled as project grows]

---

## Development Workflow

### Branch Strategy

**Main Branch**: TBD (typically `main` or `master`)
**Feature Branches**: Use descriptive names following pattern: `feature/description`
**Claude Branches**: AI assistant work uses branches prefixed with `claude/`

### Development Process

1. **Start New Feature**
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. **Make Changes**
   - Write code following conventions below
   - Add tests for new functionality
   - Update documentation as needed

3. **Commit Changes**
   ```bash
   git add .
   git commit -m "type: clear description of changes"
   ```

4. **Push to Remote**
   ```bash
   git push -u origin your-branch-name
   ```

5. **Create Pull Request**
   - Use descriptive PR title
   - Include summary of changes
   - Reference any related issues

---

## Git Conventions

### Commit Message Format

Follow conventional commits specification:

```
<type>(<scope>): <description>

[optional body]

[optional footer]
```

**Types**:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, etc.)
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks
- `perf`: Performance improvements

**Examples**:
```
feat(auth): add user authentication system
fix(api): resolve null pointer in user endpoint
docs: update README with setup instructions
refactor(utils): simplify date formatting logic
```

### Branch Naming

- `feature/` - New features
- `fix/` - Bug fixes
- `refactor/` - Code refactoring
- `docs/` - Documentation updates
- `claude/` - AI assistant work (auto-generated)

---

## Code Conventions

### General Principles

1. **Clarity over Cleverness**: Write code that is easy to understand
2. **DRY (Don't Repeat Yourself)**: Extract common patterns into reusable functions
3. **SOLID Principles**: Follow object-oriented design principles
4. **Error Handling**: Always handle errors gracefully
5. **Comments**: Explain "why", not "what"

### Naming Conventions

[To be filled based on language choice]

**Variables**: `camelCase` or `snake_case`
**Functions**: `camelCase` or `snake_case`
**Classes**: `PascalCase`
**Constants**: `UPPER_SNAKE_CASE`
**Files**: `kebab-case` or `snake_case`

### Code Style

- Use consistent indentation (2 or 4 spaces)
- Maximum line length: 80-100 characters
- Add whitespace for readability
- Group related functionality together
- Keep functions small and focused (< 50 lines when possible)

### Documentation

- Add docstrings/JSDoc to all public functions and classes
- Include parameter descriptions and return types
- Document complex algorithms or business logic
- Keep README.md up to date

---

## Testing Strategy

### Test Structure

```
tests/
├── unit/          # Unit tests for individual functions/classes
├── integration/   # Integration tests for multiple components
├── e2e/           # End-to-end tests for full workflows
└── fixtures/      # Test data and mock objects
```

### Testing Guidelines

1. **Write Tests First** (TDD when appropriate)
2. **Test Coverage**: Aim for 80%+ coverage
3. **Test Naming**: Use descriptive names that explain what is being tested
4. **Arrange-Act-Assert**: Structure tests clearly
5. **Isolation**: Tests should be independent and not rely on order
6. **Mock External Dependencies**: Use mocks/stubs for external services

### Running Tests

[To be filled with specific commands]

```bash
# Run all tests
npm test / pytest / cargo test

# Run specific test file
npm test path/to/test

# Run with coverage
npm test --coverage
```

---

## Common Tasks

### Setup Development Environment

[To be filled]

```bash
# Clone repository
git clone <repo-url>

# Install dependencies
npm install / pip install -r requirements.txt / cargo build

# Run development server
npm run dev / python manage.py runserver
```

### Adding a New Feature

1. Create feature branch
2. Implement feature with tests
3. Update documentation
4. Run tests and linting
5. Commit and push
6. Create pull request

### Debugging

[To be filled with project-specific debugging approaches]

- Use built-in debugger
- Add logging statements
- Check error messages carefully
- Review recent changes

---

## Troubleshooting

### Common Issues

[To be filled as issues arise]

**Issue**: [Problem description]
**Solution**: [How to fix]

---

## AI Assistant Guidelines

### Core Principles

1. **Understand Before Acting**: Always explore the codebase before making changes
2. **Follow Existing Patterns**: Match the coding style and architecture already in use
3. **Test Everything**: Write tests for new code and run existing tests
4. **Document Changes**: Update relevant documentation and comments
5. **Ask When Uncertain**: Clarify ambiguous requirements before implementing

### Before Making Changes

- [ ] Read relevant source files
- [ ] Understand existing architecture and patterns
- [ ] Check for similar existing implementations
- [ ] Review related tests
- [ ] Identify files that need updating

### When Implementing Features

- [ ] Break down complex tasks into smaller steps
- [ ] Use TodoWrite to track progress
- [ ] Follow existing code conventions
- [ ] Add appropriate error handling
- [ ] Write tests (unit and integration as needed)
- [ ] Update documentation
- [ ] Run tests before committing
- [ ] Create clear commit messages

### Code Quality Checklist

- [ ] No hardcoded values (use constants/config)
- [ ] Proper error handling and logging
- [ ] Input validation where appropriate
- [ ] Security best practices followed
- [ ] No console.log/print statements in production code
- [ ] Code is DRY and follows SOLID principles
- [ ] Performance considerations addressed
- [ ] Accessibility requirements met (if applicable)

### Git Workflow for AI Assistants

1. **Work on designated Claude branch**
2. **Make incremental commits** with clear messages
3. **Run tests** before committing
4. **Push to origin** using `git push -u origin <branch-name>`
5. **Create PR** when work is complete

### Security Considerations

- Never commit secrets, API keys, or credentials
- Validate all user input
- Use parameterized queries for databases
- Implement proper authentication and authorization
- Follow OWASP top 10 security practices
- Sanitize output to prevent XSS
- Use HTTPS for external communications

### Performance Best Practices

- Optimize database queries (avoid N+1 problems)
- Use caching where appropriate
- Minimize network requests
- Lazy load resources when possible
- Profile before optimizing
- Consider time and space complexity

### When to Ask for Clarification

Ask the user when:
- Requirements are ambiguous or unclear
- Multiple valid approaches exist
- Architectural decisions need to be made
- Breaking changes might be introduced
- Security implications are uncertain
- Performance tradeoffs require input

---

## Project-Specific Notes

### Technology Stack

[To be filled]

- **Language**:
- **Framework**:
- **Database**:
- **Build Tool**:
- **Package Manager**:
- **Testing Framework**:

### Environment Variables

[To be filled]

```bash
# Required environment variables
VARIABLE_NAME=value
```

### External Services

[To be filled]

- Service name and purpose
- API documentation links
- Authentication requirements

### Deployment

[To be filled]

- Deployment process
- Environments (dev, staging, production)
- CI/CD pipeline information

---

## Resources

### Documentation Links

[To be filled]

- Official documentation
- API references
- Architecture diagrams
- Design documents

### Useful Commands

[To be filled]

```bash
# Quick reference for common commands
```

---

## Changelog

### Updates to This Document

- **2025-11-16**: Initial CLAUDE.md created for empty repository

---

## Notes for Future Updates

As this project grows, remember to update:

1. **Codebase Structure** - Add actual directories and file descriptions
2. **Technology Stack** - Fill in languages, frameworks, and tools used
3. **Common Tasks** - Add project-specific setup and workflow commands
4. **Testing Strategy** - Document test frameworks and conventions
5. **Troubleshooting** - Add common issues and solutions encountered
6. **Dependencies** - List and explain major dependencies
7. **API Documentation** - Link to or include API endpoint documentation
8. **Architecture Decisions** - Document key architectural choices and rationale

This document should evolve with the project. Keep it updated as patterns emerge and conventions are established.
