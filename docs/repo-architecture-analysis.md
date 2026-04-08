# Feynman Repository Architecture Analysis

## Project Overview

Feynman is a research-first CLI agent built on Pi (`@mariozechner/pi-coding-agent`) and alphaXiv. It automates academic research workflows — literature review, peer review simulation, experiment replication — through multi-agent orchestration with strict evidence integrity guarantees.

## Technical Stack

- **Language:** TypeScript (ES2022, NodeNext modules, strict mode)
- **Runtime:** Node.js 20.19+
- **Agent Framework:** Pi coding agent v0.64.0
- **LLM Support:** 20+ providers (Anthropic, OpenAI, Google, OpenRouter, xAI, Groq, Mistral, Amazon Bedrock, Azure, etc.)
- **Academic Integration:** alphaXiv (`@companion-ai/alpha-hub`)
- **Schema Validation:** TypeBox (`@sinclair/typebox`)
- **Documentation Site:** Astro 5.18 + React + Tailwind CSS

## Architecture Highlights

### 1. Hierarchical Multi-Agent System

Four specialized subagents with strict responsibility boundaries:

| Agent | Role | Key Constraint |
|---|---|---|
| Researcher | Evidence gathering | "URL or it didn't happen" — no fabricated sources |
| Writer | Structured drafting | "Do NOT add inline citations" — Verifier's job |
| Verifier | Citation anchoring & URL verification | "Do not change the intended structure" — Writer's work |
| Reviewer | Adversarial audit | "Keep looking after the first major problem" |

Each agent's prompt defines explicit **prohibitions** alongside responsibilities, preventing overlap and ensuring pipeline idempotency.

### 2. File-Based Agent Communication

Intermediate artifacts are written to disk, not passed through context windows:

```
researcher → <slug>-research-web.md → (lead reads) → writer → <slug>-draft.md → verifier → <slug>-brief.md → reviewer → <slug>-verification.md
```

This preserves context budget and makes handoffs auditable.

### 3. Hash-Based Asset Synchronization (`src/bootstrap/sync.ts`)

SHA-256 delta sync that respects user customizations:
- New bundled file → copy
- Updated bundled file, user unchanged → update
- Updated bundled file, user also changed → **skip** (user wins)
- Removed from bundle, user unchanged → delete

### 4. Source-Level Dependency Patching

Patches Pi framework at build time (`scripts/lib/pi-*-patch.mjs`) without forking. Surgical modifications to specific code paths (e.g., agent directory resolution, Windows file:// URL handling).

### 5. Research Model Auto-Selection (`src/model/catalog.ts`)

Ranked preference list (`RESEARCH_MODEL_PREFERENCES`) automatically selects the best authenticated model for research workloads, with graceful fallback across providers.

### 6. Externalized Working Memory

Plan artifacts (`outputs/.plans/<slug>.md`) serve as durable external memory with Task Ledger and Verification Log tables. Backed up to `memory_remember` for double insurance against context truncation.

## Key Design Principles

1. **"Evidence over fluency"** — every factual claim must have a checkable URL
2. **Institutionalized verification** — "verified" requires recording what was checked and how
3. **Scale decision heuristics** — explicit rules for when to use subagents vs. direct execution
4. **CHANGELOG as lab notebook** — chronological record of attempts, failures, and verification results
5. **Provenance sidecars** — `.provenance.md` files record source accounting alongside final outputs

## Transferable Patterns

- **Agent prohibition lists** for clean responsibility separation in multi-agent systems
- **File-system as shared memory** for LLM context management
- **Hash-based asset sync** for CLI tool template distribution
- **Verification as auditable process**, not just a label
- **Vendor patching over forking** for dependency customization
- **Preference-ranked model selection** for multi-provider LLM applications
- **Plan-as-external-memory** for long-running AI workflows
