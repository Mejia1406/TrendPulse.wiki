<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>Programming Style Guide (Back-end)</span></h1><blockquote><p><strong><span>Project:</span></strong><span> TrendPulse Backend — Nest.js 12 + TypeScript + TypeORM</span><br><strong><span>Selected Linter:</span></strong><span> </span><strong><span>Oxlint</span></strong><span> (</span><code><span>oxlint</span></code><span> v1.58.0) with the </span><code><span>oxlint-tsgolint</span></code><span> plugin</span><br><strong><span>Selected Formatter:</span></strong><span> </span><strong><span>Prettier</span></strong><span> (</span><code><span>prettier</span></code><span> v3.4.2)</span></p></blockquote><div><hr></div><h2><span>1. Which Tool Do We Use and Why?</span></h2><p><span>In this project, we have chosen </span><strong><span>Oxlint</span></strong><span> as our linter because:</span></p><ul><li><p><span>It is </span><strong><span>faster</span></strong><span> than traditional ESLint (it is written in Rust).</span></p></li><li><p><span>It provides official support for </span><strong><span>TypeScript</span></strong><span> rules and the </span><code><span>tsgolint</span></code><span> plugin.</span></p></li><li><p><span>It integrates with </span><strong><span>Vitest</span></strong><span> (our test runner) and supports </span><code><span>--type-aware</span></code><span>, allowing it to analyze </span><strong><span>actual types</span></strong><span>, not just syntax.</span></p></li></ul><p><span>As our </span><strong><span>formatter</span></strong><span>, we use </span><strong><span>Prettier</span></strong><span> to maintain a consistent visual coding style (quotation marks, trailing commas, and line breaks).</span></p><div><hr></div><h2><span>2. Project Configuration Files</span></h2><h3><span>2.1 </span><code><span>.oxlintrc.json</span></code><span> (Active Linter Rules)</span></h3><p><span>Location: </span><code><a href="https://chatgpt.com/g/g-p-6a7248a0f1ac8191a6d6c75beb710564-sara/backend/.oxlintrc.json"><span>.oxlintrc.json</span></a></code></p><pre><code><span>{
  "$schema": "./node_modules/oxlint/configuration_schema.json",
  "rules": {
    "typescript/no-explicit-any": "off",
    "typescript/no-floating-promises": "error"
  },
  "env": {
    "node": true
  }
}</span></code></pre><p><strong><span>Rule explanations:</span></strong></p>
Rule | Value | Explanation
-- | -- | --
typescript/no-explicit-any | off | Temporarily allows the use of any. IMPORTANT: Although it is allowed, it must be avoided whenever possible. According to the course's strict coding rules, concrete types or unknown should be used instead.
typescript/no-floating-promises | error | WARNING: THIS IS REPORTED AS AN ERROR. A promise must never be left without await or .catch(). If an asynchronous function is called without handling its result, the linter reports an error. This is one of the main safeguards against asynchronous bugs.
env: { node: true } | — | Tells the linter that the environment is Node.js, so variables such as process, __dirname, and Buffer are not considered undefined.

<div><hr></div><h2><span>7. Useful VS Code Shortcuts</span></h2><ol start="1"><li><p><strong><span>Format the current file with Prettier:</span></strong><span> Press </span><code><span>Shift + Alt + F</span></code><span> (make sure Prettier is configured as the default formatter for TypeScript).</span></p></li><li><p><strong><span>Fix all automatically correctable linting problems:</span></strong><span> Press </span><code><span>Ctrl + .</span></code><span> and select </span><strong><span>"Fix all auto-fixable problems"</span></strong><span>.</span></p></li><li><p><strong><span>Run linting from the terminal and identify failing files:</span></strong><span> Execute </span><code><span>npm run lint</span></code><span>. If no errors are reported, the linting check has passed.</span></p></li></ol></body></html><!--EndFragment-->
</body>
</html># Programming Style Guide (Back-end)

> **Project:** TrendPulse Backend — Nest.js 12 + TypeScript + TypeORM  
> **Selected Linter:** **Oxlint** (`oxlint` v1.58.0) with the `oxlint-tsgolint` plugin  
> **Selected Formatter:** **Prettier** (`prettier` v3.4.2)

---

## 1. Which Tool Do We Use and Why?

In this project, we have chosen **Oxlint** as our linter because:

- It is **faster** than traditional ESLint (it is written in Rust).
- It provides official support for **TypeScript** rules and the `tsgolint` plugin.
- It integrates with **Vitest** (our test runner) and supports `--type-aware`, allowing it to analyze **actual types**, not just syntax.

As our **formatter**, we use **Prettier** to maintain a consistent visual coding style (quotation marks, trailing commas, and line breaks).

---

## 2. Project Configuration Files

### 2.1 `[.oxlintrc.json](https://chatgpt.com/g/g-p-6a7248a0f1ac8191a6d6c75beb710564-sara/backend/.oxlintrc.json)` (Active Linter Rules)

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

**Rule explanations:**

| Rule | Value | Explanation |
|---|---|---|
| `typescript/no-explicit-any` | `off` | Temporarily allows the use of `any`. **IMPORTANT:** Although it is allowed, it **must** be avoided whenever possible. According to the course's strict coding rules, concrete types or `unknown` should be used instead. |
| `typescript/no-floating-promises` | `error` | **WARNING: THIS IS REPORTED AS AN ERROR.** A promise must never be left without `await` or `.catch()`. If an asynchronous function is called without handling its result, the linter reports an error. This is one of the main safeguards against asynchronous bugs. |
| `env: { node: true }` | — | Tells the linter that the environment is Node.js, so variables such as `process`, `__dirname`, and `Buffer` are not considered undefined. |

### 2.2 `[.prettierrc](https://chatgpt.com/g/g-p-6a7248a0f1ac8191a6d6c75beb710564-sara/backend/.prettierrc)` (Code Formatting Style)

Location: [`.prettierrc`](../backend/.prettierrc)

```json
{
  "singleQuote": true,
  "trailingComma": "all"
}
```

**Explanation:**

| Rule | Value | Meaning |
|---|---|---|
| `singleQuote` | `true` | Use **single quotation marks**, such as `'hello'`, instead of double quotation marks, such as `"hello"`. |
| `trailingComma` | `"all"` | Add a **trailing comma** after the last property or element in multiline objects, arrays, imports, etc. This helps keep Git diffs cleaner. |

---

## 3. `[package.json](https://chatgpt.com/g/g-p-6a7248a0f1ac8191a6d6c75beb710564-sara/backend/package.json)` Scripts — When to Use Each One

Location: [`package.json`](../backend/package.json), scripts section `#L10-L22`.

| Command | What It Does | When to Use It |
|---|---|---|
| `npm run lint` | Executes `oxlint --type-aware src/ test/` (type-aware linting of source code and tests). | **Before every commit** and **before pushing changes**. If linting fails, **the code must not be pushed**. |
| `npm run format` | Executes `prettier --write "src/**/*.ts" "test/**/*.ts"` and **rewrites** all `.ts` files using the correct formatting style. | After creating or modifying any backend `.ts` file, or when formatting issues need to be corrected. |
| `npm run build` | Compiles Nest.js using `nest build`. It checks that TypeScript compilation succeeds. | Before running `start:prod` or deploying to GCP. |
| `npm run seed` | Executes the seeders (`nest start --entryFile seeders/seed`) and populates the database with sample data. | **Once** after deleting `database.sqlite` or when deploying a new environment. |

### Recommended Workflow BEFORE Pushing Code

```bash
npm run format    # 1. Format the code
npm run lint      # 2. Linting + type checking
npm run test      # 3. (Optional) Run tests
npm run build     # 4. Compile — ensure TypeScript reports 0 errors
```

---

## 4. Implicit Formatting Rules (What Prettier Does for Us)

Although these rules are not explicitly written in `.prettierrc`, Prettier applies the following default formatting conventions:

| Rule | Value in TrendPulse |
|---|---|
| Maximum line length | 80 characters (default) |
| Indentation size | 2 spaces (NO tabs) |
| Semicolons | Always (`;`) |
| Parentheses in arrow functions with one parameter | Always `(x) => x` |
| Spacing inside braces | `{ a: 1 }` instead of `{a:1}` |
| Final newline | Every `.ts` file ends with a final `\n` |

---

## 5. Standard Header Structure for Every `.ts` File

**ALL** backend source code files **must follow** this comment structure (project standard; see [`[users.controller.ts](https://chatgpt.com/g/g-p-6a7248a0f1ac8191a6d6c75beb710564-sara/backend/src/users/users.controller.ts#L1-L22)`](../backend/src/users/users.controller.ts#L1-L22)):

```ts
// First Name Last Name, First Name Last Name, First Name Last Name
// external imports
import { ... } from '@nestjs/common';
import * as bcrypt from 'bcrypt';

// internal imports
import { UsersService } from './users.service.js';
import { CreateUserDto } from './dto/create-user.dto.js';
```

The first comment line contains the names of the team members who modified the file.

**Strict course coding rules:**

- **Never mix** external and internal imports within the same section.
- **Always include** the contributing team members' names in the file header using the established naming format.

---

## 6. Naming Conventions Applied Manually

These conventions are **NOT automatically checked by Oxlint**, but they are part of the course's programming style guide.

| Category | Rule | Correct Example | Incorrect Example |
|---|---|---|---|
| **Files** | Lowercase `kebab-case` with descriptive suffixes | `create-user.dto.ts` | `CreateUserDTO.ts` / `createUserDto.ts` |
| **Classes** | `PascalCase` | `UsersService`, `CreateUserDto` | `users_service`, `UserDTO` |
| **Methods / Properties / Variables** | `camelCase` | `getAll()`, `findByEmail()` | `Get_All()`, `FindById()` |
| **Constants** | `UPPER_SNAKE_CASE` (for global constants) | `const JWT_EXPIRES_IN = '24h'` | `const expiresIn = '24h'` |
| **Decorators** | Keep each decorator on its own line | `@Get()`, `@UseGuards(...)` | — |
| **Booleans** | Use the `is` / `has` / `can` prefix | `const isAuthenticated = ...` | `const auth = ...` |
| **Endpoints `@Controller('XXX')`** | Lowercase, plural resource names, without a leading `/` or `api` prefix | `@Controller('social-media')` | `@Controller('/SocialMedia/')` / `@Controller('api/social-media')` |

---

## 7. Useful VS Code Shortcuts

1. **Format the current file with Prettier:** Press `Shift + Alt + F` (make sure Prettier is configured as the default formatter for TypeScript).
2. **Fix all automatically correctable linting problems:** Press `Ctrl + .` and select **"Fix all auto-fixable problems"**.
3. **Run linting from the terminal and identify failing files:** Execute `npm run lint`. If no errors are reported, the linting check has passed.