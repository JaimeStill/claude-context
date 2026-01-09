# Project Setup

This guide explains how to set up a project with hierarchical context management.

## Quick Start

### 1. Create Project Structure

```bash
mkdir -p your-project/.claude/rules
mkdir -p your-project/.claude/skills
```

### 2. Create Project CLAUDE.md

```bash
cat > your-project/.claude/CLAUDE.md << 'EOF'
# Project Name

## Overview
Brief project description.

## Conventions
- Key convention 1
- Key convention 2

## Commands
- `make build` - Build the project
- `make test` - Run tests

## Skills
This project uses the go-development plugin.
EOF
```

### 3. Install Relevant Plugins

```bash
ln -s ~/code/claude-context/plugins/go-development ~/.claude/plugins/go-development
```

## Directory Structure

```
your-project/
├── .claude/
│   ├── CLAUDE.md           # Project memory
│   ├── rules/              # Project rules
│   │   └── api.md
│   ├── skills/             # Project-specific skills
│   │   └── project-skill/
│   │       └── SKILL.md
│   └── settings.local.json # Local settings
├── src/
└── ...
```

## Project CLAUDE.md

### Purpose
- Quick project orientation
- Reference available skills
- Document commands
- Import critical context

### Template

```markdown
# Project Name

## Overview
One paragraph describing the project purpose and architecture.

## Available Skills
This project uses patterns from installed plugins:
- **go-core**: Package design and organization
- **go-api**: HTTP endpoint development
- **go-testing**: Test implementation

Project-specific skills:
- **project-workflows**: Development workflow patterns

## Conventions

### Code Style
- Formatting preferences
- Naming conventions

### Architecture
- Directory structure overview
- Key patterns used

## Commands
- `make build` - Build the project
- `make test` - Run tests
- `make lint` - Run linters

## Quick Reference
[Key principles for this project]

## Imports
@./docs/architecture.md
@~/.claude/rules/go-principles.md
```

## Project Rules

Create focused rule files in `.claude/rules/`:

### Example: API Rules

```markdown
---
paths: internal/api/**/*.go
---

# API Development Rules

## Endpoint Design
- All endpoints return JSON
- Use RFC 7807 for error responses
- Include request ID in responses

## Handler Pattern
```go
func (h *Handler) HandleRequest(w http.ResponseWriter, r *http.Request) {
    // 1. Parse and validate input
    // 2. Execute business logic
    // 3. Format and return response
}
```

## Error Handling
- Wrap errors with context
- Log at appropriate level
- Return user-friendly messages
```

### Example: Testing Rules

```markdown
---
paths: tests/**/*_test.go
---

# Testing Rules

## Organization
- Mirror internal/ structure in tests/
- Use black-box testing (`package foo_test`)

## Patterns
- Table-driven tests for parameterized cases
- HTTP test helpers for API tests

## Coverage
- 80%+ on critical paths
- Skip external dependencies
```

## Project Skills

For project-specific knowledge too large for rules:

### Structure

```
.claude/skills/
└── project-workflows/
    └── SKILL.md
```

### Example Skill

```markdown
---
name: project-workflows
description: >
  Development workflow patterns for this project. Use when planning
  features, organizing sessions, or following project conventions.
---

# Project Workflows

## Feature Development

### Planning Phase
1. Create milestone document
2. Break into sessions
3. Define success criteria

### Implementation Phase
1. Create implementation guide
2. Follow guide step-by-step
3. Validate against criteria

### Closeout Phase
1. Run full test suite
2. Update documentation
3. Archive session documents
```

## User-Level Setup

### ~/.claude/CLAUDE.md

```markdown
# Personal Defaults

## Preferences
- Concise responses
- Minimal comments in code

## Cross-Project Patterns
When working on Go projects, apply patterns from:
- go-development plugin

@~/.claude/rules/go-principles.md
```

### ~/.claude/rules/

```
~/.claude/rules/
├── go-principles.md    # Go conventions
├── security.md         # Security patterns
└── testing.md          # Testing patterns
```

## Plugin Installation

### For Development (Symlink)

```bash
ln -s ~/code/claude-context/plugins/go-development ~/.claude/plugins/go-development
```

### For Distribution (Copy)

```bash
cp -r ~/code/claude-context/plugins/go-development ~/.claude/plugins/
```

## Verification

### Check Memory Loading

```bash
claude
# Then run: /memory
```

Should show:
- ~/.claude/CLAUDE.md
- project/.claude/CLAUDE.md
- All imported files

### Check Plugin Recognition

```bash
claude
# Then run: /plugin
```

Should list installed plugins.

### Check Skill Availability

Work on a file matching skill triggers and verify skill content influences responses.

## Migration from Existing Projects

### 1. Identify Existing Context

Look for:
- README.md conventions
- CONTRIBUTING.md guidelines
- Architecture documentation

### 2. Create CLAUDE.md

Extract key information:
```markdown
# Project Name

## From README
[Key project information]

## From CONTRIBUTING
[Development conventions]

## Commands
[Extracted from documentation]
```

### 3. Create Rules

Split large sections into focused rule files:
```bash
# From CONTRIBUTING.md code style section
touch .claude/rules/code-style.md

# From architecture docs
touch .claude/rules/architecture.md
```

### 4. Create Project Skills

For complex domain knowledge:
```bash
mkdir -p .claude/skills/domain-knowledge
```

### 5. Reference Plugins

Identify which plugins apply:
```markdown
## Available Skills
This project uses:
- go-development plugin (go-core, go-api, go-testing)
```

## Best Practices

### Layer Appropriately
- CLAUDE.md: Quick reference, pointers
- Rules: Focused, always-loaded conventions
- Skills: Detailed, on-demand knowledge

### Keep CLAUDE.md Scannable
- Use headings and bullets
- Link to details, don't include them
- Focus on "what" not "how"

### Maintain as Project Evolves
- Update when patterns change
- Add new skills for new domains
- Remove outdated content

### Reference, Don't Duplicate
- Point to skills for detailed knowledge
- Import shared rules
- Link to documentation
