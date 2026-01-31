# 🎵 Spotia3 Wiki

Bienvenido a la wiki de **Spotia3**, una aplicación full-stack que integra la API de Spotify con inteligencia artificial para analizar y "roastear" el gusto musical de los usuarios.

## Navegación Rápida

| Página | Descripción |
|--------|-------------|
| [Primeros Pasos](./Primeros-Pasos) | Clonar, instalar, configurar y correr el proyecto |
| [Arquitectura del Proyecto](./Arquitectura-del-Proyecto) | Estructura de carpetas, flujo de datos y sistema de rutas |
| [Autenticación](./Autenticación) | OAuth 2.0 con Spotify, NextAuth, JWT y sesiones |
| [Base de Datos](./Base-de-Datos) | PostgreSQL con Drizzle ORM, esquema y migraciones |
| [Sistema de IA](./Sistema-de-IA) | Proveedores de IA (Gemini/Claude/GPT) y system prompt |
| [Referencia de API](./Referencia-de-API) | Endpoints documentados con ejemplos de request/response |
| [Guía de Componentes](./Guía-de-Componentes) | Componentes, hooks y páginas del frontend |
| [Guía y Lineamientos](./Guía-y-lineamiento) | Convenciones de código, naming y seguridad |
| [Flujo de Trabajo Git](./Flujo-de-Trabajo-Git) | Branches, commits, PRs y workflow del equipo |
| [Problemas Conocidos](./Problemas-Conocidos) | Issues identificados y mejoras pendientes |

## Tech Stack

| Tecnología | Versión | Uso |
|------------|---------|-----|
| [Next.js](https://nextjs.org/) | 16 | Framework full-stack (App Router) |
| [React](https://react.dev/) | 19 | UI |
| [TypeScript](https://www.typescriptlang.org/) | 5 | Tipado estático |
| [Tailwind CSS](https://tailwindcss.com/) | 4 | Estilos |
| [NextAuth](https://next-auth.js.org/) | 4 | Autenticación OAuth |
| [Drizzle ORM](https://orm.drizzle.team/) | 0.45 | ORM para PostgreSQL |
| [PostgreSQL](https://www.postgresql.org/) | - | Base de datos |
| [OpenAI SDK](https://github.com/openai/openai-node) | 6 | Cliente de IA (multi-proveedor) |
| [React Query](https://tanstack.com/query/latest) | 5 | Manejo de estado async (instalado, aún no usado) |
| [Zod](https://zod.dev/) | 4 | Validación de esquemas |
| [Lucide React](https://lucide.dev/) | - | Íconos |

## Enlaces Externos

- [Repositorio en GitHub](https://github.com/gianella12/Spotia3)
- [Spotify Web API Docs](https://developer.spotify.com/documentation/web-api)
- [Spotify Developer Dashboard](https://developer.spotify.com/dashboard)
- [NextAuth.js Docs](https://next-auth.js.org/getting-started/introduction)
- [Drizzle ORM Docs](https://orm.drizzle.team/docs/overview)
- [Next.js App Router Docs](https://nextjs.org/docs/app)
