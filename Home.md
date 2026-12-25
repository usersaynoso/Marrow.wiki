# Marrow

Marrow is a modern-day alternative to Radarr and Sonarr. It combines film and series management, a request portal, a start page and a player in one small program, with one sign-in and one set of settings.

You tell it what you want to watch. It finds a good copy, hands it to your download client, files it tidily in your library and keeps Plex, Jellyfin or Emby up to date. You can also watch in Marrow itself, in the browser. It remembers where you were, and can keep what you have watched in step with Trakt.

![The Films page, with a poster for each film and a label saying whether it is available or wanted](https://raw.githubusercontent.com/usersaynoso/Marrow/main/docs/screenshots/films-light.jpg)

> **Early release.** Marrow is at version 0.1 and every release is a pre-release. It works, but it has had little use outside its author's house. Read [[Known Limits]] before you rely on it.

## Why Marrow, if you already know Radarr and Sonarr

| With Radarr and Sonarr | With Marrow |
| --- | --- |
| One app for films, another for series, each with its own settings | Films and series in one library, set up once |
| A separate request portal (Overseerr and the like) | Requests built in, with quotas and approval |
| A separate indexer manager | Indexers built in: four ready-made, plus Torznab, Newznab and Cardigann |
| A separate dashboard for your other services | A Home page that can show them, with health badges |
| Another program to play what you have | A player in the browser, which can start a film while it is still downloading |
| Quality profiles and custom formats to learn | Five quality presets with plain names |
| A sign-in for each app | One sign-in, four roles, two-factor and OpenID Connect |

Coming from those apps? [[Moving from Radarr and Sonarr]] brings a library across without moving a file, and lets tools written for Radarr, Sonarr or Overseerr talk to Marrow instead.

## Start here

1. [[Installing]]: pick the download for your machine and get Marrow running.
2. [[First Run]]: the wizard, a TMDB key, a download client and an indexer.
3. [[Quality Presets]]: choose what counts as good enough.

## All pages

**Getting started**

- [[Installing]]: Docker, Windows, Mac, Linux packages, systemd.
- [[First Run]]: from an empty install to the first film arriving.
- [[Moving from Radarr and Sonarr]]: importers, folder scans, compatibility addresses.
- [[Updating]]: the steps for each system, and going back.

**Using Marrow**

- [[Browsing and Adding Titles]]: Films, Series, Discover, Wanted, the Calendar and a title's page.
- [[Watching and the Player]]: resuming, watched marks, shortcuts, and watching while it downloads.
- [[Trakt]]: keeping what you have watched in step with Trakt.
- [[Requests and Users]]: roles, quotas, approval, sign-in methods, API keys.
- [[Activity and History]]: the download queue, what has happened, and blocked releases.

**Setting it up your way**

- [[Quality Presets]]: how a release is chosen, and the five built-in presets.
- [[Indexers and Download Clients]]: where Marrow looks, and what does the downloading.
- [[Library and Storage]]: folders, file naming, imports, subtitles, media servers, import lists, the trash.
- [[Remote Access]]: Cloudflare Tunnel and reverse proxies.

**Looking after it**

- [[Configuration]]: environment variables, the data folder, `marrowctl`.
- [[Backups and Restoring]]: schedules, restoring, moving to another machine.
- [[Privacy]]: what leaves your machine, and when.
- [[Security]]: how sign-in, secrets and outbound requests are handled.
- [[Troubleshooting]]: the problems people meet first, and the fix for each.
- [[Known Limits]]: what this version does not do.

**Working on Marrow**

- [[Development]]: building, testing, the eight CI gates, conventions, database rules.
- [[Releasing]]: how a version is published for every system at once.

## At a glance

| | |
| --- | --- |
| Address | `http://localhost:7373` |
| Docker image | `ghcr.io/usersaynoso/marrow` (Intel/AMD and ARM), public |
| Downloads | [Releases page](https://github.com/usersaynoso/Marrow/releases) |
| Source | [github.com/usersaynoso/Marrow](https://github.com/usersaynoso/Marrow) |
| Database | SQLite, in one data folder |
| Media types | Films and series |

Marrow looks titles up with your own TMDB API key, and optionally a TVDB key. Marrow uses Trakt but is not endorsed or certified by Trakt. This product uses the TMDB API but is not endorsed or certified by TMDB.
