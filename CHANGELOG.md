# Changelog

## v1.9 — 2026-12-18
- Added a clean CSS progress ring for residual capacity on the Usage Dashboard.
- The ring sits next to the source breakdown and updates on every quiet daily check.
- Keeps the visualization fully inside Grok Bot Pages with no external dependencies.

## v1.8 — 2026-12-18
- Improved residual ideas section UI:
  - Moved the brainstorm text lower and made it significantly larger and more visible.
  - Made effort size labels bigger and clearer.
  - Added relative usage estimates next to effort labels.
  - Added Premium / Super / Ultra subscription tier buttons that update the relative estimates on all 10 task cards.
- Updated Residual Task Catalog skill and system prompt with the new display rules and tier logic.

## v1.7 — 2026-12-18
- Restored the original 5 residual tasks and combined them with the 4 newer ones plus one additional for a total of 10 ready clickable residual jobs.
- Each residual task now shows approximate effort size.
- Added five supporting skills:
  - Residual Task Catalog
  - Residual Task Sizing
  - Usage Pattern Learner
  - Clean Handoff / Final Report
  - Owner Preference Memory
- Updated system prompt and main skill to use the full catalog and supporting skills.

## v1.6 — 2026-12-18
- Added four default residual capacity ideas to the dashboard, each with a green click-to-action button:
  - Weekly research digest from recent chats
  - Draft unfinished project outlines
  - Organize notes into action lists
  - Generate a short set of social drafts
- Added third theme option: Grok Bot Theme (soft orange gradient matching the official Grok Bot visual language, white circular character accent).
- Theme switch is now Light / Dark / Grok Bot Theme.

## v1.5 — 2026-12-17
- Updated activation timing: asks at 48h and 24h before reset if residual is high.
- After reset: all residual work stops immediately. Returns to quiet monitoring only.
- First 5 days after reset: completely silent unless the owner explicitly asks to start sooner.
- Never messages earlier than 48h unless asked.

## v1.4 — 2026-12-17
- Added visual banner to README.md (WEEKLY USAGE FINISHER BOT).

## v1.3 — 2026-12-17
- Added professional system prompt (PROMPT.md).
- Bot instructed with the refined prompt.
- Suggestion collection via "suggestion: ..." confirmed.

## v1.2 — 2026-12-17
- Added suggestion collection: users can message "suggestion: ..." and it is saved to a private Feature Requests note.

## v1.1 — 2026-12-17
- Fixed light mode to be a true bright theme with high contrast.
- Added refined beautiful accents (teal, soft cyan, better residual highlight) in both modes.
- Confirmed light/dark toggle works correctly.
- Dashboard polish: calm backgrounds, distinctive fonts, minimum 4 residual ideas with green buttons.
- Hard stop at 99% and last-1% report-only behavior locked in.
- Absolute stop at 100% — never auto-top-up or beyond weekly included limit.

## v1.0 — 2026-12-17
- Initial public release of Weekly Usage Finisher.
- Visual Usage Dashboard on first run.
- Propose-only recommendations.
- Hard stop at 99%. Final 1% used only for end-of-week report.
