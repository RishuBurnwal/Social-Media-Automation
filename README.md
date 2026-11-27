# SocialAI Studio

**A local-first AI content planner for social media teams.** Plan a year of posts around real events, generate drafts with your own AI keys, and keep every client calendar in sync — all on your own machine, with no account and no cloud dependency.

<p align="center">
  <img src="Frontend/TEST_EVIDENCE/python-mode/09_dashboard_filled.png" alt="Dashboard" width="820">
</p>

<p align="center">
  <img alt="Platform" src="https://img.shields.io/badge/platform-Windows%2010%2F11-0078D4?logo=windows">
  <img alt="Python" src="https://img.shields.io/badge/python-3.10%2B-3776AB?logo=python&logoColor=white">
  <img alt="Node" src="https://img.shields.io/badge/node-20%2B-339933?logo=nodedotjs&logoColor=white">
  <img alt="React" src="https://img.shields.io/badge/react-19-61DAFB?logo=react&logoColor=black">
  <img alt="Storage" src="https://img.shields.io/badge/storage-SQLite-003B57?logo=sqlite&logoColor=white">
  <img alt="AI" src="https://img.shields.io/badge/AI-bring%20your%20own%20key-6E56CF">
</p>

---

## Why this exists

Social content planning is mostly calendar work: which day, which festival, which client, which
platform. Cloud tools make you upload client data, pay per seat, and trust someone else's AI.

This app keeps that workflow **entirely local**:

- **One master calendar.** Every observance, festival and custom event lives once in a Global
  Calendar. Client calendars *reference* those events instead of copying them, so a date fix
  propagates everywhere automatically.
- **Your keys, your models.** Add Gemini, Groq or any OpenAI-compatible endpoint (NVIDIA NIM).
  Keys are encrypted with Windows DPAPI and never leave the machine.
- **No account.** No sign-up, no telemetry, no background sync. One SQLite file on disk.

## What it does

| Area | What you get | Status |
|---|---|---|
| **Global Calendar** | 28 built-in fixed-date observances seeded per year, region scopes (Worldwide / India / US …), stable `event_code` per observance, "what's on" in the header | Working |
| **Client calendars** | Per-client calendar that *references* global events, own time zone, own default time, own approval + hide state | Working |
| **Event Planner** | 3-month grid, Calendar/List views, bulk time apply, multi-date override, schedule snapshot + undo | Working |
| **AI generation** | Prompt → strict-JSON event proposals → review → approve. Truncated or malformed model output is rejected with a precise reason instead of being guessed at | Working |
| **Content Studio** | Draft captions/scripts from a topic prompt, per-platform routing, save as draft | Working |
| **Posts & approvals** | Draft → pending → approved → scheduled, with an idempotency key | Working |
| **Automation rules** | Trigger/action rules stored in SQLite, heartbeat worker picks up due work | Working |
| **Brand voice** | Store tone and guidelines, fed into generation prompts | Working |
| **Providers** | Add/test/edit AI providers, fetch model lists, per-provider notes, request log | Working |
| **Database page** | Browse tables, back up and restore the SQLite file from the UI | Working |
| **Social publishing** | OAuth apps for LinkedIn / X / Instagram / Meta | **Not implemented** — records only, no live posting |
| **Platform analytics** | Pull reach/engagement from platforms | **Not implemented** — placeholder UI |

> Honest scope: this is a **planner and drafting tool**. It does not log into social platforms and
> does not publish. [`docs/PRODUCTION_READINESS.md`](docs/PRODUCTION_READINESS.md) is the source of
> truth for what is verified.

## Architecture

```
┌──────────────────────────────────────────────────────────────┐
│  python main.py  (repo root → Frontend/main.py)               │
│                                                              │
│  ┌────────────────────────┐      ┌─────────────────────────┐ │
│  │  TanStack Start + Vite │ HTTP │  Python stdlib backend  │ │
│  │  React 19 · Tailwind 4 │─────▶│  127.0.0.1:8765         │ │
│  │  localhost:8080        │      │  REST + AI runner       │ │
│  └────────────────────────┘      └───────────┬─────────────┘ │
│                                              │               │
│                                   ┌──────────▼─────────────┐ │
│                                   │  SQLite (WAL)          │ │
│                                   │  data/socialai.sqlite  │ │
│                                   │  migrations 001–006    │ │
│                                   └──────────┬─────────────┘ │
│                                              │               │
│                                   ┌──────────▼─────────────┐ │
│                                   │  Scheduler thread      │ │
│                                   │  heartbeat + due posts │ │
│                                   └────────────────────────┘ │
└──────────────────────────────────────────────────────────────┘
        │                                        │
        ▼                                        ▼
  data/secrets.json                     provider APIs
  (DPAPI-encrypted)                 Gemini / Groq / NIM
```

- **UI** — TanStack Start (file-based routes in `Frontend/src/routes`), TanStack Query, Radix +
  Tailwind components.
- **API** — a single stdlib `ThreadingHTTPServer` in `Frontend/backend/server.py`; no FastAPI, so
  there is nothing to `pip install`.
- **Data** — SQLite with a migration runner; `001`–`006` cover the planner, content modules,
  clients, client calendars and the global calendar.
- **Secrets** — `backend/secrets_store.py` encrypts each provider key with DPAPI, so the SQLite
  file only ever stores `has_api_key` and a masked `api_key_hint`.

## Quick start (Windows)

**Prerequisites:** Python 3.10+, Node.js 20+. No virtualenv needed — the backend is stdlib only.

```bat
git clone https://github.com/RishuBurnwal/Social-Media-Automation.git
cd Social-Media-Automation

cd Frontend
npm install
cd ..

python main.py --check      :: verifies Python, Node, deps, ports, config, database
python main.py              :: starts backend + worker + UI, opens the browser
```

The app opens at **http://localhost:8080/dashboard**.

First run creates `Frontend/data/socialai.sqlite` and seeds the Global Calendar. Add an AI provider
in **AI Providers → Add provider**, paste a key, and press **Test connection** — that is the only
setup step that touches the outside world.

## CLI

Everything is driven from `main.py`:

| Command | What it does |
|---|---|
| `python main.py` | Start backend, scheduler worker and UI; open the browser |
| `python main.py --check` | Preflight: Python, Node, npm deps, ports, config, DB schema |
| `python main.py --status` | Show what is running, with PIDs and worker heartbeat |
| `python main.py --stop` | Stop everything this launcher started |
| `python main.py --logs` | Tail the latest run logs |
| `python main.py --backup` | Write a timestamped backup to `data/backups` |
| `python main.py --restore FILE --yes` | Restore a backup (current DB is backed up first) |

## Configuration

Everything is optional — the defaults already fit local use.

| Variable | Default | Purpose |
|---|---|---|
| `SOCIALAI_DATA_DIR` | `Frontend/data` | Where the SQLite file, secrets, backups and logs live |
| `SOCIALAI_BACKEND_PORT` | `8765` | API port (loopback only) |
| `SOCIALAI_FRONTEND_PORT` | `8080` | Vite dev/preview port |
| `SOCIALAI_ALLOWED_ORIGINS` | `http://localhost:8080,http://127.0.0.1:8080` | CORS allow-list for the API |

**Files on disk**

```
Frontend/data/
├── socialai.sqlite     # all app data
├── secrets.json        # DPAPI-encrypted provider keys (machine-bound)
├── backups/            # timestamped .sqlite backups
├── logs/               # app + worker logs
└── runtime/            # pids.json, heartbeat
```

**AI providers.** Google Gemini, Groq, NVIDIA NIM, or any custom OpenAI-compatible base URL work.
Model lists are fetched from the provider, so newly released models appear without an app update.

`Frontend/.env` is **not needed** for the local app and is gitignored. Copy
`Frontend/.env.example` only if you want the optional Supabase/Postgres integration.

## Privacy & security

- The API binds **127.0.0.1 only** and checks an origin allow-list plus a session token.
- Provider keys are encrypted with **Windows DPAPI** — the ciphertext is bound to your Windows user
  account and cannot be decrypted on another machine.
- The SQL endpoint blocks `ATTACH` and `VACUUM INTO`, so the app cannot be steered into reading or
  writing arbitrary files.
- Media filenames reject `..` and path separators.
- **No telemetry, no analytics, no auto-update.** The only outbound traffic is what you trigger: an
  AI provider call or an explicit model/connection test.

See [`docs/SECURITY.md`](docs/SECURITY.md) for the full checklist.

## Project structure

```
.
├── main.py                      # thin launcher → Frontend/main.py
├── Frontend/
│   ├── main.py                  # backend + worker + Vite orchestration, CLI
│   ├── backend/                 # stdlib HTTP API, AI runner, auth, secrets, DB
│   ├── db/migrations/           # 001…006 — SQLite schema
│   ├── drizzle/                 # optional Postgres/Supabase schema + snapshots
│   ├── src/
│   │   ├── routes/              # TanStack file-based routes (one file per screen)
│   │   ├── components/          # app shell, planner workspace, UI primitives
│   │   ├── lib/                 # repo layer, dates, planner JSON, global calendar
│   │   └── test/                # Vitest suites
│   ├── TEST_EVIDENCE/           # screenshots + recorded run artifacts
│   └── .env.example             # optional Supabase integration
├── scripts/                     # test runners, probes, dev helpers
├── docs/                        # 13 focused guides (see below)
└── memory/                      # architecture decisions + verified commands
```

## Testing

```bat
python scripts\run_check.py              :: full gate — backend + frontend + schema
python scripts\run_backend_tests.py      :: pytest backend suites
python scripts\run_frontend_tests.py     :: vitest (62 tests)
```

The frontend suite covers strict-JSON model parsing, global-calendar codes and region scopes,
time-zone maths, schema constraints, client calendars, and the layout-audit maths.

There is also a **dev-only layout guard** (`Frontend/src/lib/layout-audit.ts`): in development it
walks the rendered page and flags elements that overlap, spill out of their box, or clip text
without an ellipsis. It is compiled out of production builds and can be disabled with
`?layout-guard=off`.

## Documentation

| Guide | Contents |
|---|---|
| [`docs/INSTALLATION.md`](docs/INSTALLATION.md) | Step-by-step setup |
| [`docs/USER_GUIDE.md`](docs/USER_GUIDE.md) | Day-to-day workflow |
| [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) | Component map |
| [`docs/DATABASE.md`](docs/DATABASE.md) | Tables, migrations, invariants |
| [`docs/EVENT_PLANNER.md`](docs/EVENT_PLANNER.md) | Calendar and scheduling model |
| [`docs/AI_PROVIDERS.md`](docs/AI_PROVIDERS.md) | Supported providers and key handling |
| [`docs/SCHEDULER.md`](docs/SCHEDULER.md) | Worker heartbeat and due-post loop |
| [`docs/SECURITY.md`](docs/SECURITY.md) | Local-only guarantees |
| [`docs/BACKUP_RESTORE.md`](docs/BACKUP_RESTORE.md) | Backup format and restore |
| [`docs/SOCIAL_INTEGRATIONS.md`](docs/SOCIAL_INTEGRATIONS.md) | What real posting would need |
| [`docs/TESTING.md`](docs/TESTING.md) | Test layout and how to run it |
| [`docs/TROUBLESHOOTING.md`](docs/TROUBLESHOOTING.md) | Common failures and fixes |
| [`docs/PRODUCTION_READINESS.md`](docs/PRODUCTION_READINESS.md) | What is verified and what is not |

## Roadmap

- [ ] P2: copy a calendar into another; AI generation scoped to a single client
- [ ] Custom client events always land in the Global Calendar, with a picker for one-off dates
- [ ] Real social publishing behind official OAuth apps (currently out of scope)
- [ ] Import legacy calendars from spreadsheet exports

## Contributing

Issues and pull requests are welcome. Keep the local-first constraint intact: no feature should
require an account, a hosted backend, or uploading client data.

```bat
python scripts\run_check.py     :: run this before opening a PR
```

## License

No license file is included yet. Until one is added, the code is **all rights reserved** — contact
the author before redistributing or reusing it.
