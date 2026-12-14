---
paths:
  - "tests/**/*.php"
  - "database/factories/**/*.php"
---

# Testing rules (Pest)

- Write tests with Pest's functional syntax: `test('...')` or `it('...')`, `expect()` chains, `beforeEach()`.
- Feature tests go in `tests/Feature/<Area>/`, unit tests in `tests/Unit/`. Name files `<Thing>Test.php`.
- Use `uses(RefreshDatabase::class);` in any file that touches the database. Tests run against SQLite `:memory:` (see `phpunit.xml`).
- Build data with model factories (`Feedback::factory()->count(3)->create()`); add a factory and the `HasFactory` trait for new models. Never rely on seeded or pre-existing rows.
- For JSON endpoints use `getJson`/`postJson` and assert precisely: `assertCreated()`, `assertOk()`, `assertUnprocessable()`, `assertJsonValidationErrors([...])`, `assertJsonPath(...)`, `assertJsonCount(...)`, and `assertDatabaseHas(...)`.
- Use `actingAs($user)` for authenticated routes.
- Use datasets (`->with([...])`) for validation edge cases instead of copy-pasted tests.
- Fake external effects: `Mail::fake()`, `Notification::fake()`, `Queue::fake()`, `Http::fake()`, `Event::fake()`.
- Cover the happy path, each validation rule, authorization (if any) and filters/pagination.
- Every bug fix comes with a test that fails without the fix.
- Run `./vendor/bin/pest` before finishing; do not skip or delete failing tests to get green.
