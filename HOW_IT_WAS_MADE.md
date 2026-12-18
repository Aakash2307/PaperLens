# How PaperLens Was Made — Technical Walkthrough

A refresher on what PaperLens is, how every piece works, and how it was built
step by step. Written from the actual code in `backend/` (Dec 2026). The phase
docs (`PHASE_0.md` … `PHASE_6.md`) have the original build-time notes; this file
ties them together.

---

## 1. What it is, in one paragraph

PaperLens is a **semantic search and ranking engine for academic papers**. You
type a research topic; it fetches candidate papers (title, abstract, authors,
year, citations) and **re-orders them by meaning**, not keyword overlap. It does
this by turning the query and each abstract into a 384-number vector with a small
local AI model, then sorting papers by how close their vectors are to the
query's. A second, newer endpoint searches a **locally stored corpus** of
~13.7k papers using a hybrid of keyword search and vector search.

---

## 2. The big picture

```
 Browser (frontend/index.html)
        │  GET /search?query=...
        ▼
 FastAPI app  (backend/main.py, served by uvicorn on port 8000 in the container)
        │
        ├── /health          → pings Postgres
        ├── /search          → OpenAlex API (live) → embed → cosine re-rank      [used by the UI]
        ├── /search/corpus   → own Postgres corpus → keyword + vector → RRF fusion [API only]
        └── /                → serves the static frontend
        │
        ▼
 PostgreSQL 16 + pgvector  (docker container "db")
   tables: papers, ingestion_progress
```

Two containers, wired together by `docker-compose.yml`:

| Service | Image | Port (host → container) | Role |
|---|---|---|---|
| `db`  | `pgvector/pgvector:pg16` | 5432 → 5432 | Postgres with the vector extension; data lives in the `pgdata` volume |
| `api` | built from `backend/Dockerfile` (Python 3.11-slim) | **8080 → 8000** | FastAPI app + frontend |

> Host port was changed from 8000 to 8080 (Dec 2026) because another project
> uses 8000. On the LAN it's reachable at `http://<your-ip>:8080`.

---

## 3. Tech stack and why each piece was chosen

| Piece | Choice | Why |
|---|---|---|
| Web framework | **FastAPI** + uvicorn | Async support (needed for calling OpenAlex without blocking), auto docs at `/docs` |
| Database | **PostgreSQL + pgvector** | One database for both normal data *and* vectors; no separate vector DB to run |
| ORM | **SQLAlchemy 2.0** + `psycopg` 3 | Typed models; `pgvector.sqlalchemy.Vector` column type |
| Embeddings | **sentence-transformers `all-MiniLM-L6-v2`** | Small (~90 MB), fast on CPU, 384-dim, runs locally, so no paid inference API |
| Paper data | **OpenAlex API** | Free, no API key, ~250M works, CC0 licence, ~10 req/s. Picked over Semantic Scholar, whose anonymous limit is much stricter |
| HTTP client | **httpx** (async) | Async calls from FastAPI routes |
| Frontend | Single `index.html`, vanilla JS | No build step, served by FastAPI itself |
| Infra | **Docker Compose** locally, **Railway** in production | Same Dockerfile in both places |

Exact versions are pinned in `backend/requirements.txt`.

---

## 4. Code tour, file by file

### `backend/main.py` — the API
- On startup it calls `init_db()`.
- `GET /health` runs `SELECT 1` against Postgres and returns `{"status":"ok","database":"connected"}`, or a 503 if the database can't be reached.
- `GET /search?query=&limit=20&naive=false` → live OpenAlex search, then semantic re-rank. `naive=true` skips ranking (used for the evaluation).
- `GET /search/corpus?query=&limit=20` → hybrid search over the local corpus.
- `app.mount("/", StaticFiles("frontend"))` is mounted **last**, so the API routes take priority and everything else serves the UI.

### `backend/db.py` — database setup
- Builds the SQLAlchemy engine from the `DATABASE_URL` env var.
- `init_db()` is **idempotent** and **retries with exponential backoff** (2s, 4s, 8s…). The retries were added because on Railway the database's internal DNS name isn't always ready when the API boots. Each attempt does the following:
  1. `CREATE EXTENSION IF NOT EXISTS vector`
  2. `_migrate_papers_columns()` adds `authors`, `year`, `url` and `citation_count` if the table predates Phase 6. This is needed because `create_all()` never alters an existing table, and skipping it caused an `UndefinedColumn: authors` bug.
  3. `Base.metadata.create_all()`
  4. `_init_search_indexes()`:
     - **`search_vector`**: a *generated* `tsvector` column made from the title (weight A) and the abstract (weight B), so title matches score higher. It's added with raw SQL because the ORM doesn't support generated columns.
     - **GIN index** on `search_vector`: the inverted index for fast keyword search.
     - **ivfflat index** on `embedding` (`vector_cosine_ops`, `lists=100`): approximate nearest-neighbour search for vectors.

### `backend/models.py` — tables
- **`papers`**: `paper_id` (OpenAlex URL, PK), `title`, `abstract`, `authors` (JSON), `year`, `url`, `citation_count`, `embedding` (`Vector(384)`), plus the generated `search_vector`.
- **`ingestion_progress`**: `field`, `cursor`, `collected`, `completed`. This lets `ingest.py` resume where it stopped instead of re-fetching and re-embedding everything.

### `backend/paper_source.py` — talking to OpenAlex
- `search_papers(query, limit)` makes one live call to `https://api.openalex.org/works?search=...&per-page=...&mailto=...`. The `mailto` parameter puts you in OpenAlex's "polite pool", which has better limits.
- `fetch_papers_page(query, cursor, per_page=200)` does **cursor pagination** for bulk ingestion. If OpenAlex returns HTTP 429 it retries up to 5 times with exponential backoff, starting at 15s.
- `_reconstruct_abstract()` turns abstracts back into plain text. OpenAlex doesn't store abstracts as text; it stores an **inverted index** `{word: [positions]}`, which this function rebuilds by sorting positions. Papers with no abstract are dropped, because there's nothing to embed.
- `_parse_papers()` keeps only the fields used downstream.

### `backend/ranking.py` — embeddings and semantic ranking
- Loads `SentenceTransformer("all-MiniLM-L6-v2")` once at import. The model is **pre-downloaded into the Docker image at build time** (see the Dockerfile), so the first request doesn't stall.
- `embed_text()` / `embed_text_batch()` call `encode(..., normalize_embeddings=True)`. Because the vectors are unit-length, a plain **dot product equals cosine similarity**.
- `rank_papers(query, papers)`:
  1. Embeds the query.
  2. For each paper, uses its **cached** embedding from the `papers` table if it exists; otherwise embeds the abstract and stores it. So the same paper is never embedded twice.
  3. Scores each paper as `dot(query_vec, paper_vec)`, adds `relevance_score` (0–1), and sorts in descending order.

### `backend/hybrid_search.py` — Phase 6 hybrid search
1. **Keyword search**: `search_vector @@ plainto_tsquery('english', query)`, ordered by `ts_rank`, top 100.
2. **Semantic search**: `ORDER BY embedding <=> query_vec` (pgvector cosine distance), top 100.
3. **Reciprocal Rank Fusion (RRF)**: `score(paper) = Σ 1 / (60 + rank)` over both lists. The two raw scores aren't on comparable scales, so ranks are fused instead of scores. A paper ranked high by *both* methods wins. `k = 60` is the standard constant from the original RRF paper.
4. Fetches the full rows for the top `limit` results and returns them with the fused score.

Why bother: the Phase 4 evaluation found a case ("federated learning privacy") where keyword matching beat semantic ranking. Hybrid search hedges against both failure modes.

### `backend/ingest.py` — building the local corpus
- 10 broad fields (computer science, medicine, physics, biology, economics, psychology, environmental science, mathematics, engineering, sociology), with a target of 10,000 papers each (~100k total).
- For each field it pages through OpenAlex 200 results at a time, embeds them in batches of 64, and does a **batch upsert** (`ON CONFLICT DO NOTHING`, because the same paper can show up under several fields). It saves the cursor after every page and sleeps 0.4s between pages (~2.5 req/s).
- Run with `docker compose exec api python ingest.py`.

### `backend/evaluate.py` — the honest evaluation
- Runs 10 fixed queries from different fields against `/search` twice, once ranked and once `naive=true`, and writes the top 5 of each side by side into `backend/EVALUATION.md` with a blank verdict for a human to fill in.
- The verdicts were then judged **by hand**: **3 better, 6 same, 1 worse**. Details are in `PHASE_4.md`.

### `backend/frontend/index.html` — the UI
- One page with a search box. On submit it calls `fetch('/search?query=...')` and renders rank, title (linked to the DOI), "% match" (`relevance_score × 100`), the first 3 authors, year, citations, and the first 280 characters of the abstract.
- All values are HTML-escaped before rendering.
- **The UI uses `/search` (live OpenAlex), not `/search/corpus`.**

### `backend/Dockerfile`
```
python:3.11-slim → pip install -r requirements.txt
→ pre-download the MiniLM model (baked into the image)
→ COPY code → uvicorn main:app --port ${PORT:-8000}
```
`${PORT}` lets Railway inject its own port. In local compose, the command is overridden to add `--reload`, and `./backend` is mounted into `/app`, so code edits apply live.

---

## 5. What happens on one search (`/search`)

1. The browser sends `GET /search?query=diabetes`.
2. FastAPI calls OpenAlex (async httpx, 10s timeout) for the top 20 works.
3. Abstracts are rebuilt from the inverted index; papers without one are dropped.
4. The query is embedded into a 384-dim unit vector.
5. Each paper's embedding comes from the `papers` table, or is computed now and cached.
6. Score = dot product, then sort in descending order.
7. JSON goes back to the browser, which renders it.

The first search for a new topic is slower because the abstracts need embedding; repeat papers are instant.

---

## 6. How it was built, phase by phase

| Phase | What got built | Key lesson or bug |
|---|---|---|
| **0** Setup | Docker Compose with Postgres + pgvector and FastAPI; `/health` | Containers talk via the service name `db`, not `localhost`; healthcheck + `depends_on: service_healthy` |
| **1** Retrieval | `paper_source.py`: OpenAlex client, abstract reconstruction | Chose OpenAlex over Semantic Scholar because of rate limits and no API key |
| **2** Ranking | `ranking.py` and the `Paper` model as an embedding cache; cosine re-rank | Normalised embeddings, so dot = cosine; model baked into the image |
| **3** Frontend | Single-file `index.html` served by FastAPI | Mount static files last so the API routes win |
| **4** Evaluation | `evaluate.py` and hand-judged `EVALUATION.md` | Honest mixed result (3/6/1); keyword sometimes beats semantic |
| **5** Deployment | Railway: separate `db` and `api` services (`DEPLOY.md`) | Volume needed or the data is wiped; DNS-timing retry in `init_db` |
| **6** Own search engine | `ingest.py`, `hybrid_search.py`, tsvector + GIN + ivfflat, `/search/corpus` | OpenAlex 429s during bulk ingest led to backoff; re-embedding waste led to the `ingestion_progress` table; missing columns led to the migration |

Phase 6 is **partially complete**: computer science was fully ingested (10k) and medicine partially, before OpenAlex rate-limited the run. The other 8 fields haven't started. Writing your own crawler was considered and rejected because of the scale and the legal/terms-of-service risk.

---

## 7. Current state (checked 2026-12-18)

- Both containers are running; `/health` → connected; reachable on the LAN at port 8080.
- `papers` table: **13,687 rows**. This includes papers cached by live `/search` calls, because the same table serves as both the embedding cache and the corpus.
- `ingestion_progress`: all 10 fields show `collected=0, completed=false, cursor='*'`, even though computer science was ingested earlier. The progress table was probably added after that run or got reset. **Re-running `ingest.py` will restart every field from page 1.** Duplicates are skipped at insert time, but those papers will still be re-fetched and re-embedded.

---

## 8. Known quirks and gotchas

- **Password mismatch in `docker-compose.yml`**: `db` sets `POSTGRES_PASSWORD=paperlens_secret_92x`, but the `api` `DATABASE_URL` uses the password `paperlens`. It works today only because the existing `pgdata` volume was initialised with the old password. On a fresh volume (`docker compose down -v`) the API will fail to connect until the two are made to match.
- **The ivfflat index was built on an empty table.** ivfflat picks its clusters when the index is created, so building it before data existed gives poor clusters and can hurt vector recall. Fix: `REINDEX INDEX papers_embedding_idx;` after ingesting.
- **Live search pollutes the corpus**: `/search` caches papers into `papers` without authors, year or URL, so those rows show up in `/search/corpus` results with blank metadata.
- **The UI doesn't use the corpus**: the frontend only calls `/search`. Hit `/search/corpus` directly (or in the `/docs` page) to try hybrid search.
- `.env` holds a `DATABASE_URL`, but compose doesn't load it into the `api` service; the value in `docker-compose.yml` is what gets used.
- `POLITE_POOL_EMAIL` in `paper_source.py` is a placeholder address.

---

## 9. Command cheat sheet

```bash
cd /home/ngs/Desktop/New_folder/PaperLens

docker compose up --build -d          # start (survives closing the terminal and reboots)
docker compose ps                     # status
docker compose logs -f api            # live logs
docker compose down                   # stop, keep data
docker compose down -v                # stop and DELETE the database

curl http://localhost:8080/health
curl "http://localhost:8080/search?query=diabetes"
curl "http://localhost:8080/search/corpus?query=neural%20networks"
# Interactive API docs: http://localhost:8080/docs

docker compose exec api python ingest.py      # grow the corpus (long-running)
docker compose exec api python evaluate.py    # regenerate EVALUATION.md
docker exec -it paperlens-db-1 psql -U paperlens -d paperlens   # SQL shell
```

---

## 10. Possible next steps

These are in `ROADMAP.md` and `VISION.md`. The obvious technical ones:
- Finish ingestion for the remaining fields.
- `REINDEX` the ivfflat index.
- Give the UI a toggle for `/search/corpus`.
- Split the embedding cache from the corpus table.
- Fix the compose password.
