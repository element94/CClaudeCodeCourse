# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**UIGen** — an AI-powered React component generator. Users describe UI in a chat, Claude generates React components into a virtual (in-memory) file system, and results are shown in a live preview and code editor.

## Commands

```bash
npm run setup        # First-time setup: install deps, generate Prisma client, run migrations
npm run dev          # Start dev server with Turbopack (localhost:3000)
npm run build        # Production build
npm run lint         # ESLint
npm run test         # Run Vitest test suite
npm run test -- --reporter=verbose  # Run tests with detailed output
npx vitest run src/path/to/file.test.ts  # Run a single test file
npm run db:reset     # Reset database (destructive)
```

Requires `ANTHROPIC_API_KEY` in `.env`.

## Architecture

### Virtual File System

The core abstraction is `VirtualFileSystem` (`src/lib/file-system.ts`) — an in-memory file tree with no disk I/O. Claude's AI tools operate on this object to create/modify generated files. It is serialized to JSON and persisted in the `Project.data` database column.

### AI Generation Pipeline

1. User message → `POST /api/chat` (`src/app/api/chat/route.ts`)
2. Route streams Claude responses via Vercel AI SDK, passing the current file system state + two tools:
   - `str_replace_editor` (`src/lib/tools/str-replace.ts`) — creates/replaces file content
   - `file_manager` (`src/lib/tools/file-manager.ts`) — renames/deletes files and folders
3. Tool calls update the `VirtualFileSystem` in the chat context
4. On stream completion, messages + file state are saved to the project via server actions

The system prompt (`src/lib/prompts/generation.tsx`) instructs Claude to always maintain a root `/App.jsx` and use Tailwind CSS for styling.

### State Management

- `ChatContext` (`src/lib/contexts/chat-context.tsx`) — owns the `VirtualFileSystem` instance and chat messages; bridges API streaming with UI
- `FileSystemContext` (`src/lib/contexts/file-system-context.tsx`) — provides read access to the virtual FS for the editor and preview components

### UI Layout

`src/app/main-content.tsx` renders a resizable 3-panel layout:
- Left (35%): Chat interface
- Right (65%): Tabbed Code Editor (Monaco) / Live Preview iframe

The preview (`src/components/preview/`) loads files from the virtual FS, runs them through a JSX transformer (`src/lib/transform/jsx-transformer.ts`), and renders them in an iframe.

### Auth & Persistence

JWT sessions stored in HTTP-only cookies (`src/lib/auth.ts`). Auth is optional — anonymous users can generate and work with projects. Middleware (`src/middleware.ts`) protects only the `/api/chat` route indirectly; project saving is gated by user association. Database is SQLite via Prisma with two models: `User` and `Project`.

### Path Alias

`@/*` maps to `src/*` (TypeScript + Next.js). Generated components use `@/` imports to reference other virtual files.
