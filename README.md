# Fact Feed API

A lightweight Node.js/Express backend for a daily-facts / trivia reading app (Android client). It pulls from **free, keyless public APIs**, reshapes the data into one clean schema, and caches it in memory to stay well under rate limits.

## Tech Stack

- **Node.js** + **Express.js** — server & routing
- **Axios** — outbound HTTP calls
- **CORS** — cross-origin access for the Android app / any client
- **In-memory TTL cache** (hand-rolled, no Redis needed) — avoids re-hitting external APIs on every request

## External Data Sources (no API key required)

| Source | Used for | Endpoint |
|---|---|---|
| [Open Trivia DB](https://opentdb.com/api_config.php) | `/feed` and `/categories` — categorized Q&A turned into fact cards | `opentdb.com/api.php`, `opentdb.com/api_category.php` |
| [Useless Facts API](https://uselessfacts.jsph.pl/) | `/random` — one-liner "did you know" facts for the daily widget | `uselessfacts.jsph.pl/api/v2/facts/random` |

Both are free and require no signup. If either changes/goes down, swap the URLs in `src/config/constants.js` and adjust the two functions in `src/services/externalApiService.js` — nothing else needs to change since the rest of the app only knows about the unified schema.

## Folder Structure

```
fact-feed-backend/
├── package.json
├── .env.example
├── .gitignore
├── README.md
└── src/
    ├── index.js                     # Server entry point (starts listening)
    ├── app.js                       # Express app: middleware, routes, error handler
    ├── config/
    │   └── constants.js             # Ports, external URLs, cache TTL, pagination defaults
    ├── routes/
    │   ├── index.js                 # Mounts all /api/v1/* routes
    │   ├── factsRoutes.js           # /facts/feed, /facts/random, /facts/categories
    │   └── healthRoutes.js          # /health
    ├── controllers/
    │   ├── factsController.js       # Parses req, calls factsService, shapes response
    │   └── healthController.js
    ├── services/
    │   ├── externalApiService.js    # ONLY file that talks to third-party APIs (axios)
    │   ├── factsService.js          # Business logic: cache + fetch + format orchestration
    │   └── cacheService.js          # In-memory TTL cache (Map-based)
    └── utils/
        ├── responseFormatter.js     # Raw API shapes -> unified Fact schema
        ├── asyncHandler.js          # try/catch-free async route wrapper
        └── logger.js                # Timestamped console logger
```

**Data flow:** `routes` → `controllers` (HTTP concerns only) → `services/factsService` (business logic) → `services/externalApiService` (raw fetch) + `services/cacheService` (TTL cache) → `utils/responseFormatter` (schema transform) → back up through controller as JSON.

## Setup & Run Locally

**Requirements:** Node.js 18+ and npm.

```bash
# 1. Move into the project folder
cd fact-feed-backend

# 2. Install dependencies
npm install

# 3. Copy the example env file (defaults work out of the box)
cp .env.example .env

# 4. Run in dev mode (auto-restarts on file changes)
npm run dev

# ...or run it plainly
npm start
```

The server starts on `http://localhost:5000` (configurable via `PORT` in `.env`).

Quick smoke test:
```bash
curl http://localhost:5000/api/v1/health
```

## Endpoints

### `GET /api/v1/health`
Liveness check.

### `GET /api/v1/facts/feed`
Paginated list of formatted facts, pulled from a cached pool of Open Trivia DB questions.

**Query params:**
| Param | Type | Default | Notes |
|---|---|---|---|
| `page` | number | `1` | 1-indexed |
| `limit` | number | `10` | capped at 50 |
| `category` | number | *(none)* | Open Trivia DB category id — get valid ids from `/facts/categories` |

Example: `GET /api/v1/facts/feed?page=1&limit=3&category=18`

### `GET /api/v1/facts/random`
One random fact for a daily-highlight widget (fresh on every call — not cached).

### `GET /api/v1/facts/categories`
List of available Open Trivia DB categories (id + name), cached for reuse as the `category` filter on `/feed`.

## Sample Responses

These match the exact JSON shape returned by the formatter (unified `Fact` schema).

### `GET /api/v1/facts/feed?page=1&limit=2`
```json
{
  "success": true,
  "data": [
    {
      "id": "0271b1fca593",
      "title": "What does the acronym \"RAM\" stand for?",
      "body": "**Answer:** Random Access Memory\n\n_Category: Science: Computers_",
      "category": "Science: Computers",
      "tags": ["science", "computers", "medium"],
      "difficulty": "medium",
      "source": "open-trivia-db",
      "createdAt": "2026-08-02T14:18:24.636Z"
    },
    {
      "id": "9f13a2cd7b41",
      "title": "In which country did the card game Uno originate?",
      "body": "**Answer:** United States\n\n_Category: Entertainment: Board Games_",
      "category": "Entertainment: Board Games",
      "tags": ["entertainment", "board games", "easy"],
      "difficulty": "easy",
      "source": "open-trivia-db",
      "createdAt": "2026-08-02T14:18:24.700Z"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 2,
    "totalItems": 50,
    "totalPages": 25,
    "hasNextPage": true
  }
}
```

### `GET /api/v1/facts/random`
```json
{
  "success": true,
  "data": {
    "id": "uf-96cf5ce889",
    "title": "A shrimp's heart is located in its head.",
    "body": "A shrimp's heart is located in its head.",
    "category": "General",
    "tags": ["general", "daily-fact"],
    "difficulty": null,
    "source": "useless-facts-api",
    "createdAt": "2026-08-02T14:18:24.640Z"
  }
}
```

### `GET /api/v1/facts/categories`
```json
{
  "success": true,
  "data": [
    { "id": 9, "name": "General Knowledge" },
    { "id": 17, "name": "Science & Nature" },
    { "id": 18, "name": "Science: Computers" },
    { "id": 22, "name": "Geography" },
    { "id": 23, "name": "History" }
  ]
}
```

### `GET /api/v1/health`
```json
{
  "success": true,
  "status": "ok",
  "uptimeSeconds": 42,
  "timestamp": "2026-08-02T14:18:13.612Z"
}
```

### Error shape (any endpoint)
```json
{
  "success": false,
  "error": "Internal Server Error",
  "message": "Request failed with status code 503"
}
```

## Design Notes

- **Caching strategy:** `/feed` fetches a batch of 50 questions per category (`POOL_SIZE` in `.env`) from Open Trivia DB and caches it for 6 hours (`CACHE_TTL_MS`). Pagination then slices through that cached pool in memory — so scrolling through pages 1–5 costs **zero** extra external API calls. This is what keeps you under Open Trivia DB's rate limit (1 request per 5 seconds per IP).
- **Why two APIs:** Open Trivia DB naturally has categories + difficulty, which fits a browsable `/feed`. The Useless Facts API gives single, punchy sentences that read better as a "fact of the day" widget than a Q&A pair would.
- **Markdown-ready body:** the `body` field uses simple Markdown (`**bold**`, `_italic_`) so your Android UI can render it with any Markdown view (e.g. Markwon) without extra transformation.
- **Swapping data sources later:** if you later add API-Ninjas or a paid provider, only `externalApiService.js` and the two formatter functions need to change — routes, controllers, and the response schema stay identical, so the Android app never needs to change its parsing code.
