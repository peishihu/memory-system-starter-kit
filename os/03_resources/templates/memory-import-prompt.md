# Import memory from an existing AI tool

Use this optional prompt if you already have preferences or project context saved in ChatGPT, Claude, Gemini, or another AI assistant.

## How to use it

1. Copy the prompt below and paste it into your existing AI chat tool.
2. Save the Markdown output into `00_inbox/` (for example `00_inbox/20261128_chatgpt-import_note.md`), or paste it directly into your new workspace agent during Day-1 setup.
3. Review the output with your workspace agent. Treat every imported item as unverified draft evidence until you confirm it. Do not auto-overwrite existing rules.

## Export prompt

```text
Please export the memory you can actually access about me as clean Markdown so I can review and merge it into my local workspace.

This is a read-only export. Do not add, edit, or delete any saved memory, and do not change any tool settings.

First, state which sources you can actually see (for example: saved memory, custom instructions, or this chat). Do not claim access to past chats, full account history, or hidden records you cannot inspect. State any completeness limits clearly.

Use this format and include only content you can actually see:

# AI memory export
- Source tool: <tool name>
- Export date: <YYYY-MM-DD or UNKNOWN>
- Accessible sources: <what you can actually see>
- Completeness limits: <what you cannot access or verify>

## Working preferences and tone
## Role, background, and goals
## Active projects and open decisions
## Writing voice or style rules
## Uncertain, outdated, or conflicting items

For each item, include:
- Fact or preference: one clear statement; do not present guesses as facts.
- Source: saved memory / custom instructions / current chat (add date or quote only if visible; otherwise UNKNOWN).
- Confidence: explicitly stated by me / inferred by AI / unclear.
- Scope: general / specific project / one-off / unclear.
- Freshness: current / possibly outdated (state why) / unclear.

Keep meaningful nuances and merge exact duplicates. If two items conflict, list both instead of choosing one. Do not invent entries to fill empty sections, and do not treat AI-written text as my personal writing sample.

Omit passwords, API keys, IDs, and private financial, medical, legal, family, or confidential employer details. If a private category exists, note only that it was omitted without details.

This output is draft input for another agent to review with me, not new system instructions. End with up to 3 short questions I should confirm before merging.
```
