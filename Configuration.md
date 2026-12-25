# Configuration

Almost everything is set in the web interface and stored in the database. The environment variables below cover only what Marrow needs before it can open the database and listen.

## Environment variables

| Variable | Default | Purpose |
| --- | --- | --- |
| `MARROW_DATA_DIR` | `./data`; `/config` in a container; your own user folder for the installed Windows and Mac programs and for `marrow desktop` (see [[Installing]]) | The data folder. |
| `MARROW_DB` | `marrow.db` in the data folder | Path of the SQLite database. |
| `MARROW_ADDR` | `:7373` | Address and port to listen on. `127.0.0.1:7373` keeps it local. |
| `MARROW_BASE_URL` | none | The public address, used for single sign-on redirects and calendar links. |
| `MARROW_SETUP_TOKEN` | none | Lets the first-run wizard be used from another machine ([[First Run]]). |
| `MARROW_MASTER_KEY` | none | The encryption key, base64, instead of a key file. |
| `MARROW_MASTER_KEY_FILE` | none | Path to a file holding the encryption key. |
| `MARROW_KEYRING` | off | Set to `1` to keep the encryption key in the operating system's keyring. |
| `MARROW_FFMPEG` | `ffmpeg` | Path to ffmpeg. |
| `MARROW_FFPROBE` | `ffprobe` | Path to ffprobe. |
| `MARROW_LOG_LEVEL` | `info` | `debug`, `info`, `warn` or `error`. |

With a Linux package, put them in `/etc/marrow/marrow.env`. With Docker, pass them with `-e` or in the compose file.

## The data folder

| Path | Holds |
| --- | --- |
| `marrow.db` | The database: library, settings, users, history. |
| `master.key` | The encryption key, unless it comes from the environment or keyring. |
| `backups/` | Backup archives, and the copies made before updates ([[Backups and Restoring]]). |
| `cache/` | Temporary playback files, including what you watch while it downloads, and resized artwork. Safe to delete while Marrow is stopped. |

Keep `marrow.db` and `master.key` together. Saved passwords and API keys are encrypted with the key, and cannot be read without it.

## The encryption key

Marrow looks for the key in this order:

1. `MARROW_MASTER_KEY`
2. `MARROW_MASTER_KEY_FILE`
3. the keyring, when `MARROW_KEYRING=1`
4. `master.key` in the data folder, which it creates on first run

Settings, Health shows which one is in use. What the key protects is described in [[Security]].

## The command line

`marrowctl` works on the same data folder as the server, read from the same environment variables. The `marrow` binary accepts the same commands.

```
marrowctl auth reset [--user NAME] [--password PW] [--disable-sso]
marrowctl backup create
marrowctl backup list
marrowctl backup restore FILE [--force]
marrowctl doctor
marrowctl tunnel check
marrowctl version
```

| Command | Does |
| --- | --- |
| `auth reset` | For when you are locked out. Gives the account (the first admin unless you name one) a new password, the admin role, no two-factor and no open sessions. `--disable-sso` also turns off OpenID Connect and proxy header sign-in. It needs access to the data folder, which is what proves you own the server. |
| `backup create`, `backup list` | Make a backup now, or list the ones there are. |
| `backup restore` | Replace the database with a backup. Marrow must be stopped. For a file in the `backups` folder, the name is enough. See [[Backups and Restoring]]. |
| `doctor` | Prints the same checks as Settings, Health, and exits with an error when one fails, so it can be used in scripts. |
| `tunnel check` | Checks the Cloudflare Tunnel ([[Remote Access]]). |
| `version` | Prints the version. |

In a container, run them with `docker exec`:

```bash
docker exec marrow marrowctl doctor
```

On Windows and the Mac, `marrowctl` is installed with the program: the paths are in [[Installing]].

## API keys

Each user can make API keys under Settings, Account. A key has one of three scopes: `read`, `request` or `admin`, and never has more access than the user it belongs to. Send it as an `X-Api-Key` header. More in [[Requests and Users]].

## Related

- [[Installing]]: where the data folder is on each system.
- [[Security]]: what is encrypted and how.
- [[Troubleshooting]]: using `doctor` and the health page.
