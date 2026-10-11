# Back-end Programming Rules

> **Project:** TrendPulse Backend — Nest.js 12 + TypeScript + TypeORM
> **Purpose:** Establish the essential rules (by category) that EVERY developer must follow when writing Backend code. These comply with the "dictatorship" discussed in class.

---

## 1. Structure and modularity rules

| # | Rule | Explanation |
|---|---|---|
| 1.1 | **One module per domain resource** | There are exactly `UsersModule`, `TrendsModule`, `SocialMediaModule`, `PublicationStatsModule`, and `AuthModule`. There is **no** "AllInOne" mega-module. Each module manages itself. |
| 1.2 | **For each module: 1 Controller + 1 Service + 1 Entity + DTOs** | Idiomatic Nest.js structure. Example: `users/` contains `users.controller.ts`, `users.service.ts`, `entities/user.entity.ts`, `dto/create-user.dto.ts`, and `dto/update-user.dto.ts`. |
| 1.3 | **Fixed and mandatory suffixes** | Every service ends in `*Service`, every controller in `*Controller`, every DTO in `*Dto`, and every module in `*Module`. **Do not create classes that do not use these suffixes.** |
| 1.4 | **Every code file belongs inside `src/`** | Never place logic in external folders (e.g., `/scripts`). Seeders are located in `src/seeders/` and are executed with `npm run seed`. |
| 1.5 | **`main.ts` is only the entry point** | Only the following belong there: bootstrap with `NestFactory.create()`, `enableCors()`, `useGlobalPipes()`, `setGlobalPrefix('api')`, and `listen()`. **Do not put business logic** in `main.ts`. |

---

## 2. Controller rules

| # | Rule | Explanation |
|---|---|---|
| 2.1 | **`@Controller('lowercase-plural')` with a global `api` prefix** | Endpoints are located at `http://localhost:3000/api/users` (the `api` prefix is added by `setGlobalPrefix('api')` in `main.ts`). Do not duplicate the `api` prefix in each controller. |
| 2.2 | **Controllers must NOT contain business logic** | The controller only receives the request, performs minimal validation, calls **a single Service method**, and returns the response. Logic (e.g., calculating `totalViews`, hashing passwords) **belongs in the Service**. |
| 2.3 | **Controller methods = CRUD → Get / GetById / Post / Patch / Delete** | Follow REST conventions. For example, `UsersController` has exactly `findAll()`, `findOne()`, `create()`, `update()`, and `remove()`. |
| 2.4 | **Every body and parameter must be typed using a DTO** | Never use inline typing such as `@Body() body: { email: string }`. Always create a `LoginDto`, `CreateUserDto`, etc. |
| 2.5 | **Use Guards + Decorators for security** | Never put an `if (user.role !== 'admin')` inside a controller method. Use `@UseGuards(JwtAuthGuard, RolesGuard)` + `@Roles('admin')`. |
| 2.6 | **Responses = what the Service returns** | Do not create ad-hoc response objects; directly return what the Service returns. Nest.js automatically serializes the JSON. |

---

## 3. Service rules (business logic)

| # | Rule | Explanation |
|---|---|---|
| 3.1 | **One service = one single responsibility** | `UsersService` only manages `User`; it does not call REST endpoints, calculate Trend statistics, or access `socialMediaRepository`. |
| 3.2 | **Inject the Repository through the constructor, not global Singletons** | The TypeORM Repository must always be a constructor parameter decorated with `@InjectRepository(Entity)`. Never create instances manually. |
| 3.3 | **One method = one atomic and descriptive operation** | `findByEmail(email: string): Promise<User \| null>` is better than `search(query: any)`, which does everything. Method names must indicate **what** they return and **how**. |
| 3.4 | **Asynchronous calls must ALWAYS use `async / await`** | Mandatory due to Oxlint's `no-floating-promises` rule (an error is reported if it is not followed). |
| 3.5 | **Passwords are processed only in the Service, never in the database or Controller** | Store the bcrypt hash, never the plaintext string. `create()` and `update()` in `UsersService` are the only places where `bcrypt.hashSync(password, 10)` is used. |
| 3.6 | **If a method can fail, throw a Nest.js HTTP exception** | `throw new NotFoundException('User not found')` / `UnauthorizedException` / `ConflictException`. Do not `return null` and expect the controller to decide. |
| 3.7 | **Avoid `any` — use concrete types or `unknown`** | Although the `no-explicit-any` rule is set to `off` (see Style Guide), it is a mandatory programming rule: only use `any` with third-party code that has no types. |

---

## 4. Entity (TypeORM) and database rules

| # | Rule | Explanation |
|---|---|---|
| 4.1 | **Every entity has `id`, `createdAt`, and `updatedAt`** | `@PrimaryGeneratedColumn()` id; `@CreateDateColumn()` createdAt; `@UpdateDateColumn()` updatedAt. |
| 4.2 | **Table names = lowercase English plurals** | `@Entity('users')`, `@Entity('trends')`, `@Entity('publication_stats')` (SQL consistency). |
| 4.3 | **Every `@Column` has constraints** | For example: `length: 100`, `unique: true`, `default: 'user'`. **Never** use `@Column()` without specifications — databases are strict. |
| 4.4 | **Relationships are declared in entities; never manually through floating IDs** | Although the current project uses `socialMediaId: number` as an FK (column-based relationship), the general rule is: if the relationship grows, switch to `@ManyToOne(() => SocialMedia)` for JOIN queries. |
| 4.5 | **The database connection is managed by `AppModule` + TypeORM** | Never open connections manually inside a service. |
| 4.6 | **Seeders are only for demo data; NEVER run them in production** | `users.seeder.ts`, `social-media.seeder.ts`, and `trends.seeder.ts` are for development. |

---

## 5. DTO and boundary validation rules

| # | Rule | Explanation |
|---|---|---|
| 5.1 | **Every DTO is decorated with `class-validator` rules** | Each property must have at least one: `@IsString()`, `@IsNotEmpty()`, `@IsEmail()`, `@MinLength(6)`, `@IsEnum()`, `@IsOptional()`. This is what "activates" the global `ValidationPipe` in `main.ts`. |
| 5.2 | **No DTO includes database-generated fields** | `CreateUserDto` does not include `id`, `createdAt`, or `updatedAt` — TypeORM manages them automatically. |
| 5.3 | **`Update*Dto` uses `PartialType(Create*Dto)`** | To avoid code duplication. Example: `UpdateUserDto extends PartialType(CreateUserDto)`. |
| 5.4 | **Whitelist + ForbidNonWhitelisted = ON (globally)** | Any field not declared in the DTO is **automatically rejected** (400). An attacker cannot submit undeclared fields such as `role='admin'`. |

---

## 6. Security and authentication rules

| # | Rule | Explanation |
|---|---|---|
| 6.1 | **Never store plaintext passwords** | Use `bcrypt` with 10 salt rounds. Hashing ONLY happens in `UsersService`. |
| 6.2 | **Always use HTTPS with JWT; never query parameters** | The JWT is sent in the `Authorization: Bearer <token>` header. **Not** in the body of a GET request or in the URL. |
| 6.3 | **Secrets in environment variables (.env), NEVER hardcoded** | `JWT_SECRET`, `DATABASE_URL`, ports: through `ConfigModule`. |
| 6.4 | **Every route except login has `@UseGuards(JwtAuthGuard)`** | The public endpoint is `POST /api/auth/login`; all others require a valid token. |
| 6.5 | **Administration routes use `@Roles('admin')` + `RolesGuard`** | No admin controller works if the user in the JWT has `role: 'user'`. |
| 6.6 | **CORS explicitly configured with an allowlist** | `main.ts` → `enableCors({ origin: ['http://localhost:5173', ...] })`. Do not use `origin: '*'` in production. |
| 6.7 | **Never log passwords, tokens, or secrets** | No `console.log` or service should print sensitive fields. |

---

## 7. Module tree / dependency rules

| # | Rule | Explanation |
|---|---|---|
| 7.1 | **Only `AppModule` imports all modules** | Each module (`UsersModule`, etc.) is declared in `AppModule`'s `imports`. Do not import `TrendsModule` into `UsersModule` unless there is a real service dependency. |
| 7.2 | **`AuthModule` exports what is needed for other modules to use its Guards** | If `UsersModule` needs `JwtAuthGuard`, it does not import the entire `AuthModule`; guards are used directly by reference. |
| 7.3 | **Circular dependencies are not allowed** | If Nest reports a circular dependency (a common error when injecting `AuthService` into `UsersService` and vice versa), refactor or use `forwardRef(() => Module)` when justified. |

---

## 8. Testing rules (mandatory in the long term)

| # | Rule | Explanation |
|---|---|---|
| 8.1 | **Every Service has at least 1 unit test per public method** | `*.spec.ts` next to the service being tested. Use `@nestjs/testing` + `Vitest`. |
| 8.2 | **Controller tests are e2e tests** | Use `supertest` and `vitest.config.e2e.ts`. Controller tests check real endpoints: `GET /api/users` returns 200 with valid admin authentication, 401 without a token, and 403 if the user is not an admin. |
| 8.3 | **Never run tests against the real development database** | Use an in-memory database or a separate SQLite database with the `-test` suffix. |
| 8.4 | **Before pushing, run `npm run test` and `npm run lint`** | If either fails, do not push the code. |

---

## 9. Deployment and minimum quality rules

| # | Rule | Explanation |
|---|---|---|
| 9.1 | **Before deployment: successful `npm run build`** | If the TypeScript build fails, do not deploy. |
| 9.2 | **In production use `npm run start:prod` (compiled), not `start:dev`** | `start:dev` uses `nest start --watch`, which is for development mode only. |
| 9.3 | **Development logs must not go to production** | Remove debug `console.log` statements before deployment. |
| 9.4 | **The port is never hardcoded in `main.ts`** | `process.env.PORT ?? 3000` — the provider (GCP, etc.) injects `PORT`. |
| 9.5 | **Every new public route must be explicitly approved** | The default is "JWT-protected route", not the other way around. |