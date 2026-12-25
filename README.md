# T-05 Campus Market — Second-Hand Item Trading Platform

End-to-end implementation of the T-05 SRS: an Express REST API backed by SQLite and a React 18 single-page application. No mocks, fake loaders, external image URLs, or placeholder endpoints are used.

## Stack

| Layer | Technology |
|---|---|
| API | Express 4, Zod validation, JWT (24h), bcryptjs (cost ≥ 10), Multer, Helmet, CORS, rate limiting |
| Database | SQLite, 8-table 3NF schema, foreign keys ON, WAL journal mode |
| Frontend | React 18, Vite 6, Ant Design 5, React Router 6, Axios, Recharts |
| Docs/tests | Swagger UI, Postman collection, Vitest + Supertest, Markdown reports |
| Images | Locally generated SVG seed images + local uploads only (offline-safe) |

Node.js **>= 22.5.0** is required. `better-sqlite3` remains the preferred SQLite engine; because its native binary cannot be built on every Windows host without Visual Studio Build Tools, it is declared as an optional dependency and the app falls back to Node's built-in `node:sqlite` adapter with the same PRAGMA/transaction behavior.

## Quick start (cross-platform)

```bash
# 1. Install both packages
npm run setup

# 2. Create schema + deterministic seed data
npm run db:reset

# 3. Start API (terminal 1)
npm run dev:backend

# 4. Start SPA (terminal 2)
npm run dev:frontend
```

- API: <http://localhost:5000>
- Swagger UI: <http://localhost:5000/api-docs>
- SPA: <http://localhost:5173>

The Vite dev server proxies `/api`, `/uploads`, and `/seed-images` to port 5000, so no CORS tricks or remote assets are needed.

### Production-style local run

```bash
npm run build:frontend
npm run preview:frontend
npm run start:backend
```

## Root scripts

| Script | Action |
|---|---|
| `npm run setup` | Install backend and frontend dependencies |
| `npm run db:init` | Apply `database/schema.sql` |
| `npm run db:seed` | Idempotently seed users, categories, items, images, favorites, orders, messages, reviews |
| `npm run db:reset` | Recreate DB from scratch and seed |
| `npm run dev:backend` | API with `node --watch` |
| `npm run dev:frontend` | Vite dev server |
| `npm run start:backend` | API without watcher |
| `npm run test:backend` | Vitest + Supertest suite |
| `npm run build:frontend` | Production SPA build |
| `npm run preview:frontend` | Serve `frontend/dist` |
| `npm test` | Backend tests + frontend build |

All scripts use `npm --prefix <package>` and work on Windows, macOS, and Linux.

## Seed accounts

| Role | Email | Password |
|---|---|---|
| Admin | `admin@campusmarket.local` | `Admin123!` |
| Seller | `alice@campusmarket.local` | `Alice123!` |
| Buyer | `bob@campusmarket.local` | `Bob123!` |

The sign-in page has click-to-fill buttons for these accounts. Change `JWT_SECRET` in `backend/.env` before deploying anywhere non-local.

## What is implemented

- **32 REST operations** covering auth, profiles, received reviews, categories, items, item images, favorites, orders, messages, reviews, and admin moderation/statistics. See [docs/api-contract.md](docs/api-contract.md).
- **Security:** bcrypt password hashes, 24h JWT, RBAC (`user` / `admin`), ownership checks, and a database status lookup on **every** protected request so suspended users are rejected immediately.
- **3NF schema:** 8 tables in [database/schema.sql](database/schema.sql). `item_condition` stores condition; `orders.seller_id` and `reviews.reviewee_id` are deliberately absent because those values are derived through `items` and `orders`.
- **Images:** max 5 per item, 5 MB per file, JPEG/PNG/WebP with MIME+extension consistency checks, UUID filenames, safe path resolution, and cleanup on failed/removed uploads. Seed images are generated locally by `backend/src/db/seed.js`.
- **Order workflow:** accepting an offer reserves the item and rejects competing pending offers in one transaction; completing marks the item sold; reviews require a completed order and one review per reviewer per order.
- **Frontend pages:** Catalog, Item Detail, Auth, Item Form (create/edit), My Items & Favorites, Orders, Messages, Profile, Admin Dashboard, plus a 404 page. Every data view has loading, empty, and error states. Layout is bounded to 1360px with no horizontal overflow at 1280px.
- **Docs:** [SRS](docs/SRS.md), [ER diagram](docs/er-diagram-t05.png), [use-case diagram](docs/use-case-diagram-t05.png), [API contract](docs/api-contract.md), [Postman collection](docs/postman_collection.json), and [test report](docs/test-report.md).

## Error format

All failures use one shape:

```json
{
  "code": "ERROR_CODE",
  "message": "Human-readable explanation",
  "details": null
}
```

`details` may also be a validation-issue array or an object such as `{ "multerCode": "LIMIT_FILE_SIZE" }`.

## Verification at handoff

| Check | Result |
|---|---|
| `cd backend && npm test` | 14/14 passed |
| `/api-docs.json` | 32 operations |
| Live API smoke | 19/19 checks passed |
| Frontend dev smoke | 5/5 checks passed |
| `cd frontend && npm run build` | Passed |
| Latency (localhost, 19 samples) | min 18 ms, avg 34.2 ms, max 121 ms |
| Open functional bugs | 0 |

See [docs/test-report.md](docs/test-report.md) for the full TC-01–TC-20 matrix and the honest bug/issue log.

## Repository layout

```text
database/            schema.sql, executable reference seed.sql
backend/
  src/config         environment parsing and validation
  src/db             connection, migration, idempotent seed, SQLite adapter
  src/middleware     auth, RBAC, validation, uploads, errors
  src/routes         10 route modules mounted under /api
  src/controllers    thin request handlers
  src/services       business rules and transactions
  src/validators     Zod schemas
  src/docs           OpenAPI 3.0 document
  public/seed-images locally generated SVG assets
  tests              Vitest + Supertest integration suite
frontend/
  src/api            typed Axios API clients
  src/auth           context and route guards
  src/components     layout, cards, gallery, state views
  src/pages          9 functional pages + 404
docs/                SRS, diagrams, API contract, Postman, test report
```

## Notes

- `backend/.env` and `frontend/.env` are gitignored local configuration; safe `.env.example` files are provided.
- `backend/data/*.db*` and uploaded files are gitignored; regenerate them with `npm run db:reset`.
- No Git commits or pushes were made — staging and commit ownership are left to the team.
- `npm audit` reports dependency advisories in dev/test tooling, Zod, and the required React Router v6 line; they are documented in the test report and did not produce functional failures during verification.
