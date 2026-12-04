# FastAPI Blog

**[Live Demo](https://fastapi-service-96934385176.europe-west2.run.app/)** · **[API Docs](https://fastapi-service-96934385176.europe-west2.run.app/docs)**

A full-stack blog application built with **FastAPI**, **async SQLAlchemy 2.0**,
**PostgreSQL**, **AWS S3**, and **Jinja2 + Bootstrap 5**.

The application supports user authentication, account management, blog post
management, profile picture uploads, password recovery, and dynamically
paginated content.

Containerized with Docker and deployed on Google Cloud Run.

## Features

- **Authentication & Security**
  - JWT-based authentication (`PyJWT`) with Argon2 password hashing (`pwdlib`)
  - Full account lifecycle: registration, login, profile updates, password changes, and account deletion
  - Password reset flow via SMTP (`aiosmtplib`) with expiring, SHA-256 hashed tokens
  - Security headers middleware (`X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, and `Strict-Transport-Security`)
- **Blog & Pagination**
  - Create, read, update (`PUT`/`PATCH`), and delete posts with author ownership checks
  - Server-rendered Jinja2 pages with dynamic "Load More" pagination via the REST API
  - Light, dark, and auto theme switcher
- **Profile Picture Uploads**
  - Client-side preview and server-side image processing with Pillow (EXIF auto-orient, 300×300 center crop, JPEG optimization, 5 MB limit)
  - Stored in AWS S3 (`boto3`) with automatic cleanup of old images on update or account deletion
- **Production-Ready Infrastructure**
  - Async PostgreSQL support with separate pooled (`DATABASE_URL`) and direct (`DIRECT_DATABASE_URL`) URLs for Alembic migrations
  - `/health` endpoint with live database connectivity check
  - Multi-stage `Dockerfile` using `uv` and a non-root container user

## Tech Stack

- **Backend:** Python 3.14, FastAPI, SQLAlchemy 2.0 (async), Alembic, Pydantic Settings
- **Database:** PostgreSQL (`psycopg[binary]`)
- **Storage & Email:** AWS S3 (`boto3`), Pillow, `aiosmtplib`
- **Frontend:** Jinja2, Bootstrap 5.3, Vanilla ES Modules
- **Tooling & Testing:** `uv`, `pytest`, `anyio`, `httpx`, `moto` (mocked S3), Docker

## Project Structure

```text
.
├── alembic/                # Database migration scripts & async env.py
├── routers/
│   ├── posts.py            # /api/posts CRUD & pagination endpoints
│   └── users.py            # /api/users auth, profile, password & S3 picture endpoints
├── static/                 # CSS, JS modules, icons, default avatar
├── templates/              # Jinja2 HTML templates (pages + password reset email)
├── tests/                  # Async pytest suite with transactional rollback & mocked S3
├── auth.py                 # JWT & Argon2 helpers, CurrentUser dependency
├── config.py               # Pydantic Settings configuration
├── database.py             # Async SQLAlchemy engine & session factory
├── email_utils.py          # Async SMTP email delivery
├── image_utils.py          # Pillow processing & S3 upload/delete helpers
├── main.py                 # FastAPI app, middleware, /health, HTML routes
├── models.py               # User, Post, and PasswordResetToken ORM models
├── schemas.py              # Pydantic request/response schemas
├── populate_db.py          # Script to seed sample users, posts, and S3 images
├── check_s3.py             # Script to verify S3 credentials and permissions
├── Dockerfile              # Multi-stage production container build
└── pyproject.toml          # Project metadata & dependencies
```

## Getting Started

### Prerequisites

- Python 3.14+
- [`uv`](https://docs.astral.sh/uv/)
- PostgreSQL (local or managed, e.g., Neon)
- An AWS S3 bucket (for profile picture uploads)
- An SMTP server (e.g., Mailtrap for development)

### 1. Clone and Install Dependencies

```bash
git clone https://github.com/Seb-Syd/Python-FastAPI.git
cd Python-FastAPI
uv sync
```

### 2. Configure Environment Variables

Create a `.env` file in the project root:

```env
# Database (use pooled URL for runtime, direct URL for Alembic migrations)
DATABASE_URL=postgresql+psycopg://user:password@host/blog?sslmode=require
DIRECT_DATABASE_URL=postgresql+psycopg://user:password@host/blog?sslmode=require

# Auth (generate with: python -c "import secrets; print(secrets.token_hex(32))")
SECRET_KEY=your-secret-key

# AWS S3
S3_BUCKET_NAME=your-bucket-name
S3_REGION=eu-north-1
S3_ACCESS_KEY_ID=your-access-key-id
S3_SECRET_ACCESS_KEY=your-secret-access-key

# Email (SMTP)
MAIL_SERVER=sandbox.smtp.mailtrap.io
MAIL_PORT=2525
MAIL_USERNAME=your-smtp-username
MAIL_PASSWORD=your-smtp-password
MAIL_FROM=noreply@fastapiblog.com
MAIL_USE_TLS=true

# App URL (used for password reset links)
FRONTEND_URL=http://localhost:8000
```


### 3. Run Database Migrations

```bash
uv run alembic upgrade head
```

### 4. Start the Development Server

```bash
uv run fastapi dev main.py
```

The app will be available at `http://localhost:8000`, with interactive API docs at `http://localhost:8000/docs`.

### Optional Utilities

- **Verify S3 connectivity:**
  ```bash
  uv run check_s3.py
  ```
- **Seed sample data (clears existing DB rows and S3 profile images):**
  ```bash
  uv run populate_db.py
  ```

## API Overview

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/health` | Health check (verifies DB connection) |
| `POST` | `/api/users` | Register a new user |
| `POST` | `/api/users/token` | Log in and receive a JWT access token |
| `GET` | `/api/users/me` | Get current authenticated user |
| `PATCH` | `/api/users/{user_id}` | Update username or email |
| `DELETE` | `/api/users/{user_id}` | Delete user account and S3 image |
| `PATCH` | `/api/users/{user_id}/picture` | Upload/replace profile picture |
| `DELETE` | `/api/users/{user_id}/picture` | Delete profile picture |
| `PATCH` | `/api/users/me/password` | Change password |
| `POST` | `/api/users/forgot-password` | Request a password reset email |
| `POST` | `/api/users/reset-password` | Reset password using a valid token |
| `GET` | `/api/users/{user_id}/posts` | Get paginated posts by a specific user |
| `GET` | `/api/posts` | Get paginated list of all posts |
| `POST` | `/api/posts` | Create a new post |
| `GET` | `/api/posts/{post_id}` | Get a single post by ID |
| `PUT` / `PATCH` | `/api/posts/{post_id}` | Update a post (author only) |
| `DELETE` | `/api/posts/{post_id}` | Delete a post (author only) |

## Running Tests

Tests run against a local PostgreSQL test database (`test_blog` configured in `tests/conftest.py`) using per-test transactional rollbacks and `moto` for in-memory S3 mocking:

```bash
uv run pytest
```

## Docker

Build and run the production container locally:

```bash
docker build -t fastapi-app .
docker run -p 8080:8080 --env-file .env fastapi-app
```

Visit `http://localhost:8080` (or `http://localhost:8080/health`).

## Deployment (Google Cloud Run)

### Build and Push to Artifact Registry

```bash
gcloud builds submit \
    --tag europe-west2-docker.pkg.dev/YOUR_PROJECT_ID/fastapi-repo/fastapi-app
```

### Deploy to Cloud Run

```bash
gcloud run deploy fastapi-service \
    --image europe-west2-docker.pkg.dev/YOUR_PROJECT_ID/fastapi-repo/fastapi-app \
    --region europe-west2 \
    --allow-unauthenticated
```

Configure the production environment variables (`DATABASE_URL`, `SECRET_KEY`, S3, SMTP, and `FRONTEND_URL`) in the Cloud Run service settings.