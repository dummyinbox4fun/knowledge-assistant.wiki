# Personal Knowledge Assistant — V4 Scope
 
**Status: planned. Baseline is v1.0.0 (V3 complete).**
 
## 1. Context
 
V3 made the app multi-user: login, per-user documents, a modern UI. The core
loop is still "one question in, one answer out". Each new question replaces the
previous answer on screen, nothing is saved, and follow-up questions have no
memory of what came before. It behaves like a search box, not a chat.
 
V4 turns it into a real conversational app, in the style of Claude or ChatGPT:
a conversation thread, a sidebar of saved chats, history that reopens where you
left off, answers that understand follow-up questions, and the interaction
details people expect (streaming, stop, copy, regenerate). It also adds two
features specific to a personal knowledge assistant: scoping a chat to chosen
documents, and searching across all chats.
 
## 2. Goals
 
- Questions and answers stay on screen as a thread, in order
- Every chat is saved per user and can be reopened, renamed and deleted
- Follow-up questions are answered using the earlier messages in the same chat
- Answers stream in as they are generated, and can be stopped
- A chat can be limited to chosen documents
- Stay free-tier only, and protect the free-tier limits (Gemini quota, database size)
- Keep the V3 discipline: GitHub issue → branch off `dev` → small commits →
  local tests → PR → CI green → merge → live-verify on deployed dev. All V4
  features merge to `dev` first, then promote once to staging → preprod → main
  after dev is fully verified
## 3. Out of scope for V4
 
- Sharing chats or documents between users, teams, roles, admin panels
- Editing a past question and branching the conversation
- Voice input, mobile app, paid-tier infrastructure
- Thumbs up/down feedback, Markdown export, dark mode, pinned chats (candidates
  for a later version)
- Per-user rate limiting and the NOT NULL tightening migration (tracked
  separately, see V3 known limitations)
## 4. Feature table
 
| # | Feature | Priority | Status |
|---|---------|----------|--------|
| 1 | **Conversation storage and API** | High | Not started |
| 2 | **Chat UI: thread, sidebar, history, rename, delete** | High | Not started |
| 3 | **Conversation-aware answers (follow-ups, titles)** | High | Not started |
| 4 | **Streaming answers and Stop** | High | Not started |
| 5 | **Message actions: Copy and Regenerate** | Medium | Not started |
| 6 | **Scope a chat to chosen documents** | Medium | Not started |
| 7 | **Search across chats** | Medium | Not started |
| 8 | **Starter prompts and empty states** | Low | Not started |
| 9 | **Hardening: limits, abuse protection, docs** | Medium | Not started |
 
Suggested order: 1 → 2 → 3 → 4 → 5 → 6 → 7 → 8 → 9. Storage comes first
because everything else depends on it. The UI comes second so each later
feature is built into a working chat screen. Follow-up awareness comes before
streaming so the answering path is settled before it is converted to a stream.
 
## 5. Feature details
 
### 5.1 Conversation storage and API
 
Scope:
- New tables, owned by the Supabase user:
  - `conversations`: `id` (uuid), `user_id` (uuid, not null), `title`,
    `created_at`, `updated_at`
  - `messages`: `id` (uuid), `conversation_id` (FK, on delete cascade), `role`
    (`user` or `assistant`), `content`, `sources` (jsonb, assistant messages
    only), `status` (`complete`, `stopped` or `error`), `created_at`
  - Index on `(user_id, updated_at desc)` for the sidebar list, and on
    `(conversation_id, created_at)` for loading a thread
- Row-level security enabled on both tables with no policies, as for
  documents. The backend filters every query by `user_id`
- Endpoints, all requiring a login and all filtered to the caller:
  - list chats (newest first, paginated)
  - create a chat
  - get one chat with its messages
  - rename a chat
  - delete a chat (removes its messages)
  - ask a question in a chat (saves the user message and the answer)
- Another user's chat ID returns 404, never 403, so IDs don't leak existence
- The existing stateless ask endpoint keeps working until the UI has moved over,
  then is retired in a cleanup PR
- Schema migration is additive only (new tables), so old code keeps working
  against the shared database during the staged rollout. Added to
  `backend/db/schema.sql` and `backend/db/migrations/003_...`
**Definition of done:** a chat and its messages can be created, listed, loaded,
renamed and deleted through the API; user A cannot list, read, rename, delete or
add messages to user B's chats; automated tests prove this; migration applied
and verified on the shared database.
 
### 5.2 Chat UI: thread, sidebar, history, rename, delete
 
Scope:
- Message thread: user and assistant bubbles stay in order, new messages are
  appended, auto-scroll to the latest message (without fighting the user if
  they have scrolled up), sources shown under each answer
- Sidebar:
  - "New chat" button
  - recent chats grouped by date (Today, Yesterday, Previous 7 days, Older)
  - active chat highlighted
  - rename and delete from a per-chat menu, with a styled delete confirmation
  - on mobile the sidebar is a slide-out drawer
  - infinite scroll or "load more" for long lists
- The URL reflects the open chat (`/chat/<id>`), so reload, back/forward and
  bookmarks return to the same conversation. An unknown or foreign ID shows a
  "chat not found" state
- Opening an old chat loads its full history and the user can keep asking
  in it
- Loading, empty and error states for the list and for each thread
- Existing screens (upload, document list) remain reachable
- Accessibility: keyboard navigation through the sidebar and menus, focus
  management when switching chats, labelled controls, sufficient contrast
**Definition of done:** ask three questions in a row and all three remain
visible; reload the page and the thread is still there; switch between chats
from the sidebar; rename and delete work; usable at phone and desktop widths;
frontend tests cover the new components; verified live on dev.
 
### 5.3 Conversation-aware answers
 
Scope:
- When a question is asked inside a chat, the backend sends the most recent
  messages (default last 10, configurable) to the model along with the retrieved
  document chunks
- Follow-up rewriting: a vague follow-up such as "what about the second one?"
  is first rewritten into a standalone search query using the recent messages,
  and retrieval runs on the rewritten query. The original text is what is saved
  and shown
- If a chat has no history, the rewrite step is skipped (no extra model call)
- Auto-generated chat title from the first exchange, set once after the first
  answer, 60 characters at most. Falls back to the first question trimmed if
  title generation fails
- The model is instructed to answer only from the retrieved documents and to
  say so when they do not contain the answer, as before
- History is capped by message count and total characters to protect the free
  Gemini quota. The cap is logged when applied
- A failed model call saves the user message and an assistant message with
  status `error`, and the UI offers a retry
**Definition of done:** in a test chat, a pronoun follow-up ("and when was it
founded?") returns a correct, sourced answer; a first question in a new chat
costs one model call (plus title); the title appears in the sidebar; automated
tests cover rewriting, history capping and the error path.
 
### 5.4 Streaming answers and Stop
 
Scope:
- Answers arrive token by token over Server-Sent Events from a streaming ask
  endpoint. The frontend reads the stream with `fetch` (not `EventSource`,
  which cannot send the `Authorization` header)
- Event types: `sources` (sent first, so sources can render early), `token`,
  `done` (with the saved message ID), `error`
- **Stop** button replaces Send while generating. It aborts the request. The
  partial answer is kept and saved with status `stopped`
- If the client disconnects, the backend stops generating and saves the partial
  answer, so no model quota is wasted
- Works behind Render's proxy on the free tier. Response headers disable
  buffering, and a keep-alive comment is sent during slow retrieval so idle
  connections are not dropped
- Rate limiting applies once per ask, not per token. Authentication is
  checked before the stream starts, so an invalid token still returns a normal
  401
- Non-streaming fallback if streaming is unavailable, so the app never
  gets stuck
**Definition of done:** text visibly appears progressively on deployed dev;
Stop ends generation within a second and the partial answer persists after
reload; closing the tab mid-answer does not leave a half-written message in an
inconsistent state; tests cover streamed events, abort and error paths.
 
### 5.5 Message actions: Copy and Regenerate
 
Scope:
- **Copy** on every assistant message, with a brief "Copied" confirmation.
  Copy also available on user messages
- **Regenerate** on the latest assistant message only. It re-asks the same
  question with the same history and replaces that answer (the old one is not
  kept). Streams like a normal answer and can be stopped
- Regenerate is also offered on messages with status `stopped` or `error`
- Buttons are keyboard accessible and visible on touch devices (not hover-only)
**Definition of done:** copy puts the answer text on the clipboard; regenerate
replaces the last answer and the replacement persists after reload; buttons
work on mobile widths; tests cover both actions.
 
### 5.6 Scope a chat to chosen documents
 
Scope:
- A chat can be limited to a subset of the user's documents. Default is all
  documents
- UI: a document picker in the chat header or composer showing the current
  scope (for example "All documents" or "3 documents"), with search in the
  picker
- Storage: `conversation_documents` (conversation ID, document storage key,
  cascade delete on both sides). The scope is saved per chat and restored when
  the chat is reopened
- Retrieval filters chunks to the scoped documents in addition to the user
  filter, in the same query, so out-of-scope chunks can never be returned
- Only documents the caller owns can be added to a scope; others return 404
- If every scoped document is later deleted, the chat falls back to "All
  documents" and the UI says so
- Scope can be changed mid-chat. The change applies to later questions only
**Definition of done:** with two uploaded documents, a chat scoped to one never
returns sources from the other; the scope survives reload; a user cannot scope
to another user's document; automated tests prove both; verified live on dev.
 
### 5.7 Search across chats
 
Scope:
- A search box at the top of the sidebar, matching chat titles and message
  contents, limited to the caller's chats
- Results show the chat title plus a snippet of the matching text, and open
  the chat at that message
- Debounced input, loading and "no results" states
- Implemented with Postgres full-text search or `ILIKE` on the existing
  tables, chosen by measuring on realistic data. No new infrastructure
**Definition of done:** searching a phrase from an old answer finds the chat;
results never include another user's content (tested); response stays fast on
a few thousand messages.
 
### 5.8 Starter prompts and empty states
 
Scope:
- An empty new chat shows a short greeting and 3 to 4 clickable starter prompts
  (for example "Summarise my latest document", "What are the key facts across
  my documents?"). Prompts adapt: if the user has no documents, the empty state
  points to upload instead
- Clicking a prompt fills the composer (the user can edit before sending)
- Consistent empty, loading and error states across chat list, thread and
  document picker
**Definition of done:** a brand-new account sees an upload prompt; an account
with documents sees starter prompts; both verified live.
 
### 5.9 Hardening: limits, abuse protection, docs
 
Scope:
- Server-side limits, with clear error messages: maximum question length,
  maximum chats per user, maximum messages per chat. Limits are settings, not
  constants
- Streaming-specific protections: cap on generated length, timeout for stuck
  generations, cleanup of messages left in a pending state by a crash
- Logging: chat ID, message counts, history trimming and stream outcome
  (complete, stopped, error), with no message content in logs
- Retire the old stateless ask endpoint once nothing uses it
- Update `docs/v4-scope.md`, the Wiki, and the environment checklist.
  Rewrite the README at the end, as planned
**Definition of done:** limits enforced and tested; no pending messages remain
after a simulated crash; documentation updated.
 
## 6. Non-functional requirements (apply to every feature)
 
- **Isolation:** every new query filters by `user_id`, and every new endpoint
  has an automated test proving another user gets 404 and no data
- **Backward compatibility:** migrations are additive during the rollout, and
  old code is verified against the migrated shared database before promotion
- **Tests:** backend and frontend tests added with each feature; CI green before
  merge; no reduction in the 120 backend / 43 frontend baseline
- **Free tier:** no paid services. Watch Gemini quota (history cap, rewrite call
  only when needed) and Supabase database size (message limits)
- **Accessibility:** keyboard operable, visible focus, labelled controls,
  screen-reader-friendly live region for streamed answers
- **Security:** no secrets in the frontend bundle or logs; message content is
  never written to logs; rendered answer text is sanitised
- **Performance:** first token on a warm backend within a few seconds; chat list
  and thread load without noticeable delay
## 7. Open decisions
 
Directions agreed on 15 November 2026. Items marked "decide" are settled when
the relevant feature starts.
 
| # | Decision | Options | Agreed direction |
|---|---------|---------|---------|
| 1 | Version tag for the release | `v1.1.0` (backward-compatible features) / `v2.0.0` | `v1.1.0` (see section 9) |
| 2 | Retention of chats | Keep until the user deletes / auto-expire after N days | Keep until deleted |
| 3 | Number of history messages sent to the model (5.3) | 6 / 10 / 20 | 10, configurable |
| 4 | Partial answers on Stop (5.4) | Keep with status `stopped` / discard | Keep |
| 5 | Regenerate history (5.5) | Replace the answer / keep all versions | Replace |
| 6 | Search technique (5.7) | Full-text search / `ILIKE` | Decide by measuring |
| 7 | Frontend routing (5.2) | Add a router library / hand-rolled path handling | Add a small router |
| 8 | Markdown rendering for answers (5.2) | Render Markdown with sanitising / plain text | Render Markdown |
| 9 | Limits (5.9) | Question length, chats per user, messages per chat | Decide at 5.9 start |
 
## 8. Definition of Done for V4 overall
 
- [ ] All 9 features shipped, tested, and live-verified on dev, then promoted
      and verified on staging, preprod and prod
- [ ] Per-user isolation tests exist for every new endpoint
- [ ] Docs updated: `docs/v4-scope.md`, Wiki `V4-Scope` page, environment checklist
- [ ] No known security or durability gap left undocumented
- [ ] Release tag created and GitHub release published
## 9. Versioning note
 
V3 shipped as `v1.0.0`. Under semantic versioning a major bump (`v2.0.0`) is for
changes that break existing users or integrations. V4 adds features and keeps
the existing API and login working, so the leaning is `v1.1.0`. The size of
the release is not what decides this. If any part of V4 ends up changing an
existing endpoint in a breaking way, revisit it.
 
## 10. Change log
 
| Version | Change |
|---|---|
| v1.0.0 | V3 complete (baseline for V4) |
 