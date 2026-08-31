# Task Management System

A backend REST API for managing personal tasks, built with Flask, SQLAlchemy,
and JWT authentication.

Built for the Redynox Python Developer Internship — Task 1 (Full-Stack Python
Application, Backend Focus).

## Features

- User registration and login (JWT-based authentication)
- Full CRUD for tasks (create, read, update, delete)
- Tasks are scoped to the logged-in user — you can only see/edit your own
- Input validation on every write endpoint
- Consistent JSON error responses with proper HTTP status codes
- Filtering (`status`, `priority`) and pagination on the task list endpoint
- Structured, blueprint-based project architecture

## Project Structure

```
task_manager/
├── app/
│   ├── __init__.py          # App factory, blueprint & error handler registration
│   ├── config.py             # Environment-based configuration
│   ├── extensions.py         # db, jwt objects (avoids circular imports)
│   ├── models/
│   │   ├── user.py           # User model (password hashing)
│   │   └── task.py           # Task model
│   ├── routes/
│   │   ├── auth.py           # /auth/register, /auth/login
│   │   └── tasks.py          # /tasks CRUD endpoints
│   └── utils/
│       └── validators.py     # Reusable input validation functions
├── run.py                    # App entry point
├── requirements.txt
├── .env.example
└── README.md
```

## Setup (Local Development)

1. **Clone and enter the project, then create a virtual environment:**

   ```bash
   python -m venv venv
   source venv/bin/activate       # Windows: venv\Scripts\activate
   ```

2. **Install dependencies:**

   ```bash
   pip install -r requirements.txt
   ```

3. **Set up environment variables:**

   ```bash
   cp .env.example .env
   ```

   Edit `.env` and set your own `SECRET_KEY` and `JWT_SECRET_KEY`
   (any random string works for local dev).

4. **Run the app:**

   ```bash
   python run.py
   ```

   This creates `task_manager.db` (SQLite) automatically and starts the
   server at `http://127.0.0.1:5000`.

5. **Check it's running:**

   ```bash
   curl http://127.0.0.1:5000/health
   ```

## API Documentation

All request/response bodies are JSON. Protected endpoints require an
`Authorization: Bearer <token>` header, using the token returned by `/auth/login`.

### Auth

| Method | Endpoint         | Auth required | Description         |
|--------|------------------|----------------|----------------------|
| POST   | `/auth/register` | No             | Create a new account |
| POST   | `/auth/login`    | No             | Log in, get a JWT    |

**POST /auth/register**
```json
// Request
{ "username": "cxpher", "email": "cxpher@example.com", "password": "secret123" }

// 201 Response
{ "message": "User registered successfully.", "user": { "id": 1, "username": "cxpher", "email": "cxpher@example.com", "created_at": "..." } }
```

**POST /auth/login**
```json
// Request
{ "email": "cxpher@example.com", "password": "secret123" }

// 200 Response
{ "message": "Login successful.", "access_token": "<jwt>", "user": { ... } }
```

### Tasks

| Method | Endpoint       | Auth required | Description                          |
|--------|----------------|----------------|----------------------------------------|
| POST   | `/tasks`       | Yes            | Create a task                          |
| GET    | `/tasks`       | Yes            | List your tasks (filters + pagination) |
| GET    | `/tasks/<id>`  | Yes            | Get one task                           |
| PUT/PATCH | `/tasks/<id>` | Yes         | Update a task                          |
| DELETE | `/tasks/<id>`  | Yes            | Delete a task                          |

**POST /tasks**
```json
// Request
{ "title": "Finish internship task", "priority": "high", "due_date": "2026-09-01T00:00:00" }

// 201 Response
{ "message": "Task created.", "task": { "id": 1, "title": "...", "status": "pending", "priority": "high", ... } }
```

**GET /tasks?status=pending&priority=high&page=1&per_page=20**
```json
{ "tasks": [ ... ], "page": 1, "per_page": 20, "total": 3, "total_pages": 1 }
```

Valid `status` values: `pending`, `in_progress`, `completed`
Valid `priority` values: `low`, `medium`, `high`

### Error Responses

All errors return JSON in this shape:
```json
{ "error": "Task not found." }
```
or, for validation errors:
```json
{ "errors": ["Title is required and cannot be empty."] }
```

| Status | Meaning                                |
|--------|------------------------------------------|
| 400    | Bad request / validation failed          |
| 401    | Missing or invalid credentials/token     |
| 404    | Resource not found                       |
| 405    | Method not allowed on that endpoint      |
| 409    | Conflict (e.g. username/email taken)     |
| 422    | Malformed auth token                     |
| 500    | Unexpected server error                  |

## Testing with Postman

1. Register a user via `POST /auth/register`.
2. Log in via `POST /auth/login` and copy the `access_token`.
3. In Postman, set an `Authorization` header of type **Bearer Token** on the
   `/tasks` requests, pasting in the token.
4. Try full CRUD: create a task, list tasks, get one by id, update it, delete it.
5. Test validation by sending an empty title or an invalid `status` value —
   you should get a `400` with a clear error message.

## Code Structure Explanation

The project follows the **application factory pattern** with **blueprints**,
which is the standard way to structure a Flask app once it grows past a
single file. Here's what each part does and why it's organized this way.

### `app/__init__.py` — Application Factory
Instead of creating one global `app = Flask(__name__)`, the app is built
inside a `create_app()` function. This means the app can be instantiated
multiple times with different configs (development, testing, production)
without those instances interfering with each other — important for
running automated tests against a clean, isolated app. This file is also
where extensions get attached, blueprints get registered, and error
handlers get defined, so it acts as the "wiring" for the whole app.

### `app/config.py` — Configuration
Holds one config class per environment (`Development`, `Production`,
`Testing`), all inheriting shared defaults from a base `Config` class.
Sensitive values (secret keys, database URLs) are pulled from environment
variables rather than hardcoded, so the same codebase can run locally on
SQLite and in production on PostgreSQL just by changing `.env`.

### `app/extensions.py` — Shared Extension Instances
`db` (SQLAlchemy) and `jwt` (JWTManager) are created here as bare objects,
*not* yet attached to an app. They get attached later via `db.init_app(app)`
inside the factory. This split exists specifically to avoid **circular
imports** — models need `db`, routes need both `db` and `jwt`, and the
factory needs to wire everything together. Defining them in their own
module lets every other file import `db`/`jwt` safely.

### `app/models/` — Database Layer
Each file defines one SQLAlchemy model (one table):
- **`user.py`** — stores users, hashes passwords with Werkzeug's
  `generate_password_hash`/`check_password_hash` (plain-text passwords are
  never stored), and exposes a `to_dict()` method for safe JSON serialization.
- **`task.py`** — stores tasks, with a `user_id` foreign key linking each
  task to its owner. The relationship is defined on the `User` model
  (`tasks = db.relationship(...)`) with `cascade="all, delete-orphan"`, so
  deleting a user automatically cleans up their tasks.

Keeping models in their own package (rather than one big `models.py`) makes
it easy to add more entities later (e.g. `Tag`, `Comment`) without one file
growing unmanageable.

### `app/routes/` — API Layer (Blueprints)
Each blueprint groups the endpoints for one resource:
- **`auth.py`** — `/auth/register` and `/auth/login`. Registration checks
  for duplicate username/email before creating a user; login verifies the
  password and issues a JWT.
- **`tasks.py`** — full CRUD for `/tasks`. Every route is decorated with
  `@jwt_required()`, and a helper (`_get_owned_task_or_none`) ensures a user
  can only ever fetch, update, or delete their *own* tasks — not just anyone's
  task by guessing an ID.

Blueprints are registered onto the app with a URL prefix
(`url_prefix="/auth"`, `url_prefix="/tasks"`) in `app/__init__.py`, so route
files themselves stay prefix-agnostic and easy to test in isolation.

### `app/utils/validators.py` — Input Validation
All validation logic lives in one place instead of being scattered inline
across routes. Each function takes the parsed JSON body and returns a list
of human-readable error strings (empty list = valid). Routes call these
functions first and return `400` immediately if anything fails, before
touching the database. Centralizing this also means the same rules (e.g.
valid `status` values) can't drift out of sync between create and update.

### Error Handling Strategy
Rather than handling errors ad hoc inside each route, `app/__init__.py`
registers Flask-level error handlers (`@app.errorhandler(404)`, etc.) plus
JWT-specific handlers (`@jwt.expired_token_loader`, etc.). This guarantees
every error — whether it's a validation failure, a missing route, an
expired token, or an unhandled server exception — comes back as the same
consistent JSON shape (`{"error": "..."}` or `{"errors": [...]}"`), rather
than Flask's default HTML error pages.

### `run.py` — Entry Point
Creates the app via the factory, sets up a Flask shell context (so
`flask shell` gives you `db`, `User`, and `Task` immediately), and calls
`db.create_all()` to build tables on first run in development.

### Why This Structure?
This mirrors how most production Flask APIs are organized: config,
extensions, models, routes, and utilities each get their own space, so the
codebase stays navigable as it grows. It also makes testing straightforward
— `create_app("testing")` spins up a fully isolated app with an in-memory
database, no manual setup/teardown required.

## Deployment Notes (e.g. Render)

- Set `FLASK_ENV=production`, plus `SECRET_KEY`, `JWT_SECRET_KEY`, and
  `DATABASE_URL` (PostgreSQL) as environment variables.
- Start command: `gunicorn run:app`
- Consider adding Flask-Migrate for schema migrations instead of `db.create_all()`
  once the app is live.
