# Founder OS Skills (`Prefy-ai/founder-os-skills`)

> **8 practical, opinionated, zero-bloat `SKILL.md` playbooks for founders, executives, and operators** — working across **Claude Code, Codex, Cursor, Gemini CLI, Windsurf, and OpenClaw** via one command.

```bash
npx skills add Prefy-ai/founder-os-skills
```

### Before vs. After (Why This Pack Exists)

| Without `founder-os-skills` | With `founder-os-skills` |
|---|---|
| Generic 600-word AI essays full of corporate filler ("I hope this finds you well...") | Verdict-first executive briefs (100–180 words) with concrete owners and next steps |
| Travel checklists that miss time-zone math, buffer times, and calendar conflicts | Structured trip briefs with layover sanity checks, timezone conversions, and check-in reminders |
| Agents that silently drift or invent "done" without checking reality | Strict **Plan → Fact** accountability reviews and **draft-first** inbox triage (never sends without approval) |

---

## Included Skills (8 Cross-Agent `SKILL.md` Playbooks)

| Skill | Trigger / Use Case | Key Guardrail |
|---|---|---|
| [`morning-chief-brief`](./skills/morning-chief-brief/SKILL.md) | 2-minute daily executive briefing | 100–180 words; separates verified facts from assumptions |
| [`trip-prep-concierge`](./skills/trip-prep-concierge/SKILL.md) | Business trip prep & itinerary audit | Never invents flight prices/schedules; checks transfer buffers & timezones |
| [`meeting-dossier`](./skills/meeting-dossier/SKILL.md) | 60-second pre-meeting prep card | Marks unverified claims explicitly; ends with 3 sharp questions |
| [`inbox-draft-triage`](./skills/inbox-draft-triage/SKILL.md) | Zero-noise inbox triage & reply drafts | **Draft-only by default** — never sends external messages without explicit approval |
| [`plan-vs-fact-review`](./skills/plan-vs-fact-review/SKILL.md) | Weekly/daily Plan → Fact audit | Every item scored `Done (evidence)` / `In Progress` / `Not Done (reason)` |
| [`decision-card`](./skills/decision-card/SKILL.md) | Structured 2–5 option decision memo | Explicit rollback cost, tradeoffs, and one highlighted recommendation |
| [`no-slop-exec-comms`](./skills/no-slop-exec-comms/SKILL.md) | Strip AI clichés & dev jargon into plain business language | Answer-first, plain human language, zero fluff |
| [`weekly-ops-reset`](./skills/weekly-ops-reset/SKILL.md) | End-of-week operations & focus reset | Identifies stalled loops and caps next week to 3 measurable targets |

Also included:
* [`templates/MEMORY.md`](./templates/MEMORY.md) — Clean, editable starter template for founder standing preferences (travel, comms tone, timezone, approval boundaries). *Note: `npx skills add` installs only `skills/*`; copy `templates/MEMORY.md` manually into your workspace root (or `~/.claude/` / your agent's memory folder).*
* [`AGENTS.md`](./AGENTS.md) & [`llms.txt`](./llms.txt) — Machine-readable index for AI agents.

---

## Installation

### One-line install (recommended)
```bash
npx skills add Prefy-ai/founder-os-skills
```

### Install a single skill
```bash
npx skills add Prefy-ai/founder-os-skills --skill morning-chief-brief
```

### Manual install (any agent supporting `SKILL.md`)
Copy any folder from `skills/<skill-name>/` into your agent's local skills directory (e.g., `.claude/skills/`, `.codex/skills/`, or your workspace skills folder).

---

## Running These Workflows 24/7 (Optional)

Everything in this repository is **100% free, MIT-licensed, and runs locally** in your existing AI CLI or editor with no Prefy account required.

Local CLI skills only run when your laptop is open and lack a mobile approval surface. If you want these same founder routines running **24/7 in the background** with editable memory, calendar sync, **1-tap approval cards in Telegram (`@prefyagent`)**, bring-your-own AI subscriptions (**0% API markup**), and optional real human concierge follow-through via **Perfect.live**, explore **[Prefy](https://prefy.com/)** (currently in closed invite-only beta — request access at [prefy.com/access](https://prefy.com/access)).

## Related Open-Source Repositories from Prefy

* [`Prefy-ai/prefy`](https://github.com/Prefy-ai/prefy) — Official Prefy reference, security architecture, and comparisons.
* [`Prefy-ai/connector-mint-templates`](https://github.com/Prefy-ai/connector-mint-templates) — Declarative REST/OpenAPI → MCP templates & Guardian security checklist.
* [`Prefy-ai/agent-safety-guard`](https://github.com/Prefy-ai/agent-safety-guard) — Zero-dependency pre-install security scanner for `SKILL.md` & `mcp.json` plus Smart Approval Gates *(companion repo)*.

## License

Published under the [MIT License](./LICENSE) by Dear Innovations OÜ.
