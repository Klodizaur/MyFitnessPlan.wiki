# Building the Desktop App

The desktop app (`desktop/`) packages the web app into an installable app with a menu-bar/tray icon: a **`.dmg`** for macOS and an **`.exe`** for Windows (an **AppImage** for Linux is supported too, but not published yet). It doesn't reimplement anything: it runs the compiled server and serves the same web interface.

---

## How it works

- On launch it takes a **free port**, starts the server on `127.0.0.1:<port>` (this computer only) and loads the window from it. There's no fixed port to clash with.
- **Share on Local Network** (off by default) binds `0.0.0.0` on port **7777** instead (or a free one if 7777 is taken), so phones, tablets and the TV can connect. The choice is saved in `desktop-config.json` next to the database, and changing it restarts the server.
- `better-sqlite3` is rebuilt for Electron when packaging, and **ffmpeg** and **yt-dlp** are bundled and put on the server's `PATH`.
- Closing the window keeps the app running in the tray, and only one copy can run at a time.

---

## Run it in development

Install dependencies once, in the repository root and in `desktop/`:

```bash
npm install
```

```bash
cd desktop && npm install
```

Then, from `desktop/`:

```bash
npm start
```

It runs the usual `npm run dev` (server on :3000, Vite on :5173) and opens a desktop window against it. If the dev servers are already running, it uses them.

---

## Build an installer

Native modules and ffmpeg can't be cross-compiled, so **each installer has to be built on its own OS**. From `desktop/`:

| Target | Command | Output |
|---|---|---|
| macOS | `npm run dist:mac` | `release/*.dmg` |
| Windows | `npm run dist:win` | `release/*.exe` |
| Linux | `npm run dist:linux` | `release/*.AppImage` |

### On GitHub
To build **macOS and Windows** without a Windows machine, push a **`v*`** tag (for example `v2.1.0`), or run the **Build desktop installers** workflow by hand. `.github/workflows/build-desktop.yml` builds each on its own runner and attaches the installers to the run as **artifacts**. See [Releasing](Releasing).

### Signing
Builds are currently **unsigned**, which is why macOS (Gatekeeper) and Windows (SmartScreen) warn on first launch. Signed builds would need an Apple Developer ID with notarisation, and a Windows code-signing certificate.

---

## Where the app keeps its data

| | |
|---|---|
| macOS | `~/Library/Application Support/MyFitnessPlan/data` |
| Windows | `%APPDATA%\MyFitnessPlan\data` |
| Linux | `~/.config/MyFitnessPlan/data` |

To bring your development data across, copy `server/data/*` into that folder **before** the app's first launch.

---

## Environment the app sets for the server

| Variable | Meaning |
|---|---|
| `PORT`, `HOST` | Where the server listens (defaults `3000` / `0.0.0.0` when run on its own) |
| `MYFITNESSPLAN_CLIENT_DIR` | Serve the built client from this folder (unset in development) |
| `MYFITNESSPLAN_VERSION` | The version shown in the app |

None of these are set by `npm run dev`, so development is unaffected.

---

**Related:** [Building the TV App](Building-the-TV-App) · [Releasing](Releasing) · [Project Structure and Architecture](Project-Structure-and-Architecture)
