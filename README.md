# Macro Tracker

Personal meal, macro & habits tracker (single-file HTML app). Originally built as a Claude
desktop artifact; moved here to be developed as a standalone project.

## Layout

- `index.html` — current working source (from the Jun 30, 2026 "Nutrition tracking UI design"
  session; includes the Today-tab macro-bar hover breakdown).
- `data/macro-tracker-data.json` — snapshot of the Drive-synced data (schema `macro-tracker-v1`,
  logs Jun 27 – Jul 1, 2026). The live copy is still in Google Drive / `~/Documents`.
- `archive/` — the registered artifact (v12, Jun 26) plus its 12 prior versions.

## Features

- Food logging: saved-food library with quantity steppers, manual entry, chat-sourced lookups
- Tracks calories, carbs, fat, protein, fiber, sugar against daily goals
- Weight log with trend charts
- Habits tab with streaks and any-day check-off
- Google Drive sync of `macro-tracker-data.json`, local cache, copy/paste backup

## Status / next up

- Last request (Jun 30): make the macro-bar hover taller so all elements fit — verify this landed.
- Originals are untouched in `~/Claude/Artifacts/macro-tracker`.
