---
applyTo: "index.html"
---

# Path-specific instructions for the game file

- All gameplay, rendering, input, and PeerJS networking live in `index.html`.
- Host is authoritative: host runs `update()`, guest sends input and renders
  host state (`getSerializableState` / `applyStateFromHost`). Keep it that way.
- Do not break: PC keyboard controls, mobile touch controls
  (`touch-action: none`, pointer events), `localStorage` profile keys
  (`vihaan_game_profile`, `vihaan_game_stats`), boss modes in `MODE_SETTINGS`.
- Test after changes: `python -m http.server 8000`, open in browser, check console.
