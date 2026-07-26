# ProofShot — Hermes WebUI Extension

A sidebar panel for [ProofShot](https://github.com/AmElmo/proofshot) visual verification, integrated directly into the [Hermes WebUI](https://github.com/ChonSong/hermes-webui).

## Features

- **Rail button** — click the ``◉`` icon in the sidebar rail to open the ProofShot panel
- **Session status** — shows whether ProofShot is installed and whether a recording is active
- **Start/Stop controls** — start and stop ProofShot recordings from the panel (requires the sidecar)
- **Artifact browser** — lists recent ProofShot sessions with screenshots, errors, and durations
- **Sidecar** — Python HTTP server that proxies ProofShot CLI commands to the browser extension

## Structure

```
skills/hermes-webui/
├── README.md               # This file
├── extension.json          # Gallery metadata (RFC 0001 schema)
├── manifest.json           # Runtime loader manifest
├── assets/
│   ├── proofshot.js        # Extension browser logic
│   └── proofshot.css       # Extension styles
└── sidecar/
    └── sidecar.py          # Python sidecar for CLI interaction
```

## Manual Install

### 1. Copy extension files

```bash
# Determine your WebUI state dir (dev vs main)
# Dev instance (common):
EXT_DIR="$HOME/.hermes/webui-dev/extensions/proofshot"

# Production instance:
# EXT_DIR="$HOME/.hermes/webui/extensions/proofshot"

mkdir -p "$EXT_DIR"/{assets,sidecar}

cp skills/hermes-webui/manifest.json "$EXT_DIR/"
cp skills/hermes-webui/extension.json "$EXT_DIR/"
cp skills/hermes-webui/assets/* "$EXT_DIR/assets/"
cp skills/hermes-webui/sidecar/sidecar.py "$EXT_DIR/sidecar/"
```

### 2. Register in the install manifest

Add an entry to `extension-install-manifest.json` in the WebUI state dir:

```json
"proofshot": {
  "version": "0.1.0",
  "files": [
    "extension.json",
    "manifest.json",
    "assets/proofshot.js",
    "assets/proofshot.css",
    "sidecar/sidecar.py"
  ],
  "installed_at": "2026-07-26T00:00:00Z"
}
```

### 3. Restart the WebUI

```bash
systemctl --user restart hermes-webui-dev.service
```

### 4. Start the sidecar

```bash
cd ~/.hermes/webui-dev/extensions/proofshot/sidecar
python3 sidecar.py &
```

Or add it to a systemd user service for automatic startup.

## How it works

The extension adds a ``◉`` rail button to `aside.sidebar` (inserted before `.rail-spacer`). Clicking it toggles a `panel-view` panel that:

1. **On open**: calls the sidecar's `/health`, `/which`, `/session`, and `/artifacts` endpoints
2. **Every 10s**: auto-refreshes status and artifact list while the panel is open
3. **Start/Stop**: sends POST requests to `/start` and `/stop` on the sidecar, which wraps the `proofshot` CLI

## Sidecar API

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/health` | GET | Returns `{"status": "ok"}` |
| `/which` | GET | Returns proofshot binary path and version |
| `/session` | GET | Returns current session status (idle/recording) |
| `/artifacts` | GET | Lists artifact sessions with metadata |
| `/start` | POST | Starts a new ProofShot session |
| `/stop` | POST | Stops the active session |

## Requirements

- ProofShot CLI: `npm install -g proofshot`
- Hermes WebUI (dev or main instance)
- Python 3 (for the sidecar)
