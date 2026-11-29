# Memory System Starter Kit

Keep your working preferences, project state, and decisions in local Markdown files. Any file-capable AI agent (Claude Code, Codex, Cursor, Gemini CLI, local models) can read the same workspace so you do not start from scratch when you open a new chat or switch tools.

The kit supplies a method and blank templates. It does not provide automatic cloud memory or background execution. Records work when you save them and verify that your client loads `AGENTS.md`.

## Quick start (5 minutes)

Requirements: a file-capable AI agent. Python 3.9+ and Bash are used for optional local checks (verified on macOS; Linux and Windows remain unverified). Git is optional.

### Path A: No terminal (recommended for first-time setup)

1. Unzip the downloaded package.
2. Open the unpacked folder in your file-capable AI agent (Claude Code, Codex, Cursor, etc.) and paste:

> Read BOOTSTRAP.md. Copy the blank `os/` template into a new folder at `~/Documents/my-ai-workspace` (do not overwrite if it already exists, and do not change my global client settings). Then open that new workspace, read `AGENTS.md` and `03_resources/skills-custom/workspace-os/references/bootstrap.md`, and walk me through Day-1 setup one question at a time.

### Path B: Terminal copy first

Run this command from the unpacked package directory (replace the destination path if you prefer another location):

```sh
python3 scripts/setup_workspace.py --destination ~/Documents/my-ai-workspace
```

Then open `~/Documents/my-ai-workspace` in your file-capable agent and paste:

> Read AGENTS.md. This is a new workspace. Read `03_resources/skills-custom/workspace-os/references/bootstrap.md` and walk me through Day-1 setup one question at a time. Save only my confirmed answers, create my first project record, and run the available local checks.

### Optional: Bring memory from ChatGPT, Claude, or Gemini

If you already have months of preferences or project context in another AI chatbot, open [`os/03_resources/templates/memory-import-prompt.md`](os/03_resources/templates/memory-import-prompt.md), paste that prompt into your old AI tool, and drop the returned Markdown into `00_inbox/` before or during Day-1 setup. Your workspace agent will review it with you as draft evidence instead of asking you to retype everything.

## How to ramp up (Day 1 -> Week 1 -> Week 2+)

Do not try to learn the whole maintenance system on Day 1:

- **Day 1 (5 min):** Copy the workspace, optionally import old AI memory, answer the short setup interview, and test resuming your first project in a fresh chat.
- **Week 1 (2 daily habits):** Start a chat by naming your project (so the agent reads its `handoff.md`), and say "save current state" when you stop. State corrections or useful decisions as they come up.
- **Week 2+ (self-maintaining upkeep):** Once you have real notes, ask for your first weekly review. Local scripts handle structural checks at zero token cost (`Tier 0`), an optional local or low-cost model can draft cleanup proposals (`Tier 1`), and a strong model only inspects the short exception list (`Tier 2`).

Read [BOOTSTRAP.md](BOOTSTRAP.md) for setup details and [GUIDE.md](GUIDE.md) for the full method.

## What is included

`os/` contains the workspace rules (`AGENTS.md`), blank memory records, templates (including the AI memory import prompt), local health/dashboard scripts, and the `workspace-os` method skill. `scripts/` contains the safe folder copy helper. `global-pointers/` contains optional client pointer examples.

## Privacy and limits

Do not put passwords, API keys, or secrets in the workspace. Review actual content before any backup, sync, or sharing. A blank template does not make later project files safe to publish. Follow your device, organization, and AI-tool policy.

A client must have file access and load `AGENTS.md`. Platform memory, credentials, plugins, and machine settings do not transfer automatically. The correction scanner reads local Claude Code transcripts only and requires permission.

## Maintainer and license

Maintained by Pei Shi Hu. Released under the [MIT License](LICENSE). See [CHANGELOG.md](CHANGELOG.md) for changes. This package does not configure a public repository or upload user content.
