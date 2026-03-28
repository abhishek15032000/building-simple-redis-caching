# API Caching with Redis + PostgreSQL + Go

A simple REST API built with Go (Echo framework) that demonstrates **Redis caching** on top of a PostgreSQL database using GORM.

## Tech Stack

| Layer       | Technology                  |
|-------------|-----------------------------|
| Language    | Go                          |
| Web Framework | Echo v4                   |
| Database    | PostgreSQL (via GORM)       |
| Cache       | Redis (`go-redis/v9`)       |
| Config      | `godotenv` (`.env` file)   |
| Container   | Docker (Redis only)         |

---

## Current Architecture

```
Client (Postman / Browser)
        │
        ▼
  Echo HTTP Server (:8080)
        │
        ├── GET /allUsers
        │       │
        │       ├─ Check Redis key "all_users"
        │       │       ├─ Cache HIT  → Unmarshal + return JSON
        │       │       └─ Cache MISS → Query Postgres → Cache result (10 min TTL) → return JSON
        │
        └── POST /user
                │
                ├─ Bind request body to User struct
                ├─ db.Create() → Postgres (auto-increments ID via sequence)
                └─ Invalidate + refresh "all_users" cache key in Redis
```

### Caching Strategy

- **Cache-aside (lazy loading)**: Data is only written to Redis when first requested (`GET /allUsers`).
- **Write-through on create**: When a new user is created, the `all_users` cache key is immediately refreshed with latest data from Postgres.
- **TTL**: Cache expires after `10 minutes` — ensures eventual consistency even if cache invalidation is missed.

---

## Running Locally

### Prerequisites

- Go 1.21+
- PostgreSQL running locally
- Docker (for Redis)

### 1. Start Redis

```bash
docker-compose up -d
```

### 2. Configure environment

Create a `.env` file (see `.env.example`):

```env
POSTGRES_DSN=host=localhost user=postgres password=yourpassword dbname=yourdb port=5432 sslmode=disable
REDIS_ADDR=localhost:6379
REDIS_PASSWORD=
REDIS_DB=0
PORT=8080
```

### 3. Run the server

```bash
go run .
```

---

## API Endpoints

### `GET /allUsers`

Returns all users. Served from Redis cache if available; falls back to Postgres on cache miss.

**Response:**
```json
[
  { "name": "Abhishek", "email": "abhishek@example.com" },
  ...
]
```

### `POST /user`

Creates a new user and refreshes the Redis cache.

**Request Body:**
```json
{
  "name": "Abhishek",
  "email": "abhishek@example.com"
}
```

**Response:**
```json
{ "message": "Succesfull" }
```

---

## ⚠️ Important: Manual ID Inserts & Postgres Sequences

If you manually insert rows with explicit IDs (e.g., in a seed script), the Postgres sequence (`users_id_seq`) does **not** advance automatically. This causes `duplicate key` errors when the API tries to auto-generate the next ID.

**Fix:** After any manual INSERT with explicit IDs, run:

```sql
SELECT setval('users_id_seq', (SELECT MAX(id) FROM users));
```

**Better approach for seeding:** Let Postgres assign IDs naturally:

```sql
INSERT INTO users (name, email)
SELECT 'User' || i, 'user' || i || '@example.com'
FROM generate_series(1, 35000) AS s(i);
```

---

## Potential Improvements

### 1. Per-User Cache Key
Currently only `all_users` is cached. A `GET /user/:id` endpoint could cache individual users under `user:<id>` to avoid hitting Postgres for single-record lookups.

### 2. Proper Cache Invalidation
Instead of refreshing the entire `all_users` list on every create, use **cache invalidation** (delete the key and let the next GET repopulate it). This is cheaper for large datasets.

```go
rdb.Del(ctx, "all_users")  // instead of re-fetching + re-caching
```

### 3. Pagination
`GET /allUsers` fetches **all** rows — this will be very slow with large tables. Add `LIMIT` + `OFFSET` (or cursor-based pagination) and cache per-page results.

### 4. Actual Rate Limiting
The project is named "api-rate-limiting" but doesn't implement rate limiting yet. Redis is the ideal tool for this using a **sliding window** or **token bucket** algorithm:
```
Key: rate:<ip>  →  INCR + EXPIRE per time window
```

### 5. Structured Error Handling
Replace generic `echo.Map{"error": ...}` with a proper error response type and HTTP-status-aware middleware.

### 6. Graceful Shutdown
Add OS signal handling to cleanly close Postgres and Redis connections on `CTRL+C`:
```go
quit := make(chan os.Signal, 1)
signal.Notify(quit, os.Interrupt)
<-quit
// close db, rdb
```

### 7. Dockerize the Full Stack
Add Postgres to `docker-compose.yml` so the entire stack (Go app + Postgres + Redis) can be started with one command.

### 8. Unit & Integration Tests
Add tests for handler functions using Echo's test utilities (`httptest.NewRecorder`) and a mock Redis/DB layer.
