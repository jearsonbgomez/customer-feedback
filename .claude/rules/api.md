---
paths:
  - "app/Http/Controllers/Api/**/*.php"
  - "app/Http/Resources/**/*.php"
  - "app/Http/Requests/**/*.php"
  - "routes/api.php"
---

# JSON API rules

- Shape responses with API Resources (`php artisan make:resource FeedbackResource`), not by overriding `Model::toArray()`. Return `FeedbackResource::collection($query->paginate())` for lists so pagination meta and links are included.
- Wrap single items in `data` (the Resource default) and keep the shape the same across endpoints.
- Status codes: `200` read/update, `201` create (`->response()->setStatusCode(201)` or `response()->json(..., 201)`), `204` delete, `422` validation, `404` missing, `403` forbidden, `429` throttled.
- Validation errors use Laravel's default body: `{ "message": "...", "errors": { "field": ["..."] } }`. The frontend reads `errors`.
- Validate and whitelist query parameters (filters, sort, per-page) in a Form Request; cap `per_page`.
- Apply filters with `when()` or local query scopes, not nested `if` blocks:
  `Feedback::query()->when($rating, fn ($q) => $q->where('rating', $rating))->latest()->paginate(10)`.
- Never leak exception messages or stack traces in responses; let the exception handler decide based on `APP_DEBUG`.
- Throttle public `POST`/`PUT`/`DELETE` routes.
- Every endpoint gets a Pest feature test covering success, validation failure and filters.
