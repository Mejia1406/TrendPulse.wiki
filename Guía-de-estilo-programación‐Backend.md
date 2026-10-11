# Back-end Programming Style Guide

> **Project:** TrendPulse Backend — Nest.js 12 + TypeScript + TypeORM  
> **Selected linter:** **Oxlint** (`oxlint` v1.58.0) with the `oxlint-tsgolint` plugin  
> **Selected formatter:** **Prettier** (`prettier` v3.4.2)

---

## 1. What tool do we use and why?

In the project, we chose **Oxlint** as the linter because:

- It is **faster** than traditional ESLint (it is written in Rust).
- It has official support for **TypeScript** rules and the `tsgolint` plugin.
- It integrates with **Vitest** (our test runner) and with `--type-aware`, so it analyzes **actual types** and not only syntax.

As the **formatter**, we use **Prettier** to standardize the visual code style (quotes, trailing commas, line breaks).

---

## 2. Project configuration files

### 2.1 `.oxlintrc.json` (active linter rules)

Location: [`.oxlintrc.json`](../backend/.oxlintrc.json)

```json
{
  "$schema": "./node_modules/oxlint/configuration_schema.json",
  "rules": {
    "typescript/no-explicit-any": "off",
    "typescript/no-floating-promises": "error"
  },
  "env": {
    "node": true
  }
}
```

Rule explanation:

| Rule | Value | Explanation |
|---|---|---|
| `typescript/no-explicit-any` | `off` | Allows the use of `any` temporarily. **IMPORTANT**: It is allowed, but it **must** be avoided whenever possible — course "dictatorship" rule: use concrete types or `unknown`. |
| `typescript/no-floating-promises` | `error` | **WARNING, THIS IS DETECTED AS AN ERROR.** There can never be a promise without `await` or `.catch()`. If you write an async function and do not wait for its result, the linter stops the build. This is the main safeguard against asynchronous bugs. |
| `env: { node: true }` | — | Tells the linter that the environment is Node.js, so variables such as `process`, `__dirname`, and `Buffer` are not considered "undefined". |

### 2.2 `.prettierrc` (visual code style)

Location: [`.prettierrc`](../backend/.prettierrc)

```json
{
  "singleQuote": true,
  "trailingComma": "all"
}
```

Explanation:

| Rule | Value | What it means |
|---|---|---|
| `singleQuote` | `true` | Use **single quotes** `'hello'`, never double quotes `"hello"`. |
| `trailingComma` | `"all"` | Add a **trailing comma** after the last property/member of objects, arrays, multiline imports, etc. This helps produce cleaner Git diffs. |

---

## 3. `package.json` scripts — when to use each one

Location: [`package.json`](../backend/package.json) scripts `#L10-L22`:

| Command | What it does | When to use it |
|---|---|---|
| `npm run lint` | Runs `oxlint --type-aware src/ test/` (linting WITH types, mainly over source code and tests) | **Before every commit** and **before pushing**. If `lint` does not pass, **the code must not be pushed**. |
| `npm run format` | Runs `prettier --write "src/**/*.ts" "test/**/*.ts"` — **rewrites** all `.ts` files using the correct style. | After creating/modifying any Backend `.ts` file. Or when the linter complains about visual style. |
| `npm run build` | Compiles Nest.js using `nest build`. It first validates that TypeScript compiles correctly. | Before running `start:prod` or deploying to GCP. |
| `npm run seed` | Runs the seeders (`nest start --entryFile seeders/seed`) — populates the database with demo data. | Only **once** after deleting `database.sqlite` or deploying a new environment. |

### Recommended workflow BEFORE pushing code:

```bash
npm run format    # 1. format
npm run lint      # 2. lint + types
npm run test      # 3. (optional) run tests
npm run build     # 4. compile — make sure TS has 0 errors
```

---

## 4. Implicit formatting rules (what Prettier does for us)

Even though they are not explicitly written in `.prettierrc`, Prettier with these base rules **enforces**:

| Rule | Value in TrendPulse |
|---|---|
| Maximum line length | 80 (default) |
| Indentation size | 2 spaces (NO tabs) |
| Semicolons | Always (`;`) |
| Parentheses in arrow functions with 1 parameter | Always `(x) => x` |
| Spacing inside braces | `{ a: 1 }`, not `{a:1}` |
| Final line break | Every `.ts` file ends with a final `\n` |

---

## 5. Standard "header" structure in each `.ts` file

**ALL** Backend source code files **must include** this comment structure (project standard, see [`users.controller.ts`](../backend/src/users/users.controller.ts#L1-L22)):

```ts
// First Name Last Name, First Name Last Name, First Name Last Name   ← team members who modified it
// external imports                                                   ← npm libraries (@nestjs/*, bcrypt, etc.)

import { ... } from '@nestjs/common';
import * as bcrypt from 'bcrypt';

// internal imports                                                   ← project files (./something.js)

import { UsersService } from './users.service.js';
import { CreateUserDto } from './dto/create-user.dto.js';
```

Course "dictatorship" rule:

- **Never mix** external and internal imports in the same section.
- **Always** include the team-member author header using the required name format.

---

## 6. Manually applied "linter-style" naming rules

(These are NOT automatically checked by Oxlint, but they are part of the course style guide):

| Category | Rule | Correct example | Incorrect example |
|---|---|---|---|
| **Files** | `kebab-case.lowercase.thing.ts` | `create-user.dto.ts` | `CreateUserDTO.ts` / `createUserDto.ts` |
| **Classes** | `PascalCase` | `UsersService`, `CreateUserDto` | `users_service`, `UserDTO` |
| **Methods / properties / variables** | `camelCase` | `getAll()`, `findByEmail()` | `Get_All()`, `FindById()` |
| **Constants** | `UPPER_SNAKE_CASE` (if global) | `const JWT_EXPIRES_IN = '24h'` | `const expiresIn = '24h'` |
| **Decorators** | Keep each decorator on its own line | `@Get()`, `@UseGuards(...)` | — |
| **Booleans** | Prefix with `is` / `has` / `can` | `const isAuthenticated = ...` | `const auth = ...` |
| **Endpoints @Controller('XXX')** | Plural `snake_case` without `/` or `api` prefix | `@Controller('social-media')` | `@Controller('/SocialMedia/')` / `@Controller('api/social-media')` |

---

## 7. Useful VSCode shortcuts

1. **Format the current file with Prettier** → `Shift + Alt + F` (make sure Prettier is set as the default formatter for TypeScript).
2. **Fix all auto-fixable lint problems** → `Ctrl + .` and select "Fix all auto-fixable problems".
3. **Run lint from the terminal and see which files fail** → `npm run lint` (if nothing is displayed, everything is OK).