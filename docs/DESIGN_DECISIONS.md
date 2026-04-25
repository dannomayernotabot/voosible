# voosible — Design Decisions

> ADR-style log of key technical and product decisions. Each decision has a date, context, decision, rationale, and consequences. Decisions are immutable once written — supersede them with a new entry rather than editing in place.

Last updated: 2026-04-25

---

## DD-001: Pure client-side, BYOK architecture

**Date:** 2026-04-25 · **Status:** Accepted

**Context.** We need image generation from OpenAI and Google. Either we proxy calls through our own backend (we hold/forward user keys) or we call the APIs directly from the browser (user keys live in `localStorage` and never touch our servers).

**Decision.** Direct browser → OpenAI / Google. BYOK keys in `localStorage`. No backend proxy.

**Why.** (1) We do not want to be in the path of users' API quotas, billing, or trust. (2) Lower operational cost and complexity for the project owner. (3) Both target APIs support browser-origin calls with the user's own key.

**Consequences.** No server-side rate-limiting or cost guardrails — costs are entirely the user's responsibility. We expose a "danger" pattern (API keys in browser memory); we mitigate by never persisting keys outside `localStorage` on the user's machine. We may need to revisit if CORS or vendor policy changes.

---

## DD-002: Stack — Next.js 15 + TypeScript + Tailwind + shadcn/ui

**Date:** 2026-04-25 · **Status:** Accepted

**Context.** Need a modern React stack with strong defaults. Considered Vite + React (smaller, more "right-sized" for a SPA) and Next.js 15 (more framework, but has a published best-practices guide we plan to follow).

**Decision.** Next.js 15 (App Router), TypeScript, Tailwind v4, shadcn/ui.

**Why.** The Dicklesworthstone agent-farm best-practices guide for Next.js 15 is the reference document for this project (see `docs/best-practices/NEXTJS15_BEST_PRACTICES.md`). Bias toward following published guidance over a more minimal stack we'd have to define ourselves. shadcn/ui gives us clean, accessible primitives without committing to a heavy component library.

**Consequences.** Slightly more framework than strictly necessary for a BYOK SPA. We will likely use `'use client'` throughout and may add `output: 'export'` if we ever want fully static deploys. Server actions / API routes are available if we need them later (e.g., for sharing).

---

## DD-003: Image gen models — latest OpenAI + latest Gemini, no others in MVP

**Date:** 2026-04-25 · **Status:** Accepted

**Context.** Many image gen providers exist. Picking which to support in MVP shapes the product surface.

**Decision.** Two models only: **OpenAI's `gpt-image-2`** and **Google's `Gemini 3.1 Pro Preview` image generation model**. Both are "latest and greatest" of their respective providers. No Stable Diffusion, no Midjourney, no others in MVP.

**Why.** These are the highest-quality available models that also support image input as references — a hard requirement for the round-2+ evolution mechanism (see DD-005). Two providers gives us cross-provider diversity without exploding the integration surface.

**Consequences.** When we add a third provider later, we'll need to revisit the per-round model toggle UI (which currently assumes 2 models). We need to verify exact API model strings during integration — model names may differ slightly from the provider IDs.

> **Open at integration time:** Confirm exact API model identifiers. The product names recorded here ("gpt-image-2", "Gemini 3.1 Pro Preview") need to be mapped to whatever string the SDK / REST API expects.

---

## DD-004: Storage — IndexedDB for history, localStorage for keys

**Date:** 2026-04-25 · **Status:** Accepted

**Context.** We need to persist (a) API keys and (b) iteration history (prompts, generated images as base64 / URLs, selections). Considered Supabase (free tier) for cross-device sync.

**Decision.** Keys in `localStorage` (small, sync-style API). History in IndexedDB. No backend.

**Why.** IndexedDB handles large image payloads well; `localStorage` does not. Supabase would add setup friction (project, keys, schema), would push us toward needing accounts, and the 1 GB free storage tier fills fast at 16 images per round.

**Consequences.** No cross-device sync — a session is bound to one browser/profile. If the user clears site data, history is gone. Acceptable for MVP; revisit if users ask for sync.

---

## DD-005: Round 2+ evolution — direct image references, no LLM rewriting

**Date:** 2026-04-25 · **Status:** Accepted

**Context.** When the user picks 1–4 favorites and we generate the next round, we need to translate "these images + this commentary" into N new image-gen calls. Three options considered:
  (a) LLM synthesizes 16 diverse new prompts from selections + commentary; each gen call is text-only.
  (b) Direct image references: each gen call gets original prompt + selected images as references + an evolve directive.
  (c) Hybrid: LLM writes diverse prompts, each gen call also receives selected images as references.

**Decision.** Option (b) — direct image references with the original prompt.

**Why.** Once the user has picked favorites, increased visual continuity (the "groove") is a feature, not a bug — the user is steering the convergence. We trust the natural variance of the image gen models to provide enough round-to-round diversity. Option (a) is more complex and introduces an LLM dependency we don't otherwise need. We can layer (c) in later if (b) proves too convergent.

**Consequences.** Round 2+ output diversity depends on the underlying model's variance with image references. If we observe overly tight convergence, escalate to hybrid (option c). The evolve directive needs prompt-engineering: keep it minimal in MVP, iterate based on observed behavior.

---

## DD-006: Round 1 — same prompt N times, no diversification

**Date:** 2026-04-25 · **Status:** Accepted

**Context.** For the very first round we have no selected images yet. We could (a) run the user's prompt verbatim N times trusting model variance, or (b) use an LLM to expand the prompt into N varied sub-prompts.

**Decision.** Option (a) — same prompt N times.

**Why.** Simpler; one fewer dependency; image gen models do produce different outputs from the same prompt today. If first-round diversity proves insufficient in practice, easy to layer in (b) without changing the rest of the architecture.

**Consequences.** First-round results may cluster. If observed, add an optional LLM-diversify-prompt step before round 1 generation.

---

## DD-007: Image counts — {4, 8, 16}, even split across enabled models

**Date:** 2026-04-25 · **Status:** Accepted

**Context.** How configurable should the per-round image count be? And how do we split when two models are enabled?

**Decision.** Three discrete options: **4, 8, 16**. When both models enabled, count is split evenly (e.g., 16 = 8 OpenAI + 8 Gemini). When one model enabled, all images come from that model.

**Why.** Free-form integers add UI complexity for no real value. {4, 8, 16} gives users a small/medium/large knob. Even split keeps cost predictable and the grid layout uniform.

**Consequences.** No 12, 6, etc. — fine. Users can't bias toward one model within a single round (they can only flip the model toggle entirely).

---

## DD-008: Selections — up to 4 per round, with optional commentary

**Date:** 2026-04-25 · **Status:** Accepted

**Context.** How many favorites can a user pick per round?

**Decision.** **1 minimum, 4 maximum** selections per round. Free-form text commentary is optional.

**Why.** 1 ensures forward progress (something must seed the next round). 4 caps the complexity of the next gen prompt — image gen models accept multiple references but degrade with too many. Commentary is optional because users sometimes can articulate "I like #3 and #7" but not why.

**Consequences.** Users with strong opinions cannot pick 5+. If this proves limiting in real use, raise the cap.

---

## DD-009: Streaming — results render as they complete; live cost display

**Date:** 2026-04-25 · **Status:** Accepted

**Context.** 16 parallel image gen calls take 10–30s each. We can either (a) wait for all to complete then render, or (b) render each as it arrives.

**Decision.** Stream — each completed call renders into its grid slot immediately. Per-call cost computed on completion; running total updates live.

**Why.** Better UX, no fundamental complexity cost.

**Consequences.** Grid layout must reserve slots up front so positions don't shift as images arrive. Need a per-slot loading skeleton state.

---

## DD-010: History — strictly linear, no branching or undo in MVP

**Date:** 2026-04-25 · **Status:** Accepted

**Context.** Users may want to go back to round 3, pick different favorites, and fork a new round 4.

**Decision.** Strictly linear. No undo, no branching, no re-pick. Once you advance past a round, that round's selections are committed.

**Why.** Branching introduces a tree data model, navigation UI, and "current branch" state that significantly complicates MVP. The linear flow matches the user's mental model of "I'm converging" and is fast to ship. User explicitly chose linear-only when asked.

**Consequences.** If users complain, add branching as a follow-up feature. The IndexedDB schema should leave room for branching (e.g., each round has a `parent_round_id`) so we can extend later without migration.

---

## DD-011: No structured-input UI for prompt parameters in MVP

**Date:** 2026-04-25 · **Status:** Accepted

**Context.** Aspect ratio, animation style, and similar parameters could each have dedicated UI (sliders, dropdowns with example previews). Considered and explicitly cut for MVP.

**Decision.** Single text prompt only. Users put aspect ratio, style, etc. directly into the prompt. No sliders, no dropdowns, no style pickers.

**Why.** Distracts from the core "evolution" mechanic. Building these well requires real polish (e.g., visual aspect-ratio slider with live frame preview, scrollable Ghibli-style example images for animation styles) — not worth it for v1.

**Consequences.** Less discoverability for novice users. Acceptable trade for MVP focus. Add post-MVP if it becomes a pain point.

---

## DD-012: Grid layout — two stacked sections grouped by model

**Date:** 2026-04-25 · **Status:** Accepted

**Context.** When both models are enabled, we have N OpenAI images and N Gemini images. Display options: (a) two stacked sections with section headers, (b) interleaved with per-image badges, (c) side-by-side columns.

**Decision.** Two stacked sections, each labeled with the model name.

**Why.** Cleanest visual signal of which model produced which result. Makes the per-round model toggle feel coherent ("hide the Gemini section for next round").

**Consequences.** When only one model is enabled, the second section is absent (no empty slots). Layout must handle 1-section and 2-section cases.

---

## DD-013: Best-practices guides as authoritative reference

**Date:** 2026-04-25 · **Status:** Accepted

**Context.** Three best-practices guides from Dicklesworthstone/claude_code_agent_farm have been pulled into `docs/best-practices/`: Next.js 15, GenAI/LLM ops, and LLM dev/testing.

**Decision.** When in doubt about a stack-level pattern (file structure, data fetching, error handling, deployment, API integration), defer to those guides.

**Why.** External, opinionated guidance beats reinventing conventions for a small project.

**Consequences.** If a guide recommends something we explicitly want to deviate from, log it as a new design decision here with the rationale.
