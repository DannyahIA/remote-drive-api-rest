# remote-drive-api-rest

A personal REST API for a remote-drive / file-manager app, written in Go.
It manages file and folder metadata, user profiles, starred and recent items,
trash, and zip backups of per-user drive folders, backed by PostgreSQL.

> **Status:** personal project, currently paused. Last updated November 2024.
> There is no test suite yet and no license file in this repository.

## Stack

| Component | Choice |
| --- | --- |
| Language | Go 1.22.5 |
| HTTP framework | Gin (`github.com/gin-gonic/gin`) |
| ORM / database | GORM + PostgreSQL (`gorm.io/driver/postgres`) |
| CORS | `github.com/gin-contrib/cors` |
| IDs | `github.com/google/uuid` (UUIDv7) |

## Project structure

```
.
├── cmd/personal_server/     # entry point — HTTP server on :8080
├── internal/
│   ├── controller/          # HTTP handlers (item, profile, backup, starred, recent, trash, ping)
│   ├── database/            # GORM connection setup
│   ├── model/               # GORM models (Item, Profile, Backup, Starred, Recent, Trash)
│   ├── router/              # route definitions
│   └── util/                # ZipFolder / UnzipFolder helpers
├── build/cw.bat             # Windows build script (see note below)
└── go.mod
```

## Prerequisites

- Go 1.22+
- PostgreSQL running locally with a database named `remote-drive`

The database connection is configured in `internal/database/database.go` and
currently points at a local PostgreSQL instance (`localhost:5432`, database
`remote-drive`). If the database is unreachable, the server still starts, but
every database-backed endpoint fails.

There are no migrations and no `AutoMigrate` in the code, so the tables must
already exist before the first run: `items`, `users`, `backup`, `starred`,
`recents`, `trash`.

## Run locally

```bash
go run ./cmd/personal_server
```

The server listens on port 8080. Health check:

```bash
curl http://localhost:8080/ping
# {"message":"pong"}
```

## Build

```bash
go build ./...
```

`build/cw.bat` builds a Windows binary to `bin/windows/main.exe`, but it
contains a placeholder `GOPATH` (`C:\path\to\your\go\workspace`) — edit it
for your machine before using it.

## Tests

There is no test suite in this repository yet.

## API

Base URL: `http://localhost:8080`. All routes are under `/file-manager`, except
the health check. CORS allows all origins; methods allowed are `POST`, `GET`
and `DELETE`. There is no auth middleware — endpoints are open.

### Health

| Method | Path | Description |
| --- | --- | --- |
| GET | `/ping` | Health check, returns `{"message":"pong"}` |

### Items — `/file-manager/item`

| Method | Path | Description |
| --- | --- | --- |
| GET | `/item/list` | List all items |
| POST | `/item/new-item` | Create an item (JSON body: `item_id`, `owner_id`, `item_name`, `item_path`, `type`, `size`) |
| DELETE | `/item/` | Delete items (JSON body: array of `{"id": <uint>}`) |
| PATCH | `/item/` | Rename items (JSON body: array of `{"id": <uint>, "name": "<new name>"}`) |
| GET | `/item/search` | Search items by name (JSON body: `{"query": "<text>"}`) |
| GET | `/item/download` | Get one item's metadata (JSON body: `{"id": <uint>}`) |
| POST | `/item/upload` | Register item metadata (JSON body: `{"items": [...]}`) |

Note: upload and download are metadata operations — upload registers item
records in the database, and download returns the item record as JSON. They do
not transfer file bytes.

### Profiles — `/file-manager/profile`

| Method | Path | Description |
| --- | --- | --- |
| GET | `/profile/login?email=…&password=…` | Log in (credentials as query parameters) |
| POST | `/profile/register` | Register a profile (JSON body: `name`, `email`, `password_hash`) |
| PATCH | `/profile/update` | Update a profile (JSON body including `user_id`) |
| DELETE | `/profile/delete?user_id=…` | Delete a profile |
| GET | `/profile/forgot-password?email=…` | Password recovery lookup (does not send an email yet — see Known limitations) |

### Backups — `/file-manager/backup`

Backups zip the folder `./drive/<user_id>` into `./backup/<user_id>/Backup-<DD-MM-YYYY>.zip`
and record the backup in the database.

| Method | Path | Description |
| --- | --- | --- |
| GET | `/backup/list` | List backups |
| GET | `/backup/?backup_id=…` | Get one backup |
| POST | `/backup/new-backup?user_id=…` | Create a backup (zips `./drive/<user_id>`) |
| POST | `/backup/restore-backup?backup_id=…` | Restore a backup (unzips into `./drive`) |
| DELETE | `/backup/?backup_id=…` | Delete a backup (removes the zip file and the record) |

### Starred — `/file-manager/starred`

| Method | Path | Description |
| --- | --- | --- |
| GET | `/starred/list` | List starred items |
| POST | `/starred/` | Star an item (JSON body: `item_id`, `user_id`) |
| DELETE | `/starred/` | Unstar an item (see Known limitations) |

### Recent — `/file-manager/recent`

| Method | Path | Description |
| --- | --- | --- |
| GET | `/recent/list` | List recently accessed items |
| POST | `/recent/` | Mark an item as recently accessed (JSON body: `item_id`, `user_id`) |
| DELETE | `/recent/` | Remove an item from recent (see Known limitations) |

### Trash — `/file-manager/trash`

| Method | Path | Description |
| --- | --- | --- |
| GET | `/trash/list` | List trashed items |
| POST | `/trash/` | Move an item to trash (JSON body: `item_id`) |
| POST | `/trash/restore` | Restore a trashed item (JSON body: `item_id`) |
| DELETE | `/trash/` | Permanently delete a trashed item (JSON body: `item_id`) |

## Known limitations

- **No auth middleware.** Login compares the supplied email and password
  against the `users` table in plain form; there is no token or session, and
  the remaining endpoints are open.
- **No migrations.** Tables must be created manually; the code never runs
  `AutoMigrate`.
- **Database connection is hardcoded** in `internal/database/database.go`
  (local PostgreSQL). Making it configurable via environment variables is a
  natural next step.
- **DELETE `/starred/` and DELETE `/recent/` are broken.** The handlers read
  an `item_id` path parameter (`c.Param("item_id")`), but the routes define
  no `:item_id` parameter, so the filter never matches.
- **`EmptyTrashHandler` and `GetProfileHandler` exist but are not routed.**
- **Forgot-password does not send an email** — the code has a `TODO` where
  the email would be sent.
- **No tests.**

## License

No license file is present in this repository.
