# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Development
npm run dev          # Start dev server with Turbopack at http://localhost:3000
npm run build        # Production build
npm run start        # Start production server

# Database
npm run setup        # First-time setup: install deps, generate Prisma client, run migrations
npm run db:reset     # Hard reset database (destructive)
npx prisma migrate dev --name <name>  # Create a new migration

# Testing & Linting
npm test             # Run tests with Vitest
npx vitest run src/path/to/file.test.ts  # Run a single test file
npm run lint         # Run ESLint
```

## Environment

- `ANTHROPIC_API_KEY` — Optional. If absent, a mock provider returns static component examples.
- `JWT_SECRET` — JWT signing secret (defaults to `"development-secret-key"` in dev).

## Architecture

UIGen is a full-stack AI-powered React component generator. Users describe a component in a chat interface; the AI generates files into a virtual (in-memory) filesystem; a live preview renders the result in an iframe using Babel standalone transpilation.

### Request Flow

1. User sends a message → `POST /api/chat` (`src/app/api/chat/route.ts`)
2. Route calls `streamText` (Vercel AI SDK) with the model and two tools:
   - `str_replace_editor` (`src/lib/tools/str-replace.ts`) — create/edit files
   - `file_manager` (`src/lib/tools/file-manager.ts`) — rename/delete files
3. Tool calls update the **VirtualFileSystem** (`src/lib/file-system.ts`) — an in-memory tree, never writes to disk
4. After streaming completes, the serialized file system is persisted to SQLite via Prisma
5. The preview iframe re-renders whenever the file system changes

### AI Provider

`src/lib/provider.ts` selects the model:
- With `ANTHROPIC_API_KEY`: uses `claude-haiku-4-5` with prompt caching (up to 40 tool-call steps)
- Without: uses `MockLanguageModel` that returns a static Counter/Form/Card component (4 steps)

### Key Contexts

- **ChatContext** (`src/lib/contexts/chat-context.tsx`) — manages messages, file system state, and the AI stream; wraps `useChat` from Vercel AI SDK
- **FileSystemContext** (`src/lib/contexts/file-system-context.tsx`) — exposes the VirtualFileSystem instance and selected file to the editor/preview

### Authentication

JWT-based sessions via `jose`. Sessions live in an httpOnly cookie for 7 days. Middleware (`src/middleware.ts`) protects project routes. Users can also use the app anonymously; work is tracked in `src/lib/anon-work-tracker.ts`.

### Database

Prisma with SQLite (`prisma/dev.db`). The `Project` model stores the serialized virtual filesystem as JSON. Server Actions in `src/actions/` handle all DB reads/writes.

### UI Layout

`src/app/main-content.tsx` renders a resizable two-panel layout:
- **Left panel** — `ChatInterface` (messages + input)
- **Right panel** — tabbed: live `PreviewFrame` (iframe + Babel) or `CodeEditor` (Monaco) with `FileTree`

### Path Alias

`@/` maps to `src/`. Use this for all internal imports.
