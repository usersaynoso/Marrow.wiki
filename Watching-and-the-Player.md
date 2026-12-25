# Watching and the Player

Marrow has its own player, in the browser. It remembers where you were, what you have watched, and can start a film while it is still downloading.

## Playing something

Press **Play** on a film's page, or the play button beside an episode. If you were part-way through a film, the button says **Resume from** and the time. Otherwise, when there is a place to go back to, the player asks: **Resume from** that time, or **Start again**.

Marrow notes your place every ten seconds, when you pause and when you leave. The first minute does not count as having started.

**Continue watching** on the Home page lists what you are part-way through, latest first. The tick on a title marks it as watched. The cross forgets where you were and leaves the rest alone.

## Watched marks

- A film or episode counts as watched when you reach the last twentieth of it, which is usually the credits.
- You can also set marks by hand: **Mark as watched** on a film, the tick beside an episode, or the double tick on a season, which marks the episodes that have aired.
- Marks belong to you. Each person using Marrow has their own, and nobody else sees them inside Marrow.
- Marks are kept against the title, not the file. They stay when a file is replaced or deleted.

Marrow can keep these marks in step with a Trakt account: see [[Trakt]].

## Series

The player has **Previous episode** and **Next episode** buttons. At the end of an episode a card counts down ten seconds to the next one. Choose **Play now** to skip the wait, or **Cancel** to stop there.

## Controls

- **Speed:** from 0.5 to 2 times.
- **Picture-in-picture,** where your browser offers it.
- **Audio track,** when the file has more than one.
- **Subtitles.** If they are out of step, **-0.5 s** and **+0.5 s** move them. These two are shown to editors and admins while subtitles are on, because the change is saved for everyone.
- **Full screen.**

Your browser remembers the volume, the speed, and the audio and subtitle languages you chose.

## Keyboard shortcuts

| Key | Does |
| --- | --- |
| Space or K | Play or pause |
| Left or J | Back 10 seconds |
| Right or L | On 10 seconds |
| Up, Down | Volume |
| M | Sound on or off |
| F | Full screen |
| C | Subtitles on or off |
| 0 to 9 | Jump to that tenth of the film |
| < and > | Slower, faster |
| N | Next episode |
| ? | Show the list |

Elsewhere in Marrow: `/` goes to the filter box on the Films and Series pages, the left and right arrows move the Calendar, and editors have E, M and R on a title's page ([[Browsing and Adding Titles]]).

Shortcuts do nothing while you are typing in a box. To switch them all off, go to Settings, Account, Keyboard and turn off **Keyboard shortcuts**. The choice is kept in that browser only.

## What will play

Marrow never re-encodes a video. There are three cases:

| The file | What happens |
| --- | --- |
| The browser can read it as it is | It plays directly, and you can skip anywhere. |
| The browser knows the video and audio, but not the kind of file (an MKV, say) | Marrow repackages it as you watch, using ffmpeg. The picture is not touched. |
| The browser cannot play the video or audio | Marrow says **This one will not play in the browser**, and offers to open it in Plex, Jellyfin or Emby if you have added one, or to download it. |

While a file is being repackaged, you can drag the bar only as far as the repackaging has got. The number keys go further: Marrow starts repackaging from there.

A file on remote storage may cost money to read. Marrow asks before it plays one that might.

## Watching while it downloads

You do not have to wait for a download to finish. Press **Watch now**, which is:

- on each download under Activity, Queue;
- on a title's page while something is downloading for it.

It needs the editor or admin role. Marrow asks the download client for the start of the video first, shows how much has arrived, and plays as soon as it can. A paused download is resumed.

- If you catch up with the download, the video waits and then carries on. If it arrives more slowly than it plays, the page says so, and about how long to leave it.
- You can skip only as far as the download has got.
- When the download finishes and is imported, playback carries on. A button opens the copy in your library at the same place.
- If a download holds several episodes, you choose one. If Marrow cannot tell which file is that episode, it says so and lets you pick. It never plays a different one instead.
- If the download is cancelled, playback stops and says why.

### Which downloads

| Download client | Before it has finished | Once it has finished |
| --- | --- | --- |
| qBittorrent | Yes | Yes |
| NZBGet | Yes, with the settings below | Yes |
| Transmission, Deluge, rTorrent, SABnzbd, a watch folder | No | Yes |

On **Windows**, a download can only be watched once it has finished.

### What it needs

- **Marrow must be able to read the folder for unfinished downloads,** not only the finished ones. For qBittorrent that is the save folder, and "Keep incomplete torrents in" if you use it. For NZBGet it is `InterDir`, or `DestDir` if `InterDir` is empty. With Docker, mount that folder into Marrow's container too. If the paths differ, add a path mapping ([[Indexers and Download Clients]]).
- **With NZBGet, DirectUnpack or DirectWrite must be on.** DirectUnpack is for releases packed as RAR files, DirectWrite for the rest. Some releases still have to finish first.
- **ffmpeg,** which the Docker image includes ([[Installing]]). Without it only an MP4 or WebM can be tried.
- **Some free disk space.** Marrow keeps a second copy of what has arrived in its cache folder while you watch, and clears it afterwards. If the disk would get too full, it does not start, and says so. It cannot check this on Windows.

Subtitles are not shown until the file is in the library.

There is also a way for other players to read an unfinished download. It is described in [docs/watching.md](https://github.com/usersaynoso/Marrow/blob/main/docs/watching.md).

## Limits to know about

- The player is tested automatically in Chromium only. Safari and the iPhone have not been tested.
- Watching an unfinished download has been tested against stand-ins for qBittorrent and NZBGet, not the real programs.

## Related

- [[Trakt]]: keeping watched marks in step with Trakt.
- [[Activity and History]]: the download queue.
- [[Troubleshooting]]: when something will not play.
- [[Known Limits]]
