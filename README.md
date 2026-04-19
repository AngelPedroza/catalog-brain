# catalog-brain

> Agentic system that turns messy B2B product catalogs into queryable knowledge graphs, capturing tacit expert knowledge that proprietary cross-reference tables don't contain.

**Status:** 🚧 Active development

## The Problem

In B2B industries like automotive parts, lubricants, and industrial components, finding cross-references between brands is critical for sales. Manufacturer-provided cross-reference tables cover the obvious cases. But experienced distributors know dozens of **undocumented equivalences** based on years of field experience — knowledge that lives only in their heads and dies when they retire.

Meanwhile, sales teams work with:
- Excel files from each supplier in different formats
- Websites that need scraping
- VLOOKUP chains that break when formats change
- No way to query in natural language

## The Approach

`catalog-brain` is an agentic framework that:

1. **Ingests heterogeneous data** (CSVs, Excels, scraped web pages) without a fixed schema — an LLM normalizes on ingestion.
2. **Builds a knowledge graph** (Neo4j) of parts, equivalences, and relationships, with native vector indexes for semantic search.
3. **Captures tacit knowledge** through an expert-in-the-loop UI where senior staff validate or add undocumented equivalences.
4. **Answers natural language queries** via an agent (Claude + tool use) that translates questions into graph traversals and hybrid vector+graph retrieval.
5. **Serves non-technical users** through a conversational interface in Spanish designed for sales teams, not engineers.

## Stack

- **Frontend:** Next.js 15 App Router + React 19
- **Language:** TypeScript end-to-end
- **Graph + vectors:** Neo4j 5.13+ with native vector indexes
- **Agent:** Vercel AI SDK with provider swap (Anthropic / Ollama)
- **Embeddings:** `nomic-embed-text` via Ollama (local, 768 dim)
- **Scraping (pluggable):** Playwright-node + Cheerio
- **Testing:** Vitest with HTML fixture snapshots
- **Tooling:** pnpm, Biome, tsx

## SOLID architecture

Four core interfaces decouple the system from specific sources/providers:

| Interface | Role |
|---|---|
| `ISourceAdapter` | Fetch raw filter data from any source (scraper, feed, Excel) |
| `IGraphRepository` | CRUD + queries over the graph |
| `ILLMProvider` | Generate chat responses with tool use |
| `IEmbeddingProvider` | Text → vector |

Adding a new manufacturer = new file implementing `ISourceAdapter`. No changes to the agent or graph layer.

## Running the demo

(Instructions will be added as the MVP lands.)

```bash
docker compose up -d neo4j
pnpm install
pnpm tsx scripts/seed-synthetic.ts   # populates graph with ~50 synthetic filters
pnpm dev                              # localhost:3000
```

Then ask the UI: *"¿qué equivalencias tiene FAKE-REF-001?"*

## Roadmap

- [x] Repo structure, docs, SOLID interface contracts
- [ ] Next.js scaffolding + Neo4j integration
- [ ] Synthetic dataset seeder
- [ ] Core agent with 3 tools (cross-references, filter-by-producer, filter-details)
- [ ] Conversational UI (designed in Claude Design)
- [ ] Expert validation workflow
- [ ] Vector search (semantic queries by description)
- [ ] Public demo deployed

See [`docs/TECHNICAL_PLAN.md`](docs/TECHNICAL_PLAN.md) for the full plan and [`docs/LEARNING.md`](docs/LEARNING.md) for the learning path behind this project.

## Why this exists

Built originally for my father's filter and lubricant distribution business in Colombia, where decades of expert cross-reference knowledge existed only in spreadsheets and memory. Released open-source because every B2B distributor has this same problem.

## License

MIT — see [LICENSE](LICENSE).

## Author

[Angel Pedroza](https://github.com/AngelPedroza) — AI Engineer focused on agentic systems, LLM infrastructure, and production-grade tool use.
