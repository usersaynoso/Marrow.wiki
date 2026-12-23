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

## Finding and downloading

### A search finds nothing, or rejects everything

Open the title's page and search by hand. Each candidate shows its score and, if rejected, the reason. The usual causes:

- every release is over the preset's size cap: choose a roomier preset;
- nothing is on the preset's quality ladder: a 2160p preset will not take a 720p release;
- the audio preference wants a language no release has;
- the torrents have no seeders.

[[Quality Presets]] explains each step.

### A download finished but never reached the library

- **Marrow cannot see the file.** The client and Marrow see the downloads folder under different paths. Add a path mapping on the download client's settings ([[Indexers and Download Clients]]).
- **It arrived as RAR or ZIP files.** Marrow does not unpack archives and quarantines them. Turn on unpacking in your download client.
- **It was quarantined as doubtful.** Look at the Activity page and decide.
- **The `marrow` user cannot write to the library.** With a Linux package, give the `marrow` user write access to your library folders. With Docker, match `--user` (or `PUID` and `PGID`) to the owner of your media.

### Imports use twice the disk space

Hardlinks only work within one filesystem and one mount. If the downloads folder and the library are on separate mounts, Marrow copies instead. Put both under one parent and give the download client the same mount ([[Installing]]). On Windows, both must be on the same NTFS volume.

### Radarr or Sonarr and Marrow both download the same thing

After moving in, stop the old apps or turn off their monitoring ([[Moving from Radarr and Sonarr]]).

## Playing

### A file will not play in the browser

Marrow never re-encodes. If the browser cannot decode the video or audio codec, use the link to Plex, Jellyfin or Emby on the title's page. If the container is the problem (an MKV, say), Marrow repackages it, which needs ffmpeg: install it, or set `MARROW_FFMPEG` and `MARROW_FFPROBE`.

### I cannot seek forward

In repackaged playback, seeking only reaches as far as ffmpeg has got. Wait, or play it on your media server.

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
