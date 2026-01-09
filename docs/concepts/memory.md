# Memory (CLAUDE.md)

CLAUDE.md files are Claude Code's memory system, persisting instructions and preferences across sessions.

## Memory Hierarchy

| Type | Location | Scope | Loading |
|------|----------|-------|---------|
| Enterprise | `/etc/claude-code/CLAUDE.md` | Organization | Highest priority |
| User | `~/.claude/CLAUDE.md` | All projects | Always loaded |
| User Rules | `~/.claude/rules/*.md` | All projects | Always loaded |
| Project | `project/.claude/CLAUDE.md` | This project | Always loaded |
| Project Rules | `project/.claude/rules/*.md` | This project | Always loaded |
| Local | `project/CLAUDE.local.md` | Personal/project | Always loaded |

## Precedence

1. Enterprise policy (highest)
2. Project memory
3. Project rules
4. User memory
5. User rules (lowest)

Higher precedence overrides lower for conflicting instructions.

## CLAUDE.md Content

### Purpose
- Project conventions and standards
- Frequently used commands
- Architectural patterns
- Development workflows
- Quick references

### Structure
```markdown
# Project Name

## Overview
Brief project description and context.

## Conventions
- Code style preferences
- Naming conventions
- File organization

## Commands
- `npm run build` - Build the project
- `npm test` - Run tests

## Patterns
Key patterns used in this project.

## References
@path/to/additional/context.md
```

## Import Syntax

CLAUDE.md can import external files:

```markdown
# My Project

Core principles:
@~/.claude/rules/go-principles.md

Project architecture:
@./docs/architecture.md

Team conventions:
@../shared/team-conventions.md
```

### Import Rules
- Relative and absolute paths supported
- Maximum recursion depth: 5 hops
- Not evaluated inside code blocks
- Symlinks supported

## Rules Directory

For modular organization:

```
project/.claude/rules/
├── code-style.md      # Code style conventions
├── testing.md         # Testing requirements
├── security.md        # Security guidelines
└── api/               # Subdirectory for API rules
    ├── rest.md
    └── graphql.md
```

### Path-Specific Rules

Rules can target specific file patterns:

```markdown
---
paths: src/api/**/*.go
---

# API Development Rules

These rules apply only when editing API files.
```

Glob patterns:
- `**/*.go` - All Go files
- `src/**/*` - All files under src/
- `*.md` - Markdown files in root
- `{src,pkg}/**/*.go` - Multiple patterns

## User-Level Memory

### ~/.claude/CLAUDE.md
```markdown
# Personal Defaults

## Preferences
- Prefer concise responses
- Use 2-space indentation

## Cross-Project Patterns
- Configuration is ephemeral
- Interface-based design

@~/.claude/rules/go-principles.md
```

### ~/.claude/rules/
```
~/.claude/rules/
├── go-principles.md   # Go conventions
├── testing.md         # Testing patterns
└── security.md        # Security guidelines
```

## Project-Level Memory

### project/.claude/CLAUDE.md
```markdown
# Project Guide

## Context
This project uses the go-development plugin.
Relevant skills: go-core, go-api, go-testing

## Project-Specific Patterns
[Conventions specific to this project]

## Commands
- `make build` - Build the project
- `make test` - Run tests

@./docs/architecture.md
```

## Viewing Loaded Memory

In Claude Code:
```
/memory
```

Shows all loaded CLAUDE.md files and rules.

## Best Practices

### Be Specific
```markdown
# Good
- Use 2-space indentation for Go files
- Run `go fmt` before committing

# Bad
- Format code properly
```

### Use Structure
Organize with clear headings and bullet points.

### Keep Updated
Review and update as the project evolves.

### Layer Appropriately
- User-level: Cross-project preferences
- Project-level: Project-specific conventions
- Rules: Modular, focused topics

### Reference Skills
Point to skills for detailed knowledge:
```markdown
## Detailed Patterns
For comprehensive Go patterns, the go-core skill provides
detailed guidance on package design and code organization.
```
