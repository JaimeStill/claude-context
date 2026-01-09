# Go Library Project

## Overview
This is a reusable Go library providing [purpose].

## Available Skills
This project uses the go-development plugin:
- **go-core**: Package design and organization
- **go-library**: Library API design, extensibility
- **go-testing**: Test patterns and coverage

## Library Design Principles

### Public API
- All public types and functions documented
- Functional options for configuration
- Return interfaces, accept interfaces

### Package Structure
```
pkg/
├── [feature]/     # Public packages
internal/
├── [impl]/        # Private implementation
```

### Versioning
- Semantic versioning (MAJOR.MINOR.PATCH)
- No breaking changes in minor versions
- Pre-release versions during development (v0.x.x)

## Commands

| Command | Purpose |
|---------|---------|
| `go test ./...` | Run all tests |
| `go test -cover ./...` | Run tests with coverage |
| `go vet ./...` | Run static analysis |

## Conventions

### Naming
- Package names: lowercase, no underscores
- Exported names: descriptive, avoid stuttering

### Documentation
- Package comment in doc.go
- Example functions for public API
- README with usage examples
