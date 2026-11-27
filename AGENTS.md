# AGENTS.md

Compact guide for OpenCode sessions. See `INSTRUCTIONS.md` for the full (partially stale) project doc.

## Repo layout — two independent git repos

`Logged/` is a git repo that orchestrates the two submodules; each subdirectory is its own repository on the `master` branch:

- `LoggedApi/` → github.com/sergio-bogaro/LoggedApi — Python/FastAPI backend
- `LoggedApp/` → github.com/sergio-bogaro/LoggedApp — React/Vite frontend

Run git commands from inside the relevant subdirectory. There is no monorepo tooling.

## Commands

Backend (workdir `LoggedApi`, with `.venv` activated):
```
uvicorn main:app --reload --port 8000      # dev server; Swagger at /docs
python -m unittest discover -s tests -v    # smoked/regression tests
```

Frontend (workdir `LoggedApp`):
```
npm run dev        # Vite dev server on :5173
npm run build      # tsc -b && vite build  (the only configured typecheck path)
npx tsc -b         # typecheck-only without emitting/bundling
npm run lint       # eslint . --fix  (auto-fixes; there is no separate check-only script)
npm run preview    # serve built dist/
npm test           # Vitest unit/component tests (co-located *.test.ts[x])
npm run test:coverage
npm run test:e2e   # Playwright E2E against a fully mocked API (Chromium)
npm run test:e2e:real  # optional smoke against a real API on :8001
```

Backend has `unittest` regression tests in `LoggedApi/tests/` (run with `python -m unittest discover -s tests -v`). Frontend tests use Vitest + Testing Library in `src/**/*.test.ts[x]`, shared setup/factories in `src/test/`, and Playwright specs in `e2e/`. Run `npx tsc -b`, `npx eslint .`, `npm test` and `npm run build` as checks; install the browser once with `npx playwright install chromium` before `npm run test:e2e`.

## Backend conventions (`LoggedApi/`)

- **Layered**: router → service → model/schema. Never put DB queries in routers.
- **JSON is camelCase, Python is snake_case.** Every Pydantic schema uses `alias_generator=to_camel, populate_by_name=True`. Responses serialize to camelCase (`mediaId`, `coverUrl`); requests accept either form.
- **Router prefixes** (note which are NOT under `/api`): `/auth`, `/api/media`, `/api/media-logs`, `/api/favorites`, `/api/backlog`, `/api/igdb`, `/api/tmdb`, `/api/import`, `/api/suwayomi`, `/api/integrations`, `/api/review`.
- **Schema changes use Alembic.** Add a revision under `migrations/versions/`, run `alembic upgrade head` and `alembic check`. Startup does not create or alter tables. Pre-Alembic databases are stamped `0001_baseline` once (`scripts/check_schema_state.py` guides the entrypoint).
- **Media logs carry progress** (`progress`/`progress_total`, unit implied by media type) and the media types include `music`.
- **Tests create the schema from metadata**: `tests/test_mvp_regressions.py` calls `Base.metadata.create_all` on a temp DB. When adding a model, ensure it is imported before that call or its table won't be created in tests.
- **Uploads**: images stored in `LoggedApi/uploads/` (gitignored except `.gitkeep`), served at `/uploads/*` via `StaticFiles` mount. Validation in `services/image_storage.py` (`.jpg/.jpeg/.png/.webp/.gif`, 10MB max, magic-byte check). URL downloads block loopback/private hosts unless `ALLOW_PRIVATE_IMAGE_URLS=true`.
- **Auth is intentionally simple** (single-user, personal app): plaintext passwords in `auth_service.py`, no tokens, `user_id` passed as query param. Don't "fix" these unless explicitly asked.

## Frontend conventions (`LoggedApp/`)

- **Path alias**: `@/*` → `src/*` (tsconfig + vite).
- **Directory is `src/querries/`** (double-r). Don't "correct" it to `queries` — imports would break.
- **shadcn/ui "new-york" style**. Primitives in `src/components/ui/`; custom business components in `src/components/tw/`. Aliases defined in `components.json`.
- **State split**: TanStack Query for server state, Redux Toolkit for client state (auth + UI settings only). Don't put API data in Redux.
- **External media APIs** — AniList (anime/manga), OpenLibrary (books) and iTunes (music) are called from the browser directly. **TMDB (movies) and IGDB (games) are proxied through the backend** (`/api/tmdb/*`, `/api/igdb/*`) so the API keys never reach the browser: each user can set their own keys in the app (Integrations), with an optional instance fallback in `.env` (`TMDB_API_KEY`, `IGDB_CLIENT_ID`/`IGDB_CLIENT_SECRET`). RAWG/GameBrain are **not** used despite older docs mentioning them.
- **i18n required for all user-facing strings** via `useTranslation()`. Locales: `public/locales/{en,pt-BR}/`.
- **Tests**: co-located `*.test.ts[x]` with Vitest + jsdom + Testing Library; providers live in `src/test/render.tsx`; E2E is Playwright (`e2e/`) with stateful `page.route` mocks and never touches the real backend in CI. Journeys cover auth/onboarding, library/favorites/backlog, search/details/log CRUD, manual import, review actions and settings/integrations.
- **Vite proxy**: `/anytype-api` → `http://127.0.0.1:31009/v1` (experimental, not yet wired into app code).

## Lint rules that bite (enforced in `eslint.config.js`)

- 2-space indent; double quotes; no multi-spaces.
- `import/order`: groups alphabetized with `newlines-between: always`.
- `react/jsx-curly-brace-presence`: no braces around string props/children.
- `react-hooks/exhaustive-deps` is **off**; `@typescript-eslint/no-explicit-any` is `warn`.

## Docs trustworthiness

- `INSTRUCTIONS.md` is detailed but **partially stale**: it omits the `backlog`/`favorites` routers and `media_list_item` model/service, and its "Known Issues" (duplicate router code in `media.py`) is already fixed. Trust code over that file.
- `README.md` says React 18; actual is React 19.1.
