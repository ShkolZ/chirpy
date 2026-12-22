# chirpy

A small Twitter-like REST API in Go. Users sign up, log in, post short messages ("chirps") and delete their own.

## What it does

- Sign up and log in with email and password.
- Create, list, fetch and delete chirps. Only the author can delete a chirp.
- Refresh and revoke tokens.
- A webhook endpoint that marks a user as "Chirpy Red" when it receives a `user.upgrade` event with the right API key.
- A text-only length check and word filter endpoint (`POST /api/validate_chirp`, 140 characters, replaces three banned words with `****`).
- A health check and a hit counter for the static `/app/` files at `/admin/metrics`.

## How it works

- Routing is the standard library `http.ServeMux` with method-prefixed patterns (`GET /api/chirps/{chirpID}`). A small logging middleware wraps every route and a metrics middleware counts hits on the file server with an `atomic.Int32`.
- PostgreSQL through `lib/pq`. Queries are written in SQL under `backend/sql/queries` and turned into typed Go with sqlc. The schema is 5 goose migrations.
- Passwords are hashed with argon2id and the hash is excluded from JSON output.
- Access tokens are HS256 JWTs. Refresh tokens are random strings stored in the database with an expiry (60 days) and a `revoked_at` column, so they can be revoked.
- Deleting a chirp is a single `DELETE ... WHERE id = $1 AND user_id = $2`, so ownership is enforced in the query.
- The webhook checks an `Authorization: ApiKey <key>` header against `POLKA_KEY`.

## Running it

You need Go, PostgreSQL and the `goose` CLI.

Create a `.env` in the repo root (it is read as `./../.env`, so run the server from `backend/`):

```
DB_URL=postgres://user:pass@localhost:5432/chirpy?sslmode=disable
SECRET_KEY=change-me
POLKA_KEY=change-me-too
PLATFORM=dev
```

```sh
goose -dir backend/sql/schema postgres "$DB_URL" up
cd backend
go run .          # listens on :8080
```

Example:

```sh
curl -X POST localhost:8080/api/users -d '{"email":"a@b.c","password":"pw"}'
curl -X POST localhost:8080/api/login -d '{"email":"a@b.c","password":"pw"}'
curl -X POST localhost:8080/api/chirps -H "Authorization: Bearer <token>" -d '{"body":"hello"}'
curl localhost:8080/api/chirps
```

`POST /admin/reset` deletes all users and only works when `PLATFORM=dev`. Regenerate the query code with `sqlc generate` from the repo root.

## Status

Working, small, and not hardened.

- No tests.
- The access token lifetime is 60 days, which is far too long for real use. `MakeJWT` also logs the secret.
- The 140 character limit and word filter are only on `validate_chirp`, not on chirp creation.
- `UpdateCredentialsHandler` is written but not routed.
- The frontend folder is a placeholder page.
- The server port is fixed at 8080.

## Project layout

```
backend/
  main.go
  internal/handlers/   routes, auth, chirps, middleware
  internal/auth/       argon2id, JWT, bearer and API key parsing
  internal/database/   sqlc output (generated)
  sql/schema/          goose migrations
  sql/queries/
frontend/              static placeholder
```
