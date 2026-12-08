# Development

You need the GameMaker IDE to run Sumo Shove. This repository has no npm scripts, no Makefile, and no headless runner. The project file records IDE version **2024.14.4.222**.

## Prerequisites

- [GameMaker](https://gamemaker.io/) 2024.14, or a later IDE that can open that project version
- A keyboard (the game is local, two players, one keyboard)
- Optional: Python 3 if you regenerate sound resource metadata with `tools/gen_sound_yy.py`

There are no environment variables to set and no `.env` file. Do not invent one. In-game options persist to `sumo_settings.ini` inside GameMaker's working directory after you change them in the menu.

## Open and run

1. Clone the repository.
2. Open `Sumo Shove.yyp` in GameMaker (File → Open Project, or double-click the `.yyp`).
3. Press **F5** (Run). The first room is `room_menu`.
4. Choose **Play**. If the controls overlay is enabled, press Space or Enter, then play the countdown.

Windows export uses the display name **Sumo Shove** and version `1.0.0.0` (`options/windows/options_windows.yy`). Create Executable from the IDE when you want a desktop build. Output under `Build/` is gitignored.

## Daily loop

```
Edit GML or assets → save → F5 → play the path you touched
```

Useful paths to exercise after a change:

- Cold start: menu → Play → controls card → countdown → one shove and one ring-out
- Pause: Escape during `playing`, Space to resume, Escape again to return to the menu
- Double KO: both players off the disk on the same check (no pip, round replays)
- Series: first to the configured win count, then Enter on the results screen back to the menu
- Options: master and SFX volume, screen shake, trails, wins, max rounds, stage, then Play and confirm the HUD
- Fighter stats: nudge one slider, start a match, confirm that player's HUD line

A longer checklist is in [LISTING_AND_QA.txt](../LISTING_AND_QA.txt). Some lines there still say a title card inside the match and a tap-to-shove control scheme. The menu and the charge shove (hold, then release) are the current behaviour. Trust the controls drawn by `obj_game_manager` when the two disagree.

## Feel tuning

Start with these Create-event values on `obj_player` (overridden by saved fighter stats when the INI or defaults have been applied):

| Variable | Default | What it changes |
| --- | --- | --- |
| `move_force` | 0.62 | Acceleration |
| `friction_amount` | 0.83 | How fast you glide to a stop |
| `max_speed` | 5 | Speed cap |
| `shove_force` | 12 | Self-lunge before charge multipliers |
| `knockback_force` | 15 | Hit strength before charge multipliers |
| `shove_range` | 64 | Reach in pixels |
| `shove_cooldown_max` | 45 | Frames before the next shove |
| `shove_cone_half` | 52 | Half-angle of the forward hit cone |

Charge ramps live beside those fields (`shove_charge_rate`, `shove_power_*_mult`, `shove_knockback_*`). Round length of the end pause is `round_end_delay` on `obj_game_manager` (150 frames). Screen shake scale is a menu setting (`global.sumo_screen_shake`), not a hardcoded camera offset.

[LAUNCH_NOTES.txt](../LAUNCH_NOTES.txt) suggests tuning feel first, then HUD copy, then audio.

## Audio metadata helper

`tools/gen_sound_yy.py` rewrites the `.yy` files for the eight `snd_sumo_*` sounds so the field order matches GameMaker's sound reader. Run it from the repository root only when you are repairing those resource files:

```bash
python3 tools/gen_sound_yy.py
```

The WAV files under `sounds/` are short placeholder beeps. Replace the audio in the IDE if you want final cues, and keep the resource names. See [AUDIO_ASSETS.txt](../AUDIO_ASSETS.txt).

## Cursor rules

`.cursor/rules/gml.mdc`, `player.mdc`, and `game-manager.mdc` are editor rules for GML in this project. Duplicates sit at the repository root. They describe an earlier shove (a single key press). The implementation charges on hold and releases to strike. Prefer the GML in `objects/obj_player/Step_0.gml` over the rule file when they differ.

The original prompt-by-prompt build log is [prompts.md](prompts.md), with setup notes in [cursor-prompt-kit.md](cursor-prompt-kit.md).
