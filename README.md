# Job Profile API

A basic FastAPI app with users, user profiles, and JWT authentication.

## Setup

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

## Run

```powershell
uvicorn app.main:app --reload
```

Open `http://127.0.0.1:8000/docs` for the Swagger UI.

## Core endpoints

- `POST /auth/register` - create a user and empty profile
- `POST /auth/token` - login and receive a bearer token
- `GET /users/me` - fetch the authenticated user
- `GET /users/me/profile` - fetch the authenticated user's profile
- `PUT /users/me/profile` - update the authenticated user's profile

Set `SECRET_KEY` in your environment before running in production.
