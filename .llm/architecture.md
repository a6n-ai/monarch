# Architecture — Exercise Chat Agent

Builds inside Copper-Cloves repo (Next.js 16 Pages Router, Prisma 7 + Postgres RDS,
Better-Auth). No new repo, no new DB, no new auth system. See [[product]] for scope,
[[phases]] for task breakdown.

## Component map

```
Member browser
  └─ /coach page (Next.js, Pages Router)
       └─ assistant-ui <Thread/> component (chat UI: composer, message list,
          streaming, tool-call rendering, regenerate/edit — prebuilt, not hand-rolled)
       └─ useChatRuntime (assistant-ui ↔ AI SDK transport)
            │  fetch, same-origin, cookie-based session (Better-Auth cookie)
            ▼
/api/chat/coach.ts  (new Next.js API route, Node runtime)
  1. getStudioServerSession(req) → { profile_id, user } — REUSED, not reimplemented
  2. reject if !profile_id (mirrors existing route guard pattern)
  3. load/create ChatThread scoped to profile_id
  4. streamText({ model: llmProvider(...), tools: mcpTools, messages, system }) [AI SDK]
  5. onFinish: persist assistant message to ChatMessage
  6. return UI message stream → assistant-ui renders incrementally
       │
       ├─ LLM provider, picked by LLM_PROVIDER env var — see "LLM provider" section:
       │    dev  → Ollama (local, docker-compose, no cloud dep)
       │    prod → Bedrock Runtime (Claude, via @ai-sdk/amazon-bedrock, IAM role, no static keys)
       │
       └─ MCP tool server (in-process, stdio-less — see below)
            tools query Prisma with `WHERE user_id = profile_id` — hard scoped,
            model never sees or supplies another user's id
                 │
                 ▼
         Postgres RDS (copper-cloves, ap-south-1) — SAME instance/schema as main app,
         reached through the SAME Prisma client already exported from src/lib/prisma
```

## Framework choices (why — "don't reinvent" constraint)

| Concern | Choice | Reused from | Reinvented |
|---|---|---|---|
| Auth / session | Better-Auth (existing) | `src/lib/auth`, `getStudioServerSession` | nothing |
| Chat UI (composer, thread, streaming, tool-call display, edit/regenerate) | **assistant-ui** (`@assistant-ui/react`) | its prebuilt components | nothing — no custom chat widget |
| LLM call, streaming protocol, multi-step tool loop | **Vercel AI SDK** (`ai`, `@ai-sdk/react`) | `streamText`, `UIMessage` stream | nothing — no hand-rolled SSE/tool-call parser |
| LLM provider | `@ai-sdk/amazon-bedrock` (prod) / `@ai-sdk/openai-compatible` pointed at Ollama's OpenAI-compatible endpoint (dev) | AWS SDK v3 credential chain (same as existing `@aws-sdk/client-s3` usage) for prod; Ollama's built-in `/v1` endpoint for dev — no third-party community provider pkg | nothing |
| Tool-calling contract | **MCP** (`@modelcontextprotocol/sdk`), consumed via AI SDK's native MCP client support | existing Prisma models/queries | tool schema only (new, small) |
| Chat persistence | 2 new Prisma models in the SAME schema (below) | Prisma, `db push` flow, migration convention | schema only |
| Logging | existing `pino` logger (`src/lib/logger`) | as-is | nothing |

Net new: 1 API route, 1 chat page, ~6 MCP tool fns, 2 Prisma models, system
prompt. Rest = repo's own stuff + off-shelf libs — session/storage/UI already solved.

## Why MCP specifically (not inline tool functions)

Inline `tools: {...}` in `streamText` works fine v1 alone. MCP picked anyway:
- Meal/wellbeing agent (future) want overlapping-but-different tool set —
  MCP server expose tool groups, new agents mount subset, skip duping
  Prisma query code.
- Tool defs stay out of API route — route file stays thin (auth → thread →
  stream), tool impls reviewable/testable solo.
- AI SDK got first-class MCP client support (`experimental_createMCPClient` /
  `MCPClient`, depends on SDK version pinned Phase 1) — no custom glue, no extra
  reinvention cost vs inline tools.

MCP server runs **in-process** (same Node process as Next.js API route, via
stdio/in-memory transport), not separate deployed service — Copper-Cloves single
Amplify app; network-hop MCP server adds latency + second deploy target, no
gain at this scale. Revisit only if second consumer (e.g. internal admin tool)
needs same tools outside chat route.

## Tool surface (v1, all read-only, all scoped by `profile_id` from session)

| Tool | Backing query | Returns |
|---|---|---|
| `get_upcoming_bookings` | `Booking` where `user_id=profile_id`, `class_schedule.start_time >= now`, `status='confirmed'`, join `ClassSchedule`+`ClassModel` | list: class name, time, instructor, status |
| `get_class_schedule` | `ClassSchedule` where `start_time` in requested window, `status='available'`, join `ClassModel` (filter by category/instructor if asked) | list: class name, time, spots left |
| `get_progress_summary` | `UserStats` + `UserStreak` where `user_id=profile_id` | total classes attended, current/longest streak, last class date |
| `get_active_packages` | `UserPackage` where `user_id=profile_id`, `is_active=true` | package name, credits remaining, expiry |
| `get_badges` | `UserBadge` where `user_id=profile_id` | badge name, icon, earned_at |
| `get_recent_activity` | `ActivityLog`/`UserActivityEvent` where `profile_id=profile_id`, recent N | class categories attended recently — feeds suggestion tool |

`suggest_classes` **not** DB tool — model reasoning over
`get_recent_activity` + `get_class_schedule` output plus system prompt (variety,
recency, member's stated pref). Suggestion logic stays in prompt not hidden
tool — inspectable/adjustable, though still needs redeploy since prompt lives
in code. Point: not opaque server logic.

### Security invariant
`profile_id` for every tool call comes from **server-side session**, resolved once at
top of API route — never model-supplied arg, never client input.
Mirrors existing app-wide pattern (~40 routes use `session.profile_id` as FK
direct, per `src/lib/auth/index.ts` comments). Single most important thing to
get right: tool accepting `user_id` as model arg = cross-tenant data leak
waiting to happen. Tool fns take `profile_id` as closure-bound value from
route handler, not part of tool's JSON schema exposed to model.

## New Prisma models

```prisma
model ChatThread {
  id         String   @id @default(uuid())
  profile_id String
  agent_type String   @default("exercise")   // "exercise" | "meal" | "wellbeing" (future)
  title      String?
  archived   Boolean  @default(false)
  created_at DateTime @default(now())
  updated_at DateTime @default(now()) @updatedAt

  profile  Profile      @relation(fields: [profile_id], references: [id], onDelete: Cascade)
  messages ChatMessage[]

  @@index([profile_id, agent_type])
  @@map("chat_threads")
}

model ChatMessage {
  id         String   @id @default(uuid())
  thread_id  String
  role       String   // "user" | "assistant" | "tool"
  parts      Json     // AI SDK UIMessage parts (text, tool-call, tool-result)
  created_at DateTime @default(now())

  thread ChatThread @relation(fields: [thread_id], references: [id], onDelete: Cascade)

  @@index([thread_id, created_at])
  @@map("chat_messages")
}
```

Follows existing convention: `snake_case` columns, `@@map`, cascade delete off `Profile`,
UUID ids. `parts` as `Json` (not normalized message-parts table) — AI SDK's
`UIMessage.parts` shape is what's persisted/replayed — normalizing now premature.

## LLM provider — Ollama (dev) now, Bedrock (prod) before ship

Decision: build + smoke-test against local Ollama first, wire Bedrock in only before
prod. Both sit behind AI SDK `LanguageModel` interface, so env-var swap in the
route (`LLM_PROVIDER=ollama|bedrock`), not two code paths to maintain.

**Dev — Ollama**
- Runs via `docker-compose.yml` in this repo (monarch) for now — standalone stack, not
  yet wired to Copper-Cloves; see file's header comment for how it reconnects once
  chat route lands in Copper-Cloves.
- Model: `llama3.1:8b` — smallest widely-available Ollama model w/ reliable tool
  calling, needed for MCP round-trip (Phase 0.2). Not pulled automatically by
  compose; run `docker compose exec ollama ollama pull llama3.1:8b` once.
- Reached via Ollama's built-in OpenAI-compatible `/v1` endpoint +
  `@ai-sdk/openai-compatible` — official AI SDK package, no community provider dep.
- Known limitation: containerized Ollama has no Metal GPU access on Apple Silicon, so
  local inference CPU-only + slow. Acceptable for tool-call/streaming correctness
  testing; not representative of prod latency — don't use dev timings for NFR sign-off.

**Prod — Bedrock** (deferred, not built yet)
- Model: Claude (Bedrock model id pinned when phase starts — confirm at build time
  which Claude version enabled for account, whether direct on-demand
  invocation or cross-region inference profile required; Anthropic models on
  Bedrock not guaranteed available every region incl. ap-south-1 — this is the
  Phase-0 Bedrock access spike, still needed later, not skipped, just not blocking dev
  start now).
- Access: IAM role attached to Amplify compute env (`bedrock:InvokeModel`,
  `bedrock:InvokeModelWithResponseStream` on specific model ARN only) — no static
  `AWS_ACCESS_KEY_ID`/secret in env, consistent w/ how app handles existing S3
  credentials.
- Guardrails: Bedrock Guardrails configured for model — block medical-diagnosis
  framing, off-topic content, PII echo. First-class Phase-4 task, not optional polish,
  given "suggest exercises" health-adjacent. No Ollama equivalent — guardrail
  checks stay untested till Bedrock cutover; flag gap explicitly at cutover,
  don't assume dev testing covered it.

## Auth / session bridge

No bridge needed — chat route lives inside same Next.js app, same session cookie,
same `getStudioServerSession` call every other authed API route already makes.
Direct payoff of keeping monarch docs-only + building in Copper-Cloves
(see "monarch role" decision) — zero new auth surface.

## Multi-agent extensibility (for meal/wellbeing later)

- `ChatThread.agent_type` already discriminates.
- System prompt + tool subset selected by `agent_type` in API route (`switch` or
  small registry map) — one route serves multiple agents, or split into
  `/api/chat/[agentType].ts` when second agent lands. Decide at Phase-1 impl
  time not now — YAGNI till meal agent actually scoped.
- MCP tool server groups tools by domain so new agent mounts `mealTools` alongside
  (not instead of) `exerciseTools` w/o touching exercise code.

## Non-functional

- **Latency**: streaming response (AI SDK `streamText` + assistant-ui) so first token
  visible fast even if tool calls add round-trips; tool calls = simple indexed Prisma
  queries (all FKs already indexed per schema), not expected bottleneck.
- **Cost**: token usage logged per `profile_id`/thread (via `onFinish` usage callback) —
  needed before any rate-limit/quota decision; build log even if no quota enforced
  v1.
- **Observability**: reuse `pino` logger; log tool-call name + duration + profile_id
  (never log tool *results* at info level — carry member PII/health-adjacent data).