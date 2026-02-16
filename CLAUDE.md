# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Package Manager and Commands

This project uses **pnpm** as the package manager.

### Development Commands
- `pnpm dev` - Start development server with Turbopack
- `pnpm build` - Build production bundle
- `pnpm start` - Start production server

### Database Setup
Before running the app, you need to set up the database:
1. Copy `.env.example` to `.env.local` and fill in Postgres credentials
2. Run the seed route to populate the database: `curl http://localhost:3000/seed` (dev server must be running)

## Architecture

### Next.js App Router
This project uses the **Next.js App Router** (not Pages Router). Key implications:
- Server Components are the default (no 'use client' directive needed)
- Client Components must be explicitly marked with `'use client'`
- Route handlers use `route.ts` files, not API routes in `pages/api`
- Layouts are defined in `layout.tsx` files
- Loading states use `loading.tsx` files

### Database Layer
- Uses `postgres` package directly (not an ORM like Prisma)
- Connection string is expected in `POSTGRES_URL` environment variable with SSL enabled
- All database queries are in `app/lib/data.ts`
- Type definitions are manually maintained in `app/lib/definitions.ts`

### Authentication
- Uses **NextAuth v5** (beta version)
- Auth configuration should be in `auth.ts` and/or `auth.config.ts` files (if implemented)
- Required env vars: `AUTH_SECRET` (generate with `openssl rand -base64 32`) and `AUTH_URL`

## Project Structure

```
app/
├── lib/              # Data layer and utilities
│   ├── data.ts       # Database queries (Server-side only)
│   ├── definitions.ts # TypeScript type definitions
│   ├── utils.ts      # Helper functions (e.g., formatCurrency)
│   └── placeholder-data.ts # Seed data
├── ui/               # All UI components organized by feature
│   ├── dashboard/    # Dashboard-specific components
│   ├── invoices/     # Invoice management components
│   ├── customers/    # Customer-related components
│   └── *.tsx         # Shared components (button, search, etc.)
├── seed/             # Database seeding route handler
├── query/            # Direct SQL query route handler
└── layout.tsx        # Root layout with global styles
```

### Key Patterns

**Server Components by Default**
- Components in `app/ui/` are Server Components unless marked with `'use client'`
- Server Components can directly import and call functions from `app/lib/data.ts`
- Use `'use client'` only when you need interactivity (event handlers, hooks, browser APIs)

**Data Fetching**
- Data fetching happens in Server Components or Server Actions
- Database queries are centralized in `app/lib/data.ts`
- Each query function handles its own error logging and throws descriptive errors

**Component Organization**
- Shared components (buttons, search, skeletons) are in `app/ui/`
- Feature-specific components are in subdirectories: `app/ui/dashboard/`, `app/ui/invoices/`, etc.
- Form components include both create and edit variants

**Styling**
- Tailwind CSS with custom theme extensions (13-column grid, custom blue colors)
- Custom shimmer animation keyframes defined in `tailwind.config.ts`
- Global styles in `app/ui/global.css`
- Uses `@tailwindcss/forms` plugin for form styling

**Type Safety**
- TypeScript with strict mode enabled
- Path alias `@/*` maps to project root for cleaner imports
- All data types are defined in `app/lib/definitions.ts`

## Development Notes

### Adding New Features
1. Add UI components to appropriate subdirectory in `app/ui/`
2. Add data fetching functions to `app/lib/data.ts`
3. Define TypeScript types in `app/lib/definitions.ts`
4. Create pages/routes following App Router conventions

### Database Changes
- Update type definitions in `app/lib/definitions.ts` to match schema
- Add seed data in `app/lib/placeholder-data.ts` if needed
- Update queries in `app/lib/data.ts` accordingly

### Environment Variables
Required variables (see `.env.example`):
- `POSTGRES_URL`, `POSTGRES_USER`, `POSTGRES_HOST`, `POSTGRES_PASSWORD`, `POSTGRES_DATABASE`
- `AUTH_SECRET`, `AUTH_URL`
