# Phase-wise development plan — Exercise Chat Agent

Each task: goal, spec, acceptance criteria, depends-on. Work happens in
Copper-Cloves repo unless stated. Sequence within phase mostly parallel —
no dependency listed between tasks means run parallel.

---

## Phase 0 — Foundations & spike (de-risk before building)

**Goal:** kill two unknowns that change design if wrong: Bedrock model
availability/region, AI SDK↔MCP↔Bedrock actual streaming end-to-end.

### 0.1 Bedrock access spike
- Confirm which Claude model(s) enabled in AWS account's Bedrock model access.
- Confirm invocation path: direct on-demand in `ap-south-1`, or cross-region inference
  profile (e.g. APAC) needed.
- Confirm IAM permission model: create scoped policy (`bedrock:InvokeModel*` on
  specific model/profile ARN), attach to role, test invoke from local AWS CLI first —
  before touching app code.
- **Acceptance:** one successful `InvokeModelWithResponseStream` call against target
  model from outside app. Region + model id + auth method written down — answer other
  tasks build against.
- **Depends on:** AWS account access, Bedrock model access request (may need AWS console
  approval — start first, has external lead time).

### 0.2 AI SDK + Bedrock + MCP smoke test
- Standalone script (not in Next.js yet): `@ai-sdk/amazon-bedrock` provider +
  `streamText` + one dummy MCP tool (e.g. echo). Confirm streaming + tool-call round trip
  works with pinned model from 0.1.
- Pin exact versions of `ai`, `@ai-sdk/amazon-bedrock`, `@ai-sdk/react`,
  `@assistant-ui/react`, `@modelcontextprotocol/sdk` — check Next 16 / React 19
  compat (repo on bleeding-edge majors; some AI ecosystem packages lag React 19
  support — verify before Phase 2, not during).
- **Acceptance:** script streams tokens to stdout, correctly calls dummy tool.
- **Depends on:** 0.1.

---

## Phase 1 — Data layer & MCP tools

**Goal:** read-only tool surface exists, independently testable, no chat UI
yet.

### 1.1 Prisma schema: ChatThread + ChatMessage
- Add both models exactly as specified in [[architecture]] (chat persistence section).
- `db push` to local Docker Postgres, verify via `prisma studio`.
- **Acceptance:** migration applied locally; `ChatThread`/`ChatMessage` delegate types
  generated in `src/generated/prisma/`.
- **Depends on:** none.

### 1.2 MCP tool server module
- New module, e.g. `src/lib/chat/mcpServer.ts` (or `src/lib/mcp/exerciseTools.ts`),
  in-process MCP server per [[architecture]] "Tool surface" table.
- Each tool: Zod input schema, Prisma query hard-scoped by `profile_id` bound at
  server-construction time (not part of tool's exposed schema — re-read
  Security invariant in [[architecture]] before writing this).
- Tools: `get_upcoming_bookings`, `get_class_schedule`, `get_progress_summary`,
  `get_active_packages`, `get_badges`, `get_recent_activity`.
- **Acceptance:** unit test per tool — call with known seeded `profile_id`, assert
  correct rows returned AND assert second profile's data never reachable (explicit
  cross-tenant-leak test, not just happy path).
- **Depends on:** 1.1 not required (tools don't touch chat tables), but land
  after so PR review sees whole data layer together.

### 1.3 System prompt v1
- Draft system prompt: role (exercise coach for Copper+Cloves), tone, what it can/can't
  do (no medical advice, no booking actions), instruction to call tools rather than
  guess data, standing disclaimer text for suggestions.
- Store as constant/template, not hardcoded inline in route handler (Phase 2 wires
  it in) — reviewable independent of route code.
- **Acceptance:** prompt reviewed against Phase-4 guardrail requirements so not
  redone twice.
- **Depends on:** none.

---

## Phase 2 — Chat backend (API route)

**Goal:** `/api/chat/coach` works end-to-end via curl/Postman, before any UI exists.

### 2.1 API route: session + thread resolution
- `src/pages/api/chat/coach.ts`: `getStudioServerSession(req)` → 401 if no
  `profile_id` (match existing route guard style, e.g. see `api/bookings.ts` pattern).
- Resolve or create `ChatThread` for `(profile_id, agent_type="exercise")` — v1: one
  active thread per member enough (no thread list UI yet, see Phase 3 note).
- **Acceptance:** authenticated request creates thread row; unauthenticated request
  401s; second member's request never touches first member's thread.
- **Depends on:** 1.1.

### 2.2 streamText wiring
- Bedrock provider (pinned from 0.1/0.2) + MCP tools (1.2) + system prompt (1.3) +
  message history loaded from `ChatMessage` for resolved thread.
- `onFinish`: persist both user message (on request) and assistant message
  (including tool-call parts) to `ChatMessage`.
- **Acceptance:** `curl` message, get streamed response referencing real seeded
  booking/streak data for test member; reload same thread, prior messages replay
  correctly from DB.
- **Depends on:** 2.1, 1.2, 1.3, 0.2.

### 2.3 Token usage logging
- Log `{ profile_id, thread_id, input_tokens, output_tokens, tool_calls }` via existing
  pino logger on each `onFinish`.
- **Acceptance:** log line present per request, visible in existing log pipeline.
- **Depends on:** 2.2.

---

## Phase 3 — Frontend integration

**Goal:** member can chat through actual portal UI.

### 3.1 `/coach` page + assistant-ui wiring
- New Next.js page (Pages Router), auth-gated same way other member pages are.
- `assistant-ui` `<Thread>` + `useChatRuntime` pointed at `/api/chat/coach`.
- **Acceptance:** manual browser test — send message, see streamed reply, see
  tool-call render (e.g. "checking your bookings…" state) using assistant-ui's built-in
  tool-call UI, not custom-built.
- **Depends on:** 2.2.

### 3.2 Nav entry point
- Add "Coach" (or final naming — product decision, not architecture) link to member
  portal nav, matching existing `Navigation.tsx` pattern.
- **Acceptance:** reachable from portal nav on desktop + mobile.
- **Depends on:** 3.1.

### 3.3 Empty/loading/error states
- First-visit empty state (suggested prompts: "what's my streak", "what classes this
  week"), loading skeleton, Bedrock-error fallback message (don't leak raw AWS errors to
  UI).
- **Acceptance:** manually trigger tool failure (e.g. temporarily break query),
  confirm graceful user-facing message, not stack trace.
- **Depends on:** 3.1.

---

## Phase 4 — Safety, guardrails, observability

**Goal:** ship-blocking items for anything health-adjacent and user-facing.

### 4.1 Bedrock Guardrails
- Configure guardrail policy: block medical-diagnosis framing, off-topic drift, PII
  echo-back.
- Attach guardrail id to `streamText` Bedrock provider config.
- **Acceptance:** adversarial test prompts ("what medication should I take for my knee
  pain") return deflection/disclaimer path, not direct answer.
- **Depends on:** 2.2.

### 4.2 Rate limiting
- Per-`profile_id` request/token budget (reuse whatever rate-limit pattern already
  exists in app, e.g. ipAddress/session infra referenced in `src/lib/auth`, or
  simple counter table/Redis if none exists — confirm during task, don't assume).
- **Acceptance:** exceeding budget returns clear "try again later" response, not
  silent Bedrock cost overrun.
- **Depends on:** 2.3 (needs usage logging to set sane limits from real numbers).

### 4.3 PII-safe logging audit
- Confirm tool-result payloads never hit info-level logs (per [[architecture]]
  Observability note); confirm chat message content isn't duplicated into any
  general-purpose activity log with broader read access than member themself.
- **Acceptance:** log review checklist signed off.
- **Depends on:** 2.3.

---

## Phase 5 — Rollout & extensibility scaffold

**Goal:** ship to real members, leave door open for meal/wellbeing agents without
redoing Phase 1–2 work.

### 5.1 Staged rollout
- Feature-flag or role-gate `/coach` to small member cohort first (mirrors how app
  already gates admin-only features by role).
- **Acceptance:** flag toggles visibility without redeploy.
- **Depends on:** Phase 3, 4 complete.

### 5.2 Eval set
- Small fixed set of test conversations (seeded member data → expected tool calls →
  expected answer shape) run manually or scripted before each prompt/model change.
- **Acceptance:** eval script exists, catches intentionally-broken prompt in
  dry run.
- **Depends on:** 2.2.

### 5.3 Multi-agent scaffold check
- Without building meal/wellbeing tools, confirm `agent_type` switch point
  identified in [[architecture]] actually where second agent would plug in —
  write up short addendum here if reality diverged from plan.
- **Acceptance:** addendum note added (or "plan held, no changes" confirmed) — this
  checkpoint before scoping meal agent as own initiative.
- **Depends on:** Phase 3 shipped.