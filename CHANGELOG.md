# Changelog

All notable changes to Tag Arena. Each version's single HTML file is attached to its
[GitHub release](https://github.com/salvador-ui/tag-arena/releases).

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
