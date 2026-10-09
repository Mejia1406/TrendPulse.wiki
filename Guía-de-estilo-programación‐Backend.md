# Guía de estilo de programación (Back-end)

> **Proyecto:** TrendPulse Backend — Nest.js 12 + TypeScript + TypeORM
> **Linter escogido:** **Oxlint** (`oxlint` v1.58.0) con plugin `oxlint-tsgolint`
> **Formateador escogido:** **Prettier** (`prettier` v3.4.2)

---

## 1. ¿Qué herramienta usamos y por qué?

En el proyecto hemos escogido **Oxlint** como linter porque:
- Es **más rápido** que ESLint tradicional (está escrito en Rust).
- Tiene soporte oficial para reglas de **TypeScript** y del plugin `tsgolint`.
- Se integra con el **Vitest** (nuestro test runner) y con el `--type-aware`, por lo que analiza **tipos reales** y no solo sintaxis.

Como **formateador** usamos **Prettier** para unificar estilo visual (comillas, trailing commas, saltos de línea).

---

## 2. Archivos de configuración del proyecto

### 2.1 `.oxlintrc.json` (reglas activas del linter)
Ubicación: [`.oxlintrc.json`](../backend/.oxlintrc.json)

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

Explicación de reglas:

| Regla | Valor | Explicación |
|---|---|---|
| `typescript/no-explicit-any` | `off` | Permite el uso de `any` temporalmente. **IMPORTANTE**: Se permite, pero se **debe** evitar siempre que se pueda — regla de "dictadura" del curso: usar tipos concretos o `unknown`. |
| `typescript/no-floating-promises` | `error` | **OJO, SE DETECTA COMO ERROR.** Nunca puede haber una promesa sin `await` o `.catch()`. Si escribes una función async y no esperas su resultado, el linter te detiene el build. Este es el principal guardián de bugs asíncronos. |
| `env: { node: true }` | — | Le dice al linter que el entorno es Node.js, por lo que variables como `process`, `__dirname`, `Buffer` no son "no definidas". |

### 2.2 `.prettierrc` (estilo visual de código)
Ubicación: [`.prettierrc`](../backend/.prettierrc)

```json
{
  "singleQuote": true,
  "trailingComma": "all"
}
```

Explicación:

| Regla | Valor | Qué significa |
|---|---|---|
| `singleQuote` | `true` | Usar **comillas simples** `'hola'` nunca dobles `"hola"`. |
| `trailingComma` | `"all"` | Poner **coma al final** de la última propiedad/membrete de objetos, arrays, imports multilinea, etc. Ayuda a Git en los diffs. |

---

## 3. Scripts de `package.json` — cuándo usar cuál

Ubicación: [`package.json`](../backend/package.json) scripts `#L10-L22`:

| Comando | Qué hace | Cuándo usarlo |
|---|---|---|
| `npm run lint` | Ejecuta `oxlint --type-aware src/ test/` (lint CON tipos, sobre todo el código fuente y los tests) | **Antes de cada commit** y **antes de hacer push**. Si `lint` no pasa, **no se sube código**. |
| `npm run format` | Ejecuta `prettier --write "src/**/*.ts" "test/**/*.ts"` — **reescribe** todos los `.ts` con estilo correcto. | Después de crear/modificar cualquier archivo `.ts` del Backend. O cuando el linter te recrimina estilo visual. |
| `npm run build` | Compila Nest.js con `nest build`. Primero valida que TypeScript compile. | Antes de lanzar `start:prod` o hacer un deploy a GCP. |
| `npm run seed` | Ejecuta los seeders (`nest start --entryFile seeders/seed`) — pobla la BD de datos demo. | Solo **una vez** después de borrar `database.sqlite` o de desplegar un entorno nuevo. |

### Flujo recomendado ANTES de subir código:
```bash
npm run format    # 1. formatea
npm run lint      # 2. lint + tipos
npm run test      # 3. (opcional) correr tests
npm run build     # 4. compilar — asegurar que TS 0 errores
```

---

## 4. Reglas de formato implícitas (qué hace Prettier por nosotros)

Aunque no estén escritas en el `.prettierrc`, Prettier con estas reglas base **obliga** a:

| Regla | Valor en TrendPulse |
|---|---|
| Longitud máxima de línea | 80 (por defecto) |
| Tamaño de indentación | 2 espacios (NO tabs) |
| Punto y coma | Siempre (`;`) |
| Paréntesis en arrow functions de 1 parámetro | Siempre `(x) => x` |
| Espaciado entre llaves | `{ a: 1 }` no `{a:1}` |
| Saltos de línea final | Todo archivo `.ts` termina con `\n` final |

---

## 5. Estructura de "cabecera" estándar en cada archivo `.ts`

**TODOS** los archivos de código fuente del Backend **deben llevar** esta estructura de comentarios (estándar del proyecto, ver [`users.controller.ts`](../backend/src/users/users.controller.ts#L1-L22)):

```ts
// Nombre Apellido, Nombre Apellido, Nombre Apellido   ← integrantes del equipo que lo modificaron
// external imports                                     ← npm libraries (@nestjs/*, bcrypt, etc.)
import { ... } from '@nestjs/common';
import * as bcrypt from 'bcrypt';

// internal imports                                     ← archivos del propio proyecto (./something.js)
import { UsersService } from './users.service.js';
import { CreateUserDto } from './dto/create-user.dto.js';
```

Regla de "dictadura" del curso:
- **Jamás mezcles** imports externos con internos en una misma sección.
- **Siempre** poner la cabecera de autores integrantes en el formato de nombres.

---

## 6. Reglas de nombres "linter-style" que se aplican manualmente

(Estas NO las revisa Oxlint automáticamente, pero son parte de la guía de estilo del curso):

| Categoría | Regla | Ejemplo correcto | Ejemplo incorrecto |
|---|---|---|---|
| **Archivos** | `kebab-case.minusculas.cosa.ts` | `create-user.dto.ts` | `CreateUserDTO.ts` / `createUserDto.ts` |
| **Clases** | `PascalCase` | `UsersService`, `CreateUserDto` | `users_service`, `UserDTO` |
| **Métodos / propiedades / variables** | `camelCase` | `getAll()`, `findByEmail()` | `Get_All()`, `FindById()` |
| **Constantes** | `UPPER_SNAKE_CASE` (si son globales) | `const JWT_EXPIRES_IN = '24h'` | `const expiresIn = '24h'` |
| **Decoradores** | Mantener línea propia por decorador | `@Get()`, `@UseGuards(...)` | — |
| **Booleanos** | Prefijo `is` / `has` / `can` | `const isAuthenticated = ...` | `const auth = ...` |
| **Endpoints @Controller('XXX')** | `snake_case` plural sin prefijo `/` ni `api` | `@Controller('social-media')` | `@Controller('/SocialMedia/')` / `@Controller('api/social-media')` |

---

## 7. Atajos útiles en VSCode

1. **Formatear archivo actual con Prettier** → `Shift + Alt + F` (asegúrate de que Prettier sea el formateador por defecto para TypeScript).
2. **Arreglar todos los lint-problems autocorregibles** → `Ctrl + .` y "Fix all auto-fixable problems".
3. **Ejecutar lint desde consola y ver qué archivos fallan** → `npm run lint` (si no sale nada, todo OK).
