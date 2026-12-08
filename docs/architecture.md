# Architecture

Sumo Shove is a single GameMaker project (`Sumo Shove.yyp`, IDE 2024.14.4.222). Logic is GML. There is no engine layer outside GameMaker, no network code, and no build script that compiles the game. Rooms run at the project game speed of 60.

The base room size is 1366×768. `room_game` places the platform at (683, 384), with the two players on either side.

## Rooms

| Room | Starts with | Role |
| --- | --- | --- |
| `room_menu` | `obj_main_menu` | First room. Play, options, fighter stats, quit. |
| `room_game` | `obj_platform`, two `obj_player`, `obj_game_manager` | The match. |
| `room_score` | `obj_score_screen` | Series result. Enter or Space returns to the menu. |

## Objects

| Object | Role |
| --- | --- |
| `obj_main_menu` | Keyboard and mouse menus. Saves settings when leaving a page or starting a match. |
| `obj_game_manager` | Match state, scores, countdown, pause, HUD, camera shake, and calls into the settings script. |
| `obj_platform` | Draws the disk and publishes `global.platform_cx`, `global.platform_cy`, and `global.platform_radius`. Resets `global.sumo_player_id_counter` so player slots are assigned in room order. |
| `obj_player` | Input, charge shove, animation, and the circular body used for overlap. |
| `obj_shove_effect` | Short ring drawn when a shove is released. |
| `obj_trail_particle` | Fading dot spawned while a player moves quickly, if trails are on. |
| `obj_score_screen` | Winner, pip score, rematch. |
| `Object7` | Empty object listed in the project file. No events and no room instance. |

## Player slots

`player_id` is read-only in current GameMaker runtimes. Each player sets `sumo_slot` in Create by incrementing `global.sumo_player_id_counter`. The platform is first in `room_game` instance order and zeroes that counter, so the left instance becomes slot 1 and the right instance slot 2.

| Slot | Move | Shove |
| --- | --- | --- |
| 1 | W A S D | Hold F to charge, release to strike |
| 2 | Arrow keys | Hold L to charge, release to strike |

Shoves only connect when the opponent is inside `shove_range` and inside a forward cone (`shove_cone_half`). A tap is a weak lunge; a full charge multiplies shove force and knockback. Charging also slows movement. Bodies push apart in `obj_game_manager` End Step using `collision_radius` (15).

Per-slot speed, acceleration, shove force, reach, knockback, friction, and shove cooldown are copied from `global.sumo_fp_*` when those globals exist. The menu edits them. Defaults live in `sumo_fighter_stat_defaults()`.

## Match state

`obj_game_manager.game_state`:

| State | Meaning |
| --- | --- |
| `instructions` | Controls card, if `global.sumo_show_instructions` is on. Space or Enter starts the countdown. |
| `countdown` | 3-2-1. Alarm 1 ticks once per second, then `playing`. |
| `playing` | Input is live. Escape pauses. |
| `paused` | Space or Enter resumes. Escape saves and returns to the menu. |
| `round_end` | Banner, optional taunt, then Alarm 0. |
| `double_ko` | Both centres crossed the edge in the same check. No point. Replay after `dk_timer`. |
| `series_end` | Hand-off into `room_score`. |

A ring-out is decided in the game manager End Step, not only on the player: if a living player's centre is farther from the platform centre than `platform_radius - collision_radius`, they fall. One fall calls `player_fell(sumo_slot)`, which scores the other player. Two or more falls in that check become a double KO.

The series ends when either score reaches `wins_needed` (default 3). `max_rounds` (default 5) is the match cap stored in settings and shown on the HUD. After a non-winning round, players snap back to spawn points derived from the current stage radius (`sumo_stage_sync_spawns`).

## Stages

`scr_sumo_settings` defines four arenas. `sumo_stage_apply()` writes radius and colours onto `obj_platform` and the platform globals.

| Index | Name | Radius |
| --- | --- | --- |
| 0 | Classic Ring | 200 |
| 1 | Sunset Arena | 175 |
| 2 | Ice Vault | 228 |
| 3 | Neon Pit | 185 |

The edge warning distance is about 20% of the radius, clamped between 32 and 56.

## Settings

`sumo_settings_load()` and `sumo_settings_save()` use an INI at `working_directory + "sumo_settings.ini"`. Sections:

- `Audio` — master gain and SFX group gain
- `Gameplay` — screen-shake scale and trails
- `Match` — wins needed (1–9), max rounds (1–15), intro overlay, stage index
- `FighterP1` / `FighterP2` — the seven stat rows

Nothing in the project reads environment variables. Audio playback goes through `sfx_try(asset_name)` on the game manager, which no-ops when `asset_get_index` misses. The sound resources that exist are listed in [AUDIO_ASSETS.txt](../AUDIO_ASSETS.txt). One call site asks for `snd_sumo_countdown`, which is not one of those resources; the countdown beep that is in the project is `snd_sumo_tick`.

## Drawing

The platform, shove burst, and trail are drawn in code. Player sprites (`spr_player_idle`, `spr_player_walk`, `spr_player_shove`, `spr_player_fall`, `spr_player_win`, plus `spr_player`) are strip textures with a 64px cell. The sprite's rest facing is down, so `image_angle` uses `face_angle - 90`.

The HUD (Draw GUI on the game manager) shows the round, "first to N", score pips, per-player stat lines, shove cooldown, and charge. A "Saved settings" block repeats volume, trails, intro, and stage name during play.
