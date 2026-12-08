# Deployment

Sumo Shove is meant to be played from the GameMaker IDE or uploaded as an Opera GX / GX.games build. This repository does not deploy itself. There is no GitHub Actions workflow, no Render or Cloudflare config, and no public share URL checked in.

`options/operagx/options_operagx.yy` has an empty `option_operagx_publicShareUrl` and an empty team id. Until you upload from the IDE and fill those in, there is no live demo to link.

## Targets that exist in the project

| Target | Options file | Version field |
| --- | --- | --- |
| Windows | `options/windows/options_windows.yy` | `1.0.0.0`, display name Sumo Shove |
| Opera GX | `options/operagx/options_operagx.yy` | `1.0.0.0`, scale mode 0, 2048 texture page, pixel interpolation on |
| Main | `options/main/options_main.yy` | 60 FPS, unused-asset removal on |

The IDE also has an options file under `options/reddit/`. Nothing in the game code calls a Reddit-specific API.

## Upload to GX.games

Do this inside GameMaker, signed into the YoYo / Opera publisher account you own. The full tick list is [GX_GAMES_CHECKLIST.txt](../GX_GAMES_CHECKLIST.txt). The short version:

1. Game Options → Opera GX. Set the display name to **Sumo Shove**. Add a team id only if your publisher account requires one. Do not commit that id if you treat it as private.
2. Keep the version (`option_operagx_version`) in step with what you upload. Bump it when GX.games needs a new build. The in-repo value is `1.0.0.0`.
3. Room size is 1366×768. Confirm scale and interpolation in the Opera GX options before you export. Interpolation is currently on.
4. Create Executable / Upload for the Opera GX target. Fix compile errors locally before uploading again.
5. Keep the package under the GX.games size limit (the project notes use 200 MB as the figure to watch). The placeholder WAVs are already short.
6. Play the real GX.games link, not only F5. Browser builds need a click on the canvas before the keyboard is live.

Store-style copy you can adapt is in [LISTING_AND_QA.txt](../LISTING_AND_QA.txt). Update the control lines before you paste them: shove is **hold to charge, release to strike** (F for player 1, L for player 2), and the match starts from the main menu rather than a title card alone.

Suggested listing facts that match the code:

- Two players, one keyboard, no online play
- Circular arena, four stages (Classic Ring, Sunset Arena, Ice Vault, Neon Pit)
- First to N round wins (default 3), with a configurable round cap (default 5)
- Double KO replays the round with no point
- Pause with Escape

## After the first upload

From [LAUNCH_NOTES.txt](../LAUNCH_NOTES.txt):

- Capture screenshots from the uploaded build if you want them on the store page. This repo does not contain gameplay screenshots.
- Patch feel (forces, friction, round pause) before you add modes.
- Leave online multiplayer, AI, and gamepads for a later version.
- If keys fail only on the web build, check canvas focus and the browser console, then re-export.

## What not to commit from a deploy

- The `Build/` directory (gitignored)
- Publisher passwords, Opera team secrets, or a filled-in private share URL you do not want public
- A local `sumo_settings.ini`

## Licence of the export

The source is MIT (Copyright (c) 2026 Humza Butt). See [LICENSE](../LICENSE). Placeholder beeps ship in `sounds/`. If you replace them, keep the rights to the new audio clear before you upload. The game does not phone home; a listing should not claim analytics.
