# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Next.js-based monorepo using Turborepo, built with the next-forge template. It contains multiple applications (app, web, api, docs, email, storybook, studio) and shared packages for common functionality.

## Tech Stack

- **Monorepo Tool**: Turborepo with Bun as package manager
- **Framework**: Next.js 15 with React 19
- **Language**: TypeScript
- **Styling**: Tailwind CSS v4
- **Linting/Formatting**: Biome, Ultracite
- **Testing**: Vitest
- **Authentication**: Clerk
- **Database**: Prisma
- **Email**: Resend
- **Payments**: Stripe
- **Observability**: Sentry, BetterStack
- **CMS**: Basehub
- **Real-time**: Liveblocks
- **Analytics**: PostHog, Google Analytics

## Essential Commands

```bash
# Install dependencies
bun install

# Development
bun dev              # Start all apps in dev mode
cd apps/app && bun dev  # Run main app on port 3000
cd apps/web && bun dev  # Run web app on port 3001

# Build
bun build           # Build all apps
bun test            # Run all tests
bun lint            # Run linting with ultracite
bun format          # Format code with ultracite

# Database
bun migrate         # Format schema, generate client, push to database

# Dependencies
bun bump-deps       # Update all dependencies
bun bump-ui         # Update shadcn/ui components

# Clean
bun clean           # Clean all node_modules and build artifacts
```

## Monorepo Structure

- **apps/**: Individual applications
  - `app`: Main application (port 3000) - authenticated app with dashboard
  - `web`: Marketing website (port 3001)
  - `api`: API server
  - `docs`: Documentation site
  - `email`: Email templates with React Email
  - `storybook`: Component documentation
  - `studio`: Admin/CMS interface

- **packages/**: Shared code between apps
  - Core services: `auth`, `database`, `payments`, `email`, `storage`
  - Features: `ai`, `analytics`, `cms`, `collaboration`, `feature-flags`, `internationalization`, `notifications`, `observability`, `rate-limit`, `security`, `seo`, `webhooks`
  - Config: `next-config`, `typescript-config`
  - UI: `design-system` (shadcn/ui components)
  - Testing: `testing`

## Environment Setup

Each app requires its own `.env.local` file. Copy the `.env.example` files:

```bash
cp apps/app/.env.example apps/app/.env.local
cp apps/web/.env.example apps/web/.env.local
cp apps/api/.env.example apps/api/.env.local
```

Key environment variables needed for basic operation:

- `DATABASE_URL`: PostgreSQL connection string
- `CLERK_*`: Authentication keys from Clerk
- `NEXT_PUBLIC_APP_URL`: <http://localhost:3000>
- `NEXT_PUBLIC_WEB_URL`: <http://localhost:3001>

## Package Management

The project uses Bun workspaces. Internal packages are referenced using `@repo/*` namespace. When adding dependencies:

- Root dependencies: `bun add <package>`
- App-specific: `cd apps/<app> && bun add <package>`
- Package-specific: `cd packages/<package> && bun add <package>`

## Testing Strategy

- Unit tests: Located alongside source files as `*.test.ts`
- Run tests: `bun test` or `cd apps/<app> && bun test`
- Testing library: Vitest with React Testing Library for components

## Build Configuration

- Turborepo handles build orchestration with dependency graph
- Each app has independent build/dev scripts
- Turbo caches builds for performance
- Next.js apps use Turbopack in development for faster rebuilds
