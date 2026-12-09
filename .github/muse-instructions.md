# Muse Instructions — Vihaan Boss Battle
# Permission: Copilot is allowed to work in this repository.

## Permission Granted by Repo Owner

I, the repository owner, give Muse (including Copilot Chat,
Copilot Coding Agent, and Copilot Code Review) full permission to:

- Read, edit, create, and delete files in this repository
- Suggest and apply code changes to `index.html`, `README.md`, and any new files
- Refactor for readability, performance, accessibility, and mobile support
- Add features, fix bugs, and improve UI/UX
- Run / suggest local test and serve commands
- Create pull requests with changes for my review

This permission applies from this file onward, in this repo and all its subfolders,
unless I revoke it in writing in this file.

> Safety boundary: Do NOT commit secrets, API keys, passwords, or personal
> data. Do NOT push directly to `main` without a PR unless I ask you to.
> Always explain significant changes before committing.

## Project Overview

**Vihaan Boss Battle** — a 2D browser boss-battle game. No build step.
Plain HTML / CSS / JavaScript in a single `index.html`, plus PeerJS via CDN
for online P2P multiplayer (GitHub: peers/peerjs). Deployed via GitHub Pages.

Story: A man named Vihaan sits in the middle. Players must defeat him.
On defeat the game shows: **"Vihaan is mad 😡 He cannot do anything."**

## Tech Stack

- Vanilla HTML5 Canvas 2D, CSS, ES6 JavaScript — no framework, no bundler, no npm deps
- PeerJS 1.5.x (`https://unpkg.com/peerjs@1.5.5/dist/peerjs.min.js`) for WebRTC P2P
- GitHub Pages for hosting (static site from repo root, branch `main`)
- `localStorage` for profile (name/email) and win/loss stats

## How to Run / Test

```bash
# Option 1: just open the file
# index.html in any modern browser

# Option 2: serve locally (recommended for WebRTC testing)
python -m http.server 8000
# then open http://localhost:8000

# or
npx serve .
```

## Repository Structure

```
vihaan-game/
├── index.html          # ENTIRE game: UI, CSS, game loop, rendering, networking
├── README.md           # User docs: controls, modes, how to play/host online
├── .gitignore
├── .github/
│   ├── muse-instructions.md   # <-- this file
│   └── instructions/            # path-specific instructions (optional)
└── AGENTS.md                    # Agent instructions (+ Copilot agent mode)
```

## Game Features — Do Not Break These

1. **3 boss difficulties:**
   - `pagal` (Easy) — 220 HP, low damage, no boss movement
   - `paglat` (Hard) — 380 HP, faster fire, slight boss drift
   - `pagalest` (Insane) — 600 HP, triple shots, ring attacks, most movement
   - Settings live in `MODE_SETTINGS` in `index.html` — keep them centralised.
2. **Play modes:**
   - `solo` — 1P vs AI boss
   - `coop` — 2P local co-op vs AI boss
   - `pvp` — P1 hero vs P2 controlling Vihaan (local)
   - `online-coop` — host + guest P2P co-op (host is authoritative simulation)
   - `online-pvp` — host is hero, guest controls Vihaan (host simulates, guest sends input)
3. **On defeat:** show "Vihaan is mad 😡 / He cannot do anything."
4. **Player & boss health bars**, boss attacks players, players attack boss.
5. **Buff pickups:** 💚 Heal (+30 HP), ⚡ Speed, 🔥 Damage — walk over to collect.
6. **Profile:** name + email sign-in, auto sign-in via `localStorage`
   (`vihaan_game_profile`), win/loss stats (`vihaan_game_stats`),
   browser/device auto-detect shown in UI.
7. **Controls — keep PC + mobile working:**
   - PC P1: `WASD` move, `Space` shoot, `F` melee
   - PC P2 / Vihaan: Arrow keys move, `Enter` shoot, `L` melee/power
   - Solo: P1 can use either set
   - Mobile: on-screen touch buttons (shown automatically on touch/small screens)

## Coding Conventions

- Keep it **single-file friendly**: game code stays in `index.html` unless
  there is a strong reason to split (and then update README + this file).
- Plain functions, `const`/`let`, no TypeScript, no build tools.
- Keep canvas logical size 960x540; CSS scales it responsively (`width:100%`).
- Host-authoritative networking: host runs `update()`, broadcasts state ~20Hz,
  guest sends input ~60Hz and only renders received state. Don't flip this.
- Escape user text before injecting into HTML (`escapeHtml()` exists).
- Preserve `touch-action: none` on canvas and the `pointerdown/up` handling
  on touch buttons — mobile breaks without it.
- Keep comments short and useful. No secrets in code or commits.

## When Making Changes

1. Read the relevant part of `index.html` first.
2. Make the smallest change that fixes/improves the thing asked.
3. Verify by serving locally (`python -m http.server 8000`) and checking
   console for errors.
4. Update `README.md` and this file if you add/remove a feature or mode.
5. Summarise what changed and how to test it.

## Git / GitHub Workflow (with permission)

- Work on a branch, open a PR against `main`, describe the change.
- Commit messages: short imperative, e.g. `Fix mobile dpad overlap on small screens`.
- Never force-push to `main`. Never commit `.env`, tokens, or `node_modules/`.
