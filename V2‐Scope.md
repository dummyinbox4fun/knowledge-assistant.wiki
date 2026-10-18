# Personal Knowledge Assistant — V2 Scope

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
  personal tool — auth is a shared-secret lock, not a user system)
- Paid-tier infrastructure (still free-tier only, same as V1)
- Streaming responses, voice input, or other UX features not tied to
  correctness or security

## 4. Feature table

| # | Feature | Priority | Status |
|---|---------|----------|--------|
| 1 | **Basic API key authentication** | High | ✅ Shipped v0.6.0 |
| 2 | **Persistent vector + document storage** | High | Not started |
| 3 | **Request tracing (request IDs through logs)** | Medium | Not started |
| 4 | **Document management (delete/re-index)** | Medium | Not started |
| 5 | **Basic rate limiting** | Low | Not started |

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

### 5.2 Persistent vector + document storage

V1's known limitation: Chroma's "persistent" client and the in-memory document
store don't survive Render free-tier restarts/redeploys (ephemeral
filesystem). Candidate approaches (to be decided when this feature starts):
- A free-tier managed Postgres with `pgvector` (e.g. Supabase or Neon free
  tier) replacing Chroma
- Or, simpler: a free-tier persistent disk if Render offers one at this scale,
  keeping Chroma as-is
Document metadata store (currently in-memory, lost on restart) moves to the
same backing store so documents and chunks survive a redeploy together.

**Definition of done:** uploading a document, restarting/redeploying the
service, and querying it again returns correct results without re-uploading.

### 5.3 Request tracing (request IDs through logs)

Builds on V1 Module 10. Each incoming request gets a short request ID
(middleware-generated), attached to every log line produced while handling
that request (ingestion/retrieval/generation loggers), and returned to the
client in a response header. Makes it possible to find every log line for one
specific user-reported failure, not just see that *some* request failed.

**Definition of done:** a request ID appears in every log line tied to a
single request, and in the response header; verified by tracing one real
request end-to-end through Render's log viewer.

### 5.4 Document management (delete / re-index)

V1 only supports upload and list — there's no way to remove a document (or
its vectors) without wiping the whole store. Adds `DELETE
/ingestion/documents/{filename}`, removing both the document-store entry and
its chunks from Chroma. Frontend gets a delete button in `DocumentList`.

**Definition of done:** deleting a document removes it from both stores;
subsequent searches/answers no longer reference it; verified locally and live.

### 5.5 Basic rate limiting

Protects the free-tier Gemini quota and Render instance from accidental
abuse (e.g. a stray script hammering `/generation/answer`). A simple
in-memory sliding-window limiter per IP (or per API key, once 5.1 ships) on
the generation endpoint specifically, since that's the one with real external
cost.

**Definition of done:** exceeding the limit returns 429 with a clear message;
normal usage patterns are unaffected; verified locally and live.

## 6. Definition of Done for V2 overall

- [ ] All 5 features shipped, tested, and live-verified across dev/staging/preprod/prod
- [ ] Wiki `V2-Scope` page kept current throughout (module table + Shipped Notes
      per feature, same pattern as V1)
- [ ] No known security or durability gap left undocumented
- [ ] Final version tag (e.g. `v1.0.0`, marking this as the first "hardened"
      release past the proof-of-concept V1)

## 7. Change log

| Version | Change |
|---|---|
| v0.5.0 | V1 complete (baseline for V2) |
| v0.6.0 | V2.1: Basic API key authentication shipped and verified across dev/staging/preprod/prod |
| v0.7.0 | V2.2: Persistent vector and document storage shipped (Postgres + pgvector on Supabase, replacing Chroma and the in-memory store) and verified across dev/staging/preprod/prod |
| v0.8.0 | V2.3: Request ID tracing shipped (per-request ID on every log line and an `X-Request-ID` response header), plus removal of the unused Chroma dependency, config field and Docker volume. Verified across dev/staging/preprod/prod |
| v0.9.0 | V2 complete. V2.4 document deletion (with 409 on duplicate-filename uploads) and V2.5 global rate limiting shipped and verified across dev/staging/preprod/prod |