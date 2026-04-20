# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

DPS Dhanbad Library System with Digital Reading — powered by Arese.AI. A Next.js 16 single-page application for library management with digital book reading capabilities. Built with React 19, TypeScript, Tailwind CSS, and shadcn/ui.

## Commands

```bash
bun run dev          # Start development server (port 3000)
bun run build        # Production build (creates standalone output)
bun run start        # Run production server
bun run lint         # Run ESLint
bun run db:push      # Sync Prisma schema to database
bun run db:generate  # Generate Prisma client
bun run db:migrate   # Run database migrations
bun run db:reset     # Reset database
```

Note: Use `bun` as the package manager. If bun is unavailable, `npm` works as fallback.

## Architecture

### Directory Structure
- `src/app/` — Next.js App Router pages and API routes
- `src/components/ui/` — shadcn/ui components (Radix + Tailwind)
- `src/lib/` — Shared utilities (db.ts for Prisma client, password.ts for hashing)
- `src/hooks/` — Custom React hooks
- `prisma/` — Prisma schema and migrations
- `db/` — SQLite database file (custom.db)
- `skills/` — AI capability modules (LLM, ASR, TTS, VLM, etc.)
- `agent-ctx/` — Context files for previous development sessions

### Key Patterns

**Prisma Database Access:**
```typescript
import { db } from '@/lib/db'

// All Prisma queries through the singleton client
const users = await db.user.findMany()
```

**Path Alias:**
- `@/*` maps to `./src/*`
- Use `@/components/ui/button` for shadcn imports

### Database

SQLite with Prisma ORM. Connection string in `.env`:
```
DATABASE_URL="file:./db/custom.db"
```

After schema changes:
```bash
bun run db:push    # Development: push schema changes
bun run db:generate  # Regenerate Prisma client
```

### Current Models (Prisma Schema)
- `User` — Basic user model (id, email, name)
- `Post` — Example post model
- `Student` — Student records (admissionNo, name, class, section, loginCode, password)

### API Routes
- `/api/students` — CRUD for students (GET list, POST create)
- `/api/students/login` — Student authentication
- `/api/ai` — AI chat endpoint

### Frontend
- Single-page app in `src/app/page.tsx` (~1600 lines)
- Tab-based navigation with localStorage persistence
- Theme: Dark gold theme (`#0c0b09` bg, `#c9a84c` accents)
- Fonts: Playfair Display, DM Mono, Instrument Sans

### Content Protection (Digital Reader)
- `userSelect: 'none'` — disables text selection
- Right-click/context menu disabled
- Keyboard shortcuts blocked: Ctrl+S, Ctrl+P, Ctrl+Shift+S, Ctrl+Shift+I, PrintScreen
- `@media print` CSS hides content when printing
- Watermark overlay with user's name
- `visibilitychange` listener detects potential screenshots
- `onDragStart` prevention

## Skills System

The `skills/` directory contains AI capability modules powered by Arese.AI. Each skill has:
- `SKILL.md` — Documentation and usage guide
- `scripts/` — Example implementation scripts
- `LICENSE.txt` — MIT license

Available skills: ASR (speech recognition), LLM (chat), TTS (text-to-speech), VLM (vision), and more.

When implementing AI features, check `skills/<name>/SKILL.md` first for patterns and examples.