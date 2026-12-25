# First Run

From a fresh install to the first film arriving. Allow about ten minutes. If Marrow is not installed yet, see [[Installing]].

## 1. Open Marrow

Open `http://localhost:7373` on the machine Marrow runs on.

### Setting up from another computer

The first-run wizard only answers from the machine Marrow runs on. For a server with no screen, or a container, start Marrow with a setup token and type the same token into the wizard:

```bash
MARROW_SETUP_TOKEN=choose-something-long ./marrow
```

With Docker, add `-e MARROW_SETUP_TOKEN=choose-something-long` to the `docker run` command. Remove the token once the admin account exists. It is not used again.

## 2. Follow the wizard

The wizard creates your admin account: a user name and a password. Until it is done, nothing else works. A setup token goes under **Advanced**.

It also offers **Trust my home network**, which skips sign-in for devices on the same LAN. Everyone on your network then has the same access as you, settings included. It is off unless you turn it on, and it never applies to visitors arriving through a tunnel or reverse proxy. [[Security]] explains exactly what it trusts.

## 3. Add a TMDB key

Marrow looks titles up with your own key. Get a free one from [TMDB](https://www.themoviedb.org/settings/api) and paste it in under Settings, Metadata. A TVDB key is optional. There is no shared key or proxy service.

## 4. Add your library folders

Settings, Storage and folders. Add one folder for films and one for series: where your files are now, or where you want them to go. [[Library and Storage]] explains the choices for naming files.

Already have files there? [[Moving from Radarr and Sonarr]] shows how to take them on without moving them.

## 5. Add a download client

Settings, Download clients. Marrow works with qBittorrent, Transmission, Deluge, rTorrent, SABnzbd, NZBGet and a watch folder. See [[Indexers and Download Clients]].

Before you go on, check one thing: Marrow and the download client should see the downloads folder and the library on the **same filesystem**. That is what lets a finished torrent be hardlinked into the library, taking no extra space while it seeds. [[Library and Storage]] has the detail.

## 6. Add an indexer

Settings, Indexers. Four public indexers are ready-made and take one click. Torznab, Newznab and Cardigann definitions work too.

## 7. Add a film

Type a title into the search box in the side menu. Titles you already have come first; anything else can be added with one click. Choose a quality preset when you add it ([[Quality Presets]] explains the five), and Marrow starts looking.

Each poster then says where the title stands: such as available, wanted or downloading.

## What to set up next

| If you want | Go to | Read |
| --- | --- | --- |
| Family and friends to ask for titles | Settings, Users and Settings, Requests | [[Requests and Users]] |
| Plex, Jellyfin or Emby told when something arrives | Settings, Media servers | [[Library and Storage]] |
| Subtitles fetched for you | Settings, Subtitles | [[Library and Storage]] |
| Marrow reachable from outside the house | Settings, Remote access | [[Remote Access]] |
| A message when a download lands or fails | Settings, Notifications | [[Requests and Users]] |
| Your watched films and episodes in step with Trakt | Settings, Account | [[Trakt]] |
| Your existing Radarr or Sonarr library | Settings, Bring a library across | [[Moving from Radarr and Sonarr]] |
| Backups kept somewhere safe | Settings, Backups | [[Backups and Restoring]] |

## A tour of the screens

- **Home.** What you are part-way through watching, what is downloading, what is coming up and what is new. It can also show links to your other services.
- **Films and Series.** The library, as posters or a table, with filters and sorting.
- **A title's page.** Play it, search for it, pick a release by hand, change its quality preset, or stop monitoring it.
- **Calendar.** What is coming out, with a feed for your calendar app.
- **Discover.** What is popular and new, to add with one click.
- **Requests.** What people have asked for, and approving it.
- **Activity.** The download queue, the history and the blocklist.
- **Wanted.** What Marrow is still looking for.
- **Settings.** Everything else. Settings, Health checks everything Marrow depends on, and is the first place to look when something is wrong ([[Troubleshooting]]).

[[Browsing and Adding Titles]], [[Watching and the Player]] and [[Activity and History]] go through them in more detail.

Every screen comes in light and dark. Marrow follows your system setting unless you choose one under Settings, Account.

## Related

- [[Installing]]
- [[Updating]]
- [[Privacy]]: what leaves your machine, and when.
