<div align="center">

# 🧭 Beginner's Guide

### 🌱 From "I have a link" to "my photos are safe on my computer" in about 5 minutes

No command-line experience needed — just copy and paste the commands below. 🧩

</div>

---

## 📑 What you'll do

1. 🧰 Install the tool
2. 🔍 Find the **right** album link
3. 🔐 Test your password safely
4. 💾 Download everything
5. 📂 Look at your archive
6. 🔄 Keep it up to date later

> 💡 **Good to know:** You can stop and re-run this tool as often as you like. It never deletes your photos, and it skips files it already downloaded. ✅

---

## 🧰 Step 1 — Install the tool

You need **Python 3.11 or newer**. Check what you have:

```bash
python --version
```

If you see `Python 3.11`, `3.12`, `3.13` or higher, you're ready. 🎉

Open a terminal in this folder and run:

```bash
python -m pip install .
```

> 🪟 **Windows tip:** If `python` does not work, try `py -3.11 -m pip install .` instead.

Check that it installed:

```bash
mitene_download --help
```

If you see a list of options, you're good to go. ✅

---

## 🔍 Step 2 — Find the right album link

1. Open your album link in a normal **web browser** (Chrome, Edge, Safari, Firefox).
2. Enter the password if the site asks for it.
3. Look at the address bar and copy the whole URL. ✅

A good link looks like this:

```text
https://mitene.us/f/f1IL_HD340g
```

or this:

```text
https://family-album.com/f/f1IL_HD340g
```

| ✅ Good | ❌ Not this |
| :--- | :--- |
| `.../f/XXXXXXXX` — the album | `.../2d/XXXX` — a one-time invitation, already used up 🎟️ |
| A link you can open again tomorrow | `.../web/login` — the upload-site login, not an album 🚫 |
| Copied from the browser address bar | The site's home page 🏠 |

> 🔑 If you pasted a link ending in `/login`, that's fine — the tool removes it automatically.

---

## 🔐 Step 3 — Test first (recommended!)

Before downloading thousands of files, check that the link and password work.
This **dry run** downloads nothing and writes nothing. 🧪

**macOS / Linux:**

```bash
printf '%s' 'YOUR_PASSWORD' | mitene_download \
  --url "YOUR_ALBUM_URL" --password-stdin --dry-run --limit 10
```

**Windows PowerShell:**

```powershell
'YOUR_PASSWORD' | mitene_download --url "YOUR_ALBUM_URL" --password-stdin --dry-run --limit 10
```

Replace `YOUR_PASSWORD` and `YOUR_ALBUM_URL` with your own values. 🖊️

You should see a short list of filenames and `Failed: 0`. ✅

| 👀 What you see | 🧠 What it means | 🛠️ What to do |
| :--- | :--- | :--- |
| A list of filenames | The login worked 🎉 | Continue to Step 4 |
| 🔒 `Invalid album password` | Wrong password | Double-check it, including capital letters |
| 🚫 `share link is unknown, expired...` | The link is old or the browser account was disabled | Ask the album admin for a fresh link |
| 🔍 `Could not find the gon.media payload` | That's not an album page | Copy the URL again from the browser address bar |
| 🎟️ `one-time FamilyAlbum invitation link` | You used a `/2d/` invitation | Ask for the normal `/f/` album link |

---

## 💾 Step 4 — Download everything

Now the real thing. Add `--dest ./archive` so your photos go into a tidy folder. 📂

**macOS / Linux:**

```bash
printf '%s' 'YOUR_PASSWORD' | mitene_download \
  --url "YOUR_ALBUM_URL" --password-stdin --dest ./archive
```

**Windows PowerShell:**

```powershell
'YOUR_PASSWORD' | mitene_download --url "YOUR_ALBUM_URL" --password-stdin --dest ./archive
```

You'll see a progress bar for each file. Large videos take a while — that's normal. ☕

> ⏱️ **Big album?** Don't worry if the command takes hours. If it stops (or you close the terminal), just run the **exact same command again**. Everything already finished is skipped, and unfinished files continue from where they stopped. 🔁

> 🔐 **Why `--password-stdin`?** Passing the password with `--password` shows it in the system's process list. Using stdin keeps it private. 🤫

---

## 📂 Step 5 — Look at your archive

Open the `archive` folder. You'll see something like this:

```text
archive/
├── photos/2026/07/2026-07-31_035944-d9976283.jpg
├── videos/2026/07/2026-07-24_235041-07203a17.mp4
└── comments/2026/07/2026-07-24_235041-07203a17.md
```

| Folder | What's inside |
| :--- | :--- |
| 🖼️ `photos/` | Original photos, sorted by year and month |
| 🎬 `videos/` | Original videos, sorted by year and month |
| 💬 `comments/` | Comments saved as small text files |

> ✨ Want a clickable photo gallery? Add `--index` to the command in Step 4 and open `archive/index.html` in your browser. 🖱️

---

## 🔄 Step 6 — Keep it up to date

New photos in the album? Run the **same command** again. ✅

Only new files are downloaded. Finished ones are skipped automatically — you'll see a line like `Skipped: 3001 (already complete)`. ⚡

For extra speed on later runs, add `--incremental`:

```bash
printf '%s' 'YOUR_PASSWORD' | mitene_download \
  --url "YOUR_ALBUM_URL" --password-stdin --dest ./archive --incremental
```

> ⚠️ Use `--incremental` only **after one complete, unfiltered run**. If your first run used `--limit`, dates, or `--media-type`, do a full run first. Otherwise older photos could be missed. 🧠

Want it to check automatically while your computer is on?

```bash
... --watch 600
```

That checks every 10 minutes. 🔄

---

## 🍳 Common things you might want

| 🎯 I want to... | Add this to the command |
| :--- | :--- |
| 🖼️ Download photos only | `--media-type photos` |
| 🎬 Download videos only | `--media-type videos` |
| 📅 Download one month | `--start-date 2026-07-01 --end-date 2026-07-31` |
| 🔍 Try a handful first | `--dry-run --limit 10` |
| 🗂️ A browsable gallery + per-file info | `--index --sidecar` |
| 🤖 Log results for a script | `--json-log` |
| 🐛 Debug a problem | `--verbose` |
| 🧰 Fix mislabelled files from an old version | `--repair --dest ./archive` |

The full list is in the [CLI reference](README.md#-cli-reference). 📖

---

## ✅ Golden rules

1. 🔐 **Use `--password-stdin`** — never put your password in a config file you might share.
2. 🧪 **Dry-run first** when trying a new link or password.
3. 💾 **Always use `--dest`** so you know exactly where your photos landed.
4. 🔄 **Re-run freely** — it's safe, and it resumes interrupted downloads.
5. ⚡ **Full pass before `--incremental`** — otherwise older items can be skipped.
6. 🚫 **Never commit** your album folder, `cache.db`, or `config.json` to GitHub. 🙈
7. 🆘 **If something fails**, run again with `--verbose` and include the output when asking for help — but hide your password. 🛡️

---

## 🆘 Still stuck?

- 📖 Check the [troubleshooting table](README.md#-supported-links--troubleshooting).
- 🧾 Read the [release notes](RELEASE_NOTES.md) for known limitations.
- 🐞 Report a bug via **Issues**, including your OS, Python version, the command you ran (with the password removed), and the `--verbose` output.

Happy archiving! 🖼️🎬💛
