# Changelog

All notable changes to Sumo Shove are recorded here. The project has no git tags yet. Game Options (Windows and Opera GX) show version `1.0.0.0`, and the Opera GX public share URL in the project is empty, so nothing below is a store release.

Dates are the commit dates on `master`.

## Unreleased

Documentation for the public repository: README, licence, contributor guides, and the Cursor prompt kit moved under `docs/`.

## 2026-05-09

### Added

- Initial GameMaker project: circular ring, two local players, shove, round scoring, countdown, score screen, screen shake, and trail particles (`059d9b1`).
- Player animations for idle, walk, shove, fall, and win, with animation state tracked on the player (`fb43177`, `f5a5eae`, `04e1057`).
- Main menu (`room_menu` / `obj_main_menu`) with options, per-fighter stat sliders, four named stages, and settings saved through `scr_sumo_settings` (`ffa5341`).

### Changed

- Shove now uses a facing cone, body overlap resolution, and a collision radius instead of a simple nearest-player tap (`da542a6`).
- Holding the shove key charges power and knockback; the HUD shows charge, cooldown, and the fighter stats for the match (`a218aa3`).
