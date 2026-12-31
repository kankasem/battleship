# Battleship

Two-player Battleship in the browser. One player creates a game and shares the
5-character join code; the other enters it. No installs, accounts or game server.

Everything is in `index.html`. Open it in a browser, or host it anywhere that
serves static files.

## Put it online with GitHub Pages

In the repository, go to Settings > Pages. Under "Build and deployment", choose
"Deploy from a branch", pick `main` and `/ (root)`, then Save. On GitHub's free
plan the repository must be public.

## How it works

The two browsers connect directly over WebRTC. The public PeerJS service matches
the join code to the other player, and relays the connection if a direct one
isn't possible. Each browser reports its own hits and misses, so the game relies
on players being honest.

`index.html` includes [PeerJS](https://peerjs.com) 1.5.4 (MIT licence).
