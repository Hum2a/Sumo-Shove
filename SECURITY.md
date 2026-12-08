# Security policy

Sumo Shove is a local two-player GameMaker project. It does not run a server, take accounts, or ship API keys. The practical risks are a bad export, a malicious pull request, or a save file you did not mean to share.

## Supported versions

| Version | Supported |
| --- | --- |
| `master` (current source) | Yes |
| Older commits | No published release line |

Game Options list version `1.0.0.0` for Windows and Opera GX. No public GX.games URL is set in this repository, so there is no hosted build to patch separately from `master`.

## Reporting a vulnerability

Please do not open a public GitHub issue for a security report.

Email Humza Butt at Humzab1711@hotmail.com with:

- what you found
- how to reproduce it
- whether it affects the GameMaker project, a built executable, or this repository's history

You should get a reply within a week. If the report is valid, the fix will land on `master` and be noted in `CHANGELOG.md`.

## What to leave out of issues and pull requests

- passwords, tokens, YoYo or Opera publisher credentials
- `sumo_settings.ini` if you have edited it outside the game with anything personal
- crash dumps that include paths or usernames you do not want public
