# Guided Intake Chat

Conversational procurement intake prototype for a European bank. A requester describes a need; fixed rules pick the
buying route and the DORA / outsourcing classification, and an LLM only holds the conversation and drafts text.
Dummy data only. Status: focus (hub `projects.md`: procurement bet, no new code before a sponsor's next step).

## Run and ship
- Run: `npm ci` and `npx playwright install chromium` once; `npm start` (port 3000, runs every `api/<name>.js` like
  Vercel; without `DATABASE_URL` it serves the seed from memory); `npm run start:mock` needs no keys.
- Check: `scripts/verify.sh` (defaults check, `test:api`, `test:e2e` on ports 4310–4313). It starts a throwaway
  Postgres in Docker (Docker Desktop must run) and uses an installed headless shell when the pinned Chromium is missing
  (`CHROMIUM_PATH`). No lint, typecheck or build step exists.
- Deploy: push to `main` → Vercel production (preset "Other", no build command). Never `vercel deploy` by hand and never
  change Vercel settings from an agent.
- No build step: `index.html` holds the app, reference data and the built-in configuration as JSON blocks. After every
  seed change run `node scripts/build_defaults.js` (writes the `config-defaults` and `taxonomy-data` blocks).

## Danger
- The repo is public. `.gitignore` is an allow-list: a new tracked file needs a `!/path` line. Test data in tracked
  files is synthetic: no real access codes, keys or personal data. `data/` and `tasks/` stay local.
- `npm run db:migrate` / `db:seed` use `DATABASE_URL_UNPOOLED` from `.env`: ask the owner before running either against
  Neon. `TEST_DATABASE_URL` is wiped by the tests: never point it at Neon.
- Free provider tiers only; never configure a paid model or provider. Tests use mock providers only.
- Keep `ACCESS_CODE` set in production (without it `/api/llm` is an open LLM relay on the owner's keys) and `ADMIN_CODE`
  set and private (it changes the rules for everyone). Never weaken `sanitize()` or the publish check.
- Model and user text reach the DOM only through `esc()` / `md()`; admin content is built with DOM nodes and
  `textContent`, never `innerHTML`.
- Keep the two-line authorship watermark at the top of `index.html` and `api/llm.js`, plus LICENSE and NOTICE.

## Where things are
- `engine.js`: the decision-table engine (page script tag and Node `require`). `index.html` sections 1 Configuration
  … 11 Wiring; `applyConfig()` fills the constants, `determine()` runs the rules through `Engine`.
- `db/seed/*.json`: thresholds, channels, category cards, facts, rules with test cases and reasons, questions,
  divisions, review lists, reference data (`l4`, `suppliers`, `contracts`, `catalogue`; written from CSV by
  `scripts/import_taxonomy.py`). Rules (R01, R02, R11, R19, R07, R08, R20–R43) and next steps are data: change the seed,
  not the script.
- `api/llm.js` (proxy: Gemini → Groq → Mistral → OpenRouter `:free`; `?verify=1`, `?check=1`), `api/admin.js` with
  `admin.html`/`admin.js`, `api/config.js`, `api/decisions.js`, `api/_lib/`, `db/migrations/*.sql`.
- Env var names: `.env.example`. Docs: `docs/PRD.md`, `docs/ARCHITECTURE.md`, `docs/DESIGN.md`, `docs/adr/`.

## Lessons
- After a scripted edit of `index.html`, syntax-check its `<script>` blocks before testing.
- When route, check or quality logic changes, update "How it works" (`specModel()`) and the "Decision tree"
  (`treeModel()` / `treeFigure()`); the functions they describe carry a `described in …` comment.
- Live AI checks happen on the deployed page, never in tests.
