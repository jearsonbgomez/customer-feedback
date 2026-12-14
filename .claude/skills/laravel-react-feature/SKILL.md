---
name: laravel-react-feature
description: Add or change a full-stack feature in this Laravel 12 + Inertia/React app the idiomatic way: migration, model, factory, Form Request, API Resource, controller, routes, typed React page, and Pest tests, then run all quality checks. Use when asked to add an endpoint, a field, a page, a filter, or a CRUD resource, or to refactor existing feedback code to best practices.
---

# Laravel + React feature workflow

Work through the steps that apply to the task, in order. Skip a step only when the feature does not touch that layer. Follow the rules in `.claude/rules/` for each file you touch.

## 1. Understand first

- Read the related code: `routes/web.php`, `routes/api.php`, the controller, the model, the page under `resources/js/pages/`, and `resources/js/types/index.d.ts`.
- Decide whether the UI talks to the backend through an **Inertia page/form** (web route, `Inertia::render`, `useForm`) or a **JSON API** (`routes/api.php`, `fetch`). Match what the surrounding feature already uses.

## 2. Database

```bash
php artisan make:migration add_<column>_to_<table>_table   # or create_<table>_table
```

- New migration only; never edit an existing one.
- Precise column types, indexes on filtered columns, reversible `down()`.

## 3. Model and factory

```bash
php artisan make:model <Name> -f      # model + factory (add -m for a migration)
```

- `$fillable`, `casts()`, `HasFactory`, relationships, local scopes for filters.
- Update the factory so tests can build valid rows.

## 4. Validation

```bash
php artisan make:request Store<Name>Request
```

- Rules in `rules()`; `authorize()` returns `true` or checks a policy.
- For list endpoints, validate query filters too (e.g. `rating` => `['nullable', Rule::in(['all', 1, 2, 3, 4, 5])]`).

## 5. Response shape (API features)

```bash
php artisan make:resource <Name>Resource
```

- Map fields in `toArray()`; format dates here (e.g. `$this->created_at?->toDayDateTimeString()`).

## 6. Controller and routes

```bash
php artisan make:controller Api/<Name>Controller --api   # JSON
php artisan make:controller <Name>Controller --resource  # Inertia
```

Reference shape for a JSON controller:

```php
public function index(IndexFeedbackRequest $request): AnonymousResourceCollection
{
    $feedback = Feedback::query()
        ->when($request->rating(), fn (Builder $q, int $rating) => $q->where('rating', $rating))
        ->latest()
        ->paginate(10);

    return FeedbackResource::collection($feedback);
}

public function store(StoreFeedbackRequest $request): JsonResponse
{
    $feedback = Feedback::create($request->validated());

    return FeedbackResource::make($feedback)->response()->setStatusCode(201);
}
```

- No `try/catch` for validation; Laravel returns 422 JSON on its own.
- Register with `Route::apiResource(...)->only([...])` or explicit named routes; add `throttle:` on public writes.

## 7. Frontend

- Add or update the TypeScript interface in `resources/js/types/index.d.ts` to match the Resource exactly.
- Page in `resources/js/pages/<area>/<name>.tsx`, default export, `<Head title>`, wrapped in a layout.
- Build the UI from `@/components/ui/*` (shadcn) and theme tokens; labels tied to inputs.
- Inertia forms: `useForm`. JSON: `fetch` with `Accept: application/json`, handle `422` via `body.errors`, handle `!response.ok`, abort stale requests in effects.
- URLs via Ziggy `route('name')`.

## 8. Tests

Create `tests/Feature/<Area>/<Name>Test.php` with `uses(RefreshDatabase::class);` and cover:

- happy path (`assertCreated` / `assertOk`, `assertJsonPath`, `assertDatabaseHas`)
- each validation rule (use a dataset)
- filters and pagination
- auth/authorization if the route is protected

## 9. Verify

Run all of these and fix every failure before reporting done:

```bash
./vendor/bin/pint
./vendor/bin/pest
npm run types
npm run lint
npm run format
npm run build
```

If a command cannot run in the current environment (e.g. dependencies not installed), say so explicitly in the summary instead of claiming it passed.

## 10. Report

Summarize: files added/changed per layer, any schema change (and whether it needs `php artisan migrate` on deploy), API contract changes, and the check results.
