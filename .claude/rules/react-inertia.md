---
paths:
  - "resources/js/**/*.ts"
  - "resources/js/**/*.tsx"
  - "resources/css/**/*.css"
---

# React, TypeScript, Inertia and Tailwind rules

## TypeScript

- No `any`. Type props, state and API responses; put shared types in `resources/js/types/index.d.ts`.
- Use `interface` for object shapes that mirror backend data; keep field names in `snake_case` to match Laravel JSON.
- Use `import type` for type-only imports.
- `npm run types` must pass.

## React

- Function components only; one page component per file under `resources/js/pages/`, default-exported, path matching the `Inertia::render('feedback/index')` name.
- Follow the Rules of Hooks; satisfy `react-hooks/exhaustive-deps` instead of disabling it.
- Do not store derived values in state; compute them during render or with `useMemo` when expensive.
- Keep static data (option lists, emoji maps) as module-level constants, not `useState`.
- Give list items stable keys (`key={item.id}`), never the array index for dynamic lists.
- Extract reusable pieces into `resources/js/components/`; custom hooks go in `resources/js/hooks/` and start with `use`.

## Inertia and data

- For forms that post to web routes, use Inertia's `useForm` (`data`, `setData`, `post`, `processing`, `errors`, `reset`).
- Generate URLs with Ziggy's `route('name')`, not hard-coded paths.
- When calling JSON endpoints with `fetch`, send `Accept: application/json`, check `response.ok`, handle `422` by reading `errors`, and handle network failures. Cancel stale requests with `AbortController` in effects.
- Use `<Head title="…" />` on every page and wrap app pages in the matching layout from `resources/js/layouts/`.

## UI and styling

- Prefer the shadcn/ui components in `resources/js/components/ui/` (`Button`, `Input`, `Label`, `Card`, `Select`, …) over hand-styled HTML elements. Add new ones with the shadcn CLI so they match `components.json`.
- Merge class names with `cn()` from `@/lib/utils`.
- Use Tailwind utilities and the theme tokens in `resources/css/app.css` (`bg-background`, `text-foreground`, `text-muted-foreground`) so dark mode works; avoid hard-coded colors like `text-gray-900`.
- Accessibility: every input has a `<Label htmlFor>` matching its `id`; buttons have text or `aria-label`; interactive emoji/icons are real `<button>`s with `aria-pressed` or radio semantics.
- Icons come from `lucide-react`.

## Formatting

- Prettier (`npm run format`) and ESLint (`npm run lint`) are the source of truth: 4-space indent, single quotes, semicolons, 150-char lines, imports and Tailwind classes auto-sorted.
- Import from the `@/` alias, not long relative paths.
