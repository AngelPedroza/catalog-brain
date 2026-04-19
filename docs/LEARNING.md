# Learning Path — catalog-brain / omar-pedroza-cross-reference-brain

Guía de estudio para entender todas las piezas del proyecto. Orden sugerido.
Tiempo total estimado: ~40-50 horas de estudio activo.

## 1. Fundamentos que das por sentado (refresh opcional)

### TypeScript estricto
- Docs oficiales: https://www.typescriptlang.org/docs/handbook/intro.html
- **Foco:** generics, discriminated unions, `satisfies` operator, types vs interfaces, utility types (`Partial`, `Pick`, `Omit`, `Record`).

### SOLID y diseño orientado a interfaces
- Robert C. Martin — artículos originales: https://blog.cleancoder.com/
- Refresher rápido (15 min): https://www.digitalocean.com/community/conceptual-articles/s-o-l-i-d-the-first-five-principles-of-object-oriented-design
- **Foco:** Dependency Inversion (depender de `ISourceAdapter`, no de `WixSourceAdapter`) y Single Responsibility (cada tool del agente es un archivo).

## 2. Next.js 15 App Router

- Docs oficiales: https://nextjs.org/docs/app
- **Foco mínimo:**
  - Server Components vs Client Components (`'use client'`).
  - Route Handlers (`app/api/*/route.ts`).
  - Streaming responses con `ReadableStream` / `Response`.
  - Server Actions (alternativa a API routes).
- Tutorial práctico: el tutorial interactivo oficial en https://nextjs.org/learn.
- **Solo necesitas** lo esencial para: una página con input, un route handler que stream-ea respuesta, un botón que dispara Server Action.

## 3. Neo4j y Cypher

### Fundamentos
- **Curso gratis Neo4j Fundamentals** (4 h): https://graphacademy.neo4j.com/courses/neo4j-fundamentals/
- **Cypher Fundamentals** (2 h): https://graphacademy.neo4j.com/courses/cypher-fundamentals/
- Cheatsheet Cypher: https://neo4j.com/docs/cypher-cheat-sheet/current/

### Conceptos clave
- Nodos, relaciones, propiedades, labels.
- `MATCH`, `MERGE` (upsert), `CREATE`.
- Patrones: `(a)-[:RELATION]->(b)`.
- `MERGE` vs `CREATE` — fundamental para ingesta idempotente.
- Índices y constraints.

### Para el proyecto
- Cypher Manual: https://neo4j.com/docs/cypher-manual/current/
- Manual enfocado en: constraints (UNIQUE), MERGE, variable-length paths (`-[:CROSS_WITH*1..2]-`).

## 4. Embeddings y búsqueda vectorial en Neo4j

### Conceptual
- **¿Qué es un embedding?** Vector de floats que representa "significado" de un texto. Textos similares semánticamente → vectores cercanos.
- Similaridad: coseno (ángulo) o euclidiana (distancia).
- Dimensiones fijas por modelo (768 para `nomic-embed-text`, 1536 para OpenAI `text-embedding-3-small`).

### Neo4j específico
- **Curso gratis: Introduction to Vector Indexes and Unstructured Data** (2 h, imprescindible):
  https://graphacademy.neo4j.com/courses/llm-vectors-unstructured/
- **Cypher Manual — Vector Indexes** (referencia):
  https://neo4j.com/docs/cypher-manual/current/indexes/semantic-indexes/vector-indexes/
- **Conceptos a dominar:**
  - `CREATE VECTOR INDEX` con `vector.dimensions` y `vector.similarity_function`.
  - Procedure `db.index.vector.queryNodes(indexName, k, queryVector)`.
  - Escritura: `db.create.setNodeVectorProperty(node, propName, vector)`.
  - HNSW (Hierarchical Navigable Small World) — algoritmo interno, no necesitas entenderlo a fondo.

### Hybrid retrieval (Pattern 2)
Combinación vector search + graph traversal en una sola query:

```cypher
CALL db.index.vector.queryNodes('filter_embeddings', 5, $queryVec)
YIELD node AS seed, score
MATCH (seed)-[:CROSS_WITH*1..2]-(equivalent)
RETURN seed, equivalent, score
```

Este patrón es el corazón del `search-by-description` tool.

## 5. LLMs: tool use, structured output, streaming

### Anthropic Claude
- Messages API + tool use: https://docs.claude.com/en/docs/agents-and-tools/tool-use
- **Foco:** cómo definir un tool (name, description, `input_schema`), cómo el modelo emite `tool_use` blocks, cómo respondes con `tool_result`.

### Vercel AI SDK (capa de abstracción)
- Docs: https://ai-sdk.dev/docs/introduction
- **Foco:**
  - `streamText({ model, tools, messages })`.
  - `tool({ parameters: z.object(...), execute: async (args) => ... })`.
  - `useChat` hook en React (cliente).
  - Provider swap: `@ai-sdk/anthropic` vs `ollama-ai-provider`.

### LLMs locales (opcional para empezar)
- Ollama: https://ollama.com/
- Modelos recomendados:
  - `nomic-embed-text` (embeddings, 768 dim, 275 MB).
  - `qwen2.5:14b` (chat + tool use, ~9 GB RAM).
  - `llama3.2:3b` (más ligero, ~2 GB, tool use limitado).

### GraphRAG (conceptual — no implementar todavía)
- **Curso gratis: Neo4j & GenerativeAI Fundamentals** (2 h):
  https://graphacademy.neo4j.com/courses/genai-fundamentals/
- **Curso gratis: Building Knowledge Graphs with LLMs** (para cuando quieras meter Excels caóticos al grafo via LLM):
  https://graphacademy.neo4j.com/courses/llm-knowledge-graph-construction/

## 6. Playwright (scraping)

- Docs oficiales: https://playwright.dev/
- **Foco:**
  - `chromium.launch({ headless: true })` vs `headless: false` para debugging.
  - `page.goto()`, `page.locator()`, `page.waitFor*`.
  - Extracción: `await locator.textContent()`, `await page.content()` (HTML completo).
  - Codegen: `pnpm exec playwright codegen <url>` — graba tus clicks y genera código.
  - Trace viewer para debugging.
- **Lo que necesitas evitar:** `page.waitForTimeout(ms)`. Usa `waitForSelector` o `waitForLoadState` siempre.

## 7. Testing con Vitest

- Docs: https://vitest.dev/guide/
- **Foco:**
  - Fixture-based testing: guardas HTML responses en `tests/fixtures/` y parseas offline.
  - `expect(...).toMatchSnapshot()` — snapshot testing.
  - `vi.mock()` — mock de dependencias (por ejemplo, mock del Neo4j driver en tests del agent).
- **Patrón del proyecto:** nunca tests que hagan red. Siempre fixtures.

## 8. Docker Compose para desarrollo local

- Docs: https://docs.docker.com/compose/
- **Lo mínimo que necesitas:**
  - `docker compose up -d neo4j`.
  - `docker compose down` y `docker compose down -v` (volúmenes).
  - Volúmenes para persistir datos de Neo4j entre reinicios.

## 9. Herramientas del proyecto (familiarización rápida)

- **pnpm** — package manager rápido, usa workspaces si crece: https://pnpm.io/
- **Biome** — lint + format combinado, reemplaza ESLint + Prettier: https://biomejs.dev/
- **tsx** — runtime TS para scripts (no compilación previa): https://tsx.is/
- **Zod** — validación de schemas, clave para tools del agente: https://zod.dev/

## Orden de ejecución recomendado

1. **Semana 1:** Next.js App Router (§2) + Neo4j Fundamentals (§3).
2. **Semana 2:** Cypher Fundamentals + Vector Indexes curso (§3-4).
3. **Semana 3:** Vercel AI SDK + Anthropic tool use (§5).
4. **En paralelo / cuando tengas tiempo:** Playwright (§6), Vitest (§7).
5. **Más adelante, cuando Pattern 1 no alcance:** GraphRAG y ingesta de grafos (§5 GraphRAG).
