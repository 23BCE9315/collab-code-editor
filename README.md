# CodeCollab IDE

> A real-time collaborative code editor that runs in the browser. Edit the same files together, see each other's cursors live, and give every user their own real terminal, with role-based access control enforced on the server.

![React](https://img.shields.io/badge/React-TypeScript-61DAFB?logo=react&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-Express-339933?logo=nodedotjs&logoColor=white)
![Socket.IO](https://img.shields.io/badge/Socket.IO-real--time-010101?logo=socketdotio&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47A248?logo=mongodb&logoColor=white)
![Monaco](https://img.shields.io/badge/Monaco-Editor-007ACC)

<!--
Add screenshots to docs/screenshots/ and uncomment:

![Editor](docs/screenshots/editor.png)
![Terminal](docs/screenshots/terminal.png)
-->

---

## Table of contents

- [Overview](#overview)
- [Features](#features)
- [Tech stack](#tech-stack)
- [Architecture](#architecture)
- [Roles and permissions](#roles-and-permissions)
- [Project structure](#project-structure)
- [Getting started](#getting-started)
- [Environment variables](#environment-variables)
- [Using the app](#using-the-app)
- [API reference](#api-reference)
- [Socket.IO events](#socketio-events)
- [Security notice and known limitations](#security-notice-and-known-limitations)
- [Roadmap](#roadmap)
- [Troubleshooting](#troubleshooting)
- [Author](#author)

---

## Overview

Remote teams usually can't edit one file together without committing, pushing, or sharing a screen. CodeCollab IDE puts a VS Code-style workspace in a shared room: everyone in the room edits the same files with live cursors, chats, and runs code from their own terminal.

Each room is backed by a real folder on the server (`workspaces/<roomId>/`), so the terminal runs against real files with real tools (`python`, `node`, `git`, `npm`, ...).

---

## Features

### Collaboration
- **Real-time editing.** Every change is broadcast to everyone else in the room over Socket.IO.
- **Live cursors and selections.** Each teammate gets a colour and a name label that floats above their cursor and fades after 2 seconds of inactivity.
- **Typing indicators** and **follow mode** (jump along with a teammate's cursor).
- **Team chat** (persisted, last 300 messages) and an **activity log** (persisted, last 200 events).

### Access control
- Three roles: **Owner**, **Editor**, **Viewer**.
- Roles are stored in MongoDB per user, so they survive refreshes and restarts.
- Every action is checked **on the server**. Hiding buttons in the UI is only cosmetic.
- The owner can change other users' roles live.

### Workspace and files
- One real folder per room on the server.
- Create, rename, delete and move files and folders (drag and drop into folders).
- Debounced autosave to disk (1.5 seconds after you stop typing).
- **Path traversal protection** (`safeResolve`) on every file operation.
- **Open Folder** loads a local folder into the editor (see [limitations](#security-notice-and-known-limitations)).
- VS Code-style explorer with file icons, tabs, breadcrumbs and a command palette.

### Terminal and code execution
- **One independent shell per user** (not shared), powered by `node-pty` and rendered with `xterm.js`.
- Multiple terminal tabs, resize support, scrollback replay, restart and kill.
- **Run File** picks a command by extension: Python, JavaScript, TypeScript (`ts-node`), Java, C, C++, Go, Rust, Ruby, PHP and Shell.
- **Run Project** detects `package.json`, `requirements.txt`, `main.py`, Go files or `Cargo.toml` and runs the matching command.
- Default shell: `cmd.exe` on Windows, `$SHELL` (falling back to bash/zsh/sh) on Linux and macOS.

### AI Copilot
- **Chat**, **Fix Bug** and **Explain** modes.
- Sends the current file, language, selected code and recent terminal output as context.

### Authentication
- Google sign-in through Firebase Authentication.

---

## Tech stack

| Layer | Technology | Used for |
|---|---|---|
| Frontend | React, TypeScript, Vite | UI and state |
| Editor | Monaco Editor (`@monaco-editor/react`) | Code editing, remote cursor decorations |
| Terminal UI | xterm.js (`@xterm/xterm`, fit addon) | Terminal rendering in the browser |
| Real time | Socket.IO | Code sync, cursors, chat, terminal I/O |
| Backend | Node.js, Express | REST API and socket server |
| Database | MongoDB with Mongoose | Roles, room metadata, chat, activity |
| Terminal backend | node-pty | Real pseudo-terminal shell sessions |
| Auth | Firebase Authentication | Google sign-in |
| Storage | Local filesystem | File contents, one folder per room |

---

## Architecture

```mermaid
flowchart LR
    Browser["Browser<br/>React, Monaco, xterm.js"]
    Server["Node.js server<br/>Express + Socket.IO"]
    Mongo[("MongoDB<br/>roles, chat, activity")]
    Disk[/"Disk<br/>workspaces/ROOM_ID/"/]
    PTY["node-pty<br/>one shell per user"]

    Browser -->|"REST"| Server
    Browser <-->|"Socket.IO real-time"| Server
    Server --> Mongo
    Server --> Disk
    Server --> PTY
    PTY --> Disk
```

### How one keystroke travels

1. Monaco fires a change event in the browser.
2. The client emits `code-change` with the room id, file name and new content.
3. The server checks the sender's role (`canEdit`).
4. The server broadcasts `receive-code` to everyone else in the room.
5. A debounce timer (key: `roomId::fileName`) resets. After 1.5 seconds without typing, the file is written to disk.

### How the terminal works

1. xterm.js captures keystrokes and the client emits `terminal-input`.
2. The server checks the role and writes the data to that user's PTY.
3. The shell's output is emitted back as `terminal-output` and rendered by xterm.js.

### Design decisions

- **Files on disk, metadata in MongoDB.** The terminal needs real files at real paths, writes are frequent, and MongoDB documents have a 16 MB limit.
- **One PTY per socket, not per room.** Users keep their own working directory and processes, like separate terminal windows.
- **Server-side authorization.** Each socket event handler checks the role before doing anything.
- **Race-condition handling on join.** Terminal input that arrives before the role has loaded from MongoDB is queued (`pendingInput`) and flushed once the role is known.
- **Cursor de-duplication.** The server drops cursor events whose position has not changed.

---

## Roles and permissions

| Action | Owner | Editor | Viewer |
|---|:---:|:---:|:---:|
| View files, cursors, chat | Yes | Yes | Yes |
| Edit, create, rename, move files | Yes | Yes | No |
| Type in the terminal, run code | Yes | Yes | No |
| Delete files and folders | Yes | No | No |
| Change other users' roles | Yes | No | No |

The first user to join an empty room becomes **Owner**. Everyone else joins as **Editor** by default. Saved roles are looked up by user id and take priority.

---

## Project structure

```
collab-code-editor/
├── apps/
│   ├── api/                      # Backend
│   │   └── src/
│   │       ├── index.ts          # Express + Socket.IO server, all socket handlers
│   │       ├── terminal.ts       # TerminalManager: one PTY session per socket
│   │       ├── models.ts         # Mongoose models (Room, Activity, ChatMessage)
│   │       ├── runCode.ts        # Code execution router
│   │       ├── routes/
│   │       │   ├── rooms.ts          # Create / look up rooms
│   │       │   ├── ai.routes.ts      # AI Copilot endpoints
│   │       │   └── workspace.routes.ts   # Workspace file list, git clone
│   │       └── services/
│   │           └── workspace.ts  # Filesystem operations + path safety
│   └── web/                      # Frontend
│       └── src/
│           ├── App.tsx           # Editor, explorer, terminal panel, chat, AI panel
│           ├── App.css
│           ├── auth.ts           # Firebase sign-in helpers
│           ├── firebase.ts       # Firebase config
│           ├── socket.ts         # Socket.IO client
│           ├── userColor.ts      # Stable colour per user
│           └── main.tsx
└── README.md
```

---

## Getting started

### Prerequisites

- **Node.js 20.19+** (required by Vite 7)
- **MongoDB**: a local instance or a free MongoDB Atlas cluster
- A **Firebase project** with Google sign-in enabled
- Build tools for the native `node-pty` module:
  - Windows: Visual Studio Build Tools (C++ workload) and Python
  - macOS: Xcode command line tools
  - Linux: `build-essential` and `python3`

### 1. Clone

```bash
git clone https://github.com/YOUR_USERNAME/collab-code-editor.git
cd collab-code-editor
```

### 2. Configure the backend

Create `apps/api/.env`:

```env
MONGO_URI=mongodb://localhost:27017/collab-editor
PORT=4000
CLIENT_ORIGIN=http://localhost:5173
WORKSPACES_ROOT=./workspaces
```

For the AI Copilot, also add your LLM provider's API key to the same file, using the variable name read in `apps/api/src/routes/ai.routes.ts`.

### 3. Configure Firebase

1. Create a project in the [Firebase console](https://console.firebase.google.com/).
2. Go to **Authentication → Sign-in method** and enable **Google**.
3. Register a web app and copy its config into `apps/web/src/firebase.ts`.

### 4. Run

Open two terminals.

```bash
# Terminal 1: API (http://localhost:4000)
cd apps/api
npm install
npm run dev
```

```bash
# Terminal 2: Web (http://localhost:5173)
cd apps/web
npm install
npm run dev
```

Open <http://localhost:5173>, sign in with Google, and create a room.

---

## Environment variables

Set in `apps/api/.env`.

| Variable | Default | Description |
|---|---|---|
| `MONGO_URI` | `mongodb://localhost:27017/collab-editor` | MongoDB connection string |
| `PORT` | `4000` | API and Socket.IO port |
| `CLIENT_ORIGIN` | `http://localhost:5173` | Allowed origin for REST (CORS) |
| `WORKSPACES_ROOT` | `./workspaces` (relative to where the server starts) | Where room folders are created |

> The Socket.IO CORS origins (`http://localhost:5173`, `http://localhost:5174`) and the frontend's API/socket URLs (`http://localhost:4000`) are currently hardcoded. Change them before deploying anywhere other than localhost.

---

## Using the app

1. **Sign in** with Google.
2. **Create a room** (give it a name) or **join** one with a room id or link.
3. **Share the link** with the **Share** button. Anyone who joins can edit by default.
4. Create files from the explorer's **New File** button, or open a local folder with **Open Folder**.
5. Open the **Terminal** (`$ Terminal` button or `Ctrl` + `` ` ``) and run your commands. Each user has their own shell.
6. Use **Run** to run the current file or **Project** to run the whole project.
7. As the owner, use **Roles** to promote or restrict teammates.

**Shortcuts:** `Ctrl+Shift+P` opens the command palette. `Ctrl` + `` ` `` toggles the terminal panel. `Esc` closes menus.

---

## API reference

### REST

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/health` | Health check |
| `POST` | `/api/rooms` | Create a room. Body: `{ roomName, user }`. Returns `{ roomId }` |
| `GET` | `/api/rooms/:id` | Check that a room exists |
| `POST` | `/api/ai/chat` | AI chat about the current file |
| `POST` | `/api/ai/bug-fix` | Suggest a fix using the code and terminal errors |
| `POST` | `/api/ai/explain` | Explain the selected code or the file |
| `GET` | `/api/workspace/:roomId/files` | List a room's workspace files |
| `POST` | `/api/workspace/clone` | Clone a public Git repo into a room's workspace. Body: `{ repoUrl, roomId }` (no UI yet, see [limitations](#security-notice-and-known-limitations)) |
| `*` | `/api/run` | Code execution router (`runCode.ts`) |

AI request bodies include `fileName`, `code`, `language`, and optionally `selectedCode`, `userMessage` and `errorLogs`. Responses contain `explanation`, `fixedCode` and `suggestions`.

---

## Socket.IO events

### Client to server

| Event | Purpose | Permission |
|---|---|---|
| `join-room` / `leave-room` | Enter or leave a room | any |
| `code-change` | Send updated file content | editor, owner |
| `create-file`, `rename-file`, `create-folder`, `rename-folder`, `move-file` | File and folder changes | editor, owner |
| `delete-file`, `delete-folder` | Delete | owner |
| `change-role` | Change a user's role | owner |
| `cursor-move`, `typing`, `stop-typing` | Presence | any |
| `send-chat-message` | Team chat | any |
| `folder-sync` | Announce an opened folder (file paths only) | editor, owner |
| `terminal-join`, `terminal-resize`, `terminal-kill` | Terminal session control | any |
| `terminal-input` | Keystrokes to the user's shell | editor, owner |
| `terminal-ensure`, `terminal-restart`, `terminal-sync-files`, `terminal-run-project`, `run-code` | Run and manage the shell | editor, owner |

### Server to client

| Event | Purpose |
|---|---|
| `your-role`, `room-meta`, `room-users` | Identity and room state |
| `room-files` | Initial file contents for the room |
| `receive-code`, `receive-cursor` | Live edits and cursors |
| `user-typing`, `user-stop-typing` | Typing indicators |
| `file-created`, `file-deleted`, `file-renamed`, `file-moved`, `folder-deleted`, `folder-renamed` | File tree changes |
| `team-activity`, `activity-history` | Activity log |
| `receive-chat-message`, `chat-history` | Chat |
| `terminal-output`, `terminal-history`, `terminal-exit`, `terminal-switch-panel` | Terminal output and state |
| `permission-denied` | An action was rejected by the role check |

---

## Security notice and known limitations

This project is built for learning and demonstration, and for use among **trusted** collaborators. **Do not expose it to the public internet as-is.**

**Security**
- **The terminal is a real shell on the server**, running as the server's OS user and inheriting its environment. Anyone with the Editor role can run arbitrary commands. For any real deployment, run each room's shell in a container or as a restricted user.
- **The server trusts the user identity sent by the browser.** Firebase sign-in happens on the client, and the server does not yet verify Firebase ID tokens.
- **Joining a room by id gives the Editor role by default**, which includes terminal access.
- **`POST /api/workspace/clone` has no authentication or role check.** It replaces the room's workspace and passes the URL to a shell command. Protect or remove it before exposing the server.
- No rate limiting or payload size limits on socket events.

**Functionality**
- **Concurrent editing is last-write-wins.** The whole file is sent on each change, so two people typing in the same file at once can overwrite each other. Operational Transformation or a CRDT (for example Yjs) is the proper fix.
- **Open Folder is local to your browser.** Files appear in your editor, but a file reaches the server workspace (and the terminal) only after it is edited. Large folders with many files can be slow to open.
- **No automatic rejoin after a network drop.** Refreshing the page rejoins the room.
- A page refresh or disconnect ends that user's terminal session and its running processes.
- Room state is held in memory in a single server process, so it does not scale horizontally yet.
- Dotfiles and `node_modules` are not loaded from a room's workspace when someone joins.

---

## Roadmap

- [ ] Verify Firebase ID tokens on the server and derive identity from the token
- [ ] Sandbox terminals (Docker containers or restricted OS users)
- [ ] Conflict-free collaborative editing with Yjs
- [ ] Rejoin the room automatically on socket reconnect
- [ ] Faster Open Folder: lazy file loading, ignore junk folders, windowed file tree
- [ ] Upload a local project into the room workspace so the terminal can run it
- [ ] Rate limiting and payload size limits
- [ ] Redis for shared state and the Socket.IO Redis adapter for scaling out
- [ ] Authentication and UI for Git clone
- [ ] Automated tests for permission logic and path safety
- [ ] Split `App.tsx` into smaller components

---

## Troubleshooting

**The API exits with a MongoDB connection error.**
If you use Atlas, add your current IP address under **Network Access** in the Atlas dashboard. For local development you can use a local MongoDB instead and set `MONGO_URI=mongodb://localhost:27017/collab-editor`.

**`npm install` fails while building `node-pty`.**
`node-pty` is a native module. Install the build tools listed under [Prerequisites](#prerequisites) and try again.

**Windows: `AttachConsole failed` in the terminal.**
The project already disables ConPTY on Windows (`useConpty: false`) and uses `cmd.exe`. Make sure you are running the latest `apps/api/src/terminal.ts`.

**The terminal opens but shows nothing, or typing is ignored.**
Check that the API is running and that the status bar shows **Live**. Closing and reopening the terminal tab starts a fresh session.

**`venv`, `node_modules` or other project files are not found in the terminal.**
The terminal starts in the room's workspace folder, not in your local project. Use `cd` to move to a project on the server machine, or create files inside the editor.

**Login popup is blocked or fails.**
Check that Google sign-in is enabled in your Firebase project and that `localhost` is listed under **Authentication → Settings → Authorized domains**.

---

## Author

Built by Durgamma Purini.
