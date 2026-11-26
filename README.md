# SMS Code Filler

A **Firefox add-on for macOS** that reads verification codes from your Mac and
**auto-fills** them into the code box — and auto-submits, so you don't have to
type or click anything.

Two local sources are supported:

- **SMS** forwarded to **Messages.app** by an iPhone (Text Message Forwarding).
- **Apple Mail**, read directly from Mail's local message store.

## How it works

1. A small background **helper** (a Login LaunchAgent) owns **Full Disk Access**
   and caches recent verification codes from the Messages database and from
   Apple Mail's `.emlx` files. It scans only mail from the last two days.
2. The add-on detects the verification-code field on a page, picks the code that
   matches the site (e.g. "Best Buy"), fills it, and presses Enter / clicks Submit.
3. Auto-fill only uses codes received in the **last 30 minutes**; used codes are
   removed from the list. It never fills **password/username/email** fields.

Nothing is sent anywhere: both sources are read locally, and the cache is a
user-only file at `~/Library/Application Support/SMSFiller/codes.json`.

## Supported mail clients

**Apple Mail is the only supported mail client.** Other clients do not provide a
stable, supported local mail API for this purpose:

| Client | Why it is not supported |
|--------|-------------------------|
| **Apple Mail** | Stable on-disk format (`.emlx` + Envelope Index) readable with Full Disk Access. **Supported.** |
| **Microsoft Outlook** | Legacy Outlook has a local SQLite store and AppleScript, but **New Outlook** dropped AppleScript; Microsoft cancelled the planned AppleScript support ([RM88537](https://mc.merill.net/message/RM88537)). Recent builds use a different, undocumented store. |
| **Spark** | Stores synced mail in undocumented, version-specific SQLite databases. A future provider could read them, but there is no official API and the schema can change. |

The cache records a `source` field (`sms` / `mail`), so additional providers can
be added later without changing the add-on protocol.

## Files

| File | What it is |
|------|------------|
| `sms-code-filler-1.2.0-signed.xpi` | Signed 1.2.0 release (SMS + Apple Mail), listed on Mozilla Add-ons. |
| `install.sh` | Installs the native host + reader (run this). |
| `dist/arm64/`, `dist/x86_64/` | Prebuilt host + reader + bundled Python runtime (SMS + Mail; Developer-ID signed and notarized). |
| `SETUP.md` | Full step-by-step installation guide. |

## Requirements

- **macOS** (Messages DB and Mail store are macOS-only).
- **Firefox:** 142+.
- **SMS:** an iPhone with **Text Message Forwarding** enabled to this Mac.
- **Email:** **Apple Mail** configured with at least one account and allowed to
  download recent messages. (Optional.)
- **Full Disk Access** for the reader process (both sources).

## Install

See **[SETUP.md](SETUP.md)**. In short:

1. Install the add-on — from Mozilla Add-ons
   **https://addons.mozilla.org/en-US/firefox/addon/sms-code-filler/** (1.2.0),
   or install the bundled `sms-code-filler-1.2.0-signed.xpi` via
   `about:addons` → gear ⚙ → **Install Add-on From File…**.
2. From this folder run `bash install.sh`.
3. Grant **Full Disk Access** to the installed reader
   (`~/Library/Application Support/SMSFiller/sms_reader`, or the Python
   interpreter if the source version was installed). Replacing the reader
   binary can reset this grant, so recheck it after an update.
4. On your iPhone: **Settings → Messages → Text Message Forwarding → enable this Mac**.
5. Restart Firefox, open a site's verification page, request a code — it auto-fills + submits.

## Security & privacy

- Reads **your own** SMS and email codes **locally** — no telemetry, no server.
- Email scanning is limited to recently modified `.emlx` files (two-day window),
  never logs message contents, stores only a short code context snippet, and
  writes the cache with user-only permissions (`0600`).
- The add-on is signed by **Mozilla (AMO)** when distributed; the native binaries
  are Developer-ID signed + notarized in release builds.
- **Full Disk Access** is a macOS privacy grant needed to read Messages and Mail;
  only enable it if you trust the source.
