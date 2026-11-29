# Paper Atlas

A search engine for AI research papers that shows its math.

Type a question in plain English and Paper Atlas finds the arXiv papers that are actually about it,
even when they use different words. Every paper is a dot on an interactive map, LLM summaries are
checked against the paper's own text, and every result shows the numbers behind it: similarity
scores, token counts, latency and cost.

Built in public, one episode at a time, with **no LangChain or agent frameworks**. Every piece is
written by hand so the theory stays visible.

## Status
🚧 Episode 1 in progress.

## Episodes
Each episode is a git tag, so you can check out any stage: `git checkout ep04-pgvector`.

| Ep | Title | Tag |
|---|---|---|
| 0 | I'm building an AI paper search engine from scratch | `ep00-plan` |
| 1 | Search 500 papers with 20 lines of NumPy | `ep01-numpy-search` |
| 2 | Why your text costs money: tokens & chunking | `ep02-tokens-chunks` |
| 3 | Fetching 10,000 papers without getting banned | `ep03-async-ingest` |
| 4 | Vectors inside Postgres | `ep04-pgvector` |
| 5 | Turning a notebook into a real service | `ep05-api` |
| 6 | How an LLM actually writes JSON | `ep06-analysis` |
| 7 | Ask the papers (and why answers get worse with more context) | `ep07-ask` |
| 8 | Every AI paper on one map | `ep08-atlas` |
| 9 | Which setup is actually best? I measured it. | `ep09-eval` |
| 10 | Ship it, then try to break it | `ep10-ship` |

## Run it locally
Requires [uv](https://docs.astral.sh/uv/).

```bash
uv sync
uv run pytest
```

More steps (Postgres, the worker, the web UI) arrive with the episodes that add them.

## Layout
```
src/atlas/
  core/       config, logging
  db/         models, repositories, migrations
  ingest/     arXiv client, PDF parsing, chunker, pipeline
  embed/      Embedder protocol, local + hosted models
  llm/        LLM client, paper analysis, grounded answers
  search/     retriever, context packer
  atlas_map/  PCA, projection, clustering
  api/        FastAPI routes, schemas, middleware
  web/        templates + static files for the map UI
notebooks/    the from-scratch math (cosine, BPE, attention, PCA)
eval/         queries, relevance labels, experiment runner, REPORT.md
tests/        unit, integration, fakes
```
