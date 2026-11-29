# Changes

## 1.3.0 (2026-11-28)

Optimized Day-1 onboarding for non-technical teammates. Added a ready-to-paste AI memory import prompt (`os/03_resources/templates/memory-import-prompt.md`) to pull existing context from ChatGPT, Claude, or Gemini as draft evidence for review. Made no-terminal setup the first Quick Start path in `README.md` and `BOOTSTRAP.md`, rewrote the Day-1 interview in plain English with concrete examples, added a 30-second fresh-chat resume check, and staged adoption into Day 1 -> Week 1 -> Week 2+ before self-maintenance begins.

## 1.2.0 (2026-11-28)

Added three-tier low-token maintenance (Tier 0 deterministic scripts, Tier 1 local or low-cost model draft triage with 3-to-5-sample smoke checks, Tier 2 strong model exception review and decisions) across `README.md`, `GUIDE.md`, `maintain.md`, and `os-reviews.md`. Added practical token hygiene rules covering preloaded fixed-tax limits, skill description pruning, one-jump routing, and prompt-cache stability.

## 1.1.0 (2026-11-28)

Added evidence-based rule and skill evolution (E0-E3 levels, before/after testing on real tasks, trial-to-verify loop, and rule hygiene after model upgrades). Aligned memory guidance with four-layer retrieval: keep preloaded context short, verify summaries against underlying sources, allow reusable strategies and boundaries alongside corrections without inferring preferences, reconcile and demote detail during monthly reviews, and avoid concurrent edits to shared 90_memory/ files.

## 1.0.0 (2026-11-12)

Rewrote setup and method documentation in controlled technical English. Added a workspace-local setup path, preserved existing configuration, clarified saved-memory limits, and standardized handoffs to 60 lines. MIT selected by the author.
