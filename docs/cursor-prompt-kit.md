# Sumo Shove — Cursor prompt kit

This is the setup guide that used to live in the root README. It explains how the project was built with Cursor. For how to open and play the game, use the [root README](../README.md).

## What's in here

```
.cursor/rules/
  gml.mdc            Core GML rules, applied to every file
  game-manager.mdc   Rules scoped to obj_game_manager
  player.mdc         Rules scoped to obj_player
docs/prompts.md      All prompts in order, paste into Cursor chat
docs/cursor-prompt-kit.md
                     This file
```

The same three rule files are also copied at the repository root (`gml.mdc`, `game-manager.mdc`, `player.mdc`). Cursor applies the copies under `.cursor/rules/` from their `globs` field. You do not need to paste those rules into chat.

## Setup

1. Open `Sumo Shove.yyp` in GameMaker, or create a blank project and copy `.cursor/` in beside the `.yyp` if you are starting over.
2. Open the project folder in Cursor.
3. Work through [`docs/prompts.md`](prompts.md) from top to bottom only if you are rebuilding from scratch. The current project already contains the later menu, charge-shove, and settings work.

## Workflow

```
Cursor (write code) → Save file → GameMaker (F5 to run) → verify → next prompt
```

Each prompt assumes the previous one is working.

## GameMaker setup checklist (before coding a fresh project)

Create these assets manually in the GameMaker IDE first:

**Objects**

- [ ] `obj_player`
- [ ] `obj_platform`
- [ ] `obj_game_manager`
- [ ] `obj_shove_effect`
- [ ] `obj_score_screen`
- [ ] `obj_trail_particle` (optional)

**Sprites**

- [ ] `spr_player` — 32×32 filled circle, origin center
- [ ] `spr_platform` — can stay empty; `obj_platform` draws itself in code

**Rooms**

- [ ] `room_game` — place `obj_platform` at center, `obj_player` twice, `obj_game_manager` once
- [ ] `room_score` — place `obj_score_screen` once

**Room editor — instance creation code**

The shipped project does not set `player_id` in the room editor. `player_id` is read-only in current GameMaker runtimes. Slots come from `sumo_slot`, assigned in `obj_player` Create via `global.sumo_player_id_counter` (the platform Create event resets that counter, and room order lists the platform before the players).

## Phases

| Phase | What you build | Key GML concepts |
| --- | --- | --- |
| 1 | Player movement | Input, velocity, friction |
| 2 | Platform and boundary | Globals, distance checks, collision |
| 3 | Shove mechanic | Velocity bursts, knockback, effects |
| 4 | Round system | State machines, alarms, `with()` |
| 5 | Score screen | Rooms, globals, returning to the menu |
| 6 | Polish and GX upload | Camera, countdowns, GX Game Options |

## Tips

- If Cursor generates JavaScript syntax, remind it: this is GML, not JavaScript. No `const`, `let`, `=>`, or `===`. Use `var` for locals and bare assignment for instance variables.
- Run the project in GameMaker after each prompt before moving on.
