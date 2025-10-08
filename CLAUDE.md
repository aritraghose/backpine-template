# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Monorepo Overview

This is a pnpm workspace monorepo containing a SaaS application with:
- **apps/user-application**: TanStack Start frontend (Cloudflare Workers)
- **apps/data-service**: Hono-based backend API (Cloudflare Workers)
- **packages/data-ops**: Shared package for database, auth, schemas, and queries

## Commands

### Initial Setup
```bash
pnpm run setup  # Install dependencies and build data-ops package
```

### Development
```bash
# User application (port 3000)
pnpm run dev:user-application

# Data service
pnpm run dev:data-service
```

### Deployment
```bash
# Deploy user application to Cloudflare
pnpm run deploy:user-application

# Deploy data service to Cloudflare
pnpm run deploy:data-service
```

### Data-Ops Package Commands
```bash
# Build data-ops (required before running apps)
pnpm run build:data-ops

# Navigate to packages/data-ops and run:
pnpm run better-auth:generate  # Generate Better Auth schemas
pnpm run drizzle:generate      # Generate Drizzle migrations
pnpm run drizzle:migrate       # Apply migrations
pnpm run drizzle:pull          # Pull schema from database
```

## Architecture

### Monorepo Structure

**Workspace Configuration**: Uses pnpm workspaces with packages in `apps/*` and `packages/*`. The `data-ops` package uses `onlyBuiltDependencies` for native modules (better-sqlite3, esbuild, sharp, workerd).

**Dependency Flow**: Both apps depend on `@repo/data-ops` via workspace protocol (`workspace:*`). The data-ops package must be built before running either app.

### Data-Ops Package (`packages/data-ops`)

Central package managing all data-related concerns using path-based exports:
- `@repo/data-ops/auth/*` - Better Auth configuration and server setup
- `@repo/data-ops/database/*` - Drizzle database initialization
- `@repo/data-ops/zod-schema/*` - Shared validation schemas
- `@repo/data-ops/queries/*` - Database query functions

**Database Stack**: Uses Drizzle ORM with PlanetScale serverless driver (MySQL dialect). Schema lives in `src/drizzle/auth-schema.ts`, generated from Better Auth config.

**Auth Stack**: Better Auth with Drizzle adapter. Auth tables prefixed with `auth_*` and excluded from schema generation via `tablesFilter`. Configuration in `config/auth.ts`, setup utilities in `src/auth/`.

**Build Process**: TypeScript compilation to `dist/` with `tsc-alias` for path mapping resolution.

### User Application (`apps/user-application`)

TanStack Start full-stack React application deployed to Cloudflare Workers. See `apps/user-application/CLAUDE.md` for detailed architecture.

**Server Functions Pattern**: Server functions live in `src/core/functions/` with middleware in `src/core/middleware/`. Uses TanStack Start's `createServerFn()` with Zod validation and middleware composition.

**Key Integration Points**:
- Imports from `@repo/data-ops` for database and auth
- Uses TanStack Query for server function integration
- File-based routing in `src/routes/`
- Cloudflare-specific config in `wrangler.jsonc`

### Data Service (`apps/data-service`)

Cloudflare Workers service using Hono framework for API routes.

**Entry Point**: `src/index.ts` exports a `WorkerEntrypoint` class that delegates to Hono app.

**Hono App**: Lives in `src/hono/app.ts`. Typed with `Hono<{ Bindings: Env }>` for Cloudflare environment.

**Cloudflare Features**:
- Durable Objects in `src/durable-objects/`
- Workflows in `src/workflows/`
- Service bindings defined in `service-bindings.d.ts`

**Testing**: Uses Vitest with `@cloudflare/vitest-pool-workers` for testing Workers.

## Development Workflow

### Working with Data-Ops

When modifying database schema or auth configuration:
1. Make changes in `packages/data-ops/src/drizzle/` or `config/auth.ts`
2. Run `pnpm run drizzle:generate` to create migrations
3. Run `pnpm run drizzle:migrate` to apply to database
4. Run `pnpm run build:data-ops` to rebuild the package
5. Restart dev servers to pick up changes

### Adding Database Queries

Create query functions in `packages/data-ops/src/queries/` and export them. They will be available to both apps via `@repo/data-ops/queries/*`.

### Environment Variables

**Database credentials** required for data-ops:
- `DATABASE_HOST`
- `DATABASE_USERNAME`
- `DATABASE_PASSWORD`

Each app may have additional environment variables configured in their respective `wrangler.jsonc` files.

### TypeScript Configuration

All packages use TypeScript 5.9+ with strict mode. The data-ops package uses path aliases (`@/*` → `src/*`) resolved at build time with `tsc-alias`.

## Key Dependencies

- **pnpm 10.14.0**: Required package manager (specified in packageManager field)
- **Better Auth**: Authentication with social providers, no email/password by default
- **Drizzle ORM**: Type-safe database queries with PlanetScale serverless
- **TanStack Start**: Full-stack React framework for user application
- **Hono**: Lightweight web framework for data service
- **Cloudflare Workers**: Deployment platform for both apps