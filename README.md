# Blessin Blog

A blog application built with **FastAPI**, async **SQLAlchemy** and **SQLite**. It serves a Bootstrap-styled website with Jinja2 templates and a JSON REST API from the same app.

## Features

- User registration and login with JWT bearer tokens
- Passwords hashed with Argon2 (via `pwdlib`)
- Create, read, update and delete posts, restricted to each post’s author
- Account management, including account deletion
- Profile picture upload (cropped to 300×300 JPEG, 5 MB limit)
- Paginated home and per-user post lists with “load more”
- Custom HTML error pages, with JSON errors for `/api` routes

## Tech stack

| Layer | Tools |
|---|---|
| Backend | FastAPI, Pydantic |
| Database | SQLite, SQLAlchemy (async), aiosqlite |
| Auth | PyJWT, pwdlib (Argon2) |
| Images | Pillow |
| Frontend | Jinja2, Bootstrap 5, vanilla JavaScript |

## Getting started

### Prerequisites

- Python 3.11 or newer

### Installation

```bash
git clone https://github.com/Blessino/blessin_blog.git
cd blessin_blog

python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

pip install "fastapi[standard]" "sqlalchemy[asyncio]" aiosqlite \
    pydantic-settings pyjwt "pwdlib[argon2]" pillow

mkdir media                      # required at startup, not tracked in Git
```

### Configuration

Create a `.env` file in the project root:

```env
SECRET_KEY=replace-with-a-long-random-string
```

Generate a key with:

```bash
python -c "import secrets; print(secrets.token_hex(32))"
```

| Variable | Default | Description |
|---|---|---|
| `SECRET_KEY` | required | Key used to sign tokens |
| `ALGORITHM` | `HS256` | JWT signing algorithm |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | `30` | Token lifetime |
| `MAX_UPLOAD_SIZE_BYTES` | `5242880` | Maximum profile picture size |
| `POSTS_PER_PAGE` | `10` | Default page size |

### Run

```bash
fastapi dev main.py
```

- Website: http://127.0.0.1:8000
- API docs: http://127.0.0.1:8000/docs

The SQLite database (`blog.db`) is created on first start.

## API

🔒 means an `Authorization: Bearer <token>` header is required.

### Users

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/users` | Register |
| POST | `/api/users/token` | Log in (form data; put the email in `username`) |
| GET | `/api/users/me` | Current user 🔒 |
| GET | `/api/users/{user_id}` | Public profile |
| GET | `/api/users/{user_id}/posts` | A user’s posts (`skip`, `limit`) |
| PATCH | `/api/users/{user_id}` | Update username or email 🔒 |
| DELETE | `/api/users/{user_id}` | Delete account and its posts 🔒 |
| PATCH | `/api/users/{user_id}/picture` | Upload profile picture (field `file`) 🔒 |
| DELETE | `/api/users/{user_id}/picture` | Remove profile picture 🔒 |

### Posts

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/posts` | List posts (`skip`, `limit` up to 100) |
| POST | `/api/posts` | Create a post 🔒 |
| GET | `/api/posts/{post_id}` | Get a post |
| PUT | `/api/posts/{post_id}` | Replace a post 🔒 |
| PATCH | `/api/posts/{post_id}` | Partially update a post 🔒 |
| DELETE | `/api/posts/{post_id}` | Delete a post 🔒 |

## Project structure

```
├── main.py           # App setup, page routes, error handlers
├── routers/          # API routes for users and posts
├── models.py         # Database models
├── schemas.py        # Request and response schemas
├── database.py       # Async engine and session
├── auth.py           # Password hashing and JWT
├── config.py         # Settings loaded from .env
├── image_utils.py    # Profile picture processing
├── templates/        # Jinja2 pages
└── static/           # CSS, JavaScript, icons, default avatar
```
