# Quality Presets

A quality preset says what counts as good enough for a title, and which release wins when there are several. It does the job of quality profiles and custom formats in Radarr and Sonarr, with far less to learn.

Presets are under Settings, Quality presets. Each film and series has one, chosen when you add it and changeable on its page.

![Quality presets](https://raw.githubusercontent.com/usersaynoso/Marrow/main/docs/screenshots/presets-light.jpg)

## The five built-in presets

| Preset | Accepts, from least to most wanted | Size cap | Upgrades | Among equals, prefers |
| --- | --- | --- | --- | --- |
| **1080p - Smallest File** | 1080p WEBRip, WEB-DL, Blu-ray | 3 GB an hour | No | The smallest file, efficient video and audio codecs, a healthy download |
| **1080p - Balanced** | 720p WEB-DL, then 1080p HDTV, WEBRip, WEB-DL, Blu-ray | 6 GB an hour | Yes | Efficient video and audio codecs, a healthy download |
| **2160p - Best Quality** | 1080p Blu-ray, then 2160p WEBRip, WEB-DL, Blu-ray, Remux | 30 GB an hour | Yes | The largest file, a healthy download |
| **720p - Data Saver** | 720p HDTV, WEBRip, WEB-DL, Blu-ray | 1.2 GB an hour | No | The smallest file, efficient video and audio codecs, a healthy download |
| **Any - First Match** | Anything | None | No | A healthy download |

The built-in presets are ordinary presets: you can edit them, or copy one and change the copy. A built-in preset you delete does not come back.

## How a release is chosen

Marrow reads each release's name to work out its resolution, source, codecs, languages and group, then goes through these steps.

### 1. Hard blocks

A release is thrown out at once if it is any of these. All are on by default, and each can be turned off per preset.

| Block | Rejects |
| --- | --- |
| Cam | Recordings made in a cinema |
| Telesync | Cinema recordings with a separate audio source |
| Screener | Preview copies |
| Passworded | Archives that need a password |
| Fakes | Releases that are not what they claim to be |
| Dead | Torrents with no seeders |
| Hardsub | Subtitles burnt into the picture |

### 2. The size cap

The cap is a rate, in gigabytes per hour of running time, not a fixed size. So a three-hour film is allowed twice the size of a ninety-minute one, and a 45-minute episode is held to the same standard as a film. Anything over the cap is rejected.

### 3. The quality ladder

The ladder is the list of resolution and source pairs the preset accepts, in order from least to most wanted. A release that is not on the ladder is rejected. One higher up the ladder beats one lower down.

### 4. Audio and language

Each preset has an audio preference and a preferred language:

| Preference | Means |
| --- | --- |
| Original | The original-language track is required. This is the default. |
| Preferred dub | The preferred language is required. |
| Multi-audio | A release with several audio tracks is required. |
| Fall back to original | The preferred language if there is one, otherwise the original. |

### 5. Health

A torrent with very few seeders is marked down, and so is an old Usenet post. An unverified upload with almost no seeders is rejected outright.

### 6. Tie-breakers

Among releases on the same rung, the preset's tie-breakers decide: file size (smallest, largest, or not considered), efficient video codecs (AV1 and HEVC), efficient audio codecs (Opus, AAC and E-AC3), download health, and a list of release groups you trust. A group on the **Groups to avoid** list is always rejected.

## Upgrades

A preset with **Keep upgrading** on keeps looking after the first copy arrives, and replaces it when something higher up the ladder appears. **Stop upgrading at** is the rung at which it stops: once a title has a copy at that rung or above, Marrow is satisfied.

**Replace with a smaller copy** saves space instead. When it is on, a file is swapped for a copy of the same quality that is at least a fifth smaller. Marrow looks about once a week for each monitored title, and whenever you search for a better copy yourself.

The file that was replaced goes to the trash, not straight off the disk ([[Library and Storage]]).

## Seeing why

On a title's page, **Choose a release** lets you see every candidate with its score and, for a rejected one, the reason. That is the quickest way to learn why Marrow chose what it chose, or why it will not take the release you expected. **Try this preset**, in the preset itself, tests a release name you type in.

## Coming from Radarr or Sonarr

Quality profiles and custom formats are not brought across. Pick the preset closest to what you had for the imported titles: see [[Moving from Radarr and Sonarr]]. Tools that ask Marrow's compatibility addresses for "quality profiles" are given the presets.

## Related

- [[Indexers and Download Clients]]: where the candidates come from.
- [[Library and Storage]]: what happens once a release has downloaded.
- [[Troubleshooting]]: when nothing is found.
