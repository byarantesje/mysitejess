# EleViveKids - Digital Product Sales Page

## Overview

EleViveKids is a mobile-first sales landing page for a Christian children's digital product. The application is a one-page sales funnel designed to sell a PDF kit containing 100 Biblical coloring pages for children. The project follows a full-stack TypeScript architecture with React frontend and Express backend, using PostgreSQL for subscriber data collection.

The design philosophy emphasizes calm, minimalist aesthetics with soft colors (off-white, beige, soft blue, olive green CTAs) to provide a visual alternative to overstimulating content - aligning with the product's mission of reducing screen time for children.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript
- **Routing**: Wouter (lightweight React router)
- **State Management**: TanStack React Query for server state
- **Styling**: Tailwind CSS with CSS custom properties for theming
- **UI Components**: shadcn/ui component library (Radix UI primitives)
- **Animations**: Framer Motion for scroll reveals and entry animations
- **Forms**: React Hook Form with Zod validation
- **Build Tool**: Vite with custom path aliases (@/, @shared/, @assets/)

### Backend Architecture
- **Framework**: Express 5 on Node.js
- **Language**: TypeScript with ES modules
- **API Pattern**: RESTful endpoints defined in shared route contracts
- **Database ORM**: Drizzle ORM with PostgreSQL dialect
- **Validation**: Zod schemas shared between client and server via drizzle-zod

### Shared Code Pattern
The `shared/` directory contains code used by both frontend and backend:
- `schema.ts`: Database table definitions and Zod validation schemas
- `routes.ts`: API route contracts with paths, methods, input/output schemas

### Database Schema
Single table architecture for email capture:
- **subscribers**: id (serial), email (unique text), name (optional text)

### Build System
- Development: Vite dev server with HMR, tsx for server
- Production: Vite builds client to `dist/public`, esbuild bundles server to `dist/index.cjs`
- Database migrations: Drizzle Kit with `db:push` command

## External Dependencies

### Database
- **PostgreSQL**: Primary database via `DATABASE_URL` environment variable
- **Drizzle ORM**: Type-safe database queries
- **connect-pg-simple**: Session storage (available but not currently used)

### Frontend Libraries
- **@tanstack/react-query**: Async state management and caching
- **framer-motion**: Animation library for page transitions
- **lucide-react**: Icon library
- **Radix UI**: Accessible component primitives (via shadcn/ui)
- **react-hook-form**: Form state management
- **zod**: Runtime schema validation

### Fonts
- Google Fonts: Quicksand (display), Inter (body), DM Sans, Geist Mono, Architects Daughter, Fira Code

### Replit-Specific
- `@replit/vite-plugin-runtime-error-modal`: Development error overlay
- `@replit/vite-plugin-cartographer`: Development tooling
- `@replit/vite-plugin-dev-banner`: Development environment indicator