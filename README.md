# claude-context

A blueprint and reference implementation for hierarchical context management in Claude Code.

## Overview

This repository demonstrates how to combine Claude Code's context features into a cohesive, layered architecture:

- **Skills**: On-demand knowledge loaded via progressive disclosure
- **Plugins**: Portable bundles containing skills, commands, and hooks
- **CLAUDE.md**: Always-loaded project and user-level memory
- **Rules**: Always-loaded cross-project conventions

## Architecture

```
Layer 1: User-Level (always loaded)
├── ~/.claude/CLAUDE.md                # Personal defaults
└── ~/.claude/rules/*.md               # Cross-project rules

Layer 2: Plugin Skills (on-demand)
└── ~/.claude/plugins/*/skills/        # Loaded when triggered

Layer 3: Project-Level (always loaded for project)
├── project/.claude/CLAUDE.md          # Project defaults
└── project/.claude/rules/*.md         # Project rules

Layer 4: Project Skills (on-demand)
└── project/.claude/skills/            # Project-specific skills
```

## Quick Start

### Install Go Development Skills

```bash
# Clone this repository
git clone https://github.com/JaimeStill/claude-context ~/code/claude-context

# Symlink skills directly to ~/.claude/skills/
mkdir -p ~/.claude/skills
for skill in go-core go-library go-api go-testing go-containers imagemagick; do
  ln -sf ~/code/claude-context/plugins/go-development/skills/$skill ~/.claude/skills/$skill
done

# Symlink rules for always-loaded context
mkdir -p ~/.claude/rules
ln -sf ~/code/claude-context/rules/go-principles.md ~/.claude/rules/go-principles.md
```

### Verify Installation

Start a fresh Claude Code session in a Go project:
```
# Check memory includes go-principles
/memory

# Invoke a skill directly
/go-core
```

### Uninstall

```bash
# Remove skill symlinks
for skill in go-core go-library go-api go-testing go-containers imagemagick; do
  rm -f ~/.claude/skills/$skill
done

# Remove rules symlink
rm -f ~/.claude/rules/go-principles.md
```

### Symlink Reference

After installation, these symlinks exist:

| Symlink | Target |
|---------|--------|
| `~/.claude/skills/go-core` | `~/code/claude-context/plugins/go-development/skills/go-core` |
| `~/.claude/skills/go-library` | `~/code/claude-context/plugins/go-development/skills/go-library` |
| `~/.claude/skills/go-api` | `~/code/claude-context/plugins/go-development/skills/go-api` |
| `~/.claude/skills/go-testing` | `~/code/claude-context/plugins/go-development/skills/go-testing` |
| `~/.claude/skills/go-containers` | `~/code/claude-context/plugins/go-development/skills/go-containers` |
| `~/.claude/skills/imagemagick` | `~/code/claude-context/plugins/go-development/skills/imagemagick` |
| `~/.claude/rules/go-principles.md` | `~/code/claude-context/rules/go-principles.md` |

### Use Templates for New Projects

Copy templates to bootstrap new projects:

```bash
# Copy project CLAUDE.md template
cp ~/code/claude-context/templates/project-claude-md.md ~/your-project/.claude/CLAUDE.md

# Copy user CLAUDE.md template
cp ~/code/claude-context/templates/user-claude-md.md ~/.claude/CLAUDE.md
```

## Repository Structure

```
claude-context/
├── docs/                    # Documentation
│   ├── concepts/           # Core concepts explained
│   └── guides/             # How-to guides
├── templates/              # Starter templates
│   ├── plugin/            # Plugin template
│   ├── skill/             # Standalone skill template
│   └── *.md               # CLAUDE.md templates
├── plugins/                # Working plugins
│   └── go-development/    # Case study: Go development
├── rules/                  # Example rules
└── examples/               # Example configurations
```

## Documentation

### Concepts
- [Skills](docs/concepts/skills.md) - How skills work with progressive disclosure
- [Plugins](docs/concepts/plugins.md) - Plugin structure and distribution
- [Memory](docs/concepts/memory.md) - CLAUDE.md and rules hierarchy
- [Bootstrap](docs/concepts/bootstrap.md) - Layering patterns

### Guides
- [Creating Skills](docs/guides/creating-skills.md)
- [Creating Plugins](docs/guides/creating-plugins.md)
- [Project Setup](docs/guides/project-setup.md)

## Case Study: Go Development Plugin

The `plugins/go-development/` directory contains a complete plugin demonstrating these patterns with real-world Go development principles extracted from production projects.

### Skills Included

| Skill | Purpose |
|-------|---------|
| go-core | Core Go patterns, idioms, and code organization |
| go-library | Library development and API design |
| go-api | HTTP API development patterns |
| go-testing | Testing conventions and patterns |
| go-containers | Container and infrastructure patterns |
| imagemagick | ImageMagick integration patterns |

## License

MIT
