# Ticket Creator

**An IT support ticketing and knowledge management platform where knowledge is built while solving tickets.**

[Live Demo](https://ticket-creator-app-7ou6.onrender.com) | [Demo Video](https://lnkd.in/p/ezfdmtJr)


**Demo access:** you can create your own account, or use the shared demo account:

- Username: `testuser`
- Password: `Test123456789`

This is a public demo: please don't use real passwords or sensitive data. The shared account can be modified by anyone.

> The demo runs on Render's free tier, so the first load may take a few seconds while the service wakes up.

## Overview

Support teams lose time to scattered documentation, repetitive troubleshooting, and inconsistent tickets. Ticket Creator connects tickets, troubleshooting templates, issue types, tools, forms, and knowledge base articles in one structured system, so technical knowledge is captured during real incidents and reused instead of being lost after each resolution.

The project started from a real workflow: taking support calls and needing faster access to the right troubleshooting steps, plus less repetitive ticket documentation.

## Features

- Quick ticket creation and management, with automated ticket titles, descriptions, and time entries
- Reusable, customizable troubleshooting templates
- Issue Types and Tools linked to each other and to their templates
- Form templates for collecting additional information from users
- Centralized Knowledge Base, with entries tied to issue types and templates
- Knowledge Base Notes by category (Alert, Overview, Note), with pinned notes for quick access
- Queue organization and routing
- JWT authentication with protected routes

## Screenshots
 
![Ticket Creator screenshot 1](docs/Captura%20de%20pantalla%202026-12-04%20121350.png)
 
![Ticket Creator screenshot 2](docs/Captura%20de%20pantalla%202026-12-04%20121413.png)
 
![Ticket Creator screenshot 3](docs/Captura%20de%20pantalla%202026-12-04%20121458.png)
 
![Ticket Creator screenshot 4](docs/Captura%20de%20pantalla%202026-12-04%20122551.png)
 
![Ticket Creator screenshot 5](docs/Captura%20de%20pantalla%202026-11-05%20120615.png)

## How the pieces connect

The core of the system is its relationships: issue types, tools, troubleshooting templates, forms, knowledge base entries and notes, tickets, and queues are linked through foreign keys. Information is maintained in one place and reused across resources instead of duplicated, so the relevant knowledge appears based on the issue being handled.

## Tech Stack

| Category | Technology |
|---|---|
| Backend | Python, FastAPI, Pydantic |
| ORM & Migrations | SQLAlchemy, Alembic |
| Database | PostgreSQL |
| Authentication | JWT |
| Frontend | HTML5, CSS3, Vanilla JavaScript, Jinja2 |
| Deployment | Render (app), Neon (PostgreSQL) |

## Running Locally

**Requirements:** Python 3.x and a PostgreSQL database (local or hosted, for example Neon).

```bash
# 1. Clone the repository
git clone https://github.com/josedanieltiradoramirez/ticket-creator-app.git
cd ticket-creator-app

# 2. Create and activate a virtual environment
python -m venv venv
venv\Scripts\activate        # Windows
source venv/bin/activate     # Linux / macOS

# 3. Install dependencies
pip install -r requirements.txt
```

**4. Configure environment variables.** Copy `.env.example` to `.env` in the project root and fill in your values:

```env
DATABASE_URL=postgresql://username:password@localhost:5432/ticket_creator
SECRET_KEY=GENERATE_A_RANDOM_SECRET
COOKIE_SECURE=false
CORS_ORIGINS=http://127.0.0.1:5500,http://localhost:5500,http://127.0.0.1:8000,http://localhost:8000
ENABLE_API_DOCS=true
```

| Variable | Description |
|---|---|
| `DATABASE_URL` | PostgreSQL connection string |
| `SECRET_KEY` | Secret used to sign JWT tokens. Generate one with `python -c "import secrets; print(secrets.token_urlsafe(32))"` |
| `COOKIE_SECURE` | `true` in production (HTTPS), `false` for local development |
| `CORS_ORIGINS` | Comma-separated list of allowed origins |
| `ENABLE_API_DOCS` | `true` to expose FastAPI's interactive API documentation |

```bash
# 5. Apply database migrations
alembic upgrade head

# 6. Run the application
uvicorn app.main:app --reload
```

The app will be available at `http://127.0.0.1:8000`. With `ENABLE_API_DOCS=true`, the interactive API documentation is available at `http://127.0.0.1:8000/docs`.

## Deployment

The live demo runs on Render with a Neon PostgreSQL database. See [RENDER_DEPLOYMENT.md](RENDER_DEPLOYMENT.md) for deployment notes.

## Roadmap

- More advanced ticket workflows and additional automation in ticket creation
- Intelligent suggestions based on historical incidents
- AI-assisted troubleshooting and knowledge retrieval

## Status

Active development.

## Author

**José Daniel Tirado Ramírez** | Technical Support Engineer | Python, FastAPI, PostgreSQL

- GitHub: https://github.com/josedanieltiradoramirez
- LinkedIn: https://www.linkedin.com/in/josedanieltiradoramirez
