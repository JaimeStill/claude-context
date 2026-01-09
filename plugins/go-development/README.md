# go-development

Go development principles, patterns, and best practices extracted from production projects.

## Installation

```bash
ln -s ~/code/claude-context/plugins/go-development ~/.claude/plugins/go-development
```

## Skills

| Skill | Purpose | Triggers |
|-------|---------|----------|
| go-core | Core Go patterns and idioms | Package design, code organization, .go files |
| go-library | Library development patterns | Library APIs, extensibility, pkg/ directories |
| go-api | HTTP API development | Endpoints, handlers, middleware |
| go-testing | Testing conventions | Test files, coverage, _test.go files |
| go-containers | Container and infrastructure | Dockerfiles, external binaries |
| imagemagick | ImageMagick integration | Image processing, document rendering |

## Skills Overview

### go-core
Core Go development patterns including:
- Configuration transformation (ephemeral config)
- Encapsulation and data access
- Layered code organization
- Parameter encapsulation
- Interface-based interconnection
- Package dependency hierarchy
- Modern Go idioms (Go 1.25+)

### go-library
Library development patterns:
- Format extensibility
- Provider-format separation
- Capability composition
- Library scope definition
- Supplemental package patterns

### go-api
HTTP API development:
- Option merging behavior
- Error type categorization
- Functional options pattern

### go-testing
Testing conventions:
- Test organization (tests/ directory)
- Black-box testing
- Table-driven tests
- HTTP mocking
- Coverage success criteria

### go-containers
Container and infrastructure:
- External binary integration
- Containerization patterns
- Dependency verification

### imagemagick
ImageMagick integration:
- Command building
- Temporary file handling
- Error formatting

## Quick Reference

Core principles always applicable to Go projects:

1. **Configuration is ephemeral**: Transform at boundaries, discard after initialization
2. **Interface-based interconnection**: Layers communicate via interfaces only
3. **Parameter encapsulation**: More than 2 parameters? Use a struct
4. **Black-box testing**: Test public API only (`package foo_test`)
5. **Single responsibility packages**: One clear purpose per package

## Usage

Skills are automatically invoked based on context:
- Editing a `.go` file triggers go-core
- Editing a `_test.go` file triggers go-testing
- Discussing API design triggers go-api
- Working with Dockerfiles triggers go-containers

## License

MIT
