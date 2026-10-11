# Project Programming Rules

> **Project:** TrendPulse — a social media trend analytics platform.
> **Stack:** Vue 3 + TypeScript + Pinia (frontend) · Nest.js 12 + TypeScript + TypeORM + SQLite (backend).
> **Purpose:** Establish the rules that EVERY developer must follow across the **whole** project — not just the backend. These extend the existing *Back-end Programming Rules* with the parts that were missing: the overall architecture, the frontend, the contract between the two sides, and the shared conventions that keep both repos consistent.

The dedicated backend document still applies in full. This document is the layer above it: it describes how the two halves fit together and adds the frontend and cross-cutting rules.

---

## 0. How to read this document

TrendPulse is a **monorepo with two independent applications**:

```
TrendPulse/
├── backend/     # Nest.js REST API  (http://localhost:3000/api)
├── frontend/    # Vue 3 SPA         (http://localhost:5173)
└── .github/     # CI workflows
```

- The **backend** owns the data, the business logic, authentication, and persistence.
- The **frontend** is a pure consumer of the backend's REST API. It holds **no** source of truth of its own beyond the current session (the JWT).
- The two communicate **only** over HTTP/JSON through the `/api` prefix. There is no shared code, no shared database access, and no direct coupling.

Rule of thumb: **if a piece of logic decides, validates, or stores, it lives in the backend. If it displays, navigates, or captures input, it lives in the frontend.**

---

## 1. Architecture rules (whole project)

| # | Rule | Explanation |
|---|---|---|
| 1.1 | **The backend is the single source of truth** | All domain data (users, trends, social media, publication stats) is owned by the API. The frontend never invents, caches as truth, or persists domain data on its own. |
| 1.2 | **The frontend talks to the backend only through the service layer** | Views and components NEVER call `axios`/`fetch` directly. Every network call goes through a `*Service` class that extends `BaseService`. |
| 1.3 | **The contract is the REST API** | The shape of every request/response is defined by the backend DTOs and entities. The frontend mirrors them with its own `interfaces/` and `dtos/`. When the backend contract changes, the frontend types must change in the same PR. |
| 1.4 | **No business logic in the frontend** | Calculations such as "top trends by views" or "stats by social media" are computed by the backend and exposed as endpoints (`/trends/top-by-views`, `/trends/stats-by-social-media`). The frontend only renders the result. |
| 1.5 | **Each app is independently runnable and deployable** | `backend/` and `frontend/` each have their own `package.json`, scripts, lint config, and `.env`. Never create a dependency from one folder into the other's source. |
| 1.6 | **Configuration lives in environment variables, per app** | `backend/.env` and `frontend/.env` are separate. Secrets and environment-specific values are never hardcoded and never committed (see §6). |

---

## 2. Frontend structure and modularity rules

| # | Rule | Explanation |
|---|---|---|
| 2.1 | **Layered folders with one responsibility each** | `views/` (pages) · `components/` (reusable UI) · `services/` (HTTP + logic access) · `stores/` (Pinia state) · `interfaces/` (domain types) · `dtos/` (payload/response types) · `router/` (routes + guards) · `utils/` (pure helpers). Code goes in the folder that matches its role — nothing else. |
| 2.2 | **Components are grouped by purpose** | `components/common/` (generic: `BaseButton`, `BaseCard`, `BaseTable`), `components/layout/` (`AppHeader`), `components/features/` (domain-specific), `components/charts/` (visualizations). Do not drop a feature component into `common/`. |
| 2.3 | **One Single-File Component per `.vue` file, `<script setup lang="ts">`** | Always use the Composition API with `<script setup>` and TypeScript. No Options API, no plain JS. |
| 2.4 | **`main.ts` is only the entry point** | It creates the app, registers plugins (Pinia, Router, ApexCharts), and mounts. **Plugin order matters:** Pinia MUST be registered before the Router so stores are available inside navigation guards. No business logic in `main.ts`. |
| 2.5 | **Fixed suffixes by role** | Services end in `*Service`, Pinia stores are `use*Store`, interfaces end in `*Interface`, DTOs end in `*DTO`, views end in `*View`. Keep the naming predictable. |
| 2.6 | **Path alias `@/` for all internal imports** | Import with `@/services/...`, never with long relative chains like `../../../`. |
| 2.7 | **Imports are ordered: external first, then internal** | Keep the `// external imports` / `// internal imports` comment blocks already used across the codebase. |

---

## 3. Frontend service-layer rules (the bridge to the backend)

| # | Rule | Explanation |
|---|---|---|
| 3.1 | **All HTTP goes through `BaseService`** | `BaseService` is the only place that knows about `axios` and the API base URL. Every concrete service (`AuthService`, `UserService`, `TrendService`, `SocialMediaService`, `PublicationStatsService`) extends it and uses `httpGet/httpPost/httpPatch/httpDelete`. |
| 3.2 | **The API base URL comes from `import.meta.env.VITE_API_BASE_URL`** | Never hardcode `http://localhost:3000`. The `/api` prefix is appended once, inside `BaseService`. |
| 3.3 | **The JWT is attached automatically** | `BaseService` reads the token from `AuthStore` and sets the `Authorization: Bearer <token>` header. Individual services never handle the token manually. |
| 3.4 | **Service methods are `async` and return typed Promises** | e.g. `getAll(): Promise<TrendInterface[]>`. Always `await`. Never return `any`. |
| 3.5 | **Services map 1:1 to backend resources** | `UserService` → `/users`, `TrendService` → `/trends`, etc. Do not mix resources inside one service. |
| 3.6 | **Request/response shapes use `dtos/` and `interfaces/`** | Payloads sent to the API are `*DTO` (e.g. `CreateUserDTO`, `LoginDTO`); entities received back are `*Interface` (e.g. `UserInterface`). These mirror the backend's DTOs and entities. |

---

## 4. Frontend state, routing, and persistence rules

| # | Rule | Explanation |
|---|---|---|
| 4.1 | **Pinia holds session state only; data comes from the backend on demand** | The only persisted client state is authentication (`AuthStore`). Lists of users/trends/etc. are fetched from the API in each view's `onMounted`, not stored globally and not read from `localStorage`. |
| 4.2 | **No global `localStorage` dump of the whole store tree** | Do not reintroduce a "persist everything to `localStorage`" layer. The auth token is persisted deliberately by `AuthStore` under its own keys; nothing else. |
| 4.3 | **Navigation and access control live ONLY in router guards** | `router/accessControl.ts` (`beforeEach`) enforces auth and roles using route `meta` fields (`requiresAuth`, `requiresAdmin`, `guestOnly`). Views and components must NOT contain redirect/`if-logged-in` logic. |
| 4.4 | **Every route declares its access rules via `meta`** | A new page must set the correct `meta` flags. The default for an authenticated area is `requiresAuth: true`; admin pages add `requiresAdmin: true`. |
| 4.5 | **Never link to a route that does not exist** | Every `RouterLink`/`router.push` target must match a declared route name or path, otherwise the router throws a navigation error. |
| 4.6 | **Role checks in the UI are for display only, never for security** | Hiding an admin button in `AppHeader` is UX. The real enforcement is the backend's guards (`JwtAuthGuard`, `RolesGuard`). Never trust the frontend for authorization. |

---

## 5. Shared coding-style rules (both apps)

| # | Rule | Explanation |
|---|---|---|
| 5.1 | **TypeScript everywhere, `strict` on** | No plain `.js` source files. Prefer concrete types or `unknown`; `any` only for untyped third-party code. |
| 5.2 | **Lint + format are enforced per app** | Backend: `npm run lint` (Oxlint) + Prettier. Frontend: `npm run lint` (Oxlint + ESLint) + `npm run format` (Prettier). Code must be clean before pushing. |
| 5.3 | **Async code always uses `async/await`, no floating promises** | Oxlint's `no-floating-promises` applies. Every promise is awaited or explicitly handled. |
| 5.4 | **Descriptive, single-purpose names** | A function/method name states what it does and what it returns (`findByEmail`, `getTopByViews`), not `handle()` or `doStuff()`. |
| 5.5 | **No secrets, tokens, or passwords in logs** | Neither app prints sensitive values with `console.log`. Remove debug logs before pushing. |
| 5.6 | **English for code identifiers** | Variables, functions, files, table names, and routes are in English for consistency (user-facing copy may be in Spanish). |

---

## 6. Shared security rules (end to end)

| # | Rule | Explanation |
|---|---|---|
| 6.1 | **Authentication is JWT, issued by the backend** | The frontend logs in via `POST /api/auth/login`, receives a token, and stores it in `AuthStore`. The token is sent on every subsequent request in the `Authorization` header. |
| 6.2 | **Secrets live in `.env`, never in source, never in git** | `JWT_SECRET`, CORS origins, ports, and the API URL are environment variables. `.env` files are git-ignored. Provide a committed `.env.example` as the template. |
| 6.3 | **The backend reads config through `ConfigModule`/`ConfigService`** | Values that must exist at startup (e.g. `JWT_SECRET`) are injected via `ConfigService` so they are available after the `.env` is loaded — not read with bare `process.env` at module-import time. |
| 6.4 | **CORS is an explicit allowlist** | `main.ts` enables CORS only for known origins (e.g. `http://localhost:5173`), driven by `CORS_ORIGIN`. Never use `origin: '*'` in production. The frontend's dev origin must be in that list. |
| 6.5 | **Authorization is enforced on the backend only** | Protected routes use `@UseGuards(JwtAuthGuard)`; admin routes add `@Roles('admin')` + `RolesGuard`. Frontend role checks are cosmetic (see §4.6). |
| 6.6 | **Passwords are hashed server-side and never leave the backend** | bcrypt hashing happens only in `UsersService`. The API never returns the password field; the frontend never receives or handles plaintext passwords beyond the login input. |

---

## 7. Frontend–backend contract rules

| # | Rule | Explanation |
|---|---|---|
| 7.1 | **A contract change is a two-sided change** | If an endpoint's path, payload, or response shape changes in the backend, update the matching frontend `Service`, `DTO`, and `Interface` in the same change set. |
| 7.2 | **Field names and types match on both sides** | A `UserInterface` in the frontend must reflect the `User` entity exposed by the API (minus server-only fields like `password`). IDs are numbers on both sides. |
| 7.3 | **The frontend assumes the global `api` prefix** | All endpoints are under `/api`. `BaseService` adds it once; the backend sets it once via `setGlobalPrefix('api')`. Do not duplicate or omit it. |
| 7.4 | **New public (unauthenticated) endpoints need explicit approval** | The default for any new route is JWT-protected. Exposing something publicly (like login) is a deliberate decision, documented in the PR. |

---

## 8. Local development & environment setup

Both apps must be running at the same time, in two terminals.

### Backend
```bash
cd backend
npm install
npm run seed        # loads demo data (run once, or to reset)
npm run start:dev   # API on http://localhost:3000
```
Required `backend/.env`:
```
JWT_SECRET=<a long random secret>
PORT=3000
CORS_ORIGIN=http://localhost:5173
SQLITE_PATH=database.sqlite
```

### Frontend
```bash
cd frontend
npm install
npm run dev         # SPA on http://localhost:5173
```
Required `frontend/.env`:
```
VITE_API_BASE_URL=http://localhost:3000
```

### Rules for setup
| # | Rule | Explanation |
|---|---|---|
| 8.1 | **Start the backend before the frontend** | The SPA needs the API up to log in and load data. If the backend is down, login fails. |
| 8.2 | **Each developer creates their own `.env` from `.env.example`** | `.env` files are git-ignored, so cloning the repo does not give you one. Copy the example and fill in the values before first run. |
| 8.3 | **Keep the frontend dev origin in `CORS_ORIGIN`** | If Vite starts on a different port (e.g. 5174 because 5173 is taken), either free the original port or add the new origin to `CORS_ORIGIN` and restart the backend. |
| 8.4 | **Native modules depend on your Node version** | `better-sqlite3` is a native module. If you change Node versions, run `npm rebuild better-sqlite3` (or reinstall) in `backend/`. Prefer a shared Node version across the team. |
| 8.5 | **Seeders are development-only** | `npm run seed` wipes and repopulates demo data. Never run seeders against a production database. |

---

## 9. Testing & CI rules (whole project)

| # | Rule | Explanation |
|---|---|---|
| 9.1 | **Backend: unit tests per service, e2e tests per controller** | `*.spec.ts` with `@nestjs/testing` + Vitest for services; `supertest` + `vitest.config.e2e.ts` for endpoints (200 with valid auth, 401 without token, 403 for wrong role). |
| 9.2 | **Frontend: tests must match the current architecture** | Frontend service tests target the HTTP-based services (mock the network layer). Tests must not import stores, seeders, or shapes that no longer exist. A test that references deleted modules is a broken test and must be fixed or removed, not left in. |
| 9.3 | **Never test against the real development database** | Use an in-memory or `-test`-suffixed SQLite database for backend tests. |
| 9.4 | **Before pushing: lint + test + build must pass, per app** | Run `npm run lint`, `npm run test`, and `npm run build` in whichever app you touched. If any fails, do not push. CI (`.github/workflows/ci.yml`) enforces this. |
| 9.5 | **A green build is required before deploy** | Backend deploys the compiled output (`npm run start:prod`), not `start:dev`. Frontend deploys the `npm run build` bundle, not the dev server. |

---

## 10. Quick checklist before opening a PR

- [ ] Logic that decides/validates/stores is in the **backend**; UI/navigation/input is in the **frontend**.
- [ ] No direct `axios`/`fetch` in views — everything goes through a `*Service`.
- [ ] New/changed endpoints updated on **both** sides (Service + DTO + Interface).
- [ ] Access control is in router guards (frontend) and real enforcement is in backend guards.
- [ ] No secrets committed; `.env.example` updated if a new variable was added.
- [ ] `npm run lint`, `npm run test`, and `npm run build` pass in every app you touched.
- [ ] No leftover `console.log` of debug data or sensitive values.
- [ ] New public (unauthenticated) routes are justified in the PR description.
