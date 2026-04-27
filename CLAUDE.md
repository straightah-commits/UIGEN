# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run dev          # Start dev server (Turbopack) at http://localhost:3000
npm run build        # Production build
npm run lint         # ESLint
npm run test         # Run all Vitest tests
npm run test -- --reporter=verbose src/lib/__tests__/file-system.test.ts  # Run a single test file
npm run setup        # Install deps + Prisma generate + migrate (first-time setup)
npm run db:reset     # Reset database (destructive)
```

## Environment

- `ANTHROPIC_API_KEY` — optional. Without it, the app uses a mock provider that returns static example code.
- `JWT_SECRET` — optional. Defaults to `"development-secret-key"`.

## Architecture

UIGen is an AI-powered React component generator. Users describe components in natural language → Claude generates code → live preview renders instantly in an iframe.

### Request Flow

1. User sends message in `ChatInterface` → `POST /api/chat`
2. API route calls `streamText()` (Vercel AI SDK) with the system prompt from `src/lib/prompts/generation.tsx`
3. Claude uses two AI tools (`str_replace_editor`, `file_manager` in `src/lib/tools/`) to write/modify files
4. Tool calls update the `VirtualFileSystem` (in-memory, no disk writes) via `FileSystemContext`
5. `PreviewFrame` re-renders with Babel-transpiled JSX on each file change
6. On stream finish, the full file system + chat history is saved to SQLite (authenticated users only)

### Key Abstractions

- **`VirtualFileSystem`** (`src/lib/file-system.ts`) — in-memory map of filename → content, serialized as JSON into the `Project.data` column.
- **`FileSystemContext`** (`src/lib/contexts/file-system-context.tsx`) — React Context wrapping VirtualFileSystem, drives both the editor and preview.
- **`ChatContext`** (`src/lib/contexts/chat-context.tsx`) — manages message history and AI streaming state.
- **`lib/provider.ts`** — factory that returns either the real Anthropic client or a mock, based on `ANTHROPIC_API_KEY`.
- **`lib/auth.ts`** — JWT-based auth using `jose`; tokens stored in httpOnly cookies (7-day expiry).

### Auth Model

- Anonymous users can generate and preview components but cannot persist projects.
- Authenticated users get project save/load via server actions in `src/actions/`.
- Middleware (`src/middleware.ts`) guards API routes; server actions re-check session for mutations.
- Prisma schema: `User` (email + bcrypt password) → `Project` (messages JSON + data JSON).

### Tech Stack

- **Next.js 15** (App Router), **React 19**, **TypeScript**
- **Tailwind CSS v4**, **Shadcn/Radix UI** components in `src/components/ui/`
- **Monaco Editor** for the code editor pane
- **Prisma + SQLite** (`prisma/dev.db`)
- **Vercel AI SDK** (`ai` package) with `@ai-sdk/anthropic`
- **Babel standalone** for in-browser JSX transpilation in the preview iframe
- **Vitest + jsdom + Testing Library** for unit tests

### Testing

Tests live alongside source in `__tests__/` subdirectories. Vitest uses jsdom environment. Run a specific test file by passing the path after `--`:

```bash
npm run test -- src/lib/transform/__tests__/jsx-transformer.test.ts
```

### Non-Obvious Implementation Details

- **`refreshTrigger` counter** (`FileSystemContext`) — an incrementing integer, not a boolean. Any file change increments it; `PreviewFrame` and `CodeEditor` each `useEffect` on it to re-render.
- **CSS import stripping** — `jsx-transformer.ts` strips CSS imports before Babel transpilation to prevent "module not found" errors inside the iframe.
- **Import map via esm.sh** — `PreviewFrame` builds a `<script type="importmap">` at runtime pointing React/ReactDOM to the esm.sh CDN so the sandboxed iframe can resolve bare imports without bundling.
- **Entry point detection order** — `PreviewFrame` looks for `/App.jsx` → `/App.tsx` → `/index.jsx` → `/index.tsx`, then falls back to the first `.jsx`/`.tsx` file found. The system prompt enforces `/App.jsx` as the entry point.
- **Prompt caching** — the system prompt sets `providerOptions.anthropic.cacheControl = { type: "ephemeral" }` to reduce repeated token costs.
- **Anonymous work handoff** — on sign-in, `use-auth.ts` reads `sessionStorage` (set by `anon-work-tracker.ts`) and calls `createProject` to persist the anonymous session's work before redirecting.
- **`node-compat.cjs`** — required via `NODE_OPTIONS='--require'` in all scripts; resolves Node.js crypto/encoding compatibility issues with Turbopack at startup.
- **Mock provider** (`lib/provider.ts`) — when `ANTHROPIC_API_KEY` is absent, returns a `MockLanguageModel` that streams static example components (Counter, Form, Card). Max steps drops from 40 to 4 in mock mode.
- **`@/` imports inside generated components** — the system prompt instructs Claude to use `@/` aliases for cross-file imports within the virtual FS; `jsx-transformer.ts` rewrites these to relative paths before transpilation.
