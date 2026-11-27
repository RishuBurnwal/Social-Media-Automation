# Verified commands (2026-11-20)

- `python scripts\run_backend_tests.py` → 10 tests OK (migrations 001–006 applied)
- `python scripts\run_frontend_tests.py` → 62 tests OK (incl. strict-JSON parser, global-calendar
  codes/scopes, 006 schema constraints, layout-audit maths, clients schema, schedule start, time zones)
- `python scripts\run_check.py` / `python main.py --check` → all OK, schema `006_global_calendar`
  (note: the check claims "Port 8765 is free" even when the backend runs, because it probes `/`
  which the API answers with 404 — use `python main.py --status` instead)
- `python scripts\verify_clients_flow.py` → one global calendar → built-in seed → stable event_code
  uniqueness per year → client calendar references it (own region visible, other region hidden,
  no copies) → per-client time/hide state only → cascade delete; all OK against the running
  backend (needs the app running; restart it after adding a migration so 006 applies)
- `cd Frontend && npx tsc --noEmit` → only 8 pre-existing TS7030 warnings in unrelated routes
  (accounts, automation, brand, campaigns, posts, providers, studio); touched files are clean
- UI-level (browser) verification: `/planner`, `/dashboard`, `/calendar`, `/clients`, a client
  scheduler, `/planner/$calendarId`, `/studio`, `/posts`, `/providers`, `/settings`, `/activity`,
  `/campaigns`, `/accounts`, `/automation`, `/brand`, `/analytics` all render with **zero** dev
  layout-guard findings at a 959px viewport. Wider breakpoints were not measured.
  The automated browser can navigate and snapshot but does **not** deliver real clicks
  (`Prev`/`list`/`hide` had no effect), so UI flows must be verified another way.

## Publishing (2026-11-20)
- The folder was not a git repo; it was initialised with `git init -b rishu.dev` and one root
  commit `2cf8b1b` (246 files, 5.4 MB).
- `origin`   = https://github.com/RishuBurnwal/Social-Media-Automation.git (public). `rishu.dev`
  was its first branch; `main` now exists at the same commit (`2cf8b1b`) and is the **default**
  branch (`gh api -X PATCH repos/RishuBurnwal/Social-Media-Automation -f default_branch=main`).
- `anuranjan` = https://github.com/anuranjanverma/social-media-automation.git (public, `main`
  already existed; `rishu.dev` is pushed alongside it).
- Its `main` held one unrelated commit (`b5e409c`, Anuranjan Verma, README only). On the user's
  choice it was **merged, never forced**: an isolated `git worktree` (so the live working folder
  and the running app were untouched) merged `rishu.dev` with `--allow-unrelated-histories`,
  kept our README for the `add/add` conflict, and pushed `main-merge:main` as a plain
  fast-forward `b5e409c..e2ef8d0`. Their commit is preserved; the merged tree equals `rishu.dev`'s
  tree (`21b9f194`). Worktree and temp branch were removed afterwards.
- Both pushes authenticated through the already-logged-in `gh` CLI with
  `git -c credential.helper= -c "credential.helper=!gh auth git-credential" push …`
  so no global git config was touched and no token was written into the remote URL.
- `Frontend/data/socialai.sqlite` (client data) is gitignored and was **not** published.
  `Frontend/.env` (Supabase project ref + publishable anon key — public by design, no service
  role key) and the client xlsx/docx files were published on the user's explicit instruction.

## Credential isolation + README (2026-11-27, commit `5e14104`)
- Full scan (tracked files, every git object, env files, all SQLite DBs) found **no provider keys
  anywhere in git**. Keys live only in `Frontend/data/secrets.json`, DPAPI-encrypted and gitignored.
  DBs store only `has_api_key` / `api_key_hint`. `service_role` in `0000_planner_core.sql` is a
  Postgres role name, not a credential.
- `Frontend/.env` held the Supabase project ref + `sb_publishable_…` key (public-by-design
  client key, no `sb_secret_`/JWT). It is now **untracked and gitignored**; the file stays on disk
  so the running app is unaffected. `Frontend/.env.example` documents the vars with placeholders.
- `Frontend/supabase/config.toml` now has `project_id = "socialai-studio"` instead of the real ref.
- `Frontend/.gitignore` also ignores `.env*`, `*.sqlite-wal`, `*.sqlite-shm`, `*.sqlite-journal`.
- The Supabase client (`src/integrations/supabase/client.ts`) is a lazy Proxy that nothing imports,
  so a fresh clone without `.env` works fine.
- Pushed `2cf8b1b..5e14104` (fast-forward) to `origin/main`; `origin/rishu.dev` kept in sync.
  GitHub reports **0 open secret-scanning alerts**.
- Repo metadata: description + 11 topics set via `gh api -X PATCH` / `-X PUT …/topics`.
- `anuranjan/*` was **not** updated with this commit (still at `2cf8b1b` / merge `e2ef8d0`).