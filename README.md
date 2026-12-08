# Sumo Shove

**Charge a shove. Knock your rival off the disk.**

[![Licence: MIT](https://img.shields.io/badge/licence-MIT-blue.svg)](LICENSE)
[![GameMaker 2024.14](https://img.shields.io/badge/GameMaker-2024.14-e8453c)](https://gamemaker.io/)
[![GML](https://img.shields.io/badge/language-GML-6c4ab6)](https://manual.gamemaker.io/monthly/en/GameMaker_Language.htm)

Sumo Shove is a local two-player party game for one keyboard, built in GameMaker by [Humza Butt](https://github.com/Hum2a). You share a circular ring, hold a shove until it feels dangerous, and release. First to take the series wins. Rounds are short, the rematch is on the results screen, and the whole match stays on the same machine.

There is no hosted demo in this repository. Opera GX options leave the public share URL empty, and GitHub Pages is not enabled. Run it from the GameMaker IDE.

## Contents

- [Features](#features)
- [Controls](#controls)
- [Tech stack](#tech-stack)
- [Getting started](#getting-started)
- [Scripts and commands](#scripts-and-commands)
- [Project structure](#project-structure)
- [Playing a match](#playing-a-match)
- [Documentation](#documentation)
- [Contributing](#contributing)
- [Licence](#licence)
- [Contact](#contact)

## Features

- Two players, one keyboard. No accounts and no online play.
- Hold-to-charge shove with a forward hit cone, self-lunge, and knockback. A light tap and a full charge do not feel the same, and charging slows you down.
- Bodies collide. Falling off scores a round for the other player. If both cross the edge together, it is a **double KO**: the round replays and nobody gets a pip.
- Series rules you can change: wins needed (default 3) and a round cap (default 5), shown on the HUD.
- Four arenas: Classic Ring, Sunset Arena, Ice Vault, and Neon Pit. Radius and floor colour change with the stage.
- Main menu with audio, screen shake, motion trails, the controls overlay, and per-fighter stat sliders (speed, acceleration, shove, reach, knockback, grip, cooldown).
- Settings persist in `sumo_settings.ini` in GameMaker's working directory.
- Countdown, pause, round-end callouts, score pips, and a results screen that returns to the menu.
- Idle, walk, shove, fall, and win sprites, plus a code-drawn ring, shove burst, and optional speed trails.
- Short sound cues for UI, pause, the round, a landed shove, a fall, a round win, and a double KO. Missing sound names are skipped instead of crashing.

## Controls

| | Player 1 | Player 2 |
| --- | --- | --- |
| Move | W A S D | Arrow keys |
| Shove | Hold **F**, release to strike | Hold **L**, release to strike |

| Action | Key |
| --- | --- |
| Menu, confirm, start the round, resume | Enter or Space |
| Menu cursor | Up / Down, or the mouse |
| Pause during a round | Escape |
| While paused, back to the menu | Escape |
| Rematch from the results screen | Enter or Space |

On a browser export, click the game once if the keyboard does nothing.

## Tech stack

- **GameMaker** 2024.14 (project metadata `2024.14.4.222`)
- **GML** for every behaviour script
- **Rooms** at 1366×768, 60 frames per second
- **Manual velocity** (`spd_x` / `spd_y` and friction), not the built-in physics world
- **INI** save for options and fighter stats
- **Windows** and **Opera GX** option sets checked in for export from the IDE

## Getting started

### Prerequisites

- [GameMaker](https://gamemaker.io/) 2024.14 or a later IDE that opens this project version
- Git
- A keyboard

Python 3 is only needed if you regenerate sound `.yy` files. See [docs/development.md](docs/development.md).

### Install

```bash
git clone https://github.com/Hum2a/Sumo-Shove.git
cd Sumo-Shove
```

Open `Sumo Shove.yyp` in GameMaker.

### Environment

This project does not read environment variables. There is no `.env`.

Volume, shake, trails, match length, stage, and fighter stats are edited in the menu and written to `sumo_settings.ini` under GameMaker's working directory. That file is local save data. Do not commit it.

### Run

Press **F5** in GameMaker. You land in the main menu. Choose **Play**.

## Scripts and commands

GameMaker is the runner. These are the commands that exist beside it.

| Command | What it does |
| --- | --- |
| F5 in the IDE | Builds and runs the project |
| IDE → Create Executable | Windows or Opera GX export |
| `python3 tools/gen_sound_yy.py` | Rewrites `.yy` metadata for the eight `snd_sumo_*` sounds |

`Build/` is gitignored. Do not commit IDE output.

## Project structure

```
Sumo Shove.yyp          Project file
objects/                Menu, players, ring, match flow, effects
rooms/                  room_menu, room_game, room_score
scripts/scr_sumo_settings/   Stages, fighter stats, INI load and save
sprites/                Player strips and the platform sprite
sounds/                 Placeholder cue WAVs
options/                Main, Windows, Opera GX, and Reddit export options
audiogroups/            Default audio group
tools/gen_sound_yy.py   Sound resource metadata helper
docs/                   Architecture, development, deployment, prompt kit
.cursor/rules/          Cursor rules for GML (duplicates also sit at the repo root)
```

Root files `gml.mdc`, `player.mdc`, and `game-manager.mdc` mirror `.cursor/rules/`. They are editor guidance, not game assets. `AUDIO_ASSETS.txt`, `GX_GAMES_CHECKLIST.txt`, `LAUNCH_NOTES.txt`, and `LISTING_AND_QA.txt` are the original shipping notes; the guides under `docs/` are the ones to read first.

## Playing a match

1. **Play** on the menu. Options and fighter stats are optional and saved when you leave those screens.
2. Read the controls card if it is enabled, then Space or Enter.
3. After 3-2-1, shove the other player past the rim. The HUD shows round, pips, charge, and cooldown.
4. Escape pauses. Space resumes.
5. When someone reaches the win target, the results screen shows the series. Enter or Space goes back to the menu.

Export and store-listing steps are in [docs/deployment.md](docs/deployment.md). No public GX.games link is configured in the project, so this README does not pretend there is a demo.

## Documentation

- [Architecture](docs/architecture.md) — rooms, state machine, shove, stages, save file
- [Development](docs/development.md) — IDE setup, what to playtest, tuning
- [Deployment](docs/deployment.md) — Windows and GX.games export
- [Cursor prompt kit](docs/cursor-prompt-kit.md) and [prompt playbook](docs/prompts.md) — how the first version was prompted in Cursor. Kept on purpose. The menu and charge shove came later.

## Contributing

Issues and pull requests are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) and the [Code of Conduct](CODE_OF_CONDUCT.md). Security reports go through [SECURITY.md](SECURITY.md), not a public issue. Questions can start at [SUPPORT.md](SUPPORT.md).

@Hum2a is the code owner for the whole tree (`.github/CODEOWNERS`).

## Licence

[MIT](LICENSE). Copyright (c) 2026 Humza Butt.

## Contact

Humza Butt — GitHub [@Hum2a](https://github.com/Hum2a) — Humzab1711@hotmail.com
