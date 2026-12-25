# Moving from Radarr and Sonarr

Marrow can take on an existing library without moving a single file. Everything here is under Settings, **Bring a library across**.

## What changes

| In Radarr and Sonarr | In Marrow |
| --- | --- |
| Two apps, two libraries | One app, films and series together |
| Quality profiles and custom formats | [[Quality Presets]] |
| Prowlarr or Jackett for indexers | Indexers built in ([[Indexers and Download Clients]]) |
| Overseerr or similar for requests | Requests built in ([[Requests and Users]]) |
| Root folders | Library folders ([[Library and Storage]]) |

## Before you start

1. Add a TMDB key under Settings, Metadata.
2. Add your existing library folders under Settings, Storage and folders: one for films, one for series. Use the folders your files are already in.

## From Radarr or Sonarr

Give Marrow the address and API key of the other app (Settings, General in Radarr or Sonarr). **Look first** shows what it would do without changing anything.

Marrow brings across:

- every film or series, matched by its TMDB or TVDB id;
- whether each is monitored, and for series which seasons and episodes are;
- the files each already has, left exactly where they are.

It does not bring across quality profiles, custom formats, indexers or download clients. Choose a Marrow quality preset for the imported titles and set indexers and clients up afresh: there are far fewer settings to get right.

You can bring only the monitored titles, or leave the files out: the switches are **Only monitored titles** and **Take on the files they already have**.

Nothing is changed in Radarr or Sonarr. **Stop them, or turn off their monitoring, once Marrow has taken over, or the two will both download the same things.**

### When the paths differ

If the other app runs in a container, it may see your library at a different path from Marrow: Radarr says `/movies/Alien (1979)` where Marrow sees `/mnt/media/Films/Alien (1979)`. Open **Paths look different in the other app** and give both. The preview says how many titles' files it can find; adjust until that is all of them.

A title whose files cannot be found, or are outside every library folder, is still added, without its files. Run a folder scan afterwards to pick them up.

## From a folder

For a library that was never in Radarr or Sonarr, or to pick up stragglers, scan a library folder. **Look first** works here too. Each title needs its own folder named after it, such as `The Matrix (1999)`. A year in the name helps; an id in the name, as Plex and Jellyfin understand it (`{tmdb-603}`, `[tvdbid-371980]`), makes the match certain.

Marrow only takes a match it is sure of: the same title, and the same year where the folder gives one. Folders it cannot match are listed with the reason, and left alone. Rename the folder, or add the title by hand and scan again.

For series, episode files are matched by the numbers in their names (`S01E02`, `1x02`, or an air date). Files it cannot place are listed and left alone.

Scanning is safe to repeat. Files Marrow already knows are skipped.

## Tools that talk to Radarr, Sonarr or Overseerr

Request bots, phone apps and dashboards written for those apps can be pointed at Marrow instead. Give the tool one of these in place of the original address, with a Marrow API key as its API key:

| Tool expects | Address |
| --- | --- |
| Radarr | `http://marrow:7373/compat/radarr` |
| Sonarr | `http://marrow:7373/compat/sonarr` |
| Overseerr | `http://marrow:7373/compat/overseerr` |

Marrow answers the parts of each API these tools commonly use:

- **Radarr and Sonarr (API v3):** system status, quality profiles (Marrow's presets), root folders, tags, lookup, listing, adding, updating, deleting, listing episodes and changing whether they are monitored, the queue, and search and refresh commands.
- **Overseerr (API v1):** status, the signed-in user, search, film and series details, listing requests and making one.

It is a subset, not the whole API. A tool that depends on something else (custom formats, release profiles, Overseerr's issue tracker) will not work fully. Compatibility has been tested against Marrow's own test suite, not against each third-party tool.

API keys are made under Settings, Account: see [[Requests and Users]].

## A suggested order

1. Install Marrow beside the old apps ([[Installing]]) and do the [[First Run]].
2. Add library folders, then **Look first**.
3. Fix paths until the preview finds every title's files, then import.
4. Run a folder scan for anything left over.
5. Add indexers and a download client.
6. Turn off monitoring in Radarr and Sonarr.
7. Point your other tools at the compatibility addresses.

## Related

- [[Quality Presets]]
- [[Library and Storage]]
- [[Known Limits]]
