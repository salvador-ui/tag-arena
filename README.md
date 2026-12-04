# Tag Arena

An online multiplayer platformer tag game in a **single HTML file** — no install, no ads, no server to run.

**Play:** https://salvador-ui.github.io/tag-arena/

**Download:** grab the single HTML file from [Releases](https://github.com/salvador-ui/tag-arena/releases/latest) and open it in any browser. See [CHANGELOG.md](CHANGELOG.md) for what changed in each version.

## How to play
1. Pick a name and a color.
2. **Host Online Game** → you get a 5-letter code. Friends enter it and press **Join**.
3. The host picks the number of taggers, match duration, bots and map, then starts.
4. Taggers are chosen randomly each match. Touch a runner to pass the tag on.
   Whoever is **IT when the timer runs out loses**.

| Key | Action |
| --- | --- |
| A / D or ← / → | Run |
| W / ↑ / Space | Jump (again in the air to double jump) |
| S / ↓ | Drop through platforms |
| M | Mute |

Touch controls appear automatically on phones/tablets.

## Maps
Sunny Meadow · Frosty Peaks (slippery ice) · Desert Ruins · Neon City (bounce pads) · Candy Box (tiny chaos arena)

## Networking
Players connect **directly peer-to-peer over WebRTC** (PeerJS is only used to find each other by code).
To keep latency low:
- Movement uses an **unreliable, unordered** data channel at 60 Hz (stale packets are dropped, no head-of-line blocking); lobby/tag/result events use a separate reliable channel.
- **Client-side prediction**: your own character moves instantly.
- Remote players are **dead-reckoned** forward by the measured ping.
- Taggers **claim tags from their own screen**, which the host validates, so tags feel instant.

The host's browser runs the match — keep the host's tab open. Some strict networks (certain school/corporate firewalls) block direct WebRTC connections.
