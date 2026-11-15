# Personal Knowledge Assistant — V3 Scope
 
**Status: shipped as v1.0.0 and verified live on dev, staging, preprod and prod.**
 
## 1. Context
 
V2 (shipped v0.9.0) hardened the V1 core loop: API key auth, durable storage
(Postgres + pgvector on Supabase), request tracing, document deletion and rate
limiting. The app was still a single-user tool behind one shared API key, with a
bare-bones, unstyled HTML frontend.
 
V3 turned it into a real multi-user app: a modern interactive UI, proper
register / login / logout (including Google sign-in), and per-user data
isolation. The core RAG loop did not change.
 
## 2. Goals
 
- Replace the raw HTML frontend with an interactive, responsive UI
- Replace the shared API key with real user accounts (email + password and Google)
- Make every document and answer belong to a specific user
- Stay free-tier only
- Keep the same discipline as V1 and V2: GitHub issue → branch off `dev` →
  small commits → local tests → PR → CI green → merge → live-verify on deployed
  dev → promote dev→staging→preprod→main
## 3. Out of scope for V3
 
- Paid-tier infrastructure
- Teams, sharing documents between users, roles or admin panels
- Streaming responses, voice input, mobile app
- Account-management extras beyond the basics (profile photos, 2FA, account deletion)
## 4. Feature table
 
| # | Feature | Issue | Priority | Status |
|---|---------|-------|----------|--------|
| 1 | **UI overhaul (interactive, responsive frontend)** | #91 | High | Shipped (v1.0.0) |
| 2 | **Register, login and logout (Supabase Auth: email+password and Google)** | #92 | High | Shipped (v1.0.0) |
| 3 | **Per-user data isolation** | #93 | High | Shipped (v1.0.0) |
| 4 | **Known-limitations cleanup** | #94 | Medium | Shipped (v1.0.0) |
 
Order followed: 1 → 2 → 3 → 4. All four were merged to `dev` first, then
promoted once through staging and preprod to `main` as a single batch after
dev was fully verified.
 
## 5. Feature details
 
### 5.1 UI overhaul
 
The previous frontend was functional but unstyled. This feature gave it a
consistent design and a better interaction model, without changing what the
backend does.
 
Scope:
- A styling foundation and shared layout (header, content area, consistent
  spacing, typography and colors)
- Chat experience: message bubbles, a visible loading state while an answer is
  generated, readable source/citation display, auto-scroll, and a clear
  empty state
- Document panel: upload with drag-and-drop and progress state, a cleaner
  document list, a styled delete confirmation (replacing `window.confirm`),
  and toast notifications for success and error messages
- Responsive layout that works on a phone as well as a desktop
- Basic accessibility: keyboard navigation, focus states, labelled inputs,
  sufficient contrast
- Loading, empty and error states everywhere data is fetched
**Definition of done:** every existing screen (upload, document list, delete,
ask a question) is restyled and usable on desktop and mobile widths; no
functionality regresses; frontend build and CI stay green; verified live on
deployed dev.
 
**Shipped notes:** Built with React, Vite and Tailwind. Verified on every
environment.
 
### 5.2 Register, login and logout
 
Real user accounts using Supabase Auth, which is included in the Supabase free
plan (50,000 monthly active users, social providers included).
 
Scope:
- **Register** with email + password (minimum 8 characters, email confirmation on)
- **Login** with email + password
- **Sign in with Google** (Google OAuth, configured in Google Cloud Console and
  enabled in Supabase)
- **Logout** (global: revokes all of the user's sessions)
- Password reset by email
- Frontend: login and register screens, a gate that shows the login screen to
  signed-out users, session persistence across page reloads, and the user's
  email shown with a sign-out button
- Backend: the frontend sends `Authorization: Bearer <JWT>`. An auth dependency
  verifies the token and exposes the user's ID to routes. It replaces the
  `X-API-Key` check on the ingestion, embedding, retrieval and generation
  routers. `/health` and `/` stay open.
**Definition of done:** a new user can register, log in (both methods), reach
the app, log out and be locked out again; an API call without a valid token
returns 401; an expired or tampered token is rejected; verified live on every
environment, including the Google redirect flow.
 
**Shipped notes:**
- Tokens are verified against Supabase's public keys (JWKS), accepting only
  ES256 and RS256, with audience `authenticated` and the project's issuer.
  A missing or invalid token returns 401; an unreachable key endpoint returns 503.
- The old API key was removed completely, on the backend and the frontend.
  `ACCESS_TOKEN` and `VITE_API_KEY` were deleted from all environments.
- Every environment's frontend address must be in Supabase → Authentication →
  URL Configuration → Redirect URLs (with `/**`). The Site URL is the prod
  frontend address.
- The backend refuses to start without `GEMINI_API_KEY`, `DATABASE_URL` and
  `SUPABASE_URL`, and `FRONTEND_URL` must match the frontend origin or the
  browser blocks every call with a CORS error.
### 5.3 Per-user data isolation
 
Each user only sees and searches their own documents.
 
Scope:
- Add `user_id` to documents, referencing the Supabase user
- Every query is filtered by the current user, including vector similarity
  search, so one user's chunks can never be retrieved for another
- The duplicate-filename check (409) is per user
- Delete only removes the caller's own documents (404 for another user's
  filename)
- A schema migration plus a plan for existing documents
- Tests proving isolation: user A cannot list, search, answer from, or delete
  user B's documents
**Definition of done:** two different accounts upload the same filename without
conflict, neither can see or retrieve the other's data, and this is verified by
automated tests and live on every environment.
 
**Shipped notes:**
- The migration was written as expand/contract so old code kept working against
  the migrated shared database during the staged rollout. New columns:
  `user_id uuid` (nullable) and `display_name text`. The `filename` column
  stays the globally unique storage key (`<user_id>:<name>` for new documents),
  and a partial unique index on `(user_id, display_name)` enforces the
  per-user duplicate check. This replaced the originally planned composite
  primary key.
- Existing documents were kept and assigned to the owner's account (see
  decision 6).
- Row-level security is enabled on `documents` and `chunks` with no policies,
  so the public Supabase REST interface exposes nothing. The backend connects
  as the `postgres` role, which bypasses RLS, so isolation is still enforced
  in the backend queries (see decision 5).
- Migrations: `backend/db/migrations/001_add_document_ownership.sql` and
  `002_enable_row_level_security.sql`. `backend/db/schema.sql` reflects the
  current state.
- 12 automated isolation tests in `test_user_isolation.py`, and manual
  two-account checks on every environment.
### 5.4 Known-limitations cleanup
 
Fixes the small items documented at the end of V2.
 
Scope:
- Remove the bare `try/except Exception: pass` around the vector-store write in
  the upload route. A failed write should be logged and returned to the client
  as an error, not swallowed
- Replace the deprecated `@app.on_event("startup")` with a lifespan handler
- Make the 429 response body match the `{"detail": ...}` format used elsewhere
**Definition of done:** no silent failure paths in upload; deprecation warnings
gone from the test run; all tests still pass.
 
**Shipped notes:**
- A failed chunk write is logged, the half-saved document is removed, and the
  client gets a 500 with a retryable message.
- Startup validation now runs in a lifespan handler.
- The 429 response returns `{"detail": "Rate limit exceeded: ..."}`.
- Test suite: 120 backend tests and 43 frontend tests passing. One warning
  remains, from Starlette's TestClient (third-party).
## 6. Decisions
 
| # | Decision | Options | Outcome |
|---|---------|---------|---------|
| 1 | Frontend styling approach (5.1) | Tailwind CSS / plain CSS / a component framework | **Tailwind** |
| 2 | Supabase Auth across 4 environments (5.2) | One shared project / separate projects | **One shared project**, each environment's URL added to Redirect URLs |
| 3 | Email confirmation on register (5.2) | Require / skip | **Required** (Confirm email on) |
| 4 | Fate of `ACCESS_TOKEN` / `X-API-Key` (5.2) | Remove / keep as fallback | **Removed** |
| 5 | Where isolation is enforced (5.3) | Backend queries only / also Postgres RLS | **Backend queries, plus RLS enabled with no policies** as defence in depth |
| 6 | Existing documents at migration (5.3) | Assign to first user / delete and re-upload | **Kept and assigned to the owner's account** (changed from the original leaning) |
| 7 | Final version tag | `v1.0.0` / continue at v0.x | **`v1.0.0`** |
 
## 7. Definition of Done for V3 overall
 
- [x] All 4 features shipped, tested, and live-verified across dev/staging/preprod/prod
- [ ] Wiki `V3-Scope` page updated to match this file
- [x] No known security or durability gap left undocumented (see section 9)
- [x] Final version tag created (`v1.0.0`)
## 8. Environment checklist
 
Needed on each environment for login to work:
 
| Where | Variable | Notes |
|---|---|---|
| Render (backend) | `SUPABASE_URL` | Project URL; required at startup |
| Render (backend) | `FRONTEND_URL` | Exact frontend origin, no trailing slash, or CORS blocks the browser |
| Render (backend) | `GEMINI_API_KEY`, `DATABASE_URL` | Required at startup |
| Vercel (frontend) | `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY` | Config type; baked in at build time, so redeploy after changes |
| Vercel (frontend) | `VITE_BACKEND_URL` | Backend address for that environment |
| Supabase | Redirect URLs | Each frontend origin plus `/**`; Site URL set to the prod frontend |
 
## 9. Known limitations and follow-ups
 
- **Rate limit is per proxy address, not per user.** Behind Render's proxy the
  client address collapses into a few buckets, so limits are shared between
  users. Fix by keying the limiter on the authenticated user ID.
- **Orphan documents.** Documents created by older versions between migration
  and promotion may have no `user_id`. They can be claimed by a one-off script.
- **Nullable columns.** `user_id` and `display_name` are still nullable. Make
  them `NOT NULL` in a later migration PR once no orphans remain.
- **Third-party warning** from Starlette's TestClient in the test run.
- **Logout is global.** Signing out ends the user's sessions on every device.
## 10. Change log
 
| Version | Change |
|---|---|
| v0.9.0 | V2 complete (baseline for V3) |
| v1.0.0 | V3 complete: UI overhaul, login (email + Google), per-user documents with RLS, cleanup |
 