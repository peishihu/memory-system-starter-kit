# Workspace reviews

Read the tracker in core.md. Run a review when overdue and within the current authorization. A reminder is not a completed review. If tooling is unavailable, do the permitted checks and record the missing checks.

Run reviews in cost tiers to save tokens: `[Tier 0]` deterministic local scripts first, `[Tier 1]` optional local or low-cost model for draft triage (`?`-marked proposals only), and `[Tier 2]` strong model only to inspect compact exceptions and apply approved edits.

## Weekly

1. `[Tier 0]` Run `os-health.sh` and `projects-dashboard.sh --check` to collect structural findings and stale-handoff candidates.
2. `[Tier 1 -> Tier 2]` Read handoffs for projects changed since the last weekly review. Update stale state using `project-wrapup.md` in record-maintenance mode.
3. `[Tier 0 -> Tier 1 -> Tier 2]` Review recorded corrections. If transcript access is approved, run `os-corrections-scan.py`, let Tier 1 pre-filter obvious noise if configured, and inspect each remaining candidate in source context. Save only confirmed corrections, decisions, or reusable strategies with scope and evidence.
4. `[Tier 1 -> Tier 2]` Triage `00_inbox/`: file clearly identified items and leave unresolved decisions with the exact question needed.
5. `[Tier 0]` Regenerate the dashboard (`projects-dashboard.sh`).
6. `[Tier 0 -> Tier 2]` Flag projects with no recorded work for 14 days. Do not treat inactivity as completion or archive permission.
7. `[Tier 2]` Assess and fix remaining `os-health.sh` findings within scope. Do not hide unresolved findings to obtain empty output.
8. `[Tier 2]` Record the Weekly date only after completing the review, or record which steps remain.

## Monthly

1. `[Tier 2]` Check ongoing standards against their current sources.
2. `[Tier 1 -> Tier 2]` Reconcile memory entries against current project sources and logs. Fix stale or incorrect facts, merge duplicates, and move project-only lessons into their project. Review records near 100 lines and preserve important evidence.
3. `[Tier 2]` Demote overly detailed items from preloaded top-level files (`AGENTS.md`, `core.md`) into routed notes or `decision-log.md` so preloaded context stays lean and cache-friendly.
4. `[Tier 0 -> Tier 2]` Check routes, client pointers, source-of-truth records, unused skills, and required templates.
5. `[Tier 2]` Review method changes and active rule trials for verified usefulness. After a major model upgrade or each quarter, retest core rules and high-use skills on real tasks; shorten or reverse rules that no longer add gain.
6. `[Tier 2]` Record the result and Monthly date after completion.

A correction promoted to an authoritative rule can become a pointer in the lesson log. Preserve required history and follow explicit privacy-removal instructions.
