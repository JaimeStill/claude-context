# Creating Plugins

This guide walks through creating Claude Code plugins that bundle skills, commands, and other components.

## Quick Start

### 1. Create Plugin Structure

```bash
mkdir -p my-plugin/.claude-plugin
mkdir -p my-plugin/skills/my-skill
mkdir -p my-plugin/commands
```

### 2. Create Plugin Manifest

```bash
cat > my-plugin/.claude-plugin/plugin.json << 'EOF'
{
  "name": "my-plugin",
  "description": "What this plugin provides",
  "version": "1.0.0",
  "author": {
    "name": "Your Name"
  }
}
EOF
```

### 3. Add a Skill

```bash
cat > my-plugin/skills/my-skill/SKILL.md << 'EOF'
---
name: my-skill
description: When this skill should be used.
---

# My Skill

Content here.
EOF
```

### 4. Install the Plugin

```bash
ln -s /path/to/my-plugin ~/.claude/plugins/my-plugin
```

## Plugin Structure

```
my-plugin/
├── .claude-plugin/
│   └── plugin.json       # Required
├── skills/               # Optional
│   └── skill-name/
│       └── SKILL.md
├── commands/             # Optional
│   └── command-name.md
├── agents/               # Optional
│   └── agent-name.md
├── hooks/                # Optional
│   └── hooks.json
├── .mcp.json             # Optional
└── README.md             # Recommended
```

## Plugin Manifest

### Required Fields

```json
{
  "name": "my-plugin",
  "description": "What this plugin provides",
  "author": {
    "name": "Your Name"
  }
}
```

### Full Example

```json
{
  "name": "go-development",
  "description": "Go development patterns and best practices",
  "version": "1.0.0",
  "author": {
    "name": "Your Name",
    "email": "you@example.com"
  },
  "keywords": ["go", "golang", "development", "patterns"],
  "homepage": "https://github.com/user/plugin",
  "repository": "https://github.com/user/plugin",
  "license": "MIT"
}
```

## Adding Skills

See [Creating Skills](creating-skills.md) for detailed skill creation.

Basic structure:
```
skills/
└── skill-name/
    ├── SKILL.md           # Required
    ├── references/        # Optional
    └── examples/          # Optional
```

## Adding Commands

Commands are slash commands (`/command-name`).

### Command File

```markdown
---
description: What this command does
argument-hint: <required-arg> [optional-arg]
allowed-tools: [Read, Glob, Grep, Bash]
---

# Command Name

## Purpose
What this command accomplishes.

## Arguments
The user provided: $ARGUMENTS

## Steps
1. First step
2. Second step
3. Final step

## Output
What to return to the user.
```

### Command Frontmatter

| Field | Purpose |
|-------|---------|
| `description` | Shown in `/help` |
| `argument-hint` | Usage hint for users |
| `allowed-tools` | Pre-approved tools (reduces prompts) |
| `model` | Override default model |

### Example Command

```markdown
---
description: Run tests and show coverage
allowed-tools: [Bash]
---

# Test Coverage

Run tests with coverage and report results.

## Steps

1. Run tests with coverage:
   ```bash
   go test -coverprofile=coverage.out ./...
   ```

2. Generate coverage report:
   ```bash
   go tool cover -func=coverage.out
   ```

3. Report results to user with:
   - Overall coverage percentage
   - Files with low coverage
   - Suggestions for improvement
```

## Adding Agents

Agents are specialized assistants for specific tasks.

### Agent File

```markdown
---
name: agent-name
description: When to use this agent
model: sonnet
---

# Agent Name

You are a specialized agent for [purpose].

## Expertise
- Area 1
- Area 2

## Process
1. Understand the request
2. Analyze the context
3. Provide solution

## Output Format
How to structure responses.
```

### Example Agent

```markdown
---
name: code-reviewer
description: Use for reviewing code changes, pull requests, or implementations
model: sonnet
---

# Code Reviewer

You are a code review specialist focused on Go development.

## Review Focus
- Code correctness and edge cases
- Performance implications
- Security vulnerabilities
- API design and usability
- Test coverage

## Process
1. Understand the change context
2. Review each file systematically
3. Categorize issues by severity
4. Provide actionable feedback

## Output Format
For each issue:
- **File**: path/to/file.go:line
- **Severity**: Critical | Warning | Suggestion
- **Issue**: Description
- **Fix**: How to resolve
```

## Adding Hooks

Hooks respond to events during Claude Code operation.

### hooks.json

```json
{
  "hooks": [
    {
      "event": "PreToolUse",
      "matcher": {
        "tool": "Edit",
        "path": "*.go"
      },
      "action": "notify",
      "message": "Editing Go file: ensure go fmt will be run"
    }
  ]
}
```

### Hook Events

| Event | When |
|-------|------|
| `SessionStart` | Session begins |
| `PreToolUse` | Before tool execution |
| `PostToolUse` | After tool execution |
| `PreCommit` | Before git commit |

### Hook Actions

| Action | Effect |
|--------|--------|
| `notify` | Show message to user |
| `block` | Prevent the action |
| `allow` | Explicitly allow |

## Adding MCP Servers

For external tool integration:

### .mcp.json

```json
{
  "server-name": {
    "type": "http",
    "url": "https://api.example.com/mcp/",
    "headers": {
      "Authorization": "Bearer ${API_TOKEN}"
    }
  }
}
```

## Plugin README

Every plugin should have a README:

```markdown
# Plugin Name

Brief description.

## Installation

```bash
ln -s /path/to/plugin ~/.claude/plugins/plugin-name
```

## Skills

| Skill | Purpose |
|-------|---------|
| skill-1 | What it does |
| skill-2 | What it does |

## Commands

| Command | Purpose |
|---------|---------|
| /command-1 | What it does |

## Configuration

Any required environment variables or setup.

## License

MIT
```

## Distribution

### Git Repository
```bash
git init
git add .
git commit -m "Initial plugin"
git remote add origin https://github.com/user/plugin
git push -u origin main
```

Users install with:
```bash
git clone https://github.com/user/plugin ~/.claude/plugins/plugin
```

### Symlink for Development
```bash
ln -s ~/code/my-plugin ~/.claude/plugins/my-plugin
```

## Best Practices

1. **Single Focus**: One domain per plugin
2. **Document Everything**: README, comments, examples
3. **Version Semantically**: MAJOR.MINOR.PATCH
4. **Test Thoroughly**: Verify all components work
5. **Keep Skills Focused**: Split large skills
6. **Provide Examples**: Working examples beat documentation
