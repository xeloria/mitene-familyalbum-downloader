<div align="center">

# 🔐 Security Policy

### 🛡️ Please report problems privately — help keep families' photos safe

</div>

---

## 🧭 Supported versions

Only the latest major release receives security fixes. Older versions are
archived and unsupported. 📦

| Version | Supported |
| :--- | :--- |
| 7.x | ✅ Yes |
| < 7.0 | ❌ No |

---

## 🚨 Reporting a vulnerability

Please **do not open a public issue** for a security problem. 🙈

Use GitHub's private vulnerability reporting on this repository:

> **Security → Advisories → Report a vulnerability** 🔒

If that is unavailable, contact the maintainer listed in `pyproject.toml` directly. 📧

### 📝 What to include

- 🧾 The version you are using (`mitene_download --version`)
- 🖥️ Your operating system
- 🐍 Your Python version
- 🧪 A minimal reproduction (with passwords and album tokens removed!)

### ⏱️ What to expect

- ⏳ Acknowledgement within **7 days**
- 🔍 Assessment within **30 days**
- 🎉 Once a fix is released, the advisory is published with credit — unless you ask to remain anonymous

---

## 🧩 Scope notes

- 🔑 Album passwords are sent to `mitene.us` over HTTPS.
- 👀 `--password` is visible in the local process list; prefer `--password-stdin`. 🤫
- 📄 `config.json` is plain text. **Do not commit it** — it may contain a password.
- 🗂️ The tool writes EXIF metadata and file records locally; it does not upload
  anything except the password used to unlock the album.
- 📜 See the [Beginner's Guide](GETTING_STARTED.md) for safe day-to-day usage. 🌱

---

💛 Thanks for helping keep this project safe for everyone.
