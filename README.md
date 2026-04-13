# D&D Backend Generated

Minimal FastAPI backend scaffold with async SQLAlchemy, Alembic, PostgreSQL, and JWT authentication.

## Included

- FastAPI application entrypoint
- Async SQLAlchemy 2.0 engine and session management
- User model and Pydantic schemas
- Registration, login, and current-user endpoints
- Alembic environment configuration
- Docker and docker-compose setup

## Quick Start

1. Copy `.env.example` to `.env`
2. Start services with `docker compose up --build`
3. Open `http://localhost:8000/docs`

## API Endpoints

- `POST /auth/register`
- `POST /auth/login`
- `GET /auth/me`
- `GET /health`

## Notes

- Alembic environment is configured, but no revision files are generated yet.
- The application creates database tables on startup for a fast initial bootstrap.
