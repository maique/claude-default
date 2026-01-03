# CLAUDE.md - AI Assistant Guide

This document provides comprehensive guidance for AI assistants (like Claude) working on this codebase. It outlines the repository structure, development workflows, coding conventions, and best practices.

## Repository Overview

**Repository:** maique/claude-default
**Status:** New repository - codebase structure to be established
**Git Remote:** http://127.0.0.1:18411/git/maique/claude-default

## Table of Contents

1. [Repository Structure](#repository-structure)
2. [Development Workflow](#development-workflow)
3. [Git Conventions](#git-conventions)
4. [Code Quality Standards](#code-quality-standards)
5. [AI Assistant Guidelines](#ai-assistant-guidelines)
6. [Common Tasks](#common-tasks)

---

## Repository Structure

### Current State
This is a new repository. As the codebase develops, update this section with:
- Source code directories (`src/`, `lib/`, etc.)
- Configuration files
- Test directories
- Documentation structure
- Build/deployment artifacts

### Expected Structure (To Be Established)
```
.
├── .git/                 # Git version control
├── src/                  # Source code (to be created)
├── test/                 # Test files (to be created)
├── docs/                 # Documentation (to be created)
├── README.md             # Project overview (to be created)
├── CLAUDE.md             # This file - AI assistant guide
├── package.json          # Dependencies (if Node.js project)
├── .gitignore            # Git ignore patterns
└── LICENSE               # License file
```

---

## Development Workflow

### Branch Strategy

**Feature Branches:**
- All development work happens on feature branches
- Branch naming: `claude/<feature-description>-<session-id>`
- Example: `claude/add-authentication-abc123`

**Main Branch:**
- Protected branch (when established)
- Only updated through pull requests
- Must pass all CI/CD checks

### Development Process

1. **Start Work:**
   ```bash
   git checkout -b claude/<feature-name>-<session-id>
   ```

2. **Make Changes:**
   - Write code following conventions
   - Test thoroughly
   - Keep commits atomic and focused

3. **Commit Changes:**
   ```bash
   git add <relevant-files>
   git commit -m "Description of changes"
   ```

4. **Push to Remote:**
   ```bash
   git push -u origin claude/<branch-name>
   ```

5. **Create Pull Request:**
   - Use GitHub CLI or web interface
   - Provide clear description
   - Link related issues

---

## Git Conventions

### Commit Messages

Follow conventional commit format:

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, etc.)
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks

**Examples:**
```
feat(auth): add JWT authentication

Implement JWT-based authentication with refresh tokens.
Includes middleware for protected routes.

Closes #123
```

```
fix(api): handle null responses from external service

Add null checking before processing API responses to prevent
crashes when external service returns unexpected data.
```

### Branch Naming

- Feature: `claude/add-<feature>-<session-id>`
- Bugfix: `claude/fix-<issue>-<session-id>`
- Refactor: `claude/refactor-<component>-<session-id>`

### Push Strategy

- Always use: `git push -u origin <branch-name>`
- Branch must start with `claude/` and end with session ID
- Retry on network failures with exponential backoff (2s, 4s, 8s, 16s)

---

## Code Quality Standards

### General Principles

1. **Simplicity First:**
   - Avoid over-engineering
   - Don't add features not explicitly requested
   - Keep solutions focused and minimal

2. **Security:**
   - Prevent OWASP Top 10 vulnerabilities
   - Validate at system boundaries (user input, external APIs)
   - Never commit secrets or credentials

3. **Code Organization:**
   - Keep related code together
   - Use clear, descriptive names
   - Maintain consistent style

### Security Checklist

- [ ] No command injection vulnerabilities
- [ ] No XSS (Cross-Site Scripting) vulnerabilities
- [ ] No SQL injection vulnerabilities
- [ ] No hardcoded secrets or API keys
- [ ] Proper input validation at boundaries
- [ ] Secure authentication/authorization

### Testing Requirements

- Write tests for new features
- Maintain existing test coverage
- Run full test suite before committing
- Document test scenarios

---

## AI Assistant Guidelines

### Before Making Changes

1. **Read First:**
   - Never propose changes to code you haven't read
   - Understand existing patterns before modifying
   - Check for similar implementations in the codebase

2. **Plan Complex Tasks:**
   - Use TodoWrite tool for multi-step tasks
   - Break down large features into smaller steps
   - Track progress systematically

3. **Ask When Unclear:**
   - Clarify ambiguous requirements
   - Confirm architectural decisions
   - Verify assumptions about desired behavior

### During Development

1. **Minimal Changes:**
   - Only change what's necessary
   - Don't refactor unrelated code
   - Avoid adding "nice to have" features

2. **Documentation:**
   - Only add comments where logic isn't self-evident
   - Update existing documentation when changing behavior
   - Don't add documentation not explicitly requested

3. **Error Handling:**
   - Only validate at system boundaries
   - Trust internal code and framework guarantees
   - Avoid error handling for impossible scenarios

### After Making Changes

1. **Test Thoroughly:**
   - Run existing test suite
   - Test new functionality
   - Verify no regressions

2. **Clean Commits:**
   - Make atomic commits
   - Write clear commit messages
   - Don't commit debugging code or comments

3. **Review Changes:**
   - Check for security issues
   - Ensure code follows conventions
   - Verify all requested features are complete

---

## Common Tasks

### Starting a New Feature

```bash
# Create and switch to feature branch
git checkout -b claude/add-new-feature-msqXx

# Make changes to codebase
# ...

# Stage and commit
git add .
git commit -m "feat: add new feature"

# Push to remote
git push -u origin claude/add-new-feature-msqXx

# Create PR (using GitHub CLI)
gh pr create --title "Add new feature" --body "Description..."
```

### Fixing a Bug

```bash
# Create bugfix branch
git checkout -b claude/fix-bug-description-msqXx

# Identify and fix the bug
# ...

# Add tests to prevent regression
# ...

# Commit and push
git add .
git commit -m "fix: resolve issue with component X"
git push -u origin claude/fix-bug-description-msqXx
```

### Running Tests

```bash
# Run all tests (update based on project setup)
npm test

# Run specific test suite
npm test -- <test-file>

# Run with coverage
npm test -- --coverage
```

### Code Review Checklist

Before requesting review:
- [ ] All tests pass
- [ ] No console.log or debugging code
- [ ] Code follows project conventions
- [ ] Security vulnerabilities addressed
- [ ] Documentation updated if needed
- [ ] Commit messages are clear
- [ ] No unnecessary files committed

---

## Project-Specific Notes

### Technology Stack
*To be determined as project develops*

Update this section with:
- Programming language(s)
- Frameworks and libraries
- Build tools
- Testing frameworks
- CI/CD pipeline details

### Configuration Files
*To be created as needed*

Document important configuration files:
- Environment variables
- Build configuration
- Linting/formatting rules
- Editor settings

### Dependencies
*To be tracked in package.json or equivalent*

Document:
- Production dependencies
- Development dependencies
- Version constraints
- Update policy

---

## Updating This Document

This CLAUDE.md file should be kept up-to-date as the project evolves:

1. **After major structural changes:** Update the Repository Structure section
2. **When adding new workflows:** Document them in the Development Workflow section
3. **When establishing new conventions:** Add them to the appropriate section
4. **When discovering patterns:** Share them in Project-Specific Notes

**Last Updated:** 2026-01-03
**Status:** Initial version for new repository

---

## Resources

- [Conventional Commits](https://www.conventionalcommits.org/)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [GitHub Flow](https://guides.github.com/introduction/flow/)

## Questions or Issues?

If you encounter patterns or situations not covered in this guide, document them here or create an issue for discussion.
