# Guía de Componentes

Documentación de todos los componentes, hooks y páginas del frontend de Spotia3.

---

## Estructura de Componentes

```
src/app/
├── _components/                    # Componentes reutilizables
│   ├── buttonPruebaIA.jsx          # Botón para probar la IA
│   ├── cardArtist.jsx              # Card de artista
│   └── trackCard.tsx               # Card de canción
├── [locale]/(dashboard)/dashboard/
│   ├── page.tsx                    # Página del dashboard
│   ├── layout.tsx                  # Layout del dashboard
│   └── data-spotify/
│       ├── top-artist.tsx          # Lista de artistas top
│       └── top-tracks.tsx          # Lista de canciones top
└── [locale]/(auth)/login/
    └── page.tsx                    # Página de login
```

---

## Componentes Reutilizables

### `TrackCard`

**Archivo:** `src/app/_components/trackCard.tsx`

Muestra una canción con nombre, artistas, duración y link a Spotify.

#### Props

```typescript
interface Props {
  track: Track;  // importado desde @/src/types/track
}
```

Donde `Track` es:
```typescript
interface Track {
  id: string;
  name: string;
  duration_ms: number;
  artists: { id: string; name: string }[];
  album: {
    id: string;
    name: string;
    images: { url: string; height?: number; width?: number }[];
  };
  external_urls: { spotify: string };
}
```

#### Código

```tsx
import { Track } from "@/src/types/track";
import { ExternalLink } from "lucide-react";

export function TrackCard({ track }: { track: Track }) {
  function formatearDuracion(ms: number) {
    const minutos = Math.floor(ms / 60000);
    const segundos = Math.floor((ms % 60000) / 1000);
    return `${minutos}:${segundos.toString().padStart(2, "0")}`;
  }

  return (
    <div className="flex items-center gap-4 px-4 py-3 rounded-lg hover:bg-white/5 transition group">
      <div className="flex-1 overflow-hidden">
        <h3 className="text-white font-medium truncate">{track.name}</h3>
        <p className="text-sm text-gray-400 truncate">
          {track.artists.map(a => a.name).join(", ")}
        </p>
      </div>
      <span className="text-sm text-gray-400">{formatearDuracion(track.duration_ms)}</span>
      <div className="flex items-center gap-4 opacity-0 group-hover:opacity-100 transition">
        <a href={track.external_urls.spotify} target="_blank" rel="noopener noreferrer"
           className="text-green-500 hover:text-green-400" title="Abrir en Spotify">
          <ExternalLink size={18} />
        </a>
      </div>
    </div>
  );
}
```

#### Uso

```tsx
<TrackCard track={track} />
```

#### Notas
- Es el único componente reutilizable que usa **TypeScript** (`.tsx`)
- Usa `lucide-react` para el ícono de link externo
- Tiene un efecto hover que muestra el link a Spotify

---

### `CardArtist`

**Archivo:** `src/app/_components/cardArtist.jsx`

Muestra un artista con nombre, géneros y link a Spotify.

#### Props

```javascript
// Sin tipado (archivo .jsx)
{ artist }
```

Se espera un objeto `Artist`:
```typescript
type Artist = {
  id: string;
  name: string;
  images: { url: string }[];
  genres: string[];
  external_urls: { spotify: string };
  followers: { total: number };
  popularity: number;
};
```

#### Código

```jsx
export function CardArtist({ artist }) {
  return (
    <div className="flex mt-4 flex-col items-center p-4 rounded-lg shadow-md w-full bg-black">
      <div key={artist.id} className="flex flex-col items-center justify-center">
        <h3 className="text-lg font-semibold">{artist.name}</h3>
        <p className="text-sm text-gray-600">{artist.genres.join(", ")}</p>
        <a href={artist.external_urls.spotify} target="_blank"
           className="text-green-500 mt-2">
          Ver en Spotify
        </a>
      </div>
    </div>
  );
}
```

#### Mejoras sugeridas
- Convertir a `.tsx` y tipar las props
- Mostrar la imagen del artista (`artist.images[0]?.url`)
- Agregar `rel="noopener noreferrer"` al link externo
- Quitar el `key` del div interno (el `key` debe ir en el componente padre al mapear)

---

### `ButtonPruebaIA`

**Archivo:** `src/app/_components/buttonPruebaIA.jsx`

Botón para probar la integración con IA. Al hacer click, llama a `/api/askAI` y muestra la respuesta.

#### Código

```jsx
"use client";
import { useState } from "react";

export default function ButtonPruebaIA() {
  const [responseIa, setResponseIa] = useState();

  const handelClick = async () => {
    const response = await fetch("/api/askAI", { method: "POST" });
    const data = await response.json();
    setResponseIa(data.result);
  };

  console.log(responseIa);  // ⚠️ console.log en producción

  return (
    <div>
      <button onClick={handelClick}>Ask AI</button>
      {responseIa && <h2>{responseIa}</h2>}
    </div>
  );
}
```

#### Mejoras sugeridas
- Convertir a `.tsx` y tipar el estado: `useState<string | null>(null)`
- Corregir typo: `handelClick` → `handleClick`
- Eliminar `console.log(responseIa)`
- Agregar estado de loading
- Manejar errores de la API
- No verificar la respuesta con `response.ok` antes de parsear JSON

---

## Componentes de Datos

### `TopArtist`

**Archivo:** `src/app/[locale]/(dashboard)/dashboard/data-spotify/top-artist.tsx`

Lista los artistas más escuchados del usuario. Usa el hook `useTopArtists`.

```tsx
"use client";
import { CardArtist } from "@/src/app/_components/cardArtist";
import { useTopArtists } from "@/src/hooks/useTopArtists";

export function TopArtist() {
  const { artists, loading, error } = useTopArtists();

  if (loading) return <p>Cargando artistas...</p>;
  if (error) return <p>{error}</p>;

  return (
    <div className="flex flex-col items-center justify-center">
      <h1 className="text-2xl font-bold mb-6">
        Tus artistas recientemente escuchados
      </h1>
      <div className="grid grid-cols-1 sm:grid-cols-2 gap-4 w-full max-w-4xl">
        {artists.map((artist) => (
          <CardArtist key={artist.id} artist={artist} />
        ))}
      </div>
    </div>
  );
}
```

### `TopTracks`

**Archivo:** `src/app/[locale]/(dashboard)/dashboard/data-spotify/top-tracks.tsx`

Lista las canciones más escuchadas. Usa `useEffect` directamente (no tiene hook extraído).

```tsx
"use client";
import { useState, useEffect } from "react";
import { TrackCard } from "@/src/app/_components/trackCard";
import { Track } from "@/src/types/track";

export function TopTracks() {
  const [playList, setPlayList] = useState<Track[]>([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    async function fetchTrackList() {
      try {
        const res = await fetch("/api/spotify/top-tracks?limit=5&time_range=short_term");
        if (!res.ok) throw new Error(`Error fetching play list: ${res.statusText}`);
        const data = await res.json();
        setPlayList(data.items);
      } catch (err) {
        setError(`No se pudieron cargar las canciones: ${err}`);
      } finally {
        setLoading(false);
      }
    }
    fetchTrackList();
  }, []);

  if (loading) return <p>Cargando canciones...</p>;
  if (error) return <p>{error}</p>;

  return (
    <div className="max-w-3xl mx-auto flex flex-col gap-1">
      <h2 className="text-2xl font-bold mb-2 mt-4 flex justify-center items-center">
        Canciones que más te representan en este período
      </h2>
      {playList.map((track: Track) => (
        <TrackCard key={track.id} track={track} />
      ))}
    </div>
  );
}
```

#### Mejora sugerida
Extraer un hook `useTopTracks` similar a `useTopArtists` para mantener consistencia.

---

## Custom Hooks

### `useTopArtists`

**Archivo:** `src/hooks/useTopArtists.ts`

Hook que obtiene los artistas top del usuario autenticado.

```typescript
"use client";
import { useState, useEffect } from "react";
import { Artist } from "@/src/types/spotify";

export function useTopArtists() {
  const [artists, setArtists] = useState<Artist[]>([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState("");

  useEffect(() => {
    async function fetchTopArtists() {
      try {
        const res = await fetch("/api/spotify/top-artists?limit=10&time_range=short_term");
        if (!res.ok) throw new Error(`Error fetching top artists: ${res.statusText}`);
        const data = await res.json();
        setArtists(data.items);
      } catch (err) {
        setError(`No se pudieron cargar los artistas: ${err}`);
      } finally {
        setLoading(false);
      }
    }
    fetchTopArtists();
  }, []);

  return { artists, loading, error };
}
```

#### Retorno

| Propiedad | Tipo | Descripción |
|-----------|------|-------------|
| `artists` | `Artist[]` | Array de artistas (vacío mientras carga) |
| `loading` | `boolean` | `true` mientras se hace el fetch |
| `error` | `string` | Mensaje de error (vacío si no hay error) |

#### Mejoras sugeridas
- Aceptar parámetros (`limit`, `time_range`) en vez de tenerlos hardcodeados
- Considerar migrar a **React Query** (`@tanstack/react-query`) que ya está instalado — manejaría caching, refetch y estados automáticamente

---

## Páginas

### Dashboard

**Archivo:** `src/app/[locale]/(dashboard)/dashboard/page.tsx`

Página principal después del login. Muestra artistas top, canciones top y el botón de IA.

```tsx
"use client";
import ButtonPruebaIA from "@/src/app/_components/buttonPruebaIA";
import { useSession } from "next-auth/react";
import { TopArtist } from "./data-spotify/top-artist";
import { TopTracks } from "./data-spotify/top-tracks";

export default function Dashboard() {
  const { data: session, status } = useSession();

  if (status === "loading") return <p>Cargando...</p>;
  if (!session) return <p>No estás logueada</p>;

  return (
    <div>
      <div className="flex flex-col items-end">
        <h1>Bienvenida {session.user?.name}</h1>
        <p>{session.user?.email}</p>
      </div>
      <TopArtist />
      <TopTracks />
      <div>
        <h1>resouesta ia</h1>
        <ButtonPruebaIA />
      </div>
    </div>
  );
}
```

### Login

**Archivo:** `src/app/[locale]/(auth)/login/page.tsx`

Página de inicio de sesión con botón de Spotify.

```tsx
'use client';
import { signIn } from 'next-auth/react';

export default function LoginPage() {
  const locale = 'es'; // Hardcodeado

  const handleLogin = (provider: string) => {
    signIn(provider, { callbackUrl: `/${locale}/dashboard` });
  };

  return (
    <div className="flex min-h-screen items-center justify-center ...">
      <button onClick={() => handleLogin('spotify')} className="w-full">
        {/* SVG de Spotify */}
        signInWith
      </button>
    </div>
  );
}
```

---

## Tipos Definidos

### `Artist` (`src/types/spotify.ts`)

```typescript
export type Artist = {
  id: string;
  name: string;
  images: { url: string }[];
  genres: string[];
  external_urls: { spotify: string };
  followers: { total: number };
  popularity: number;
};
```

### `Track` (`src/types/track.ts`)

```typescript
export interface Track {
  id: string;
  name: string;
  duration_ms: number;
  artists: { id: string; name: string }[];
  album: {
    id: string;
    name: string;
    images: { url: string; height?: number; width?: number }[];
  };
  external_urls: { spotify: string };
}
```

---

## Páginas Relacionadas

- [Arquitectura del Proyecto](./Arquitectura-del-Proyecto) — Estructura general de la app
- [Referencia de API](./Referencia-de-API) — Endpoints que consumen estos componentes
- [Guía y Lineamientos](./Guía-y-lineamiento) — Convenciones de naming y TypeScript
- [Problemas Conocidos](./Problemas-Conocidos) — Issues identificados en componentes
