# Render Deployment Notes

Deploy Ticket Creator as a single FastAPI web service so the frontend and the API share an origin. This lets the browser send the session cookie without exposing the JWT to JavaScript.

## Build and start

- **Build command:** `pip install -r requirements.txt && alembic upgrade head`
- **Start command:** `uvicorn app.main:app --host 0.0.0.0 --port $PORT`

## Environment variables

| Variable | Value |
|---|---|
| `DATABASE_URL` | Connection string of your PostgreSQL database (the live demo uses Neon) |
| `SECRET_KEY` | A new random secret, never reused from local development |
| `COOKIE_SECURE` | `true` |
| `CORS_ORIGINS` | Leave empty for the single-origin deployment |

Generate a secret with:

```bash
python -c "import secrets; print(secrets.token_urlsafe(48))"
```

If the frontend is hosted separately:

- Set `CORS_ORIGINS` to its exact HTTPS origin, without a trailing slash.
- Define `window.TICKET_CREATOR_API_URL` before `js/api.js` loads, pointing to the API service.

## Users and administrators

- **Public registration** (`POST /auth/register`) creates regular users only; the role is always set on the server.
- **The first administrator** is never created over HTTP. After the database is connected and migrations have run, create it from a trusted shell:

```bash
python -m app.scripts.create_admin
```

The command prompts for the admin details and a password of at least 12 characters.

- **Further users, including administrators,** can only be created through `POST /auth/` by an authenticated administrator.

## Local development

Copy `.env.example` to `.env`, provide a local database URL, generate a distinct secret, and keep `COOKIE_SECURE=false` when serving over plain HTTP. Never reuse a local secret in production.
