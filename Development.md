# Development

## Layout

```
cmd/marrow        the server (also accepts the marrowctl commands)
cmd/marrowctl     the command-line tool
internal/         the Go packages, one per concern
web/              the React interface, embedded into the binary
deploy/           Dockerfile, compose file, systemd unit, packaging
docs/             documentation kept with the code
```

### The Go packages

| Package | Concern |
| --- | --- |
| `api` | HTTP routes, including the Radarr, Sonarr and Overseerr compatibility addresses |
| `app` | Wiring: builds the server from its parts |
| `auth`, `secrets`, `netguard`, `audit` | Sign-in and roles, encrypted secrets, outbound request checks, the audit log |
| `release`, `scoring` | Parsing release names; deciding which release a preset accepts and how they rank |
| `indexer`, `download` | Indexer protocols and download clients |
| `engine`, `importer`, `naming`, `mediafiles`, `mediainfo` | The queue and search loop, importing, file naming, and reading media files |
| `library`, `metadata`, `lists`, `requests` | The library, TMDB and TVDB lookups, import lists, the request portal |
| `storage`, `player`, `subtitles`, `mediasync` | Local and remote storage, playback, subtitles, Plex, Jellyfin and Emby |
| `backup`, `doctor`, `sched`, `notify`, `tunnel` | Backups, health checks, background jobs, notifications, the Cloudflare Tunnel |
| `arrimport` | Importing from Radarr and Sonarr |
| `desktop` | The tray icon and starting at sign-in |
| `db`, `settings`, `config`, `events`, `logx`, `cli`, `portal` | The database and migrations, settings, environment, live events, logging, `marrowctl`, Home tiles |

## Building

Needs Go 1.27 and Node 24.

```bash
make all
```

That builds the web app into `web/dist` and then both binaries into `bin/`. `make build` rebuilds just the binaries. `make docker` builds the image.

For work on the interface, run the server and Vite side by side. Vite proxies API calls to the server:

```bash
MARROW_DATA_DIR=./data MARROW_DEV_CORS=http://localhost:5173 ./bin/marrow
```

```bash
cd web && npm run dev
```

Never run a built binary from the project folder just to check it: it starts a server on the real `./data`. Use a copy of the data folder and another port, with `MARROW_DATA_DIR` and `MARROW_ADDR` ([[Configuration]]).

The Mac menu bar icon needs cgo, so the real Mac app is only built on a Mac, with `make mac-app`. A Mac binary cross-compiled from Linux has no icon.

## Tests

```bash
make test
```

```bash
make race
```

The browser tests need the binary and a browser:

```bash
cd web && npx playwright install chromium
```

```bash
make e2e
```

They start `bin/marrow` on port 7399 with a throwaway data folder, so they never touch your own.

## The eight CI gates

Every pull request must pass these. The workflow is [.github/workflows/ci.yml](https://github.com/usersaynoso/Marrow/blob/main/.github/workflows/ci.yml).

| Gate | What it proves | Where |
| --- | --- | --- |
| 1 | Release titles are parsed correctly, from a fixture file | `internal/release` |
| 2 | GB-per-hour caps and runtime maths | `internal/scoring` |
| 3 | Cardigann, Torznab and Newznab against mock servers | `internal/indexer` |
| 4 | Contract tests for all six download clients and the blackhole | `internal/download` |
| 5 | Hardlinks, atomic moves, sample filtering, quarantine, stall recovery, trash expiry | `internal/importer`, `internal/engine`, `internal/storage` |
| 6 | Remote storage: range reads, uploads, encryption | `internal/storage`, `internal/player` |
| 7 | Sign-in, roles, rate limits, SSRF, proxy address spoofing | `internal/auth`, `internal/netguard`, `internal/secrets`, `internal/api` |
| 8 | Liquid Glass on WebGL2, Reduced Glass, and the CSS fallback with no WebGL2 | `web/e2e` |

## Conventions

- **Outbound HTTP goes through `internal/netguard`**, never `http.DefaultClient`. Choose `netguard.LAN` for services the user configured on their own network and `netguard.Public` for everything else. [[Security]] describes what the check enforces.
- **Secrets are stored with `secrets.Box`** and returned to the interface masked. A new secret field must be named so `secrets.IsSecretKey` recognises it.
- **API routes are registered with `s.handle(pattern, minimumRole, fn)`**, which applies authentication, the role check, the cross-site check and rate limiting. A route registered straight on the mux gets none of those and needs a written reason.
- **User-facing text is plain British English.** Say what happened and what to do about it. No em dashes.
- **Database changes are new numbered files** in `internal/db/migrations`; existing ones are never edited.
- **Credits.** Every AI agent that works on Marrow is named under Settings, About, Credits. The list is `agents` in `web/src/lib/credits.ts`.

## Releasing

See [[Releasing]]. In short: pushing a tag such as `v0.1.3` runs the Release workflow, which tests, builds for every system and publishes a pre-release. Versions stay at 0.1.x.

## Related

- [[Releasing]]
- [[Known Limits]]: what the tests do not cover.
- [[Home]]
