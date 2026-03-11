---
name: plan
description: Create an implementation plan for a feature/task. Gathers context, plans implementation, breaks into TODOs, outlines testing, and writes to a markdown file ready for /skill:implement.
---

# Planning Skill

Create a detailed implementation plan for a given task or feature.

## Usage

Provide the task description or feature request as an argument:

```
/skill:plan "Add user authentication with JWT tokens"
/skill:plan "Create a React component library"
```

## Instructions

Follow these steps to create a comprehensive implementation plan:

### 1. Context Gathering

First, explore the codebase to understand:
- **Project structure**: Identify the tech stack, main directories, and architecture patterns
- **Existing code**: Find relevant files, modules, or components that relate to the requested feature
- **Dependencies**: Note any libraries, frameworks, or external services already in use
- **Code conventions**: Observe naming patterns, file organization, and coding styles
- **Testing setup**: Check existing test frameworks and patterns

Use `ls`, `find`, `grep`, and `read` tools to explore the codebase thoroughly.

### 2. High-Level Plan

Create a clear, high-level implementation strategy covering:
- **Overview**: Brief description of what will be built
- **Approach**: The chosen technical approach and rationale
- **Key components**: Main modules/files that need to be created or modified
- **Integration points**: How this feature connects to existing code
- **Dependencies**: Any new libraries or services needed

### 3. TODO Breakdown

Create a detailed, actionable TODO list:
- Break down into small, concrete tasks
- Order tasks by dependency (what must be done first)
- Group related tasks logically
- Include file paths where known
- Mark prerequisites clearly

Use this format:
```
TODO list:

- [ ] Task 1: Brief description
- [ ] Task 2: Brief description
      - Sub-task if needed
- [ ] Task 3: Brief description
```

### 4. Testing Outline

Outline a comprehensive testing strategy:
- **Unit tests**: What functions/components need unit testing
- **Integration tests**: How to test component interactions
- **End-to-end tests**: If applicable, user flow testing
- **Manual testing**: Steps to verify manually
- **Test files**: Suggested test file locations

### 5. Output

Write the complete plan to a markdown file at `plans/<feature-name>.md` (use kebab-case for the filename).

The plan file must include:

```markdown
# Implementation Plan: [Feature Name]

**Created**: [Date]
**Original Request**: [User request]

## Context Summary

[Brief summary of codebase context gathered]

## High-Level Implementation Plan

### Overview
[What will be built]

### Approach
[Technical approach and rationale]

### Key Components
- [Component 1]: [Description and location]
- [Component 2]: [Description and location]

### Dependencies
- [Dependency 1]: [Purpose]
- [Dependency 2]: [Purpose]

## TODO List

- [ ] [Task 1]
- [ ] [Task 2]
...

## Testing Strategy

### Unit Tests
- [What to test]

### Integration Tests
- [How to test interactions]

### Manual Testing
1. [Step 1]
2. [Step 2]

## Files to Create/Modify

| File | Action | Purpose |
|------|--------|---------|
| path/to/file | Create/Modify | Description |

## Notes

[Any additional notes, considerations, or alternative approaches]

---

## Context Files (Auto-Generated)

The following files were examined during planning:

- [File path 1]: [Relevance]
- [File path 2]: [Relevance]
```

After writing the file, confirm its location and provide a brief summary of the plan.
