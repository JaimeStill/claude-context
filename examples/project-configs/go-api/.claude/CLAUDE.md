# Go API Project

## Overview
HTTP API service providing [purpose].

## Available Skills
This project uses the go-development plugin:
- **go-core**: Package design and organization
- **go-api**: HTTP handlers, middleware, errors
- **go-testing**: Test patterns and mocking

## API Design Principles

### Endpoints
- RESTful resource naming
- Consistent response format
- RFC 7807 error responses

### Handler Pattern
```go
func (h *Handler) Handle(w http.ResponseWriter, r *http.Request) {
    // 1. Parse request
    // 2. Validate input
    // 3. Execute business logic
    // 4. Return response
}
```

## Project Structure
```
internal/
├── api/           # HTTP handlers
├── service/       # Business logic
├── repository/    # Data access
└── config/        # Configuration
```

## Commands

| Command | Purpose |
|---------|---------|
| `make run` | Start development server |
| `make test` | Run all tests |
| `make build` | Build for production |

## Conventions

### Responses
- Success: `{"data": {...}, "request_id": "..."}`
- Error: `{"error": {"type": "...", "code": "...", "message": "..."}}`

### Middleware
- RequestID on all requests
- Logging with structured output
- Recovery from panics
