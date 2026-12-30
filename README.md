# LocalShare

Browser-based peer-to-peer (P2P) file transfer and messaging web application for local networks. Devices pair via QR code and exchange files directly without uploading them to an intermediary server.

![LocalShare Preview](./image.png)

## Tech Stack
- **Frontend:** React, JavaScript, HTML5 / CSS
- **P2P Transport:** WebRTC (DataChannels)
- **Signaling Server:** ASP.NET Core (C#), SignalR

## Key Features
- **QR-Code Room Pairing:** Connect desktop and mobile devices on the same local network without accounts or cloud storage.
- **Direct P2P Transfer & Chat:** Drag-and-drop file sharing, upload progress tracking, and real-time messaging over WebRTC DataChannels.
- **Media Previews & Batch Download:** Inline previews for images and videos, including automatic HTML5 video thumbnails (`#t=0.1`) and multi-file downloads.

## Engineering Notes
- **Session Recovery on Refresh:** Persists the room ID in the URL via `history.replaceState` (`?room=...`) and caches session state in `sessionStorage` so page reloads or screen locks do not wipe active room data.
- **Disconnect Synchronization:** Sends an explicit `{"type": "disconnect"}` signal over WebRTC right before closing so the peer resets cleanly instead of hanging in a ghost room.
- **LAN HTTP Fallback:** Because browsers restrict the Web Crypto API (`AES-256`) on non-HTTPS local IPs, added a lightweight room-keyed XOR/Base64 fallback encoding for local HTTP testing alongside WebRTC's built-in transport layer.

## Running Locally

### 1. Start the Signaling Server
```bash
cd LocalShare.Server
dotnet run
```

### 2. Start the Client
```bash
cd LocalShare.Client
npm install
npm run dev
```
