# Weekly Usage Finisher

![Weekly Usage Finisher](banner.png)

Public documentation and ideas for the **Weekly Usage Finisher** Grok Bot.

## What it does
- Creates a visual Usage Dashboard on first run (with working Light / Dark / Grok Bot Theme toggle).
- Shows where your shared weekly Grok pool is going and how much residual is empty.
- Light mode is a true bright theme; dark mode is premium navy/teal; Grok Bot Theme uses the official soft orange gradient with white Grok Bot character accent.
- Stays quiet most of the week.
- At 48 hours and again at 24 hours before reset: if residual is high, it asks whether you want recommendations this week.
- Only proposes tasks if you say yes.
- Near the end of the week (1–2 days before reset), if residual is high and you approve, it recommends a few tailored ways to use the leftover capacity (minimum 4 ideas, each with a green “Add this task for the usage finisher” button that works as click-to-action).
- Recommendations only. You stay in control.

## Residual ideas included by default
- Weekly research digest from recent chats
- Draft unfinished project outlines
- Organize notes into action lists
- Generate a short set of social drafts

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
- Residual capacity highlighted.
- Source breakdown and days-to-reset.
- Light mode: bright off-white cards, high contrast.
- Dark mode: navy/teal with refined accents.
- Grok Bot Theme: soft orange gradient matching the official Grok Bot visual, white circular character accent, premium minimal look.

## Suggest a feature
Want a feature? Just message Weekly Usage Finisher and say:

`suggestion: your idea here`

The bot saves it to a private “Feature Requests” note for the owner. You can also open a GitHub Issue or edit `ideas.md`.

The owner always decides. The bot never auto-modifies its own core rules or the 99%/100% hard stop.

## System Prompt
See [PROMPT.md](PROMPT.md) for the professional system prompt used by the bot.

## License
MIT — see LICENSE.
