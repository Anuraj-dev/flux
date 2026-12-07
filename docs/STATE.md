# Flux (Anuraj-dev fork) — State
> Raja's fork of bjarneo/flux with his own fixes · Last checkpoint: 2026-12-07

## 🚧 In progress / next
- Next topic: UI improvements in the fork (Raja will bring specifics). Flux itself works.
- Raja will rename the fork later. Update remote URLs then.

## Status
- Fork `master` = upstream 82a202b + PR #1 (Downloads/Flux, Show in folder selects the file, screenshots to the clipboard only) + PR #2 (mirror stays open on Hyprland: mpv `--target-colorspace-hint=no`).
- Desktop: `omarchy-flux 0.20.2.r4.g97a3297-1` built with makepkg from `~/Projects/active/flux-fork` and installed with pacman.
- Phone: release APK from the fork, signed with the fork key, version 0.20.2.r4.g97a3297, re-paired with omen. Sync clipboard and Send new screenshots are on.
- Verified live: a phone screenshot lands on the clipboard and is not saved.

## Update both from the fork
- Build tree: `~/Projects/active/flux-fork`, local branch `fork-master` tracking `fork/master` (`git pull --ff-only`).
- Desktop: `cd dist/arch && makepkg -f`, then `sudo pacman -U omarchy-flux-<ver>-x86_64.pkg.tar.zst`, then `git restore dist/arch/PKGBUILD` (makepkg rewrites pkgver) and `systemctl --user restart fluxd`.
- Phone: `cd android && source ~/.config/flux-fork/android-signing.env && ANDROID_HOME=~/Android/Sdk FLUX_VERSION=<ver> FLUX_VERSION_CODE=$(date +%s) ./gradlew assembleRelease`, then `adb install -r app/build/outputs/apk/release/app-release.apk`.

## Architecture map
- Receive paths and kinds -> `internal/core/share.go` (`handleShare`, `destDir`, `receiveFile`, `copyImage`)
- Resumable receive -> `internal/core/resume.go`
- Notification actions (`open:`, `reveal:`) -> `internal/core/notifications.go` (`onNotificationAction`)
- xdg-open and FileManager1 -> `internal/desktop/open.go`
- Folders and settings -> `internal/config/config.go`, documented in `docs/configuration.md`
- Screen mirror player (mpv args) -> `internal/core/screen.go` (`findScreenPlayer`)

## Stack & run
- Stack: Go daemon `fluxd` (user service), Qt GUI, Kotlin Android app (release build: swap only by uninstall).
- Build: `make` · Install: `sudo make install` · Test: `go vet ./... && go test ./...`
- Live test without installing: `go build -o /tmp/fluxd-test ./cmd/fluxd`, `systemctl --user stop fluxd`, `systemd-run --user --unit=fluxd-test /tmp/fluxd-test`; restore with `systemctl --user stop fluxd-test && systemctl --user start fluxd`.

## Key decisions (top 3–5)
- Received files go into a `Flux` folder under the download folder, but `DownloadPath()` itself stays (Browse PC's Downloads root and the `download_dir` setting use it). See `docs/decisions.md`.
- Newest-first is a Folio per-folder sort, not fluxd code. See `docs/decisions.md`.

## Gotchas
- Fork Android key: `~/.config/flux-fork/` (`android-release.jks` + `android-signing.env`, mode 600; keystore SHA-256 `a21bf1cf…ab77`, APK cert SHA-256 `7afca788…2178`). Lose it and the next fork APK needs an uninstall and a re-pair. Never commit it.
- Key backup: GNOME keyring (login), `service=flux-fork`, items `keystore` (base64 jks) and `signing-env`. Verified byte-for-byte on 2026-12-07. Restore: `mkdir -m700 -p ~/.config/flux-fork && secret-tool lookup service flux-fork item keystore | base64 -d > ~/.config/flux-fork/android-release.jks && secret-tool lookup service flux-fork item signing-env > ~/.config/flux-fork/android-signing.env && chmod 600 ~/.config/flux-fork/*`. Off-machine copy: GitHub Actions secrets on Anuraj-dev/flux (`ANDROID_KEYSTORE_BASE64`, `ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS`, `ANDROID_KEY_PASSWORD`), set 2026-12-07. Secrets are write-only: read them back only through a workflow step.
- Don't run `flux-cli update` or install an upstream APK: they replace the fork builds (the upstream APK needs an uninstall because of the key).
- Remotes: `origin` = upstream bjarneo/flux, `fork` = Anuraj-dev/flux. PRs and pushes go to `fork`. Local `master` in the main checkout tracks `origin` and is behind fork `master`.
- The main checkout `~/Projects/active/flux` has Raja's uncommitted `dist/arch/PKGBUILD` and `flux-tailscale-setup.sh`. Leave them.
- The fork has no CI checks on PRs.
- Newest-first needs this in `~/.config/folio/folio.conf` (already set on omen): `[sorts]` `1\path=/home/raja/Downloads/Flux`, `1\sort=modified`, `size=1`.
- Folio logs `FolderColumns.qml:275: TypeError: Property 'reveal' ... is not a function` on ShowItems; selection still works in grid view (Folio bug).
- Phone screenshots reach fluxd only with **Send new screenshots** on in the Android app. `adb shell input keyevent 120` takes one for testing.
