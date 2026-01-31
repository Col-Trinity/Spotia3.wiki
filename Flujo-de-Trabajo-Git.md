# Flujo de Trabajo Git

Esta página define el workflow de Git para el equipo de Spotia3: cómo crear branches, commits, PRs y resolver conflictos.

---

## Estrategia de Branches

```
main ─────────────────────────────────────────────────── (producción)
  │                          ▲
  ├── feat/top-tracks ───────┤  (PR + merge)
  │                          │
  ├── fix/token-refresh ─────┤
  │                          │
  └── feat/ai-roast ─────────┘
```

- **`main`** — Branch principal. Siempre debe funcionar. No se commitea directo.
- **Feature branches** — Se crean desde `main` para cada tarea.

### Naming de branches

```
feat/nombre-descriptivo       — Nueva funcionalidad
fix/nombre-descriptivo        — Corrección de bug
refactor/nombre-descriptivo   — Reestructuración sin cambiar funcionalidad
docs/nombre-descriptivo       — Solo documentación
style/nombre-descriptivo      — Solo cambios de formato/estilo
```

Ejemplos reales del proyecto:
```
feat/play-list
feat/ai-integration
fix/duplicate-auth-config
UI                            # ⚠️ Evitar nombres genéricos como este
```

---

## Workflow Completo

### 1. Actualizar `main`

Antes de empezar cualquier tarea, asegurarse de tener la última versión:

```bash
git checkout main
git pull origin main
```

### 2. Crear branch

```bash
git checkout -b feat/nombre-de-la-tarea
```

### 3. Hacer cambios y commits

Trabajar en la tarea, haciendo commits pequeños y frecuentes:

```bash
git add archivo1.ts archivo2.tsx
git commit -m "feat: agregar componente TrackCard"
```

> **Importante:** Commitear archivos específicos, no `git add .` que puede incluir archivos sensibles.

### 4. Push al remoto

```bash
# Primera vez (crea el branch en GitHub)
git push -u origin feat/nombre-de-la-tarea

# Siguientes veces
git push
```

### 5. Crear Pull Request

Ir a GitHub y crear un PR desde tu branch hacia `main`.

### 6. Code Review

Al menos un miembro del equipo debe revisar el PR. Buscar:
- ¿Funciona correctamente?
- ¿Sigue las convenciones del proyecto?
- ¿No hay `console.log` ni código muerto?
- ¿Los tipos de TypeScript son correctos?

### 7. Merge

Una vez aprobado, hacer **Squash and Merge** o **Merge** desde GitHub.

### 8. Limpiar

```bash
git checkout main
git pull origin main
git branch -d feat/nombre-de-la-tarea  # Borrar branch local
```

---

## Formato de Commits

### Estructura

```
tipo: descripción breve en minúscula

[cuerpo opcional — explicar por qué, no qué]
```

### Tipos de commit

| Tipo | Uso | Ejemplo |
|------|-----|---------|
| `feat` | Nueva funcionalidad | `feat: agregar endpoint de top tracks` |
| `fix` | Corrección de bug | `fix: corregir refresh de token expirado` |
| `refactor` | Reestructuración | `refactor: extraer lógica de fetch a helper` |
| `docs` | Documentación | `docs: actualizar wiki con guía de IA` |
| `style` | Formato/estilos | `style: aplicar formato a componentes` |
| `chore` | Tareas de mantenimiento | `chore: actualizar dependencias` |

### Buenas prácticas

```bash
# ✅ Bien — descriptivo y conciso
git commit -m "feat: agregar hook useTopArtists para obtener artistas"
git commit -m "fix: manejar error cuando Spotify devuelve 401"
git commit -m "refactor: mover authOptions a src/lib/auth.ts"

# ❌ Mal — vago o genérico
git commit -m "cambios"
git commit -m "fix bug"
git commit -m "wip"
git commit -m "asdasd"
```

---

## Resolver Conflictos

Cuando tu branch tiene conflictos con `main`:

### Opción 1: Merge (recomendada para principiantes)

```bash
# Estando en tu branch
git checkout feat/mi-tarea
git merge main
```

Si hay conflictos, Git marca los archivos afectados:

```
<<<<<<< HEAD
// Tu código
=======
// Código de main
>>>>>>> main
```

Resolver manualmente, luego:

```bash
git add archivo-resuelto.ts
git commit -m "fix: resolver conflictos con main"
```

### Opción 2: Rebase (más limpio pero más avanzado)

```bash
git checkout feat/mi-tarea
git rebase main
```

Si hay conflictos, resolverlos y continuar:

```bash
git add archivo-resuelto.ts
git rebase --continue
```

> ⚠️ **Después de rebase**, necesitás force push:
> ```bash
> git push --force-with-lease
> ```

---

## Template de Pull Request

Al crear un PR en GitHub, usar esta estructura:

```markdown
## Descripción
Breve descripción de qué hace este PR y por qué.

## Cambios
- Agregar componente TrackCard
- Crear endpoint /api/spotify/top-tracks
- Agregar tipo Track

## Screenshots (si aplica)
[Captura de pantalla del cambio visual]

## Checklist
- [ ] Probé localmente y funciona
- [ ] No hay console.log innecesarios
- [ ] Los archivos .tsx tienen tipos correctos
- [ ] No incluyo archivos .env ni credenciales
- [ ] Corrí npm run lint sin errores
```

---

## Checklist Antes de Hacer Push

Antes de pushear tu branch, verificar:

- [ ] **`npm run lint`** pasa sin errores
- [ ] **`npm run build`** compila correctamente
- [ ] **Probé la funcionalidad** en `http://localhost:3000`
- [ ] **No hay `console.log`** en código de producción
- [ ] **No hay archivos `.env`** en el commit (`git status` para verificar)
- [ ] **Los imports usan `@/src/...`** (path alias)
- [ ] **Los archivos nuevos con JSX son `.tsx`**, no `.jsx`
- [ ] **Los commits tienen formato correcto** (`feat:`, `fix:`, etc.)

---

## Comandos Git Útiles

```bash
# Ver estado de cambios
git status

# Ver diferencias antes de commitear
git diff

# Ver historial de commits
git log --oneline -10

# Deshacer cambios en un archivo (antes de commit)
git checkout -- archivo.ts

# Deshacer el último commit (manteniendo los cambios)
git reset --soft HEAD~1

# Ver branches locales
git branch

# Ver branches remotos
git branch -r

# Borrar branch local ya mergeado
git branch -d nombre-del-branch
```

---

## Páginas Relacionadas

- [Guía y Lineamientos](./Guía-y-lineamiento) — Convenciones de código
- [Primeros Pasos](./Primeros-Pasos) — Clonar y configurar el proyecto
