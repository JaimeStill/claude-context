# Go Full-Stack Project

## Overview
Full-stack application with Go backend and [frontend framework].

## Available Skills
This project uses the go-development plugin:
- **go-core**: Package design and organization
- **go-api**: HTTP handlers, middleware, errors
- **go-testing**: Test patterns and mocking
- **go-containers**: Docker and deployment

## Project Structure
```
.
├── cmd/
│   └── server/        # Application entry point
├── internal/
│   ├── api/           # HTTP handlers
│   ├── service/       # Business logic
│   ├── repository/    # Data access
│   └── config/        # Configuration
├── pkg/               # Public packages
├── web/               # Frontend assets
├── tests/             # Test files
├── docker/            # Docker configs
└── deployments/       # Deployment manifests
```

## Commands

| Command | Purpose |
|---------|---------|
| `make dev` | Start development (hot reload) |
| `make test` | Run all tests |
| `make build` | Build for production |
| `make docker` | Build Docker image |

## Development Workflow

### Backend
- `go run ./cmd/server` for development
- Tests in `tests/` directory
- Config via environment variables

### Frontend
- Development server with hot reload
- Production build output to `web/dist/`

### Deployment
- Multi-stage Docker build
- Health check endpoint at `/health`
- Graceful shutdown handling

## Conventions

### API
- Versioned routes: `/api/v1/...`
- Consistent error format
- Request ID in all responses

### Database
- Migrations in `migrations/`
- Repository pattern for data access
