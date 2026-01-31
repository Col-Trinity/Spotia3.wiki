# Base de Datos

Esta página explica cómo Spotia3 usa PostgreSQL con Drizzle ORM para persistir datos.

---

## ¿Qué es un ORM?

Un **ORM** (Object-Relational Mapping) es una herramienta que permite interactuar con la base de datos usando código de TypeScript/JavaScript en lugar de escribir SQL directamente.

```
Sin ORM:  SELECT * FROM users WHERE email = 'ana@mail.com';
Con ORM:  db.select().from(users).where(eq(users.email, 'ana@mail.com'));
```

**Drizzle ORM** es el ORM elegido para este proyecto. Es type-safe (verifica tipos en compile time), liviano y genera SQL eficiente.

---

## Setup de Drizzle

### Archivos clave

| Archivo | Rol |
|---------|-----|
| `drizzle.config.ts` | Configuración de Drizzle Kit (CLI) |
| `src/db/schema.ts` | Definición de tablas |
| `src/lib/db.ts` | Conexión a PostgreSQL |
| `src/db/migrations/` | Migraciones SQL generadas |

### Configuración (`drizzle.config.ts`)

```typescript
import type { Config } from 'drizzle-kit';
import { config } from 'dotenv';

config({ path: '.env.local' });

export default {
  schema: './src/db/schema.ts',      // Dónde están las tablas definidas
  out: './src/db/migrations',         // Dónde se generan las migraciones
  dialect: 'postgresql',              // Motor de base de datos
  dbCredentials: {
    url: process.env.DATABASE_URL!,   // Connection string de PostgreSQL
  },
} satisfies Config;
```

### Conexión (`src/lib/db.ts`)

```typescript
import { drizzle } from 'drizzle-orm/postgres-js';
import postgres from 'postgres';
import * as schema from '@/db/schema';

if (!process.env.DATABASE_URL) {
  throw new Error('DATABASE_URL environment variable is not set');
}

const client = postgres(process.env.DATABASE_URL);
export const db = drizzle(client, { schema });
```

---

## Esquema de Tablas

El esquema está en `src/db/schema.ts`. Todas las tablas son necesarias para NextAuth.

### `users` — Usuarios

Almacena los datos del usuario autenticado con Spotify.

```typescript
export const users = pgTable(
  'users',
  {
    id: uuid('id').defaultRandom().primaryKey(),
    name: varchar('name', { length: 255 }),
    email: varchar('email', { length: 255 }).notNull().unique(),
    emailVerified: timestamp('email_verified', { mode: 'date' }),
    image: text('image'),
    createdAt: timestamp('created_at', { mode: 'date' }).defaultNow().notNull(),
    updatedAt: timestamp('updated_at', { mode: 'date' })
      .defaultNow()
      .$onUpdate(() => new Date())
      .notNull(),
  },
  (table) => ({
    emailIdx: index('email_idx').on(table.email),
  }),
);
```

| Columna | Tipo | Descripción |
|---------|------|-------------|
| `id` | UUID | Identificador único, generado automáticamente |
| `name` | VARCHAR(255) | Nombre del usuario (de Spotify) |
| `email` | VARCHAR(255) | Email único del usuario |
| `emailVerified` | TIMESTAMP | Fecha de verificación (puede ser null) |
| `image` | TEXT | URL de la foto de perfil de Spotify |
| `createdAt` | TIMESTAMP | Fecha de creación |
| `updatedAt` | TIMESTAMP | Última actualización (auto-update) |

### `accounts` — Cuentas OAuth

Almacena los tokens de acceso de cada proveedor OAuth (Spotify).

```typescript
export const accounts = pgTable(
  'accounts',
  {
    userId: uuid('user_id').notNull()
      .references(() => users.id, { onDelete: 'cascade' }),
    type: varchar('type', { length: 255 }).$type<AdapterAccount['type']>().notNull(),
    provider: varchar('provider', { length: 255 }).notNull(),
    providerAccountId: varchar('provider_account_id', { length: 255 }).notNull(),
    refresh_token: text('refresh_token'),
    access_token: text('access_token'),
    expires_at: integer('expires_at'),
    token_type: varchar('token_type', { length: 255 }),
    scope: text('scope'),
    id_token: text('id_token'),
    session_state: varchar('session_state', { length: 255 }),
  },
  (table) => ({
    compoundKey: primaryKey({ columns: [table.provider, table.providerAccountId] }),
    userIdIdx: index('accounts_user_id_idx').on(table.userId),
  }),
);
```

- **Primary key compuesta:** `(provider, providerAccountId)` — un usuario puede tener múltiples proveedores
- **Foreign key:** `userId` referencia a `users.id` con `CASCADE` — si se borra el usuario, se borran sus cuentas
- **`onDelete: 'cascade'`:** Significa que si borras un usuario, automáticamente se borran todas sus cuentas asociadas

### `sessions` — Sesiones activas

```typescript
export const sessions = pgTable(
  'sessions',
  {
    sessionToken: varchar('session_token', { length: 255 }).notNull().primaryKey(),
    userId: uuid('user_id').notNull()
      .references(() => users.id, { onDelete: 'cascade' }),
    expires: timestamp('expires', { mode: 'date' }).notNull(),
  },
  (table) => ({
    userIdIdx: index('sessions_user_id_idx').on(table.userId),
  }),
);
```

> **Nota:** Aunque esta tabla existe, el proyecto usa **JWT strategy** para sesiones, no database sessions. Esta tabla podría no estar en uso activo.

### `verificationTokens` — Tokens de verificación

```typescript
export const verificationTokens = pgTable(
  'verification_tokens',
  {
    identifier: varchar('identifier', { length: 255 }).notNull(),
    token: varchar('token', { length: 255 }).notNull(),
    expires: timestamp('expires', { mode: 'date' }).notNull(),
  },
  (table) => ({
    compoundKey: primaryKey({ columns: [table.identifier, table.token] }),
  }),
);
```

Usada para verificación de email (no implementada actualmente, pero requerida por el adapter de NextAuth).

---

## Diagrama de Relaciones

```
┌──────────────┐       ┌──────────────────┐
│    users     │       │     accounts     │
│──────────────│       │──────────────────│
│ id (PK)      │◀──────│ userId (FK)      │
│ name         │       │ provider         │──┐
│ email        │       │ providerAccountId│──┘ PK compuesta
│ emailVerified│       │ access_token     │
│ image        │       │ refresh_token    │
│ createdAt    │       │ expires_at       │
│ updatedAt    │       └──────────────────┘
└──────┬───────┘
       │
       │       ┌──────────────────────┐
       └──────▶│      sessions        │
               │──────────────────────│
               │ sessionToken (PK)    │
               │ userId (FK)          │
               │ expires              │
               └──────────────────────┘
```

---

## Comandos de Migraciones

### Generar migraciones

Cuando cambias el esquema en `schema.ts`, necesitas generar una migración SQL:

```bash
npx drizzle-kit generate
```

Esto crea un archivo SQL en `src/db/migrations/` (ejemplo: `0000_watery_raider.sql`).

### Ejecutar migraciones

```bash
npx drizzle-kit migrate
```

### Push directo (sin generar migración)

Para desarrollo rápido, podés pushear el esquema directamente:

```bash
npx drizzle-kit push
```

> ⚠️ **Push vs Migrate:** `push` aplica cambios directo a la DB sin generar archivos de migración. Es útil en desarrollo pero **no recomendado en producción** porque no deja registro de los cambios.

### Drizzle Studio

Una UI web para explorar tu base de datos:

```bash
npx drizzle-kit studio
```

Se abre en `https://local.drizzle.studio`.

---

## Ejemplos de Uso del Cliente de DB

Así se usa el cliente `db` en el código (estos son ejemplos — el proyecto actualmente solo usa la DB a través de NextAuth):

### SELECT — Obtener datos

```typescript
import { db } from "@/src/lib/db";
import { users } from "@/src/db/schema";
import { eq } from "drizzle-orm";

// Obtener todos los usuarios
const allUsers = await db.select().from(users);

// Obtener un usuario por email
const user = await db.select()
  .from(users)
  .where(eq(users.email, "ana@mail.com"));

// Obtener solo nombre e imagen
const names = await db.select({
  name: users.name,
  image: users.image,
}).from(users);
```

### INSERT — Insertar datos

```typescript
const newUser = await db.insert(users).values({
  name: "Ana",
  email: "ana@mail.com",
  image: "https://example.com/avatar.jpg",
}).returning();  // .returning() devuelve el registro insertado
```

### UPDATE — Actualizar datos

```typescript
await db.update(users)
  .set({ name: "Ana María" })
  .where(eq(users.email, "ana@mail.com"));
```

### DELETE — Eliminar datos

```typescript
await db.delete(users)
  .where(eq(users.id, "uuid-del-usuario"));
```

---

## Tipos Exportados

El esquema exporta tipos útiles para usar en el código:

```typescript
export type User = typeof users.$inferSelect;       // Tipo de un usuario al leer
export type NewUser = typeof users.$inferInsert;     // Tipo de un usuario al insertar
export type Account = typeof accounts.$inferSelect;
export type NewAccount = typeof accounts.$inferInsert;
export type Session = typeof sessions.$inferSelect;
export type NewSession = typeof sessions.$inferInsert;
```

Ejemplo de uso:
```typescript
import { User, NewUser } from "@/src/db/schema";

function displayUser(user: User) {
  console.log(user.name, user.email);
}
```

---

## Páginas Relacionadas

- [Autenticación](./Autenticación) — Cómo NextAuth usa estas tablas
- [Primeros Pasos](./Primeros-Pasos) — Setup de PostgreSQL y migraciones
- [Arquitectura del Proyecto](./Arquitectura-del-Proyecto) — Dónde encaja la DB en la arquitectura
