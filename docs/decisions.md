# Decisions — Flux (Anuraj-dev fork)
> Append-only log of load-bearing choices and WHY. Newest at the bottom.
> Format: `## YYYY-MM-DD — <decision>` then a short **Why:** line.

## 2026-12-07 — Received files go to `<download folder>/Flux` through a new `Config.ReceivePath`
**Why:** keeps phone files apart from browser downloads, like vidyut's `~/Downloads/Vidyut`. Changing `DownloadPath()` itself was rejected because Browse PC's Downloads root and the `download_dir` setting depend on it.

## 2026-12-07 — Phone screenshots are clipboard-only and never saved
**Why:** Raja wants screenshots on the clipboard, not on disk. If the copy fails (not PNG/JPEG, over 16 MiB), the desktop drops the screenshot; the phone still has it. A saved fallback was rejected to keep the rule simple.

## 2026-12-07 — Newest-first order is set in Folio's config, not written by fluxd
**Why:** Folio keeps per-folder sorts in `~/.config/folio/folio.conf` under its own lock. Writing another app's QSettings file from fluxd would be fragile, so it's a one-time machine setting.
