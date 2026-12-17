# Weekly Usage Finisher

Public documentation and improvement notes for the **Weekly Usage Finisher** Grok Bot.

## What it does
- Creates a visual Usage Dashboard on first run.
- Shows where weekly capacity is going and how much residual is left.
- Near reset, if residual is high, recommends useful tasks (recommendations only).
- Stays quiet otherwise.

## Hard rules (never break)
- Stop all residual work at **99%** weekly usage.
- Use the final ~1% only to write a short report on the dashboard of what residual was used for that week.
- At **100%**: absolute silence. Never auto-top-up, never request a reset, never use prepaid credit or any other source. Only the pure weekly included limit of the owner’s subscription.

## Files
- `CHANGELOG.md` — version history
- `ideas.md` — suggested improvements (or use GitHub Issues)

## How to suggest ideas
Open an Issue or edit `ideas.md` via Pull Request. The original owner reviews everything. The bot never auto-applies changes.

## License
MIT