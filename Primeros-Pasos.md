# Primeros Pasos

Guía paso a paso para configurar el proyecto Spotia3 en tu máquina local.

---

## Requisitos Previos

- [Node.js](https://nodejs.org/) v18 o superior
- [npm](https://www.npmjs.com/) (viene con Node.js)
- [Git](https://git-scm.com/)
- [PostgreSQL](https://www.postgresql.org/) (local o en la nube)

---

## 1. Clonar el Repositorio

```bash
git clone https://github.com/gianella12/Spotia3.git
cd Spotia3
```

## 2. Instalar Dependencias

```bash
npm install
```

---

## 3. Configurar PostgreSQL

### Opción A: PostgreSQL Local

1. Instalar PostgreSQL:
   - **Mac:** `brew install postgresql@16 && brew services start postgresql@16`
   - **Ubuntu/Debian:** `sudo apt install postgresql`
   - **Windows:** Descargar de [postgresql.org](https://www.postgresql.org/download/)

2. Crear la base de datos:
```bash
psql -U postgres
CREATE DATABASE spotia3;
\q
```

3. Tu `DATABASE_URL` será algo como:
```
postgresql://postgres:tu_contraseña@localhost:5432/spotia3
```

### Opción B: Neon (PostgreSQL en la nube, gratis)

1. Crear cuenta en [neon.tech](https://neon.tech/)
2. Crear un nuevo proyecto
3. Copiar el connection string que te da Neon — ese es tu `DATABASE_URL`

---

## 4. Configurar Spotify Developer

1. Ir al [Spotify Developer Dashboard](https://developer.spotify.com/dashboard)
2. Crear una nueva aplicación
3. En la configuración de la app, agregar **Redirect URI**:
   ```
   http://localhost:3000/api/auth/callback/spotify
   ```
4. Copiar el **Client ID** y **Client Secret**

> **Importante:** El Redirect URI debe coincidir exactamente. Si usas un puerto diferente al 3000, cambiarlo.

---

## 5. Configurar Variables de Entorno

Copiar el archivo de ejemplo:
```bash
cp .env.example .env.local
```

Editar `.env.local` con tus valores:

```env
# NextAuth
NEXTAUTH_URL="http://localhost:3000"
NEXTAUTH_SECRET="un-secreto-largo-y-aleatorio"

# Spotify
SPOTIFY_CLIENT_ID="tu-client-id-de-spotify"
SPOTIFY_CLIENT_SECRET="tu-client-secret-de-spotify"

# Base de datos
DATABASE_URL="postgresql://usuario:contraseña@host:5432/spotia3"

# IA (elegir uno)
AI_PROVIDER="gemini"
GEMINI_API_KEY="tu-api-key-de-gemini"
CLAUDE_API_KEY=""
GPT_API_KEY=""
```

### Generar NEXTAUTH_SECRET

Se necesita un string aleatorio y seguro. Opciones para generarlo:

```bash
# Opción 1: OpenSSL
openssl rand -base64 32

# Opción 2: Node.js
node -e "console.log(require('crypto').randomBytes(32).toString('base64'))"
```

Copiar el resultado y pegarlo como valor de `NEXTAUTH_SECRET`.

---

## 6. Ejecutar Migraciones de Base de Datos

Esto crea las tablas necesarias en tu base de datos:

```bash
# Opción 1: Push directo (recomendado en desarrollo)
npx drizzle-kit push

# Opción 2: Generar y ejecutar migraciones
npx drizzle-kit generate
npx drizzle-kit migrate
```

Para verificar que las tablas se crearon correctamente, podés usar Drizzle Studio:

```bash
npx drizzle-kit studio
```

Esto abre una interfaz web en `https://local.drizzle.studio` donde podés ver las tablas.

---

## 7. Iniciar el Servidor de Desarrollo

```bash
npm run dev
```

La aplicación estará disponible en `http://localhost:3000`.

---

## 8. Verificar que Todo Funciona

1. Abrir `http://localhost:3000`
2. Hacer click en "Iniciar sesión"
3. Autorizar con tu cuenta de Spotify
4. Deberías ver el dashboard con tus artistas y canciones top

---

## Troubleshooting

### "NEXTAUTH_SECRET is not set"
- Verificar que existe `.env.local` en la raíz del proyecto
- Verificar que `NEXTAUTH_SECRET` tiene un valor

### "Invalid redirect_uri"
- Ir al [Spotify Dashboard](https://developer.spotify.com/dashboard)
- Verificar que el Redirect URI es exactamente `http://localhost:3000/api/auth/callback/spotify`

### "DATABASE_URL is not set" o error de conexión
- Verificar que PostgreSQL está corriendo
- Verificar que el `DATABASE_URL` en `.env.local` es correcto
- Si usás Neon, verificar que el connection string incluye `?sslmode=require`

### "Error fetching top artists" después de login
- El token de Spotify puede haber expirado. Cerrar sesión y volver a iniciar
- Verificar que la cuenta de Spotify tiene historial de escucha

### La migración falla
- Verificar que la base de datos existe
- Verificar que el usuario tiene permisos para crear tablas
- Probar con `npx drizzle-kit push` que es más permisivo que `migrate`

---

## Comandos Útiles

| Comando | Descripción |
|---------|-------------|
| `npm run dev` | Servidor de desarrollo |
| `npm run build` | Build de producción |
| `npm run lint` | Correr ESLint |
| `npx drizzle-kit generate` | Generar migraciones desde el esquema |
| `npx drizzle-kit push` | Pushear esquema directo a la DB |
| `npx drizzle-kit migrate` | Ejecutar migraciones pendientes |
| `npx drizzle-kit studio` | Abrir Drizzle Studio (UI para la DB) |

---

## Páginas Relacionadas

- [Arquitectura del Proyecto](./Arquitectura-del-Proyecto) — Entender la estructura del código
- [Base de Datos](./Base-de-Datos) — Más detalle sobre el esquema y Drizzle ORM
- [Autenticación](./Autenticación) — Cómo funciona el login con Spotify
