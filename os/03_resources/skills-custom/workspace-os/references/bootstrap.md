# First setup and interview

Use this guide after copying the blank workspace into a new folder. Do not change global client settings by default.

## Before the interview: optional memory import

Ask the owner one quick question first:
- "Do you want to bring in preferences or project context from ChatGPT, Claude, or Gemini first?"

If yes, point them to `03_resources/templates/memory-import-prompt.md`. When they paste the exported Markdown or drop it in `00_inbox/`, treat every imported line as unverified draft evidence. Summarize what it covers, confirm unclear or conflicting items, and skip any Day-1 question already answered with confidence.

## Day-one questions (ask one at a time)

Keep the tone plain and practical. Give a brief example for each question so non-technical users do not have to guess the format. Skip any question already answered.

1. **Your role and how you want me to explain things:** What do you do, and do you prefer brief bullet answers or deeper explanations? (Example: "Product designer; keep technical steps short and tell me what I need to decide.")
2. **Language and writing style:** Which language should we chat in, and what tone should finished writing use? (Example: "Chat in Chinese, write docs in plain English, no hype or em dashes.")
3. **What I can do on my own vs. ask first:** Are you okay with me organizing files, updating project notes, and running read-only checks automatically, while always asking before deleting files, publishing, or overwriting finished work?
4. **Which AI tools you plan to use here:** Which file-capable tools will open this folder (for example Claude Code, Codex, Cursor, Gemini CLI, or a local model)?
5. **Your first 1 to 3 active projects:** What are you working on right now? For each project, give a one-line goal and the next concrete step.
6. **Any personal guardrails or privacy boundaries:** Should work and personal files stay separate? Are there sensitive topics or folders I should never send to external tools?
7. **Optional — where secrets or tool configs live:** If you use API keys or external tools, just tell me where they live (for example `~/.env` or 1Password) so I never store values in this folder. Skip if not applicable.

## Save the answers and run the 30-second resume test

1. Update `90_memory/core.md` with confirmed answers only. Replace answered placeholders, keep unknown fields marked for confirmation, and set `Init` to today's date (`YYYY-MM-DD`).
2. For each active project, create `README.md`, `handoff.md`, and `log.md` under `01_projects/<project-slug>/` from the templates in `03_resources/templates/`. Fill in real goal and next action. Keep `Current owner` as `none` until a session claims it.
3. Run `bash 03_resources/scripts/projects-dashboard.sh` and `bash 03_resources/scripts/os-health.sh` if a shell is available. Inspect findings and note any unsupported command as a limitation. Do not read local client transcripts during setup without explicit permission.
4. **Verify continuity (30-second test):** Tell the owner to open a brand-new chat in this workspace and paste: `"Read AGENTS.md. What is my active project and next step?"` Confirm the new session reads the saved handoff accurately. A passing script check alone does not prove the client loads `AGENTS.md`.
5. **Do not overload Day 1:** Tell the owner that for Week 1 they only need two habits — name the project when starting, and ask to save state when stopping. Weekly reviews, low-token tiers, and rule evolution wait until Week 2+ when real notes exist.

## Optional setup (only when asked)

If the owner requests Git, initialize it inside this workspace and set repository-local identity before committing. Do not configure a remote automatically. Installing a client-level skill or global pointer is separate from workspace-local setup and must preserve existing configuration.

For an existing workspace, compare and merge missing methods. Do not copy a blank `core.md` over saved memory. If confidentiality requires a separate workspace, create an independent one and transfer only approved method files.
