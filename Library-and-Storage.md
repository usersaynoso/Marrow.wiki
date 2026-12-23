# Library and Storage

Where your films and series live, how files are named, how a finished download gets into the library, and what looks after it once it is there.

## Library folders

Settings, Storage and folders. Add at least one folder for films and one for series. Each folder has its own naming layout.

Changing a title's library folder does not move its existing files. New downloads go to the new folder.

## Kinds of storage

| Storage | Notes |
| --- | --- |
| This server's disks | The usual choice. Hardlinks work here. |
| S3-compatible buckets | Amazon S3, Backblaze B2, Cloudflare R2, Wasabi and the like. |
| SFTP | Any server you can reach over SSH. |
| WebDAV | Any WebDAV server. |

Remote storage can encrypt file contents, so the provider holds only ciphertext. File names are not encrypted.

The remote kinds have been tested against in-process servers, not the real services: see [[Known Limits]].

## File naming

Each library folder uses one of five layouts, or a template of your own.

| Layout | A film | An episode |
| --- | --- | --- |
| **Plex and Jellyfin** (recommended, the default) | `Alien (1979)/Alien (1979) [Bluray-1080p]` | `Severance (2022)/Season 01/Severance (2022) - S01E02 - Half Loop [WEBDL-1080p]` |
| **Plex, with IDs** | `Alien (1979) {tmdb-348}/Alien (1979) [Bluray-1080p]` | the same, with the ID on the series folder |
| **Jellyfin and Emby, with IDs** | `Alien (1979) [tmdbid-348]/Alien (1979) - Bluray-1080p` | `Severance (2022) [tmdbid-95396]/Season 01/Severance S01E02 Half Loop` |
| **Minimal** | `Alien (1979)/Alien (1979)` | `Severance/Season 01/Severance - S01E02` |
| **Keep release names** | `Alien (1979)/` then the name it was released with | `Severance (2022)/Season 01/` then the release name |

The layouts with IDs put the TMDB or TVDB number in the folder name, in the form the media server reads, so it never mismatches a title.

### Tokens for your own template

| Token | Becomes |
| --- | --- |
| `{Title}` | The film or series title |
| `{Year}` | Release year, or the year a series began |
| `{Quality}` | Source and resolution, such as `Bluray-1080p` |
| `{Resolution}` | Such as `1080p` |
| `{Source}` | Such as `WEBDL` or `Bluray` |
| `{Codec}` | Video codec, such as `x265` |
| `{Audio}` | Audio codec, such as `EAC3` |
| `{HDR}` | HDR format, when there is one |
| `{Group}` | Release group |
| `{Edition}` | Such as Director's Cut |
| `{Original}` | The release name as downloaded |
| `{TmdbId}`, `{TvdbId}`, `{ImdbId}` | The title's number at each service |
| `{PlexId}` | An ID tag in Plex's form: `{tmdb-603}` |
| `{JellyfinId}` | An ID tag in Jellyfin's form: `[tmdbid-603]` |

For series only:

| Token | Becomes |
| --- | --- |
| `{Season:00}` | Season number, padded |
| `{Episode:00}` | Episode number, padded. A double episode becomes `01-E02` |
| `{EpisodeTitle}` | Episode title |
| `{AirDate}` | Air date, for daily shows |
| `{Absolute:000}` | Absolute episode number, for anime |

## How a download gets into the library

1. The download client reports the download finished.
2. Marrow looks at what arrived. Samples and fakes are filtered out. Anything doubtful, including RAR and ZIP archives, is quarantined for you to decide on.
3. The video is named by the folder's layout.
4. **Torrents are hardlinked**, so the file is in the library and still seeding from the downloads folder, taking space once. This needs both on one filesystem; otherwise Marrow copies. **Usenet downloads are moved.**
5. Your media servers are told, subtitles are fetched, and notifications go out.

Paths that come from releases are cleaned before use, so a download cannot write outside the library.

## The trash

Deleted and replaced files go to the trash first, and are kept for a while before they are removed for good. Settings, Trash (editors and admins) shows what is there and lets you put a file back. Deleting files in bulk needs the admin role.

## Subtitles

Settings, Subtitles. Choose the languages you want; Marrow fetches subtitles that match the release you have, not just the title. OpenSubtitles is the provider. With ffmpeg installed, Marrow can also pull subtitles out of the video file itself.

## Media servers

Settings, Media servers. Plex, Jellyfin and Emby are told to rescan when something arrives, so it shows up without waiting for their own schedule. Marrow also links to the title on your media server, which is how you play a file the built-in player cannot.

## The built-in player

Marrow plays anything your browser can decode. Files in a container the browser cannot read (an MKV, say) are repackaged on the fly with ffmpeg, without touching the video. It never re-encodes: a file whose video or audio codec the browser cannot play is handed to Plex, Jellyfin or Emby with a direct link.

Seeking in repackaged playback only reaches as far as ffmpeg has got. Direct playback seeks freely.

## Import lists

Settings, Import lists. Watchlists that add titles on their own:

| List | Needs |
| --- | --- |
| IMDb | A list ID (`ls…`) or a user's watchlist (`ur…`) |
| TMDB | A list, or one of the built-in feeds: popular, trending, upcoming |
| Trakt | A client ID, a user name, and their watchlist or a named list |
| Plex watchlist | A Plex token |
| RSS | A feed address |

The same page keeps a list of titles to keep out, so a list cannot keep adding back something you removed.

## Calendar, Wanted and the mass editor

- **Calendar** shows what is coming out. Its iCal feed lets a calendar app subscribe. The feed's address contains a long random token, since calendar apps cannot sign in; an admin can replace it if it leaks ([[Security]]).
- **Wanted** lists what Marrow is still looking for.
- **The mass editor** on the Films and Series pages changes many titles at once: preset, folder, monitoring, or removal.

## Related

- [[Quality Presets]]: which release is fetched in the first place.
- [[Indexers and Download Clients]]: paths and hardlinks from the client's side.
- [[Moving from Radarr and Sonarr]]: taking on a library that already exists.
- [[Backups and Restoring]]: backups hold the database, not your media.
