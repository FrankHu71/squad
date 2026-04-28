# Mal — History

## Learnings

### 2026-04-28 — Recipe listing page architecture (requested by Frank Hu)
- Settled on flat `pages/` + `components/` + `hooks/` + `types/` + `api/` dirs inside `frontend/src/` — avoids premature feature-folder complexity.
- Recipe object: `id` (UUID), `title`, `description`, `image` (URL), `author`, `tags` (string[]), `createdAt` (ISO 8601).
- API: `GET /api/recipes?page=1&limit=20` returns `{ data: Recipe[], pagination: { page, limit, total, totalPages } }`. Simple offset pagination, public endpoint.
- State: local state via a `useRecipes` custom hook — no global context until data needs to be shared cross-page.
- Naming: PascalCase components, `use`-prefixed hooks, camelCase route files, `interface` for types, kebab-case API paths.
