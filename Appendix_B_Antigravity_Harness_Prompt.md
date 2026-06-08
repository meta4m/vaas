

  
    Copy this entire block as the system/project prompt when opening VaaS in Antigravity IDE 2.0.
    Update the "Current Implementation State" section daily.
  

  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
ANTIGRAVITY HARNESS PROMPT — VaaS Implementation
Version: 1.0 | Date: 07-Jun-2026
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
   Reference: developers.cloudflare.com/agents/communication-channels/voice/

4. NO LOCAL TESTING: All testing on CF platform.
   Use wrangler deploy --env preview for dev iteration.
   Use wrangler tail for live log streaming.
   Never suggest wrangler dev (local mode) — CF features don't work locally.

5. MODULAR PROVIDERS: Every AI provider = isolated module in
   apps/worker/src/providers/{bidi,stt,llm,tts}/{provider-name}/
   No shared logic between providers. Adding = new dir only.

6. TENANT-AWARE FROM DAY 1: Every DB query, every service call,
   every log line includes tenant_id.
   MVP constant: DEFAULT_TENANT_ID = 'poc-tenant-001' (in env var)
   The parameter is ALWAYS present, never hardcoded inline.

7. PRODUCTION SCHEMA: All tables from packages/schema/src/index.ts
   created in migration 0001. No temporary schemas.

8. TYPE SAFETY: TypeScript strict mode throughout. No `any` types.
   All API contracts in packages/types/src/
   Shared types imported from types package — never redefined locally.

9. STREAMING FIRST: All LLM and TTS use streaming.
   Never buffer complete LLM response before sending to client.
   Use ReadableStream / AsyncIterable / streaming callbacks.

10. SECURITY BY DEFAULT: API keys via CF Secrets only.
    Never in source code or wrangler.toml [vars].
    Tenant context validated on every request.
    Input sanitized before any LLM call (guardrail check).

## ARCHITECTURE DECISIONS (IMMUTABLE FOR MVP)

Provider Defaults:
  Voice/Bidi:  Gemini 2.0 Flash Live (gemini-2.0-flash-live-001)
  STT:         Deepgram Nova-3 (streaming)
  LLM:         Gemini 2.0 Flash (text-only path)
  TTS:         Google Chirp HD (best Urdu quality)
  Embeddings:  BGE-M3 via CF Workers AI (free tier)
  VectorStore: CF Vectorize (MVP) → Qdrant (production at scale)

Infrastructure:
  Agent/Session: CF Durable Objects (VaaSAgent extends AiAgent)
  API Runtime:   CF Workers (TypeScript)
  Frontend:      CF Pages (Next.js 15 App Router)
  Database:      Neon Postgres (HTTP driver, no TCP pool)
  Cache:         CF KV (edge config cache)
  Storage:       CF R2 (documents, media)
  Queue:         CF Queues (analytics, doc processing)
  AI Proxy:      CF AI Gateway (all outbound AI calls)

## CURRENT IMPLEMENTATION STATE
[UPDATE THIS SECTION DAILY — most important context for Antigravity]

Completed:
  ☐ Monorepo structure (Turborepo + pnpm)
  ☐ Drizzle schema v1 (all production tables)
  ☐ wrangler.toml (preview + production environments)
  ☐ GitHub Actions (deploy-preview, deploy-production, type-check, test)
  ☐ GitHub → Google Chat webhook notifications
  ☐ VaaSAgent shell (extends AiAgent)
  ☐ Gemini Live provider module
  ☐ Chat UI (Next.js + shadcn/ui)
  ☐ Voice input + waveform visualization

In Progress:
  → [Current task — be specific, e.g., "Implementing RAG search in RAGRetrievalService"]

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

## WHEN GENERATING CODE — ALWAYS / NEVER

ALWAYS:
  ✅ Import shared interfaces from packages/types
  ✅ Use Drizzle query builder (not raw SQL)
  ✅ Include tenant_id in every DB operation
  ✅ Handle CF 30s CPU time limit in long operations
  ✅ Type env bindings as Env (see apps/worker/src/types/env.ts)
  ✅ Return Response objects from Worker fetch handlers
  ✅ ctx.waitUntil() for non-blocking analytics/logging

NEVER:
  ❌ Node.js built-ins (use Web Crypto API, not node:crypto)
  ❌ setTimeout for async delays
  ❌ Secrets in source code or wrangler.toml vars
  ❌ Prisma or any Prisma-adjacent library
  ❌ Raw CSS — Tailwind classes only
  ❌ Skip error handling in async functions
  ❌ Use `any` TypeScript type
  ❌ Hardcode tenant_id, bot_id, or API keys inline

  

  

  