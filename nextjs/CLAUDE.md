# CLAUDE.md: Next.js (App Router, TypeScript)

## Context
- Web app built with Next.js (App Router), React and TypeScript in strict mode.
- Package manager: pnpm. Node version is pinned in `.nvmrc`.
- Source lives in `src/`: routes in `src/app/`, shared UI in `src/components/`, server logic in `src/server/`, helpers in `src/lib/`.
- Replace `<app-name>` and the bracketed values below with your own before the first session.

## Commands (build, test, lint)
- Install: `pnpm install --frozen-lockfile`
- Dev server: `pnpm dev` (port 3000)
- Type check: `pnpm tsc --noEmit`
- Lint: `pnpm lint`
- Unit tests: `pnpm test` (Vitest). One file: `pnpm test src/lib/price.test.ts`
- End-to-end: `pnpm exec playwright test` (needs `pnpm build && pnpm start` running)
- Production build: `pnpm build`. Run it before saying a change is finished.

## Conventions
- Server Components by default. Add `"use client"` only when a component needs state, effects or browser APIs, and keep those components small.
- Data fetching happens in Server Components or in `src/server/`. No fetch to our own API routes from a Server Component.
- Validate every external input (forms, route handlers, search params) with Zod. Schemas live next to the code that uses them.
- Named exports, one component per file, file names in kebab-case, components in PascalCase.
- Styling: Tailwind utility classes; no inline style objects except for dynamic values.
- Tests sit beside the code as `*.test.ts(x)`. A bug fix starts with a failing test.
- Small commits, imperative messages ("Add price filter"), one concern per commit.

## Never do
- Never use `any`, `@ts-ignore` or `eslint-disable` to make an error go away. Fix the type or ask.
- Never edit `pnpm-lock.yaml` by hand, and never switch to npm or yarn.
- Never put server-only code (database, secrets) in a file that a Client Component imports.
- Never disable a test to get a green run. Never delete a test without saying why.
- Never commit build output; `.next/` stays ignored.
- Never add a dependency without stating why and checking its size and maintenance.

## Security
- Secrets come from environment variables. Only variables prefixed `NEXT_PUBLIC_` may reach the browser, so never put a key in one of them.
- Do not read, print or edit `.env*` files. Document new variables in `.env.example` with a fake value.
- Escape user content; never use `dangerouslySetInnerHTML` without a sanitizer and a comment.
- Route handlers check authentication and authorization first, then validate input, then act.
- Set cookies with `httpOnly`, `secure` and `sameSite`.

## Updating this file
- Keep it under 100 lines. If you correct the same mistake twice, add one line here.
- Remove rules that the linter or the type checker already enforces.
- When a command changes (new script, new tool), update the Commands section in the same commit.

<!-- Created with AI assistance by Loupe & Lettres (créé avec l'aide de l'IA) -->
