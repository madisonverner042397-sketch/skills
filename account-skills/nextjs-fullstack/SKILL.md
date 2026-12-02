---
name: "nextjs-fullstack"
description: "Use when building or reviewing a full-stack Next.js App Router app in TypeScript: server vs client components, data fetching and caching, route handlers, server actions, auth, forms with Zod, performance."
---

# Next.js Full-Stack (App Router)

Adapted from Awesome Grok Skills (MIT), updated for current App Router conventions. Check the installed Next.js version in package.json first — caching defaults and file names have changed across majors (e.g. `middleware.ts` became `proxy.ts` in Next 16), so follow the docs for that version.

## Structure
```
app/
  layout.tsx, page.tsx, loading.tsx, error.tsx, not-found.tsx
  (marketing)/...        # route groups for layout separation
  (app)/dashboard/...
  api/<name>/route.ts    # route handlers (webhooks, public APIs)
components/ui/           # presentational
components/<feature>/
lib/                     # db client, auth, utils, validation schemas
server/ or actions/      # server-only logic ('server-only' import)
```

## Server vs client components
- Default to **Server Components**: fetch data directly, keep secrets server-side, ship less JS.
- Add `'use client'` only for interactivity (state, effects, event handlers, browser APIs), and push it as far down the tree as possible.
- Pass serializable props only. Import `server-only` in modules that must never reach the client.

## Data fetching & caching
- Fetch in Server Components with `async/await`; run independent requests in parallel (`Promise.all`).
- Be explicit about caching per your version: `cache: 'no-store'` / `export const dynamic = 'force-dynamic'` for per-request data; `revalidate` or tag-based `revalidateTag`/`revalidatePath` for cached data; newer versions use `'use cache'` directives.
- Stream slow sections with `<Suspense>` and `loading.tsx`.
- Use a client-side library (TanStack Query/SWR) only for client-driven data like polling or infinite scroll.

## Mutations
- Prefer **Server Actions** for form mutations from your own UI; validate input with Zod on the server, check auth inside the action, then revalidate affected paths/tags.
- Use **Route Handlers** for webhooks, third-party callers, and non-form APIs. Return proper status codes.
- Never trust client-provided IDs for ownership — re-check on the server.

## Forms
React Hook Form + Zod (shared schema client/server) or `useActionState` with server-side validation. Show field errors and pending state (`useFormStatus`).

## Auth
Use an established library (Auth.js, Clerk, Supabase Auth, Better Auth). Protect routes in middleware/proxy for redirects, but **enforce authorization again in server code** (layouts, actions, handlers) — middleware alone is not a security boundary.

## Database
Prisma or Drizzle with a singleton client (avoid exhausting connections in dev hot-reload); use a pooled connection string on serverless.

## Performance
`next/image` with sizes, `next/font`, dynamic `import()` for heavy client components, `generateMetadata` for SEO, avoid large client bundles (check with `@next/bundle-analyzer`). Target Core Web Vitals.

## Env & config
Server secrets without prefix; only `NEXT_PUBLIC_*` reaches the browser. Validate env at startup (e.g. Zod or `@t3-oss/env-nextjs`).

## Quality bar
`tsc --noEmit` clean, ESLint clean, tests for actions/handlers (Vitest) and critical flows (Playwright), `next build` succeeds.