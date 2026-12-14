# Customer Feedback

A small web app for collecting and browsing customer feedback. Visitors submit their name, a message and an optional 1–5 emoji rating. Submitted feedback appears in a paginated list that can be filtered by rating.

Built on the official **Laravel 12 + React starter kit** (Inertia.js, TypeScript, Tailwind CSS v4, shadcn/ui) and deployed to **Fly.io**.

## Tech stack

| Layer    | Technology                                                               |
| -------- | ------------------------------------------------------------------------ |
| Backend  | PHP 8.2+, Laravel 12, Laravel Sanctum, Ziggy                            |
| Frontend | React 19, TypeScript 5, Inertia.js 2, Tailwind CSS 4, shadcn/ui (Radix) |
| Build    | Vite 6, `laravel-vite-plugin`                                            |
| Database | SQLite by default (any Laravel-supported driver works)                   |
| Testing  | Pest 3 (`pest-plugin-laravel`)                                           |
| Quality  | Laravel Pint, ESLint 9, Prettier 3, `tsc --noEmit`                       |
| Deploy   | Docker, Fly.io (`fly.toml`, `.fly/`), GitHub Actions                     |

## Features

- Submit feedback with a customer name (required, at least 2 characters), a message (required) and an optional rating (1–5)
- See the list of feedback, newest first, 10 per page
- Filter the list by rating
- Auth scaffolding from the starter kit: register, login, password reset, email verification, profile and appearance settings

## Requirements

- PHP 8.2 or newer, with the `sqlite3` extension
- Composer 2
- Node.js 22 (CI uses 22; the Docker image builds with 18)
- npm

## Getting started

```bash
git clone https://github.com/jearsonbgomez/customer-feedback.git
cd customer-feedback

composer install
npm install

cp .env.example .env
php artisan key:generate

touch database/database.sqlite
php artisan migrate
```

Run the app with everything it needs (HTTP server, queue worker, log viewer and Vite):

```bash
composer run dev
```

Then open http://localhost:8000.

To run with server-side rendering instead, use `composer run dev:ssr`.

## Useful commands

| Command                    | What it does                                   |
| -------------------------- | ---------------------------------------------- |
| `composer run dev`         | Start the server, queue, logs and Vite together |
| `./vendor/bin/pest`        | Run the PHP test suite                         |
| `./vendor/bin/pint`        | Format PHP code (Laravel preset)               |
| `npm run lint`             | Lint and fix the frontend with ESLint          |
| `npm run format`           | Format `resources/` with Prettier              |
| `npm run types`            | Type-check the frontend                        |
| `npm run build`            | Build production assets                        |

## API

Routes are defined in `routes/api.php` and served under the `/api` prefix.

### `GET /api/feedback`

Lists feedback, newest first, using Laravel's standard pagination (10 per page).

| Query param | Description                                       |
| ----------- | ------------------------------------------------- |
| `rating`    | `1`–`5` to filter by rating, or `all` (default)   |
| `page`      | Page number                                       |

### `POST /api/feedback`

Creates a feedback entry.

```json
{
    "customer_name": "Jane Doe",
    "message": "Great app!",
    "rating": 5
}
```

- `200` on success: `{ "data": { "id", "customer_name", "message", "rating", "date" } }`
- `422` on validation failure: `{ "field": ["error message"] }`

## Project structure

```
app/
├── Http/Controllers/Api/FeedbackController.php   # Feedback JSON API
├── Http/Controllers/Auth, Settings               # Starter-kit auth and settings
└── Models/Feedback.php                           # Feedback model
database/migrations/                              # Schema (feedback table, users, jobs, cache)
resources/js/
├── pages/feedback/index.tsx                      # Feedback form and list (home page)
├── components/ui/                                # shadcn/ui components
├── layouts/, hooks/, lib/, types/
routes/
├── web.php                                       # Inertia pages
├── api.php                                       # JSON API
├── auth.php, settings.php
tests/Feature, tests/Unit                         # Pest tests
.claude/                                          # Claude Code rules and skills
```

## Continuous integration and deployment

GitHub Actions workflows in `.github/workflows/`:

- **tests.yml**: builds assets and runs Pest on pushes and pull requests to `main` and `develop`
- **lint.yml**: runs Pint, Prettier and ESLint on the same branches
- **fly-deploy.yml**: deploys to Fly.io on pushes to `main` (needs the `FLY_API_TOKEN` repository secret)

To deploy by hand:

```bash
fly deploy
```

## Working with Claude Code

This repository includes guidance for [Claude Code](https://claude.com/claude-code):

- `CLAUDE.md`: project overview and commands
- `.claude/rules/`: coding rules for Laravel, React/Inertia, testing and API design, each scoped to the files it covers
- `.claude/skills/laravel-react-feature/`: a step-by-step workflow for adding a feature from migration to UI to tests

## Notes and considerations

### Assumptions

- Authentication for the feedback feature is out of scope; the feedback API is public.
- Default pagination and validation rules follow Laravel's standard behavior.

### Edge cases

- No special handling for extremely large datasets or nested resources.
- Error responses assume a typical JSON API client; there is no custom error format yet.

### Improvements with more time

- Move validation into a Form Request and responses into `JsonResource` / `ResourceCollection` classes.
- Store `rating` as an integer column instead of a string.
- Rebuild the feedback page with the bundled shadcn/ui components.
- Add Feature tests for the feedback API and rate-limit the `POST` endpoint.

## License

MIT
