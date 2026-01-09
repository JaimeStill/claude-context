# Go Development Principles

Quick reference for core Go development principles.

## Core Principles

1. **Configuration is ephemeral**: Transform at boundaries, discard after initialization
2. **Interface-based interconnection**: Layers communicate via interfaces only
3. **Parameter encapsulation**: More than 2 parameters? Use a struct
4. **Single responsibility packages**: One clear purpose per package
5. **Black-box testing**: Test public API only (`package foo_test`)

## Package Design

- Maximum one level of subdirectories
- Define interfaces where used, not implemented
- Keep interfaces minimal

## Testing

- Tests in `tests/` mirroring `internal/`
- Table-driven tests for parameterized cases
- 80%+ coverage on critical paths
