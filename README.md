<div align="center">

# 📸 Mitene Family Album Downloader

### 🧠 Turn a FamilyAlbum share link into a clean, restorable folder of originals

> An asynchronous Python archiver for **Mitene / FamilyAlbum** share links —
> original files, correct extensions, real EXIF, verified sizes, and resumable downloads.

[![Tests](https://github.com/xeloria/mitene-familyalbum-downloader/actions/workflows/tests.yml/badge.svg)](https://github.com/xeloria/mitene-familyalbum-downloader/actions/workflows/tests.yml)
[![Lint](https://github.com/xeloria/mitene-familyalbum-downloader/actions/workflows/lint.yml/badge.svg)](https://github.com/xeloria/mitene-familyalbum-downloader/actions/workflows/lint.yml)
![Python](https://img.shields.io/badge/python-3.11%2B-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![Tests](https://img.shields.io/badge/tests-115%20passing-brightgreen)

**🌱 Brand new here? Start with the [Beginner's Guide →](GETTING_STARTED.md)**

</div>

---

## 📑 Table of contents

- [✨ Why this tool?](#-why-this-tool)
- [🚀 Quick start](#-quick-start)
- [🧭 First-time user? Read this](#-first-time-user-read-this)
- [🔗 Supported links & troubleshooting](#-supported-links--troubleshooting)
- [📂 Output layout](#-output-layout)
- [🍳 Everyday recipes](#-everyday-recipes)
- [🧾 CLI reference](#-cli-reference)
- [⚙️ Configuration](#️-configuration)
- [🧪 Development](#-development)
- [🔐 Privacy & security](#-privacy--security)
- [🧾 Version](#-version)
- [⚖️ License](#-license)

---

## ✨ Why this tool?

FamilyAlbum's web viewer is great for browsing, but a poor archive. This tool keeps a
**local, restorable copy** of the album:

| Feature | What you get |
| :--- | :--- |
| 🖼️ **Original uploads** | Downloads `/media_files/<uuid>/download`, not the `.webp` preview or `.jpg` video poster |
| 🧩 **Correct extensions** | Derived from the real `contentType` and response headers, so photos are `.jpg` and videos are `.mp4` |
| 📅 **Real metadata** | `DateTimeOriginal`, timezone offset, camera model, orientation and GPS written into JPEGs; file mtimes set for every format |
| 💬 **Comments preserved** | Markdown and/or JSON, nested per year/month |
| 🗂️ **Sidecars & gallery** | Optional per-file JSON plus a self-contained `index.html` and `index.csv` |
| 🔁 **Safe resume** | Streams to `.part`, validates `Content-Length`, handles servers that ignore `Range`, and only renames complete files |
| ⚡ **Incremental sync** | After one full pass, stop after the first page that is already archived |
| 🧰 **Repair mode** | Fixes v6's mislabelled files in place and updates the cache and gallery links |
| 🛡️ **Honest errors** | Expired links, used invitations, disabled browser accounts and wrong login pages are explained instead of "payload not found" |
| 🧪 **Offline test suite** | 115 tests, no network needed |
| 🖥️ **Cross-platform** | Windows, macOS and Linux; safe filenames and atomic writes |

---

## 🚀 Quick start

Requires **Python 3.11+**.

```bash
python -m pip install .
```

Download an album:

```bash
mitene_download --url "https://mitene.us/f/XXXXXXXXXX" --dest ./archive
```

Password-protected album, without leaking the password into the process list:

```bash
printf '%s' "$ALBUM_PASSWORD" | mitene_download \
  --url "https://mitene.us/f/XXXXXXXXXX" --password-stdin
```

**PowerShell:**

```powershell
$env:ALBUM_PASSWORD | mitene_download --url "https://mitene.us/f/XXXXXXXXXX" --password-stdin
```

Preview without writing anything:

```bash
mitene_download --url "https://mitene.us/f/XXXXXXXXXX" --dry-run --limit 20
```

Keep an archive current:

```bash
mitene_download --url "https://mitene.us/f/XXXXXXXXXX" --watch 600 --dest ./archive --index
```

One pass over every saved album (cron / Task Scheduler):

```bash
mitene_download --sync --incremental --json-log
```

Interactive menu for saved albums:

```bash
mitene_download
```

---

## 🧭 First-time user? Read this

New to command-line tools, or just want the safest path? Follow the
**[📖 Beginner's Guide](GETTING_STARTED.md)** — it walks you through finding the
right link, testing safely, doing the real download, and keeping your archive up
to date. ⏱️ About 5 minutes.

The short version:

1. 🌐 Open the album in your **browser** and copy the address bar URL. It should contain `/f/`.
2. 🔐 Run a **dry run** first to check the password and see what will be downloaded.
3. 💾 Run the real download with `--password-stdin` and a destination folder.
4. 🔄 Re-run the same command any time — finished files are skipped automatically.

> ⚠️ **Never commit** `config.json`, `cache.db`, or your album folder to Git. They can contain passwords or private media.

---

## 🔗 Supported links & troubleshooting

Use the **album share URL** from the browser version:

| ✅ Supported | Notes |
| :--- | :--- |
| `https://mitene.us/f/<token>` | Standard share link |
| `https://family-album.com/f/<token>` | Alternate host, same album |
| Either URL with `/login` appended | Password page; the suffix is stripped automatically |

These are **not album links**:

| ❌ Not an album | Why |
| :--- | :--- |
| `https://family-album.com/2d/<code>` | One-time browser **invitation**; it can only be accepted once |
| `https://family-album.com/web/login` | Computer-upload site login; it cannot view albums |
| Bare `https://family-album.com/` or `https://mitene.us/` | Marketing / home page |

Common errors, in plain English:

| Message | Meaning | Fix |
| :--- | :--- | :--- |
| 🎟️ `one-time FamilyAlbum invitation link` | The `/2d/...` invitation was already used or is invalid | Ask an album admin for a new browser invitation, accept it, then use the `/f/<token>` URL |
| 🚫 `share link is unknown, expired, or its browser-version account has been disabled` | The `/f/...` URL 404s; inactive browser accounts are disabled by FamilyAlbum | Ask an album admin to send a new invitation |
| 🔍 `Could not find the gon.media payload` | The URL is a home/login/error page, not an album page | Copy the album URL from the browser address bar |
| 🔒 `Invalid album password` | Wrong password, or the form format changed | Re-check the password; prefer `--password-stdin` |
| 403 ❌ `album password or session was rejected` | The site refused the request (bad password, expired session, or an unrecognised client) | Re-check the password; this build sends a browser user-agent automatically |

> 💡 Invitation links are single-use and tied to the browser account creation flow. This tool intentionally consumes the durable `/f/<token>` album link, not the `/2d/...` invitation.

---

## 📂 Output layout

```text
archive/
├── photos/2026/07/2026-07-31_035944-d9976283.jpg
├── videos/2026/07/2026-07-24_235041-07203a17.mp4
├── comments/2026/07/2026-07-24_235041-07203a17.md
├── photos/2026/07/2026-07-31_035944-d9976283.jpg.json   # with --sidecar
├── index.html                                          # with --index
└── index.csv
```

In `--sync` / `--watch`, one combined index covers every album in the pass.

---

## 🍳 Everyday recipes

| 🎯 Goal | Command |
| :--- | :--- |
| 🔍 Check a link and password first | `mitene_download --url "URL" --password-stdin --dry-run --limit 10` |
| 📥 Download everything | `echo PASSWORD \| mitene_download --url "URL" --password-stdin --dest ./archive` |
| 🖼️ Photos only | `... --media-type photos` |
| 🎬 Videos only | `... --media-type videos` |
| 📅 One month only | `... --start-date 2026-07-01 --end-date 2026-07-31` |
| 🗂️ Build a browsable gallery | `... --index --sidecar` |
| ⚡ Fast repeat runs | `... --incremental` (after one complete pass) |
| 🔄 Auto-sync every 10 minutes | `... --watch 600` |
| 🧰 Fix old mislabelled files | `mitene_download --repair --dest ./archive` |
| 🤖 Script it | `... --json-log` (one JSON summary on stdout) |

Exit codes: `0` success · `1` some files failed · `2` album/URL error · `130` interrupted.

---

## 🧾 CLI reference

| Argument | Description | Default |
| :--- | :--- | :--- |
| `--config` | JSON file providing defaults | `config.json` |
| `--url` | Album share URL | None |
| `--password` | Album password (visible in the process list) | None |
| `--password-stdin` | Read the password from stdin instead | `False` |
| `--dest` | Destination directory | `files` |
| `--db` | SQLite cache path | `cache.db` |
| `--verbose` | Debug logging | `False` |
| `--json-log` | JSON logs on stderr and a JSON summary on stdout | `False` |
| `--start-date` | Only media taken on/after `YYYY-MM-DD` | None |
| `--end-date` | Only media taken on/before `YYYY-MM-DD` | None |
| `--media-type` | `photos`, `videos`, or `all` | `all` |
| `--uploader` | Only this user id (repeatable) | None |
| `--limit` | Stop after N matching items (global across albums in sync) | None |
| `--concurrency` | Simultaneous downloads per album | `4` |
| `--album-concurrency` | Albums processed at once in sync mode | `1` |
| `--max-retries` | Attempts per file and page request | `4` |
| `--timeout` | Per-download timeout in seconds | `1200` |
| `--dry-run` | Report the plan, write nothing | `False` |
| `--incremental` | Stop paging once a page is fully archived | `False` |
| `--sync` | Headless single pass over saved albums | `False` |
| `--watch [SECONDS]` | Poll continuously | `300` when bare |
| `--repair` | Fix extensions left by older versions, in place | `False` |
| `--filename-template` | `{date} {time} {datetime} {iso} {uuid} {uuid8} {year} {month} {day} {type} {user} {device}` | `{date}_{time}-{uuid8}` |
| `--comment-format` | `md`, `json`, `both`, `none` | `md` |
| `--sidecar` | Write `<media>.json` beside each file | `False` |
| `--no-exif` | Skip EXIF (file times still set) | `False` |
| `--exiftool` | Use the `exiftool` binary (HEIC/PNG/MP4 too) | `False` |
| `--index` | Write `index.html` and `index.csv` | `False` |

---

## ⚙️ Configuration

Copy `config.example.json` to `config.json` (ignored by Git), or point `--config` at another file:

```json
{
  "dest": "archive",
  "db": "cache.db",
  "media_type": "all",
  "comment_format": "both",
  "concurrency": 4,
  "timeout": 1800,
  "filename_template": "{date}_{time}-{uuid8}",
  "sidecar": true,
  "index": true,
  "incremental": false,
  "use_exiftool": false
}
```

CLI arguments always override the file. Prefer `--password-stdin` over storing a password in `config.json`.

---

## 🧪 Development

```bash
python -m pip install -e ".[dev]"
python -m pytest
ruff check .
```

The suite is fully offline: HTTP is replaced with fake sessions, and every test writes only into a temporary directory.

---

## 🔐 Privacy & security

- 🔑 **Password handling** — `--password` is visible in the process list; prefer `--password-stdin`.
- 🙈 **No telemetry** — the tool talks only to the album host you give it.
- 🗃️ **Local metadata** — EXIF/GPS and sidecars are written locally; nothing is uploaded.
- 🚫 **No tokens in Git** — `config.json`, `cache.db`, archives, and `.part` files are ignored.
- 🛡️ **Secret-safe logs** — URLs are logged, passwords are not.
- 📜 See [`SECURITY.md`](SECURITY.md) for reporting vulnerabilities.

---

## 🧾 Version

**7.1.0** — live-verified authentication, full pagination, original downloads, JPEG EXIF,
gallery links, and repeat-run skips. See [`CHANGELOG.md`](CHANGELOG.md) for the full history
and [`RELEASE_NOTES.md`](RELEASE_NOTES.md) for the release summary.

---

## ⚖️ License

MIT — see [`LICENSE`](LICENSE). Made with 💛 for families who want to keep their memories.
