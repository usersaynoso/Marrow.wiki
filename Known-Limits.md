# Known Limits

Decisions taken for version 0.1, and things that are not done yet.

## By design

- **SQLite only.** The database layer is kept behind an adapter, but PostgreSQL is not supported.
- **No re-encoding.** The player plays files the browser can decode, and repackages others (for example MKV to HLS) without touching the video. A file whose video or audio codec the browser cannot play is handed to Plex, Jellyfin or Emby with a direct link. See [[Library and Storage]].
- **Your own metadata keys.** Marrow uses your TMDB key, and optionally a TVDB key. There is no shared key or proxy service.
- **Four kinds of storage:** this server's disks, S3-compatible services, SFTP and WebDAV. Google Drive and others are planned for a later version.
- **Films and series only.** Music is not in 0.1. The database has placeholders for it, and nothing shows in the interface.

## Not done

- **Trakt** covers what has been watched and nothing else: not ratings, watchlists, collections or what is playing now. A copy built from the source code has no Trakt ([[Trakt]]).
- **Archives are not unpacked.** A download that arrives as RAR or ZIP files is quarantined for you to deal with. Most download clients can unpack for you ([[Indexers and Download Clients]]).
- **Seeking in repackaged playback** by dragging the bar only reaches as far as ffmpeg has got. The number keys go further. Direct playback seeks freely.
- **Watching a download before it has finished** works with qBittorrent and NZBGet only, and not on Windows. You can skip only as far as the download has got, and there are no subtitles until the file is in the library. Marrow must be able to read the folder for unfinished downloads. With NZBGet, some releases have to finish first ([[Watching and the Player]]).
- **A file holding several episodes** is recorded once per episode, pointing at the same file.
- **File names on encrypted remote storage are not encrypted,** only file contents.
- **Changing a title's library folder does not move its existing files.** New downloads go to the new folder.
- **Restoring a backup is a command-line job,** not a button ([[Backups and Restoring]]). Going back to an older version needs the same command ([[Updating]]).
- **Marrow does not update itself.** It tells you when there is a new version.
- **The compatibility addresses** for Radarr, Sonarr and Overseerr cover a common subset of those APIs ([[Moving from Radarr and Sonarr]]).

## Tested against stand-ins, not the real thing

The automated tests exercise each integration against a mock that behaves as its documentation says. These have **not** been run against a live service, so expect teething troubles and please [report them](https://github.com/usersaynoso/Marrow/issues):

- Storage: Amazon S3, Backblaze B2, Cloudflare R2, Wasabi and real SFTP and WebDAV servers (the tests use in-process servers).
- Media servers: Plex, Jellyfin, Emby.
- Download clients: qBittorrent, Transmission, Deluge, rTorrent, SABnzbd, NZBGet.
- Indexers: live Torznab and Newznab servers, real Cardigann definitions, FlareSolverr.
- Notifications: Discord, Telegram, Slack, Pushover, ntfy, Gotify.
- Subtitles: OpenSubtitles.
- Cloudflare Tunnel against Cloudflare itself (the tests use a stand-in for cloudflared).
- Sign-in with a real OpenID Connect provider.
- Importing from a live Radarr or Sonarr.
- Watching a download before it has finished, against a live qBittorrent or NZBGet.
- Trakt: connecting with a code, renewing the connection, and reading and changing a real history.

## Platforms

- Linux and macOS are the supported platforms. The Linux packages and the Docker image are built by the release workflow; the image has not been built or run on the development machine.
- The Windows build compiles but has not been run. Treat it as experimental ([[Installing]]).
- The browser tests run in Chromium only. Safari and the iPhone have not been tested.
- Neither the Windows installer nor the Mac app is signed, so each warns the first time it is opened.

## Related

- [[Troubleshooting]]
- [[Security]]
- [[Home]]
