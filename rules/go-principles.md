# Go Development Principles

Quick reference for core Go development principles. For detailed patterns, see the go-development plugin skills.

## Core Principles

1. **Configuration is ephemeral**: Transform at boundaries, discard after initialization
2. **Interface-based interconnection**: Layers communicate via interfaces only
3. **Parameter encapsulation**: More than 2 parameters? Use a struct
4. **Encapsulation over exposure**: Provide semantic getters, hide internal structure
5. **Single responsibility packages**: One clear purpose per package
6. **Unidirectional dependencies**: Lower layers cannot import higher layers
7. **Black-box testing**: Test public API only (`package foo_test`)

## Package Design

- Maximum one level of subdirectories
- Define interfaces where used, not where implemented
- Keep interfaces minimal
- Lower-level packages define contracts, higher-level packages implement

## Modern Idioms (Go 1.25+)

```go
// WaitGroup.Go()
wg.Go(func() { /* work */ })

// Integer range
for range n { /* iterate n times */ }

// min/max builtins
limit := min(requested, maxAllowed)

// errors.Join
return errors.Join(errs...)
```

## Testing

- Tests in `tests/` mirroring `internal/`
- Table-driven tests for parameterized cases
- 80%+ coverage on critical paths
- Skip gracefully for missing dependencies

## Error Handling

- Wrap errors with context
- Define domain-specific error types
- Implement `Unwrap()` for error chains
