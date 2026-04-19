# Technical Plan — catalog-brain / omar-pedroza-cross-reference-brain

## Contexto y motivación

Sistema de inteligencia de catálogo para distribución B2B de filtros y lubricantes.
Reemplaza el proyecto anterior `filterts_dataset` (abandonado, stack obsoleto).

**Problema que resuelve:**
1. Cross-references entre marcas viven en Excels, webs de fabricantes, y la cabeza de empleados senior.
2. Sales teams pierden horas buscando equivalencias manualmente.
3. Conocimiento tácito se pierde cuando empleados se retiran.

**Solución:**
- Grafo Neo4j con todos los filtros y sus relaciones `CROSS_WITH`.
- Ingesta automatizada desde sitios (scrapers) y Excels de proveedores (LLM-normalize).
- Validación por expertos via UI (capturar conocimiento tácito).
- UI conversacional: vendedor pregunta en español, LLM consulta el grafo con tools, responde.

## Decisiones técnicas (locked)

| Decisión | Elección |
|---|---|
| Stack | Full TypeScript end-to-end |
| Repos | Bootstrap simultáneo privado + público desde día 1 |
| DB | Neo4j 5.13+ via Docker Compose (vector index nativo) |
| Frontend | Next.js 15 App Router + React 19 |
| LLM | Vercel AI SDK con provider swap (Anthropic default, Ollama opcional) |
| Embeddings | `nomic-embed-text` via Ollama (768 dim, local, gratis) para empezar |
| Scraping | Playwright-node (sitios JS) + fetch + Cheerio (sitios estáticos) |
| Patrón NL | Tool-use sobre grafo (Pattern 1) MVP; vector + graph expansion (Pattern 2) cuando queries difusas lo pidan |
| Package manager | pnpm |
| Principio guía | SOLID en ambos repos — interfaces idénticas, implementaciones divergen según sensitividad |

## Arquitectura SOLID

SOLID aplicado al proyecto identifica **4 interfaces núcleo** que viven en ambos repos idénticas. Las implementaciones se dividen: genéricas en ambos, sensibles solo en privado.

| Interface | Responsabilidad (SRP) | Implementaciones públicas | Implementaciones solo en privado |
|---|---|---|---|
| `ISourceAdapter` | Traer filtros crudos de una fuente | `SyntheticSourceAdapter` | `WixSourceAdapter`, `DonaldsonSourceAdapter`, `FleetguardFeedAdapter`, etc. |
| `IGraphRepository` | CRUD + queries sobre el grafo | `Neo4jGraphRepository` | (idéntica) |
| `ILLMProvider` | Generar respuestas + tool calls | `AnthropicProvider`, `OllamaProvider` | (idéntica) |
| `IEmbeddingProvider` | Texto → vector | `OllamaEmbeddingProvider`, `OpenAIEmbeddingProvider` | (idéntica) |

**Contratos base** (en `lib/*/types.ts`):

```typescript
interface ISourceAdapter {
  readonly sourceName: string
  fetch(references: string[]): AsyncIterator<ScrapedFilter>
  getMetadata(): SourceMetadata
}

interface IGraphRepository {
  upsertFilter(filter: Filter): Promise<void>
  findCrossReferences(ref: string, producer?: string): Promise<Filter[]>
  findByVector(embedding: number[], k: number): Promise<FilterMatch[]>
}

interface ILLMProvider {
  streamChat(messages: Message[], tools: Tool[]): AsyncIterable<ChatChunk>
}

interface IEmbeddingProvider {
  embed(text: string): Promise<number[]>
  embedMany(texts: string[]): Promise<number[][]>
}
```

**Principios aplicados:**

- **Single Responsibility:** cada tool del agente (`find-cross-references.ts`, `find-by-producer.ts`, `find-by-specs.ts`) es un archivo. Cada pipeline de ingesta (Excel, LLM-normalize) separado.
- **Open/Closed:** añadir un nuevo fabricante = nuevo archivo en `lib/sources/` que implementa `ISourceAdapter`, cero modificaciones al agente o al grafo.
- **Liskov:** `SyntheticSourceAdapter` es substituible por `WixSourceAdapter` sin cambios en el código que los consume.
- **Interface Segregation:** `ISourceAdapter` solo expone `fetch()` y `getMetadata()` — no mezcla responsabilidades de scraping con ingesta de Excel.
- **Dependency Inversion:** `lib/agent/executor.ts` depende de `IGraphRepository` y `ILLMProvider`, nunca de `Neo4jGraphRepository` o `AnthropicProvider` directamente.

**Regla de oro de sync:** interfaces idénticas en ambos repos. Implementaciones sensibles (`WixSourceAdapter`, `DonaldsonSourceAdapter`) solo en privado.

## Estructura de directorios

```
<repo>/
├── app/                                    # Next.js routes (server components por default)
│   ├── layout.tsx
│   ├── page.tsx                            # UI conversacional principal
│   ├── api/
│   │   └── chat/route.ts                   # POST /api/chat — handler NL streaming
│   ├── globals.css
│   └── (admin)/                            # route group opcional
│       └── ingest/page.tsx                 # UI para subir Excels de proveedores
├── components/                             # React components (diseñados en Claude Design)
│   ├── chat/
│   │   ├── ChatPanel.tsx
│   │   ├── MessageList.tsx
│   │   └── InputBar.tsx
│   └── ui/                                 # shadcn/ui o similares
├── lib/                                    # Server-side / lógica compartida
│   ├── agent/
│   │   ├── types.ts                        # IAgentTool, IToolResult
│   │   ├── tools/
│   │   │   ├── find-cross-references.ts
│   │   │   ├── find-by-producer.ts
│   │   │   ├── find-by-specs.ts
│   │   │   ├── search-by-description.ts    # vector search (Pattern 2, fase posterior)
│   │   │   └── index.ts                    # registry
│   │   ├── executor.ts                     # dispatch tool_use → repository
│   │   ├── prompt.ts                       # system prompt español
│   │   └── providers/                      # implementaciones ILLMProvider
│   │       ├── types.ts                    # ILLMProvider
│   │       ├── anthropic.ts
│   │       └── ollama.ts
│   ├── graph/
│   │   ├── types.ts                        # IGraphRepository
│   │   ├── neo4j-repository.ts             # implementación concreta
│   │   ├── schema.ts                       # constraints + índices
│   │   ├── client.ts                       # driver singleton
│   │   └── queries/
│   │       ├── cross-references.ts
│   │       ├── filters.ts
│   │       └── index.ts
│   ├── sources/
│   │   ├── types.ts                        # ISourceAdapter
│   │   ├── synthetic-adapter.ts            # público + privado
│   │   ├── wix-adapter.ts                  # SOLO privado
│   │   └── donaldson-adapter.ts            # SOLO privado
│   ├── ingest/
│   │   ├── types.ts                        # IIngestPipeline
│   │   ├── excel-pipeline.ts
│   │   └── llm-normalizer.ts               # Claude normaliza Excels caóticos
│   └── embeddings/
│       ├── types.ts                        # IEmbeddingProvider
│       ├── ollama-provider.ts
│       └── openai-provider.ts
├── scripts/                                # CLI entry points (ejecutados con tsx)
│   ├── seed-synthetic.ts
│   ├── scrape-wix.ts                       # SOLO privado
│   ├── scrape-donaldson.ts                 # SOLO privado
│   ├── ingest-excel.ts
│   └── sync-to-public.ts                   # SOLO privado
├── tests/
│   ├── fixtures/                           # HTML snapshots, Excels de prueba
│   └── unit/
│       ├── agent/
│       ├── graph/
│       └── sources/
├── data/
│   ├── real/                               # SOLO privado, gitignored
│   ├── synthetic/                          # público, committed
│   └── cache/                              # gitignored en ambos
├── docs/
│   ├── LEARNING.md                         # currículo de estudio
│   └── TECHNICAL_PLAN.md                   # este archivo
├── public/                                 # Next.js static assets
├── docker-compose.yml
├── .env.example
├── .env.local                              # gitignored
├── .gitignore
├── biome.json
├── next.config.ts
├── package.json
├── pnpm-lock.yaml
├── tsconfig.json
├── vitest.config.ts
└── README.md
```

## Flujo de una pregunta en lenguaje natural

```
Usuario escribe "¿qué cruza con WIX 57746?"
      ↓
app/page.tsx (useChat hook)
      ↓
POST /api/chat
      ↓
app/api/chat/route.ts
      ↓
streamText({
  model: anthropicProvider | ollamaProvider,
  tools: [findCrossReferences, findByProducer, ...],
  messages
})
      ↓
Claude emite tool_use: findCrossReferences({ref: "57746", producer: "WIX"})
      ↓
executor.ts dispatch → Neo4jGraphRepository.findCrossReferences(...)
      ↓
Cypher: MATCH (:Filter {reference: $ref, producer: $prod})-[:CROSS_WITH*1..2]-(cross) RETURN cross
      ↓
Resultado → de vuelta a Claude como tool_result
      ↓
Claude genera respuesta en español con los cruces
      ↓
Stream back al UI
```

## Scraping strategy

- **Corre localmente** desde la PC del usuario (IP residencial colombiana). Donaldson bloquea 403 desde IPs comerciales.
- **Idempotente**: `MERGE (f:Filter {reference, producer})` — re-correr el scraper no duplica.
- **Metadata temporal**: cada nodo lleva `last_scraped_at` para priorizar re-scrape.
- **HTML fixtures offline**: tests parsean fixtures, cero red.
- **Respeto al sitio**: rate limit ~1 req/s, User-Agent identificable.
- **Legado**: el repo privado tiene `legacy/scrapers-reference` branch con el código Python original del proyecto `filterts_dataset`. Para consultar: `git switch legacy/scrapers-reference`.

## Sync strategy (privado → público)

`scripts/sync-to-public.ts` en repo privado. Allowlist explícita:

**Copia:** `app/`, `lib/agent/`, `lib/graph/`, `lib/ingest/`, `lib/embeddings/`, `lib/sources/types.ts`, `lib/sources/synthetic-adapter.ts`, `scripts/seed-synthetic.ts`, `components/`, `tests/unit/` (excepto tests de scrapers reales), `docs/`, `docker-compose.yml`, `package.json` (sin deps sitio-específicas), `README.md` público.

**Excluye:** `lib/sources/*-adapter.ts` excepto synthetic, `scripts/scrape-*.ts`, `scripts/sync-to-public.ts`, `data/real/`, fixtures con nombres de fabricantes reales.

**Safety guard:** antes de escribir al working tree del público, grep por keywords sensibles (nombres de fabricantes proprietarios, nombre del negocio, email personal). Aborta si hay match.

## Pre-work: preguntas para la conversación con papá

1. ¿Qué fabricantes nos dan acceso directo a datos (feeds, portal, API)?
   → Estratifica adapters: feed es barato y confiable, scrape es caro y frágil.
2. ¿Existen Excels históricos con cruces acumulados?
   → Semilla inicial del grafo sin depender de scraping.
3. ¿Cuáles 3-5 fabricantes priorizar?
   → Foco del MVP en lugar de intentar cubrir todo.
4. ¿Qué equivalencias no documentadas conoces tú o el equipo?
   → Conocimiento tácito, razón de existir del producto.
5. ¿Quiénes usan la UI: solo vendedores, también clientes finales?
   → Define auth y UX.

## Roadmap por fases

### Fase 0 — Pre-work (offline)
- Conversación con papá.
- Recolectar Excels históricos.

### Fase 1 — Bootstrap repos (DONE en commit inicial)
- Repo privado renombrado de `filterts_dataset`, legacy preservado en branch `legacy/scrapers-reference`.
- Repo público `catalog-brain` creado.
- Docs iniciales (este archivo + LEARNING.md) en ambos.

### Fase 2 — Scaffolding Next.js + interfaces
- `pnpm create next-app@latest .`
- Instalar deps: `next`, `react`, `ai`, `@ai-sdk/anthropic`, `ollama-ai-provider`, `neo4j-driver`, `playwright`, `cheerio`, `exceljs`, `papaparse`, `zod`, `vitest`, `tsx`, `@biomejs/biome`.
- Escribir las 4 interfaces núcleo.
- Implementar `Neo4jGraphRepository`, `AnthropicProvider`, `OllamaEmbeddingProvider`, `SyntheticSourceAdapter`.
- Docker Compose arriba, schema + vector index creados.

### Fase 3 — Primera rebanada end-to-end

> **Checkpoint de frontend:** antes de los componentes React (paso 4+), salir a Claude Design en claude.ai para generar las pantallas del UI conversacional y la admin de ingesta. Volver con los componentes listos para integrar.

1. `scripts/seed-synthetic.ts` genera ~50 filtros + ~100 cross-references con embeddings.
2. 3 tools mínimas: `find-cross-references`, `find-by-producer`, `get-filter-details`.
3. `app/api/chat/route.ts` con `streamText` de Vercel AI SDK.
4. **→ Ir a Claude Design** a generar componentes de chat + layout.
5. Pegar componentes en `components/chat/` y `components/ui/`, ajustar imports.
6. `app/page.tsx` integra los componentes con `useChat` de `ai/react`.
7. Smoke test manual: pregunta en español → respuesta con datos sintéticos.

### Fase 4 — Primer scraper real (solo privado)
1. Investigar URL actual de WIX (DevTools Network tab en `wixfilters.com`).
2. Implementar `WixSourceAdapter` con Playwright + HTML fixtures.
3. Tests offline con Vitest.
4. Upsert idempotente al grafo.
5. CLI: `pnpm scrape:wix --refs <lista>`.

### Fase 5 — Sync script y primera publicación pública
1. `scripts/sync-to-public.ts` con allowlist explícita.
2. Safety guard: grep por keywords sensibles.
3. Primer sync manual, revisar diff antes de push.
4. Publicar README público con screenshots del demo.

## Verificación

### Después de Fase 3 (ambos repos):

```bash
docker compose up -d neo4j
curl -f http://localhost:7474 || echo "FAIL: Neo4j no responde"

pnpm install
pnpm exec playwright install chromium    # solo privado

pnpm tsx scripts/seed-synthetic.ts
# En Neo4j Browser: MATCH (n:Filter) RETURN count(n) → ~50

pnpm test                                 # tests offline, cero red

pnpm dev
# localhost:3000 → "¿qué equivalencias tiene FAKE-REF-001?"
# Esperado: respuesta streaming en español con referencias del grafo
```

### Después de Fase 4 (privado):

```bash
pnpm tsx scripts/scrape-wix.ts --refs <refs-reales>
# Neo4j: nuevos nodos con producer="WIX", last_scraped_at poblado
# UI: pregunta con referencia real → responde con datos scrapeados
```

### Después de Fase 5 (sync):

```bash
pnpm tsx scripts/sync-to-public.ts
cd ../catalog-brain
git status                                # revisar diff manualmente
pnpm install && pnpm tsx scripts/seed-synthetic.ts && pnpm dev
# Demo público funcional con datos sintéticos
```
