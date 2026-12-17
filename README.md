# Weekly Usage Finisher

![Weekly Usage Finisher](banner.png)

Public documentation and ideas for the **Weekly Usage Finisher** Grok Bot.

## What it does
- Creates a visual Usage Dashboard on first run (with working Light / Dark / Grok Bot Theme toggle).
- Shows where your shared weekly Grok pool is going and how much residual is empty.
- Includes a clean CSS progress ring for residual capacity, placed next to the source breakdown. The ring updates on every quiet daily check.
- Light mode is a true bright theme; dark mode is premium navy/teal; Grok Bot Theme uses the official soft orange gradient with white Grok Bot character accent.
- Stays quiet most of the week.
- At 48 hours and again at 24 hours before reset: if residual is high, it asks whether you want recommendations this week.
- Only proposes tasks if you say yes.
- Near the end of the week (1–2 days before reset), if residual is high and you approve, it recommends residual work from a catalog of 10 ready jobs, each with approximate effort size, a relative usage estimate, and a green “Add this task for the usage finisher” button that works as click-to-action.
- Subscription tier buttons (Premium, Super, Ultra) update the relative usage estimates on the dashboard.
- Recommendations only. You stay in control.

## Residual ideas included by default (10)
1. Coding or repo work on an active project (Medium)
2. A deep research pass (Medium-Large)
3. A fleet or skill audit (Small-Medium)
4. Content drafts (Small)
5. Database or data cleanup (Medium)
6. Weekly research digest from recent chats (Small-Medium)
7. Draft unfinished project outlines (Small)
8. Organize notes into action lists (Small)
9. Generate a short set of social drafts (Small)
10. Review and polish recent work (Small-Medium)

## Timing rules
- Never messages earlier than 48 hours before reset unless you explicitly ask it to start sooner.
- At reset: all residual work stops immediately. It does not continue previous tasks.
- First 5 days after reset: completely silent and does no residual work unless you ask it to start sooner.

## Hard rules (non-negotiable)
- **Stops all work at 99%** weekly usage.
- Uses the final ~1% **only** to write a short report on the dashboard about what residual was used for that week.
- At 100%: absolute silence. Never auto-top-up, never request a reset, never use prepaid credit or any source beyond the pure included weekly subscription limit.

## Dashboard notes
- Calm premium background in all three themes.
- Distinctive readable fonts.
- Residual capacity highlighted with a clean CSS progress ring next to the source breakdown.
- Source breakdown and days-to-reset.
- Light mode: bright off-white cards, high contrast.
- Dark mode: navy/teal with refined accents.
- Grok Bot Theme: soft orange gradient matching the official Grok Bot visual, white circular character accent, premium minimal look.
- Effort labels are larger and clearer, with relative usage estimates that update via Premium / Super / Ultra buttons.
- Brainstorm prompt text is lower and significantly larger.

## Supporting skills
- Residual Task Catalog
- Residual Task Sizing
- Usage Pattern Learner
- Clean Handoff / Final Report
- Owner Preference Memory

## Suggest a feature
Want a feature? Just message Weekly Usage Finisher and say:

`suggestion: your idea here`

The bot saves it to a private “Feature Requests” note for the owner. You can also open a GitHub Issue or edit `ideas.md`.

The owner always decides. The bot never auto-modifies its own core rules or the 99%/100% hard stop.

## System Prompt
See [PROMPT.md](PROMPT.md) for the professional system prompt used by the bot.

## License
MIT — see LICENSE.
