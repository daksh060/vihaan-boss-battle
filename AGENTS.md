# AGENTS.md — Vihaan Boss Battle

> **Permission:** The repo owner grants AI coding agents (including
> Muse, Copilot Chat, Copilot Coding Agent, and OpenCode)
> permission to read and edit files in this repository, suggest PRs,
> and run local dev/test commands. See `.github/muse-instructions.md`
> for the full permission statement and safety boundaries.
> Do not commit secrets. PR against `main`; do not force-push.

## Quick facts

- **Stack:** Vanilla HTML/CSS/JS, single `index.html`, Canvas 2D, no build step.
- **Online play:** PeerJS (WebRTC P2P), host-authoritative. CDN:
  `https://unpkg.com/peerjs@1.5.5/dist/peerjs.min.js` (GitHub: peers/peerjs).
- **Deploy:** GitHub Pages from `main` branch root.
- **Run:** open `index.html`, or `python -m http.server 8000` → http://localhost:8000

## Game rules to preserve

- Man (Vihaan) sits in the middle; players fight him, he fights back.
- On defeat: "Vihaan is mad 😡 He cannot do anything."
- Difficulties: `pagal` / `paglat` / `pagalest` (see `MODE_SETTINGS`).
- Modes: `solo`, `coop`, `pvp`, `online-coop`, `online-pvp`.
- Player HP, boss HP, buffs (heal/speed/damage), profile + auto sign-in
  (`localStorage`), browser auto-detect. Full details:
  `.github/muse-instructions.md` and `README.md`.

## Controls (keep both working)

- P1: WASD + Space (shoot) + F (melee)
- P2/Vihaan: Arrows + Enter (shoot) + L (melee/power)
- Mobile: touch buttons, auto-shown on touch devices / small screens.

## Conventions

- Smallest correct change; verify with a local serve + console check.
- Escape user input (`escapeHtml()`); no secrets in code/commits.
- Update `README.md` when features/controls change.
