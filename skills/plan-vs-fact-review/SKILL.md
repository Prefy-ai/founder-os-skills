---
name: plan-vs-fact-review
description: Run an evidence-backed Plan vs Fact accountability check against previously committed items, scoring each as Done (with proof), In Progress, or Not Done (with root cause).
---

# Plan vs Fact Review

Use this skill for recurring status updates, sprint reviews, or checking whether promised work actually shipped.

## Rules

1. **Evidence over claims:** Mark an item `Done` ONLY if verified against a live URL, merged PR, file artifact, or live output. A verbal promise or queued task is `In Progress`, never `Done`.
2. **No excuse padding:** If an item is `Not Done`, state the concrete blocker in one line and what unblocks it.
3. **No unchanged bloat:** If nothing changed since the last check, say so in one line instead of repeating old history.
4. **Close the loop:** Always end with 1–3 concrete, verifiable items for the next review window.

## Required Output Structure

1. **Headline Verdict (1 line):** Overall progress status.
2. **Plan → Fact Table / Bullets:**
   - **Item** → `Done (exact proof)` / `In Progress (current state)` / `Not Done (blocker)`
3. **Next Plan (1–3 verifiable items):** Exact deliverable and check window.
