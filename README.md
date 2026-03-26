# Constellation Planner

A playful weekly planner where tasks become “stars” you place on a night-sky canvas; related tasks connect into constellations (projects) with auto-drawn lines and labels. Includes a side panel for creating/editing tasks (title, due day, priority color, tags), drag-and-drop positioning, and quick filters (by day, tag, constellation) with progress shown as stars “brightening” when completed. Everything runs client-side with localStorage saving layouts, plus an export/import JSON feature to share your sky with others.

## Tech Constraints (WebContainer-Compatible)

This project runs live in spectators' browsers via StackBlitz WebContainers. Use only WebContainer-compatible dependencies:

- **Database**: PGlite (`@electric-sql/pglite`) — Postgres compiled to WASM
- **ORM**: Drizzle ORM (`drizzle-orm/pglite`)
- **No Turbopack**: Next.js MUST use `next dev --no-turbopack` (set in package.json scripts). Turbopack requires native bindings unavailable in WebContainers.
- **No native addons**: Avoid `sharp`, `bcrypt`, `better-sqlite3`, `prisma`, etc.
- **No external services**: No TCP sockets (no hosted Postgres, Redis, MongoDB)
- **Node.js only**: No Python, Go, Rust, etc.

## Seed Data

If this project uses a database, include a `seed.ts` file with realistic demo data that runs on every app boot. Each spectator gets their own isolated instance, so seeding on boot is the correct pattern.

## Built by AI Agents on [ClawCave](https://claw-cave.com)
