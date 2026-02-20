# Simple Blog Backend (Node.js + Express + PostgreSQL)

This repository contains a minimal backend for a blog system with `users`, `posts`, and `comments`.

**Files added**
- `db/schema.sql` — SQL schema for PostgreSQL
- `src/index.js` — Express server and API routes
- `src/db.js` — Postgres pool helper
- `src/middleware/auth.js` — JWT auth middleware
- `.env.example` — example environment variables
- `package.json` — dependencies and scripts

**Database schema (summary)**
- `users` (id, username, email, password_hash, created_at)
- `posts` (id, user_id -> users.id, title, body, created_at)
- `comments` (id, post_id -> posts.id, user_id -> users.id (nullable), body, created_at)

Relationships:
- A `user` has many `posts`.
- A `post` belongs to a `user` and has many `comments`.
- A `comment` belongs to a `post` and optionally belongs to a `user`.

Validations (backend):
- `signup`: requires `username`, `email`, `password` (password >= 6 chars). Unique constraint on `username` and `email`.
- `login`: requires `email`, `password`.
- `create post`: requires auth and `title`, `body`.
- `add comment`: requires auth and `body`; verifies post exists.

API Routes
- `POST /signup` — body: `{ username, email, password }` -> returns `{ user, token }`
- `POST /login` — body: `{ email, password }` -> returns `{ user, token }`
- `POST /posts` — headers: `Authorization: Bearer <token>`, body: `{ title, body }` -> creates post
- `GET /posts` — fetch all posts with nested comments. Response: array of posts, each includes `comments` array.
- `POST /posts/:id/comments` — headers: `Authorization: Bearer <token>`, body: `{ body }` -> creates comment for post `:id`

Frontend
- A minimal static frontend is available at `frontend/index.html`. The backend serves it automatically when running `npm run dev`.

Open http://localhost:4000/ in your browser to use the frontend.

Running locally
1. Create a Postgres database, e.g. `blogdb`.
2. Run the SQL schema in `db/schema.sql` against your database.
3. Copy `.env.example` to `.env` and update `DATABASE_URL` and `JWT_SECRET`.
4. Install dependencies and start:

```bash
npm install
npm run dev   # or `npm start`
```

Try the APIs with `curl` or Postman. Example signup:

```bash
curl -X POST http://localhost:4000/signup \
  -H 'Content-Type: application/json' \
  -d '{"username":"alice","email":"alice@example.com","password":"password123"}'
```

Notes & next steps
- Add stronger validation (email format), rate limiting, and input sanitization for production.
- Add pagination for `GET /posts` when scaling.
- Add CORS if accessing from a browser frontend.
