# Customer Feedback

Laravel 12 + React 19 (Inertia 2, TypeScript, Tailwind 4, shadcn/ui) app for collecting customer feedback. See `README.md` for setup and API details.

## Commands

- Dev server (PHP, queue, logs, Vite): `composer run dev`
- PHP tests: `./vendor/bin/pest` (single file: `./vendor/bin/pest tests/Feature/FeedbackTest.php`)
- PHP format: `./vendor/bin/pint` (check only: `--test`)
- Frontend: `npm run lint`, `npm run format`, `npm run types`, `npm run build`

Before finishing any change, run the checks for what you touched: Pint and Pest for PHP; `npm run types`, `npm run lint` and `npm run format` for `resources/js`.

## Layout

- Feedback API: `app/Http/Controllers/Api/FeedbackController.php`, `routes/api.php` (prefix `/api`)
- Feedback model: `app/Models/Feedback.php`; migration `database/migrations/*_create_feedback_table.php`
- Home page: `resources/js/pages/feedback/index.tsx`, rendered from `routes/web.php`
- Shared TS types: `resources/js/types/index.d.ts`; UI primitives: `resources/js/components/ui/`
- Tests: `tests/Feature`, `tests/Unit` (Pest; SQLite in-memory via `phpunit.xml`)

## Rules

Detailed rules live in `.claude/rules/` and load for the files they cover:

- `laravel.md`: PHP and Laravel conventions
- `api.md`: JSON API design
- `react-inertia.md`: React, TypeScript, Inertia and Tailwind
- `testing.md`: Pest tests
- `database.md`: migrations and Eloquent

For a feature that spans backend and frontend, use the `laravel-react-feature` skill.

## Ground rules

- Follow existing patterns in the starter-kit code (`app/Http/Controllers/Settings`, `resources/js/pages/settings`) over inventing new ones.
- Never edit an already-merged migration; add a new one.
- Never commit `.env`, `database/database.sqlite`, `vendor/`, `node_modules/` or `public/build/`.
- Do not change `fly.toml`, `Dockerfile`, `.fly/` or deploy workflows unless asked.
