# BlogCraft – Implementation Plan

> Status: Planning finalized after `/grill-me` review (no application code created or modified).  
> Scope: Based on Week 1 setup, Week 2 documentation in `docs/`, `project-brief.md`, `.agent/rules.md`, and `/grill-me` decisions.

---

## 1. Current Project Baseline & Documentation Audit

### Existing Setup (Already Completed)
- **Root:** `.gitignore` (ignores `node_modules/`, `.env`, `*.db`, `dist/`), `.env.example`, `.agent/rules.md`, `project-brief.md`
- **Frontend (`client/`):** React `^19.3.1`, Vite `^8.4.5`, ESLint `^10.17.0`, `src/components/Navbar.jsx` (`GET /api/health` status badge), `src/App.jsx`, Vite proxy (`/api` → `http://localhost:5000`)
- **Backend (`server/`):** Express `^5.3.0`, `cors`, `dotenv` (CommonJS), `src/index.js` (`GET /`, `GET /api/health` → `{ ok: true }`), `server/.env` (`PORT=5000`), `npm run dev` (`node --watch src/index.js`)
- **Week 2 Documentation (`docs/`):**
  - `docs/week2-pages.md` — 5 application pages
  - `docs/wireframes/` — `home.png`, `post-detail.png`, `editor.png` (plus editable `.drawio` files)
  - `docs/blogcraft-erd/erd.png` & `erd.mmd` — `USER`, `POST`, `TAG`, `POST_TAG`
  - `docs/api-plan.md` — Auth, Post, and Tag REST endpoints, permissions, and rules

### Key Corrections Resolved in `/grill-me`
1. **Viewing own drafts:** Added dedicated protected endpoint `GET /api/posts/my` (registered *before* `/api/posts/:id` in Express). Non-authors requesting a draft by ID receive `404 Not Found` (not `403`) so private draft IDs are never leaked.
2. **Author-only enforcement:** UI button hiding is UX only; all `PUT`, `DELETE`, and `PATCH .../publish` endpoints strictly check `post.user_id === req.user.id` from the verified JWT on the backend (`403` mismatch, `404` missing) and ignore client-sent `user_id`/`created_at`.
3. **Tag cardinality & edit/delete permissions:** Posts allow **0–5 tags** (so drafts can be saved without forcing tags — note difference from `erd.mmd` `||--|{`), with composite PK `(post_id, tag_id)` blocking duplicate links. Tag `PUT`/`DELETE` are restricted to admin/authorized roles so one user cannot break tags across other users' posts.
4. **Public author projection:** Never expose `email` or `password` on public post endpoints — return only author `name` (and public `id` if needed).
5. **Comments & Forgot Password:** `docs/wireframes/post-detail.png` shows a Comments form and `docs/week2-pages.md` mentions Forgot Password; both remain **Stretch features** since they are not in `docs/api-plan.md` or the ERD.
6. **File naming note:** `docs/week2-pages.md` is the actual file created in Task 1 (referenced as `week2-planning.md` in the PDF instructions for Tasks 5–6).

---

## 2. Target Architecture & Planned Structure

Keep frontend (`client/`) and backend (`server/`) clearly separated as required by `.agent/rules.md`:

```text
BlogCraftFullstack/
├── client/
│   └── src/
│       ├── api/            # Fetch helpers (auth, posts, tags)
│       ├── components/     # Reusable UI (Navbar, PostCard, SearchBar, TagSelector, ProtectedRoute)
│       ├── context/        # AuthContext (logged-in user state)
│       ├── pages/          # HomePage, PostDetailPage, EditorPage, MyPostsPage, AuthPage
│       ├── App.jsx         # Client routing
│       └── main.jsx
└── server/
    └── src/
        ├── db/             # Database connection, schema init, seed script
        ├── middleware/     # authMiddleware, validate (Zod), errorHandler
        ├── routes/         # authRoutes, postRoutes, tagRoutes
        ├── controllers/    # Route handlers (auth, posts, tags)
        ├── schemas/        # Zod validation schemas
        └── index.js        # Express app setup & route registration
```

---

## 3. Plan by Workstream (All 9 Areas)

### 3.1 Frontend Development (React + Vite)
- Add client-side routing (`react-router-dom`) for all 5 pages from `docs/week2-pages.md`:
  - `/` — Home Page (Post List, search bar, tag filter, post cards with Read More)
  - `/posts/:id` — Post Detail Page (featured image, title, author, date, full content, Back to Home)
  - `/write` and `/edit/:id` — Editor Page (title, formatting toolbar, content editor, image option, live preview, Save Draft, Publish)
  - `/my-posts` — My Posts Page (Published & Draft sections, View / Edit / Delete actions)
  - `/login` and `/register` — Login / Register Page (form switching, validation feedback)
- Build reusable components: `Navbar` (extend existing component with nav links, user status, and API badge), `PostCard`, `SearchBar`, `TagPicker`, `ProtectedRoute`, `LoadingState`, `ErrorBanner`.
- Handle loading, empty, and error states cleanly on every page.

### 3.2 Backend Development (Node.js + Express 5)
- Refactor `server/src/index.js` to register middleware, routes, and a centralized error handler.
- Organize routes using REST conventions (`.agent/rules.md`):
  - `POST /api/auth/register`, `POST /api/auth/login`, `POST /api/auth/logout` (+ optional `GET /api/auth/me` to restore session)
  - `GET /api/posts`, `GET /api/posts/:id`, `POST /api/posts`, `PUT /api/posts/:id`, `DELETE /api/posts/:id`, `PATCH /api/posts/:id/publish` (+ planned `GET /api/posts/my` for authenticated author's drafts + published posts)
  - `GET /api/tags`, `POST /api/tags`, `PUT /api/tags/:id`, `DELETE /api/tags/:id`
- Keep `GET /api/health` returning `{ ok: true }`.
- Return consistent JSON status codes (`200`, `201`, `400`, `401`, `403`, `404`, `409`, `500`).

### 3.3 Database Design & Implementation
- Use SQLite (already matched by `*.db` in `.gitignore`, lightweight local setup) — confirm DB choice (SQLite vs. PostgreSQL) during `/grill-me`.
- Implement the 4 ERD entities from `docs/blogcraft-erd/erd.mmd`:
  - **`users`**: `id` (PK), `name`, `email` (UNIQUE, NOT NULL), `password` (hashed, NOT NULL)
  - **`posts`**: `id` (PK), `user_id` (FK → `users.id`), `title`, `content`, `status` (`'draft' | 'published'`, default `'draft'`), `created_at`, `updated_at` (decide on optional `image_url` / `excerpt`)
  - **`tags`**: `id` (PK), `name` (UNIQUE, case-insensitive uniqueness check to prevent duplicate tags)
  - **`post_tags`**: `post_id` (FK → `posts.id`, ON DELETE CASCADE), `tag_id` (FK → `tags.id`, ON DELETE CASCADE), composite PK `(post_id, tag_id)`
- Enable foreign key constraints and add indexes on `posts.user_id`, `posts.status`, and `tags.name`.
- Provide an idempotent schema initialization script and a small seed script (sample authors, posts, and tags matching the Home wireframe).

### 3.4 User Registration & Login
- Store passwords hashed using `bcrypt` / `bcryptjs` (never store or log plaintext passwords).
- Issue signed JWTs (secret stored in `server/.env` as `JWT_SECRET`, documented only as a placeholder in `.env.example`) via either HTTP-only cookie or `Authorization: Bearer <token>` header (confirm approach in `/grill-me`).
- Build `requireAuth` middleware (rejects unauthenticated requests with `401`) and `optionalAuth` middleware (used by `GET /api/posts/:id` so authors can view their own drafts while others get `403`/`404`).
- Implement `POST /api/auth/logout` (clear cookie / client removes token).
- Never return the `password` field in any API response.

### 3.5 Blog Post CRUD Operations
- **List published posts (`GET /api/posts`):** Public; returns only `status = 'published'` posts, joined with author name and tags. Support optional query params: `?search=` (title/content) and `?tag=` (filter by tag name/id).
- **View single post (`GET /api/posts/:id`):** Public if `published`; if `draft`, accessible **only** to the post's author (`user_id === req.user.id`), otherwise `403`/`404`.
- **Create post (`POST /api/posts`):** Requires auth; sets `user_id` from authenticated user (never trust client-sent `user_id`), supports initial `status` (`draft` by default) and optional `tagIds`.
- **Update post (`PUT /api/posts/:id`):** Requires auth + author ownership check (`403` if another user tries to edit); updates `title`, `content`, tags, and `updated_at`.
- **Delete post (`DELETE /api/posts/:id`):** Requires auth + author ownership check (`403` if not owner); removes post and cascades `post_tags` rows.

### 3.6 Draft & Publish Functionality
- New posts default to `status = 'draft'` when clicking **Save Draft**.
- Dedicated endpoint `PATCH /api/posts/:id/publish`: requires auth + author ownership check; validates required publish fields (`title` and `content` non-empty); sets `status = 'published'` and updates `updated_at`.
- Draft visibility strictly enforced on the backend:
  - Never included in public `GET /api/posts`
  - Blocked on `GET /api/posts/:id` for unauthenticated users and other authors
  - Listed only on the authenticated author's My Posts view
- Editor page shows **Save Draft** and **Publish** buttons matching `docs/wireframes/editor.png`.

### 3.7 Tag Management
- `GET /api/tags`: Public; returns all tags (sorted alphabetically) for filtering and editor selection.
- `POST /api/tags`: Requires auth; normalizes tag name (trim + case-insensitive check) and returns `409 Conflict` on duplicates.
- `PUT /api/tags/:id`: Requires auth + permission check (to finalize in `/grill-me`); validates uniqueness.
- `DELETE /api/tags/:id`: Requires auth + permission check (to finalize in `/grill-me`); cascades `post_tags` references cleanly.
- Post create/update endpoints synchronize `post_tags` inside a database transaction so partial updates cannot occur.

### 3.8 Frontend & Backend API Integration
- Reuse existing Vite dev proxy (`/api` → `http://localhost:5000`) so frontend uses relative `/api/...` calls without CORS issues during development.
- Create a small centralized fetch wrapper (`client/src/api/client.js`) that attaches auth credentials, parses JSON, and normalizes API & validation error messages.
- Manage login state in `AuthContext`; persist/restore session on refresh and handle `401` responses cleanly by redirecting to `/login`.
- Connect every page to its real API endpoints (no hardcoded post arrays once backend is ready).

### 3.9 Testing & Validation
- **Input Validation (Zod — required by `.agent/rules.md`):**
  - Validate request `body`, `params`, and `query` on all endpoints using a reusable `validate()` middleware.
  - Validate email format, password minimum length, confirm password match (client + server check if sent), non-empty title/content, valid `status` enum, valid IDs, and tag name length/characters.
  - Return clear, field-level `400` JSON errors.
- **Security & Error Handling:**
  - Verify `.env` stays ignored by Git; keep placeholder keys in `.env.example`.
  - Never leak stack traces or SQL errors in API responses.
- **Testing Checklist:**
  - Backend API integration tests (happy paths + `400`, `401`, `403`, `404`, `409` cases) covering auth, draft privacy, author-only edit/delete/publish, and duplicate tags.
  - Manual/UI end-to-end verification across all 5 pages (register → login → save draft → verify hidden when logged out → publish → search/filter by tag → edit → delete → logout).
  - Run `npm run lint` and `npm run build` inside `client/` after each UI phase.

---

## 4. Ordered Implementation Roadmap & Dependencies

| Phase | Milestone | Key Tasks | Depends On |
| --- | --- | --- | --- |
| **Phase 0** | Planning Sign-off | Run `/grill-me`, resolve open questions, update `docs/plan.md` | Week 2 docs (done) |
| **Phase 1** | Backend Foundation | Add Express folder layout, env config (`JWT_SECRET`, `DB_PATH`), centralized error handler, Zod validation middleware | Phase 0 |
| **Phase 2** | Database Layer | Set up DB connection, create `users`, `posts`, `tags`, `post_tags` tables with constraints & indexes, add seed script | Phase 1 |
| **Phase 3** | Authentication API | Implement register, login, logout, password hashing, JWT middleware (`requireAuth`, `optionalAuth`), Zod auth schemas | Phase 2 |
| **Phase 4** | Tag Management API | Implement `GET/POST/PUT/DELETE /api/tags`, normalization & duplicate prevention, Zod tag schemas | Phase 3 |
| **Phase 5** | Blog Post & Draft/Publish API | Implement `GET/POST/PUT/DELETE /api/posts`, `PATCH /api/posts/:id/publish`, author-only checks, draft isolation, `post_tags` sync, search & tag filters | Phase 3, Phase 4 |
| **Phase 6** | Frontend Core & Auth UI | Set up router, API client wrapper, `AuthContext`, updated `Navbar`, Login / Register page, `ProtectedRoute` | Phase 3 |
| **Phase 7** | Public Reader Pages | Build Home page (`PostCard`, search bar, tag filter) and Post Detail page (`Back to Home`) wired to API | Phase 5, Phase 6 |
| **Phase 8** | Author Pages | Build Editor page (toolbar, preview, tag picker, Save Draft, Publish) and My Posts page (published/drafts, view/edit/delete) | Phase 5, Phase 6 |
| **Phase 9** | Testing, Hardening & Demo | Run API & permission tests, E2E UI walkthrough, `eslint` + `vite build`, verify `.gitignore` & README, push to GitHub | Phase 7, Phase 8 |

---

## 5. Dependency Graph

```mermaid
flowchart TD
    P0["Phase 0: Finalize Plan (/grill-me)"] --> P1["Phase 1: Backend Foundation + Zod"]
    P1 --> P2["Phase 2: Database Schema + Seed"]
    P2 --> P3["Phase 3: Auth API + Middleware"]
    P3 --> P4["Phase 4: Tag API"]
    P3 --> P5["Phase 5: Post CRUD + Draft/Publish API"]
    P4 --> P5
    P3 --> P6["Phase 6: React Router + Auth UI"]
    P5 --> P7["Phase 7: Home & Post Detail Pages"]
    P6 --> P7
    P5 --> P8["Phase 8: Editor & My Posts Pages"]
    P6 --> P8
    P7 --> P9["Phase 9: Testing, Validation & Build"]
    P8 --> P9
```

---

## 6. MVP vs. Stretch Features

### Required Features (MVP)
- User registration, login, and logout with hashed passwords and protected endpoints
- Public Home page listing published posts with search & tag filtering
- Post Detail page displaying full content, author, published date, tags, and Back to Home button
- Editor page with title, content editor, preview, tag selection, **Save Draft**, and **Publish**
- My Posts page separating **Published** and **Draft** posts with View, Edit, and Delete actions
- Strict draft privacy and author-only permissions (edit, delete, publish)
- Tag listing, creation, and duplicate prevention (many-to-many via `post_tags`)
- Zod validation for request body, params, and query values + clear error handling
- Existing `/api/health` connection badge in `Navbar`

### Stretch Features (Post-MVP)
- Comments on Post Detail page (shown in `docs/wireframes/post-detail.png`)
- Rich-text / Markdown formatting toolbar actions & image upload storage (local/cloud instead of URL only)
- Forgot Password / email password reset flow
- Admin role for moderating tags and posts
- Pagination or infinite scroll on Home & My Posts pages
- Post likes, bookmarks, or reading-time estimates
- Automated CI test suite (GitHub Actions running backend tests + frontend lint/build)

---

## 7. Final Decisions from `/grill-me` (Task 6)

| # | Topic | Final Decision |
| --- | --- | --- |
| 1 | **Draft visibility** | Return `404 Not Found` (not `403`) when a non-author or guest requests a draft via `GET /api/posts/:id`, preventing draft ID leaks. Add protected `GET /api/posts/my` (placed *before* `/api/posts/:id`) for the My Posts page. |
| 2 | **Author-only editing** | Never rely on hiding Edit buttons in React alone. Enforce `post.user_id === req.user.id` strictly on the backend using the verified JWT (`403 Forbidden` on mismatch, `404` if missing). Ignore client-sent `user_id` and `created_at`. |
| 3 | **Duplicate tags** | Trim tag names and enforce case-insensitive uniqueness (`React` == `react`) via DB `UNIQUE` constraint (`COLLATE NOCASE` / normalized key). Return `409 Conflict` for duplicates. |
| 4 | **User authentication** | Hash passwords with `bcrypt`/`bcryptjs` (never store plaintext). Issue signed JWTs in **HTTP-only cookies** (`JWT_SECRET` in `server/.env`). Never return `password` in any response. |
| 5 | **Post deletion** | Hard-delete in MVP with `ON DELETE CASCADE` on `post_tags.post_id` so only join rows are removed and shared `tags` rows remain intact. Author-only check (`403`/`404`). Soft delete (`deleted_at`) is a Stretch feature. |
| 6 | **Publishing permissions** | `PATCH /api/posts/:id/publish` enforces author ownership (`403`) AND non-empty `title` & `content` (`400`). Direct publish on create uses the same validation; unpublish (`published` → `draft`) is a Stretch feature. |
| 7 | **Tag relationships & rights** | Allow **0–5 tags per post** (drafts do not require tags — note update vs. ERD `||--|{`), using composite PK `(post_id, tag_id)` to block duplicate links. Logged-in users can create/select tags; `PUT`/`DELETE /api/tags/:id` are restricted to admin/authorized roles in MVP. |
| 8 | **Access to other users' posts** | Public endpoints return published post fields + author `name` only (never `email` or `password`). Non-authors have read-only access to published posts; `404` on drafts; `403` on edit/delete/publish attempts. |

### Final User Permissions Matrix

| Action | Guest | Logged-in (Non-Author) | Post Author | Admin (Post-MVP) |
| --- | :---: | :---: | :---: | :---: |
| View published posts & author `name` | ✅ | ✅ | ✅ | ✅ |
| View draft post (`GET /api/posts/:id`) | ❌ (`404`) | ❌ (`404`) | ✅ | — |
| View own posts & drafts (`GET /api/posts/my`) | ❌ (`401`) | ✅ (own only) | ✅ (own only) | — |
| Create post (`POST /api/posts`) | ❌ (`401`) | ✅ | ✅ | ✅ |
| Edit / Delete / Publish post | ❌ (`401`) | ❌ (`403`) | ✅ | — |
| View tags (`GET /api/tags`) | ✅ | ✅ | ✅ | ✅ |
| Create tag (`POST /api/tags`) | ❌ (`401`) | ✅ | ✅ | ✅ |
| Edit / Delete tag (`PUT`/`DELETE /api/tags/:id`) | ❌ (`401`) | ❌ (`403`) | ❌ (`403`) | ✅ |
| View author `email` or `password` on posts | ❌ | ❌ | ❌ | ❌ |

### Updated MVP vs. Stretch Summary (Post-Review)
- **MVP confirmed:** Auth (`bcrypt` + HTTP-only JWT cookie), public `GET /api/posts` (published only, search/tag filter, author `name` only), `GET /api/posts/my` (protected), `404` for unauthorized drafts, strict backend author-only `PUT`/`DELETE`/`PATCH .../publish` (`403`), non-empty publish validation (`400`), hard delete cascading `post_tags` only, case-insensitive unique tags (`409`), 0–5 tags per post, Zod validation, centralized error handling.
- **Stretch confirmed:** Comments on Post Detail, Forgot Password email flow, soft delete (`deleted_at`), unpublish toggle, admin UI/role management for tags & moderation, image upload storage, pagination, likes/bookmarks, automated CI test suite.
