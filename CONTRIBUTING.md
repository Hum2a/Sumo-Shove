# Contributing

Thanks for looking at Sumo Shove. The project is a GameMaker game written in GML. Small, specific changes are easier to review than a rewrite of the feel of the game.

## Before you start

1. Read the [README](README.md) and [docs/development.md](docs/development.md).
2. Open `Sumo Shove.yyp` in GameMaker 2024.14 (the IDE version recorded in the project file) or a close later release.
3. Run with F5 and play one round so you know the current feel.

There is no package manager and no CI workflow in this repository. Verification is running the game.

## What helps

- Feel fixes with the numbers you changed (`move_force`, knockback, friction, charge curve, `round_end_delay`) and a sentence on why.
- HUD or menu copy that matches the controls already in `obj_game_manager` Draw GUI.
- Bug fixes that include the room, stage, and both players' inputs.
- Documentation fixes when the README and the code disagree.

Online multiplayer, an AI opponent, and gamepad support are intentionally out of scope for the current game. See [LAUNCH_NOTES.txt](LAUNCH_NOTES.txt).

## How to send a change

1. Fork [Hum2a/Sumo-Shove](https://github.com/Hum2a/Sumo-Shove) and branch from `master`.
2. Keep GameMaker resource names stable (`snd_sumo_*`, object names). `sfx_try()` looks sounds up by name.
3. Do not commit `Build/`, IDE junk, or `sumo_settings.ini`.
4. Do not commit credentials, YoYo account details, or Opera team IDs.
5. Open a pull request using the template. Say how you ran it (F5, Windows export, or Opera GX).

`.github/CODEOWNERS` requests review from @Hum2a.

## Code notes

- GML only. Do not introduce JavaScript syntax (`const`, `let`, `=>`, `===`).
- Player slots are `sumo_slot` (1 or 2). `player_id` is read-only in current runtimes.
- Movement uses `spd_x` / `spd_y` and friction. Do not switch the players onto GameMaker's built-in physics or `speed` / `direction`.
- Game flow changes belong in `obj_game_manager`. Draw events should stay visual.
- Cursor rules in `.cursor/rules/` describe these conventions for the editor. The copies at the repo root (`gml.mdc`, `player.mdc`, `game-manager.mdc`) match that kit.

The historical prompt sequence is in [docs/prompts.md](docs/prompts.md). New work should follow the code that is already in the project, not re-apply those prompts on top of it.

## Conduct and security

Be kind. [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) applies. Report vulnerabilities the way [SECURITY.md](SECURITY.md) describes.
