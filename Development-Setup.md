# Development Setup

Run MyFitnessPlan from source to work on it.

---

## Requirements

- **Node.js 20 or newer**, and npm.
- **ffmpeg** on your `PATH`, used for thumbnails, video lengths and converting videos a device can't play (the desktop app bundles its own). macOS: `brew install ffmpeg`; Windows: e.g. `winget install ffmpeg`.
- *(Optional)* **yt-dlp** on your `PATH`, only to work on [YouTube imports](YouTube-Playlists).
- **Git.**

---

## Run it

```bash
git clone https://github.com/Klodizaur/MyFitnessPlan.git
```

```bash
cd MyFitnessPlan
```

```bash
npm install
```

```bash
npm run dev
```

`npm install` at the root installs both workspaces, `client` and `server`. `npm run dev` starts both together:

| | Address | |
|---|---|---|
| **Client** (Vite, React) | http://localhost:5173 | **open this one** |
| **Server** (Fastify API) | http://localhost:3000 | |

Vite forwards `/api`, `/videos`, `/thumbnails` and `/plan-backgrounds` to the server, so the client always uses relative URLs. Both reload as you edit.

On first run the app creates its database. Point **Settings → Workouts → Video Library Path** at a folder of a few test videos and click **Scan**.

---

## Your development data

The development server keeps its data in **`server/data/`** (database, thumbnails, plan covers). It's ignored by git and separate from the desktop app's data, so you can experiment freely. To start from scratch, stop the server and delete that folder.

---

## Scripts

| Where | Command | Does |
|---|---|---|
| root | `npm run dev` | Server and client together, with reload |
| root | `npm run build` | Builds the client and compiles the server |
| root | `npm run start` | Runs the compiled server |
| `client/` | `npm run dev` / `build` / `preview` | The client on its own |
| `server/` | `npm run dev` / `build` / `start` | The server on its own |
| `desktop/` | `npm start` | The desktop app against your dev servers. See [Building the Desktop App](Building-the-Desktop-App) |

---

## Trying it on a phone or tablet

By default the dev client only listens on `localhost`. To open it from another device on your Wi-Fi, start it with `MYFITNESSPLAN_LAN=1`:

```bash
MYFITNESSPLAN_LAN=1 npm run dev
```

Then open `http://<your-computer's-IP>:5173` on the device.

---

## Troubleshooting

- **Port already in use:** the server reads `PORT` (and `HOST`) from the environment, e.g. `PORT=3001 npm run dev -w server`. The client expects the API on port 3000 (see `client/vite.config.ts`).
- **No thumbnails:** check that `ffmpeg -version` works in your terminal.
- **YouTube import says it's unavailable:** install yt-dlp and check `yt-dlp --version`.

---

**Next:** [Project Structure and Architecture](Project-Structure-and-Architecture) · [Contributing](Contributing)
