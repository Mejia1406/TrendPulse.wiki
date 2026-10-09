# Reglas de programación (Back-end)

> **Proyecto:** TrendPulse Backend — Nest.js 12 + TypeScript + TypeORM
> **Propósito:** Establecer las reglas esenciales (por categorías) que TODO desarrollador debe cumplir al escribir código en el Backend. Cumplen la "dictadura" discutida en clase.

***

## 1. Reglas de estructura y modularidad

| # | Regla | Explicación |
|---|---|---|
| 1.1 | **Un módulo por recurso del dominio** | Hay exactamente `UsersModule`, `TrendsModule`, `SocialMediaModule`, `PublicationStatsModule`, `AuthModule`. **No existe** un mega-módulo "TodoEnUno". Cada módulo se auto-gestiona. |
| 1.2 | **Por cada módulo: 1 Controller + 1 Service + 1 Entity + DTOs** | Estructura Nest.js idiomática. Ej: `users/` contiene `users.controller.ts`, `users.service.ts`, `entities/user.entity.ts`, `dto/create-user.dto.ts`, `dto/update-user.dto.ts`. |
| 1.3 | **Sufijos fijos y obligatorios** | Todo service acaba en `*Service`, todo controller en `*Controller`, todo DTO en `*Dto`, todo módulo en `*Module`. **No crear clases que no usen estos sufijos.** |
| 1.4 | **Todo archivo de código vive dentro de `src/`** | Nunca poner lógica en carpetas externas (ej: `/scripts`). Los seeders están en `src/seeders/` y se ejecutan con `npm run seed`. |
| 1.5 | **`main.ts` es "entrypoint" únicamente** | Allí solo van: bootstrap con `NestFactory.create()`, `enableCors()`, `useGlobalPipes()`, `setGlobalPrefix('api')`, `listen()`. **No meter lógica de negocio** en `main.ts`. |

***

## 2. Reglas de controladores (Controllers)

| # | Regla | Explicación |
|---|---|---|
| 2.1 | **`@Controller('plural-en-minúsculas')` con prefijo `api` global** | Los endpoints están en `http://localhost:3000/api/users` (el `api` lo pone `setGlobalPrefix('api')` en `main.ts`). No duplicar el prefijo `api` en cada controller. |
| 2.2 | **Los controladores NO tienen lógica de negocio** | El controller solo: recibe la petición, valida lo mínimo, llama a **un solo método del Service**, devuelve la respuesta. La lógica (ej: cálculo de `totalViews`, hashear password) **vive en el Service**. |
| 2.3 | **Métodos del controlador = CRUD → Get / GetById / Post / Patch / Delete** | Seguir la convención REST. Por ejemplo, `UsersController` tiene exactamente `findAll()`, `findOne()`, `create()`, `update()`, `remove()`. |
| 2.4 | **Todo body y parámetro se tipa con un DTO** | Nunca poner tipado inline como `@Body() body: { email: string }`. Siempre crear un `LoginDto`, `CreateUserDto`, etc. |
| 2.5 | **Usar Guards + Decorators para seguridad** | Nunca poner un `if (user.role !== 'admin')` dentro de un método de controller. Usar `@UseGuards(JwtAuthGuard, RolesGuard)` + `@Roles('admin')`. |
| 2.6 | **Respuestas = lo que devuelve el Service** | No crear objetos de respuesta ad-hoc; devolver directamente lo que retorna el Service. Nest.js serializa el JSON automáticamente. |

***

## 3. Reglas de servicios (Services — lógica de negocio)

| # | Regla | Explicación |
|---|---|---|
| 3.1 | **Un servicio = una única responsabilidad** | `UsersService` solo gestiona `User`; no llama endpoints REST, no calcula estadísticas de Trend, no toca `socialMediaRepository`. |
| 3.2 | **Inyectar el Repository mediante constructor, no Singletons globales** | El Repository de TypeORM siempre es un parámetro del constructor decorado con `@InjectRepository(Entity)`. Nunca crear instancias manuales. |
| 3.3 | **Un método = una operación atómica y descriptiva** | `findByEmail(email: string): Promise<User | null>` mejor que `search(query: any)` que todo lo hace. Nombres de método deben decir **qué** retorna y **de qué forma**. |
| 3.4 | **Llamadas asíncronas SIEMPRE con `async / await`** | Obligatorio por regla `no-floating-promises` de Oxlint (error si no se cumple). |
| 3.5 | **Contraseñas: solo se procesan en el Service, nunca en BD ni en Controller** | Guardar el hash bcrypt, nunca el string plano. `create()` y `update()` de `UsersService` son el único lugar donde se hace `bcrypt.hashSync(password, 10)`. |
| 3.6 | **Si un método puede fallar, lanzar una excepción HTTP de Nest.js** | `throw new NotFoundException('User not found')` / `UnauthorizedException` / `ConflictException`. No hacer `return null` y esperar que el controller decida. |
| 3.7 | **Evitar `any` — usar tipos concretos o `unknown`** | Aunque la regla `no-explicit-any` está en `off` (ver Guía de estilo), es una regla programática obligatoria: solo usar `any` en 3ª parte sin tipos. |

***

## 4. Reglas de entidades (TypeORM) y base de datos

| # | Regla | Explicación |
|---|---|---|
| 4.1 | **Cada entidad tiene `id`, `createdAt`, `updatedAt`** | `@PrimaryGeneratedColumn()` id; `@CreateDateColumn()` createdAt; `@UpdateDateColumn()` updatedAt. |
| 4.2 | **Nombre de tabla = plural inglés minúsculas** | `@Entity('users')`, `@Entity('trends')`, `@Entity('publication_stats')` (coherencia SQL). |
| 4.3 | **Toda columna `@Column` tiene restricciones** | Por ej: `length: 100`, `unique: true`, `default: 'user'`. **Nunca** un `@Column()` sin especificaciones — las bases de datos son estrictas. |
| 4.4 | **Las relaciones se declaran en las entidades; nunca manualmente con IDs flotantes** | Aunque el proyecto actual use `socialMediaId: number` como FK (relación por columna), la regla general es: si la relación crece, pasar a `@ManyToOne(() => SocialMedia)` para consultas JOIN. |
| 4.5 | **La conexión a BD la gestiona `AppModule` + TypeORM** | Nunca abrir conexiones manuales dentro de un service. |
| 4.6 | **Seeders solo para datos demo; NUNCA se ejecutan en producción** | `users.seeder.ts`, `social-media.seeder.ts`, `trends.seeder.ts` son para desarrollo. |

***

## 5. Reglas de DTOs y validación en frontera

| # | Regla | Explicación |
|---|---|---|
| 5.1 | **Todo DTO va decorado con reglas de `class-validator`** | Cada propiedad debe tener al menos uno: `@IsString()`, `@IsNotEmpty()`, `@IsEmail()`, `@MinLength(6)`, `@IsEnum()`, `@IsOptional()`. Esto es lo que "activa" el `ValidationPipe` global de `main.ts`. |
| 5.2 | **Ningún DTO incluye campos computados de la BD** | `CreateUserDto` no incluye `id`, `createdAt`, `updatedAt` — los gestiona automáticamente TypeORM. |
| 5.3 | **`Update*Dto` usa `PartialType(Create*Dto)`** | Para no repetir código. Ejemplo: `UpdateUserDto extends PartialType(CreateUserDto)`. |
| 5.4 | **Whitelist + ForbidNonWhitelisted = ON (globalmente)** | Cualquier campo no declarado en el DTO se **rechaza automáticamente** (400). Un atacante no puede enviar campos como `role='admin'` no declarados. |

***

## 6. Reglas de seguridad y autenticación

| # | Regla | Explicación |
|---|---|---|
| 6.1 | **Nunca almacenar contraseñas en claro** | Usar `bcrypt` con salt de 10 rondas. El hasheo SOLO pasa en `UsersService`. |
| 6.2 | **Siempre usar HTTPS con JWT; nunca query params** | El JWT viaja en la cabecera `Authorization: Bearer <token>`. **No** en el `body` de un GET ni en la URL. |
| 6.3 | **Secretos en variables de entorno (.env), NUNCA hardcodeados** | `JWT_SECRET`, `DATABASE_URL`, puertos: vía `ConfigModule`. |
| 6.4 | **Toda ruta que no sea login tiene `@UseGuards(JwtAuthGuard)`** | El endpoint público es `POST /api/auth/login`; el resto requiere token válido. |
| 6.5 | **Rutas de administración usan `@Roles('admin')` + `RolesGuard`** | Ningún controller de admin funciona si el usuario en el JWT tiene `role: 'user'`. |
| 6.6 | **CORS configurado explícitamente con lista blanca** | `main.ts` → `enableCors({ origin: [http://localhost:5173, ...] })`. No usar `origin: '*'` en producción. |
| 6.7 | **Nunca loguear passwords, tokens ni secrets** | En ningún `console.log` ni servicio se imprimen campos sensibles. |

***

## 7. Reglas de árbol de módulos / dependencias

| # | Regla | Explicación |
|---|---|---|
| 7.1 | **Solo `AppModule` importa todos los módulos** | Cada módulo (UsersModule, etc.) se declara en `imports` de `AppModule`. No importar `TrendsModule` dentro de `UsersModule` a menos que realmente haya una dependencia de servicio. |
| 7.2 | **`AuthModule` exporta lo necesario para que otros módulos usen sus Guards** | Si `UsersModule` necesita `JwtAuthGuard`, no importa todo `AuthModule`; los guards se usan directamente por referencia. |
| 7.3 | **No existen dependencias circulares** | Si Nest avisa de circular dependency (error común al inyectar `AuthService` en `UsersService` y viceversa), hay que refactorizar o usar `forwardRef(() => Modulo)` de forma justificada. |

***

## 8. Reglas de testing (obligatorias a largo plazo)

| # | Regla | Explicación |
|---|---|---|
| 8.1 | **Cada Service tiene al menos 1 test unitario por método público** | `*.spec.ts` junto al service que prueba. Usar `@nestjs/testing` + `Vitest`. |
| 8.2 | **Los tests de controller son tests e2e** | Usar `supertest` y config `vitest.config.e2e.ts`. Controller prueba endpoints reales: `GET /api/users` devuelve 200 si login OK, 401 si no hay token, 403 si no es admin. |
| 8.3 | **Nunca correr tests sobre la BD real del desarrollo** | Usar BD en memoria o SQLite separada con sufijo `-test`. |
| 8.4 | **Antes de un push, correr `npm run test` y `npm run lint`** | Si no pasan los dos, no se sube. |

***

## 9. Reglas de despliegue y calidad mínima

| # | Regla | Explicación |
|---|---|---|
| 9.1 | **Antes de desplegar: `npm run build` exitoso** | Si la build TS da error, no se despliega. |
| 9.2 | **En producción `npm run start:prod` (compilado), no `start:dev`** | `start:dev` usa `nest start --watch`, para modo desarrollo únicamente. |
| 9.3 | **Los logs de desarrollo no van a producción** | Quitar `console.log` debug antes del deploy. |
| 9.4 | **El puerto nunca está hardcodeado en `main.ts`** | `process.env.PORT ?? 3000` — el proveedor (GCP, etc.) inyecta `PORT`. |
| 9.5 | **Toda nueva ruta pública tiene que ser aprobada explícitamente** | El default es "ruta protegida con JWT", no al revés. |

