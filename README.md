# Macro Tracker

Personal meal, macro & habits tracker (single-file HTML app). Originally built as a Claude
desktop artifact; moved here to be developed as a standalone project.

## Layout

- `index.html` — current working source (from the Jun 30, 2026 "Nutrition tracking UI design"
  session; includes the Today-tab macro-bar hover breakdown).
- `data/` (gitignored) — old local snapshot. The live data now lives in the private repo
  [`shiverrin/macro-tracker-data`](https://github.com/shiverrin/macro-tracker-data).
- `archive/` — the registered artifact (v12, Jun 26) plus its 12 prior versions.

## Features

- Food logging: saved-food library with quantity steppers, manual entry, chat-sourced lookups
- Tracks calories, carbs, fat, protein, fiber, sugar against daily goals
- Weight log with trend charts
- Habits tab with streaks and any-day check-off
- GitHub sync: reads/writes `macro-tracker-data.json` in a private repo via the Contents API,
  so desktop and phone share one copy (Settings → GitHub sync; needs a fine-grained token with
  Contents: Read and write on the data repo). localStorage stays the offline cache.
- File download/restore and copy/paste backup

## Status / next up

- Live at https://shiverrin.github.io/macro-tracker/ (GitHub Pages from `main`).
- Bump `CACHE` in `sw.js` whenever shipping changes so installed apps refresh.
- Possible later: per-entry merge when two devices edit while out of sync (today the newer
  `updatedAt` wins and the other copy is kept in `localStorage["mt_gh_backup"]`).
