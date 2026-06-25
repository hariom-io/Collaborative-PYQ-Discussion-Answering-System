# AGENTS.md

## Cursor Cloud specific instructions

This is a single full-stack product (Collaborative PYQ Discussion & Answering System): a React SPA in `client/`, an Express/Mongoose REST API in `server/`, and a MongoDB database. Setup/run commands live in `README.md` and the root/`server`/`client` `package.json` scripts; the notes below only cover non-obvious caveats for running it in the cloud environment.

### Services

| Service | Dir | Dev command (from repo root) | Port | Required |
|---|---|---|---|---|
| MongoDB | — | `mongod` (see note below) | 27017 | Yes |
| Backend API | `server/` | `npm run dev:server` | 5000 | Yes |
| Frontend (CRA) | `client/` | `npm run dev:client` | 3000 | Yes |

### Startup notes / gotchas

- **MongoDB is not auto-started.** The update script only installs npm deps; MongoDB is installed at the system level but no service manager runs in this VM. Start it manually before the backend, e.g.:
  `mongod --dbpath /var/lib/mongodb --logpath /var/log/mongodb/mongod.log --bind_ip 127.0.0.1 --fork`
  The backend calls `connectDB()` at boot and **exits (`process.exit(1)`) if MongoDB is unreachable**, so start Mongo first.
- **`.env` files are required and not committed.** Copy `server/.env.example` → `server/.env` and `client/.env.example` → `client/.env`. The defaults work out of the box for local dev (Mongo at `127.0.0.1:27017`, a dev `JWT_SECRET`). These copies are local-only; recreate them if missing.
- **No combined dev script.** Run `npm run dev:server` and `npm run dev:client` in two separate terminals/sessions. In production the Express server serves the built `client/build`, but in dev they run separately and CRA proxies `/api` to `:5000` (see `proxy` in `client/package.json`).
- **Subjects auto-seed** on every backend boot (idempotent, only when the `subjects` collection is empty). No manual seed step is needed; there is no pre-seeded user — register via the UI or `POST /api/auth/register`.
- **Cloudinary and Gemini are optional.** Without valid keys, image-upload (`/api/upload`) and AI (`/api/ai`) endpoints return HTTP 503; everything else works. Keys are placeholders in `.env.example`.

### Lint / test / build

- There is **no dedicated lint script**. ESLint runs as part of `react-scripts start`/`build` for the client and surfaces warnings (the repo currently compiles with pre-existing `no-unused-vars`/`react-hooks/exhaustive-deps` warnings — these are not blocking).
- Client tests: `npm test --prefix client` (CRA/Jest). Production build: `npm run build` (root) → `client/build`.
- Backend has no automated test suite; verify via `GET /api/health` and the REST endpoints documented in `README.md`.
