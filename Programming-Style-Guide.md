# Backend Programming Style Guide
# TrendPulse — Project Style Guide

> **Project:** TrendPulse — social media trend analytics platform (monorepo).
> **Backend:** Nest.js 12 + TypeScript + TypeORM · **Frontend:** Vue 3 + TypeScript + Pinia + Vite.
> **Linter:** **Oxlint** (both apps) · **Formatter:** **Prettier** (both apps) · **Frontend also runs ESLint** for Vue-specific rules.
> **Purpose:** One style guide for the **whole project**. It describes the tools, configuration, scripts, and conventions for both `backend/` and `frontend/`, and it is explicit about where the two differ.

This document generalizes the previous *Backend Style Guide*. The backend rules still hold; here they sit next to their frontend counterparts so a developer touching either side knows exactly what to run and how to write code.

---

## 1. What tools do we use and why?

Both apps share the same philosophy but configure the tools for their own environment.

| Concern | Backend (`backend/`) | Frontend (`frontend/`) |
|---|---|---|
| **Linter** | Oxlint `--type-aware` with `oxlint-tsgolint` | Oxlint (plugins: `eslint`, `typescript`, `unicorn`, `oxc`, `vue`) **+ ESLint** for Vue/TS rules |
| **Formatter** | Prettier | Prettier |
| **Environment** | `node` | `browser` |
| **Test runner** | Vitest (+ `supertest` for e2e) | Vitest |

Why **Oxlint**: it is written in Rust, so it is much faster than plain ESLint, it has first-class TypeScript support, and in the backend `--type-aware` analyzes real types, not just syntax.

Why the frontend **also** runs ESLint: Vue Single-File Components (`.vue`) need Vue-aware linting (`eslint-plugin-vue`) that Oxlint complements but does not fully replace. The frontend therefore runs **Oxlint first, then ESLint** (see §3). `eslint-config-prettier` is included so ESLint never fights Prettier over formatting.

Why **Prettier**: a single, non-negotiable visual style (quotes, commas, line width) so diffs stay clean and nobody argues about formatting.

---

## 2. Configuration files

### 2.1 Backend linter — `backend/.oxlintrc.json`

```json
{
  "$schema": "./node_modules/oxlint/configuration_schema.json",
  "rules": {
    "typescript/no-explicit-any": "off",
    "typescript/no-floating-promises": "error"
  },
  "env": { "node": true }
}
```

| Rule | Value | Explanation |
|---|---|---|
| `typescript/no-explicit-any` | `off` | `any` is tolerated but must be avoided — prefer concrete types or `unknown`. |
| `typescript/no-floating-promises` | `error` | **Build-breaking.** Every promise must be `await`ed or handled. Main guard against async bugs. |
| `env.node` | `true` | Node globals (`process`, `__dirname`, `Buffer`) are known, not "undefined". |

### 2.2 Frontend linter — `frontend/.oxlintrc.json`

```json
{
  "$schema": "./node_modules/oxlint/configuration_schema.json",
  "plugins": ["eslint", "typescript", "unicorn", "oxc", "vue"],
  "env": { "browser": true },
  "categories": { "correctness": "error" }
}
```

| Setting | Value | Explanation |
|---|---|---|
| `plugins` | eslint, typescript, unicorn, oxc, **vue** | Enables Vue SFC linting plus general correctness rules. |
| `env.browser` | `true` | Browser globals (`window`, `document`, `localStorage`) are known. |
| `categories.correctness` | `error` | The whole "correctness" category is treated as errors — likely-bug patterns fail the lint. |

### 2.3 Frontend ESLint — `frontend/eslint.config.ts`

Flat config that composes: Vue essential rules + `vueTsConfigs.recommended` + the Oxlint config (so both agree) + `eslint-config-prettier` last (formatting is Prettier's job). It lints `**/*.{vue,ts,mts,tsx}` and ignores `dist/`, `dist-ssr/`, `coverage/`.

### 2.4 Formatter — Prettier (per app)

Backend — `backend/.prettierrc`:
```json
{ "singleQuote": true, "trailingComma": "all" }
```

Frontend — `frontend/.prettierrc.json`:
```json
{ "semi": true, "singleQuote": true, "printWidth": 100 }
```

| Option | Backend | Frontend | Meaning |
|---|---|---|---|
| `singleQuote` | `true` | `true` | Single quotes `'like this'`. |
| `trailingComma` | `"all"` | (default `"all"`) | Trailing comma after the last item → cleaner diffs. |
| `semi` | (default `true`) | `true` | Always end statements with `;`. |
| `printWidth` | 80 (default) | **100** | Max line length. **This is the one real difference**: backend wraps at 80, frontend at 100. |

> **Takeaway:** quotes and commas are identical across apps; only the max line width differs (80 backend / 100 frontend). Always format with the app's own config — do not copy settings between folders.

---

## 3. `package.json` scripts — when to use each

### Backend
| Command | What it does | When |
|---|---|---|
| `npm run lint` | `oxlint --type-aware src/ test/` | Before every commit/push. If it fails, do not push. |
| `npm run format` | `prettier --write "src/**/*.ts" "test/**/*.ts"` | After creating/editing any `.ts`. |
| `npm run build` | `nest build` (validates TS compiles) | Before `start:prod` or deploy. |
| `npm run test` | `vitest run` | Before pushing logic changes. |
| `npm run seed` | `nest start --entryFile seeders/seed` | Once, to populate/reset demo data. |

### Frontend
| Command | What it does | When |
|---|---|---|
| `npm run lint` | `run-s lint:oxlint lint:eslint` → Oxlint `--fix` **then** ESLint `--fix` | Before every commit/push. |
| `npm run format` | `prettier --write src/` | After editing any `.vue`/`.ts`. |
| `npm run type-check` | `vue-tsc --build` | To catch type errors across `.vue` + `.ts`. |
| `npm run build` | `run-p type-check "build-only"` → type-check **and** Vite build | Before deploy. Fails if types fail. |
| `npm run test` | `vitest run` | Before pushing. |
| `npm run dev` | `vite` dev server (HMR) | Local development. |

### Recommended workflow BEFORE pushing (run in the app you touched)
```bash
# Backend
npm run format && npm run lint && npm run test && npm run build

# Frontend
npm run format && npm run lint && npm run type-check && npm run test && npm run build
```
If any step fails, fix it before pushing. CI (`.github/workflows/ci.yml`) enforces this.

---

## 4. Implicit formatting rules (what Prettier enforces for us)

| Rule | Backend | Frontend |
|---|---|---|
| Max line length | 80 | 100 |
| Indentation | 2 spaces, no tabs | 2 spaces, no tabs |
| Semicolons | always `;` | always `;` |
| Quotes | single `'` | single `'` |
| Trailing commas | all | all |
| Arrow param parens | always `(x) => x` | always `(x) => x` |
| Spacing in braces | `{ a: 1 }` | `{ a: 1 }` |
| Final newline | yes | yes |

Do not hand-format against these; let `npm run format` do it.

---

## 5. File header convention

Both apps keep a short authorship + ordered-imports header. Keep external and internal imports in separate, labeled blocks and never mix them.

Backend (`.ts`):
```ts
// First Last, First Last            ← team members who modified it
// external imports
import { Injectable } from '@nestjs/common';
import * as bcrypt from 'bcrypt';
// internal imports
import { UsersService } from './users.service.js';
import { CreateUserDto } from './dto/create-user.dto.js';
```

Frontend (`.vue` / `.ts`):
```ts
// First Last                        ← author
// external imports
import { ref } from 'vue';
import { useRouter } from 'vue-router';
// internal imports
import { AuthService } from '@/services/AuthService';
import type { LoginDTO } from '@/dtos/LoginDTO';
```

Rules:
- **Never mix** external (npm) and internal (project) imports in the same block.
- **Always** include the author header.
- Backend imports internal files with the `.js` extension (ESM/NodeNext). Frontend imports with the **`@/`** path alias — never long `../../../` chains.

---

## 6. Naming conventions (and where the two apps differ)

Most naming is shared, but **file naming differs by app** and that difference is intentional — follow the convention of the folder you are in.

| Category | Rule | Backend example | Frontend example |
|---|---|---|---|
| **Classes** | `PascalCase` | `UsersService`, `CreateUserDto` | `TrendService`, `BaseService` |
| **Methods / vars** | `camelCase` | `findByEmail()` | `getTopByViews()` |
| **Constants (global)** | `UPPER_SNAKE_CASE` | `JWT_EXPIRES_IN` | `TOKEN_KEY`, `USER_KEY` |
| **Booleans** | prefix `is` / `has` / `can` | `isPasswordValid` | `isAuthenticated`, `isAdmin` |
| **Interfaces** | `PascalCase`, suffix `Interface` (frontend) | — | `UserInterface`, `TrendInterface` |
| **DTO types** | `PascalCase` | `CreateUserDto` | `CreateUserDTO`, `LoginDTO` |
| **Files — backend** | `kebab-case.role.ts` | `create-user.dto.ts`, `users.service.ts` | — |
| **Files — frontend** | `PascalCase` for classes/components/types; `camelCase` for plain utils | — | `TrendService.ts`, `UserInterface.ts`, `LoginView.vue`, `formatNumber.ts` |
| **Vue components** | `PascalCase.vue` | — | `BaseButton.vue`, `AppHeader.vue` |
| **Pinia stores** | `use*Store` factory | — | `useAuthStore` |
| **Backend endpoints** | `@Controller('plural')`, `kebab-case`, no `/` or `api` prefix | `@Controller('social-media')` | — |

> ⚠️ **Important consistency note:** backend files are `kebab-case` (`create-user.dto.ts`) while frontend files are mostly `PascalCase` (`CreateUserDTO.ts`). This is a deliberate per-app convention. Do **not** rename files to "unify" them across apps. On Windows, be especially careful with casing: an import like `@/utils/formatters/formatNumber` must match the real filename exactly, because the dev/build tooling is case-sensitive even when the filesystem is not.

---

## 7. Editor setup (VS Code)

Recommended for everyone on the team:

1. **Extensions:** Prettier, Oxlint, and **Vue - Official (Volar)** for the frontend (disable Vetur).
2. **Format on save** with Prettier as the default TS/Vue formatter, or `Shift + Alt + F` to format the current file.
3. **Fix auto-fixable lint issues:** `Ctrl + .` → "Fix all auto-fixable problems".
4. **Run lint from the terminal:** `npm run lint` in the relevant app (no output = all good).
5. Make sure the editor picks up the **per-app** Prettier config (open the subfolder, or rely on the nearest `.prettierrc*`), so backend files wrap at 80 and frontend at 100.

---

## 8. Quick reference

| I'm about to… | Backend | Frontend |
|---|---|---|
| Format my code | `npm run format` | `npm run format` |
| Lint my code | `npm run lint` | `npm run lint` (Oxlint → ESLint) |
| Check types | `npm run build` | `npm run type-check` |
| Build for prod | `npm run build` | `npm run build` |
| Max line width | 80 | 100 |
| File naming | `kebab-case.role.ts` | `PascalCase` (classes/components) |
| Lint environment | `node` | `browser` |
