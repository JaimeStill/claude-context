# Bootstrap Patterns

Bootstrap patterns combine always-loaded context (CLAUDE.md, rules) with on-demand skills to create a layered knowledge system.

## The Bootstrap Problem

### Challenge
- Skills are powerful but only load on-demand
- CLAUDE.md is always loaded but shouldn't contain everything
- How do you ensure Claude knows about skills and uses them appropriately?

### Solution
Use CLAUDE.md to:
1. Reference available skills
2. Provide quick-reference summaries
3. Import always-needed rules

## Bootstrap Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    Always Loaded                            │
│  ┌───────────────────────────────────────────────────────┐  │
│  │ CLAUDE.md                                             │  │
│  │ - Skill references (what's available)                 │  │
│  │ - Quick reference (key principles)                    │  │
│  │ - @imports (rules, project docs)                      │  │
│  └───────────────────────────────────────────────────────┘  │
│  ┌───────────────────────────────────────────────────────┐  │
│  │ rules/*.md                                            │  │
│  │ - Core principles (always needed)                     │  │
│  │ - Conventions (consistent application)                │  │
│  └───────────────────────────────────────────────────────┘  │
├─────────────────────────────────────────────────────────────┤
│                    On-Demand                                │
│  ┌───────────────────────────────────────────────────────┐  │
│  │ skills/                                               │  │
│  │ - Detailed patterns (when editing relevant files)     │  │
│  │ - Deep knowledge (when explicitly needed)             │  │
│  │ - Examples (when implementing specific features)      │  │
│  └───────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

## User-Level Bootstrap

### ~/.claude/CLAUDE.md
```markdown
# Personal Development Defaults

## Available Plugins
The following plugins provide specialized skills:

### go-development
- **go-core**: Package design, code organization, idioms
- **go-library**: Library API design, extensibility
- **go-api**: HTTP APIs, error handling
- **go-testing**: Test patterns, coverage

These skills load automatically when working on relevant tasks.

## Quick Reference

### Go Principles
- Configuration is ephemeral: transform at boundaries, discard after init
- Interface-based interconnection: layers communicate via interfaces only
- Parameter encapsulation: >2 params → use a struct
- Black-box testing: test public API only (`package foo_test`)

## Always-Loaded Rules
@~/.claude/rules/go-principles.md
```

### ~/.claude/rules/go-principles.md
```markdown
# Go Development Principles

## Package Design
1. Single responsibility per package
2. No circular dependencies
3. Maximum one level of subdirectories

## Interface Patterns
1. Define interfaces where used, not where implemented
2. Keep interfaces minimal
3. Return interfaces, accept interfaces

## Testing
1. Black-box testing (`package foo_test`)
2. Table-driven tests for parameterized cases
3. 80%+ coverage on critical paths
```

## Project-Level Bootstrap

### project/.claude/CLAUDE.md
```markdown
# Project Name

## Context
This project uses the go-development plugin.

Primary skills:
- **go-core**: For package design and organization
- **go-api**: For HTTP endpoint development
- **go-testing**: For test implementation

## Project-Specific Patterns

### Directory Structure
- `internal/`: Private packages
- `pkg/`: Public packages
- `tests/`: Test files mirroring internal/

### Commands
- `make build` - Build the project
- `make test` - Run all tests
- `make lint` - Run linters

## Architecture Reference
@./docs/architecture.md

## Current Focus
@./_context/current-milestone.md
```

## Layered Example

### Scenario
Working on a Go API project with:
- User-level Go principles (always loaded)
- Project-specific API conventions (always loaded)
- Detailed go-api skill (loaded when editing endpoints)

### User Level (~/.claude/CLAUDE.md)
```markdown
# Personal Defaults

## Go Development
Skills available via go-development plugin.

## Core Principles
@~/.claude/rules/go-principles.md
```

### User Rules (~/.claude/rules/go-principles.md)
```markdown
# Go Principles

- Encapsulation over exposure
- Interfaces at boundaries
- Configuration transformation
```

### Project Level (project/.claude/CLAUDE.md)
```markdown
# API Project

## Context
REST API using go-development patterns.
Primary skills: go-core, go-api

## API Conventions
- All endpoints return JSON
- Use functional options for handlers
- Error responses follow RFC 7807

@./docs/api-design.md
```

### Skill (loaded when editing handlers)
```markdown
---
name: go-api
description: >
  HTTP API development patterns. Use when creating endpoints,
  handlers, middleware, or error responses.
---

# Go API Development

[Detailed patterns, examples, anti-patterns...]
```

## Decision Framework

### Put in CLAUDE.md when:
- It's a quick reference (few lines)
- It applies to every task in the project
- It's a pointer to skills or documentation

### Put in rules/ when:
- It's a standalone topic
- It needs path-specific targeting
- It should be importable by multiple CLAUDE.md files

### Put in skills/ when:
- It's detailed knowledge (>50 lines)
- It only applies to specific tasks
- It includes examples and anti-patterns

## Anti-Patterns

### Don't: Duplicate Skill Content
```markdown
# Bad: CLAUDE.md contains all skill content
## Go Patterns
[500 lines of detailed patterns]
```

### Do: Reference Skills
```markdown
# Good: CLAUDE.md references skills
## Go Patterns
The go-core skill provides detailed patterns for:
- Configuration transformation
- Interface design
- Package organization

Key principle: Configuration is ephemeral.
```

### Don't: Empty References
```markdown
# Bad: Just lists skills with no context
## Skills
- go-core
- go-api
```

### Do: Contextualized References
```markdown
# Good: Explains when skills apply
## Available Skills
- **go-core**: Use for package design and code organization
- **go-api**: Use when implementing HTTP handlers
```
