# Collaboration Code Editor

A real-time collaborative code editor built with React, Vite, Express, and Socket.IO. Multiple users can join the same room and edit a shared code document live.

## Features

- Create or join a room using a room ID
- Real-time code synchronization using Socket.IO
- Live participant count and connected-user indicator
- Language selector (JavaScript, Python, HTML, CSS, Java)
- Copy code to clipboard
- Download the current code as a file
- Responsive editor interface

## Requirements

- Node.js 18 or newer
- npm

## Run locally

Open two terminals in the project folder.

### Terminal 1 — start the collaboration server

```bash
cd server
npm install
npm run dev
```

The server runs at `http://localhost:4000`.

### Terminal 2 — start the React application

```bash
cd client
npm install
npm run dev
```

Open `http://localhost:5173` in your browser.

## Test collaboration

1. Open the app in two browser tabs or on two devices on the same network.
2. Enter the same room ID in both tabs (for example, `team-room-1`).
3. Click **Join room** in both tabs.
4. Type in the editor in one tab. The other tab receives the updated code.

For testing across devices on the same Wi-Fi, configure `VITE_SERVER_URL` in `client/.env` to use the computer's LAN IP address, and make sure port 4000 is reachable. For internet deployment, deploy the server and client separately and set `VITE_SERVER_URL` to the deployed server URL.

## Project structure

```text
collaboration-code-editor/
├── client/
│   ├── index.html
│   ├── package.json
│   ├── vite.config.js
│   └── src/
│       ├── App.jsx
│       ├── main.jsx
│       └── style.css
└── server/
    ├── package.json
    └── index.js
```

## How it works

- React provides the user interface and editor.
- Vite runs the frontend development server.
- Express hosts the Socket.IO collaboration server.
- Socket.IO broadcasts code changes to other users in the same room.
- Each room keeps its current code and language in server memory while the server is running.

## Important notes

- This is an educational project, not a production-grade editor.
- The server stores room content in memory; restarting the server clears rooms.
- This version synchronizes the latest full document value. It does not include operational transforms or CRDT conflict resolution, so simultaneous keystrokes may overwrite each other.
- Add authentication, persistent storage, rate limiting, and a CRDT library before production use.
