# DEVIL DUPE

A browser-based rage platformer where the game is *definitely* not out to get you.

## Summary

Devil Dupe is a single-file, 8-level rage platformer built entirely in vanilla HTML, CSS, and JavaScript. Every level is designed to punish overconfidence — fake spikes that are harmless, real spikes disguised as harmless, floors that crumble beneath you, invisible blocks, crushers that fall from the ceiling, doors that run away, and zones where left and right are swapped. Your death count is tracked and saved between sessions. The devil will mock you every step of the way.

## How to Play

Reach the glowing golden door at the end of each level. Avoid everything that looks dangerous (and some things that don't). You will die. A lot. Every trap is avoidable — that's what makes it worse.

Progress is saved in `localStorage` so you can pick up where you left off.

## Controls

| Input | Action |
|---|---|
| `← →` / `A D` | Move |
| `Space` / `↑` / `W` | Jump (hold for higher jump) |
| `R` | Restart level |
| `N` | Skip level (coward) |
| `M` | Mute / unmute |

**Mobile:** on-screen touch buttons appear automatically on touch devices.

## Features

- **8 hand-crafted levels** with escalating trap combinations
- **Trap types:** spikes, fake spikes, crumble tiles, hidden pop-up spikes, invisible blocks, falling crushers, a decoy door that teleports away, and invert zones that swap your controls
- **Persistent death counter** and level progress via `localStorage`
- **Chiptune sound effects** generated with the Web Audio API — no audio files needed
- **Screen shake and particle effects** on every death and trap trigger
- **Snarky death messages** from the devil
- **Responsive canvas** that scales to any screen width
- **Zero dependencies** — one `index.html` file, no build step, no frameworks

## Tech

- Vanilla HTML5 / CSS3 / JavaScript (ES2020)
- Canvas 2D API for all rendering
- Web Audio API for procedural sound effects
- `localStorage` for progress and death count persistence
- Google Fonts (`Press Start 2P`) for the pixel aesthetic

## License

[MIT](LICENSE) — Copyright (c) 2026 sidharthabaj
