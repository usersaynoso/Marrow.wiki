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

Indexers that sit behind a browser check can be reached through FlareSolverr.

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
| Blackhole folder | Any client that watches a folder: Marrow drops the torrent or NZB file there |

### Paths: the one thing to get right

Marrow has to find the finished download in the place the client says it is. Two rules:

1. **Same filesystem.** Keep the downloads folder and the library on one filesystem (with Docker, under one mount shared by both containers). Finished torrents are then hardlinked into the library: the file appears in both places and takes space once, so the torrent can carry on seeding. Across filesystems Marrow has to copy, which uses twice the space while the torrent seeds.
2. **Same path.** If the client and Marrow see the folder under different paths, as often happens with containers, add a path mapping on the download client's settings.

Usenet downloads are moved into the library, not hardlinked, since there is nothing to seed.

## When a download goes wrong

- **Stalled downloads** are noticed, blocklisted and replaced with the next best release.
- **Bad downloads** (a fake, a sample, the wrong thing) are blocklisted and replaced the same way.
- **Doubtful downloads** are set aside in quarantine for you to decide on. That includes anything that arrives as RAR or ZIP files, because Marrow does not unpack archives. Most download clients can unpack for you: turn that on in the client.

The queue and its history are on the Activity page.

## Searching

- **Automatic.** Marrow searches for a title when you add it, and keeps looking on a schedule for anything on the Wanted list. Background jobs and when they next run are under Settings, Tasks.
- **By hand.** On a title's page, search and pick a release yourself. Each candidate shows its score and, if it was rejected, why.

## Tested against stand-ins

The automated tests run each client and indexer type against a mock that behaves as its documentation says. They have not all been run against the live thing, so expect teething troubles and please [report them](https://github.com/usersaynoso/Marrow/issues). See [[Known Limits]].

## Related

- [[Quality Presets]]: how a release is chosen.
- [[Library and Storage]]: what happens after the download.
- [[Troubleshooting]]: downloads that never import, and searches that find nothing.
