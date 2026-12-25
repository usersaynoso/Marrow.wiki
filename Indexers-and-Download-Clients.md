# Indexers and Download Clients

Indexers are where Marrow looks for releases. Download clients do the downloading. Marrow sits between the two: it searches, chooses a release by your [[Quality Presets]], hands it to a client, and files the result in your library.

There is no separate indexer manager to run. What Prowlarr or Jackett do for Radarr and Sonarr is built in.

## Indexers

Settings, Indexers.

![Indexers](https://raw.githubusercontent.com/usersaynoso/Marrow/main/docs/screenshots/indexers-light.jpg)

| Kind | What it is |
| --- | --- |
| Ready-made | The Pirate Bay, YTS, LimeTorrents and Torrents-CSV. One click each, nothing to fill in. |
| Torznab | The standard torrent indexer protocol. Give the address and API key. This is also how to use an indexer manager you already run. |
| Newznab | The same for Usenet indexers. |
| Cardigann | Definition files describing a site, in the format used by Prowlarr and Jackett. |

Cardigann indexers that sit behind a browser check can be reached through FlareSolverr.

Passwords and API keys for indexers are encrypted in the database and never shown again once saved ([[Security]]).

## Download clients

Settings, Download clients.

| Client | For |
| --- | --- |
| qBittorrent | Torrents |
| Transmission | Torrents |
| Deluge | Torrents |
| rTorrent | Torrents |
| SABnzbd | Usenet |
| NZBGet | Usenet |
| Watch folder (blackhole) | Any client that watches a folder: Marrow drops the torrent or NZB file there |

### Paths: the one thing to get right

Marrow has to find the finished download in the place the client says it is. Two rules:

1. **Same filesystem.** Keep the downloads folder and the library on one filesystem (with Docker, under one mount shared by both containers). Finished torrents are then hardlinked into the library: the file appears in both places and takes space once, so the torrent can carry on seeding. Across filesystems Marrow has to copy, which uses twice the space while the torrent seeds.
2. **Same path.** If the client and Marrow see the folder under different paths, as often happens with containers, add one under **Remote path mappings**, on the same page. That section appears once you have added a client.

Usenet downloads are moved into the library, not hardlinked, since there is nothing to seed.

To watch a film while it is still downloading, Marrow must also be able to read the folder for unfinished downloads. This works with qBittorrent and NZBGet: see [[Watching and the Player]].

### What Marrow touches

Marrow gives its downloads the category `marrow` in the client, unless you change it. It leaves everything else in the client alone.

### Rules

These apply to every client. They are under **Rules** on the same page.

| Rule | To begin with |
| --- | --- |
| Give up on a stalled torrent after (minutes) | 360 |
| Replacement attempts | 3 |
| Search again every (hours) | 12 |
| Minimum seeders | 1 |
| Usenet retention (days) | 0, which means no limit |
| Remove downloads from the client once imported | Off |

## When a download goes wrong

- **Stalled downloads** are noticed, blocklisted and replaced with the next best release.
- **Bad downloads** (a fake, a sample, the wrong thing) are blocklisted and replaced the same way.
- **Doubtful downloads** are set aside in quarantine for you to decide on. That includes anything that arrives as RAR or ZIP files, because Marrow does not unpack archives. Most download clients can unpack for you: turn that on in the client.

A monitored title whose release you block is searched for again. The queue, the history and the blocklist are on the Activity page: see [[Activity and History]].

## Searching

- **Automatic.** Marrow searches for a title when you add it, and keeps looking on a schedule for anything that is monitored and missing. It also reads new releases from your indexers as they appear. Background jobs and when they next run are under Settings, Tasks.
- **By hand.** On a title's page, press **Choose a release** and pick one yourself. Each candidate shows its score and, if it was rejected, why.

## Tested against stand-ins

The automated tests run each client and indexer type against a mock that behaves as its documentation says. They have not all been run against the live thing, so expect teething troubles and please [report them](https://github.com/usersaynoso/Marrow/issues). See [[Known Limits]].

## Related

- [[Quality Presets]]: how a release is chosen.
- [[Activity and History]]: pausing, retrying and blocking downloads.
- [[Library and Storage]]: what happens after the download.
- [[Troubleshooting]]: downloads that never import, and searches that find nothing.
