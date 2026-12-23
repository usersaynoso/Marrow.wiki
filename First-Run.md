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

The wizard creates your admin account and asks where your films and series live. Until it is done, nothing else works.

It also offers to **trust your home network**, which skips sign-in for devices on the same LAN. It is off unless you turn it on, and it never applies to visitors arriving through a tunnel or reverse proxy. [[Security]] explains exactly what it trusts.

## 3. Add a TMDB key

Marrow looks titles up with your own key. Get a free one from [TMDB](https://www.themoviedb.org/settings/api) and paste it in under Settings, Metadata. A TVDB key is optional. There is no shared key or proxy service.

## 4. Add a download client

Settings, Download clients. Marrow works with qBittorrent, Transmission, Deluge, rTorrent, SABnzbd, NZBGet and a blackhole folder. See [[Indexers and Download Clients]].

Before you go on, check one thing: Marrow and the download client should see the downloads folder and the library on the **same filesystem**. That is what lets a finished torrent be hardlinked into the library, taking no extra space while it seeds. [[Library and Storage]] has the detail.

## 5. Add an indexer

Settings, Indexers. Four public indexers are ready-made and take one click. Torznab, Newznab and Cardigann definitions work too.

## 6. Add a film

Type a title into the search box in the side menu. Titles you already have come first; anything else can be added with one click. Choose a quality preset when you add it ([[Quality Presets]] explains the five), and Marrow starts looking.

Each poster then says where the title stands: available, wanted, downloading or unmonitored.

## What to set up next

| If you want | Go to | Read |
| --- | --- | --- |
| Family and friends to ask for titles | Settings, Users and Settings, Requests | [[Requests and Users]] |
| Plex, Jellyfin or Emby told when something arrives | Settings, Media servers | [[Library and Storage]] |
| Subtitles fetched for you | Settings, Subtitles | [[Library and Storage]] |
| Marrow reachable from outside the house | Settings, Remote access | [[Remote Access]] |
| A message when a download lands or fails | Settings, Notifications | [[Requests and Users]] |
| Your existing Radarr or Sonarr library | Settings, Bring a library across | [[Moving from Radarr and Sonarr]] |
| Backups kept somewhere safe | Settings, Backups | [[Backups and Restoring]] |

## A tour of the screens

- **Home.** A start page for the whole server: recent additions, plus tiles for your other services with a health badge on each. Tiles are set under Settings, Home tiles.
- **Films and Series.** The library, as posters with a status on each.
- **A title's page.** Search for it, pick a release by hand, change its quality preset, or stop watching for it.
- **Discover.** What is popular and new, to add with one click.
- **Calendar.** What is coming out. It also offers an iCal feed for your calendar app.
- **Wanted.** What Marrow is still looking for.
- **Activity.** The download queue and history.
- **Requests.** What people have asked for, and approving it.
- **Settings.** Everything else. Settings, Health checks everything Marrow depends on, and is the first place to look when something is wrong ([[Troubleshooting]]).

Every screen comes in light and dark. Marrow follows your system setting unless you choose one under Settings, Account.
