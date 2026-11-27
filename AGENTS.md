# AI Settings

Each agent's settings live in their own folder: `claude/` (Claude Code), `codex/` (Codex) and `agy/` (Antigravity). `deploy.sh` copies them to where each agent reads them; this file is not deployed.

- Changes go live only when I run `./deploy.sh`. Don't report that the live copy is out of date, and don't give me copy or deploy commands
- When you change a rule in `claude/CLAUDE.md`, make the same change in `codex/AGENTS.md` and `agy/AGENTS.md`, unless I say otherwise. Use each agent's own tool names, as the existing copies do, and leave out sections an agent can't use, such as Artifact
