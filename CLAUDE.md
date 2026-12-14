# Family Meal Planner

Private ReciMe-style app for one family. Save recipes from links and screenshots, plan the week, get one merged grocery list. Full design is in `ARCHITECTURE.md` (copied from the Notion plan). Read it only when a task needs it.

## Stack

- UI: Streamlit first (home-screen app on iPhone), Expo later only if needed
- API: FastAPI
- Data: Supabase Postgres, Auth, and Storage. Persistent from day one, no in-memory mocks
- Import: `recipe-scrapers`, `yt-dlp`, Whisper, LLM extraction into Pydantic models
- Units: `pint`
- Dev machine is Windows, so write paths and scripts that work there

## Working rules

**Usage is limited (Pro plan). Spend it carefully.**
- Do one slice per session: a migration, one importer, or the grocery merge. Do not start the next slice unprompted.
- Do not re-read large files or print whole files back. Quote only the lines that matter.
- I run the tests and the app myself. I will paste failures. Do not re-run the full suite to confirm a small edit.
- Ask before any refactor that touches more than three files.

**Git**
- Never commit, push, or create branches unless I say so.
- Do not run `git diff` or `git log` over large ranges unless I ask. Use `git status` and `git diff --stat` first.
- When I ask for a commit message, use one imperative line under 72 characters.

**Secrets**
- Never write keys into code, config, or docs. Read them from environment variables loaded from `.env`, which is gitignored.
- Name the LLM key `RECIPE_LLM_API_KEY` and pass it to the SDK explicitly. Do not use `ANTHROPIC_API_KEY`: if it is set in my shell, Claude Code bills the API instead of my subscription.
- Supabase service-role keys stay server-side only. The Streamlit client uses the anon key under row-level security.

## UI reference

- The screen design lives in `design/`. Read `design/UI_SPEC.md` before building or changing any screen. It holds the tokens, copy and behaviors.
- Match the spec where Streamlit allows and approximate the layout where it does not.
- `design/prototype/` is the source of the interactive prototype, in the Claude design canvas format. Do not run or copy it. Open it only when the spec is unclear.
- If `design/screens/` has PNG exports, look at the one for the screen you are building.
- Rules in the spec (replace confirmation on a taken meal slot, diet marks, grocery merging) apply to the real app, not just the prototype.

## Design rules

- Row-level security on every table, keyed on `household_id`, from the first migration.
- Migrations live in the repo as numbered `.sql` files. Never edit an applied migration; add a new one.
- Store quantities in base units. Metric or imperial is a display choice.
- Images go in a Storage bucket. The database holds only the path.
- Importing: nothing saves until I confirm on a review screen. Keep the raw source text or image with the recipe.
- Do not scrape Instagram. Ask for pasted caption or a screenshot instead.
- For video, use captions and metadata. Run Whisper only when captions are missing.
- Grocery merge: normalize names, convert with `pint` inside one dimension, sum matches. Never merge across dimensions (`1 can` and `200 g`). Show them as adjacent lines.

## Code conventions

- Python with type hints, Pydantic or SQLModel models, small modules, no logic inside Streamlit page files beyond display.
- `pytest` for tests, `ruff` for lint and format.
- Extraction and merge logic get tests against a hand-labeled set in `tests/fixtures/`. Re-run it after any prompt, model, or normalizer change.
- Default extraction model is Claude Haiku 5.5. Move up only if the labeled set shows weak fields.

## Build order

0. Streamlit screens (Library, Recipe detail, Week planner, Grocery list) on real Supabase tables
1. Schema, auth, website import, manual edit
2. Planner and merged grocery list
3. iOS Shortcut, video import, screenshot import
4. Cook mode and calorie estimates

## Open decisions (do not assume answers)

- Per-person private recipes
- Dietary tags in v1
- Metric, imperial, or both on display
- Aisle list for my usual store

## Writing

Plain prose in docs, comments, and commit messages. No em-dashes. Avoid words like "leverage," "robust," "comprehensive," and "holistic". Docs should paste cleanly into Notion.
