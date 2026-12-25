# Troubleshooting

Start with **Settings, Health**. It checks everything Marrow depends on and says in plain words what is wrong. The same checks run from the command line, which helps when the interface will not open:

```bash
marrowctl doctor
```

In a container: `docker exec marrow marrowctl doctor`. For more detail in the log, set `MARROW_LOG_LEVEL=debug` ([[Configuration]]). Where the log is on each system is in [[Installing]].

## Getting in

### The first-run wizard will not open from another computer

The wizard only answers from the machine Marrow runs on. Start Marrow with `MARROW_SETUP_TOKEN` and type the same token into the wizard: [[First Run]].

### I am locked out

On the server:

```bash
marrowctl auth reset
```

That gives the first admin a new password and removes two-factor. Add `--disable-sso` if single sign-on is what is keeping you out. See [[Configuration]].

### macOS will not open the app

The app is not signed by Apple. Open System Settings, Privacy & Security, scroll to the message about Marrow and choose **Open Anyway**.

### "Windows protected your PC"

The installer is not signed. Choose **More info**, then **Run anyway**.

### There is no tray icon on Linux

GNOME has no system tray of its own. Add the "AppIndicator and KStatusNotifierItem Support" extension, or do without the icon: Marrow runs the same either way.

### Marrow is running but I cannot see it

Without the icon, Marrow keeps running out of sight. Open it again from your applications and it comes up in the browser, or go to `http://localhost:7373`.

### Keys do nothing, or do something I did not want

Keyboard shortcuts can be switched on and off under Settings, Account, Keyboard. The choice is kept in each browser.

## Installing and updating

### I pulled the new image but Marrow is still the old version

A running container does not change when a new image is fetched. It has to be made again, not just restarted: see [[Updating]].

### Docker refuses to pull the image

Until version 0.1.7 the image was private. It is public now and needs no sign-in. Use `latest`, or a version you find on the [releases page](https://github.com/usersaynoso/Marrow/releases).

### An update failed and Marrow stopped

Your database is as it was before. Read the message in the log. The usual cause is a full disk: free some space and start Marrow again. If not, install the version you had before, which still works ([[Updating]]).

### Marrow says a newer version has changed the database

You have started an older version on a database that a newer one has updated. Nothing has been changed. Install the newer version again, or restore the copy named in the message: [[Updating]] has the command.

### Marrow says there is no stable release

Every release so far is a pre-release. Under Settings, About, check that **Releases to follow** says **Beta**, which is what Marrow uses unless someone chose **Stable**. Versions before 0.1.8 started on Stable, which has nothing in it yet.

## Finding and downloading

### A search finds nothing, or rejects everything

Open the title's page and search by hand. Each candidate shows its score and, if rejected, the reason. The usual causes:

- every release is over the preset's size cap: choose a roomier preset;
- nothing is on the preset's quality ladder: a 2160p preset will not take a 720p release;
- the audio preference wants a language no release has;
- the torrents have no seeders.

[[Quality Presets]] explains each step.

### A download finished but never reached the library

- **Marrow cannot see the file.** The client and Marrow see the downloads folder under different paths. Add one under Settings, Download clients, **Remote path mappings** ([[Indexers and Download Clients]]).
- **It arrived as RAR or ZIP files.** Marrow does not unpack archives and quarantines them. Turn on unpacking in your download client.
- **It was quarantined as doubtful.** Under Activity, Queue it says **Needs a look**, and why. Import it anyway, or block it and look for another ([[Activity and History]]).
- **The `marrow` user cannot write to the library.** With a Linux package, give the `marrow` user write access to your library folders. With Docker, match `--user` (or `PUID` and `PGID`) to the owner of your media.

### Imports use twice the disk space

Hardlinks only work within one filesystem and one mount. If the downloads folder and the library are on separate mounts, Marrow copies instead. Put both under one parent and give the download client the same mount ([[Installing]]). On Windows, both must be on the same NTFS volume.

### Radarr or Sonarr and Marrow both download the same thing

After moving in, stop the old apps or turn off their monitoring ([[Moving from Radarr and Sonarr]]).

### Something is missing but Marrow is not looking for it

It is probably not monitored. On the Films or Series page, choose **Unmonitored** to see which titles are not, and monitor the ones you want ([[Browsing and Adding Titles]]).

### Marrow keeps fetching the same bad file

When you delete it, leave **Never grab this release again, and look for another** ticked ([[Activity and History]]).

## Playing

### A file will not play in the browser

Marrow never re-encodes. If the browser cannot decode the video or audio codec, use the link to Plex, Jellyfin or Emby on the title's page. If the container is the problem (an MKV, say), Marrow repackages it, which needs ffmpeg: install it, or set `MARROW_FFMPEG` and `MARROW_FFPROBE`.

### I cannot seek forward

While a file is being repackaged, dragging the bar only reaches as far as ffmpeg has got. The number keys go further: 5 jumps to half way. While a film is still downloading, you can only go as far as the download has got.

### Watch now does not start

The page says why. The usual reasons:

- the download client is not qBittorrent or NZBGet, or Marrow runs on Windows: wait for the download to finish;
- Marrow cannot read the folder for unfinished downloads;
- NZBGet has DirectUnpack and DirectWrite switched off;
- ffmpeg is not installed, or the disk is nearly full;
- your browser cannot play that kind of video or sound.

[[Watching and the Player]] explains each.

### Trakt has stopped syncing

Look at Settings, Account, Trakt. **Needs reconnecting** means you should press **Connect again**. If it is asking about marks to take off, answer the question. If Trakt is missing altogether, an admin has switched it off, or your copy of Marrow was built from the source code: see [[Trakt]].

## Behind a proxy

### The page loads but never updates, or playback stutters

The interface uses Server-Sent Events at `/api/v1/events`, and playback uses range requests. Let the proxy pass long-lived connections; with nginx, turn off `proxy_buffering` for Marrow ([[Remote Access]]).

### Single sign-on redirects to the wrong address

Set `MARROW_BASE_URL` to the public address.

### People on the LAN are asked to sign in through the proxy

That is intended. A request arriving with forwarding headers is only treated as local when it came from a proxy on the Trusted proxy CIDRs list ([[Security]]).

## Secrets and backups

### After a restore, every saved password and API key is gone

The backup was restored without its encryption key. Put the original `master.key` back in the data folder, or type the secrets in again ([[Backups and Restoring]]).

### The restore refuses to run

It will not run while a server is answering on Marrow's address, and it refuses an archive made by a newer version. Stop Marrow first; update Marrow if the archive is newer.

## Still stuck

Check [[Known Limits]], then [open an issue](https://github.com/usersaynoso/Marrow/issues) saying what you did, what you expected and what happened. Report security problems privately: see [[Security]].
