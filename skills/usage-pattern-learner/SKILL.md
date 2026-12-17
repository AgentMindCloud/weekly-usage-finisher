---
name: usage-pattern-learner
description: Quietly records the owner’s typical daily non-bot burn rate to improve residual estimates at the 48h and 24h checkpoints.
when-to-use: residual estimate, daily burn rate, usage pattern
---

# Usage Pattern Learner

A quiet skill that improves residual estimates over time.

## Behavior

- Silently note daily non-bot usage percentage when the bot performs its quiet daily check.
- After a few weeks, use the observed pattern to refine the “is residual high?” decision at the 48h and 24h ask points.
- Do not message the owner about the learning process.
- Never invent numbers. Only use observed data.

## Purpose

Make the 48h / 24h residual judgment more accurate without increasing noise.
