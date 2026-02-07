<div align="center">
  <img src="assets/oryn.png" alt="Oryn" width="180" />
  <h1>Oryn</h1>
  <p><b>Self-hosted music engine</b> with a Windows backend, desktop player, and Android app.</p>
</div>

---

## Overview
Oryn is a private music system for your own library. Run the backend service, then connect from the desktop or mobile app to stream your tracks.

## What’s Included
- **Backend installer (.exe):** Oryn Backend service (tray app + local API)
- **Desktop app (.exe):** Oryn desktop player
- **Android app (.apk):** Oryn mobile player

## Quick Start
1. **Install the backend**
   - Run the backend installer.
   - On first run, choose your media folder.
   - Default API endpoint: `http://localhost:8787`

2. **Install the desktop app**
   - Run the desktop installer.
   - In Settings, set the Endpoint to your backend URL.
   - Log in with the admin credentials shown by the backend.

3. **Install the Android app**
   - Sideload the APK.
   - Set the Endpoint in Settings to your backend URL.
   - Log in with your user credentials.

## Usage Notes
- **Local use:** `http://localhost:8787`
- **Network use:** `http://<your-server-ip>:8787` or your DDNS URL
- The backend must be running for streaming and login.

## Troubleshooting
- If login fails, confirm the endpoint is reachable (`/health` should return `{ ok: true }`).
- For remote access, ensure port **8787** is forwarded and allowed in your firewall.

---

<div align="center">
  Built for Oryn
</div>
