# NUSAskify - Internal Policy Q&A (RAG)

Upload policy documents → select documents → ask a question → get an answer **with the source chunks**,
or a clear **"not enough information"** when the documents do not cover the question.

- Multi-tenant (`X-Tenant-Id` header), document versioning (old versions expire), validity dates.
- Two chunking strategies stored side by side (**semantic** and **structure-based**) so they can be compared.
- Every answer is checked: citations must point to retrieved chunks, quotes are verified against the chunk text.
- Interactive API docs (Swagger UI) at `/docs`; every question is logged in `query_logs` for debugging.

---

## 1. Tech stack

| Layer | Choice | Why |
|---|---|---|
| Backend | **Python 3.12 + FastAPI** (sync endpoints, Pydantic v2) | Swagger UI generated from the code; Pydantic validates requests |
| Database / vector store | **PostgreSQL 17 + pgvector 0.8** (Docker) | Relational tables + vectors in one place; metadata filters are plain SQL `WHERE` inside the vector query |
| DB driver | psycopg 3 + psycopg-pool + pgvector-python | Raw SQL keeps the "filter before top-k" logic explicit |
| Embedding model | **`qwen3-embedding:0.6b`** via Ollama (1024 dims) | Small, multilingual (EN + VI), local |
| Chat model | **`qwen3:4b-instruct`** via Ollama, JSON-schema output, temperature 0 | Runs on a laptop GPU; structured output simplifies citation checks |
| Parsing | pypdf (PDF), python-docx (DOCX incl. headings, lists, tables) | Assignment requirement: PDF + DOCX, others rejected |
| Chunking | **Own implementation** with numpy (semantic) + own heading/paragraph splitter (structure) | Every step of the algorithm is visible and explainable |
| Frontend | Plain HTML + CSS + JavaScript (no build step), served by FastAPI | Nothing extra to install |

## 2. Architecture and flows

```
Web UI (static, /)  ⇄  FastAPI backend (/api/*, /docs)  ⇄  PostgreSQL + pgvector
                                  ⇅
                 Ollama: qwen3-embedding:0.6b + qwen3:4b-instruct
```

### 2.1 Ingestion flow - `POST /api/documents`

```mermaid
flowchart LR
    A[Upload file + metadata<br/>X-Tenant-Id] --> B{Metadata complete?<br/>title, version,<br/>valid_from, valid_to}
    B -- no --> R1[422 - not indexed]
    B -- yes --> C{PDF or DOCX?<br/>extension + signature}
    C -- no --> R2[415 - not indexed]
    C -- yes --> D{Version already<br/>exists?}
    D -- yes --> R3[409]
    D -- no --> E[Parse → blocks<br/>heading / paragraph /<br/>list item / table row]
    E --> F1[Semantic chunking]
    E --> F2[Structure-based chunking]
    F1 --> G[Embed each chunk<br/>qwen3-embedding]
    F2 --> G
    G --> H[(One transaction:<br/>insert document + chunks,<br/>expire older versions)]
```

### 2.2 Question flow - `POST /api/ask`

```mermaid
flowchart LR
    Q[Question + document_ids<br/>X-Tenant-Id] --> E[Embed question<br/>same model + query instruction]
    E --> S["SQL: WHERE tenant AND selected docs<br/>AND status='active' AND today in validity<br/>ORDER BY cosine distance LIMIT k"]
    S --> G{Any chunk and<br/>best score ≥ MIN_SCORE?}
    G -- no --> N[not_enough_information<br/>LLM not called]
    G -- yes --> L[LLM: answer only from<br/>numbered chunks, JSON with<br/>citations + quotes]
    L --> V{At least one citation<br/>to a retrieved chunk?}
    V -- no --> N
    V -- yes --> A[answered: answer + citations<br/>quote verified against chunk]
    A --> LOG[(query_logs)]
    N --> LOG
```

`POST /api/search` is the same flow up to the SQL query (no LLM), so retrieval can be inspected on its own.

**Filter before top-k.** All filters are in the same SQL statement as `ORDER BY embedding <=> query LIMIT k`,
so the k results are the k best chunks *among the allowed ones* (not the k best overall, filtered afterwards).
With the HNSW index, `SET hnsw.iterative_scan = strict_order` (pgvector ≥ 0.8) makes the index scan continue
until k rows pass the filter.

## 3. Database schema

```mermaid
erDiagram
    documents ||--o{ chunks : "has (ON DELETE CASCADE)"
    documents |o--o| documents : "superseded_by"
    documents {
        uuid id PK
        text tenant_id "filter"
        text title "versions share (tenant, lower(title))"
        text version "unique per (tenant, title)"
        date valid_from "required"
        date valid_to "required, >= valid_from"
        text status "active | expired"
        uuid superseded_by FK
        text file_name
        text file_type "pdf | docx"
        int file_size
        text content_sha256
        int char_count
        jsonb ingestion_stats "parse + chunking statistics"
        timestamptz created_at
    }
    chunks {
        uuid id PK
        uuid document_id FK
        text chunking_method "semantic | structure"
        int chunk_index
        text content
        int char_count
        jsonb metadata "break reason, boundary similarity, heading..."
        vector_1024 embedding "dimension = EMBEDDING_DIM"
        timestamptz created_at
    }
    query_logs {
        uuid id PK
        text tenant_id
        text endpoint "search | ask"
        text question
        uuid_array document_ids
        text chunking_method
        int top_k
        uuid_array retrieved_chunk_ids
        float_array retrieved_scores
        text status "answered | not_enough_information"
        text reason
        text answer
        jsonb citations
        text llm_raw_output
        text embedding_model
        text chat_model
        int latency_ms
        timestamptz created_at
    }
```

Keys and indexes:

| Object | Purpose |
|---|---|
| `documents_tenant_title_version_uq` UNIQUE `(tenant_id, lower(title), lower(version))` | the same version cannot be uploaded twice |
| `documents_tenant_status_validity_idx` `(tenant_id, status, valid_from, valid_to)` | retrieval filter and document list |
| `chunks_document_method_index_uq` UNIQUE `(document_id, chunking_method, chunk_index)` | chunk order; also the index for "chunks of a document" |
| `chunks_embedding_hnsw_idx` HNSW `(embedding vector_cosine_ops)` | approximate nearest-neighbour search (cosine) |
| `query_logs_tenant_created_idx` `(tenant_id, created_at DESC)` | recent questions per tenant |

The vector column is created as `vector(EMBEDDING_DIM)`. At startup the app checks the existing column against
`EMBEDDING_DIM` and refuses to start if they differ (e.g. after switching embedding model).

## 4. Ingestion details

**Parse.** PDF text is extracted page by page; wrapped lines are re-joined into paragraphs and headings are
detected heuristically (short, no final period, Title Case / numbered). DOCX is read in document order with
heading styles, list styles and tables (each table row becomes `Header: value; Header: value`). Other types
(and `.pdf`/`.docx` files whose content does not match) are rejected with **415** and a clear message. Files
without extractable text (scanned PDFs) are rejected with **422**.

**Semantic chunking** (`backend/app/services/chunking.py`, following the assignment's algorithm):

1. Split the text into small pieces: sentences of paragraphs, list items, table rows, headings.
2. Embed each piece. With `SEMANTIC_BUFFER_SIZE=1` a piece is embedded together with its neighbours (smooths very
   short sentences; set `0` for the literal algorithm).
3. Compute the cosine similarity between each piece and the next one.
4. Walk the pieces in order: similarity high → same chunk; similarity below the threshold (and chunk ≥ `MIN_CHUNK_CHARS`)
   or chunk would exceed `MAX_CHUNK_CHARS` → new chunk. The threshold is the 25th percentile of the document's adjacent
   similarities by default (`SEMANTIC_THRESHOLD_TYPE=absolute` uses a fixed value). A heading is never left at the end of
   a chunk, and a tiny last chunk is merged into the previous one.

Each chunk stores *why* it started (`break_reason`, `boundary_similarity`, `threshold`), visible in
`GET /api/documents/{id}/chunks` and in the UI's **Chunks** dialog.

**Structure-based chunking.** Every heading starts a section; a section is packed paragraph by paragraph up to
`STRUCTURE_MAX_CHUNK_CHARS` and never crosses a heading; tiny sections (e.g. the title) are merged forward.

**Embed + index.** Each chunk is embedded with the same model used for questions (questions additionally get the
Qwen3 query instruction). Document row, both chunk sets and version updates are written in one transaction.

**Versioning.** Versions of a document share the title (case-insensitive) within a tenant. Uploading a version whose
`valid_from` is later than (or equal to) the active one marks the older one `expired` with `superseded_by`. Uploading an
*older* version than the active one stores it directly as `expired`. Retrieval only uses documents with
`status = 'active'` **and** today within `[valid_from, valid_to]`.

## 5. API

Interactive docs: **http://localhost:8000/docs** (Swagger UI) - every endpoint has an `X-Tenant-Id` field.

| Method | Path | Purpose |
|---|---|---|
| POST | `/api/documents` | Upload a file + metadata (multipart) → run ingestion |
| GET | `/api/documents` | List the tenant's documents (with `effective_status` and chunk counts) |
| GET | `/api/documents/{id}/chunks?method=semantic\|structure\|all` | Show a document's chunks and chunking statistics (debug) |
| DELETE | `/api/documents/{id}` | Delete a document and its chunks |
| POST | `/api/search` | `{question, document_ids, top_k, chunking_method}` → chunks with scores (no LLM) |
| POST | `/api/ask` | `{question, document_ids, top_k, chunking_method}` → `{status, answer, citations, chunks, reason, …}` |
| GET | `/api/query-logs?limit=20` | Recent questions with retrieved chunk ids, scores, answers, raw LLM output |
| GET | `/api/health` | Database / Ollama / model availability |

Example:

```bash
curl -s -X POST localhost:8000/api/ask -H 'X-Tenant-Id: company-a' -H 'Content-Type: application/json' \
  -d '{"question":"How many days per week can I work from home?","document_ids":["<uuid>"],"top_k":5}'
```

Errors are JSON `{"detail": "...", "error": "<code>"}`: 400 missing tenant, 404 not found, 409 duplicate version,
413 too large, 415 unsupported type, 422 missing/invalid metadata or unreadable file, 503 Ollama unavailable.

## 6. Web UI

http://localhost:8000 - tenant selector (sent as `X-Tenant-Id`), upload form, document list with checkboxes
(search scope, status badges, chunk viewer, delete), question box with top-k and chunking-method selectors,
**Ask** / **Search only** buttons, answer panel with clickable citation markers and quote verification, and the list of
retrieved chunks (document, version, chunk, score, content; cited chunks highlighted).

## 7. Sample documents

`scripts/generate_sample_docs.py` creates 6 files in `sample_docs/` (+ `manifest.json` with their metadata):

| File | Tenant | Title / version | Validity | Role in tests |
|---|---|---|---|---|
| `remote_work_policy_v2.pdf` | company-a | Remote Work Policy 2.0 | 2025-01-01 → 2027-12-31 | says "remote work", never "work from home" (TC1/TC2) |
| `annual_leave_policy_v1.docx` | company-a | Annual Leave Policy 1.0 (14 days) | 2022-01-01 → 2027-12-31 | old version; dates still valid, so only versioning excludes it (TC4) |
| `annual_leave_policy_v2.pdf` | company-a | Annual Leave Policy 2.0 (18 days) | 2025-01-01 → 2027-12-31 | current version (TC4) |
| `business_travel_expense_policy.docx` | company-a | Business Travel and Expense Policy 1.0 | 2024-07-01 → 2027-12-31 | table parsing; "remote project sites" + "site allowance" trap (TC6/TC8) |
| `information_security_policy.pdf` | company-a | Information Security Policy 1.0 | 2024-01-01 → 2027-12-31 | overlaps with remote work (VPN, lost devices) |
| `company_b_remote_work_policy.docx` | **company-b** | Remote Work Policy 1.0 (4 days) | 2025-01-01 → 2027-12-31 | other tenant (TC5) |
| `unsupported_example.txt` | - | - | - | must be rejected |

No document covers dress code or maternity leave (TC3).

## 8. Semantic vs structure-based chunking

Method: `python scripts/compare_chunking.py` runs 15 questions with a known answer (document + phrase) through
`/api/search` for both chunk sets → [`reports/chunking_comparison.md`](reports/chunking_comparison.md).

| Metric | Semantic | Structure-based |
|---|---|---|
| Hit@1 (right chunk ranked first) | 14/15 | 14/15 |
| Hit@3 | 15/15 | 15/15 |
| MRR@5 | 0.967 | 0.967 |
| Mean score of the right chunk | 0.704 | 0.701 |
| Mean length of the top-1 chunk | 305 chars | 262 chars |
| Chunks for the 4 current company-a documents | 20 | 24 |

Observations:
- **It is a tie on this data.** Both strategies miss the same question at rank 1 ("Do I need my manager's approval before
  working remotely?", right chunk at rank 2). For 8 of the 15 questions the right chunk has the same score in both sets,
  because short policy documents with one topic per heading are cut at the same places.
- **Semantic chunking merged sections.** In the Remote Work Policy, sections 2-4 (*Eligibility*, *Number of Remote Days*,
  *Requesting Remote Days*) became one chunk of 771 characters. "How many days per week can I work from home?" scores
  0.641 on it, against 0.699 on the 244-character structure chunk that only covers the number of days.
- **Semantic chunking also cut a section in two, and that helped.** The expense-claims section was split before "Alcohol is
  not reimbursed": the 175-character semantic chunk scores 0.723 for "Is alcohol reimbursed on business trips?", the
  392-character structure chunk only 0.579.
- **The common factor is focus, not the method:** in both cases the chunk that covers fewer topics gets the higher score. A long
  chunk "dilutes" its embedding. Here it changed the scores but not the ranks.
- **Cost and robustness:** semantic chunking needs one extra embedding per piece at ingestion time; structure-based chunking
  needs none, but depends on headings being detected (heuristic for PDFs).

Conclusion: for well-structured policies like these, structure-based chunking is as good and cheaper. Semantic chunking is
the safer choice for documents without reliable headings. 15 questions on 4 short documents is a small sample, so a
difference of one question would not be conclusive either.

## 9. Test results TC1-TC8

Run `python scripts/run_test_cases.py` (and `--method structure`) → full evidence (top chunks, scores, answers, citations) in
[`reports/test_results_semantic.md`](reports/test_results_semantic.md) and
[`reports/test_results_structure.md`](reports/test_results_structure.md). Settings: `qwen3:4b-instruct`, temperature 0, top-k 5,
`MIN_SCORE` 0.52. Scores below are for semantic chunks; the automatic checks give the same results for both methods.

**Diagnosis rule:** first look at the retrieved chunks, then at the answer.
Right chunk not in top-k → **retrieval** error (chunking, embedding, filter, top-k). Right chunk retrieved but
wrong/unsupported answer or citation → **generation** error (prompt, model). `query_logs` keeps both
`retrieved_chunk_ids` and `llm_raw_output` for this.

| # | Scenario | Expected | Result | Diagnosis |
|---|---|---|---|---|
| TC1 | "How many days per week can I work from home?" (doc says "remote work") | Remote Work chunk retrieved; answer "2 days" with citation | **Pass** - "Up to two (2) days per week", cites Remote Work Policy v2.0 | Retrieval: right chunk at rank 1 (0.641). Generation: correct, quote verified |
| TC2 | `/api/search` with the TC1 question | top 3 with scores + explanation | **Pass** - 0.641, 0.617, 0.573, all from the Remote Work Policy | Explained below |
| TC3 | "What is the dress code for client meetings?" / "How many weeks of maternity leave can I take?" | not enough information | **Pass** - both refused | Stopped by the score gate (0.422 and 0.480 < 0.52); the LLM was not called |
| TC4 | Annual leave question with v1.0 **and** v2.0 selected | only v2.0 used (18 days) | **Pass** - 18 days, all chunks from v2.0 | v1.0 is `superseded`. Its dates are still valid, so the version rule alone excludes it |
| TC5 | Same question as company-b (request also contains a company-a document id) | no company-a chunks; answer 4 days | **Pass** - 4 days, only company-b chunks | The tenant filter in the SQL query ignores the foreign document id; company-a asking for company-b's document gets 0 chunks |
| TC6 | Only the Travel policy selected, annual leave question | no Annual Leave chunks; not enough information | **Pass** - only Travel chunks, refused | Document filter works; best score 0.424, stopped by the score gate |
| TC7 | Check every citation of TC1/TC4/TC5/hotel question | each points to a retrieved chunk that supports the claim | **Pass** - 4/4 citations | Checked by reading, see below, including a weak case outside this set |
| TC8 | "Is there an allowance for working remotely?" | a case where the most similar chunk is wrong | **Found** - top-1 is the wrong chunk (0.677), right chunk at rank 2 (0.664) | Retrieval ranking error; the LLM recovers because top-k is 5. See below |

**TC2 - why semantic search finds the chunk although the words differ:**

| Rank | Chunk | Score | Words shared with the question |
|---|---|---|---|
| 1 | Remote Work Policy - Eligibility / Number of Remote Days / Requesting | 0.641 | days, week, work |
| 2 | Remote Work Policy - Working Remotely from Overseas | 0.617 | days |
| 3 | Remote Work Policy - Working Hours and Availability | 0.573 | none |
| 7 | Annual Leave Policy - Annual Leave Entitlement | 0.455 | days |
| 12 | Business Travel and Expense Policy - Scope | 0.351 | work |

The document never says "work from home"; it says "work remotely". The embedding model maps both texts to vectors by
*meaning*, and texts used in the same contexts ("work from home", "remote work") get close vectors. Rank 3 is the clearest
proof: it shares **no** content word with the question, yet it scores higher than the Annual Leave and Travel chunks, which do
share words. A keyword search would have ordered them the other way round.

**TC7 - does each cited chunk support its claim?**

| Case | Claim | Quote in the cited chunk | Supports it? |
|---|---|---|---|
| TC1 | up to 2 days per week | "Eligible employees may work remotely for up to two (2) days per week." | Yes |
| TC4 | 18 days, +1 per 2 years of service, max. 24; part-time pro-rated | the full entitlement paragraph of v2.0 | Yes |
| TC5 | up to 4 days per week (company-b) | "Company B employees may work remotely for up to four (4) days per week." | Yes |
| Hotel | SGD 200 per night in Southeast Asia | "Item: Hotel per night; Singapore: SGD 250; Southeast Asia: SGD 200; …" | Yes |

A verified quote is not proof of a correct answer. For "Can I fly business class to London?" the quote is real ("Business class is
*allowed* for flights of six (6) hours or longer with approval from the Finance Director"), but the answer says such flights
"*require* business class" and gives London being outside Southeast Asia as a reason, which the policy does not say about
flights. Retrieval was right, so this is a **generation** error, and the automatic quote check does not catch it.

**TC8 - failure mode of similarity:** similarity measures "same topic / same words", not "answers the question".

| Question | Top-1 (wrong) | Right chunk (rank 2) |
|---|---|---|
| "Is there an allowance for working remotely?" | *Working Remotely from Overseas* 0.677 | *Equipment and Internet Allowance* (SGD 30 per month) 0.664 |
| "Do I need my manager's approval before working remotely?" | *Working Remotely from Overseas* 0.733 (needs **HR** approval) | chunk with *Requesting Remote Days* (needs **line manager** approval) 0.661 |

The overseas chunk is short and almost entirely about "working remotely", so it is very close to any question containing that
phrase. The word that decides the answer ("allowance", "manager") weighs too little in one vector for the whole chunk. The
same happens with structure-based chunks. In both cases the LLM still answered correctly from rank 2; with `top_k = 1` it
would never have seen the right chunk.

Two other questions were expected to fail but did not: "Which employees are not allowed to work remotely?" (right chunk first,
but only by 0.6099 to 0.6092) and "Can I work remotely from Vietnam for a whole month?" (right chunk first).

Possible fixes: re-ranking the top-k with a cross-encoder (reads question and chunk together), or hybrid search (BM25 +
vectors) so that a rare word like "allowance" counts more. A larger top-k only hides the problem: the LLM has to pick.

**A real generation error found while testing:** in the first run every answerable question returned "not enough information",
although the right chunk was at rank 1. `llm_raw_output` showed a correct answer with a correct quote, but
`"status": "not_enough_information"`. The system prompt explained when to use that status and never when to use `answered`.
One added prompt rule fixed it:

| Prompt | Answerable questions answered | Unanswerable questions refused |
|---|---|---|
| Before | 0/15 | 6/6 |
| After | 15/15 | 6/6 |

## 10. How to run

### Prerequisites
- Docker (with Compose) - for PostgreSQL + pgvector
- [Ollama](https://ollama.com/download) - local models
- Python 3.10+ with `venv` (Ubuntu: `sudo apt install python3-venv`)

### Steps

```bash
# 0) project root
cd nusaskify
cp .env.example .env                       # defaults work as-is

# 1) database (PostgreSQL 17 + pgvector on host port 5433)
docker compose up -d

# 2) models
ollama pull qwen3-embedding:0.6b
ollama pull qwen3:4b-instruct
# (Ollama runs as a service after install; otherwise: ollama serve)

# 3) backend
python3 -m venv backend/.venv
source backend/.venv/bin/activate
pip install -r backend/requirements.txt
cd backend && uvicorn app.main:app --reload --port 8000
```

Open **http://localhost:8000** (UI) and **http://localhost:8000/docs** (API docs).

```bash
# 4) sample data and reports (in a second terminal, venv active, from the project root)
python scripts/generate_sample_docs.py
python scripts/seed_sample_docs.py              # --reset to delete the sample tenants' documents first
python scripts/run_test_cases.py                # -> reports/test_results_semantic.md
python scripts/run_test_cases.py --method structure
python scripts/compare_chunking.py              # -> reports/chunking_comparison.md
```

### Configuration (`.env`)

| Variable | Default | Notes |
|---|---|---|
| `DATABASE_URL` | `postgresql://nusaskify:nusaskify@localhost:5433/nusaskify` | |
| `OLLAMA_HOST` | `http://localhost:11434` | |
| `EMBEDDING_MODEL` / `EMBEDDING_DIM` | `qwen3-embedding:0.6b` / `1024` | change both together, then reset the DB |
| `QUERY_INSTRUCTION` | Qwen3 retrieval instruction | empty for models without instructions |
| `CHAT_MODEL` | `qwen3:4b-instruct` | |
| `MIN_SCORE` | `0.52` | score gate for "not enough information" - calibrate with `/api/search` |
| `DEFAULT_TOP_K` | `5` | |
| `SEMANTIC_THRESHOLD_TYPE` | `percentile` | or `absolute` (uses `SEMANTIC_SIMILARITY_THRESHOLD`) |
| `SEMANTIC_BREAKPOINT_PERCENTILE` | `25` | lowest 25% adjacent similarities become breakpoints |
| `SEMANTIC_BUFFER_SIZE` | `1` | neighbours embedded with each piece |
| `MAX_CHUNK_CHARS` / `MIN_CHUNK_CHARS` | `1200` / `150` | |
| `STRUCTURE_MAX_CHUNK_CHARS` | `1200` | |

Changing chunking settings only affects documents uploaded afterwards (`seed_sample_docs.py --reset` re-ingests).

**Calibrating `MIN_SCORE`:** run `/api/search` for answerable and unanswerable questions and put the threshold between the best
scores of the two groups. Measured here with 20 answerable and 7 unanswerable questions, for both chunking methods: the
lowest answerable score is 0.565, and the unanswerable ones are at most 0.497, except one. With 0.52 no answerable question is
blocked, and 6 of 7 unanswerable ones are refused without an LLM call (only 1 of 7 with the first value, 0.40). The exception,
"How many sick leave days do I get per year?" (0.648, close to the annual leave chunk), passes the gate and is refused by the
LLM, which is the second safety layer. Re-calibrate after changing the embedding model or the documents.

### Troubleshooting

| Symptom | Fix |
|---|---|
| `Cannot connect to PostgreSQL` at startup | `docker compose up -d`; check port 5433 |
| `chunks.embedding is vector(N) but EMBEDDING_DIM=M` | embedding model changed: `docker compose down -v && docker compose up -d`, re-upload |
| 503 `Cannot reach Ollama` / `model not found` | start Ollama; `ollama pull <model>`; check `/api/health` |
| Upload is slow | first call loads the model into memory; semantic chunking embeds every sentence |

## 11. Known limitations

- No OCR: scanned PDFs are rejected. PDF heading detection is heuristic.
- Deleting the current version does not re-activate the previous one (re-upload it instead).
- Versions are grouped by title; renaming a document between versions creates a new document.
- The quote check verifies the quote exists in the chunk, not that it logically supports the claim (see the London example in TC7).
- The model sometimes leaves out the inline `[n]` marker; the citation is then only in the `citations` list (e.g. TC1 with semantic chunks).
- No authentication: the tenant header is trusted (simulation, as required by the assignment).

## Project layout

```
nusaskify/
├── docker-compose.yml        PostgreSQL + pgvector
├── .env.example
├── backend/
│   ├── requirements.txt
│   └── app/
│       ├── main.py           FastAPI app, error handlers, static UI
│       ├── config.py         settings (.env)
│       ├── db.py, schema.sql schema, dimension check, connection pool
│       ├── repository.py     all SQL (tenant-scoped; retrieval query)
│       ├── schemas.py        request/response models (OpenAPI)
│       ├── routers/          documents.py, qa.py
│       └── services/         parsing, chunking, embeddings, llm, ingestion, qa
├── frontend/                 index.html, app.js, styles.css
├── scripts/                  generate_sample_docs, seed_sample_docs, run_test_cases, compare_chunking
├── sample_docs/              generated sample files + manifest.json
└── reports/                  generated test / comparison reports
```
