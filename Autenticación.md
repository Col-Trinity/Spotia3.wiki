# Autenticación

Esta página explica cómo funciona el sistema de autenticación de Spotia3 usando OAuth 2.0 con Spotify y NextAuth.

---

## Conceptos: OAuth 2.0

**OAuth 2.0** es un protocolo que permite a una aplicación acceder a recursos de un usuario en otro servicio (como Spotify) sin necesitar su contraseña.

Términos clave:
- **Resource Owner:** El usuario (dueño de la cuenta de Spotify)
- **Client:** Nuestra aplicación (Spotia3)
- **Authorization Server:** Spotify (quien autoriza)
- **Access Token:** Un string temporal que permite hacer requests a la API de Spotify
- **Refresh Token:** Un string que permite obtener un nuevo Access Token cuando el anterior expira

---

## Flujo de Autenticación

```
┌──────────┐     1. Click "Login con Spotify"      ┌──────────────┐
│  Usuario │ ──────────────────────────────────────▶ │   Spotia3    │
│ (Browser)│                                         │  (Next.js)   │
└──────────┘                                         └──────┬───────┘
     ▲                                                      │
     │  2. Redirige a Spotify                               │
     │     con client_id y scopes                           ▼
     │                                              ┌──────────────┐
     │  3. Usuario autoriza la app                  │   Spotify    │
     └─────────────────────────────────────────────│  Auth Server │
                                                    └──────┬───────┘
                                                           │
     4. Spotify redirige a /api/auth/callback/spotify      │
        con un código de autorización                      │
                                                           ▼
                                                    ┌──────────────┐
     5. NextAuth intercambia el código               │   NextAuth   │
        por access_token y refresh_token             │  (servidor)  │
                                                    └──────┬───────┘
                                                           │
     6. NextAuth guarda los tokens en un JWT               │
        y crea la sesión                                   │
                                                           ▼
                                                    ┌──────────────┐
     7. El usuario es redirigido al dashboard        │  Dashboard   │
        con su sesión activa                         │              │
                                                    └──────────────┘
```

---

## Configuración de NextAuth

La configuración principal está en `src/lib/auth.ts`:

### Scopes de Spotify

Los scopes definen qué permisos pide la aplicación. Spotia3 solicita:

```typescript
const spotifyScopes = [
  'user-read-email',              // Leer email del usuario
  'user-read-private',            // Leer perfil privado
  'user-top-read',                // ⭐ Leer artistas y canciones top
  'user-read-recently-played',    // Leer reproducción reciente
  'playlist-read-private',        // Leer playlists privadas
  'playlist-read-collaborative',  // Leer playlists colaborativas
  'playlist-modify-public',       // Modificar playlists públicas
  'playlist-modify-private',      // Modificar playlists privadas
  'user-library-read',            // Leer biblioteca del usuario
  'streaming',                    // Controlar reproducción
  'user-read-playback-state',     // Leer estado de reproducción
  'user-modify-playback-state',   // Modificar estado de reproducción
].join(' ');
```

> **Nota:** Para la funcionalidad actual (top artistas y canciones), solo se necesitan `user-read-email`, `user-read-private` y `user-top-read`. Los demás scopes están preparados para funcionalidades futuras.

### Adapter de Drizzle

NextAuth usa un adapter para persistir usuarios y sesiones en PostgreSQL:

```typescript
adapter: DrizzleAdapter(db, {
  usersTable: users,
  accountsTable: accounts,
  sessionsTable: sessions,
  verificationTokensTable: verificationTokens,
}) as any,  // El "as any" es necesario por incompatibilidades de tipos
```

---

## Callbacks: JWT y Session

NextAuth usa **JWT strategy** (no database sessions). Los callbacks controlan qué información se guarda en el token y qué se expone en la sesión.

### Callback JWT

Se ejecuta cada vez que se crea o actualiza el token. Guarda los datos de Spotify:

```typescript
async jwt({ token, account, user }) {
  // Primer login — guardar tokens de Spotify
  if (account && user) {
    return {
      ...token,
      accessToken: account.access_token,
      refreshToken: account.refresh_token,
      accessTokenExpires: account.expires_at ? account.expires_at * 1000 : 0,
      provider: account.provider,
      userId: user.id,
    };
  }

  // Token aún válido — devolver sin cambios
  if (Date.now() < (token.accessTokenExpires as number)) {
    return token;
  }

  // Token expirado — intentar refresh
  return refreshAccessToken(token);
}
```

### Callback Session

Controla qué datos del token se exponen al cliente:

```typescript
async session({ session, token }) {
  session.user.id = token.userId as string;
  session.accessToken = token.accessToken as string;  // ⭐ El token de Spotify
  session.provider = token.provider as string;
  session.error = token.error as string | undefined;
  return session;
}
```

---

## Augmentación de Tipos

TypeScript no sabe que la sesión de NextAuth tiene campos custom como `accessToken`. Para que no de errores de tipo, se augmentan los tipos en `src/types/next-auth.d.ts`:

```typescript
import type { DefaultSession } from 'next-auth';

declare module 'next-auth' {
  interface Session {
    accessToken?: string;
    provider?: string;
    error?: string;
    user: {
      id: string;
    } & DefaultSession['user'];
  }
}

declare module 'next-auth/jwt' {
  interface JWT {
    accessToken?: string;
    refreshToken?: string;
    accessTokenExpires?: number;
    provider?: string;
    userId?: string;
    error?: string;
  }
}
```

> **¿Qué es "augmentación de tipos"?** Es la capacidad de TypeScript de extender tipos existentes de librerías externas usando `declare module`. Así le decimos a TypeScript: "el objeto Session también tiene estos campos extra".

---

## Refresh de Tokens

Los access tokens de Spotify expiran (generalmente después de 1 hora). La función `refreshAccessToken` en `src/lib/auth.ts` obtiene uno nuevo automáticamente:

```typescript
async function refreshAccessToken(token) {
  const response = await fetch('https://accounts.spotify.com/api/token', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/x-www-form-urlencoded',
      Authorization: `Basic ${Buffer.from(
        `${process.env.SPOTIFY_CLIENT_ID}:${process.env.SPOTIFY_CLIENT_SECRET}`
      ).toString('base64')}`,
    },
    body: new URLSearchParams({
      grant_type: 'refresh_token',
      refresh_token: token.refreshToken,
    }),
  });

  // Si funciona, devuelve nuevos tokens
  // Si falla, marca token.error = 'RefreshAccessTokenError'
}
```

---

## Problema Conocido: Configuración Duplicada

Actualmente existen **dos configuraciones de NextAuth** en el proyecto:

| Archivo | Scopes | Adapter | Token Refresh |
|---------|--------|---------|---------------|
| `src/lib/auth.ts` | 12 scopes completos | Drizzle ✅ | Sí ✅ |
| `src/app/api/auth/[...nextauth]/route.ts` | 3 scopes básicos | No ❌ | No ❌ |

Las API routes (`top-artists`, `top-tracks`) importan `authOptions` desde el route handler, que tiene la configuración incompleta. Esto causa:
- Menos permisos de los esperados
- No se persisten usuarios en la DB
- Los tokens no se refrescan

**Solución recomendada:** Las API routes deberían importar `authOptions` desde `src/lib/auth.ts` en vez del route handler. Ver [Problemas Conocidos](./Problemas-Conocidos) para más detalle.

---

## Middleware de Protección de Rutas

Actualmente **no existe middleware** para proteger rutas. Cualquier usuario puede acceder a `/es/dashboard` sin estar logueado (aunque no verá datos porque las API routes sí verifican la sesión).

**Mejora sugerida:** Crear `src/middleware.ts` que redirija a `/login` si no hay sesión:

```typescript
// src/middleware.ts (no existe aún — ejemplo de cómo sería)
export { default } from "next-auth/middleware";

export const config = {
  matcher: ["/:locale/dashboard/:path*"],
};
```

---

## Uso en Componentes Cliente

Para acceder a la sesión desde componentes cliente, usar `useSession`:

```typescript
"use client";
import { useSession } from "next-auth/react";

export default function Dashboard() {
  const { data: session, status } = useSession();

  if (status === "loading") return <p>Cargando...</p>;
  if (!session) return <p>No estás logueada</p>;

  return <h1>Bienvenida {session.user?.name}</h1>;
}
```

Para login/logout:
```typescript
import { signIn, signOut } from "next-auth/react";

// Login
signIn("spotify", { callbackUrl: "/es/dashboard" });

// Logout
signOut();
```

---

## Páginas Relacionadas

- [Arquitectura del Proyecto](./Arquitectura-del-Proyecto) — Cómo encaja la auth en la arquitectura general
- [Referencia de API](./Referencia-de-API) — Cómo las API routes usan la sesión
- [Base de Datos](./Base-de-Datos) — Tablas de users, accounts y sessions
- [Problemas Conocidos](./Problemas-Conocidos) — Issue de configuración duplicada
