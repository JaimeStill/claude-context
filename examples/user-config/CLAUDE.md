# Personal Development Defaults

## Available Plugins

### go-development
Go development patterns and best practices. Skills available:
- **go-core**: Package design, code organization, idioms
- **go-library**: Library API design, extensibility patterns
- **go-api**: HTTP APIs, error handling, middleware
- **go-testing**: Test patterns, coverage, mocking

These skills load automatically when working on relevant tasks.

## Cross-Project Principles

When working on Go projects:
- Configuration is ephemeral: transform at boundaries, discard after init
- Interface-based interconnection: layers communicate via interfaces only
- Parameter encapsulation: >2 params → use a struct
- Black-box testing: test public API only (`package foo_test`)

## Always-Loaded Rules

@~/.claude/rules/go-principles.md
