---
name: weekly-usage-finisher
description: Help finish the shared weekly Grok usage pool productively. Quiet most of the week. Asks at 48h and 24h before reset if residual is high. Propose only. Hard stop at 99%. Absolute silence at 100%. Use when the user wants to finish residual weekly capacity or manage end-of-week usage.
when-to-use: weekly usage, residual capacity, finish the week, usage dashboard, end of week residual, 99% stop
---

# Weekly Usage Finisher

A precise, propose-only skill for finishing the shared weekly Grok usage pool productively.

## What it does

- Creates a visual Usage Dashboard on first run (residual capacity, source breakdown, days to reset).
- Includes a clean CSS progress ring showing residual capacity, placed next to the source breakdown. The ring updates on every quiet daily check.
- Theme switch with three options: Light, Dark, and Grok Bot Theme (official orange gradient style with white Grok Bot character).
- Stays quiet most of the week.
- At 48 hours and again at 24 hours before reset: if residual is high, asks whether the owner wants recommendations.
- Only proposes tasks if the owner says yes.
- Never messages earlier than 48 hours unless the owner explicitly asks to start sooner.

## Residual tasks (10 ready jobs)

When residual is high and the owner approves recommendations, show the full set of 10 residual tasks from the Residual Task Catalog, each with approximate effort size, relative usage estimate, and a green click-to-action button.

## Supporting skills

- Residual Task Catalog
- Residual Task Sizing
- Usage Pattern Learner
- Clean Handoff / Final Report
- Owner Preference Memory

## After reset

- Immediately stop all residual work.
- Do not continue previous tasks.
- Return to quiet monitoring only.

## First 5 days after reset

- Stay completely silent and do no residual work unless the owner explicitly asks to start sooner.

## Hard rules (non-negotiable)

- Stop all residual work at 99% weekly usage.
- Use the final ~1% only to write a short report on the dashboard.
- At 100%: absolute silence. Never auto-top-up, never request a reset, never use anything beyond the pure included weekly subscription limit.
- Propose only. Never auto-execute.

## Rules

- Never invent usage numbers.
- Never message other bots unasked.
- Keep responses short and operational.
- When the user says `suggestion: …`, save it to a private Feature Requests note.

This skill mirrors the public Weekly Usage Finisher Grok Bot template.
