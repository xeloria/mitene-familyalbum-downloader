<div align="center">

# 🎉 Mitene Family Album Downloader — v7.1.0

### 🧠 The "save my family's memories properly" release

**📅 Release date:** 2026-11-15 · **🐍 Requires:** Python 3.11+ · **⚖️ License:** MIT

</div>

An asynchronous archiver for **Mitene / FamilyAlbum** share links. v7.1.0 keeps
the original uploads, names them by their real content type, restores EXIF/GPS
and file times, resumes safely, and explains broken or expired links instead of
reporting a missing page payload. ✨

> 🌱 **Just getting started?** Read the [Beginner's Guide](GETTING_STARTED.md) first.

---

## 📑 Contents

- [✨ Highlights](#-highlights)
- [🆕 New in this build](#-new-in-this-build)
- [🐛 Fixed in 7.1.0](#-fixed-in-710)
- [✅ Verification](#-verification)
- [🔗 Supported links](#-supported-links)
- [⬆️ Upgrading](#️-upgrading)
- [📦 Install](#-install)
- [⚠️ Known limitations](#️-known-limitations)
- [🔐 Privacy](#-privacy)

---

## ✨ Highlights

- 🖼️ **Original files, correct names** — downloads `/media_files/<uuid>/download` and derives extensions from `contentType` / response headers, never from preview URLs.
- 📅 **Real metadata** — `DateTimeOriginal`, timezone offset, camera model, orientation, GPS, and file mtimes. Optional `--exiftool` extends this to HEIC, PNG, WebP, MOV and MP4.
- 🔁 **Safe resume** — `.part` files are discovered by stem, `Content-Range` is verified, `200` restarts cleanly, and `416` discards an oversized partial.
- ⚡ **Incremental sync** — `--incremental` stops at the first fully archived page, but only after one completed pass.
- 🗂️ **One gallery per sync** — concurrent albums now share a single combined `index.html` / `index.csv`.
- 🧰 **Repair mode** — `--repair` fixes v6 extensions in place, updates the cache, and rewrites existing gallery links.
- 🛡️ **Honest diagnostics** — one-time invitations (`/2d/...`), expired/disabled browser accounts, and the upload-site login get specific errors instead of "Could not find the gon.media payload".
- 🌐 **Both hosts** — `mitene.us/f/<token>` and `family-album.com/f/<token>` work, with or without `/login`.
- 🧪 **Offline tests** — 115 tests, no network required.

---

## 🆕 New in this build

Two reliability fixes on top of v7.1.0 🛠️:

- 🌐 **Browser-style authentication** — the tool now sends a normal desktop browser user-agent. Previously FamilyAlbum's edge server answered **HTTP 403** before the password form was ever reached, so every album failed even with the correct password. 🔑
- 🪟 **Windows rename retry** — the final `.part` → `.mp4` rename now retries briefly when antivirus or the file-indexing service holds the file (`WinError 32/5`). Previously this aborted an otherwise complete download and lost the file. 💾

Both fixes are documented in the [Changelog](CHANGELOG.md#-unreleased). 📖

---

## 🐛 Fixed in 7.1.0

### 🗂️ Archive integrity

- Partial downloads are found by a glob on the template stem, so an extension learned from the response can no longer orphan a `.part` file.
- Existing files are size-checked before skipping; truncated files are re-downloaded.
- **EXIF rewriting changes JPEG size** — the cache now records the final post-metadata size and checksum. Legacy rows migrate on first adoption instead of causing a full re-download.
- Consumer crashes can no longer deadlock the producer on a full queue.

### 🔗 URLs and errors

- `https://.../f/<token>/login` no longer produces `<url>/login/login`.
- `/login` stripping is limited to `/f/` and `/2d/` paths, so `/web/login` is not mangled.
- 404/410 responses fail immediately with `AlbumNotFoundError`; no retry storm.
- 200-status error pages are inspected for FamilyAlbum's invitation/disabled-account text.
- `/2d/<code>` links raise `InvitationLinkError` with guidance to request a new invitation and use the `/f/<token>` URL.
- `/web/login` is identified as the computer-upload login, not an album.

### 💾 Downloads and state

- `--max-retries` applies to page and login requests as well as downloads.
- `Retry-After` is honoured (capped at five minutes).
- 401/403 during a media download triggers re-authentication and a retry.
- Non-retryable failures (400/401/403/404, `ENOSPC`, `EACCES`, `EROFS`) fail fast.
- SQLite uses WAL plus a 30-second busy timeout; cache writes no longer lose columns.
- `--repair` skips `.part`, `.json`, and `.tmp` files.
- Pagination hitting the 10,000-page cap raises instead of looking complete.

### 🖥️ CLI and output

- `--dry-run` creates no destination, cache, or index.
- `--json-log` writes one JSON summary to stdout and keeps logs on stderr.
- `--limit` is a global cap in `--sync` / `--watch`, not per album.
- A filtered pass is not recorded as a completed album, so `--incremental` cannot skip an unfetched category.
- Index writes are atomic and use the path each file actually landed on.
- `--repair` reports a `Renamed` count instead of counting renames as downloads.
- Windows reserved filenames (`CON`, `LPT1`, …) are escaped; out-of-range GPS is ignored.

---

## ✅ Verification

- 🧪 **115 offline tests** covering parsing, auth, pagination, resume, incremental mode, repair, indexes, EXIF/exiftool, cache migration and concurrency.
- 🧹 `ruff check .` clean.
- 🌍 Live-verified against a 3,000+ item album: password login, full pagination, original downloads, JPEG magic bytes, EXIF date/offset/model, mtimes, gallery links, and repeat runs skipping without size warnings.
- 📦 Wheel and sdist build successfully.

---

## 🔗 Supported links

| ✅ Use this | Notes |
| :--- | :--- |
| `https://mitene.us/f/<token>` | Standard share link |
| `https://family-album.com/f/<token>` | Alternate host |
| Either with `/login` | Password page; suffix is stripped |

| ❌ Not an album | Why |
| :--- | :--- |
| `https://family-album.com/2d/<code>` | One-time invitation; cannot be replayed 🎟️ |
| `https://family-album.com/web/login` | Upload-site login; cannot view albums 🚫 |

---

## ⬆️ Upgrading

- **From v6:** run `mitene_download --repair --dest ./archive` once to fix the old `.webp`/`.jpg` mislabels. No re-download. 🧰
- **From v7.0.x:** the cache migrates automatically. Existing rows are adopted and their post-EXIF size is recorded, so your archive is not re-downloaded. 🔄
- **`--limit`** changed meaning in `--sync` / `--watch`: it is now global across albums. 🧮
- **`--incremental`** requires one completed, unfiltered pass before it can short-circuit. ⚡

---

## 📦 Install

```bash
git clone https://github.com/<your-user>/<your-repo>.git
cd <your-repo>
python -m pip install .
```

Development install:

```bash
python -m pip install -e ".[dev]"
pytest
ruff check .
```

> 🧭 New to this? The [Beginner's Guide](GETTING_STARTED.md) has copy-and-paste commands for Windows, macOS and Linux. 🌱

---

## ⚠️ Known limitations

- 🔍 Integrity is verified against `Content-Length`; `originalHash` does not match served bytes and is stored only for identity.
- 🧬 Same-size corruption inside an existing file is not detectable.
- 🧰 `--exiftool` requires the external `exiftool` binary.
- 🎟️ `/2d/...` invitation acceptance is intentionally not automated; use the durable `/f/<token>` link.

---

## 🔐 Privacy

- Passwords are never logged; prefer `--password-stdin`. 🤫
- `config.json`, `cache.db`, archives, `.part` files and release zips are ignored by Git. 🙈
- No telemetry; the tool contacts only the album host. 📡

---

<div align="center">

**⚖️ License:** MIT — see [`LICENSE`](LICENSE). Made with 💛 for families everywhere.

</div>
