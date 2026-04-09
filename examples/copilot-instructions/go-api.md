# Example: copilot-instructions.md for a Go backend API

> Copy this to `.github/copilot-instructions.md` and customize.

---

# Service API

## Overview

A Go REST API using Chi router and PostgreSQL. Handles user management, billing, and webhook processing for the SaaS platform.

## Tech Stack

- **Language**: Go 1.23
- **HTTP Router**: Chi v5
- **Database**: PostgreSQL 16 with sqlc (compile-time checked queries)
- **Migrations**: goose
- **Logging**: slog (structured logging)
- **Testing**: Standard library + testify for assertions
- **Config**: Environment variables loaded via `internal/config/`

## Commands

```bash
go build ./...                    # Build all packages
go test ./...                     # Run all tests
go test -race ./...               # Run with race detector
go vet ./...                      # Static analysis
golangci-lint run                 # Full linter suite
go run ./cmd/server               # Start the API server
make migrate-up                   # Apply pending migrations
make migrate-create name=foo      # Create new migration
make sqlc                         # Regenerate sqlc code
```

## Architecture

```
cmd/
├── server/            # Main API entry point
└── worker/            # Background job processor
internal/
├── handler/           # HTTP handlers (one file per resource)
├── service/           # Business logic layer
├── repository/        # Database queries (sqlc generated)
├── middleware/         # Auth, logging, rate limiting
├── model/             # Domain types
└── config/            # Configuration loading
migrations/            # SQL migration files
sqlc/                  # sqlc query definitions (edit these)
```

## Layering

Strict layering: Handler → Service → Repository

- **Handler**: Parses HTTP, calls service, writes response. No business logic.
- **Service**: Business logic. Calls repository. Does not know about HTTP.
- **Repository**: Database queries only. Uses sqlc-generated functions.

Never skip layers. Never import `repository` in `handler`.

## Conventions

- Error wrapping: `fmt.Errorf("failed to do X: %w", err)`
- Custom errors in `internal/model/errors.go` with typed sentinels
- Context propagated through all layers for cancellation and tracing
- Table-driven tests for anything with multiple cases
- Structured logging with `slog.InfoContext(ctx, "msg", "key", value)`
- All public functions need doc comments starting with the function name
- Interfaces defined where they are consumed, not where implemented

## Before Declaring Work Complete

- `go test ./...` passes
- `go vet ./...` clean
- `golangci-lint run` clean
- If DB changes: migration file created and applied cleanly
- If API changes: OpenAPI spec updated in `docs/api.yaml`

## Things to Avoid

- Do not use `panic` except in init functions
- Do not use global state (pass dependencies via constructors)
- Do not write raw SQL in handlers (use sqlc queries in repository)
- Do not add dependencies without checking stdlib first
- Do not use `interface{}` or `any` without strong justification
- Do not modify generated sqlc code (edit `.sql` files in `sqlc/` and regenerate)
- Do not use `init()` functions for anything beyond package constants
- Do not swallow errors — always wrap and return or log at the top level
