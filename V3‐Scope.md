# Personal Knowledge Assistant — V3 Scope

## 1. Context

V2 (shipped v0.9.0) hardened the V1 core loop: API key auth, durable storage
(Postgres + pgvector on Supabase), request tracing, document deletion and rate
limiting. The app is still a single-user tool behind one shared API key, with a
bare-bones, unstyled HTML frontend.

V3 turns it into a real multi-user app: a modern interactive UI, proper
register / login / logout (including Google sign-in), and per-user data
isolation. The core RAG loop does not change.

## 2. Goals

- Replace the raw HTML frontend with an interactive, responsive UI
- Replace the shared API key with real user accounts (email + password and Google)
- Make every document and answer belong to a specific user
- Stay free-tier only
- Keep the same discipline as V1 and V2: GitHub issue → branch off `dev` →
  small commits → local tests → PR → CI green → merge → live-verify on deployed
  dev → promote dev→staging→preprod→main per feature

## 3. Out of scope for V3

- Paid-tier infrastructure
- Teams, sharing documents between users, roles or admin panels
- Streaming responses, voice input, mobile app
- Account-management extras beyond the basics (profile photos, 2FA, account deletion)

## 4. Feature table

| # | Feature | Priority | Status |
|---|---------|----------|--------|
| 1 | **UI overhaul (interactive, responsive frontend)** | High | Not started |
| 2 | **Register, login and logout (Supabase Auth: email+password and Google)** | High | Not started |
| 3 | **Per-user data isolation** | High | Not started |
| 4 | **Known-limitations cleanup** | Medium | Not started |

Suggested order: 1 → 2 → 3 → 4. The UI comes first so the login and register
screens are built on the new design, and per-user isolation comes only after
login works.

## 5. Feature details

### 5.1 UI overhaul

The current frontend is functional but unstyled. This feature gives it a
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

### 5.2 Register, login and logout

Real user accounts using Supabase Auth, which is included in the Supabase free
plan (50,000 monthly active users, social providers included).

Scope:
- **Register** with email + password
- **Login** with email + password
- **Sign in with Google** (Google OAuth, configured in Google Cloud Console and
  enabled in Supabase)
- **Logout**
- Password reset by email
- Frontend: login and register screens, protected routes (signed-out users see
  the login screen), session persistence across page reloads, and the user's
  email shown with a logout button
- Backend: the frontend sends `Authorization: Bearer <JWT>`. A new auth
  dependency verifies the token and exposes the user's ID to routes. It
  replaces the `X-API-Key` check on the ingestion, embedding, retrieval and
  generation routers. `/health` and `/` stay open.

**Definition of done:** a new user can register, log in (both methods), reach
the app, log out and be locked out again; an API call without a valid token
returns 401; an expired or tampered token is rejected; verified live on every
environment, including the Google redirect flow.

### 5.3 Per-user data isolation

Each user only sees and searches their own documents.

Scope:
- Add `user_id` to `documents` and `chunks`, referencing the Supabase user
- Every query is filtered by the current user, including vector similarity
  search, so one user's chunks can never be retrieved for another
- The duplicate-filename check (409) becomes per user. The primary key on
  `documents` changes from `filename` to `(user_id, filename)`, and the
  `chunks` foreign key and unique constraint change with it
- Delete only removes the caller's own documents (404 for another user's
  filename)
- A schema migration plus an agreed plan for existing documents (see open
  decisions)
- Tests proving isolation: user A cannot list, search, answer from, or delete
  user B's documents

**Definition of done:** two different accounts upload the same filename without
conflict, neither can see or retrieve the other's data, and this is verified by
automated tests and live on every environment.

### 5.4 Known-limitations cleanup

Fixes the small items documented at the end of V2.

Scope:
- Remove the bare `try/except Exception: pass` around the vector-store write in
  the upload route. A failed write should be logged and returned to the client
  as an error, not swallowed
- Replace the deprecated `@app.on_event("startup")` with a lifespan handler
- Reconsider the 429 response body so it matches the `{"detail": ...}` format
  used elsewhere (only if it can be done cleanly)

**Definition of done:** no silent failure paths in upload; deprecation warnings
gone from the test run; all tests still pass.

## 6. Open decisions

Each is to be settled when the relevant feature starts.

| # | Decision | Options | Leaning |
|---|---------|---------|---------|
| 1 | Frontend styling approach (5.1) | Tailwind CSS (+ a component library such as shadcn/ui) / plain CSS / a full component framework | Tailwind |
| 2 | Supabase Auth across 4 environments (5.2) | One shared Supabase project (the free plan allows only 2 active projects) with each environment's URL added to the allowed redirect list / separate projects | One shared project |
| 3 | Email confirmation on register (5.2) | Require confirmation / skip while in development | Decide at 5.2 start |
| 4 | Fate of `ACCESS_TOKEN` / `X-API-Key` (5.2) | Remove / keep as a fallback for scripts | Remove |
| 5 | Where isolation is enforced (5.3) | In the backend queries only / also Postgres row-level security | Backend queries, with RLS noted as a possible later hardening |
| 6 | Existing documents at migration (5.3) | Assign to the first registered user / delete and re-upload | Delete and re-upload (the data is test data) |
| 7 | Final version tag | `v1.0.0` at the end of V3 / continue at v0.x | `v1.0.0` |

## 7. Definition of Done for V3 overall

- [ ] All 4 features shipped, tested, and live-verified across dev/staging/preprod/prod
- [ ] Wiki `V3-Scope` page kept current throughout (feature table + Shipped Notes per feature)
- [ ] No known security or durability gap left undocumented
- [ ] Final version tag created

## 8. Change log

| Version | Change |
|---|---|
| v0.9.0 | V2 complete (baseline for V3) |