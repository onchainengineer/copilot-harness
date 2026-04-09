# Example: copilot-instructions.md for a monorepo

> Copy this to `.github/copilot-instructions.md` and customize.

---

# Acme Platform Monorepo

## Overview

A monorepo containing the full Acme platform: web frontend, mobile apps, backend services, and shared libraries. Managed with pnpm workspaces and Turborepo.

## Structure

```
acme-platform/
├── apps/
│   ├── web/           # Next.js web app
│   ├── mobile/        # React Native app
│   ├── admin/         # Admin dashboard
│   └── docs/          # Documentation site
├── services/
│   ├── api/           # Main REST API (Go)
│   ├── workers/       # Background workers (Go)
│   └── ml/            # ML inference service (Python)
├── packages/
│   ├── ui/            # Shared React components
│   ├── types/         # Shared TypeScript types
│   ├── eslint-config/ # Shared ESLint config
│   └── sdk/           # Client SDK
└── infra/             # Terraform and Kubernetes manifests
```

## Tech Stacks by Directory

| Path | Language | Framework |
|------|----------|-----------|
| `apps/web/` | TypeScript | Next.js 15 |
| `apps/mobile/` | TypeScript | React Native + Expo |
| `apps/admin/` | TypeScript | Vite + React |
| `services/api/` | Go 1.23 | Chi router |
| `services/workers/` | Go 1.23 | Custom worker pool |
| `services/ml/` | Python 3.12 | FastAPI |
| `packages/ui/` | TypeScript | React |

**For detailed rules specific to each area, see the `.github/instructions/` directory.**

## Top-Level Commands

```bash
pnpm install                    # Install all workspace dependencies
pnpm dev                        # Start all dev servers via Turborepo
pnpm build                      # Build all apps and packages
pnpm test                       # Run all tests across workspaces
pnpm lint                       # Lint all workspaces
pnpm typecheck                  # Type check all TypeScript

# Per-workspace
pnpm --filter web dev           # Start only the web app
pnpm --filter api test          # Run only API tests
```

## Cross-Cutting Conventions

- **Packages** (`packages/*`): Must be buildable standalone. No circular deps.
- **Apps** (`apps/*`): Consume packages. Never import from another app.
- **Services** (`services/*`): Independent deployables. Communicate via HTTP/gRPC.
- **Shared types**: Live in `packages/types`. Keep in sync with Go structs manually.
- **Internal packages**: Use `@acme/*` scope (not published to npm)
- **Versioning**: Apps use SemVer. Packages are unversioned (monorepo internal).

## Conventional Commits with Scope

```
feat(web): add user profile page
fix(api): handle null user in billing service
refactor(ui): simplify Button component
```

Valid scopes: `web`, `mobile`, `admin`, `api`, `workers`, `ml`, `ui`, `types`, `sdk`, `infra`, `root`

## Before Declaring Work Complete

- Run `pnpm test` from the root (runs all affected tests)
- Run `pnpm lint` from the root
- Run `pnpm typecheck` from the root
- If you modified a package, verify all consumers still build
- If you modified a service API, update the SDK and client types

## Things to Avoid

- Do not add dependencies at the root (add to the specific workspace)
- Do not import from one app to another (extract to a package instead)
- Do not create circular package dependencies
- Do not modify `pnpm-workspace.yaml` or `turbo.json` without discussion
- Do not commit `node_modules` or build artifacts
- Do not break the public API of a package without coordinating with consumers
