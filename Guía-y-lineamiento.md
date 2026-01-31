# Guía y Lineamientos

Esta página define las convenciones y reglas del proyecto. Todos los miembros del equipo deben seguirlas antes de abrir un PR.

---

## Lineamientos Generales

1. **Nunca subir un archivo `.env`** — Las credenciales van en `.env.local` y este archivo está en `.gitignore`.
2. **Evitar hardcodear** — Siempre que sea posible, usar variables de entorno.
3. **No modificar nunca una migración generada** (a menos que sea creada en tu branch actual). Conviene crear una nueva migración.
4. **Testear en tu máquina local** antes de subir una migración.
5. **Si existen unit tests**, asegurarse que pasen antes de enviar un PR a revisión.
6. **Revisar PRs** al menos una vez al día (si existen pendientes).

---

## Seguridad y Variables de Entorno

### Reglas
- **Nunca** commitear archivos `.env`, `.env.local`, credenciales o API keys.
- Usar siempre `process.env.VARIABLE_NAME` para acceder a variables de entorno.
- No usar el operador `!` (non-null assertion) en variables de entorno dentro de lógica de negocio. Validar primero:

```typescript
// ❌ Mal — asume que existe sin verificar
const url = process.env.DATABASE_URL!;

// ✅ Bien — valida antes de usar
if (!process.env.DATABASE_URL) {
  throw new Error('DATABASE_URL environment variable is not set');
}
const url = process.env.DATABASE_URL;
```

### Archivos sensibles en `.gitignore`
```
.env
.env.local
.env.production
```

---

## Convenciones de Nombres

### Archivos y carpetas

| Tipo | Convención | Ejemplo |
|------|-----------|---------|
| Componentes React (.tsx) | camelCase | `trackCard.tsx`, `cardArtist.jsx` |
| Páginas | `page.tsx` (requerido por Next.js) | `src/app/[locale]/(dashboard)/dashboard/page.tsx` |
| API routes | `route.ts` (requerido por Next.js) | `src/app/api/spotify/top-artists/route.ts` |
| Hooks | camelCase con prefijo `use` | `useTopArtists.ts` |
| Tipos | camelCase | `spotify.ts`, `track.ts` |
| Config | camelCase | `iaConfig.ts` |

### Branches

```
feat/nombre-descriptivo    — Nueva funcionalidad
fix/nombre-descriptivo     — Corrección de bugs
refactor/nombre-descriptivo — Refactorización
docs/nombre-descriptivo    — Documentación
```

### Commits

Usar prefijos descriptivos en inglés:

```
feat: agregar endpoint de top tracks
fix: corregir refresh de token expirado
refactor: extraer lógica de fetch a helper
docs: actualizar README con variables de entorno
style: aplicar formato a componentes del dashboard
```

---

## Convenciones de TypeScript

### Evitar `any`
```typescript
// ❌ Mal
async function refreshAccessToken(token: any) { ... }

// ✅ Bien — usar una interface o tipo
interface TokenWithRefresh {
  accessToken: string;
  refreshToken: string;
  accessTokenExpires: number;
  error?: string;
}
async function refreshAccessToken(token: TokenWithRefresh) { ... }
```

### Preferir `interface` para objetos, `type` para uniones
```typescript
// Interface para objetos
export interface Track {
  id: string;
  name: string;
  duration_ms: number;
  artists: { id: string; name: string }[];
}

// Type para uniones y alias
type TimeRange = "short_term" | "medium_term" | "long_term";
type AIProvider = "gemini" | "claude" | "gpt";
```

### Usar `.tsx` para archivos con JSX, no `.jsx`
Todos los componentes React deben ser archivos `.tsx`, no `.jsx`. Esto permite aprovechar el tipado de TypeScript.

```typescript
// ❌ Mal — sin tipos en las props
export function CardArtist({ artist }) { ... }

// ✅ Bien — props tipadas
interface CardArtistProps {
  artist: Artist;
}
export function CardArtist({ artist }: CardArtistProps) { ... }
```

---

## Limpieza de Código

### No dejar `console.log` en producción
```typescript
// ❌ Mal — estos logs están en el código actual
console.log("SESSION:", session);
console.log("Play List Data:", data.items);
console.log("Respuesta de Gemini:", data);

// ✅ Bien — eliminar antes de mergear, o usar condicional
if (process.env.NODE_ENV === "development") {
  console.log("SESSION:", session);
}
```

### No dejar código muerto
Si una función, variable o import no se usa, **eliminarla**. No comentarla.

### Evitar imports duplicados o no utilizados
ESLint puede ayudar a detectar esto. Correr `npm run lint` antes de hacer push.

---

## Path Aliases

El proyecto usa `@/*` como alias para `./src/*` (configurado en `tsconfig.json`):

```typescript
// ❌ Mal — rutas relativas profundas
import { db } from "../../../lib/db";

// ✅ Bien — usar el alias
import { db } from "@/src/lib/db";
```

> **Nota:** Actualmente el alias apunta a la raíz del proyecto (`"./*"`), por lo que los imports incluyen `@/src/...`. Esto es un patrón del proyecto que se debe seguir.

---

## Recomendaciones del Proyecto

1. Para el MVP, se recomienda **Gemini Flash** como proveedor de IA. Luego se puede iterar con otros.
2. Desarrollar la integración con IA de forma **agnóstica** — una clase como `MusicIAAnalyzer` que por detrás llame al proveedor. Investigar patrones **Repository** y **Adapter**.
3. Usar **TypeScript en todo** — evitar `any` o `unknown` (aunque a veces es necesario).

---

## System Prompt de SpotIA

El system prompt que define la personalidad de la IA se encuentra documentado en detalle en la página [Sistema de IA](./Sistema-de-IA#system-prompt-de-spotia).

---

## Páginas Relacionadas

- [Primeros Pasos](./Primeros-Pasos) — Cómo configurar el entorno de desarrollo
- [Flujo de Trabajo Git](./Flujo-de-Trabajo-Git) — Branches, commits y PRs
- [Problemas Conocidos](./Problemas-Conocidos) — Issues identificados en el código
