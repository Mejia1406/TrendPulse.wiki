<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>Programming Style Guide (Back-end)</span></h1><blockquote><p><strong><span>Project:</span></strong><span> TrendPulse Backend — NestJS 12 + TypeScript + TypeORM</span><br><strong><span>Selected Linter:</span></strong><span> </span><strong><span>Oxlint</span></strong><span> (</span><code><span>oxlint</span></code><span> v1.58.0) with the </span><code><span>oxlint-tsgolint</span></code><span> plugin</span><br><strong><span>Selected Formatter:</span></strong><span> </span><strong><span>Prettier</span></strong><span> (</span><code><span>prettier</span></code><span> v3.4.2)</span></p></blockquote><div><hr></div><h2><span>1. Which Tools Do We Use and Why?</span></h2><p><span>For this project, we have chosen </span><strong><span>Oxlint</span></strong><span> as our linter because:</span></p><ul><li><p><span>It is </span><strong><span>faster</span></strong><span> than traditional ESLint (it is written in Rust).</span></p></li><li><p><span>It provides official support for </span><strong><span>TypeScript</span></strong><span> rules and the </span><code><span>tsgolint</span></code><span> plugin.</span></p></li><li><p><span>It supports type-aware analysis through </span><code><span>--type-aware</span></code><span> and works alongside </span><strong><span>Vitest</span></strong><span> (our test runner), allowing it to analyze </span><strong><span>actual types</span></strong><span>, not just syntax.</span></p></li></ul><p><span>As our </span><strong><span>code formatter</span></strong><span>, we use </span><strong><span>Prettier</span></strong><span> to maintain a consistent visual style throughout the project, including quotation marks, trailing commas, and line breaks.</span></p><div><hr></div><h2><span>2. Project Configuration Files</span></h2><h3><span>2.1 </span><code><span>.oxlintrc.json</span></code><span> (Active Linter Rules)</span></h3><p><span>Location: </span><code><a href="https://chatgpt.com/g/g-p-6a7248a0f1ac8191a6d6c75beb710564-sara/backend/.oxlintrc.json"><span>.oxlintrc.json</span></a></code></p><pre><code><span>{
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
typescript/no-explicit-any | off | Temporarily allows the use of any. IMPORTANT: Although permitted, it should be avoided whenever possible. According to the course's strict coding rules, concrete types or unknown should be preferred.
typescript/no-floating-promises | error | IMPORTANT: This is treated as an error. Promises must not be left unhandled. Asynchronous operations should be properly awaited or handled with .catch(). This rule helps prevent asynchronous bugs.
env: { node: true } | — | Tells the linter that the execution environment is Node.js, so global variables such as process, __dirname, and Buffer are recognized.

<div><hr></div><h2><span>7. Useful VS Code Shortcuts</span></h2><ol start="1"><li><p><strong><span>Format the current file with Prettier:</span></strong><span> </span><code><span>Shift + Alt + F</span></code><span>. Make sure Prettier is configured as the default formatter for TypeScript.</span></p></li><li><p><strong><span>Fix automatically correctable linting issues:</span></strong><span> Press </span><code><span>Ctrl + .</span></code><span> and select </span><strong><span>"Fix all auto-fixable problems"</span></strong><span>, when available.</span></p></li><li><p><strong><span>Run linting from the terminal and identify failing files:</span></strong><span> Execute </span><code><span>npm run lint</span></code><span>. If the command finishes successfully without reporting errors, the linting checks have passed.</span></p></li></ol></body></html><!--EndFragment-->
</body>
</html># Programming Style Guide (Back-end)

> **Project:** TrendPulse Backend — NestJS 12 + TypeScript + TypeORM  
> **Selected Linter:** **Oxlint** (`oxlint` v1.58.0) with the `oxlint-tsgolint` plugin  
> **Selected Formatter:** **Prettier** (`prettier` v3.4.2)

---

## 1. Which Tools Do We Use and Why?

For this project, we have chosen **Oxlint** as our linter because:

- It is **faster** than traditional ESLint (it is written in Rust).
- It provides official support for **TypeScript** rules and the `tsgolint` plugin.
- It supports type-aware analysis through `--type-aware` and works alongside **Vitest** (our test runner), allowing it to analyze **actual types**, not just syntax.

As our **code formatter**, we use **Prettier** to maintain a consistent visual style throughout the project, including quotation marks, trailing commas, and line breaks.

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
| `typescript/no-explicit-any` | `off` | Temporarily allows the use of `any`. **IMPORTANT:** Although permitted, it should be avoided whenever possible. According to the course's strict coding rules, concrete types or `unknown` should be preferred. |
| `typescript/no-floating-promises` | `error` | **IMPORTANT: This is treated as an error.** Promises must not be left unhandled. Asynchronous operations should be properly awaited or handled with `.catch()`. This rule helps prevent asynchronous bugs. |
| `env: { node: true }` | — | Tells the linter that the execution environment is Node.js, so global variables such as `process`, `__dirname`, and `Buffer` are recognized. |

### 2.2 `[.prettierrc](https://chatgpt.com/g/g-p-6a7248a0f1ac8191a6d6c75beb710564-sara/backend/.prettierrc)` (Code Formatting Style)

Location: [`.prettierrc`](../backend/.prettierrc)

```json
{
  "singleQuote": true,
  "trailingComma": "all"
}
```

**Rule explanations:**

| Rule | Value | Meaning |
|---|---|---|
| `singleQuote` | `true` | Use **single quotation marks**, such as `'hello'`, instead of double quotation marks, such as `"hello"`, wherever the formatter supports this convention. |
| `trailingComma` | `"all"` | Add a **trailing comma** after the last element in multiline objects, arrays, imports, and other supported structures. This helps produce cleaner Git diffs. |

---

## 3. `[package.json](https://chatgpt.com/g/g-p-6a7248a0f1ac8191a6d6c75beb710564-sara/backend/package.json)` Scripts — When to Use Each One

Location: [`package.json`](../backend/package.json), scripts section (`#L10-L22`).

| Command | What It Does | When to Use It |
|---|---|---|
| `npm run lint` | Runs `oxlint --type-aware src/ test/`, performing type-aware linting on source code and tests. | **Before every commit** and **before pushing changes**. If linting fails, the code should not be pushed. |
| `npm run format` | Runs `prettier --write "src/**/*.ts" "test/**/*.ts"`, automatically formatting TypeScript files. | After creating or modifying any backend `.ts` file, or whenever code formatting needs to be corrected. |
| `npm run build` | Compiles the NestJS application using `nest build` and verifies that TypeScript compilation succeeds. | Before running `start:prod` or deploying to GCP. |
| `npm run seed` | Executes the seeders using `nest start --entryFile seeders/seed`, populating the database with sample data. | When initializing a new environment or repopulating the database after deleting `database.sqlite`. |

### Recommended Workflow Before Pushing Code

```bash
npm run format    # 1. Format the code
npm run lint      # 2. Run linting and type-aware checks
npm run test      # 3. Run tests (optional)
npm run build     # 4. Compile and verify no TypeScript errors
```

---

## 4. Implicit Formatting Rules (What Prettier Handles for Us)

Although these settings are not explicitly declared in `.prettierrc`, Prettier applies the following default formatting conventions:

| Rule | Value in TrendPulse |
|---|---|
| Maximum line length | 80 characters (default print width) |
| Indentation | 2 spaces (not tabs) |
| Semicolons | Always (`;`) |
| Parentheses in arrow functions with one parameter | Always `(x) => x` |
| Spacing inside braces | `{ a: 1 }` instead of `{a:1}` |
| Final newline | Every `.ts` file ends with a final `\n` |

---

## 5. Standard File Header Structure for Every `.ts` File

**ALL** backend source code files must follow this comment structure, according to the project's coding standards.

Reference: [`[users.controller.ts](https://chatgpt.com/g/g-p-6a7248a0f1ac8191a6d6c75beb710564-sara/backend/src/users/users.controller.ts#L1-L22)`](../backend/src/users/users.controller.ts#L1-L22).

```ts
// First Name Last Name, First Name Last Name, First Name Last Name
// Team members who modified the file

// external imports
import { ... } from '@nestjs/common';
import * as bcrypt from 'bcrypt';

// internal imports
import { UsersService } from './users.service.js';
import { CreateUserDto } from './dto/create-user.dto.js';
```

**Strict course coding rules:**

- **Never mix** external and internal imports in the same section.
- **Always include** the names of the contributing team members in the file header, following the established naming format.

---

## 6. Naming Conventions Applied Manually

These conventions are **not automatically enforced by Oxlint**, but they are part of the course's programming style guide.

| Category | Rule | Correct Example | Incorrect Example |
|---|---|---|---|
| **Files** | Lowercase `kebab-case` with descriptive suffixes | `create-user.dto.ts` | `CreateUserDTO.ts`, `createUserDto.ts` |
| **Classes** | `PascalCase` | `UsersService`, `CreateUserDto` | `users_service`, `UserDTO` |
| **Methods / Properties / Variables** | `camelCase` | `getAll()`, `findByEmail()` | `Get_All()`, `FindById()` |
| **Constants** | `UPPER_SNAKE_CASE` for global constants | `const JWT_EXPIRES_IN = '24h'` | `const expiresIn = '24h'` |
| **Decorators** | Each decorator must appear on its own line | `@Get()`, `@UseGuards(...)` | — |
| **Boolean Variables** | Use prefixes such as `is`, `has`, or `can` | `const isAuthenticated = ...` | `const auth = ...` |
| **Endpoints `@Controller('XXX')`** | Use lowercase, plural resource names, without `/` or `api` prefixes | `@Controller('social-media')` | `@Controller('/SocialMedia/')`, `@Controller('api/social-media')` |

---

## 7. Useful VS Code Shortcuts

1. **Format the current file with Prettier:** `Shift + Alt + F`. Make sure Prettier is configured as the default formatter for TypeScript.
2. **Fix automatically correctable linting issues:** Press `Ctrl + .` and select **"Fix all auto-fixable problems"**, when available.
3. **Run linting from the terminal and identify failing files:** Execute `npm run lint`. If the command finishes successfully without reporting errors, the linting checks have passed.