# CLAUDE.md - AI Assistant Guide for ASI-Solutions

> **Last Updated:** 2025-11-17
> **Repository:** ASI-Solutions
> **Purpose:** Comprehensive guide for AI assistants working with this codebase

---

## Table of Contents

1. [Repository Overview](#repository-overview)
2. [Project Structure](#project-structure)
3. [Technology Stack](#technology-stack)
4. [Development Workflow](#development-workflow)
5. [Code Conventions](#code-conventions)
6. [Testing Strategy](#testing-strategy)
7. [Build & Deployment](#build--deployment)
8. [Common Tasks](#common-tasks)
9. [Troubleshooting](#troubleshooting)
10. [AI Assistant Guidelines](#ai-assistant-guidelines)

---

## Repository Overview

### Project Description

**ASI-Solutions** - [Add project description here]

### Key Objectives

- [Objective 1]
- [Objective 2]
- [Objective 3]

### Repository Status

- **Status:** Initial Setup
- **Primary Branch:** main (or master)
- **Active Development Branch:** claude/claude-md-mi3swc5igauafuvf-01G187zFYzSz3H7GX7x8fgSH

---

## Project Structure

```
ASI-Solutions/
├── .git/                   # Git version control
├── CLAUDE.md              # This file - AI assistant guide
├── README.md              # Project documentation (to be created)
├── [src/]                 # Source code directory (to be created)
├── [tests/]               # Test files (to be created)
├── [docs/]                # Additional documentation (to be created)
└── [config/]              # Configuration files (to be created)
```

### Directory Purposes

**Update this section as the project structure develops:**

- **src/** - Main source code
- **tests/** - Unit tests, integration tests, end-to-end tests
- **docs/** - Technical documentation, API specs, architecture diagrams
- **config/** - Configuration files for different environments
- **scripts/** - Build scripts, deployment scripts, utilities

---

## Technology Stack

**Update this section when technologies are chosen:**

### Primary Language(s)
- [ ] Python
- [ ] JavaScript/TypeScript
- [ ] Java
- [ ] Go
- [ ] Rust
- [ ] Other: _____________

### Frameworks & Libraries
- **Framework:** [e.g., React, Django, FastAPI, Spring Boot]
- **Key Libraries:** [List major dependencies]

### Development Tools
- **Version Control:** Git
- **Package Manager:** [npm, pip, cargo, maven, etc.]
- **Build Tool:** [webpack, gradle, make, etc.]
- **Linter/Formatter:** [ESLint, Black, Prettier, etc.]

### Infrastructure
- **Database:** [PostgreSQL, MongoDB, MySQL, etc.]
- **Caching:** [Redis, Memcached, etc.]
- **Message Queue:** [RabbitMQ, Kafka, etc.]
- **Cloud Provider:** [AWS, GCP, Azure, etc.]

---

## Development Workflow

### Branch Strategy

**Current Strategy:** Feature branch workflow

1. **Main Branch:** `main` or `master`
   - Always production-ready
   - Protected branch with required reviews

2. **Feature Branches:** `claude/*` or `feature/*`
   - Named descriptively: `feature/user-authentication`
   - Created from main/master
   - Merged back via Pull Request

3. **Bug Fix Branches:** `bugfix/*` or `fix/*`
   - For addressing specific bugs
   - Quick turnaround to main

### Commit Conventions

Follow [Conventional Commits](https://www.conventionalcommits.org/) specification:

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, no logic change)
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks, dependency updates

**Example:**
```
feat(auth): add JWT token authentication

Implement JWT-based authentication system with refresh tokens.
Includes middleware for protected routes.

Closes #123
```

### Pull Request Process

1. Create feature branch from main
2. Implement changes with descriptive commits
3. Write/update tests for new functionality
4. Update documentation as needed
5. Create Pull Request with description
6. Address code review feedback
7. Merge after approval

---

## Code Conventions

### General Principles

1. **Readability First:** Code is read more than written
2. **DRY (Don't Repeat Yourself):** Avoid code duplication
3. **SOLID Principles:** Follow object-oriented design principles
4. **KISS (Keep It Simple, Stupid):** Favor simple solutions
5. **YAGNI (You Aren't Gonna Need It):** Don't add unused functionality

### Naming Conventions

**Update based on chosen language:**

- **Variables:** `camelCase` or `snake_case`
- **Functions:** `camelCase` or `snake_case`
- **Classes:** `PascalCase`
- **Constants:** `UPPER_SNAKE_CASE`
- **Files:** `kebab-case` or `snake_case`

### Code Style

- **Indentation:** [2 spaces / 4 spaces / tabs]
- **Line Length:** Maximum [80 / 100 / 120] characters
- **Quotes:** [Single / Double] quotes preferred
- **Semicolons:** [Required / Optional]

### Documentation Standards

- **Functions:** Document all public functions with docstrings/JSDoc
- **Classes:** Include class-level documentation
- **Complex Logic:** Add inline comments for non-obvious code
- **API Endpoints:** Document with OpenAPI/Swagger

---

## Testing Strategy

### Testing Levels

1. **Unit Tests**
   - Test individual functions/methods in isolation
   - Mock external dependencies
   - Fast execution
   - Coverage target: [80% / 90%]

2. **Integration Tests**
   - Test component interactions
   - Use test databases/services
   - Validate data flow

3. **End-to-End Tests**
   - Test complete user workflows
   - Simulate production environment
   - Critical path coverage

### Running Tests

**Update when test framework is chosen:**

```bash
# Run all tests
[npm test / pytest / cargo test / mvn test]

# Run specific test file
[command to run specific test]

# Run with coverage
[command for coverage report]
```

### Test File Organization

```
tests/
├── unit/           # Unit tests
├── integration/    # Integration tests
├── e2e/           # End-to-end tests
└── fixtures/      # Test data and fixtures
```

---

## Build & Deployment

### Local Development

**Update when setup is defined:**

```bash
# Initial setup
git clone [repository-url]
cd ASI-Solutions
[install dependencies command]

# Run development server
[dev server command]

# Build for production
[build command]
```

### Environment Variables

**Required environment variables:**

```
# Add environment variables here
DATABASE_URL=
API_KEY=
SECRET_KEY=
```

### Deployment Process

**Update when deployment pipeline is established:**

1. Merge to main branch
2. CI/CD pipeline triggers
3. Run tests
4. Build artifacts
5. Deploy to [staging/production]

---

## Common Tasks

### Adding a New Feature

1. Create feature branch: `git checkout -b feature/feature-name`
2. Implement feature with tests
3. Update documentation
4. Commit with conventional commit message
5. Push and create Pull Request

### Fixing a Bug

1. Create bugfix branch: `git checkout -b fix/bug-description`
2. Write failing test that reproduces bug
3. Fix the bug
4. Verify test passes
5. Commit and create Pull Request

### Updating Dependencies

1. Check for outdated dependencies
2. Update one dependency at a time
3. Run full test suite
4. Verify application functionality
5. Commit with `chore(deps): update [dependency]`

### Refactoring Code

1. Ensure comprehensive test coverage exists
2. Create refactor branch
3. Make incremental changes
4. Run tests after each change
5. Document significant architectural changes

---

## Troubleshooting

### Common Issues

**Update as issues are encountered:**

#### Issue: [Description]
**Symptoms:** [What you see]
**Cause:** [Root cause]
**Solution:** [How to fix]

#### Issue: Build Fails
**Symptoms:** Build process exits with error
**Solution:**
1. Clear cache/build artifacts
2. Reinstall dependencies
3. Check for environment variable issues

---

## AI Assistant Guidelines

### Working with This Codebase

When working as an AI assistant on this project:

#### 1. Always Check Before Acting

- Read relevant files before making changes
- Understand the context and existing patterns
- Check for existing similar implementations
- Review recent commits for team conventions

#### 2. Code Quality Standards

- Follow established code conventions
- Write comprehensive tests for new features
- Update documentation alongside code changes
- Use meaningful variable and function names
- Add comments for complex logic

#### 3. Git Workflow

- Work on feature branches, never directly on main
- Write clear, descriptive commit messages
- Use conventional commit format
- Commit related changes together
- Push to remote after completing features

#### 4. Testing Requirements

- Write tests before or alongside implementation (TDD when appropriate)
- Ensure all tests pass before committing
- Aim for high test coverage on new code
- Test edge cases and error conditions
- Update existing tests when refactoring

#### 5. Documentation Practices

- Update CLAUDE.md when project structure changes
- Keep README.md current with setup instructions
- Document public APIs and interfaces
- Add inline comments for complex algorithms
- Update architecture docs for significant changes

#### 6. Security Considerations

- Never commit sensitive data (API keys, passwords, secrets)
- Use environment variables for configuration
- Validate all user inputs
- Follow OWASP security best practices
- Sanitize data before database queries
- Implement proper authentication and authorization

#### 7. Performance Awareness

- Consider performance implications of changes
- Optimize database queries
- Avoid unnecessary computations
- Use caching where appropriate
- Profile code for bottlenecks

#### 8. Error Handling

- Handle errors gracefully
- Provide meaningful error messages
- Log errors with appropriate context
- Don't expose sensitive information in errors
- Implement proper error recovery

#### 9. Code Review Mindset

- Review your own code before committing
- Consider maintainability and readability
- Think about future developers reading the code
- Refactor when you see code smells
- Ask questions if requirements are unclear

#### 10. Communication

- Provide clear explanations of changes
- Document design decisions
- Explain trade-offs made
- Flag potential issues or concerns
- Suggest improvements when appropriate

### Project-Specific Patterns

**Update as patterns emerge:**

- [Pattern 1: Description and when to use]
- [Pattern 2: Description and when to use]
- [Pattern 3: Description and when to use]

### Anti-Patterns to Avoid

- Don't create files without understanding project structure
- Don't bypass existing abstractions
- Don't duplicate code - refactor common functionality
- Don't commit commented-out code
- Don't mix refactoring with feature development
- Don't ignore warnings or linter errors
- Don't skip writing tests

### Task Completion Checklist

Before marking a task as complete:

- [ ] Code implements all requirements
- [ ] Tests are written and passing
- [ ] Code follows project conventions
- [ ] Documentation is updated
- [ ] No security vulnerabilities introduced
- [ ] No console errors or warnings
- [ ] Code is properly formatted
- [ ] Commit messages are descriptive
- [ ] Changes are pushed to remote

---

## Contributing to This Document

This CLAUDE.md file should be treated as a living document. Update it when:

- Project structure changes
- New conventions are established
- Technology stack is updated
- Common issues are discovered
- New patterns emerge
- Dependencies change significantly

**When updating:**
1. Update the "Last Updated" date at the top
2. Keep sections organized and clear
3. Remove outdated information
4. Add examples where helpful
5. Maintain consistent formatting

---

## Quick Reference

### Essential Commands

**Update as project tools are established:**

```bash
# Setup
git clone [url]
[install command]

# Development
[start dev server]
[run tests]
[lint code]
[format code]

# Git
git checkout -b feature/name
git add .
git commit -m "feat: description"
git push -u origin branch-name

# Build
[build command]
[run production]
```

### Important Files

**Update as project grows:**

- `CLAUDE.md` - This file, AI assistant guide
- `README.md` - Project documentation
- `[package.json/requirements.txt/Cargo.toml]` - Dependencies
- `[.env.example]` - Environment variable template
- `[.gitignore]` - Git ignore rules

### Useful Links

- **Repository:** [GitHub URL]
- **Issue Tracker:** [Issues URL]
- **Documentation:** [Docs URL]
- **CI/CD:** [Pipeline URL]
- **Deployment:** [Production URL]

---

## Notes for Future Development

### Immediate Next Steps

1. Define primary technology stack
2. Create initial project structure
3. Set up development environment
4. Configure linting and formatting tools
5. Establish CI/CD pipeline
6. Write initial tests
7. Create README.md

### Long-term Considerations

- Scalability requirements
- Performance benchmarks
- Security audit schedule
- Documentation maintenance
- Dependency update strategy
- Backward compatibility policy

---

**Remember:** This document is here to help you work effectively with this codebase. Keep it updated, refer to it often, and improve it as you learn more about the project.
