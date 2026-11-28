# Maintain the workspace

Use scripts for observable structure. Use reviews for meaning, relevance, and truth. A script cannot verify every working rule.

## Local checks

Run projects-dashboard.sh after project-state changes. Run os-health.sh during reviews. It reports root structure, pointer size, inbox age, memory size, naming, project records, routing, and optional Git information.

Read every reported finding. Empty structural sections mean no configured structural issue was reported. They do not prove complete or correct memory. Do not change unrelated content solely to make output empty.

The weekly reminder reads saved dates and prints when review is overdue. It does not execute a review or run when no process invokes it. The optional Claude Code hook is specific to that client.

The correction scanner reads local Claude Code transcripts only. Obtain permission before accessing them. Treat each printed candidate as unverified evidence. It does not cover every client or infer confirmed preferences automatically.

## Reviews and changes

Use the weekly/monthly checklist. Record dates only after the review work is performed. Keep project handoffs current even when a full review is deferred.

When a durable rule changes, record the approved scope and reason. Preserve prior preference text at the same privacy level when required. Update affected pointers, templates, and an applicable script or review step. Treat an unverified rule change as a trial with a falsifiable success check; revisit it on later real tasks, then keep, revise, or revert it.

Parallel sessions must not edit the same shared 90_memory/ file concurrently. Stage updates in the active project record or 00_inbox/, then merge them in one session.

## Rule and skill evolution

A rule or skill is useful only if an agent performs real tasks better with it than without it. Clean prose alone does not prove gain. Label every evaluation claim with its evidence level; never report a lower level as a higher one:

| Level | Method | What it supports |
|---|---|---|
| E0 Lint | Script reads files | Structure, links, size caps, broken routes |
| E1 Read review | Independent reviewer reads the text | Likely faults and what to fix first |
| E2 Run | Before/after comparison on 2 to 4 real past tasks | Whether the change helps; keep or revert |
| E3 Live | Real workflow execution in the target environment | Ready to rely on |

Keep or revert a structural rule change or slimming pass only at E2 or higher. If a key check regresses or gain is unproven, revert to the prior state.

Follow rule hygiene as models improve:
- Name the specific failure each rule prevents. A rule with no failure behind it is a candidate to cut.
- Prefer one clear principle over a rigid list of cases. Keep hard rules for safety, privacy, permissions, and owner decisions.
- Move historical rationale out of preloaded files into 90_memory/decision-log.md.
- After a major model upgrade or each quarter, rerun saved real-task checks on core rules and high-use skills. Shorten or cut rules that no longer add measurable gain.

Keep the method skill's master in this workspace. If an installed client copy is used, compare it before replacing either version. Do not assume a newer file timestamp identifies the correct source.

Version control is optional. A local commit is not publication approval. Review the selected files before creating a backup or remote. Keep secrets and excluded records out of the selected payload.
