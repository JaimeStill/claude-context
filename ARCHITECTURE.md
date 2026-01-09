# Architecture

This document explains the hierarchical context architecture for Claude Code, combining skills, plugins, CLAUDE.md, and rules into a cohesive system.

## Core Concepts

### Loading Behavior

Claude Code has two distinct loading behaviors for context:

| Behavior | Mechanism | Use Case |
|----------|-----------|----------|
| **Always Loaded** | CLAUDE.md, rules/ | Core principles, conventions, quick references |
| **On-Demand** | Skills | Specialized knowledge, detailed patterns, large references |

### Progressive Disclosure

Skills use progressive disclosure to manage context efficiently:

1. **Level 1 (Metadata)**: Skill name and description loaded at startup
2. **Level 2 (Full SKILL.md)**: Complete instructions when Claude determines relevance
3. **Level 3+ (Linked Resources)**: Additional files loaded as needed

This means skills can be arbitrarily large without consuming context until needed.

## Layer Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    Layer 1: User-Level                          │
│  ~/.claude/CLAUDE.md              Always loaded, all projects   │
│  ~/.claude/rules/*.md             Always loaded, all projects   │
├─────────────────────────────────────────────────────────────────┤
│                    Layer 2: Plugin Skills                       │
│  ~/.claude/plugins/*/skills/      On-demand, all projects       │
├─────────────────────────────────────────────────────────────────┤
│                    Layer 3: Project-Level                       │
│  project/.claude/CLAUDE.md        Always loaded, this project   │
│  project/.claude/rules/*.md       Always loaded, this project   │
├─────────────────────────────────────────────────────────────────┤
│                    Layer 4: Project Skills                      │
│  project/.claude/skills/          On-demand, this project       │
└─────────────────────────────────────────────────────────────────┘
```

### Layer Precedence

Higher layers take precedence over lower layers:
- Project-level overrides user-level
- Project rules override user rules
- Project skills are specific to that project context

### Bootstrap Pattern

CLAUDE.md files can reference skills to create a layered context:

```markdown
# Project Guide

## Available Skills
This project uses patterns from the go-development plugin:
- **go-core**: Core patterns (invoked when editing Go files)
- **go-testing**: Test conventions (invoked when editing test files)

## Quick Reference
[Always-loaded summary of key principles]

@~/.claude/rules/go-principles.md
```

The `@import` syntax pulls in additional always-loaded content.

## Plugin Structure

Plugins bundle related functionality:

```
plugin-name/
├── .claude-plugin/
│   └── plugin.json       # Required: name, description, author
├── skills/               # On-demand knowledge
│   └── skill-name/
│       └── SKILL.md
├── commands/             # Slash commands (/command-name)
│   └── command.md
├── agents/               # Specialized agents
│   └── agent.md
├── hooks/                # Event handlers
│   └── hooks.json
└── README.md
```

### Plugin Manifest

```json
{
  "name": "plugin-name",
  "description": "What this plugin provides",
  "version": "1.0.0",
  "author": {
    "name": "Author Name"
  },
  "keywords": ["relevant", "keywords"]
}
```

## Skill Structure

Skills are markdown files with YAML frontmatter:

```markdown
---
name: skill-name
description: >
  When this skill should be invoked. Include trigger keywords,
  file patterns, and use cases.
---

# Skill Title

## When This Skill Applies
[Explicit trigger conditions]

## Principles
[Core principles with examples]

## Patterns
[Code patterns]

## Anti-Patterns
[What to avoid]
```

### Skill Trigger Design

The `description` field is critical - it tells Claude when to load the skill:

```yaml
description: >
  Use for Go package design, code organization, configuration patterns,
  interface definitions, or when editing .go files. Triggers: package
  structure, dependency hierarchy, interface contracts, config transformation.
```

Include:
- File patterns (`.go` files, `_test.go` files)
- Keywords (package design, interface, configuration)
- Use cases (code organization, API design)

## Rules Structure

Rules are always-loaded markdown files:

```
~/.claude/rules/
├── go-principles.md      # Always loaded for Go projects
├── testing.md            # Always loaded testing conventions
└── security.md           # Always loaded security guidelines

project/.claude/rules/
├── api-conventions.md    # Project-specific API rules
└── database.md           # Project-specific database rules
```

### Path-Specific Rules

Rules can target specific file patterns:

```markdown
---
paths: src/api/**/*.go
---

# API Development Rules

These rules apply only to files matching `src/api/**/*.go`.
```

## CLAUDE.md Import Syntax

CLAUDE.md files can import content using `@path`:

```markdown
# Project Guide

Core principles from shared rules:
@~/.claude/rules/go-principles.md

Project-specific context:
@./docs/architecture.md

Import limitations:
- Maximum recursion depth: 5 hops
- Not evaluated inside code blocks
```

## Installation Patterns

### Symlink (Development)

For active development or local plugins:

```bash
ln -s ~/code/claude-context/plugins/go-development ~/.claude/plugins/go-development
```

### Copy (Distribution)

For distributing to others:

```bash
cp -r ~/code/claude-context/plugins/go-development ~/.claude/plugins/
```

### Marketplace (Future)

Plugins can be published to marketplaces for `/plugin install` workflow.

## Verification

### Check Plugin Recognition

```bash
claude
# Then run: /plugin
# Should list installed plugins including go-development
```

### Check Memory Loading

```bash
claude
# Then run: /memory
# Should show loaded CLAUDE.md files and rules
```

### Check Skill Availability

In a Claude Code session, skills are listed in the available tools when their trigger conditions match the current context.
