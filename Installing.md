# Installing

Marrow is a single program with the web interface built in. It listens on port 7373 and keeps its database, encryption key, backups and caches in one data folder.

Once it is running, carry on with [[First Run]].

## Pick your download

Every release is published for all of these at once, on the [releases page](https://github.com/usersaynoso/Marrow/releases).

| Your system | What to download |
| --- | --- |
| Docker (any system, Intel or ARM) | Nothing: use the image `ghcr.io/usersaynoso/marrow` |
| Windows | `Marrow-…-Windows-64-bit-Setup.exe` |
| Mac, Apple silicon (M1 and later) | `Marrow-…-macOS-Apple-Silicon.dmg` |
| Mac, Intel | `Marrow-…-macOS-Intel.dmg` |
| Linux, Debian or Ubuntu | `Marrow-…-Debian-Ubuntu-Intel-AMD.deb` |
| Linux, Fedora or Red Hat | `Marrow-…-Fedora-RedHat-Intel-AMD.rpm` |
| Linux, Alpine | `Marrow-…-Alpine-Intel-AMD.apk` |
| Linux, anything else | `Marrow-…-Linux-Intel-AMD-64-bit.tar.gz` |
| Raspberry Pi and other ARM machines | the file with `ARM` where the others say `Intel-AMD`: `Linux-ARM-64-bit`, or `Linux-ARM-32-bit` for an older Pi |

Not sure whether a Mac is Apple silicon or Intel? Open the Apple menu and choose About This Mac. "Chip: Apple M…" means Apple silicon; "Processor: Intel" means Intel.

## Docker

```bash
docker run -d --name marrow -p 7373:7373 -v ./config:/config -v /path/to/data:/data ghcr.io/usersaynoso/marrow:latest
```

[deploy/docker-compose.yml](https://github.com/usersaynoso/Marrow/blob/main/deploy/docker-compose.yml) has the same thing with comments.

- `/config` holds everything Marrow needs to keep. Back it up (see [[Backups and Restoring]]).
- Mount your library and your download client's folder under **one** parent (`/data` above), and give the download client the same mount. If you want to watch films while they download, the folder for unfinished downloads must be in there too ([[Watching and the Player]]). Finished torrents are hardlinked into the library, which only works within one filesystem and one mount. If they are separate mounts, Marrow copies instead: it works, but uses twice the space while the torrent seeds.
- The container runs as user 1000. Use `--user` (or `PUID` and `PGID` with the compose file) to match the owner of your media.
- The image includes ffmpeg and cloudflared, for linux/amd64 and linux/arm64. Anyone can pull it, without signing in to anything.

The wizard only answers from the machine Marrow runs on, and a browser on your laptop is not "the same machine" as a container. Start the container with a setup token: see [[First Run]].

## Windows

1. Run the `Setup.exe` you downloaded. It installs Marrow for you alone and does not ask for an administrator password.
2. Tick what you want: a Start menu entry, a desktop shortcut, starting Marrow when you sign in, and the icon in the notification area (next to the clock).
3. Marrow opens in your browser. From then on, find it in the Start menu or click its icon by the clock.

The installer is not signed. If Windows says "Windows protected your PC", choose **More info**, then **Run anyway**. To update later, run the newer `Setup.exe` over it: see [[Updating]].

`marrowctl.exe` is installed next to the program for recovery commands, since `marrow.exe` has no console window:

```
"%LOCALAPPDATA%\Programs\Marrow\marrowctl.exe" auth reset
```

The Windows program compiles and is published, but it has not been tested on a Windows machine. Hardlinks need the library and downloads on the same NTFS volume. Treat it as experimental.

If you used an earlier release, which was a zip with a `data` folder beside `marrow.exe`: quit Marrow, then move what is inside that `data` folder into `%LOCALAPPDATA%\Marrow` before starting the installed program.

## Mac

1. Open the `.dmg` you downloaded and drag **Marrow** onto **Applications**.
2. Open Marrow from Applications. It has no window of its own: it puts an icon in the menu bar and opens in your browser.
3. To have it start by itself, click the menu bar icon and choose **Start Marrow when I sign in**.

The app is not signed by Apple, so the first time macOS will refuse to open it. Open System Settings, Privacy & Security, scroll down to the message about Marrow and choose **Open Anyway**. The same steps are in **Read Me First** inside the disk image.

Install ffmpeg with `brew install ffmpeg`; the app looks in Homebrew's folders for it.

Recovery commands are inside the app:

```bash
/Applications/Marrow.app/Contents/MacOS/marrowctl auth reset
```

For a Mac used as a server, where launchd should restart Marrow if it stops and no icon is wanted, use [this launch agent](https://github.com/usersaynoso/Marrow/blob/main/deploy/launchd/io.github.usersaynoso.marrow.server.plist) instead of the switch in the app. It runs `marrow serve`, the plain server.

## Linux packages

Install the `.deb`, `.rpm` or `.apk` for your architecture. The package:

- installs `marrow` and `marrowctl` in `/usr/bin`;
- creates a `marrow` user;
- installs and starts the `marrow` systemd service, which starts when the machine boots;
- keeps data in `/var/lib/marrow` and local settings in `/etc/marrow/marrow.env`;
- adds Marrow to your applications menu. On a desktop, that opens it in the browser and shows an icon in the system tray.

Install ffmpeg from your distribution as well. Give the `marrow` user write access to your library folders, for example by adding it to the group that owns them.

Removing the package never deletes `/var/lib/marrow`.

## Linux archive

Unpack the archive. For a desktop, run this in the unpacked folder; it installs Marrow for you alone and adds it to your applications menu:

```bash
./install.sh
```

Or run the server directly, with no icon:

```bash
./marrow
```

Installed with `./install.sh`, your data is in `~/.local/share/marrow`. To use `marrowctl` with that data, tell it where it is:

```bash
MARROW_DATA_DIR=~/.local/share/marrow marrowctl auth reset
```

The icon needs a system tray. GNOME has none of its own: add the "AppIndicator and KStatusNotifierItem Support" extension, or do without the icon. Marrow runs the same either way.

## A binary with systemd

Copy `marrow` and `marrowctl` to `/usr/bin`, [marrow.service](https://github.com/usersaynoso/Marrow/blob/main/deploy/systemd/marrow.service) to `/etc/systemd/system/`, and create the user and data folder:

```bash
sudo useradd --system --home-dir /var/lib/marrow --shell /usr/sbin/nologin marrow
```

```bash
sudo systemctl enable --now marrow
```

The unit runs Marrow with no extra privileges and a read-only view of the system folders.

## Where everything lives

| | Windows | Mac | Linux desktop (archive) | Linux package | Docker |
| --- | --- | --- | --- | --- | --- |
| Program | `%LOCALAPPDATA%\Programs\Marrow` | `/Applications/Marrow.app` | `~/.local/bin` | `/usr/bin` | in the image |
| Your data | `%LOCALAPPDATA%\Marrow` | `~/Library/Application Support/Marrow` | `~/.local/share/marrow` | `/var/lib/marrow` | `/config` |
| Log | `logs\marrow.log` in the data folder | `logs/marrow.log` in the data folder | the terminal, if started from one | the service's journal | `docker logs marrow` |
| Remove it | Settings, Apps, Marrow, Uninstall | drag the app to the Bin | `./install.sh uninstall` | your package manager | remove the container |

Run by hand, Marrow uses `./data`. `MARROW_DATA_DIR` overrides all of them: see [[Configuration]]. Removing the program never deletes your data folder.

## The icon and starting at sign-in

Both are optional, on every system. Click the icon for **Start Marrow when I sign in**, or change either one in Marrow under Settings, About, This computer. Turning the icon off takes effect the next time Marrow starts. Without the icon Marrow keeps running out of sight; opening it again from your applications brings it up in the browser instead of starting a second copy.

## ffmpeg

Marrow needs ffmpeg to play files your browser cannot read directly, to play downloads before they finish, and to pull subtitles out of files. The Docker image has it. Elsewhere, install it yourself. If it is not on the PATH, point `MARROW_FFMPEG` and `MARROW_FFPROBE` at it ([[Configuration]]).

## Updating

Install the new version over the old one and start it. Marrow looks after its own database, and there is nothing to back up or change by hand first. With Docker, the container has to be made again from the new image: pulling and restarting is not enough. [[Updating]] has the steps for each system, and how to go back.

## Next

- [[First Run]] to set Marrow up.
- [[Updating]] when a new version comes out.
- [[Remote Access]] if you want it behind a reverse proxy or reachable from outside.
- [[Troubleshooting]] if it will not start or will not open.
