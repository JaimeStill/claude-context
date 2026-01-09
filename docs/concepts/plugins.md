# Plugins

Plugins are portable bundles that package skills, commands, agents, and hooks together.

## Plugin Structure

```
plugin-name/
├── .claude-plugin/
│   └── plugin.json       # Required: plugin manifest
├── skills/               # On-demand knowledge modules
│   └── skill-name/
│       └── SKILL.md
├── commands/             # Slash commands
│   └── command-name.md
├── agents/               # Specialized agents
│   └── agent-name.md
├── hooks/                # Event handlers
│   └── hooks.json
├── .mcp.json             # MCP server configuration (optional)
└── README.md             # Plugin documentation
```

## Plugin Manifest

The `.claude-plugin/plugin.json` file defines the plugin:

```json
{
  "name": "plugin-name",
  "description": "What this plugin provides",
  "version": "1.0.0",
  "author": {
    "name": "Author Name",
    "email": "author@example.com"
  },
  "keywords": ["relevant", "keywords"],
  "homepage": "https://github.com/user/repo",
  "repository": "https://github.com/user/repo",
  "license": "MIT"
}
```

### Required Fields
- `name`: Plugin identifier
- `description`: What the plugin provides
- `author`: Author information with at least `name`

### Optional Fields
- `version`: Semantic version
- `keywords`: For discovery
- `homepage`: Documentation URL
- `repository`: Source code URL
- `license`: License identifier

## Components

### Skills
On-demand knowledge loaded when relevant. See [Skills](skills.md).

### Commands
Slash commands invoked with `/command-name`:

```markdown
---
description: What this command does
argument-hint: <required> [optional]
allowed-tools: [Read, Glob, Grep, Bash]
---

# Command Name

Instructions for executing this command.

## Arguments
$ARGUMENTS contains user-provided arguments.

## Steps
1. First step
2. Second step
```

### Agents
Specialized agents for specific tasks:

```markdown
---
name: agent-name
description: When to use this agent
model: sonnet
---

# Agent Name

You are a specialized agent for [purpose].

## Responsibilities
- Task 1
- Task 2

## Process
1. Step 1
2. Step 2
```

### Hooks
Event handlers that run on specific triggers:

```json
{
  "hooks": [
    {
      "event": "PreToolUse",
      "matcher": {
        "tool": "Edit"
      },
      "action": "block",
      "message": "File edits require approval"
    }
  ]
}
```

Hook events:
- `SessionStart`: When a session begins
- `PreToolUse`: Before a tool is executed
- `PostToolUse`: After a tool executes
- `PreCommit`: Before git commit

## Installation

### From Local Path
```bash
ln -s /path/to/plugin ~/.claude/plugins/plugin-name
```

### From Marketplace
```bash
claude
# Then: /plugin install plugin-name
```

### Manual Copy
```bash
cp -r /path/to/plugin ~/.claude/plugins/plugin-name
```

## Plugin Locations

### User Plugins
```
~/.claude/plugins/
```
Available in all projects.

### Project Plugins
```
project/.claude/plugins/
```
Available only in that project.

## Distribution

### Git Repository
Host on GitHub/GitLab and users clone or symlink.

### Marketplace
Publish to the official marketplace for `/plugin install`.

### Direct Share
Share the plugin directory directly.

## Best Practices

### Single Responsibility
Each plugin should focus on one domain or workflow.

### Document Everything
Include a comprehensive README.md with:
- What the plugin does
- How to install
- How to use each component
- Examples

### Version Semantically
Use semantic versioning (MAJOR.MINOR.PATCH).

### Test Before Publishing
Verify all components work in multiple projects.

### Keep Skills Focused
Don't bundle unrelated skills in one plugin.
