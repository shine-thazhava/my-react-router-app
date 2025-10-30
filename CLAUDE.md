# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a React Router v7 application with server-side rendering (SSR), built using Vite and TypeScript. The project uses TailwindCSS v4 for styling.

## Development Commands

```bash
# Start development server with HMR at http://localhost:5173
npm run dev

# Type checking (generates types and runs TypeScript compiler)
npm run typecheck

# Build for production
npm run build

# Start production server (requires build first)
npm run start
```

## Architecture

### Routing System

Routes are configured in `app/routes.ts` using React Router's type-safe route configuration. The file exports a `RouteConfig` array that defines the application's route structure.

### File-Based Organization

- `app/root.tsx` - Root layout component that wraps all routes. Contains the `Layout` component (HTML shell), default `App` component (renders `<Outlet />`), and global `ErrorBoundary`.
- `app/routes/` - Route components. Each route can export `meta`, `loader`, `action`, and default component.
- `app/+types/` - Auto-generated TypeScript types for routes (generated in `.react-router/types/`).

### Key Architectural Patterns

1. **Type Generation**: React Router auto-generates route-specific types. Import them via `import type { Route } from "./+types/[route-name]"` for type-safe `meta`, `loader`, `action`, and component props.

2. **SSR Configuration**: The app runs in SSR mode by default (configured in `react-router.config.ts` with `ssr: true`). To switch to SPA mode, set `ssr: false`.

3. **Path Aliases**: TypeScript is configured with `~/*` as an alias for `./app/*` (see `tsconfig.json`).

4. **Vite Plugins**: The build pipeline uses three main plugins configured in `vite.config.ts`:
   - `@tailwindcss/vite` - TailwindCSS integration
   - `@react-router/dev/vite` - React Router bundling and SSR
   - `vite-tsconfig-paths` - Enables TypeScript path mapping

## Build Output Structure

Production builds generate:
```
build/
├── client/    # Static assets for browser
└── server/    # Server-side code (entry point: build/server/index.js)
```

## Deployment

The application can be deployed via Docker or as a standard Node.js app. The Dockerfile uses multi-stage builds with production dependencies only in the final image.
