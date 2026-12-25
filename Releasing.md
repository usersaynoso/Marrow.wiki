# Releasing

Two rules, and they hold for every release:

1. **Every release is published for every system.** Never for one platform alone.
2. **The version stays at 0.1.x.** Only the last number goes up: 0.1.0, 0.1.1, 0.1.2 and so on. Every release is marked as a pre-release.

Moving to 0.2 or 1.0 is the owner's decision.

The copy of this page kept with the code, [docs/releasing.md](https://github.com/usersaynoso/Marrow/blob/main/docs/releasing.md), is the one to follow if the two ever differ.

## What "every system" means

A release is complete only when it carries all of these.

| System | What is published |
| --- | --- |
| Docker, Intel and ARM | `ghcr.io/usersaynoso/marrow:<version>` and `:latest`, for `linux/amd64` and `linux/arm64` |
| Windows | `Marrow-0.1.x-Windows-64-bit-Setup.exe`, the installer |
| Mac, Apple silicon | `Marrow-0.1.x-macOS-Apple-Silicon.dmg`, a disk image holding `Marrow.app` and `Read Me First.txt` |
| Mac, Intel | `Marrow-0.1.x-macOS-Intel.dmg` |
| Linux, Intel or AMD | `Marrow-0.1.x-Linux-Intel-AMD-64-bit.tar.gz` |
| Linux, 64-bit ARM | `Marrow-0.1.x-Linux-ARM-64-bit.tar.gz` |
| Linux, 32-bit ARM | `Marrow-0.1.x-Linux-ARM-32-bit.tar.gz` |
| Debian and Ubuntu | `Marrow-0.1.x-Debian-Ubuntu-Intel-AMD.deb` and `-ARM.deb` |
| Fedora and Red Hat | `Marrow-0.1.x-Fedora-RedHat-Intel-AMD.rpm` and `-ARM.rpm` |
| Alpine | `Marrow-0.1.x-Alpine-Intel-AMD.apk` and `-ARM.apk` |
| Checksums | `Marrow-0.1.x-checksums.txt` |

That is 13 files on the GitHub release, plus the Docker image. What people do with each is in [[Installing]].

## File names say who they are for

Someone who has never heard of "darwin" or "amd64" must be able to pick their download. So every file is named `Marrow-<version>-<system>-<chip>`, in the words people use: macOS, Windows, Debian-Ubuntu, Apple-Silicon, Intel-AMD, ARM. Never publish a file under a build tool's own name (`darwin-arm64`, `x86_64`, `aarch64`).

The names are made in one place, [deploy/packaging/release-files.sh](https://github.com/usersaynoso/Marrow/blob/main/deploy/packaging/release-files.sh).

## How a release is made

Pushing a tag named `v0.1.x` is the whole trigger. [The Release workflow](https://github.com/usersaynoso/Marrow/blob/main/.github/workflows/release.yml) then:

1. Refuses any tag that is not `v0.1.x`.
2. Builds the Mac app for both chips and packs each into a disk image. This part runs on a Mac runner, because the menu bar icon is compiled against macOS and the disk image is made by `hdiutil`.
3. Runs the tests.
4. Builds the Linux and Windows programs, the Windows installer (with NSIS) and the six Linux packages, and collects the two Mac disk images.
5. Names the files by system, and refuses to go on if any of the 13 is missing.
6. Builds and pushes the Docker image for both architectures.
7. Attaches the files to the GitHub release and marks it a pre-release. If the release already exists (with hand-written notes), it is kept and the files are added to it.
8. Deletes the leftover build files.

Nothing is built or uploaded by hand. If a platform fails, fix the cause and release the next patch number; do not publish a partial release.

## Steps

1. Make sure `main` is green in CI ([[Development]] lists the gates).
2. Record the database layout, and commit what it writes:

   ```bash
   internal/db/release-schema.sh v0.1.1
   ```

   It adds any new migrations to `internal/db/migrations.lock`, which can never be changed after that, and keeps this release's layout so that updating from it is always tested. Then the update tests must pass:

   ```bash
   go test ./internal/db ./internal/app ./internal/api
   ```

3. Write the release notes: what changed, for someone who runs Marrow at home. Plain British English. Never tell people to do anything to the database or to make a backup first: Marrow does both itself ([[Updating]]).
4. Set `"version"` in `web/package.json`, commit, tag and push:

   ```bash
   git tag v0.1.1
   ```

   ```bash
   git push origin main v0.1.1
   ```

5. Wait for the Release workflow (about 15 minutes).
6. Check the result, every time:

   ```bash
   gh release view v0.1.1 --repo usersaynoso/Marrow --json isPrerelease,assets --jq '{pre: .isPrerelease, files: (.assets | length)}'
   ```

   It must say `"pre": true` and `"files": 13`. Then check the image has both architectures:

   ```bash
   docker buildx imagetools inspect ghcr.io/usersaynoso/marrow:0.1.1
   ```

   Last, check that anyone can pull the image without signing in. This asks for it as a stranger would:

   ```bash
   curl -fsS -o /dev/null -w '%{http_code}\n' -H "Authorization: Bearer $(curl -fsS 'https://ghcr.io/token?scope=repository:usersaynoso/marrow:pull' | sed 's/.*"token":"\([^"]*\)".*/\1/')" -H 'Accept: application/vnd.oci.image.index.v1+json' https://ghcr.io/v2/usersaynoso/marrow/manifests/0.1.1
   ```

   It must say `200`. If it fails, the package is private and nobody else can pull it. The owner can change that on GitHub: open the `marrow` package, then Package settings, Change visibility, Public.

A release is not finished until all three checks pass.

## Trakt in a release

Release builds carry the client ID of Marrow's own Trakt app. It comes from a repository secret, `TRAKT_CLIENT_ID`, and is never committed. If the secret is missing, the release still builds, but nobody can use Trakt with it. After a release, open Settings, Trakt on an installed copy: **Built-in Trakt app** should say Yes.

## No leftover build files

Once a release is published, the only copies worth keeping are the 13 files on the release and the image in the registry. Everything else goes:

- **On GitHub.** The Release workflow ends by deleting every Actions artifact and build cache in the repository. CI keeps its own working files for a day, or three for a failed browser test report.
- **In the workflow.** `release-files.sh` removes the per-platform build folders as it packs them.
- **On your machine.** A rehearsal fills `dist/`. Delete it when you are done. Never commit it (git ignores it).

## Signing

Neither the Windows installer nor the Mac app is signed with a paid certificate, so Windows SmartScreen and macOS Gatekeeper warn the first time. [[Installing]] and [[Troubleshooting]] tell people how to get past that. Signing needs the owner's own Apple Developer ID and Windows code-signing certificate.

## Rehearsing locally

The packaging can be run without publishing anything:

```bash
make web && make dist VERSION=v0.1.1 PLATFORMS="linux/amd64 linux/arm64 linux/arm windows/amd64"
```

```bash
make installer VERSION=v0.1.1
```

```bash
make package VERSION=v0.1.1 ARCH=amd64 && make package VERSION=v0.1.1 ARCH=arm64
```

On a Mac, also build the two disk images:

```bash
make mac-app VERSION=v0.1.1
```

```bash
deploy/packaging/release-files.sh v0.1.1
```

This needs [nfpm](https://nfpm.goreleaser.com) and [NSIS](https://nsis.sourceforge.io) (`makensis`) on your PATH. Anywhere but a Mac there are no disk images, so put `SKIP_MAC=1` in front of the last command; it then expects 11 files instead of 13. The files land in `dist/`. Delete `dist/` afterwards.

## Screenshots

The pictures in [docs/screenshots](https://github.com/usersaynoso/Marrow/tree/main/docs/screenshots), used in the README and on this wiki, are taken from a throwaway copy of Marrow holding a demo library, at 1400 by 880, once in light mode and once in dark. Never take them from a real library: they are public.

## Related

- [[Development]]
- [[Installing]]
- [[Home]]
