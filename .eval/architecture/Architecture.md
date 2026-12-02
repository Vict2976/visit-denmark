# Architecture

A TanStack Start travel-guide application with SSR routing, Supabase authentication and persistence, reusable React UI, and AI chat and trip-planning features powered by OpenRouter and retrieval over travel knowledge. Project-level configuration covers Vite deployment, Vitest, ESLint, and Drizzle; the Drizzle schema is currently a blank placeholder.

## Modules

| module | summary | AI |
| --- | --- | --- |
| `(root)` | Configures the build and deployment toolchain, linting, testing, and Drizzle migrations. | — |
| `drizzle` | Contains the currently blank Drizzle schema placeholder. | — |
| `src` | Sets up the TanStack router and Start server runtime, including middleware and SSR error handling. | — |
| `src/components` | Provides reusable Radix-based UI primitives, site layout components, and AI chat interface elements. | [AI] |
| `src/hooks` | Provides responsive viewport detection and Supabase session tracking hooks. | — |
| `src/integrations` | Supplies Supabase schema types, server-function auth attachment, and cron request authentication. | — |
| `src/lib` | Implements AI chat and trip-planning services, OpenRouter access, RAG retrieval, travel data, and shared utilities. | [AI] |
| `src/routes` | Defines travel-guide pages, authentication and protected AI experiences, and the chat API endpoint. | [AI] |
| `src/test` | Tests route matching, currency calculations, and knowledge retrieval, with browser test setup. | — |

## Module dependencies

```mermaid
graph LR
  m0["(root)"] --> m1["drizzle"]
  m0["(root)"] --> m2["src"]
  m0["(root)"] --> m8["src/test"]
  m2["src"] --> m7["src/routes"]
  m2["src"] --> m5["src/integrations"]
  m2["src"] --> m6["src/lib"]
  m7["src/routes"] --> m3["src/components"]
  m7["src/routes"] --> m6["src/lib"]
  m7["src/routes"] --> m5["src/integrations"]
  m3["src/components"] --> m4["src/hooks"]
  m3["src/components"] --> m6["src/lib"]
  m4["src/hooks"] --> m5["src/integrations"]
  m6["src/lib"] --> m5["src/integrations"]
  m8["src/test"] --> m2["src"]
  m8["src/test"] --> m6["src/lib"]
```

_`[AI]` marks modules with AI/LLM touchpoints (prompt files, model API calls, agent logic)._
