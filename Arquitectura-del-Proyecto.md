# Arquitectura del Proyecto

Esta página describe la estructura de carpetas, el flujo de datos y el sistema de rutas de Spotia3.

---

## Estructura de Carpetas

```
Spotia3/
├── src/
│   ├── app/                          # App Router de Next.js
│   │   ├── _components/              # Componentes compartidos
│   │   │   ├── buttonPruebaIA.jsx    # Botón para probar la IA
│   │   │   ├── cardArtist.jsx        # Card de artista
│   │   │   └── trackCard.tsx         # Card de canción
│   │   ├── [locale]/                 # Rutas con locale (ej: /es/dashboard)
│   │   │   ├── (auth)/              # Grupo: rutas de autenticación
│   │   │   │   └── login/page.tsx
│   │   │   └── (dashboard)/         # Grupo: rutas protegidas
│   │   │       └── dashboard/
│   │   │           ├── page.tsx
│   │   │           ├── layout.tsx
│   │   │           └── data-spotify/
│   │   │               ├── top-artist.tsx
│   │   │               └── top-tracks.tsx
│   │   ├── api/                      # API Routes
│   │   │   ├── auth/[...nextauth]/route.ts
│   │   │   ├── spotify/
│   │   │   │   ├── top-artists/route.ts
│   │   │   │   └── top-tracks/route.ts
│   │   │   └── askAI/route.ts
│   │   ├── layout.tsx                # Root layout
│   │   ├── page.tsx                  # Página principal (/)
│   │   └── globals.css               # Estilos globales
│   ├── config/
│   │   └── iaConfig.ts               # Configuración del proveedor de IA
│   ├── db/
│   │   ├── schema.ts                 # Esquema de la base de datos (Drizzle)
│   │   └── migrations/               # Migraciones SQL generadas
│   ├── hooks/
│   │   └── useTopArtists.ts          # Hook para obtener artistas top
│   ├── lib/
│   │   ├── auth.ts                   # Configuración de NextAuth
│   │   ├── db.ts                     # Conexión a PostgreSQL
│   │   ├── aiClient.ts              # Cliente de IA (multi-proveedor)
│   │   └── spotify/                  # Helpers de la API de Spotify
│   │       ├── top-artists/route.ts
│   │       └── top-tracks/route.ts
│   ├── types/
│   │   ├── next-auth.d.ts           # Augmentación de tipos NextAuth
│   │   ├── spotify.ts               # Tipos de artistas
│   │   └── track.ts                 # Tipos de canciones
│   └── env.js                        # Validación de env vars (T3)
├── drizzle.config.ts                 # Configuración de Drizzle Kit
├── next.config.ts                    # Configuración de Next.js
├── tsconfig.json                     # Configuración de TypeScript
├── package.json
└── .env.example                      # Template de variables de entorno
```

---

## Arquitectura por Capas

El proyecto sigue una arquitectura de tres capas:

```
┌─────────────────────────────────────────────────────┐
│                    CLIENTE (Browser)                  │
│  Componentes React (TopArtist, TopTracks, etc.)      │
│  Hooks (useTopArtists)                               │
│  Páginas ([locale]/(dashboard)/dashboard/page.tsx)   │
└──────────────────────┬──────────────────────────────┘
                       │ fetch("/api/...")
                       ▼
┌─────────────────────────────────────────────────────┐
│                   API ROUTES (Server)                 │
│  /api/spotify/top-artists  →  Spotify Web API        │
│  /api/spotify/top-tracks   →  Spotify Web API        │
│  /api/askAI                →  Gemini / Claude / GPT  │
│  /api/auth/[...nextauth]   →  NextAuth (Spotify)     │
└──────────┬──────────────────────────┬───────────────┘
           │                          │
           ▼                          ▼
┌──────────────────┐    ┌──────────────────────────┐
│  Spotify Web API │    │   PostgreSQL (Drizzle)    │
│  (datos de       │    │   - users                 │
│   escucha)       │    │   - accounts              │
│                  │    │   - sessions              │
└──────────────────┘    │   - verification_tokens   │
                        └──────────────────────────┘
```

---

## Flujo de Datos: Artistas Top

Este es el recorrido completo cuando un usuario ve sus artistas top:

```
1. Usuario abre /es/dashboard
2. Dashboard renderiza <TopArtist />
3. TopArtist usa el hook useTopArtists()
4. useTopArtists() hace fetch("/api/spotify/top-artists?limit=10&time_range=short_term")
5. API route extrae el accessToken de la sesión NextAuth
6. API route llama a getTopArtists(token, limite, rangoTiempo)
7. getTopArtists() hace fetch a https://api.spotify.com/v1/me/top/artists
8. Spotify responde con los datos
9. La respuesta vuelve al cliente
10. TopArtist renderiza un <CardArtist /> por cada artista
```

---

## Flujo de Datos: Consulta a la IA

```
1. Usuario hace click en el botón "Ask AI"
2. ButtonPruebaIA hace fetch("/api/askAI", { method: "POST" })
3. API route llama a askAI() del aiClient
4. askAI() revisa AI_PROVIDER y delega al proveedor correcto:
   - "gemini" → callGemini() → Google Generative Language API
   - "claude" → callClaude() → Anthropic API
   - "gpt"    → callGPT()    → OpenAI API
5. La respuesta de la IA vuelve al cliente
6. ButtonPruebaIA muestra la respuesta
```

---

## Sistema de Rutas (App Router)

Next.js 16 usa el **App Router** donde la estructura de carpetas define las rutas.

### Conceptos clave

| Concepto | Archivo | Descripción |
|----------|---------|-------------|
| Página | `page.tsx` | Define una ruta accesible |
| Layout | `layout.tsx` | UI compartida que envuelve las páginas hijas |
| Route Handler | `route.ts` | Endpoint de API (GET, POST, etc.) |
| Segmento dinámico | `[param]` | Parte de la ruta que es variable (ej: `[locale]`) |
| Route Group | `(nombre)` | Agrupa rutas sin afectar la URL |

### Rutas del proyecto

| URL | Archivo | Descripción |
|-----|---------|-------------|
| `/` | `src/app/page.tsx` | Página principal con login y botón IA |
| `/es/login` | `src/app/[locale]/(auth)/login/page.tsx` | Página de login |
| `/es/dashboard` | `src/app/[locale]/(dashboard)/dashboard/page.tsx` | Dashboard principal |
| `/api/auth/*` | `src/app/api/auth/[...nextauth]/route.ts` | Endpoints de NextAuth |
| `/api/spotify/top-artists` | `src/app/api/spotify/top-artists/route.ts` | Top artistas |
| `/api/spotify/top-tracks` | `src/app/api/spotify/top-tracks/route.ts` | Top canciones |
| `/api/askAI` | `src/app/api/askAI/route.ts` | Consulta a la IA |

### Route Groups: `(auth)` y `(dashboard)`

Los **route groups** (carpetas entre paréntesis) organizan las rutas sin agregar segmentos a la URL:

```
src/app/[locale]/(auth)/login/page.tsx     → /es/login      (no aparece "auth" en la URL)
src/app/[locale]/(dashboard)/dashboard/page.tsx → /es/dashboard
```

Esto permite aplicar layouts diferentes a cada grupo. Por ejemplo, el dashboard tiene su propio `layout.tsx` que agrega padding y estilos.

### Segmento `[locale]`

El segmento `[locale]` es dinámico y captura el idioma de la URL. Actualmente el locale está hardcodeado como `"es"` en el componente de login:

```typescript
// src/app/[locale]/(auth)/login/page.tsx
const locale = 'es'; // TODO: usar detección real de locale
```

---

## Sistema de Estilos (Tailwind CSS v4)

El proyecto usa **Tailwind CSS v4** con la nueva sintaxis de importación:

```css
/* src/app/globals.css */
@import "tailwindcss";

:root {
  --background: #ffffff;
  --foreground: #171717;
}

@theme inline {
  --color-background: var(--background);
  --color-foreground: var(--foreground);
}
```

Tailwind v4 usa `@import "tailwindcss"` en lugar de las directivas `@tailwind base/components/utilities` de v3.

### Variables CSS personalizadas

El proyecto define variables para tema claro/oscuro:

| Variable | Claro | Oscuro |
|----------|-------|--------|
| `--background` | `#ffffff` | `#0a0a0a` |
| `--foreground` | `#171717` | `#ededed` |

---

## Path Alias

El `tsconfig.json` define un alias para evitar rutas relativas largas:

```json
{
  "paths": {
    "@/*": ["./*"]
  }
}
```

Uso en el código:
```typescript
import { db } from "@/src/lib/db";
import { users } from "@/src/db/schema";
import { Artist } from "@/src/types/spotify";
```

---

## Páginas Relacionadas

- [Autenticación](./Autenticación) — Detalle del flujo OAuth
- [Base de Datos](./Base-de-Datos) — Esquema y uso de Drizzle
- [Sistema de IA](./Sistema-de-IA) — Arquitectura del sistema de IA
- [Referencia de API](./Referencia-de-API) — Documentación de endpoints
- [Guía de Componentes](./Guía-de-Componentes) — Componentes del frontend
