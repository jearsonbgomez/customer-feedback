---
paths:
  - "database/**/*.php"
  - "app/Models/**/*.php"
---

# Database and Eloquent rules

## Migrations

- Create with `php artisan make:migration`; use anonymous class migrations with typed `up(): void` / `down(): void`.
- Never edit a migration that has been merged or deployed; add a new migration to change the schema.
- `down()` must reverse `up()` exactly.
- Choose precise column types: integers for numeric values (e.g. `unsignedTinyInteger('rating')`), `text` for long text, `foreignId()->constrained()->cascadeOnDelete()` for relations.
- Add indexes for columns used in `where`/`orderBy` filters (e.g. `rating`, `created_at`).
- Migrations must work on SQLite (local/tests) as well as the production driver.

## Models

- Declare `$fillable` explicitly; do not use `$guarded = []`.
- Declare casts in a `casts(): array` method (`'rating' => 'integer'`, `'meta' => 'array'`, `'published_at' => 'datetime'`).
- Add `HasFactory` and a matching factory in `database/factories/`.
- Do not override `toArray()` to shape API output; use an API Resource.
- Put reusable query constraints in local scopes (`scopeRating(Builder $query, int $rating)`) and relationships as typed methods (`public function user(): BelongsTo`).
- Avoid N+1 queries: eager load with `with()`; consider `Model::preventLazyLoading(! app()->isProduction())` in `AppServiceProvider`.
- Paginate list queries (`paginate()`/`cursorPaginate()`); never return unbounded `get()` from an endpoint.
