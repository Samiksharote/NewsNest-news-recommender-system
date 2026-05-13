# NewsNest

A live news recommendation system with 7 categories, real email/password auth, and personalized "You May Like" recommendations powered by TF-IDF + cosine similarity.

## Run & Operate

- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)

Required env vars:
- `NEWS_API_KEY` — NewsAPI.org key (configured as Replit Secret)
- `SESSION_SECRET` — JWT signing secret (configured as Replit Secret)

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **API framework**: Express 5
- **Database**: PostgreSQL + Drizzle ORM (`lib/db`)
- **Frontend**: React + Vite + Tailwind CSS (`artifacts/news-recommender`)
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec at `lib/api-spec/openapi.yaml`)
- **Auth**: JWT (via `jsonwebtoken` + `bcryptjs`), Bearer token stored in localStorage
- **Routing**: Wouter (frontend)

## Where things live

- `lib/api-spec/openapi.yaml` — source of truth for API contract
- `lib/db/src/schema/` — Drizzle schema (users, userArticles tables)
- `artifacts/api-server/src/routes/` — auth.ts, user.ts, news.ts, health.ts
- `artifacts/api-server/src/lib/` — newsapi.ts, tfidf.ts, auth.ts (JWT helpers)
- `artifacts/news-recommender/src/` — React frontend

## Architecture decisions

- **Contract-first API**: OpenAPI spec → Orval codegen → typed React Query hooks + Zod schemas
- **Auth is JWT Bearer**: Token stored in localStorage, sent as `Authorization: Bearer <token>`; `requireAuth` middleware validates in Express
- **Preferences stored in DB**: Like/save/dislike linked to userId in `user_articles` table; frontend optimistically updates then syncs
- **Live news only**: Every request to NewsAPI.org is fresh (no caching), `Cache-Control: no-store` on all `/news` routes
- **TF-IDF personalization**: "For You" section builds keyword profile from user's liked/saved article titles, then fetches + re-ranks live news via cosine similarity

## Product

- 7 news categories: Technology, Sports, Politics, Business, Entertainment, Health, Science
- Full-text search across live news with cosine similarity ranking
- Proper email + password signup/login (bcrypt hashed, JWT sessions)
- Like 👍 / Save 🔖 / Dislike 👎 stored per user in PostgreSQL
- "You May Like" personalized section — appears after user likes/saves articles
- Trending page with cross-topic ranking

## User preferences

- Do not add Flask or Python — this is an Express/React/TypeScript stack
- Keep live news fetching with no caching

## Gotchas

- Express 5: async handlers annotated `Promise<void>`, early returns use `res.status().json(); return;`
- Wildcard routes: `/{*splat}` not `/*`
- Never `console.log` in server code — use `req.log` or `logger`
- Frontend uses `wouter` not react-router-dom

## Pointers

- DB skill: `.local/skills/pnpm-workspace/references/db.md`
- Server skill: `.local/skills/pnpm-workspace/references/server.md`
- OpenAPI skill: `.local/skills/pnpm-workspace/references/openapi.md`
