# Documentation audit — December 2026

Audit date: 2026-12-12. Compared all Markdown files with the code and git history. Only Markdown files were changed. The tests were not run.

## Mismatches found and fixed

1. README had no link to the live game.
2. README clone command and folder names used the wrong case (`dungeon-clicker-9000`).
3. README gave the copyright year as 2025 only; work continued in 2026.
4. README had no test or release instructions, and the structure omitted `privacy.html`, `manifest.json`, `tests/` and `scripts/`.
5. CHANGELOG had 1.4.0 listed above 1.9.0, and lacked the 2026-07-31 deploy fix and the 2026-08-14 icon asset.
6. CLAUDE.md said BACKLOG.md holds shipped and pending items with checkboxes; it holds open items only.
7. BACKLOG kept a report already closed as not a bug, duplicated the Gear Loadouts deferral from ROADMAP, and described the Play launch as days away.
8. ITEMIZATION_REDESIGN.md counted 3 equipment sets; there are 4.
9. INVENTORY_REDESIGN.md pointed to a ROADMAP entry that no longer exists.
10. New_ideas_template.md told the reader to look in `index.html` for game logic that now lives in `js/`.

## Noticed outside Markdown, not changed

- `js/version.js` shows 1.9.2 while `package.json` and the latest tag are 1.9.3.
- `LICENSE` says Copyright 2025.

## Unverified

- The itch.io page address (not found in the repository).
- Google Play testing status after 2026-08-01.
