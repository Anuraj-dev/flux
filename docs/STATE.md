# Flux (Anuraj-dev fork) — State
> Raja's fork of bjarneo/flux with his own fixes · Last checkpoint: 2026-12-07

## 🚧 In progress / next
- Mirror fix is pushed but not merged: branch `fix/screen-mpv-wayland-color` (commit e9ea6f2) on `fork`, worktree `~/Projects/active/flux-wt-mirror`. Next: ship and merge it into fork `master` when Raja asks.
- The installed `/usr/bin/fluxd` is the packaged 0.20.2 and has neither fix yet. Next: build and install from fork `master` (`make`, then `sudo make install`, or the PKGBUILD) and restart `fluxd.service`.
- Raja will rename the fork later. Update remote URLs then.

## Status
- Fork `master` = upstream 82a202b + PR #1 (955ecc0):
  - Files from a device go to `~/Downloads/Flux` (`Config.ReceivePath`), resumed transfers too.
  - The notification's **Show in folder** calls `org.freedesktop.FileManager1.ShowItems` (`desktop.Reveal`), so Folio selects the file. Without a file manager service it opens the folder.
  - Automatic phone screenshots go to the clipboard only (PNG/JPEG) through a removed temp dir; nothing is saved.
- Mirror fix (unmerged): mpv gets `--target-colorspace-hint=no`. Without it, mpv 0.42 on Hyprland dies at the first frame (`wp_color_manager_v1 "CM Surface already exists"`), exits 0, and fluxd stops the mirror as if the user closed it.
- Verified on the real phone (motorola edge 60 fusion) with a test build swapped in for `fluxd.service`.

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
- Remotes: `origin` = upstream bjarneo/flux, `fork` = Anuraj-dev/flux. PRs and pushes go to `fork`. Local `master` in the main checkout tracks `origin` and is behind fork `master`.
- The main checkout `~/Projects/active/flux` has Raja's uncommitted `dist/arch/PKGBUILD` and `flux-tailscale-setup.sh`. Leave them.
- The fork has no CI checks on PRs.
- Newest-first needs this in `~/.config/folio/folio.conf` (already set on omen): `[sorts]` `1\path=/home/raja/Downloads/Flux`, `1\sort=modified`, `size=1`.
- Folio logs `FolderColumns.qml:275: TypeError: Property 'reveal' ... is not a function` on ShowItems; selection still works in grid view (Folio bug).
- Phone screenshots reach fluxd only with **Send new screenshots** on in the Android app. `adb shell input keyevent 120` takes one for testing.
