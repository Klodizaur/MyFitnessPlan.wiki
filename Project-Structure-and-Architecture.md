# Project Structure and Architecture

MyFitnessPlan is a **local web app**: a Node.js server that owns the data and serves videos, and a React client in the browser. The **desktop app** wraps both into an installable app, and the **TV app** is a thin Android shell around the same web interface.

```
┌───────────────┐   HTTP (same origin)   ┌──────────────────────────┐
│ React client  │ ─────────────────────► │ Fastify server           │
│ (browser /    │ ◄───────────────────── │  SQLite · ffmpeg · yt-dlp│
│  Electron /   │   /api  /videos        │  data/ (db, thumbnails…) │
│  TV WebView)  │   /thumbnails          └──────────────────────────┘
└───────────────┘                                    │
                                          your video folder (read-only)
```

---

## The repository

```
MyFitnessPlan/
├── client/                  React + TypeScript web interface (Vite)
├── server/                  Node.js + TypeScript API (Fastify, SQLite)
├── desktop/                 Electron wrapper → macOS .dmg / Windows .exe
├── tv/                      Android TV / Fire TV app (Kotlin)
├── example_workout_sheets/  Example CSV/TSV plans
├── .github/workflows/       build-desktop.yml, build-tv.yml
├── CHANGELOG.md, RELEASE_NOTES_v*.md
└── package.json             Root npm workspace (client + server)
```

---

## Client (`client/`)

React 19, React Router 7, i18next, built with Vite 6.

| Folder | What's in it |
|---|---|
| `src/pages/` | One per screen: Dashboard, Library, Album (a folder), Plans, Calendar, Player, Profile (the Log), Settings |
| `src/components/` | Shared pieces (`modal/`, `AppShell`, `Toaster`, `ConfirmHost`…) and one folder per area: `builder/`, `plans/`, `library/`, `calendar/`, `log/`, `ai/`, `profiles/` |
| `src/lib/` | Logic without UI: the builder's rhythm model (`builderModel.ts`), dates, filters, freeze, playback, profiles, themes, video tags and sorting |
| `src/styles/` | `tokens.css` (the colour themes as CSS variables) plus one stylesheet per screen |
| `src/locales/` | `en.json`, `pl.json`. See [Translations](Translations) |
| `src/tv/` | TV mode: spatial (arrow-key) navigation, switched on only inside the TV app |

The client only uses **relative URLs** (`/api/…`), so it works on whatever origin serves it: the Vite dev server, the desktop app's local port, or the shared address on your network.

---

## Server (`server/`)

Fastify 5 and better-sqlite3.

| File / folder | Responsibility |
|---|---|
| `src/index.ts` | Starts the server; video, thumbnail and playback routes; serves the built client when `MYFITNESSPLAN_CLIENT_DIR` is set |
| `src/db.ts` | The SQLite database: schema and **migrations**, run on every start, additive and idempotent |
| `src/routes/` | The API: `library`, `plan`, `schedule` (calendar, done, freeze), `profile` (the Log), `profiles`, `external` (YouTube), `ai` |
| `src/profiles.ts` | Which profile a request belongs to (a signed cookie), PIN handling |
| `src/playback.ts`, `src/transcode.ts` | Direct play vs converting (below) |
| `src/matcher.ts` | Matching names in imported spreadsheets to video files |
| `src/planTransfer.ts`, `planCopy.ts`, `profileBackup.ts` | Plan export/import, copying plans between profiles, profile backups |
| `src/autoTag.ts` | Tags from video titles (used for YouTube imports) |
| `src/external/` | YouTube playlists via **yt-dlp**. `ytdlp.ts` is the only file that knows yt-dlp exists |
| `src/ai/` | The optional AI Plan Builder: providers (Anthropic, OpenAI-compatible), choosing candidate videos, building the draft |

**Data** lives in `data/` under the server's working directory (`server/data/` in development; the per-user app-data folder in the desktop app): the database, `thumbnails/`, `plan-backgrounds/` and backups.

### Key ideas

- **Profiles.** Plans, the Log and plan completions carry a `profile_id`; per-profile settings and libraries live in `profile_settings` and `profile_videos`. Each device remembers its profile in a signed `mfp_profile` cookie. With one profile and no PIN, no cookie is needed at all, so a one-person setup behaves exactly as before profiles existed.
- **Schedules are calculated, not stored.** The calendar is worked out from a plan's start date, its rhythm (`workout_pattern`) and its frozen days each time it's requested, so editing the rhythm or freezing a day simply lays the plan out again.
- **The Log is durable.** `workout_log` and `plan_completions` copy in the names they need and have no foreign keys, so history survives editing or deleting plans.
- **Direct play first.** A video the requesting device can decode is served exactly as it is on disk, with byte ranges and instant seeking. Only when it can't (an MKV or AC-3 audio on an iPad, say) is it converted on the fly with ffmpeg, copying whichever stream is fine. The decision is per client (Chromium vs Safari).

---

## Desktop app (`desktop/`)

Electron 33. `main.js` picks a free port, starts the compiled server on `127.0.0.1` and opens a window on it. It also runs the menu-bar/tray menu, **Share on Local Network** (binds `0.0.0.0` on port **7777** instead), backups and update checks. `preload.js` exposes a small bridge to the page, for example the sharing switch on Settings → Devices, which therefore only appears in the desktop app. ffmpeg and yt-dlp are bundled. See [Building the Desktop App](Building-the-Desktop-App).

## TV app (`tv/`)

A Kotlin Android app that's a full-screen **WebView** around the shared web interface. It finds the computer by asking every address on the TV's network for `GET /api/version` on the sharing port. Its user agent ends in `MyFitnessPlanTV/<version>`, which is what switches the web interface into TV mode. See [Building the TV App](Building-the-TV-App).

---

**Related:** [Development Setup](Development-Setup) · [Contributing](Contributing)
