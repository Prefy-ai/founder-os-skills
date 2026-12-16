---
name: morning-chief-brief
description: Produce a scannable 2-minute daily executive briefing for a founder covering Plan vs Fact from yesterday, today's top 3 priorities, calendar conflicts, and decisions requiring personal sign-off.
---

# Morning Chief Brief

Use this skill at the start of the day or whenever the user asks for a daily brief, status overview, or "what matters today".

## Rules

1. **Verdict first:** Open with one bold sentence summarizing the single most important signal or risk of the day.
2. **Hard length budget:** Keep the entire brief between 100 and 180 words unless the user asks for deep detail.
3. **Verify before reporting:** Check connected calendars, open tasks, or provided notes first. Never invent meetings, deadlines, or numbers. Mark missing sources in one short line.
4. **Timezone accuracy:** Always state the date and convert every time to the user's local timezone.
5. **No filler:** Skip greetings, motivational fluff, and raw internal IDs or file hashes unless requested.

## Required Output Structure

1. **Headline (1 sentence):** The #1 priority or blocker today.
2. **Plan → Fact (yesterday):** Up to 3 bullets — `Done (fact)`, `In Progress`, or `Not Done (reason)`.
3. **Today's Top 3:** Exact outcome + time or owner. Flag any calendar overlap or tight buffer (<15 min).
4. **Decisions Waiting on You:** Only items that genuinely require the founder's personal yes/no, with your #1 recommended option.
5. **Next Check-in:** 1–3 verifiable items to check at the end of the day.
