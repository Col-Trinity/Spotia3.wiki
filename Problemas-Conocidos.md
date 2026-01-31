# Problemas Conocidos

Lista de issues identificados en el código de Spotia3, ordenados por severidad.

---

## Críticos

Problemas que afectan la funcionalidad principal o la seguridad.

### 1. Configuración duplicada de NextAuth

**Archivos afectados:**
- `src/lib/auth.ts` — Configuración completa (12 scopes, Drizzle adapter, token refresh)
- `src/app/api/auth/[...nextauth]/route.ts` — Configuración incompleta (3 scopes, sin adapter, sin refresh)

**Problema:** Las API routes de Spotify importan `authOptions` desde el route handler (la versión incompleta):

```typescript
// src/app/api/spotify/top-artists/route.ts
import { authOptions } from "@/src/app/api/auth/[...nextauth]/route";
```

Esto causa:
- La sesión tiene menos permisos de los esperados
- Los usuarios no se persisten en la base de datos (falta el Drizzle adapter)
- Los tokens no se refrescan cuando expiran

**Solución:** Importar desde `src/lib/auth.ts` y que el route handler también lo use:

```typescript
// Todos los archivos deberían importar de:
import { authOptions } from "@/src/lib/auth";
```

---

### 2. Endpoint de IA sin autenticación

**Archivo:** `src/app/api/askAI/route.ts`

```typescript
export async function POST(req: Request) {
  try {
    const result = await askAI();  // Sin verificar sesión
    return NextResponse.json({ result });
  }
}
```

**Problema:** Cualquier persona puede llamar a `POST /api/askAI` sin estar autenticada, consumiendo créditos de la API de IA.

**Solución:** Agregar verificación de sesión:

```typescript
const session = await getServerSession(authOptions);
if (!session || !session.accessToken) {
  return NextResponse.json({ error: "No autorizado" }, { status: 401 });
}
```

---

### 3. IA no recibe datos del usuario

**Archivo:** `src/lib/aiClient.ts`

**Problema:** La función `askAI()` no recibe parámetros. Los prompts están hardcodeados con datos fijos en vez de usar los artistas y canciones reales del usuario.

```typescript
// Gemini tiene canciones hardcodeadas
text: `A partir de esta lista de canciones: - La Bestia Pop - De Música Ligera...`

// GPT y Claude tienen prompts genéricos
content: "crea una lista de canciones ficticias o reales"
```

**Solución:** La función debería recibir los datos del usuario y usar el system prompt de SpotIA.

---

## Medios

Problemas que afectan la calidad del código o el mantenimiento.

### 4. Archivos JSX en vez de TSX

**Archivos afectados:**
- `src/app/_components/buttonPruebaIA.jsx`
- `src/app/_components/cardArtist.jsx`

**Problema:** El proyecto usa TypeScript, pero estos dos componentes son `.jsx` sin tipado. Las props no están tipadas.

```javascript
// cardArtist.jsx — sin tipos
export function CardArtist({ artist }) { ... }
```

**Solución:** Renombrar a `.tsx` y agregar tipos:

```typescript
// cardArtist.tsx — con tipos
interface CardArtistProps { artist: Artist; }
export function CardArtist({ artist }: CardArtistProps) { ... }
```

---

### 5. tRPC instalado pero no integrado

**Archivo:** `package.json`

Las dependencias de tRPC están instaladas pero no se usan en ningún lado:
```json
"@trpc/client": "^11.8.1",
"@trpc/react-query": "^11.8.1",
"@trpc/server": "^11.8.1"
```

**Impacto:** Aumenta el tamaño del `node_modules` sin beneficio.

**Solución:** Decidir si se va a usar tRPC. Si no, desinstalarlo: `npm uninstall @trpc/client @trpc/react-query @trpc/server`

---

### 6. `console.log` en producción

**Archivos afectados:**
- `src/app/api/spotify/top-artists/route.ts` — `console.log("SESSION:", session)`
- `src/app/api/spotify/top-tracks/route.ts` — `console.log("SESSION:", session)`
- `src/app/[locale]/(dashboard)/dashboard/data-spotify/top-tracks.tsx` — `console.log("Play List Data:", data.items)`
- `src/app/[locale]/(dashboard)/dashboard/page.tsx` — `console.log(session)`
- `src/app/_components/buttonPruebaIA.jsx` — `console.log(responseIa)`
- `src/lib/aiClient.ts` — `console.log("Respuesta de Gemini:", data)`
- `src/app/api/askAI/route.ts` — `console.log("Resultado de askAI:", result)`

**Problema:** Los logs exponen datos sensibles (tokens de sesión, datos de API) y ensucian la consola.

**Solución:** Eliminar todos los `console.log` o protegerlos con `process.env.NODE_ENV === "development"`.

---

### 7. Archivo `env.js` con configuración incorrecta

**Archivo:** `src/env.js`

**Problema:** El archivo valida variables que no existen en el proyecto:
- `AUTH_SECRET` (el proyecto usa `NEXTAUTH_SECRET`)
- `AUTH_DISCORD_ID` y `AUTH_DISCORD_SECRET` (el proyecto usa Spotify, no Discord)

Esto parece ser código copiado de un template T3 que no fue adaptado al proyecto.

**Solución:** Actualizar para validar las variables reales (`NEXTAUTH_SECRET`, `SPOTIFY_CLIENT_ID`, etc.) o eliminar el archivo si no se usa.

---

## Menores

Problemas cosméticos o de baja prioridad.

### 8. Typos en el código

| Archivo | Typo | Correcto |
|---------|------|----------|
| `src/app/page.tsx` | `<h1>resouesta ia</h1>` | `<h1>Respuesta IA</h1>` |
| `src/app/[locale]/(dashboard)/dashboard/page.tsx` | `<h1>resouesta ia</h1>` | `<h1>Respuesta IA</h1>` |
| `src/app/_components/buttonPruebaIA.jsx` | `handelClick` | `handleClick` |

---

### 9. Prompts inconsistentes entre proveedores

**Archivo:** `src/lib/aiClient.ts`

Cada proveedor tiene un prompt diferente:
- **Gemini:** Prompt largo con canciones específicas en español
- **GPT:** "crea una lista de canciones ficticias o reales"
- **Claude:** "crea una lista de canciones reales o ficticias"

Ninguno usa el system prompt de SpotIA. Deberían usar el mismo prompt.

---

### 10. Locale hardcodeado

**Archivo:** `src/app/[locale]/(auth)/login/page.tsx`

```typescript
const locale = 'es'; // Replace with actual locale detection logic
```

El locale está hardcodeado como `'es'`. Si se quisiera soportar múltiples idiomas, esto debería leerse de los params de la ruta o de un sistema de i18n.

---

### 11. Header de autenticación incorrecto para Claude

**Archivo:** `src/lib/aiClient.ts`

```typescript
// Código actual
Authorization: `Bearer ${API_KEYS.claude}`,

// Correcto para la API de Anthropic
"x-api-key": API_KEYS.claude,
"anthropic-version": "2023-06-01",
```

La API de Anthropic usa `x-api-key`, no `Authorization: Bearer`.

---

### 12. Archivo de tipos con typo en el nombre

**Archivo:** `src/types/next-cpnfig.d.ts`

El nombre del archivo tiene un typo: `cpnfig` debería ser `config`.

---

## Resumen por Severidad

| Severidad | Cantidad | Issues |
|-----------|----------|--------|
| Crítico | 3 | Auth duplicada, IA sin auth, IA sin datos |
| Medio | 4 | JSX, tRPC muerto, console.logs, env.js roto |
| Menor | 5 | Typos, prompts inconsistentes, locale hardcodeado, header Claude, nombre archivo |

---

## Páginas Relacionadas

- [Autenticación](./Autenticación) — Detalle del problema de auth duplicada
- [Sistema de IA](./Sistema-de-IA) — Detalle de los problemas de IA
- [Guía y Lineamientos](./Guía-y-lineamiento) — Convenciones para evitar estos problemas
- [Guía de Componentes](./Guía-de-Componentes) — Mejoras sugeridas por componente
