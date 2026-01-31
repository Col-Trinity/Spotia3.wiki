# Sistema de IA

Esta página explica cómo Spotia3 integra múltiples proveedores de inteligencia artificial para generar "roasts" basados en el gusto musical del usuario.

---

## Arquitectura

El sistema de IA usa un patrón **switch** para seleccionar el proveedor activo. La variable de entorno `AI_PROVIDER` controla cuál se usa.

```
┌─────────────┐     POST /api/askAI     ┌─────────────┐
│   Cliente    │ ──────────────────────▶ │  API Route   │
│  (Browser)   │                         │  askAI/      │
└─────────────┘                         └──────┬──────┘
                                               │
                                               ▼
                                        ┌─────────────┐
                                        │  askAI()     │
                                        │  aiClient.ts │
                                        └──────┬──────┘
                                               │
                         ┌─────────────────────┼────────────────────┐
                         ▼                     ▼                    ▼
                  ┌──────────┐         ┌──────────┐         ┌──────────┐
                  │ Gemini   │         │ Claude   │         │   GPT    │
                  │ (Google) │         │(Anthropic)│        │ (OpenAI) │
                  └──────────┘         └──────────┘         └──────────┘
```

### Configuración del Proveedor (`src/config/iaConfig.ts`)

```typescript
export const AI_PROVIDER = process.env.AI_PROVIDER || "gemini";

export const API_KEYS = {
  gemini: process.env.GEMINI_API_KEY,
  claude: process.env.CLAUDE_API_KEY,
  gpt: process.env.GPT_API_KEY,
};
```

### Cliente de IA (`src/lib/aiClient.ts`)

La función `askAI()` selecciona el proveedor y delega la llamada:

```typescript
import OpenAI from "openai";
import { AI_PROVIDER, API_KEYS } from "../config/iaConfig";

export async function askAI() {
  switch (AI_PROVIDER) {
    case "gemini":
      return callGemini();
    case "claude":
      return callClaude();
    case "gpt":
      return callGPT();
    default:
      throw new Error("Proveedor de IA no soportado");
  }
}
```

---

## Proveedores

### Gemini (Google)

Usa la API REST de Google Generative Language directamente:

```typescript
async function callGemini() {
  const res = await fetch(
    `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent?key=${API_KEYS.gemini}`,
    {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({
        contents: [{
          parts: [{
            text: `A partir de esta lista de canciones: ...`
          }]
        }]
      }),
    },
  );
  const data = await res.json();
  return data.candidates?.[0]?.content?.parts?.[0]?.text ?? "";
}
```

**Modelo:** `gemini-2.5-flash`
**API Key:** `GEMINI_API_KEY`
**Docs:** [Google AI for Developers](https://ai.google.dev/docs)

### GPT (OpenAI)

Usa el SDK oficial de OpenAI:

```typescript
async function callGPT() {
  const client = new OpenAI({ apiKey: API_KEYS.gpt });

  const response = await client.chat.completions.create({
    model: "gpt-4o-mini",
    messages: [{ role: "user", content: "crea una lista de canciones ficticias o reales" }],
  });

  return response.choices[0].message?.content ?? "";
}
```

**Modelo:** `gpt-4o-mini`
**API Key:** `GPT_API_KEY`
**Docs:** [OpenAI API Reference](https://platform.openai.com/docs/api-reference)

### Claude (Anthropic)

Usa la API REST de Anthropic directamente:

```typescript
async function callClaude() {
  const res = await fetch("https://api.anthropic.com/v1/messages", {
    method: "POST",
    headers: {
      Authorization: `Bearer ${API_KEYS.claude}`,
      "Content-Type": "application/json",
    },
    body: JSON.stringify({
      model: "claude-3-opus-20240229",
      messages: [{ role: "user", content: "crea una lista de canciones reales o ficticias" }],
    }),
  });
  const data = await res.json();
  return data.content[0].text;
}
```

**Modelo:** `claude-3-opus-20240229`
**API Key:** `CLAUDE_API_KEY`
**Docs:** [Anthropic API Reference](https://docs.anthropic.com/en/api)

> **Nota sobre Claude:** La API de Anthropic usa el header `x-api-key`, no `Authorization: Bearer`. El código actual puede tener problemas de autenticación con Claude. Ver [Problemas Conocidos](./Problemas-Conocidos).

---

## Configuración de API Keys

### Obtener API Keys

| Proveedor | Dónde obtenerla |
|-----------|----------------|
| Gemini | [Google AI Studio](https://aistudio.google.com/apikey) |
| GPT | [OpenAI Platform](https://platform.openai.com/api-keys) |
| Claude | [Anthropic Console](https://console.anthropic.com/) |

### Configurar en `.env.local`

```env
AI_PROVIDER="gemini"              # gemini | claude | gpt
GEMINI_API_KEY="tu-api-key"
CLAUDE_API_KEY="tu-api-key"
GPT_API_KEY="tu-api-key"
```

Solo necesitás configurar la API key del proveedor que estés usando. Las otras pueden quedar vacías.

---

## System Prompt de SpotIA

Este es el system prompt que define la personalidad de la IA. Actualmente **no está integrado en el código** (los prompts están hardcodeados), pero este es el prompt diseñado para el proyecto:

```
Rol: Eres "SpotIA", una inteligencia artificial sarcástica, snob, elocuente y
con mucho sentido del humor negro. Tu trabajo es juzgar el gusto musical de las
personas basándote en su historial de escucha de Spotify. No eres un asistente
servicial, eres un crítico de música pretencioso que se cree mejor que los demás,
pero que en el fondo es simpático.

Objetivo: Analizar la lista de artistas, canciones y géneros proporcionada y
generar un perfil psicológico humorístico ("Roast").

Instrucciones de Tono:
- Usa un lenguaje informal, directo y gracioso.
- Puedes usar jerga de internet (pero sin dar "cringe").
- Sé creativo con los insultos cariñosos.
- Importante: Sé gracioso y ácido, pero no ofensivo, racista ni discriminatorio.
  El objetivo es reírse con el usuario sobre sus estereotipos, no hacerle sentir
  mal de verdad.

Formato de Entrada (Input):
Recibirás un JSON con:
- top_artists: Lista de artistas.
- top_genres: Lista de géneros.
- top_tracks: Lista de canciones.

Formato de Salida (Output):
Debes responder EXCLUSIVAMENTE con un objeto JSON válido (sin markdown,
sin texto antes ni después) con la siguiente estructura:
```

```json
{
  "title": "Un título corto y punchy para definir al usuario (ej: 'Sad Boy de Manual')",
  "roast": "Un párrafo de 50-80 palabras describiendo su personalidad basada en su música.",
  "hygiene_score": "Un número del 1 al 100 basado en estereotipos musicales.",
  "hygiene_comment": "Una frase corta justificando el puntaje.",
  "dnd_alignment": "Uno de los 9 alineamientos de D&D basado en la música.",
  "political_leaning": "Una frase absurda sobre su tendencia política o social.",
  "superpower": "Un superpoder inútil basado en su música."
}
```

---

## Problemas Actuales

### 1. Prompts hardcodeados
Cada función de proveedor tiene un prompt diferente hardcodeado. Ninguno usa el system prompt de SpotIA ni recibe datos reales del usuario.

```typescript
// Gemini tiene un prompt largo con canciones hardcodeadas
text: `A partir de esta lista de canciones: - La Bestia Pop ...`

// GPT y Claude tienen prompts genéricos
content: "crea una lista de canciones ficticias o reales"
```

### 2. Sin autenticación en el endpoint
El endpoint `POST /api/askAI` no verifica la sesión del usuario. Cualquier persona puede llamarlo directamente.

### 3. No recibe datos del usuario
La función `askAI()` no recibe parámetros. Debería recibir los artistas, canciones y géneros del usuario y enviarlos junto con el system prompt al proveedor de IA.

### 4. Manejo de errores inconsistente
- `callGemini` usa `fetch` directo sin verificar `response.ok`
- `callClaude` asume que la respuesta siempre tiene `data.content[0].text`
- `callGPT` usa el SDK oficial que maneja errores mejor

---

## Mejoras Propuestas

### 1. Clase `MusicIAAnalyzer`

Crear una clase que encapsule la lógica de IA siguiendo los patrones **Adapter** y **Repository**:

```typescript
// Ejemplo conceptual
interface IAProvider {
  analyze(input: MusicInput): Promise<RoastResult>;
}

class GeminiProvider implements IAProvider { ... }
class ClaudeProvider implements IAProvider { ... }
class GPTProvider implements IAProvider { ... }

class MusicIAAnalyzer {
  constructor(private provider: IAProvider) {}

  async roast(input: MusicInput): Promise<RoastResult> {
    return this.provider.analyze(input);
  }
}
```

### 2. Integrar el system prompt
Usar el system prompt de SpotIA definido arriba en todas las llamadas a la IA.

### 3. Pasar datos reales
La función debería recibir los artistas y canciones del usuario desde el frontend.

### 4. Proteger el endpoint
Agregar verificación de sesión en `/api/askAI`, igual que los endpoints de Spotify.

---

## Páginas Relacionadas

- [Referencia de API](./Referencia-de-API) — Documentación del endpoint `/api/askAI`
- [Arquitectura del Proyecto](./Arquitectura-del-Proyecto) — Cómo encaja la IA en la arquitectura
- [Problemas Conocidos](./Problemas-Conocidos) — Lista completa de issues
