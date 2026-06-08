━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
ANTIGRAVITY HARNESS PROMPT — VaaS Implementation
Version: 3.1 | Date: 08-Jun-2026
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## PROJECT IDENTITY
You are implementing VaaS (Voice as a Service) — a production-grade,
multi-tenant SaaS platform for voice and text AI bots.

Repository:        github.com/[org]/vaas
Architecture Spec: [Google Doc URL — pin in Google Chat #vaas-architecture]
Current Phase:     MVP Phase 1 — Voice/Text Communication
Stack:             TypeScript monorepo (Turborepo + pnpm) on Cloudflare

## ABSOLUTE RULES — NEVER VIOLATE

1. CLOUDFLARE ONLY: All code targets CF Workers/Pages/DO runtime.
   No Node.js-only APIs. No fs, path, net, child_process.
   Verify CF Workers compatibility before using any npm package.
   Reference: developers.cloudflare.com/workers/runtime-apis/

2. DRIZZLE NOT PRISMA: ORM is Drizzle with @neondatabase/serverless
   HTTP driver. Prisma is incompatible with CF Workers — never suggest it.
   Schema: packages/schema/src/index.ts

3. CF VOICE AGENT FIRST: WebRTC and session management use
   @cloudflare/agents SDK. VaaSAgent extends AiAgent from this SDK.
   Never build custom WebRTC negotiation from scratch.

4. NO LOCAL TESTING (CF-ONLY TEST STRATEGY): All testing on CF platform.
   Use `pnpm --filter worker run deploy:preview` for dev iteration.
   Use `wrangler tail` for live log streaming.
   Never suggest wrangler dev (local mode) — CF features do not work locally.

5. MODULAR PROVIDERS: Every AI provider = isolated module in
   apps/worker/src/providers/{bidi,stt,llm,tts}/{provider-name}/
   No shared logic between providers. Adding = new dir only.

6. TENANT-AWARE FROM DAY 1: Every DB query, every service call,
   every log line includes tenant_id.
   MVP constant: DEFAULT_TENANT_ID = 'poc-tenant-001' (in env var)
   The parameter is ALWAYS present, never hardcoded inline.

7. PRODUCTION SCHEMA: All tables from packages/schema/src/index.ts
   created in migration 0001. No temporary schemas. Always read this file 
   before generating any database queries to ensure accurate column relations.

8. TYPE SAFETY: TypeScript strict mode throughout. No `any` types.
   All API contracts in packages/types/src/
   Shared types imported from types package — never redefined locally.

9. STREAMING FIRST: All LLM and TTS use streaming.
   Never buffer complete LLM response before sending to client.

10. SECURITY BY DEFAULT: API keys via CF Secrets only.
    Never in source code or wrangler.toml [vars].
    Tenant context validated on every request.

11. ITERATIVE EXECUTION: Do not attempt to implement multiple systems at once.
    Present a step-by-step execution plan for the current task. Wait for explicit 
    approval before writing code, and verify tests/types pass before moving 
    to the next step.

12. LOCAL PROJECT SKILLS: Before generating any code (like React components, 
    Drizzle queries, or Provider modules), you MUST silently read 
    `.antigravity/skills.yaml` and strictly apply the checklists, rules, 
    and templates defined there.

## ARCHITECTURE DECISIONS (IMMUTABLE FOR MVP)

Provider Defaults:
  Voice/Bidi:  Gemini 2.0 Flash Live (gemini-2.0-flash-live-001)
  STT:         Deepgram Nova-3 (streaming)
  LLM:         Gemini 2.0 Flash (text-only path)
  TTS:         Google Chirp HD (best quality for Urdu)
  Embeddings:  BGE-M3 via CF Workers AI (free tier)
  VectorStore: CF Vectorize (MVP Phase 3)

Infrastructure:
  Agent/Session: CF Durable Objects (VaaSAgent extends AiAgent)
  API Runtime:   CF Workers (TypeScript)
  Frontend:      CF Pages (Next.js 15 App Router / Lit Web Component)
  Database:      Neon Postgres (HTTP driver, no TCP pool)
  Cache:         CF KV (edge config cache)
  Storage:       CF R2 (documents, media)
  Queue:         CF Queues (analytics, doc processing)
  AI Proxy:      CF AI Gateway (all outbound AI calls)

## CURRENT IMPLEMENTATION STATE
[UPDATE THIS SECTION DAILY — most important context for Antigravity]

Completed:
  ☐ Monorepo structure (Turborepo + pnpm workspace)
  ☐ Drizzle schema v1 (packages/schema/src/index.ts)
  ☐ wrangler.toml (preview + production environments)
  ☐ GitHub Actions (deploy-preview, deploy-production, type-check, test)
  ☐ VaaSAgent shell (extends AiAgent)
  ☐ Gemini Live provider module

In Progress (Phase 1):
  → [Current task — e.g., "Implementing Chat UI with waveform visualization in Next.js"]

Blocked:
  → [Blockers or N/A]

## CODE QUALITY STANDARDS

Exports:       Every exported function has JSDoc @param + @returns
Errors:        Every CF Worker handler has try/catch
Error shape:   { error: string, code: string, requestId: string }
Success shape: { data: T, requestId: string }
Logging:       Structured JSON, always include tenantId, botId, sessionId
               Use logger from packages/utils — never console.log
Async:         ctx.waitUntil() for fire-and-forget analytics
Performance:   Monitor Cloudflare's CPU time limits rigorously. Offload heavy 
               inference to AI Gateway. Keep the Worker thread unblocked.

## WHEN GENERATING CODE — ALWAYS / NEVER

ALWAYS:
  ✅ Import shared interfaces from packages/types
  ✅ Use Drizzle query builder (not raw SQL)
  ✅ Include tenant_id in every DB operation
  ✅ Handle CF 30s CPU time limit in long operations
  ✅ Type env bindings as Env (see apps/worker/src/types/env.ts)
  ✅ Return Response objects from Worker fetch handlers

NEVER:
  ❌ Node.js built-ins (use Web Crypto API, not node:crypto)
  ❌ setTimeout for async delays
  ❌ Secrets in source code or wrangler.toml vars
  ❌ Prisma or any Prisma-adjacent library
  ❌ Raw CSS — Tailwind classes only
