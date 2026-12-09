# Vihaan Boss Battle (2D Browser Game)

A polished, responsive 2D browser boss-battle game made with plain HTML/CSS/JS.

## Story
A man (Vihaan) is sitting in the middle. Players must defeat him. When he is defeated, the game shows:

> **Vihaan is mad 😡 He cannot do anything.**

## Features
- Works on **PC and mobile** (keyboard + touch controls).
- **Optional player profile** with auto sign-in (saved only in browser `localStorage`; no account needed to play).
- **Browser/device auto-detection** shown in UI.
- **3 boss difficulty modes**:
  - **Pagal** (Easy)
  - **Paglat** (Hard)
  - **Pagalest** (Insane)
- **Game modes**:
  - **Solo vs Boss** (1 player vs AI boss)
  - **2P Co-op vs Boss** (local, same device)
  - **Play as Vihaan (PVP)** (local, P1 hero vs P2 controls Vihaan)
  - **Online Multiplayer (P2P room code)** using PeerJS (host/guest), with shareable invite links, room-code validation, and connection status/timeouts
  - Animated, hand-drawn canvas characters, a layered arena, glows, and responsive combat HUD.
  - Built-in controls-and-tips guide, with `H` to reopen during a match and `Esc` to return to the lobby.
  - Optional spoken controls and gameplay callouts using the browser's built-in text-to-speech voices. Voice preference is saved locally; no microphone, audio upload, or account is used.
- Boss attacks players, players have health bars.
- Buff pickups: 💚 Heal, ⚡ Speed, 🔥 Damage.
- Win/loss stats saved locally.

## Controls
### PC
- **P1:** `W A S D` move, `Space` shoot, `F` melee
- **P2 / Vihaan (PVP):** Arrow keys move, `Enter` shoot/attack, `L` melee/power
- **Solo:** P1 can also use Arrow keys + Enter + L
- **Game guide:** press `H` or select **Controls & tips**.
- **Return to lobby:** press `Esc` during a match.
- **Quick start:** press `1`, `2`, or `3` in the lobby for Pagal, Paglat, or Pagalest.

### Mobile
- On-screen touch buttons appear automatically.
- Left side controls P1, right side controls P2/Vihaan.

## Online Multiplayer
Online mode uses [PeerJS](https://github.com/peers/peerjs) (WebRTC P2P) via CDN.
- **Host**: click **Create Online Room**, then share the room code or copyable invite link.
- **Guest**: open the invite link (which prefills the room code) or enter the 6-character code and click **Join Room**.
- Once connected, the host chooses a difficulty and starts Co-op or PVP. The host runs the authoritative game simulation; the guest sends controls and receives game state.
- Online play works best over HTTPS. Both players need internet access, and some networks may block WebRTC. Local modes remain available if online play cannot connect.
- Room codes contain six letters/numbers and omit easily confused characters (`I`, `O`, `0`, and `1`).

## Publishing
The game is a static site and can be hosted from the repository root with GitHub Pages. Enable Pages for the repository and select the default branch root as the source; no build step or secrets are required.

## Run locally
Just open `index.html` in a browser.

Or serve the folder with any static server:

```bash
# Python
python -m http.server 8000

# Node
npx serve .
```

Then open `http://localhost:8000`.

## Project structure
- `index.html` - full game (UI, logic, rendering, networking)

## Credits / Libraries
- [PeerJS](https://github.com/peers/peerjs) - simple WebRTC peer-to-peer data connections (used for online multiplayer).

## Notes
- Local multiplayer means two players on the same device/keyboard/touch.
- Online multiplayer is peer-to-peer; no custom game server is required, but PeerJS broker/cloud service is used for connection setup.
