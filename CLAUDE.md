# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

UIGen is an AI-powered React component generator. Users describe what they want; Claude AI generates working React components with live preview, code editing, and persistence. Built with Next.js 15, React 19, TypeScript, Tailwind CSS v4, Prisma (SQLite), and the Anthropic SDK.

## Commands

```bash
npm run setup        # first-time setup: install deps, generate Prisma client, run migrations
npm run dev          # dev server with Turbopack on localhost:3000
npm run dev:daemon   # dev server in background, logs to logs.txt
npm run build        # production build
npm run test         # Vitest (jsdom environment)
npm run lint         # Next.js ESLint
npm run db:reset     # reset SQLite DB and rerun migrations
```

To run a single test file:
```bash
npx vitest run src/components/chat/__tests__/ChatInput.test.tsx
```

## Architecture

### Virtual File System
All component files live in an in-memory virtual filesystem (`src/lib/file-system.ts`), not on disk. This is the core abstraction — Claude generates code into this VFS; the preview reads from it; the database serializes it as JSON. Key methods: `createFile`, `readFile`, `updateFile`, `deleteFile`, `serialize`, `deserializeFromNodes`.

### Claude AI Integration
- **Model**: `claude-haiku-4-5` via `src/lib/provider.ts` (switches to mock if `ANTHROPIC_API_KEY` is missing/placeholder)
- **System prompt**: `src/lib/prompts/generation.tsx` — instructs Claude to always create `/App.jsx` as entry point, use Tailwind, use `@/` import alias, and operate on a virtual `/` root
- **Tools Claude uses**:
  - `str_replace_editor` — create, view, str_replace, insert in VFS files
  - `file_manager` — rename and delete VFS entries
- **Streaming**: Vercel AI SDK; **Caching**: system message marked `ephemeral` to reduce token costs
- **API route**: `src/app/api/chat/route.ts` — processes messages, executes tool calls against VFS, saves project on completion

### State Management
Two React contexts hold all app state:
- **`FileSystemContext`** (`src/lib/contexts/file-system-context.tsx`): VFS state and tool call execution
- **`ChatContext`** (`src/lib/contexts/chat-context.tsx`): conversation messages, input, submission

### Preview System
`src/components/preview/PreviewFrame.tsx` renders components without a build step:
1. Creates an import map redirecting library imports to esm.sh CDN
2. Uses in-browser Babel to transpile JSX
3. Runs everything in an isolated iframe
4. Refreshes on every VFS change; supports multiple entry points (`App.jsx`, `index.jsx`, etc.)

### Auth & Persistence
- JWT sessions in httpOnly cookies (`src/lib/auth.ts`); server actions in `src/actions/index.ts`
- Anonymous users can work freely; state tracked in sessionStorage (`src/lib/anon-work-tracker.ts`)
- Projects saved to SQLite via Prisma: `User` and `Project` models (`prisma/schema.prisma`)
- Prisma client generated into `src/generated/prisma/` (not committed; regenerated at setup)

### Layout
Three-panel resizable layout (`react-resizable-panels`): Chat (35%) | Preview/Code (65%), where the code side splits into file tree (30%) and Monaco editor (70%).

## Key Directories

| Path | Purpose |
|------|---------|
| `src/app/` | Next.js pages and API routes |
| `src/components/` | Chat UI, Monaco editor, file tree, preview iframe, auth dialogs, Shadcn UI |
| `src/lib/` | VFS, auth, contexts, Claude tools, JSX transformer, Prisma client |
| `src/actions/` | Server actions for auth and project CRUD |
| `src/hooks/` | `use-auth.ts` for client-side auth state |
| `prisma/` | Schema and migrations |

## Environment Variables

| Variable | Purpose |
|----------|---------|
| `ANTHROPIC_API_KEY` | Required for real Claude responses; mock mode activates if absent/placeholder |
| `JWT_SECRET` | Signing secret for JWT sessions |

## Coding Conventions

- Use comments sparingly. Only comment complex code where the intent is non-obvious.

## Testing Conventions

- Vitest + React Testing Library, jsdom environment, tests co-located in `__tests__/` folders
- Mock contexts and child components with `vi.mock()`; clear mocks in `beforeEach`
- Snapshot tests are avoided; prefer assertion-based tests

## Important Behaviors

- **Mock provider**: `src/lib/provider.ts` `MockLanguageModel` returns canned multi-step component flows (form/card/counter variants) when the API key is missing — useful for offline dev
- **Prisma regeneration**: After changing `prisma/schema.prisma`, run `npx prisma migrate dev --name <name>` then `npx prisma generate`
- **No HTML files**: The system prompt prohibits Claude from creating HTML; all UI is React components in the VFS
- **`@/` alias**: Maps to `./src/` in both TypeScript and at runtime in the preview iframe
