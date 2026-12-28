# EcoPassport AI — Tahap 1: Hardening & Supabase Auth

Status: in progress  
Target: stable competition demo and portfolio  
Base branch: `main`  
Working branch: `hardening/phase-1-auth-security`  
Baseline commit: `a3824b3a94c68ebcd9e21ef12523f9e510ebc628`

## Non-negotiable boundaries

- Do not commit directly to `main`.
- Do not run destructive database changes against the live Supabase project.
- Do not expose the Supabase secret/service-role key to browser code.
- Do not trust a user ID, username, score, or role supplied by the browser.
- Preserve existing action records and scoring behavior during identity migration.
- Keep UI changes minimal and coordinate any visible login/register UI with the existing design.

## Progress log

### Completed — baseline response-header hardening
- Disabled the `X-Powered-By` response header.
- Added `X-Content-Type-Options: nosniff`.
- Added `X-Frame-Options: DENY` to prevent the app being embedded in frames.
- Added a restrictive `Referrer-Policy`.
- Disabled browser camera, microphone, and geolocation permissions through `Permissions-Policy`.
- Change is isolated to `next.config.ts` on this branch.
- Runtime/header verification is still pending because the app has not yet been run in a local environment.

## Work sequence

### 1. Establish a reproducible baseline
- Confirm the package manager and lockfile.
- Run install, lint, tests, and production build in a local checkout.
- Record existing failures before changing dependencies.
- Align `next` and `eslint-config-next` on a currently patched Next.js 15 release; regenerate the lockfile with npm rather than hand-editing it.
- Re-run all checks after the dependency update.

### 2. Add Supabase SSR foundations
- Add `@supabase/ssr`.
- Create separate browser and server Supabase clients.
- Use cookie-backed sessions in App Router route handlers and server components.
- Verify the authenticated identity server-side with Supabase's current claims/user verification API; never authorize from localStorage or an unverified session object.
- Keep any privileged server client isolated to server-only modules and use it only where elevated access is explicitly required.

### 3. Add email/password authentication
- Add sign-up, sign-in, sign-out, and session refresh handling.
- Handle email confirmation and redirect URLs explicitly.
- Store a display name as profile metadata or in a profile table; do not use display name as the primary key.
- Add protected-route behavior for upload and profile flows.
- Keep public landing and leaderboard visibility as a deliberate product decision; public reads must expose only intended aggregate data.

### 4. Secure API routes
- `POST /api/scan`: require a verified signed-in user; derive ownership from the verified user UUID, not request FormData.
- `GET /api/user`: return only the signed-in user's own profile/history; remove arbitrary `?name=` lookups.
- `GET /api/leaderboard`: expose only the minimum public fields and ensure the query does not reveal private profile data.
- Return consistent 401/403 responses and avoid leaking internal errors.
- Add rate limits / quotas and request idempotency in the scan hardening pass.

### 5. Database migration — gated on schema inspection
- Inspect the actual Supabase schema, constraints, RLS policies, grants, and Storage bucket policies before writing SQL.
- Back up the database and record row counts before migration.
- Introduce stable UUID ownership (normally `auth.users.id` plus a profile table), foreign keys, indexes, and RLS policies.
- Design a safe mapping from legacy name-based users/action logs to authenticated accounts. Do not guess ownership or automatically merge ambiguous names.
- Keep the existing atomic score/action transaction, but change its ownership key to the authenticated UUID.
- Test migration and rollback strategy on a staging copy before touching production.

### 6. Verification and handoff
- Add tests for auth helpers and unauthorized/authorized API behavior.
- Verify two separate accounts cannot read or modify each other's records.
- Verify duplicate scan handling and score transaction behavior remain correct.
- Run lint, unit tests, and production build; record commands and results.
- Prepare environment-variable and Supabase dashboard setup instructions for the project owner.

## Environment variables (target shape)

Public:
- `NEXT_PUBLIC_SUPABASE_URL`
- `NEXT_PUBLIC_SUPABASE_ANON_KEY` (or the project's publishable key, depending on current Supabase key setup)

Server-only:
- `SUPABASE_SECRET_KEY` (preferred current secret-key format where supported), or the legacy service-role key during a controlled transition
- `GEMINI_API_KEY`

Never prefix server secrets with `NEXT_PUBLIC_`. Never commit real values.

## Current blockers / verification needed

- The live Supabase schema, RLS policies, Storage visibility, Auth settings, and deployed environment are not yet verified.
- A safe identity migration requires a database backup and a reviewed legacy-user mapping.
- Dependency updates must regenerate `package-lock.json` using npm; editing only `package.json` is not an acceptable finished change.
- The GitHub connector can read and write repository files, but this execution environment currently cannot access the npm registry or clone the repository for runtime checks. No lint, test, or build result is claimed.
- Security headers have been committed, but their actual response behavior still needs runtime verification.

## Completion criteria

Tahap 1 is complete only when verified Supabase Auth is the source of identity, protected API routes enforce ownership, RLS matches the application model, existing data is preserved, and lint/tests/build pass (or remaining failures are documented with reproducible evidence).
