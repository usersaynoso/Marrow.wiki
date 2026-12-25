# Backups and Restoring

## What a backup holds

A backup is a zip archive holding a consistent copy of the database: the library, settings, users, history and the encrypted secrets. It does not hold your media files.

It holds the encryption key only if you ask it to (Settings, Backups, **Include the encryption key**), and only when Marrow keeps that key in the data folder.

| | With the key inside | Without the key |
| --- | --- | --- |
| Restores anywhere | Yes | Only alongside a copy of `master.key` |
| If someone gets the file | They can read the saved passwords and API keys in it | They cannot |
| What to do | Store the backup as carefully as a password | Keep a separate copy of `master.key` |

A backup restored without the right key keeps the library but loses every saved password and API key, which then need typing in again. The key itself is described in [[Configuration]].

## When backups are made

- **On a schedule:** every 24 hours by default, keeping the newest seven. Both are set under Settings, Backups.
- **By hand:** **Back up now** on the same page, or `marrowctl backup create`.
- **Before an update** changes the database, by itself. The newest three of these are kept. You do not need to make a backup before updating ([[Updating]]).

Backups you make by hand are never deleted for you.

Backups live in the `backups` folder inside the data folder and can be downloaded from the settings page. Copy them somewhere else: a backup on the same disk as the database does not survive that disk failing.

Marrow can notify you when a scheduled backup fails ([[Requests and Users]]), and the health page warns when the last good one is old.

## Restoring

Restoring replaces the whole database, so it is done from the command line with Marrow stopped.

1. Stop Marrow.
2. Restore the archive:

```bash
marrowctl backup restore /path/to/marrow-backup.zip
```

   For a backup in the `backups` folder, its name is enough.

3. Start Marrow.

What the command does:

- It checks the archive is sound before touching anything.
- It refuses an archive made by a newer version of Marrow than the one installed.
- It refuses to run while a server is answering on Marrow's address. `--force` overrides that check; do not use it on a running server.
- It keeps the database it replaced beside the new one, and says where, in case you want it back.
- It puts the encryption key back if the archive has one, and tells you if the archive has none and one is needed.

The `.db` copies taken before updates are restored the same way. That is also how to go back to an older version of Marrow: [[Updating]] has the steps and the command for each system.

A connection to Trakt may have to be made again after an older backup is restored.

In a container:

```bash
docker run --rm -v ./config:/config --entrypoint marrowctl ghcr.io/usersaynoso/marrow:latest backup restore /config/backups/NAME.zip
```

Where `marrowctl` is on Windows and the Mac is in [[Installing]].

## Moving to another machine

1. Stop Marrow.
2. Copy the whole data folder across.
3. Start Marrow there.

If library paths differ on the new machine, change the library folders under Settings, Storage and folders ([[Library and Storage]]).

## Related

- [[Updating]]: what happens to the database, and going back.
- [[Configuration]]: the data folder and the encryption key.
- [[Security]]: what the key protects.
- [[Troubleshooting]]
