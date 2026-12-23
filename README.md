# Ricochet tanks

A two-player tank battle game in the browser. Play on one keyboard, or online with a room code, on computers and phones.

**Play:** https://nullquartz.github.io/ricochet-tanks/

- Everything is in `index.html`. Speeds, health, ammo and timers are in `CONFIG` at the top of the script.
- Online play connects the two devices directly with [PeerJS](https://peerjs.com) (`peerjs.min.js`, MIT licence in `peerjs-LICENSE.txt`). No accounts or game server.
- To run it locally, serve this folder, for example with `python3 -m http.server`.
