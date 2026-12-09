# Vihaan Boss Battle (2D Browser Game)

A small 2D browser boss-battle game made with plain HTML/CSS/JS.

## Story
A man (Vihaan) is sitting in the middle. Players must defeat him. When he is defeated, the game shows:

> **Vihaan is mad 😡 He cannot do anything.**

## Features
- Works on **PC and mobile** (keyboard + touch controls).
- **Player name + email sign-in** with auto sign-in (saved in browser `localStorage`).
- **Browser/device auto-detection** shown in UI.
- **3 boss difficulty modes**:
  - **Pagal** (Easy)
  - **Paglat** (Hard)
  - **Pagalest** (Insane)
- **Game modes**:
  - **Solo vs Boss** (1 player vs AI boss)
  - **2P Co-op vs Boss** (local, same device)
  - **Play as Vihaan (PVP)** (local, P1 hero vs P2 controls Vihaan)
  - **Online Multiplayer (P2P room code)** using PeerJS (host/guest)
- Boss attacks players, players have health bars.
- Buff pickups: 💚 Heal, ⚡ Speed, 🔥 Damage.
- Win/loss stats saved locally.

## Controls
### PC
- **P1:** `W A S D` move, `Space` shoot, `F` melee
- **P2 / Vihaan (PVP):** Arrow keys move, `Enter` shoot/attack, `L` melee/power
- **Solo:** P1 can also use Arrow keys + Enter + L

### Mobile
- On-screen touch buttons appear automatically.
- Left side controls P1, right side controls P2/Vihaan.

## Online Multiplayer (GitHub-powered)
Online mode uses [PeerJS](https://github.com/peers/peerjs) (WebRTC P2P) via CDN.
- **Host**: click "Create Online Room" and share the room code.
- **Guest**: enter room code and click "Join Room".
- Works best over HTTPS/normal internet connections. Some networks may block P2P.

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
