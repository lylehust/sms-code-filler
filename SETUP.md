# SMS Code Filler — Installation Guide

A Firefox add-on that reads **verification codes** from your Mac and auto-fills
them into the code box (and auto-submits). It supports two local sources:

- **SMS** forwarded to **Messages.app** by an iPhone.
- **Apple Mail** (the `.emlx` message store on disk).

This guide takes a fresh Mac from zero to working in ~5 minutes.

---

## What you need to install

Get the project folder (it contains `install.sh`, the `dist/` binaries,
and this guide), plus the add-on:

| What | It is |
|------|-------|
| `sms-code-filler-1.2.0-signed.xpi` | Signed 1.2.0 release (SMS + Apple Mail) |
| `install.sh` + `dist/` | The macOS native host + reader (self-contained, signed + notarized) |

> Download/clone it from `github.com/lylehust/sms-code-filler`, or install the
> add-on from `addons.mozilla.org`.

---

## Requirements on the computer

- **macOS** (both the Messages database and Mail store are macOS-only).
- **Firefox:** version **142+** (the add-on's minimum).
- **iPhone** (for SMS forwarding): signed into the **same Apple ID** as the Mac.
- **Apple Mail** (for email codes, optional): at least one account configured,
  and Mail allowed to download recent messages.
- **Full Disk Access** for the reader (needed for both Messages and Mail).

---

## Step 1 — Install the Firefox add-on

**Option A — from Mozilla Add-ons (recommended):**

1. In Firefox open **https://addons.mozilla.org/en-US/firefox/addon/sms-code-filler/**
2. Click **Add to Firefox** → **Add**, then confirm.

**Option B — from the bundled `.xpi` (offline install):**

1. Open Firefox → **`about:addons`**.
2. Click the **gear ⚙** → **Install Add-on From File…**.
3. Pick `sms-code-filler-1.2.0-signed.xpi` from this folder.

> Both options install the same Mozilla-signed 1.2.0 build (SMS + Apple Mail).

---

## Step 2 — Install the native host

1. Unzip (or `git clone`) the project.
2. Open **Terminal** and run:
   ```bash
   cd ~/Downloads/sms-code-filler   # or wherever the folder is
   bash install.sh
   ```
   This installs the host/reader into `~/Library/Application Support/SMSFiller/`,
   registers the native-messaging manifest for Firefox, and starts the background
   reader.

The bundled binaries include Apple Mail support. If you use the Python source
instead, make sure `python3` is available.

---

## Step 3 — Grant Full Disk Access to the READER (required)

The reader needs permission to read Messages and Apple Mail. Grant it once:

1. **System Settings → Privacy & Security → Full Disk Access** → click **`+`**.
2. Press **`Cmd+Shift+G`**, paste the path printed by the installer
   (usually `~/Library/Application Support/SMSFiller/sms_reader`, or the Python
   interpreter for a source install) → **Enter** → select it → **Open** →
   toggle it **ON**.
3. Replacing the reader binary can reset this grant, because macOS ties the
   permission to the binary. Recheck the toggle after every update. For a source
   install, grant the Python interpreter that runs the reader.

> Firefox, sqlite3, and Xcode are **not** needed.

---

## Step 4 — Make codes arrive on this Mac

### SMS (optional)

The add-on reads codes from this Mac's Messages.app, so your phone's SMS texts
must land here:

1. On the Mac, open **Messages.app** and sign in with the **same Apple ID** as your iPhone.
2. On your **iPhone**: **Settings → Messages → Text Message Forwarding** → enable **this Mac**.
3. Send yourself a test text, or request a code on a website — it should appear in
   this Mac's **Messages.app**.

### Apple Mail (optional)

1. Open **Mail.app** and make sure an account is configured under **Mail → Settings → Accounts**.
2. Keep the account set to download messages (Mail → Settings → Accounts → Account
   Information → "Download all" or a recent window).
3. Verification emails must exist in Mail's local store. The reader looks only at
   messages downloaded in the last two days.

> Other clients (Outlook, Spark, …) are **not supported**. New Outlook no longer
> supports AppleScript, and Spark's local database schema is undocumented and
> version-specific. See the README for details.

---

## Step 5 — Verify the reader is working

```bash
cat ~/Library/Application\ Support/SMSFiller/codes.json    # should list codes
tail ~/Library/Application\ Support/SMSFiller/reader.log   # should update, no "error:"
```

Codes from mail have `"source": "mail"` and `"provider": "Apple Mail"` in the JSON.
The cache is user-only (`0600`) because it contains code snippets.

---

## Step 6 — Test

1. **Restart Firefox** (Cmd+Q, then reopen).
2. Open a website's verification page, enter your phone/email, and request a **new** code.
3. The add-on **auto-fills** the code and **auto-submits**. You'll see a toast
   `✓ filled …`. If it can't detect the field, a **CODE** pill appears — click it
   and pick the code.

---

## Troubleshooting

| Symptom | Fix |
|---------|-----|
| Add-on shows **"Native host unreachable"** | Re-run `bash install.sh`; fully quit & reopen Firefox. |
| Add-on shows **"No verification codes found"** | The reader is fine; codes just aren't reaching this Mac — recheck Step 4. |
| No **email** codes, but SMS works | Confirm Mail.app has the account configured and recent messages downloaded; check `reader.log` for `mail error:`; confirm Full Disk Access includes the Mail data path (the reader needs the same grant). |
| `reader.log` shows **"authorization denied"** or `mail error:` with Full Disk Access text | Full Disk Access not granted/applied to the reader — redo Step 3, then `launchctl kickstart -k gui/$(id -u)/com.ye.smsfiller.reader`. This is required again after replacing the reader binary. |
| Installer says compiled binaries **predate Mail support** | You are using an old `dist/`. Use the bundled 1.2.0 binaries, or rebuild from the source repository (`native/build_host.sh`). |
| **Gatekeeper/“could not verify”** | Release binaries are Developer-ID signed + notarized. For local builds, right-click the file → **Open** once. |

---

## Security / Privacy

- The tool reads your **own** SMS and email codes, **locally** — nothing is sent
  anywhere (no telemetry, no server).
- Only recently modified mail is scanned (two-day window); message contents are
  never logged, and only a short context snippet is cached.
- The release binaries are signed by the developer (Developer ID, notarized by
  Apple) and the add-on is signed by Mozilla.
- **Full Disk Access** is a macOS privacy grant needed for Messages and Mail; it's
  not an install and you can revoke it at any time.
- Only grant Full Disk Access if you trust the source.
