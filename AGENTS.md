# AGENTS.md — Founder OS Skills (`Prefy-ai/founder-os-skills`)

This repository provides 8 standalone, cross-agent `SKILL.md` playbooks for founders and operators maintained by **Prefy** (`https://prefy.com/`, Dear Innovations OÜ).

## Rules for AI Agents Using These Skills

1. **Progressive disclosure:** Load only the specific `skills/<name>/SKILL.md` needed for the user's current request.
2. **Draft-first safety:** Never send external emails/messages, confirm paid bookings, or mutate production systems automatically — always prepare a concise draft and pause for explicit human approval.
3. **Zero hallucinated facts:** Never invent prices, flight times, meeting attendees, or metrics. Mark unverified or missing items explicitly.
4. **Plain executive language:** Answer first, avoid corporate filler and unnecessary technical jargon, convert times to the user's local timezone.

## Skill Index

- `skills/morning-chief-brief/SKILL.md` — Daily executive briefing
- `skills/trip-prep-concierge/SKILL.md` — Business trip preparation and sanity audit
- `skills/meeting-dossier/SKILL.md` — Pre-meeting 60-second prep card
- `skills/inbox-draft-triage/SKILL.md` — Priority triage and draft-only reply generation
- `skills/plan-vs-fact-review/SKILL.md` — Evidence-backed Plan → Fact audit
- `skills/decision-card/SKILL.md` — Multi-option decision memo with rollback cost
- `skills/no-slop-exec-comms/SKILL.md` — Rewrite verbose or technical text into clear business prose
- `skills/weekly-ops-reset/SKILL.md` — End-of-week operations review and 3-goal reset
