# PostgreSQL Migration & Setup Guide

This document describes the full migration from SQLite to PostgreSQL for the WeKnowXD project, including local development setup and production server setup.

---

## Overview

The project was originally using SQLite with a local `.db` file. It has been migrated to PostgreSQL to support a more robust, production-ready database. The key changes include:

- Replaced the `go-sqlite3` driver with `lib/pq` (PostgreSQL driver for Go)
- Updated all SQL queries to use PostgreSQL parameter syntax (`$1, $2` instead of `?`)
- Replaced SQLite's `fts5` full-text search with PostgreSQL's native `tsvector` + GIN index
- Created versioned migration files
- Added a separate `docker-compose.db.yml` for running PostgreSQL on the server

---

## Code Changes

### `internal/database/db.go`
- Removed `go-sqlite3` import and SQLite file path logic
- Added `lib/pq` import
- Changed `Init()` to accept a DSN string instead of a file path

### `internal/config/config.go`
- Replaced `DBPath()` with `DSN()` which reads the `DB_DSN` environment variable
- App will not start if `DB_DSN` is not set

### `cmd/server/main.go`
- Updated `database.Init()` call to use `config.DSN()`

### `internal/http/api.go`
- Updated all SQL queries to use PostgreSQL parameter syntax (`$1`, `$2`, `$3`)

### `internal/search/service.go`
- Updated SQL query to use PostgreSQL syntax
- Replaced SQLite's `substr()` with PostgreSQL's `LEFT()`

### `docker/Dockerfile`
- Removed `CGO_ENABLED=1` and `-tags fts5` (no longer needed without SQLite)
- Changed to `CGO_ENABLED=0` for a clean static binary

---

## Migration Files

Located in `migrations/`:

| File | Description |
|------|-------------|
| `000001_init_schema.up.sql` | Creates `users` and `pages` tables, GIN index, and FTS trigger |
| `000001_init_schema.down.sql` | Drops all tables, indexes, and functions |
| `000002_seed_admin.up.sql` | Inserts the default admin user |
| `000002_seed_admin.down.sql` | Removes the admin user |

### SQLite vs PostgreSQL differences

| SQLite (before) | PostgreSQL (after) |
|---|---|
| `INTEGER PRIMARY KEY AUTOINCREMENT` | `SERIAL PRIMARY KEY` |
| `fts5` virtual table | `tsvector` column + GIN index |
| 3 separate FTS triggers | 1 trigger function |
| `pages_fts MATCH ?` | `search_vector @@ plainto_tsquery(...)` |
| `substr()` | `LEFT()` |
| `?` parameters | `$1, $2, $3` parameters |
| Data in `.db` file | Data in Docker volume `pgdata` |
| `go-sqlite3` (CGO required) | `lib/pq` (pure Go) |

---

## Local Development Setup

### 1. Install PostgreSQL
Download and install PostgreSQL from [postgresql.org](https://www.postgresql.org/download/).

### 2. Create database and user
Open `psql` and run:

```sql
CREATE DATABASE weknows;
CREATE USER weknowadmin WITH PASSWORD 'your_password';
GRANT ALL PRIVILEGES ON DATABASE weknows TO weknowadmin;
\c weknows
GRANT ALL PRIVILEGES ON ALL TABLES IN SCHEMA public TO weknowadmin;
GRANT ALL PRIVILEGES ON ALL SEQUENCES IN SCHEMA public TO weknowadmin;
\q
```

### 3. Run migration files
Connect to psql and run:

```sql
\c weknows
\i 'YOUR/PATH/TO/PROJECT/migrations/000001_init_schema.up.sql'
\i 'YOUR/PATH/TO/PROJECT/migrations/000002_seed_admin.up.sql'
```

Replace `YOUR/PATH/TO/PROJECT` with the actual path to the project on your machine.

### 4. Add DB_DSN to .env
Add the following line to your `.env` file:

```
DB_DSN=postgres://weknowadmin:your_password@localhost:5432/weknows?sslmode=disable
```

---

## Production Server Setup

The server runs PostgreSQL in a separate Docker container defined in `docker-compose.db.yml`.

### 1. Create docker-compose.db.yml on the server
SSH into the server and create the file in `~/weknowxd/WeKnowDocker/`:

```yaml
services:
  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: weknowadmin
      POSTGRES_PASSWORD: ${DB_PASSWORD}
      POSTGRES_DB: weknows
    volumes:
      - pgdata:/var/lib/postgresql/data
    network_mode: host
    restart: unless-stopped
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U weknowadmin"]
      interval: 5s
      timeout: 5s
      retries: 5

volumes:
  pgdata:
```

### 2. Add environment variables to .env on the server
```
DB_PASSWORD=your_secure_password
DB_DSN=postgres://weknowadmin:your_secure_password@localhost:5432/weknows?sslmode=disable
```

### 3. Start the PostgreSQL container
```bash
docker compose -f docker-compose.db.yml up -d
```

### 4. Install psql client and run migrations
```bash
sudo apt install postgresql-client -y
psql -U weknowadmin -h localhost -d weknows
```

Then paste the contents of `migrations/000001_init_schema.up.sql` and `migrations/000002_seed_admin.up.sql`.

### 5. Import existing data from SQLite
```bash
# Export pages
sqlite3 whoknows.db -csv -header "SELECT title, url, language, last_updated, content FROM pages;" > pages_export.csv

# Export users (excluding admin who is already seeded)
sqlite3 whoknows.db -csv -header "SELECT username, email, password FROM users WHERE username != 'admin';" > users_export.csv

# Import to PostgreSQL
psql -U weknowadmin -h localhost -d weknows -c "\COPY pages(title, url, language, last_updated, content) FROM '/path/to/pages_export.csv' CSV HEADER ENCODING 'UTF8';"
psql -U weknowadmin -h localhost -d weknows -c "\COPY users(username, email, password) FROM '/path/to/users_export.csv' CSV HEADER ENCODING 'UTF8';"
```

### 6. Deploy new app version
Merge the `postgresql` branch into `main` — GitHub Actions will automatically build and deploy the new version which connects to PostgreSQL via `DB_DSN`.

---

## Remaining Steps

- [ ] PR on `postgresql` branch reviewed and merged to `main`
- [ ] GitHub Actions deploys new version to server
- [ ] Verify app connects to PostgreSQL on production
- [ ] Remove old SQLite volume mounts from `docker-compose.yml` on server (optional cleanup)
