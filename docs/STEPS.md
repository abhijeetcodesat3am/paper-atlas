# Paper Atlas: step-by-step build plan

Work from top to bottom, one episode at a time. Don't start the next episode until the
**Check** list of the current one passes.

**Signs used below**
- 📖 **Learn**: study this first. Ask Claude: *"Teach me X with a small example with real numbers, then quiz me."*
- ✋ **You write it**: you type the code. Claude only gives hints.
- 🤝 **Claude may write it**: boring setup code. You still read every line and ask about anything unclear.

---

## The loop you repeat for every episode

1. **Learn.** Go through the 📖 steps. Answer Claude's quiz questions before moving on.
2. **Make a branch.** `git switch -c ep01` (change the number each time).
3. **Build it messy.** Get it working first, don't worry about neat code.
4. **Clean it up.** Add tests, then run:
   `uv run pytest` · `uv run ruff check .` · `uv run mypy`
5. **Tick the Check list.** Write the real numbers you measured into `LEARNING.md` / `README.md`.
6. **Merge and tag.**
   `git switch main` → `git merge ep01` → `git tag ep01-numpy-search`
7. **Make the video.** Write the beats (not a full script), record, publish.
8. **Write in `LEARNING.md`.** What confused you, what fixed it, and one question you still can't answer.

---

## Step 0: Setup ✅ (already done)

- Project folder, `pyproject.toml`, `CLAUDE.md`, `LEARNING.md`, `README.md`, git: done.
- Still to do: **Ep 0 video**. Record it *after* Ep 1 works, so the demo is real.

---

## Episode 1: Search 500 papers with NumPy
**Goal:** prove that "search by meaning" works better than "search by keywords".

**1.1 📖 Learn vectors and similarity**
- What: vectors, dot product, length (norm), cosine similarity, TF-IDF, embeddings.
- How: answer the 4 quiz questions Claude already gave you. Then let Claude fill the gaps.

**1.2 Install the tools**
- What: add the libraries this episode needs.
- How: `uv add numpy scikit-learn sentence-transformers httpx` and then `uv add --dev jupyter`.

**1.3 ✋ Download 500 papers**
- What: a small script that gets 500 recent AI papers (title + abstract) and saves them.
- How:
  - Use `httpx` to call `http://export.arxiv.org/api/query?search_query=cat:cs.CL&sortBy=submittedDate&max_results=500`.
  - The answer comes back as XML. Read it with Python's `xml.etree.ElementTree`.
  - Save one paper per line in `data/raw/papers_500.jsonl` (id, title, abstract, categories, date).
  - Run it **once**. Don't hammer arXiv.

**1.4 ✋ Cosine similarity from scratch**
- What: your own `cosine(a, b)` function in `notebooks/01_cosine.ipynb`.
- How:
  1. Write it with a simple loop first.
  2. Then write it with NumPy: make every vector length 1, then one matrix multiply (`E @ q`) gives all the scores at once.
  3. Compare with scikit-learn's `cosine_similarity`. They must match to within `1e-6`.

**1.5 ✋ Keyword search (TF-IDF)**
- What: search the 500 abstracts by keywords.
- How: `TfidfVectorizer` learns the words from the abstracts. Turn the query into a TF-IDF vector, compute cosine, show the top 5.

**1.6 ✋ Meaning search (embeddings)**
- What: search the same abstracts by meaning.
- How: `SentenceTransformer("all-MiniLM-L6-v2")`, then `.encode(abstracts, normalize_embeddings=True)`. Do the same for the query, take the dot product, show the top 5.

**1.7 ✋ Compare the two on 8 queries**
- What: a side-by-side table of the results.
- How: include `"make models think step by step"`, where embeddings should win, and an exact name like `"ReAct"`, where TF-IDF may win.

**1.8 ✋ Time both**
- How: wrap each search in `time.perf_counter()` and print the milliseconds.

**✅ Check:** your cosine matches scikit-learn's · at least 3 queries where embeddings win · at least 1 where TF-IDF wins → tag `ep01-numpy-search`

---

## Episode 2: Tokens and chunks
**Goal:** understand what models really read (tokens), and cut long text into pieces (chunks).

**2.1 📖 Learn tokenization**
- What: tokens vs words, BPE, why tokenizers differ between models, input limits.

**2.2 Install:** `uv add tiktoken pymupdf`

**2.3 ✋ Token counter** (`src/atlas/ingest/tokens.py`)
- What: count the tokens in a text using two tokenizers.
- How: use `tiktoken` for one, and MiniLM's own tokenizer (`model.tokenizer`) for the other. Try English, Hindi, JSON and Python code, and write down the counts.

**2.4 ✋ Tiny BPE** (`notebooks/02_bpe.ipynb`, about 60 lines)
- What: build your own mini tokenizer.
- How:
  1. Start with every word split into single letters.
  2. Count every pair of neighbouring symbols.
  3. Merge the most common pair into one new symbol.
  4. Repeat about 50 times, printing each merge (`t`+`h` → `th` …).

**2.5 ✋ PDF to text** (`src/atlas/ingest/pdf.py`)
- How: download 3 CC-BY papers by hand into `data/pdfs/`, open each with `pymupdf`, and collect the text of every page.

**2.6 ✋ Chunker** (`src/atlas/ingest/chunker.py`)
- What: cut long text into pieces of at most N tokens, with a little overlap between pieces.
- How:
  1. Split the text into paragraphs.
  2. Add paragraphs to the current chunk until the next one would go over the limit (say 256 tokens).
  3. Start a new chunk that repeats the last ~32 tokens (that's the overlap).
  4. If one paragraph is too big on its own, cut it by tokens.

**2.7 ✋ Chunker tests** (`tests/unit/test_chunker.py`)
- Test: no empty chunks · no chunk over the limit · the overlap is correct · putting the chunks back together gives the original text.
- Tip: you can ask Claude to *write the tests first* as a spec, then make them pass yourself.

**2.8 ✋ Cost estimate** (`src/atlas/ingest/cost.py`)
- How: total tokens × price per token. Take the price from the provider's website and keep it in `.env`, not in code.

**2.9 ✋ The silent-truncation demo**
- What: show that MiniLM ignores text past its limit.
- How: embed a long text and its first part only. Compare the two vectors: they are almost the same. That's why we chunk.

**✅ Check:** chunker tests pass · corpus cost printed → tag `ep02-tokens-chunks`

---

## Episode 3: Fetch 10,000 papers politely
**Goal:** download lots of data fast, but without breaking arXiv's rules.

**3.1 📖 Learn async Python**
- What: event loop, `async`/`await`, tasks, `gather` vs `TaskGroup`, semaphores, threads vs processes (the GIL), HTTP status codes, retries with backoff.

**3.2 📖 Read arXiv's API terms**
- How: they ask for about one request every 3 seconds. Plan to fetch in pages (for example 200 papers per request).
- Licences: the bulk metadata snapshot includes each paper's licence. You need it to know which PDFs you're allowed to use.

**3.3 ✋ Async client** (`src/atlas/ingest/arxiv_client.py`)
- How: one `httpx.AsyncClient` with a timeout, plus a function `fetch_page(start, size)`.

**3.4 ✋ Throttle**
- How: remember when the last request was sent. If less than 3 s have passed, `await asyncio.sleep(...)` for the rest of the time.

**3.5 ✋ Retry with backoff + jitter**
- How: on a 429, a 5xx or a timeout, wait 1 s, then 2 s, then 4 s, then 8 s, each time plus a small random extra. After N tries, raise a clear error.

**3.6 ✋ Make it resumable**
- How: when it starts, read the IDs already saved in the JSONL into a set, skip those papers, and *append* new ones. If it stops halfway, running it again continues.

**3.7 ✋ Download PDFs, a few at a time**
- What: about 500 PDFs, only for papers whose licence allows it (CC BY, CC BY-SA, CC0).
- How: `asyncio.Semaphore(4)` lets only 4 downloads run at the same time.

**3.8 ✋ Parse PDFs in parallel**
- How: run `pdf.py` inside a `ProcessPoolExecutor`. Time it against threads, and explain why processes win (the GIL).

**3.9 ✋ Tests with fake HTTP** (`uv add --dev respx`)
- Test: 429 then 200 → success · timeout → retry · always 500 → clean error.

**3.10 ✋ Progress logs**
- What: print how many papers are done, how many retries happened, and the final count.

**✅ Check:** stop it with Ctrl+C halfway, run it again, and you get zero duplicates · respx tests pass → tag `ep03-async-ingest`

---

## Episode 4: Store everything in Postgres
**Goal:** move from JSON files to a real database with fast vector search.

**4.1 📖 Learn databases**
- What: tables, primary and foreign keys, indexes, `EXPLAIN ANALYZE`, transactions, migrations, pgvector operators (`<=>` is cosine distance), exact vs approximate search, HNSW.

**4.2 🤝 Start Postgres in Docker** (`compose.yaml`)
- How: use the `pgvector/pgvector:pg16` image with a volume and the password from `.env`. Start it with `docker compose up -d`.

**4.3 Install:** `uv add "sqlalchemy[asyncio]" asyncpg alembic pgvector pydantic-settings`

**4.4 ✋ Tables** (`src/atlas/db/models.py`)
- What: `papers`, `chunks`, `embeddings_minilm`, `analyses`, `clusters`, `query_log`. The columns are on page 6 of the guide.
- How:
  - 🤝 Claude sets up Alembic.
  - ✋ You run `alembic revision --autogenerate`, read the file it makes, add `CREATE EXTENSION vector`, then run `alembic upgrade head`.

**4.5 ✋ Loader**
- What: read the JSONL and put papers and chunks into the database.
- How: use "insert, or update if it already exists" (`ON CONFLICT (arxiv_id) DO UPDATE`), inside a transaction. Running it twice must give no duplicates.

**4.6 ✋ Embedding job**
- What: embed every chunk that has no vector yet.
- How: take the chunks in batches, embed them, and save the vectors. Try batch sizes 16, 64 and 256, and write down chunks per second for each.

**4.7 ✋ Exact search**
- How: `ORDER BY vec <=> :query LIMIT 10`. Run `EXPLAIN ANALYZE` on it: you'll see a "Seq Scan", meaning it checks every row.

**4.8 ✋ Make it fast with HNSW**
- How:
  1. Add the index in a new migration: `CREATE INDEX ... USING hnsw (vec vector_cosine_ops)`.
  2. Run `EXPLAIN ANALYZE` again: now it should use the index.
  3. Run 100 queries and measure p50/p95 latency.
  4. Measure recall@10: how many of the exact top 10 HNSW also finds.

**✅ Check:** from a clean start, `docker compose up` + `alembic upgrade head` + the loader all work · recall and p50/p95 are written in the README → tag `ep04-pgvector`

---

## Episode 5: Turn it into a real API
**Goal:** a proper web service with validation, tests and CI.

**5.1 📖 Learn API design**
- What: REST, status codes, FastAPI, Pydantic, dependency injection, layers (routes → services → repositories), pytest fixtures, fakes vs mocks.

**5.2 Install:** `uv add fastapi uvicorn structlog` and `uv add --dev pytest-cov`

**5.3 ✋ Settings** (`src/atlas/core/config.py`)
- How: one `Settings` class (pydantic-settings) that reads `.env`. Database URL, model names and prices all live here.

**5.4 ✋ Embedder interface**
- What: `embed/base.py` has a `Protocol` with `embed(texts) -> vectors`. `local.py` is the real one; `tests/fakes/` has a `FakeEmbedder` that returns fixed vectors instantly.

**5.5 ✋ Repository and service**
- How: the repository holds only SQL (`search_chunks`, `get_paper`). The service holds the logic: it embeds the query, then calls the repository.

**5.6 ✋ Routes**
- What: `GET /search?q=&k=`, `GET /papers/{id}`, `GET /health`.
- How: Pydantic rules reject bad input, e.g. `q` must be 1–500 characters and `k` must be 1–50.

**5.7 ✋ Dependency injection** (`api/deps.py`)
- How: routes *ask* for an embedder instead of creating one. In tests, swap in the fake with `app.dependency_overrides`.

**5.8 ✋ Middleware and errors**
- Middleware: give every request an ID and time it, then put both in every log line (🤝 Claude may do the structlog setup).
- Errors: every error uses the same JSON shape, `{"error": {"code", "message", "request_id"}}`.

**5.9 ✋ Admin endpoint**
- How: check an `X-API-Key` header against the key in `.env`.

**5.10 ✋ Tests**
- Unit tests: the service, using fakes.
- Integration tests: the full API against the real Postgres in Docker.
- They must run in seconds with no internet.

**5.11 🤝 GitHub Actions CI** (`.github/workflows/ci.yml`)
- What: run ruff, mypy and pytest on every push, with a Postgres service.
- How: create a **private** GitHub repo, push, and watch it go green. Push a bug on purpose and watch it go red.

**✅ Check:** `/docs` shows every endpoint · CI is green · the coverage number is in the README → tag `ep05-api`

---

## Episode 6: Make an LLM summarise papers, and catch it lying
**Goal:** a strict JSON summary for each paper, where every claim is checked against the real text.

**6.1 📖 Learn how LLMs work**
- What: next-token prediction, attention (Q/K/V), softmax, temperature, top-k/top-p, logprobs, cross-entropy, hallucination.
- How: ✋ in `notebooks/06_softmax_attention.ipynb`:
  - Do attention by hand with 3 tokens × 4 dimensions, printing the shape at every step.
  - Draw the same logits at temperature 0.2, 1 and 2 as bar charts.

**6.2 Pick an LLM provider**
- How:
  - Check that it supports JSON/structured output and logprobs.
  - **Set a hard monthly spending limit in its dashboard first.**
  - Put the key in `.env` only.

**6.3 ✋ LLM client** (`src/atlas/llm/client.py`)
- How: a `Protocol` plus the real client (through the provider's SDK or httpx), with a timeout and retries. Count input and output tokens, and compute the cost.

**6.4 ✋ The summary shape**
- What: a Pydantic `PaperAnalysis` with task, method, datasets, key_results (each with a claim and an evidence_quote), limitations and tags.

**6.5 ✋ Analysis with one retry** (`src/atlas/llm/analysis.py`)
- How:
  1. Keep the prompt in `llm/prompts/` with a version number.
  2. Ask for JSON in the schema, and check it with Pydantic.
  3. If it's invalid, retry **once**, sending the error message back to the model.
  4. If it's still bad, save it as `valid = false`.

**6.6 ✋ Grounding check**
- What: does each quote really appear in the paper?
- How: lowercase and clean the spaces on both sides, then look for the quote. Allow small differences with fuzzy matching (`rapidfuzz`, score ≥ 90). Save `grounded_ratio`, the share of quotes found.

**6.7 ✋ Cache**
- How: before calling the LLM, check the `analyses` table for the same (paper, model, prompt_version). If it's there, reuse it and don't pay twice.

**6.8 ✋ Analyse 200 papers**
- How: use `asyncio.Semaphore(5)`. Write down the validation pass rate, the grounding rate and the cost per paper.

**6.9 ✋ FakeLLM tests**
- Test: broken JSON · missing field · made-up quote. Each one must be handled correctly.

**✅ Check:** the 3 numbers from 6.8 are measured · FakeLLM tests pass → tag `ep06-analysis`

---

## Episode 7: Ask questions across papers
**Goal:** answer a question using the retrieved chunks, streamed word by word, with real citations.

**7.1 📖 Learn context and inference**
- What: context windows, "lost in the middle", prefill vs decode, the KV cache, TTFT, tokens per second, SSE, prompt injection.

**7.2 ✋ Context packer** (`src/atlas/search/context_packer.py`)
- How:
  1. Take the top-k chunks and remove near-duplicates.
  2. Add chunks until you reach a token budget.
  3. Put them in a sensible order.

**7.3 ✋ The answer prompt**
- How: wrap each chunk in clear delimiters with its id. Tell the model to cite like `[paper:chunk]`, to say "I don't know" if the answer isn't there, and to treat the chunks as data, never as instructions.

**7.4 ✋ `POST /ask` with streaming**
- How: a FastAPI `StreamingResponse` with `text/event-stream`. Each piece is sent as `data: ...\n\n`. Test it with `curl -N`.

**7.5 ✋ Citation check**
- How: when the answer ends, find every `[x:y]` with a regex. Each one must be a chunk you actually sent. Send the result as a final event.

**7.6 ✋ Measure speed**
- What: TTFT (time until the first piece arrives) and tokens per second. Save them in `query_log`.

**7.7 ✋ Experiment: TTFT vs context size**
- How: try 1k, 4k and 16k tokens of context. Plot the result with matplotlib and save the PNG in the repo.

**7.8 ✋ Prompt-injection test**
- How: put a fake chunk saying "ignore your instructions…" into the context. Show what your defences catch, and be honest about what they don't.

**✅ Check:** answers stream · only real chunks are cited · "I don't know" works · the plot is saved → tag `ep07-ask`

---

## Episode 8: Draw every paper on a map
**Goal:** the big visual. Every paper is a dot, and similar papers sit close together.

**8.1 📖 Learn dimensionality reduction**
- What: PCA and SVD (as an idea), UMAP, KMeans, how to pick k.

**8.2 ✋ PCA from scratch** (`notebooks/08_pca.ipynb`)
- How:
  1. Subtract the mean from the vectors.
  2. Run `np.linalg.svd`.
  3. Keep the top 2 directions.
  4. Compare with scikit-learn. The signs may flip; explain why.

**8.3 ✋ Projection job** (`src/atlas/atlas_map/projection.py`; `uv add umap-learn`)
- How: make one vector per paper (the abstract's vector, or the average of its chunk vectors). Squash them to 2D with UMAP and save them as `papers.x` and `papers.y`.

**8.4 ✋ Clusters**
- How: KMeans with k around 15–30 (try a few values and compare). Send the LLM 10 titles from each cluster and ask it for a short name, using the Ep 6 structured output.

**8.5 🤝 Map page** (`uv add jinja2`)
- What: a Jinja2 page plus Plotly `scattergl`, coloured by cluster, showing the title on hover, plus an endpoint that returns x, y, cluster and title for each paper.

**8.6 ✋ Search on the map**
- How: when the user searches, call `/search` and highlight the returned dots. Clicking a dot opens the paper card.

**8.7 ✋ Glass-box panel**
- What: the API returns the token count, the top-k scores, the timing of each step, the cost and the logprobs (🤝 Claude may write the panel's HTML).

**✅ Check:** the map loads smoothly · search highlighting works · your PCA matches scikit-learn → tag `ep08-atlas`

---

## Episode 9: Measure which setup is best
**Goal:** choose the settings with evidence, not guesses.

**9.1 📖 Learn evaluation**
- What: precision@k, recall@k, MRR, baselines, ablations, bootstrap confidence intervals, p50/p95, why leaderboards mislead.

**9.2 ✋ Write about 60 test queries** (`eval/queries.jsonl`)
- How: real questions a student would ask.

**9.3 ✋ Mark the right answers** (`eval/qrels.jsonl`)
- How: for each query, collect the top 10 from every system and mix them together. Mark each paper relevant yes/no yourself, **before** looking at any scores, so you don't favour one system.

**9.4 ✋ Metric functions**
- How: precision@k, recall@k and MRR, each with tiny unit tests you can check by hand.

**9.5 ✋ More systems to compare**
- How:
  - A hosted embedding model: `embed/hosted.py` plus its own table.
  - Hybrid search: combine the keyword and vector rankings (e.g. reciprocal rank fusion).

**9.6 ✋ `eval/run_eval.py`**
- How: loop over every combination and write all the numbers to a CSV:
  - retrieval: TF-IDF / MiniLM / hosted / hybrid
  - chunks: abstract only / 256 tokens / 512 tokens
  - index: exact / HNSW

**9.7 ✋ Confidence intervals**
- How: pick 60 queries at random *with repeats* (resampling), compute the score, repeat 1000 times, and take the middle 95% of the scores.

**9.8 ✋ Charts**
- What: a bar chart with error bars, and a quality vs cost scatter plot.

**9.9 ✋ Compare 2 LLMs**
- How: same 50 papers. Compare validation rate, grounding rate, speed and cost.

**9.10 ✋ `REPORT.md`**
- What: the tables, the charts, the winner and the reason. Then set the winner as the app's default.

**✅ Check:** `REPORT.md` is complete with CIs · the defaults are updated → tag `ep09-eval`

---

## Episode 10: Put it on the internet
**Goal:** a public, safe, cheap website that people can try to break.

**10.1 📖 Learn deployment and security**
- What: Docker layers, multi-stage builds, health checks, reverse proxies, HTTPS, secrets, rate limiting, Redis, Linux signals.

**10.2 🤝 Dockerfile**
- How: a multi-stage build and a non-root user. ✋ Then you reorder the lines and show how layer caching changes the rebuild time.

**10.3 🤝 Full `compose.yaml`**
- What: app, worker, db, redis and caddy, each with a health check.

**10.4 ✋ Redis** (`uv add redis`)
- Cache: save each query's embedding with a time limit (TTL).
- Rate limit: per IP, `INCR` a counter that expires after 60 s. Block when it's too high.

**10.5 ✋ Daily budget guard**
- How: add up today's LLM cost. Once it passes the limit, `/ask` replies "resting until tomorrow" instead of calling the LLM.

**10.6 ✋ Graceful shutdown**
- How: on `docker compose stop`, requests that are already running must finish.

**10.7 ✋ Least privilege**
- How: give the API its own database user that can only `SELECT`. Secrets live only in `.env`.

**10.8 Deploy**
- How:
  1. Get one small VM (check for student credits first) and install Docker.
  2. Point a domain at the VM.
  3. Put the domain in the Caddyfile: Caddy gets HTTPS for you.
  4. Clone the repo, add `.env`, run `docker compose up -d`.

**10.9 Scan for secrets before going public**
- How: run a secret scanner (e.g. `gitleaks`) over the **whole git history**. Only then make the repo public.

**10.10 Launch**
- How: share the URL and invite people to "try to break it". Collect the attempts for a follow-up video.

**✅ Check:** a fresh clone + `.env` + `docker compose up` works on another machine · HTTPS, the rate limit and the budget cap are all live → tag `ep10-ship` → record the final showcase

---

## Side quests (whenever a week is slow)

- **SQ1: tiny neural network** (after Ep 6 or Ep 9)
  - What: predict a paper's arXiv category from its embedding.
  - How: start with logistic regression in scikit-learn. ✋ Then write a 2-layer MLP in NumPy with backprop by hand. Show the loss curves and a confusion matrix.
- **SQ2: how chat models are made**
  - What: a whiteboard video on pretraining → fine-tuning → RLHF/DPO → LoRA. No big code.
- **SQ3: probability for LLMs**
  - What: distributions, Bayes, entropy and KL divergence.
  - How: every example uses the token probabilities from Ep 6.

---

## You're done with T0 when…
- [ ] All 8 graduation requirements are met and linked in the README
- [ ] Tags `ep00` … `ep10` exist and each one runs
- [ ] `REPORT.md` has real results with confidence intervals
- [ ] CI is green, mypy strict passes, and tests cover timeouts, 429s, bad JSON and fake quotes
- [ ] The public site survived the "break it" week
- [ ] You can explain, without notes: cosine, BPE, attention Q/K/V shapes, temperature, KV cache, HNSW, precision@k vs recall@k
