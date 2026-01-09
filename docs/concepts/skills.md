# Skills

Skills are on-demand knowledge modules that Claude loads when relevant to the current task.

## How Skills Work

### Progressive Disclosure

Skills use a multi-level loading strategy:

1. **Metadata Only**: At startup, Claude receives skill names and descriptions
2. **Full Content**: When Claude determines a skill is relevant, it loads the full SKILL.md
3. **Linked Resources**: Additional files referenced in SKILL.md load as needed

This means skills can contain extensive knowledge without consuming context until needed.

### Trigger Mechanism

Claude decides to load a skill based on:
- Keywords in the skill description
- File patterns being edited
- User requests matching skill scope
- Context suggesting skill relevance

## SKILL.md Structure

```markdown
---
name: skill-name
description: >
  Detailed description of when this skill applies. Include trigger
  keywords, file patterns, and explicit use cases.
---

# Skill Title

## When This Skill Applies

Explicit list of scenarios:
- Editing specific file types
- Working on specific features
- User asks about specific topics

## Principles

Numbered principles with explanations and examples.

## Patterns

Code patterns with examples.

## Anti-Patterns

What to avoid and why.

## References

Links to additional resources (loaded on-demand).
```

## Description Design

The description is critical for skill triggering. Include:

### Keywords
```yaml
description: >
  Use for package design, interface definitions, dependency injection,
  configuration management, and code organization.
```

### File Patterns
```yaml
description: >
  Triggers when editing .go files, particularly in pkg/ or internal/
  directories.
```

### Use Cases
```yaml
description: >
  Invoke when designing library APIs, structuring packages, or
  implementing extensibility patterns.
```

### Combined Example
```yaml
description: >
  Go core development patterns. Use for package design, code organization,
  configuration patterns, interface definitions, or when editing .go files.
  Triggers: package structure, dependency hierarchy, interface contracts,
  config transformation, encapsulation, layered organization.
```

## Skill Locations

### Plugin Skills
```
~/.claude/plugins/plugin-name/skills/skill-name/SKILL.md
```
Available across all projects with the plugin installed.

### User Skills
```
~/.claude/skills/skill-name/SKILL.md
```
Available across all projects.

### Project Skills
```
project/.claude/skills/skill-name/SKILL.md
```
Available only in that project.

## Bundled Resources

Skills can include additional files:

```
skill-name/
├── SKILL.md           # Main skill file
├── references/        # Reference documentation
│   ├── patterns.md
│   └── examples.md
├── scripts/           # Utility scripts
│   └── validate.sh
└── templates/         # Code templates
    └── component.go
```

Reference these from SKILL.md:
```markdown
For detailed patterns, see [patterns reference](references/patterns.md).
```

## Best Practices

### Keep SKILL.md Focused
Put the most important content in SKILL.md. Use references/ for details.

### Write Clear Triggers
Be specific about when the skill applies. Vague descriptions lead to missed or spurious triggers.

### Use Examples
Include concrete code examples, not just principles.

### Document Anti-Patterns
Explain what to avoid and why - this prevents common mistakes.

### Version Your Skills
Include version in frontmatter for tracking changes:
```yaml
---
name: skill-name
description: ...
version: 1.0.0
---
```
