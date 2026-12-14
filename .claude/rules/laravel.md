---
paths:
  - "app/**/*.php"
  - "routes/**/*.php"
  - "config/**/*.php"
  - "bootstrap/**/*.php"
---

# Laravel and PHP rules

## Style

- Format with Laravel Pint (`./vendor/bin/pint`); never hand-format against it.
- Add parameter and return types to every method (`public function index(Request $request): JsonResponse`).
- Use `declare(strict_types=1);` only if the file you are editing already has it; keep files consistent.
- Use constructor property promotion and `readonly` where it fits.
- No unused imports, no commented-out code, no `dd()`/`dump()`/`var_dump()` left in.

## Controllers

- Keep controllers thin: validate, call the model or a service/action class, return a response.
- Use resourceful method names (`index`, `store`, `show`, `update`, `destroy`) and `Route::apiResource()` / `Route::resource()` where they fit.
- Validate with a Form Request class (`php artisan make:request StoreFeedbackRequest`), not inline `$request->validate()` in new code.
- Use only validated data: `Model::create($request->validated())`, never `$request->all()`.
- Inject `Request` (or the Form Request) instead of calling the `request()` helper.
- Do not wrap code in `try/catch` to turn `ValidationException` or `ModelNotFoundException` into responses: Laravel already renders them as 422/404 JSON for API requests. Customize rendering in `bootstrap/app.php` `withExceptions()` if needed.
- Use route model binding (`show(Feedback $feedback)`) instead of manual `find()` + 404.

## Routing

- Name every route (`->name('api.feedback.index')`) and generate URLs by name: `route()` in PHP, Ziggy's `route()` in React.
- Inertia pages go in `routes/web.php`; JSON endpoints in `routes/api.php`.
- Group routes by middleware (`auth`, `guest`, `throttle:…`) instead of repeating it.

## Configuration and security

- Read env values only in `config/*.php`; use `config('…')` in code, never `env()` outside config (it breaks `config:cache`).
- Rate-limit public write endpoints (`throttle:` middleware).
- Use `$fillable` (or a narrow `$guarded`) on models; never `$guarded = []`.
- Authorize with Policies/Gates (`$this->authorize()`, `can` middleware) when a resource has an owner.
- Escape nothing by hand in Blade/Inertia: rely on the framework; never use `{!! !!}` with user input.
