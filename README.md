# Stellar AIO Cookie Relay

A cookie relay system for [Stellar AIO](https://stellaraio.com). Harvester machines (Mac with Safari, Windows/Mac with Firefox, or any machine with the Stellar Chrome extension) intercept Target.com cookies and push them in real time to a central relay server. A Chrome receiver extension on your main botting machine pulls them down and injects them into Stellar.

> **Responsible use:** Browser cookies are account credentials. Use this project only with accounts and devices you own or are authorized to operate. Never publish session keys, cookie payloads, or screenshots containing them. This project is not affiliated with Target or Stellar AIO.

---

## Table of Contents

1. [System Overview](#1-system-overview)
2. [Quick-start Summary](#2-quick-start-summary)
3. [Part 1 — Relay Server](#3-part-1--relay-server)
4. [Part 2 — Chrome Extension (Stellar Machine)](#4-part-2--chrome-extension-stellar-machine)
5. [Part 3 — Safari Sender (Mac Harvester)](#5-part-3--safari-sender-mac-harvester)
6. [Part 4 — Firefox Sender (Windows/Mac Harvester)](#6-part-4--firefox-sender-windowsmac-harvester)
7. [How the Session Key Works](#7-how-the-session-key-works)
8. [Harvest Scheduler](#8-harvest-scheduler)
9. [Receiver Dashboard](#9-receiver-dashboard)
10. [Troubleshooting](#10-troubleshooting)
11. [File Layout](#11-file-layout)

---

## 1. System Overview

```
┌─────────────────────────────────────────────────────────────────────┐
│                          HARVESTER MACHINES                         │
│                                                                     │
│  Mac                      Windows/Mac/Linux         Any machine     │
│  ┌─────────────┐          ┌─────────────────┐      ┌────────────┐  │
│  │Safari Sender│          │Firefox Sender   │      │Chrome Ext  │  │
│  │(MV3 Ext)    │          │(MV2 Ext)        │      │(Sender mode│  │
│  └──────┬──────┘          └───────┬─────────┘      └─────┬──────┘  │
│         │                         │                       │         │
└─────────┼─────────────────────────┼───────────────────────┼─────────┘
          │      Socket.IO          │                       │
          ▼                         ▼                       ▼
    ┌──────────────────────────────────────────────────────────┐
    │              RELAY SERVER  (Node.js / Express)           │
    │   POST /api/relay/session  — creates a session room      │
    │   Socket.IO joinRoom / pushCookies / receiveCookies      │
    └──────────────────────────────────────────────────────────┘
                               │
                               │ Socket.IO (receiveCookies)
                               ▼
                   ┌───────────────────────┐
                   │  Chrome Ext (Receiver)│  ← on Stellar machine
                   │  injects into Stellar │
                   │  localhost:48220      │
                   └───────────────────────┘
```

**One relay server** can serve many sessions at once. Each session has its own isolated room — senders and receivers only share cookies within their session.

---

## 2. Quick-start Summary

| Step | Who does it | What to do |
|---|---|---|
| 1 | **You** (any machine) | Deploy the relay server (see §3) |
| 2 | **Botting machine** | Load Chrome extension, set mode → **Receiver**, paste session key, click Connect |
| 3 | **Harvester machine** | Load the appropriate sender extension, enter relay URL, click **Generate Session Code** |
| 4 | **You** | Copy the full session key from the sender popup and paste it into the receiver popup |
| 5 | **Harvester** | Browse target.com while logged in — cookies flow automatically |

---

## 3. Part 1 — Relay Server

### What it is
A Node.js/Express server with Socket.IO. It creates isolated rooms, authenticates senders and receivers with a shared secret, and forwards cookie payloads in real time. Rooms are in-memory and expire after 24 hours of inactivity.

### Running locally (development)

```bash
# Install dependencies
pnpm install

# Start the relay server (binds to $PORT, default 3000)
pnpm --filter @workspace/api-server run dev
```

The server prints its URL when it starts. You can test it with:

```bash
curl -X POST http://localhost:3000/api/relay/session
# → { "code": "AB3XYZ", "secret": "64hexchars..." }
```

### Deploying to production

You need a **publicly reachable HTTPS URL** so that browser extensions on different machines can connect. The easiest options:

| Option | Notes |
|---|---|
| **Replit Deploy** | Click the Deploy button in this workspace. Gives you a permanent `*.replit.app` URL. |
| **Railway / Render / Fly.io** | Push the repo; point the start command at `pnpm --filter @workspace/api-server run start` |
| **VPS with nginx reverse proxy** | Standard Node.js deployment; bind to port 80/443 with SSL termination |

> **Important:** Extensions enforce HTTPS for socket connections. Use `https://` in the relay URL field, never plain `http://` in production.

### Environment variables

| Variable | Default | Description |
|---|---|---|
| `PORT` | `3000` | Port the server listens on |
| `RELAY_TTL_MS` | `86400000` (24 h) | How long idle rooms live before expiry |
| `SESSION_SECRET` | *(auto-generated)* | Express session secret — set explicitly in production |

---

## 4. Part 2 — Chrome Extension (Stellar Machine)

This is the **main Stellar AIO Chrome extension** (`stellar-extension/`). It runs on the machine where Stellar AIO is installed and can operate in three modes: **Standalone** (normal Stellar usage), **Sender** (harvest + relay out), or **Receiver** (receive cookies from the relay and inject into Stellar).

### Loading the extension

1. Open Chrome and go to `chrome://extensions`.
2. Enable **Developer mode** (toggle top-right).
3. Click **Load unpacked**.
4. Select the `stellar-extension/` directory (the one containing `manifest.json`).
5. The Stellar AIO extension icon appears in your toolbar.

> If you're replacing an existing Stellar AIO extension, remove the old one first to avoid conflicts.

### Setting up as a Receiver (most common setup)

This is the botting machine that receives cookies from harvesters.

1. Click the Stellar AIO toolbar icon.
2. Under **Mode**, select **Receiver**.
3. Enter your **Relay Server URL** (e.g. `https://your-relay.replit.app`).
4. Paste the **Session Key** you received from the sender machine (format: `ABCXYZ:64hexchars`).
5. Click **Connect**.
6. The status indicator turns green when connected. The **Sender Dashboard** shows connected harvester devices as they join.

Once connected, any cookies pushed by senders appear in the dashboard and are automatically forwarded to Stellar at `localhost:48220`.

### Setting up as a Sender (Chrome as harvester)

If you want Chrome itself to be a harvester (instead of or in addition to Safari/Firefox):

1. Under **Mode**, select **Sender**.
2. Enter your **Relay Server URL**.
3. Click **Generate Session Code** — a 6-character code appears.
4. Click **Copy full session key** and share it with the receiver machine.
5. Stellar's cookie interception runs automatically in the background.

> **How Chrome harvesting works:** The extension intercepts the `shapeHeaders` socket event that Stellar emits and forwards the cookie payload to the relay. Stellar must be running and sending cookies for this to work. You can optionally enable the **Harvest Scheduler** to only forward during specific hours of the day.

---

## 5. Part 3 — Safari Sender (Mac Harvester)

The Safari extension (`safari-extension/`) runs on a Mac and pushes Target.com cookies directly from the browser's cookie store — no Stellar installation needed.

### Prerequisites

| Requirement | Minimum |
|---|---|
| macOS | 12 Monterey+ |
| Safari | 15+ |
| Xcode | 14+ |
| Apple Developer account | Free account works for local use |

### Step 1 — Build the Xcode project

Apple requires Safari extensions to be wrapped in a native macOS app. Use the one-command converter:

```bash
# Run from the repo root
xcrun safari-web-extension-converter safari-extension \
  --app-name "Stellar AIO Safari Sender" \
  --bundle-identifier com.stellaraio.safari-sender \
  --language Swift \
  --macos-only \
  --no-open
```

This creates a `Stellar AIO Safari Sender/` Xcode project directory beside `safari-extension/`. Open it in Xcode and hit **Run** (⌘R) to build and install the host app.

> A pre-built Xcode scaffold is also in `safari-extension/XcodeProject/` if you prefer to wire it manually — see `safari-extension/README.md` for details.

### Step 2 — Enable unsigned extensions in Safari

Safari blocks unsigned extensions by default. Enable developer mode once:

1. **Safari → Settings → Advanced** → check **Show Develop menu in menu bar**.
2. **Develop → Allow Unsigned Extensions** (re-enable this after each Safari restart).
3. **Safari → Settings → Extensions** → toggle **Stellar AIO Safari Sender** on.
4. When prompted, grant permission for `target.com`.

### Step 3 — Generate a session code

1. Click the **Stellar AIO** toolbar button in Safari.
2. Enter your **Relay Server URL**.
3. Click **Generate Session Code** — a 6-character code appears.
4. Click **Copy full session key** — the full `CODE:secret` string is copied to clipboard.
5. Send this key to the receiver machine (Signal, iMessage, etc.) and paste it into the Chrome receiver popup.

### Step 4 — Browse Target.com

Log into target.com in Safari. The extension automatically detects cookie changes and pushes them to the relay within seconds. No further action needed.

---

## 6. Part 4 — Firefox Sender (Windows/Mac Harvester)

The Firefox extension (`firefox-extension/`) is an MV2 WebExtension with a persistent background page. It works on Windows, macOS, and Linux.

### Loading for testing (no packaging required)

1. Open Firefox and navigate to `about:debugging`.
2. Click **This Firefox** in the left sidebar.
3. Click **Load Temporary Add-on…**
4. Select any file inside the `firefox-extension/` directory (e.g. `manifest.json`).
5. The extension icon appears in the toolbar.

> Temporary add-ons are removed when Firefox closes. For a persistent install, package it as `.xpi` (below).

### Packaging as .xpi (persistent install)

```bash
cd firefox-extension
zip -r ../stellar-aio-firefox-sender.xpi .
```

To install the `.xpi`:

1. Open `about:config` in Firefox.
2. Search for `xpinstall.signatures.required` and set it to `false`.
   - Firefox Developer Edition and Nightly allow unsigned extensions by default without this step.
3. Drag the `.xpi` into Firefox, or go to **File → Open File**.

The extension persists across Firefox restarts once installed this way.

### Using the Firefox sender

1. Click the **Stellar AIO** toolbar button.
2. Enter your **Relay Server URL**.
3. Click **Generate Session Code**.
4. Click **Copy full session key** and share it with the receiver.
5. Browse target.com while logged in — cookies are pushed automatically on change.
6. Use the **⚡ Send cookies now** button to push immediately without waiting for a cookie-change event (useful to confirm the relay is working on first setup).

---

## 7. How the Session Key Works

Every relay session uses a **two-part key**:

```
ABCXYZ:a1b2c3d4e5f6...  (6-char code : 64-char hex secret)
```

| Part | Purpose |
|---|---|
| **6-char code** (`ABCXYZ`) | Human-readable room identifier. Safe to say aloud or screenshot. |
| **64-char hex secret** | Cryptographic authenticator. Anyone who has this can join the room. Keep it private. |

**Flow:**
1. The sender clicks **Generate Session Code** → the relay server creates a new room and returns both parts.
2. The sender clicks **Copy full session key** → the full `CODE:secret` string goes to the clipboard.
3. The receiver pastes the full key into the **Session Key** field → the Chrome extension validates both parts before connecting.

Sessions expire 24 hours after the last activity. Generate a new code for a new session.

---

## 8. Harvest Scheduler

All three sender extensions support a **daily time-window scheduler**. Instead of pushing cookies 24/7, you can restrict harvesting to specific hours — useful for scheduled drops where you only want fresh cookies within a short window before the drop.

### Setting it up

1. In the sender popup, find the **Harvest Scheduler** section.
2. Toggle it **on**.
3. Set a **Start** time and a **Stop** time (24-hour format, local time on that machine).
4. Click anywhere else — the schedule is saved immediately.

### What happens

| State | Status chip | Behavior |
|---|---|---|
| Inside the window | 🟢 **Active · stops at HH:MM** | Cookies are harvested and pushed normally |
| Outside the window | ⏰ **Waiting · starts at HH:MM** | Cookie events are ignored; no relay traffic |
| Schedule disabled | *(chip hidden)* | Cookies are always harvested (no restriction) |

- The scheduler uses browser alarms (`chrome.alarms` / `browser.alarms`) that **survive browser restarts and popup closes** — you don't need to keep the popup open.
- If the browser starts during an active window, harvesting activates immediately on load.
- Midnight-crossing windows work correctly (e.g. 22:00 → 06:00).

---

## 9. Receiver Dashboard

When the Chrome extension is in **Receiver** mode and connected, the popup shows a live sender dashboard:

| Column | Meaning |
|---|---|
| Browser icon + name | Which browser/OS the sender is running |
| Hostname | Machine name of the sender device (if available) |
| Cookies | Number of cookies received from this sender so far |
| Last seen | How recently this sender pushed cookies |

The dashboard updates in real time as senders connect, push cookies, or disconnect.

---

## 10. Troubleshooting

### Relay server

| Symptom | Fix |
|---|---|
| `Failed: Server returned 5xx` when generating code | Relay server is down or crashed — check server logs |
| Extension shows **Error** after generating code | Relay URL is wrong or unreachable from that machine; confirm HTTPS |
| Cookies arrive at relay but never reach Stellar | Confirm Chrome extension is in **Receiver** mode and Stellar is running at `localhost:48220` |

### Chrome extension

| Symptom | Fix |
|---|---|
| **Relay: Disconnected** immediately after connecting | Wrong session key, or relay server restarted and invalidated the room — generate a new code |
| Receiver shows 0 senders even with harvesters connected | Senders joined a different session code — regenerate and re-share the key |
| Extension disappears from toolbar after Chrome restart | It's still installed — pin it via the puzzle-piece menu |

### Safari extension

| Symptom | Fix |
|---|---|
| Extension doesn't appear in Safari Settings | Xcode build didn't succeed or the host app isn't running — run the app once from Xcode |
| Extension reappears as disabled after Safari restart | Re-enable **Develop → Allow Unsigned Extensions** (required every restart until the app is code-signed) |
| No cookies pushed after browsing target.com | Check that you granted permission for `target.com` in Safari Settings → Extensions |

### Firefox extension

| Symptom | Fix |
|---|---|
| Extension removed after Firefox closes | It was loaded as a temporary add-on — package as `.xpi` for a persistent install |
| `.xpi` rejected as unsigned | Use Firefox Developer Edition / Nightly, or set `xpinstall.signatures.required = false` in `about:config` |
| `browser is not defined` in console | You accidentally loaded the extension in Chrome — use Firefox |
| Cookies not pushed | Click **⚡ Send cookies now** to test. If that works, the cookie-change listener may not be firing — try logging out and back in to target.com |

### Harvest Scheduler

| Symptom | Fix |
|---|---|
| Status chip shows **Waiting** but it's past the start time | The alarm may have been lost if the browser was closed before the window opened — toggle the schedule off and back on to re-arm the alarm |
| Scheduler keeps pushing outside the configured window | Check that the times are set in the **local time** of the harvester machine, not UTC |

---

## 11. File Layout

```
.
├── artifacts/
│   └── api-server/          Relay server (Node.js, Express, Socket.IO)
│       └── src/
│           ├── index.ts     Entry point — creates HTTP server + attaches Socket.IO
│           ├── app.ts       Express app, routes
│           ├── routes/
│           │   └── relay.ts POST /api/relay/session endpoint
│           └── lib/
│               └── relayManager.ts  Room store, auth, pushCookies handler
│
├── stellar-extension/       Chrome extension (Stellar machine — sender OR receiver)
│   ├── manifest.json
│   ├── src/
│   │   ├── background.js    Service worker entry
│   │   ├── relayManager.js  Relay client, scheduler, message router
│   │   ├── socketManager.js Stellar WebSocket interceptor
│   │   ├── stellar_content.js  Content script (stellaraio.com)
│   │   ├── popup.html
│   │   └── popup.js
│   ├── assets/              Bundled socket.io, tailwindcss, icons
│   └── dnr.json             Declarative net request rules
│
├── safari-extension/        Safari Web Extension (Mac harvester)
│   ├── manifest.json
│   ├── src/
│   │   ├── background.js    SW: cookie-change listener, alarm handler, harvestAndPush()
│   │   ├── relayManager.js  Relay client + time-window scheduler
│   │   ├── popup.html
│   │   └── popup.js
│   ├── assets/
│   ├── XcodeProject/        Swift host app boilerplate
│   └── README.md            Safari-specific setup guide
│
├── firefox-extension/       Firefox WebExtension (Windows/Mac/Linux harvester)
│   ├── manifest.json        MV2 — persistent background page
│   ├── src/
│   │   ├── background.js    Cookie-change listener, alarm handler, harvestNow handler
│   │   ├── relayManager.js  Relay client + time-window scheduler
│   │   ├── popup.html
│   │   └── popup.js
│   ├── assets/
│   └── README.md            Firefox-specific setup guide
│
└── README.md                This file
```
