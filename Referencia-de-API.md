# Referencia de API

Documentación de todos los endpoints disponibles en Spotia3.

---

## Resumen de Endpoints

| Método | Ruta | Descripción | Auth requerida |
|--------|------|-------------|----------------|
| GET/POST | `/api/auth/*` | Endpoints de NextAuth | No |
| GET | `/api/spotify/top-artists` | Top artistas del usuario | Sí |
| GET | `/api/spotify/top-tracks` | Top canciones del usuario | Sí |
| POST | `/api/askAI` | Consultar a la IA | No* |

> *El endpoint de IA **debería** requerir autenticación pero actualmente no la verifica.

---

## Autenticación (NextAuth)

### `GET/POST /api/auth/*`

Estos endpoints son manejados automáticamente por NextAuth. No necesitás interactuar con ellos directamente.

**Rutas principales:**

| Ruta | Descripción |
|------|-------------|
| `/api/auth/signin` | Página de inicio de sesión |
| `/api/auth/signout` | Cerrar sesión |
| `/api/auth/session` | Obtener sesión actual (JSON) |
| `/api/auth/callback/spotify` | Callback de OAuth (Spotify redirige aquí) |
| `/api/auth/providers` | Lista de proveedores disponibles |

**Archivo:** `src/app/api/auth/[...nextauth]/route.ts`

---

## Top Artistas

### `GET /api/spotify/top-artists`

Obtiene los artistas más escuchados del usuario desde la API de Spotify.

**Archivo:** `src/app/api/spotify/top-artists/route.ts`

**Autenticación:** Requiere sesión de NextAuth con `accessToken` de Spotify.

#### Parámetros de Query

| Parámetro | Tipo | Default | Descripción |
|-----------|------|---------|-------------|
| `limit` | number | `10` | Cantidad de artistas (1-50) |
| `time_range` | string | `"medium_term"` | Período de tiempo |

**Valores de `time_range`:**
- `short_term` — Últimas 4 semanas
- `medium_term` — Últimos 6 meses
- `long_term` — Todos los tiempos

#### Ejemplo de Request

```
GET /api/spotify/top-artists?limit=5&time_range=short_term
```

#### Ejemplo de Response (200 OK)

```json
{
  "items": [
    {
      "id": "4q3ewBCX7sLwd24euuV69X",
      "name": "Bad Bunny",
      "genres": ["reggaeton", "trap latino"],
      "images": [
        {
          "url": "https://i.scdn.co/image/...",
          "height": 640,
          "width": 640
        }
      ],
      "external_urls": {
        "spotify": "https://open.spotify.com/artist/4q3ewBCX7sLwd24euuV69X"
      },
      "followers": {
        "total": 45000000
      },
      "popularity": 95
    }
  ],
  "total": 50,
  "limit": 5,
  "offset": 0
}
```

#### Errores

| Status | Body | Causa |
|--------|------|-------|
| 401 | `{ "error": "No autorizado" }` | No hay sesión o falta `accessToken` |
| 500 | `{ "error": "Error interno del servidor" }` | Error en la llamada a Spotify |

---

## Top Canciones

### `GET /api/spotify/top-tracks`

Obtiene las canciones más escuchadas del usuario desde la API de Spotify.

**Archivo:** `src/app/api/spotify/top-tracks/route.ts`

**Autenticación:** Requiere sesión de NextAuth con `accessToken` de Spotify.

#### Parámetros de Query

| Parámetro | Tipo | Default | Descripción |
|-----------|------|---------|-------------|
| `limit` | number | `5` | Cantidad de canciones (1-50) |
| `time_range` | string | `"medium_term"` | Período de tiempo |

**Valores de `time_range`:** Igual que top-artists.

#### Ejemplo de Request

```
GET /api/spotify/top-tracks?limit=3&time_range=long_term
```

#### Ejemplo de Response (200 OK)

```json
{
  "items": [
    {
      "id": "7qiZfU4dY1lWllzX7mPBI3",
      "name": "Shape of You",
      "duration_ms": 233713,
      "artists": [
        {
          "id": "6eUKZXaKkcviH0Ku9w2n3V",
          "name": "Ed Sheeran"
        }
      ],
      "album": {
        "id": "3T4tUhGYeRNVUGevb0wThu",
        "name": "÷ (Deluxe)",
        "images": [
          {
            "url": "https://i.scdn.co/image/...",
            "height": 640,
            "width": 640
          }
        ]
      },
      "external_urls": {
        "spotify": "https://open.spotify.com/track/7qiZfU4dY1lWllzX7mPBI3"
      }
    }
  ],
  "total": 50,
  "limit": 3,
  "offset": 0
}
```

#### Errores

| Status | Body | Causa |
|--------|------|-------|
| 401 | `{ "error": "No autorizado" }` | No hay sesión o falta `accessToken` |
| 500 | `{ "error": "Error interno del servidor" }` | Error en la llamada a Spotify |

---

## Consulta a la IA

### `POST /api/askAI`

Envía una consulta al proveedor de IA configurado y devuelve la respuesta.

**Archivo:** `src/app/api/askAI/route.ts`

**Autenticación:** ⚠️ **No requiere autenticación** (debería requerirla).

#### Request

```
POST /api/askAI
Content-Type: application/json
```

Actualmente el endpoint **no recibe body**. La función `askAI()` no acepta parámetros — los prompts están hardcodeados.

#### Ejemplo de Response (200 OK)

La respuesta varía según el proveedor configurado. Ejemplo con Gemini:

```json
{
  "result": "Esta persona es un melómano ecléctico con alma de rockero argentino y corazón rapero. Probablemente creció escuchando Soda Stereo en el auto de sus padres..."
}
```

#### Ejemplo de Response con Error (500)

```json
{
  "error": "Proveedor de IA no soportado"
}
```

#### Errores

| Status | Body | Causa |
|--------|------|-------|
| 500 | `{ "error": "mensaje" }` | Error del proveedor de IA o configuración inválida |

---

## Cómo Se Usan en el Frontend

### Top Artistas (con hook)

```typescript
// src/hooks/useTopArtists.ts
const res = await fetch("/api/spotify/top-artists?limit=10&time_range=short_term");
const data = await res.json();
// data.items → array de artistas
```

### Top Canciones (con useEffect)

```typescript
// src/app/[locale]/(dashboard)/dashboard/data-spotify/top-tracks.tsx
const res = await fetch("/api/spotify/top-tracks?limit=5&time_range=short_term");
const data = await res.json();
// data.items → array de tracks
```

### IA (con click)

```typescript
// src/app/_components/buttonPruebaIA.jsx
const response = await fetch("/api/askAI", { method: "POST" });
const data = await response.json();
// data.result → string con la respuesta de la IA
```

---

## Helpers de Spotify

Las API routes usan funciones helper para llamar a la API de Spotify:

| Función | Archivo | Descripción |
|---------|---------|-------------|
| `getTopArtists(token, limit, timeRange)` | `src/lib/spotify/top-artists/route.ts` | Llama a Spotify `/me/top/artists` |
| `getTopTracks(token, limit, timeRange)` | `src/lib/spotify/top-tracks/route.ts` | Llama a Spotify `/me/top/tracks` |

Ambas usan un helper interno `fetchWithToken` que agrega el header `Authorization: Bearer {token}`.

---

## Páginas Relacionadas

- [Autenticación](./Autenticación) — Cómo se obtiene el access token
- [Sistema de IA](./Sistema-de-IA) — Detalle de cada proveedor de IA
- [Guía de Componentes](./Guía-de-Componentes) — Cómo los componentes consumen estos endpoints
- [Problemas Conocidos](./Problemas-Conocidos) — Issues con los endpoints actuales
