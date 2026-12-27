# WASAPhoto

> A photo-sharing social network with a documented REST API, a Go backend and a Vue.js frontend.
> Built for the **Web and Software Architecture (WASA)** course at Sapienza University of Rome.

![Go](https://img.shields.io/badge/Go-00ADD8?logo=go&logoColor=white)
![Vue.js](https://img.shields.io/badge/Vue.js-4FC08D?logo=vuedotjs&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![OpenAPI](https://img.shields.io/badge/OpenAPI-3.0-6BA539?logo=openapiinitiative&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

## Overview

WASAPhoto lets users share photos with the people who follow them. Users can post pictures, follow each other, like and comment, search for other users, and ban anyone they do not want to interact with.

The project was developed API-first:

1. The REST API was designed and documented in **OpenAPI 3** ([`doc/api.yaml`](doc/api.yaml)).
2. The API was implemented in **Go**, backed by **SQLite**.
3. A **Vue.js** single-page app consumes the API.
4. Both parts ship with **Dockerfiles**.

## Features

- **Login / sign-up in one step**: logging in with an unknown username creates the account.
- **Profiles** with follower, following and post counts; change your username (must be unique).
- **Photos**: upload JPEG or PNG images with a caption, view a user's photos (newest first), delete your own.
- **Follow / unfollow** other users, and list followers and followings.
- **Home feed**: photos from the users you follow, in reverse chronological order, with pagination.
- **Likes and comments** on photos. Comments can be removed by their author or by the photo's owner.
- **User search** by username prefix.
- **Ban / unban**: see [Ban semantics](#ban-semantics) below.


## Tech stack

| Layer | Technology |
|-------|------------|
| API specification | OpenAPI 3.0.3 |
| Backend | Go, [`julienschmidt/httprouter`](https://github.com/julienschmidt/httprouter), `logrus`, `ardanlabs/conf`, `gorilla/handlers` (CORS) |
| Database | SQLite via `mattn/go-sqlite3` (photos stored as BLOBs) |
| Frontend | Vue 3, Vue Router, Axios, Vite, Bootstrap |
| Deployment | Docker (separate backend and frontend images) |

## Architecture

```
┌──────────────────┐   REST / JSON    ┌──────────────────────────┐        ┌──────────┐
│  Vue.js frontend │ ───────────────▶ │       Go backend         │ ─────▶ │  SQLite  │
│  (webui/)        │  Authorization:  │  httprouter + handlers   │  SQL   │          │
│                  │  <user id>       │  service/api → database  │        │          │
└──────────────────┘                  └──────────────────────────┘        └──────────┘
```

The backend is split into layers:

- **`cmd/webapi`**: the executable. Loads configuration, opens the database, builds the router, applies CORS and (optionally) serves the embedded web UI.
- **`service/api`**: HTTP handlers. Each endpoint lives in its own file. Handlers validate input, enforce authorization and ban rules, and translate between API types and database types.
- **`service/database`**: all SQL. It exposes an `AppDatabase` interface, so no SQL leaks outside this package. Tables are created on startup if they do not exist.

### Authentication

Following the course specification, there is no real authentication. `POST /login` returns the user's numeric ID as the "token", and the client sends it back in the `Authorization` header on every other request. A request-wrapper middleware (`wrap` in `service/api/api-context-wrapper.go`) parses the header and puts the caller's ID in the request context.

Handlers that act on a user's own resources (upload, delete, follow, ban, change username, read own feed) return `403 Forbidden` when the `userID` in the path differs from the caller.

> ⚠️ This scheme is intentionally simplistic and **not suitable for production**: anyone who knows a user ID can impersonate that user.

### Ban semantics

When user A bans user B:

- any follow relationship between A and B is removed in **both** directions, and B can no longer follow A;
- B cannot view A's profile, photos, comments, likes, followers or followings (the API answers `403`);
- B cannot like or comment on A's photos (the request is rejected);
- A's photos no longer appear in B's feed, and A does not appear in B's search results.

## API overview

The full contract is in [`doc/api.yaml`](doc/api.yaml). All routes except `/login` require the `Authorization` header.

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/login` | Log in, or create the user if the username is new (`200` / `201`) |
| `GET` | `/profiles?search=<prefix>` | Search users by username prefix |
| `GET` | `/profiles/{userID}` | Profile with follower, following and post counts |
| `PUT` | `/profiles/{userID}/username` | Change your username |
| `GET` | `/profiles/{userID}/feed?limit=&offset=` | Your home feed (default limit 10, max 100) |
| `GET` / `POST` | `/profiles/{userID}/posts` | List a user's photos / upload a photo (multipart: `image`, `caption`) |
| `DELETE` | `/profiles/{userID}/posts/{photoID}` | Delete one of your photos |
| `PUT` / `DELETE` | `/profiles/{userID}/followings/{targetUserID}` | Follow / unfollow |
| `GET` | `/profiles/{userID}/followings`, `/followers` | List followings / followers |
| `PUT` / `DELETE` | `/profiles/{userID}/bans/{targetUserID}` | Ban / unban |
| `GET` | `/profiles/{userID}/bans` | List the users you banned |
| `PUT` / `DELETE` | `/profiles/{userID}/posts/{photoID}/likes/{likeID}` | Like / unlike a photo |
| `GET` | `/profiles/{userID}/posts/{photoID}/likes` | List who liked a photo |
| `GET` / `POST` | `/profiles/{userID}/posts/{photoID}/comments` | List / add comments |
| `DELETE` | `/profiles/{userID}/posts/{photoID}/comments/{commentID}` | Delete a comment |

Quick example:

```bash
# Log in (creates the user if it does not exist) and get the "token"
curl -X POST localhost:3000/login -d '{"username":"alice"}'
# {"User":{"UserID":1,"Username":"alice"},"Token":1}

# Upload a photo
curl -X POST -H "Authorization: 1" \
     -F "caption=Hello world" -F "image=@photo.jpg" \
     localhost:3000/profiles/1/posts
```

### Validation rules

- **Username**: 3 to 13 characters, unique (enforced by a `CHECK` constraint in the database; the web UI restricts it to letters, digits, `_` and `-`).
- **Photo**: JPEG or PNG only, detected from the file content rather than the extension; caption up to 64 characters, no `/` or `\`.
- **Search query**: 1 to 13 characters from `[a-zA-Z0-9_-]`.

## Database schema

```mermaid
erDiagram
    User ||--o{ Post : publishes
    User ||--o{ Comment : writes
    User ||--o{ Like : gives
    Post ||--o{ Comment : has
    Post ||--o{ Like : receives
    User ||--o{ Follow : "follower / followed"
    User ||--o{ Ban : "banner / banned"

    User {
        int userID PK
        text username UK
    }
    Post {
        int PhotoID PK
        int userID FK
        blob image
        text caption
        text created_at
    }
    Comment {
        int commentID PK
        int userID FK
        int PhotoID FK
        text lyric
        text created_at
    }
    Like {
        int userID PK, FK
        int PhotoID PK, FK
    }
    Follow {
        int followerID PK, FK
        int followedID PK, FK
    }
    Ban {
        int bannerID PK, FK
        int bannedID PK, FK
    }
```

Foreign keys are enabled (`?_foreign_keys=1`) with `ON DELETE CASCADE`, so removing a user or a photo also removes the rows that depend on it. Composite primary keys on `Like`, `Follow` and `Ban` prevent duplicates at the database level.

## Getting started

### Prerequisites

- Go (a C compiler is also needed, because `go-sqlite3` uses cgo)
- Node.js and npm, for the frontend
- Docker (optional)

Dependencies are vendored (`vendor/` for Go, `webui/node_modules` for the frontend), so no download step is needed.

### Run the backend

```bash
go run ./cmd/webapi
```

The API listens on `http://localhost:3000`. By default the database is stored in `/tmp/decaf.db`; choose another location with an environment variable:

```bash
CFG_DB_FILENAME=./wasaphoto.db go run ./cmd/webapi
```

| Setting | Env variable | Default |
|---------|--------------|---------|
| API address | `CFG_WEB_API_HOST` | `0.0.0.0:3000` |
| Debug address | `CFG_WEB_DEBUG_HOST` | `0.0.0.0:4000` |
| Database file | `CFG_DB_FILENAME` | `/tmp/decaf.db` |
| Debug logging | `CFG_DEBUG` | `false` |
| Config file | `CFG_CONFIG_PATH` | `/conf/config.yml` (an example is in [`demo/config.yml`](demo/config.yml)) |

Run `go run ./cmd/webapi --help` to see every option.

### Run the frontend (development)

In a second terminal:

```bash
cd webui
npm run dev
```

Open the URL printed by Vite (usually `http://localhost:5173`). The frontend talks to the backend at `http://localhost:3000`, set in `webui/vite.config.js`.

> The pages load Bootstrap and Font Awesome from a CDN (see `webui/index.html`), so an internet connection is needed for the UI to look right.

### Single binary with the embedded UI

```bash
cd webui && npm run build-embed && cd ..
go build -tags webui ./cmd/webapi
./webapi
```

The UI is then served by the backend under `/dashboard/`.

### Docker

```bash
# Backend
docker build -t wasaphoto-backend -f Dockerfile.backend .
docker run -p 3000:3000 \
  -e CFG_DB_FILENAME=/app/storage/wasaphoto.db \
  -v wasaphoto-data:/app/storage \
  wasaphoto-backend

# Frontend (nginx)
docker build -t wasaphoto-frontend -f Dockerfile.frontend .
docker run -p 8080:80 wasaphoto-frontend
```

Then open `http://localhost:8080`. The frontend is built with the API URL `http://localhost:3000`, so the backend must be reachable at that address from your browser.

## Project structure

```
.
├── cmd/
│   ├── webapi/            # main executable (config, DB, router, CORS, optional embedded UI)
│   └── healthcheck/       # health-check helper inherited from the course template
├── doc/
│   ├── api.yaml           # OpenAPI 3 specification
│   └── screenshots/       # images used in this README
├── service/
│   ├── api/               # HTTP handlers, request context, API types
│   ├── database/          # SQL layer behind the AppDatabase interface
│   └── globaltime/        # time wrapper (easier to test)
├── webui/                 # Vue 3 + Vite single-page app
│   └── src/{views,components,router,services}
├── demo/config.yml        # sample configuration file
├── Dockerfile.backend
├── Dockerfile.frontend
└── vendor/                # vendored Go dependencies
```

## Screenshots

<p align="center">
  <img src="doc/screenshots/login.png" width="48%" alt="Login page">
  <img src="doc/screenshots/profile.png" width="48%" alt="User profile">
</p>
<p align="center">
  <img src="doc/screenshots/feed.png" width="48%" alt="Home feed">
</p>

## Known limitations

- Authentication is a placeholder (the user ID is the token), as required by the course specification.
- Images are stored as BLOBs in SQLite, which is simple but does not scale to large photo collections.
- The frontend API URL is hard-coded at build time.

## Credits

Based on the "Fantastic Coffee (decaffeinated)" template by Enrico Bassetti, provided for the WASA course at Sapienza University of Rome.

## License

Released under the MIT License. See [LICENSE](LICENSE).