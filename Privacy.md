# Privacy

Marrow runs on your own computer or server. There is no Marrow account and no Marrow service in the middle. The people who make Marrow never receive your library, what you watch, your settings or your passwords.

The copy of this page kept with the code, [docs/privacy.md](https://github.com/usersaynoso/Marrow/blob/main/docs/privacy.md), is the one to go by if the two ever differ.

## What Marrow never does

- It sends no usage statistics, crash reports or analytics to anyone.
- It shows no adverts and sells nothing.
- It does not send file names or folder paths to any outside service.

## What Marrow contacts, and why

Each service sees your server's internet address, as any website does, plus what is listed here.

| Service | When | What it is sent |
| --- | --- | --- |
| GitHub | Looking for a newer Marrow, about twice a day | Nothing about you: a plain request for the list of releases |
| TMDB, TVDB | Searching for, adding and refreshing films and series, and showing posters | The titles you search for and the ID numbers of titles in your library |
| Your indexers and download programs | Searching for and fetching releases | The searches Marrow runs |
| OpenSubtitles | Only if you set up subtitles | The titles subtitles are wanted for |
| Notification services (Discord, Slack and others) | Only if you add one | The messages you asked for |
| Your media server (Plex, Jellyfin, Emby) | Only if you add one | Requests to refresh its library |
| Trakt | Only for people who connect their own account | See below |

Some other features also use outside services, and only if you set them up: import lists, remote storage, the Cloudflare Tunnel and OpenID Connect sign-in.

## Trakt

Nothing is sent for anyone who has not connected. Once you connect, Marrow sends Trakt:

- the films and episodes you have marked as watched, by their TMDB, TVDB or IMDb numbers, and when you watched them;
- the ones you unmark;
- Marrow's version number.

With **From Trakt only**, Marrow never changes anything on Trakt. Nothing about what you have watched is sent before you choose a direction.

Marrow reads your watched history and your Trakt user name. It does not send file names, your Marrow user name, ratings, lists, or anything about titles you have not watched.

The keys to the connection are kept encrypted on your machine. Disconnecting removes them from Marrow and deletes nothing on Trakt. You can also withdraw Marrow's access on Trakt's own site. What Trakt does with your history is covered by [its privacy policy](https://trakt.tv/privacy).

## Other people in your household

Whoever runs a copy of Marrow is in charge of it. If you share it, other people's user names, what they have watched and their Trakt connections are stored on your machine and are in its backups. Inside Marrow, each person's watched marks and Trakt connection are private to them.

Deleting a file or a title is recorded in the history with the name of the person who did it, which editors and admins can see ([[Activity and History]]). The audit log, for admins, records sign-ins and changes.

To remove everything, delete Marrow's data folder. [[Installing]] says where it is.

## Related

- [[Security]]: how passwords and keys are stored.
- [[Trakt]]
- [[Backups and Restoring]]
