---
name: "supabase-auth"
description: "Use when adding Supabase auth, Postgres tables, Row Level Security, realtime subscriptions or storage uploads to a web app (especially Next.js with @supabase/ssr)."
---

# Supabase Auth & Database

Adapted from Awesome Grok Skills (MIT), updated for `@supabase/ssr`. Check the project's installed packages and follow current Supabase docs for its versions.

## Clients
- Use `@supabase/ssr` (the old `auth-helpers` packages are deprecated): a **browser client** (`createBrowserClient`) for client components and a **server client** (`createServerClient` with the framework's cookie API) for server components, actions and route handlers.
- Refresh sessions in middleware/proxy so cookies stay current.
- On the server, use `supabase.auth.getUser()` (validates with the auth server) — not `getSession()` — when making authorization decisions.
- The **anon/publishable key** is safe in the browser only because RLS protects data. The **service-role/secret key** bypasses RLS: server-only, never in `NEXT_PUBLIC_*`, never shipped to clients.

## Types
Generate DB types: `npx supabase gen types typescript --project-id <id> > lib/database.types.ts` and pass `Database` to the client generics.

## Auth flows
- Email/password, magic link/OTP, OAuth providers. Add an `/auth/callback` route that exchanges the code for a session (`exchangeCodeForSession`).
- Set site URL and redirect allow-list in the dashboard.
- Create a `profiles` table keyed by `auth.users.id` and populate it with a trigger on signup (`security definer` function with fixed `search_path`).

## Row Level Security (mandatory)
Enable RLS on every table in exposed schemas, then add explicit policies:
```sql
alter table posts enable row level security;
create policy "read published or own" on posts for select
  using (published or auth.uid() = author_id);
create policy "insert own" on posts for insert
  with check (auth.uid() = author_id);
create policy "update own" on posts for update
  using (auth.uid() = author_id) with check (auth.uid() = author_id);
create policy "delete own" on posts for delete
  using (auth.uid() = author_id);
```
Wrap `auth.uid()` as `(select auth.uid())` in policies for performance on large tables, and index the columns policies filter on. Test policies as different users (anon, owner, other user).

## Data access
Keep queries typed; select only needed columns; handle `error` on every call. Use Postgres functions (RPC) for multi-step transactional logic.

## Realtime
Subscribe with `supabase.channel(...).on('postgres_changes', { event, schema, table, filter }, cb).subscribe()`; add the table to the `supabase_realtime` publication; always `removeChannel` on unmount. RLS applies to realtime too.

## Storage
Private buckets by default; storage policies on `storage.objects` keyed by folder = user id (`(storage.foldername(name))[1] = auth.uid()::text`). Validate file type and size before upload; use signed URLs for private files.

## Migrations
Use the Supabase CLI (`supabase migration new`, `supabase db push`) and keep SQL in version control; develop locally with `supabase start`.

## Checklist
RLS on every table • no service key client-side • `getUser()` for server auth checks • types generated • policies tested per role • callback URL configured.