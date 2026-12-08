# OpenWhispr Offline Setup Runbook

Fully local speech-to-text dictation (Orukeet) plus a local assistant model (Qwen3.5), installed from the CLI because the desktop app's downloader was slow.

**Environment:** Fedora 44 KDE (Wayland) · 16 GB RAM · NVIDIA RTX 4060 (assumed laptop, 8 GB VRAM) · user `ejs`

**Legend:** ✅ confirmed on this machine or in sources · ⚠️ inferred or unverified, check before relying on it

---

## 0. Key paths

| What | Path |
|---|---|
| Dictation model (Orukeet) | `~/.cache/openwhispr/parakeet-models/orukeet-v0.1.0/` |
| Assistant model (Qwen) | `~/.cache/openwhispr/models/` |
| Other caches | `~/.cache/openwhispr/embedding-models/`, `qdrant-data/` |
| Transcript history DB | `~/.config/OpenWhispr/transcriptions.db` |
| Saved audio (if enabled) | `~/.config/OpenWhispr/audio/` |
| CLI bridge token | `~/.openwhispr/cli-bridge.json` |

How the app downloads a model: it writes `<name>.tmp` into the folder, then renames/extracts it when finished. Manual installs work by producing the same final result yourself. ✅

---

## 1. Install OpenWhispr

### Option A: RPM (Fedora)

1. Download the latest `.rpm` from the [releases page](https://github.com/OpenWhispr/openwhispr/releases). It must be **1.10.0 or newer**, the version that ships Orukeet.
2. Install:
   ```bash
   sudo dnf install ./OpenWhispr-*-linux-x64.rpm
   ```
   ⚠️ The asset filename pattern is a guess. Use whatever the release page lists.
3. Install the Wayland text-injection helpers:
   ```bash
   sudo dnf install ydotool kdotool
   ```
   Enable the ydotool service if auto-paste does not work. ⚠️ Service name and setup vary, so check `systemctl status ydotool`.

### Option B: AppImage

```bash
chmod +x OpenWhispr-*.AppImage
./OpenWhispr-*.AppImage
```
If it will not launch on Fedora: `sudo dnf install fuse fuse-libs`.

### Switching from RPM to AppImage

The model cache (`~/.cache/openwhispr`) and data (`~/.config/OpenWhispr`) live in your home folder, so `dnf remove` normally leaves them alone. ⚠️ A package uninstall script could still delete them, so check first and back up:

```bash
rpm -qa | grep -i whispr                 # exact package name
rpm -q --scripts <package-name>          # look for rm commands touching .cache/.config

mkdir -p ~/backups/openwhispr
cp -a ~/.cache/openwhispr/parakeet-models/orukeet-v0.1.0 ~/backups/openwhispr/
cp -a ~/.cache/openwhispr/models ~/backups/openwhispr/models
cp -a ~/.config/OpenWhispr ~/backups/openwhispr/config     # app closed

sudo dnf remove <package-name>
ls ~/.cache/openwhispr/parakeet-models ~/.config/OpenWhispr   # confirm still there
```
Copy, do not move. Keep the downloaded `.tar.bz2` and `.gguf` files as backups too.

---

## 2. Dictation model: Orukeet (speech-to-text)

Orukeet is a speech **recognition** model (audio in, text out), fine-tuned from NVIDIA Parakeet TDT 0.6B v3. License: CC BY-SA 4.0. ✅

### 2.1 Stop the app's own download

Cancel it in the app, or quit the app, then remove the partial file:
```bash
rm ~/.cache/openwhispr/parakeet-models/orukeet-v0.1.0.tar.bz2.tmp
```

### 2.2 Download the pinned archive and verify

Uses the immutable revision `55a984d4…` rather than `main`, so the file cannot change under you. ✅

```bash
cd ~/Downloads
aria2c -x 16 -s 16 -c -o sherpa-onnx-orukeet-v0.1.0-int8.tar.bz2 \
  "https://huggingface.co/oruk/orukeet/resolve/55a984d46f68323301837194ce647c702f55facc/onnx/sherpa-onnx-orukeet-v0.1.0-int8.tar.bz2"

echo "f9191f30178cc9122ce2f023bf9fefafc822028307b0efa4caff645ba3fe8d0a  sherpa-onnx-orukeet-v0.1.0-int8.tar.bz2" | sha256sum -c
```
Expected: size 486,807,585 bytes (~487 MB) and `OK`.

### 2.3 Inspect and extract

```bash
tar -tjf sherpa-onnx-orukeet-v0.1.0-int8.tar.bz2 | head
```
The archive has a top-level folder `sherpa-onnx-orukeet-v0.1.0-int8/`, so strip it. ✅ (Needs `bzip2`: `sudo dnf install bzip2`.)

```bash
mkdir -p ~/.cache/openwhispr/parakeet-models/orukeet-v0.1.0
tar -xjf sherpa-onnx-orukeet-v0.1.0-int8.tar.bz2 \
  -C ~/.cache/openwhispr/parakeet-models/orukeet-v0.1.0 --strip-components=1
ls ~/.cache/openwhispr/parakeet-models/orukeet-v0.1.0
```

Expected contents (~672 MB total): ✅

```
encoder.int8.onnx  decoder.int8.onnx  joiner.int8.onnx
tokens.txt  bpe.vocab  LICENSE-WEIGHTS  NOTICE.md
```

### 2.4 Confirm in the app

Restart OpenWhispr → Local → Oruk → Orukeet should show as installed.

**If it still offers a download:** the folder name or contents do not match what the app expects. Find the registry entry:
```bash
asar=$(find /opt /usr/lib /usr/share -name app.asar 2>/dev/null | head -1)
grep -ao 'orukeet[A-Za-z0-9._/-]\{0,60\}' "$asar" | sort -u | head -20
```
For an AppImage, run `./OpenWhispr-*.AppImage --appimage-extract` and search `squashfs-root/` instead.

---

## 3. Assistant model: Qwen3.5 (local LLM)

The "Assistant" step is a separate general-purpose language model (text in, text out) for the app's AI features. It is optional for pure dictation. ✅

### 3.1 Choosing a size

| Model | Disk | Notes |
|---|---|---|
| Qwen3.5 2B | 1.3 GB | Fine for punctuation/filler cleanup, weak at technical reasoning |
| **Qwen3.5 4B** | 2.7 GB | Good starting point, leaves VRAM headroom |
| Qwen3.5 9B | 5.5 GB | Needs ~6–7.5 GB total, tight on 8 GB VRAM |

Disk size ≈ memory size, plus context cache and ~0.5–1 GB overhead. The weights go in VRAM if the runtime uses the GPU, otherwise in system RAM. ⚠️ Whether OpenWhispr's assistant uses the GPU is unconfirmed, so check with `nvidia-smi` (section 4).

### 3.2 Stop the app's download

The app's temp file on this machine was ✅:
```
~/.cache/openwhispr/models/Qwen_Qwen3.5-4B-Q4_K_M.gguf.tmp
```
Cancel the download, then:
```bash
rm ~/.cache/openwhispr/models/Qwen_Qwen3.5-4B-Q4_K_M.gguf.tmp
```

### 3.3 Download the GGUF

The filename matches the `bartowski/Qwen_Qwen3.5-4B-GGUF` repo on Hugging Face. ⚠️ That the app uses this exact repo is inferred from the filename. The URL below uses `main`, not a pinned revision.

```bash
aria2c -x 16 -s 16 -c -d ~/Downloads -o Qwen_Qwen3.5-4B-Q4_K_M.gguf \
  "https://huggingface.co/bartowski/Qwen_Qwen3.5-4B-GGUF/resolve/main/Qwen_Qwen3.5-4B-Q4_K_M.gguf"
```
Alternative (Hugging Face CLI):
```bash
pip install -U "huggingface_hub[cli]"
hf download bartowski/Qwen_Qwen3.5-4B-GGUF --include "Qwen_Qwen3.5-4B-Q4_K_M.gguf" --local-dir ~/Downloads
```
Check the size is about 2.7 GB (`ls -lh`). Optionally compare `sha256sum` against the hash shown on the file's Hugging Face page.

### 3.4 Move into place

The final filename must equal the temp name without `.tmp`:
```bash
mv ~/Downloads/Qwen_Qwen3.5-4B-Q4_K_M.gguf ~/.cache/openwhispr/models/
ls -lh ~/.cache/openwhispr/models/
```
Restart the app and check that Qwen3.5 4B shows as installed under the Assistant step.

**If the app still offers a download:** the app may check exact size, and `main` may differ from the revision it pinned. Compare with `stat -c %s <file>`, and search the app for the registry entry:
```bash
asar=$(find /opt /usr/lib /usr/share -name app.asar 2>/dev/null | head -1)
grep -aoE 'Qwen_Qwen3\.5-4B[^"'"'"' ]*' "$asar" | sort -u
```

### 3.4a Other sizes (9B, 2B)

Use the same discovery method:
1. Click Download in the app, then run `ls -lh ~/.cache/openwhispr/models/` to see the `.tmp` filename, then cancel.
2. Remove the `.tmp` file.
3. Find the source URL with the `grep` against `app.asar` above, replacing the model name.
4. Download with `aria2c`, move into `~/.cache/openwhispr/models/` under the final name (no `.tmp`).

---

## 4. Verify everything

### 4.1 Files in place
```bash
ls -lh ~/.cache/openwhispr/parakeet-models/orukeet-v0.1.0
ls -lh ~/.cache/openwhispr/models/
```

### 4.2 In the app
- Orukeet shows as installed (Local → Oruk → Orukeet).
- Qwen3.5 4B shows as installed (Assistant step).
- Do a test dictation and confirm text lands in the focused window.

### 4.3 Privacy settings
- Dictation, note recording and audio upload engines are each set to **Local** (Settings → Speech-to-Text). Audio upload has its own selection.
- Do **not** sign in to OpenWhispr Cloud, and leave cloud sync off. With sync on, notes and agent history go to their cloud database.
- Optionally force the CLI to local: `openwhispr config set backend local`.
- **Offline test:** disconnect the network, then dictate. If it works, it is genuinely local.
- Optional stricter guarantee: block the app's network (firewall rule, or `firejail --net=none`). The auto-updater will then fail, so update manually.

### 4.4 GPU or CPU?

Run while the assistant is generating:
```bash
nvidia-smi          # OpenWhispr process with ~3 GB VRAM (4B) => running on GPU
free -h             # RAM jumping by the model size and VRAM flat => running on CPU
ps aux --sort=-rss | head
```
If VRAM runs out, runtimes can spill layers into system RAM and slow down noticeably. That is the main reason to prefer the 4B over the 9B on 8 GB.

### 4.5 CLI health
```bash
openwhispr doctor
openwhispr transcriptions list --limit 3 --format json | head -c 1000
```
⚠️ Confirm the `openwhispr` command is on your PATH, especially for AppImage installs.

---

## 5. Transcript history and daily backup

OpenWhispr saves dictations to local history automatically. Settings to check: ✅

- **Data Retention**: must be on (saves transcripts to history).
- **Transcript Retention**: 1–90 days or Forever (docs say default is Forever).
- **Audio Retention**: whether recordings are kept. ⚠️ The docs disagree on the default, so check yours.
- **Save discarded dictations**: needs Data Retention and Audio Retention on.

There is no documented preview-and-confirm step before insertion. History is saved either way. Delete unwanted entries afterwards.

### 5.1 Backup script (SQLite online backup)

Needs `sqlite3` (`sudo dnf install sqlite`). Safe with the app open and includes notes.

```bash
#!/usr/bin/env bash
# ~/.local/bin/openwhispr-backup
set -euo pipefail
dest="$HOME/vault/openwhispr"
mkdir -p "$dest"
sqlite3 ~/.config/OpenWhispr/transcriptions.db ".backup '$dest/transcriptions-$(date +%F).db'"
find "$dest" -name 'transcriptions-*.db' -mtime +30 -delete   # keep 30 days
```

Optional readable export (needs the app running; ⚠️ `--limit` maximum and output fields unconfirmed, so test first):
```bash
openwhispr transcriptions list --limit 100000 --format json > "$dest/transcriptions-$(date +%F).json"
```

### 5.2 Schedule with a systemd user timer

`~/.config/systemd/user/openwhispr-backup.service`
```ini
[Service]
Type=oneshot
ExecStart=%h/.local/bin/openwhispr-backup
```
`~/.config/systemd/user/openwhispr-backup.timer`
```ini
[Timer]
OnCalendar=daily
Persistent=true
[Install]
WantedBy=timers.target
```
```bash
chmod +x ~/.local/bin/openwhispr-backup
systemctl --user enable --now openwhispr-backup.timer
```

Notes:
- The DB and backups are **not encrypted**. Keep the vault on an encrypted location or encrypt backups (`age`, `gpg`).
- Audio in `~/.config/OpenWhispr/audio/` is not covered by the script. Add `rsync -a` for it if you keep recordings.

---

## 6. Updating

- The registry pins each model to a fixed revision, so **a new model version only arrives with a new OpenWhispr release**. Do not swap model files yourself.
- ⚠️ The app's background auto-updater may not cover RPM installs. For RPM, update manually or script the GitHub release check (compare `rpm -q --qf '%{VERSION}' <package>` to the latest release tag, then `dnf install` the new `.rpm`). Update while the app is closed.
- To be notified of a new Orukeet revision:
  ```bash
  curl -fsSL https://huggingface.co/api/models/oruk/orukeet | jq -r '.sha'
  ```
  Save the hash and compare it on a schedule. When it changes, wait for the matching OpenWhispr release, then re-download using the new pinned URL.
- Update checks are network calls (GitHub, Hugging Face). For zero network traffic, update by hand.

---

## 7. Troubleshooting

| Symptom | Likely cause / fix |
|---|---|
| App re-downloads a model you placed manually | Folder or filename does not match the registry. Compare with the `.tmp` name the app created, and search `app.asar` (sections 2.4 / 3.4). |
| Download crawls (MBs in minutes) | Use `aria2c -x 16 -s 16 -c`, which resumes with `-c`. If it is also slow, the bottleneck is your connection or the CDN. |
| Text not typed into windows (Wayland) | Install and enable `ydotool` / `kdotool`. `wtype` does not work on KDE. |
| AppImage will not start | `sudo dnf install fuse fuse-libs` |
| `tar` cannot read `.bz2` | `sudo dnf install bzip2` |
| Assistant slow | Probably running on CPU. Check `nvidia-smi`. Try a smaller model (4B or 2B). |
| Models vanished after uninstalling RPM | Restore from backup with `cp -a` (section 1). |

---

## 8. Glossary: model file types

- **Weights** are the learned numbers. The "model" is architecture plus weights.
- **`.gguf`** is a single self-contained file for llama.cpp-style runtimes: weights, settings and tokenizer in one. The runtime already knows the architecture. Used for the Qwen LLM.
- **`.onnx`** holds weights plus an explicit computation graph, so a generic runtime (ONNX Runtime / sherpa-onnx) can run it. Tokenizer files are separate. Used for Orukeet.
- **Orukeet parts** (all required together, a "transducer"):
  - `encoder.int8.onnx`: audio to speech representation (the biggest part)
  - `decoder.int8.onnx`: tracks what has been transcribed so far
  - `joiner.int8.onnx`: combines both to predict the next token
  - `tokens.txt`: maps token IDs to text pieces (needed at runtime)
  - `bpe.vocab`: tokenizer vocabulary from training. ⚠️ Probably not needed at runtime, but leave it in place.
  - `LICENSE-WEIGHTS`, `NOTICE.md`: CC BY-SA 4.0 license and attribution
- **int8 / Q4_K_M** are quantization levels (~8-bit and ~4-bit weights): smaller and faster, with a small accuracy cost.
