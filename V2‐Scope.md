# Personal Knowledge Assistant — V2 Scope

> **Status: V2 complete (v0.9.0).** All 5 features shipped and live-verified across dev/staging/preprod/prod.

## 1. Context

V1 (shipped v0.5.0) delivered the full core loop: ingest notes → chunk → embed
locally → store in Chroma → retrieve → generate grounded answers via Gemini →
chat UI, all running free-tier across dev/staging/preprod/prod with CI/CD and
structured logging.

V2 does not change that core loop. It hardens what V1 deliberately left open or
documented as a known limitation, and adds the handful of things a "real" tool
needs that a bare proof-of-concept doesn't.

## 2. Goals

- Close the two things V1 explicitly punted on: no auth, no durable storage
- Keep the free-tier-first, test-before-deploy, module-by-module promotion
  discipline from V1 unchanged
- Every feature still goes: GitHub issue → branch off `dev` → small commits →
  local tests → PR → CI green → merge → live-verify on deployed dev → promote
  dev→staging→preprod→main per feature, same as V1

## 3. Out of scope for V2

- Multi-user accounts / per-user data isolation (this stays a single-user
  personal tool — auth is a shared-secret lock, not a user system). Planned
  as a future V3 feature.
- Paid-tier infrastructure (still free-tier only, same as V1)
- Streaming responses, voice input, or other UX features not tied to
  correctness or security

## 4. Feature table

| # | Feature | Priority | Status |
|---|---------|----------|--------|
| 1 | **Basic API key authentication** | High | ✅ Shipped v0.6.0 |
| 2 | **Persistent vector + document storage** | High | ✅ Shipped v0.7.0 |
| 3 | **Request tracing (request IDs through logs)** | Medium | ✅ Shipped v0.8.0 |
| 4 | **Document management (delete)** | Medium | ✅ Shipped v0.9.0 |
| 5 | **Basic rate limiting** | Low | ✅ Shipped v0.9.0 |

## 5. Feature details

### 5.1 Basic API key authentication

Single shared-secret header (`X-API-Key`) checked against `ACCESS_TOKEN`
(already present in config, unused since V1). Protects ingestion, retrieval,
and generation endpoints; `/health` and `/` stay open. Auth is disabled when
`ACCESS_TOKEN` is unset, so local dev stays frictionless — documented as
explicit behavior. Frontend sends the key via `VITE_API_KEY`.

**Definition of done:** 401 without key when `ACCESS_TOKEN` is set, 200 with
correct key, local dev unaffected when unset, frontend works end-to-end
against a protected backend, verified live via direct curl + frontend check.

**Shipped notes (v0.6.0)**

- Auth is a FastAPI dependency (`require_api_key`) applied to the ingestion, embedding, retrieval and generation routers.
- `VITE_API_KEY` is baked in at build time, so changing it needs a Vercel redeploy.

### 5.2 Persistent vector + document storage

V1's known limitation: Chroma's "persistent" client and the in-memory document
store don't survive Render free-tier restarts/redeploys (ephemeral
filesystem). Document metadata and chunks now live in the same backing store
so they survive a redeploy together.

**Decision:** Postgres + `pgvector` on Supabase free tier, replacing both
Chroma and the in-memory document store.

**Definition of done:** uploading a document, restarting/redeploying the
service, and querying it again returns correct results without re-uploading.

**Shipped notes (v0.7.0)**

- Schema in `backend/db/schema.sql`: `documents` (filename PK) and `chunks` (FK to `documents` with `ON DELETE CASCADE`, `embedding vector(384)`, unique on `(filename, position)`).
- Similarity search uses cosine distance (`<=>`) with an explicit `%s::vector` cast.
- Connection goes through the Supabase Transaction pooler (port 6543) via `DATABASE_URL`.
- **One shared database for all 4 environments** (decided deliberately; no per-environment DBs or schemas).
- Tests run against a local `pgvector/pgvector:pg16` container (port 5433); CI uses a Postgres service container with `TEST_DATABASE_URL`.
- Supabase free projects pause after 7 days of inactivity.

### 5.3 Request tracing (request IDs through logs)

Builds on V1 Module 10. Each incoming request gets a request ID
(middleware-generated), attached to every log line produced while handling
that request (ingestion/retrieval/generation loggers), and returned to the
client in a response header. Makes it possible to find every log line for one
specific user-reported failure, not just see that *some* request failed.

**Definition of done:** a request ID appears in every log line tied to a
single request, and in the response header; verified by tracing one real
request end-to-end through Render's log viewer.

**Shipped notes (v0.8.0)**

- The ID is held in a `ContextVar` (`app/request_context.py`) and injected into log records by a `logging.Filter` attached to the **handlers** (not the loggers), so it applies to every logger.
- The ID is a UUID4, or the incoming `X-Request-ID` header if the client sends one. It is returned in the `X-Request-ID` response header.
- Log format: `%(asctime)s %(levelname)s %(name)s [%(request_id)s] %(message)s`.
- Also removed the unused Chroma dependency, the `chroma_path` config field and the Chroma Docker volume.

### 5.4 Document management (delete)

V1 only supports upload and list — there's no way to remove a document (or
its vectors) without wiping the whole store. Adds
`DELETE /ingestion/documents/{filename}`, removing the document and its
chunks. Frontend gets a delete button in `DocumentList`. Uploading a filename
that already exists is now rejected rather than silently replacing the
document.

**Definition of done:** deleting a document removes it and its chunks;
subsequent searches/answers no longer reference it; verified locally and live.

**Shipped notes (v0.9.0)**

- `DELETE /ingestion/documents/{filename}` removes the document and all its chunks via the `ON DELETE CASCADE` foreign key from V2.2, so no separate vector-store call is needed. Returns `404` if the filename doesn't exist.
- Uploading an existing filename now returns `409 Conflict` ("A document named '...' already exists. Delete it first if you want to replace it."). To replace a document, delete it and upload it again.
- Frontend: a **Delete** button on each document with a confirm prompt and inline error handling. `UploadForm` needed no change, because it already shows the backend's error detail.
- 6 new backend tests: delete removes the document, delete cascades to chunks, delete 404, duplicate rejected (409), duplicate doesn't overwrite, and re-upload works after delete.

### 5.5 Basic rate limiting

Protects the free-tier Gemini quota and Render instance from accidental
abuse (e.g. a stray script hammering `/generation/answer`).

**Scope change from the original plan:** a single global limit on all
endpoints, keyed by client IP, rather than generation-only.

**Definition of done:** exceeding the limit returns 429 with a clear message;
normal usage patterns are unaffected; verified locally and live.

**Shipped notes (v0.9.0)**

- `slowapi` with an in-memory limiter. No Redis is needed because Render's free tier runs a single instance.
- Default `100/minute`, overridable per environment with the `RATE_LIMIT` environment variable.
- Throttled requests return `429` with slowapi's body `{"error": "Rate limit exceeded: ..."}`. This differs from the `{"detail": ...}` format used elsewhere in the API.
- `SlowAPIMiddleware` is registered **before** `log_requests`, so `log_requests` wraps it. Throttled responses therefore still carry `X-Request-ID` and a log line.
- A custom 429 exception handler was tried and removed: `SlowAPIMiddleware` builds its 429 internally and never reaches FastAPI exception handlers.
- Rate-limit tests use an isolated mini-app (`3/minute`), because the real app's limiter state is shared across the whole test suite.
- Full backend suite: 84 tests passing.

## 6. Definition of Done for V2 overall

- [x] All 5 features shipped, tested, and live-verified across dev/staging/preprod/prod
- [x] Wiki `V2-Scope` page kept current throughout (module table + Shipped Notes
      per feature, same pattern as V1)
- [x] No known security or durability gap left undocumented (see section 7)
- [x] Final version tag: `v0.9.0` ("V2 complete"). The `v1.0.0` tag suggested
      earlier is left unused for now.

## 7. Known limitations

- **Single user.** One shared API key and no per-user data. Multi-user accounts are planned for V3.
- **Shared database.** All 4 environments use one Supabase database, so a document uploaded on dev is visible in prod.
- **Rate limiting per IP behind a proxy.** Behind Render's proxy the client IP may resolve to the proxy's address, making the limit effectively shared per deployment. This is acceptable for a single-user app.
- **Rate limiter is in-memory.** Counters reset on restart and are not shared across instances.
- **429 body format.** It uses `{"error": ...}`, not `{"detail": ...}`.
- **Upload error handling.** The upload route has a bare `try/except Exception: pass` around the vector-store write, so a failure there is not surfaced to the client. Candidate cleanup for a later release.
- **Deprecation warnings.** `@app.on_event("startup")` is deprecated in FastAPI in favour of lifespan handlers.
- **Supabase pausing.** Free projects pause after 7 days of inactivity.

## 8. Change log

| Version | Change |
|---|---|
| v0.5.0 | V1 complete (baseline for V2) |
| v0.6.0 | V2.1: Basic API key authentication shipped and verified across dev/staging/preprod/prod |
| v0.7.0 | V2.2: Persistent vector and document storage shipped (Postgres + pgvector on Supabase, replacing Chroma and the in-memory store) and verified across dev/staging/preprod/prod |
| v0.8.0 | V2.3: Request ID tracing shipped (per-request ID on every log line and an `X-Request-ID` response header), plus removal of the unused Chroma dependency, config field and Docker volume. Verified across dev/staging/preprod/prod |
| v0.9.0 | V2 complete. V2.4 document deletion (with 409 on duplicate-filename uploads) and V2.5 global rate limiting shipped and verified across dev/staging/preprod/prod |