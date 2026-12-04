# Changelog

All notable changes to Tag Arena. Each version's single HTML file is attached to its
[GitHub release](https://github.com/salvador-ui/tag-arena/releases).

## [1.2.0] - 2026-12-04

### Fixed
- **Bots no longer get stuck.** Bots used to jump into the underside of platforms over and over
  (especially with solid platforms on) or pace back and forth at ramps. They now plan routes:
  - When a match is set up, the game simulates moves from every platform with the real physics
    (jumps, double jumps, jumping out and back around overhangs, walking off ledges, dropping through)
    and records where each one lands. Bots follow the shortest route and replay those exact moves.
  - Taggers path to the platform you're on (or the closest reachable spot if you're hiding in a nook).
  - Runners pick escape spots far from the taggers and path there.
  - In testing, a tagger bot reached a player standing still in 399 of 400 chases across all maps and
    both platform modes, and no bot got stuck in 6-bot matches.
- Bots stop precisely before jumping instead of jittering around their takeoff spot.

## [1.1.0] - 2026-12-04

### Added
- **Solid platforms** match setting (on by default): platforms and ramps are solid from every side,
  so you bump your head instead of jumping up through them. Turn it off in the lobby for the classic
  jump-through platforms with ↓ to drop down.
- Bots find their way around solid platforms (head for the nearest edge, walk off ledges to chase).

### Fixed
- Walking along the floor into the bottom of a ramp now walks you up the ramp instead of passing under it.
- Walking off the top of a ramp onto a platform no longer occasionally drops you through it.

## [1.0.0] - 2026-12-04

First release.

### Added
- Online multiplayer: host a game and share a 5-letter code; up to 12 players.
- Name and color picker (12 presets + custom color), remembered between visits.
- Host settings: number of taggers (picked randomly each match), match duration (30 s – 5 min), bots, map.
- Tag rules: touch a runner to pass the tag; 1.5 s no-tag-back cooldown; whoever is IT at the end loses.
- Results screen with time spent as IT and tags made; host can replay or return to the lobby.
- 5 maps: Sunny Meadow, Frosty Peaks (ice), Desert Ruins (pillars), Neon City (bounce pads), Candy Box.
- Offline practice mode against bots.
- Double jump, drop-through platforms, ramps, bounce pads.
- Off-screen player arrows, scoreboard, ping display, sound effects (M to mute), touch controls.
- Low-latency netcode: direct peer-to-peer WebRTC, unreliable 60 Hz movement channel,
  client-side prediction, ping-based dead reckoning, client-side tag claims validated by the host.
