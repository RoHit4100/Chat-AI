# One-Page Interview Cheat Sheet: Chat-AI

---

## 1. Architecture in Six Lines

1. **Client**: React 18 (Vite) + Keycloak JS (PKCE $S256$) + `fetch` `ReadableStream` SSE consumer.
2. **Identity**: Containerized Keycloak 26 OIDC (Realm: `chat`, Client: `chat-web`, RS256 Bearer JWTs).
3. **Gateway**: Django 5 ASGI (Uvicorn) + stateless cached JWKS validation (1hr TTL) + in-memory stream locking.
4. **Agent Core**: LangGraph StateGraph (`prepare -> agent -> tools -> summarize`) + Psycopg 3 checkpointer pool.
5. **Document Pipeline**: `python-magic` MIME sniffing + `ThreadPoolExecutor` parsing + Pydantic generators + verification loop.
6. **Dual Storage**: PostgreSQL 16 (relational tables as store-of-truth + binary checkpointer) + Docker volume `/data`.

---

## 2. Key Numbers from the Code

| Parameter | Value in Code | Source File & Location | Purpose / Impact |
|---|---|---|---|
| `MAX_TOKENS` | **6,000** | `backend/agent/memory.py:137` | Token threshold triggering rolling compaction |
| `KEEP_LAST` | **8** | `backend/agent/memory.py:138` | Messages preserved verbatim during compaction |
| `MAX_FILE_SIZE_BYTES` | **26,214,400** (25 MB) | `backend/filesvc/validators.py:8` | Single-file upload ceiling |
| `MAX_REQUEST_SIZE_BYTES` | **104,857,600** (100 MB) | `backend/filesvc/validators.py:9` | Total multipart request ceiling |
| `MAX_ZIP_MEMBERS` | **100** | `backend/filesvc/validators.py:10` | Maximum member files in an archive |
| `MAX_ZIP_UNCOMPRESSED_SIZE` | **52,428,800** (50 MB) | `backend/filesvc/validators.py:11` | Maximum uncompressed ZIP payload |
| `MAX_READ_CHUNK` | **8,000** chars | `backend/agent/tools.py:15` | Excerpt chunk size in `read_file` |
| `MAX_MESSAGE_LENGTH` | **32,000** chars | `backend/chat/views.py:127` | Maximum user prompt length |
| `GRAPH_RECURSION_LIMIT` | **25** | `backend/chat/streaming.py:65` | LangGraph recursion safety limit |
| `THROTTLE_RATE_CHAT` | **60/minute** | `backend/config/settings.py:129` | Streaming chat request limit per user |
| `THROTTLE_RATE_UPLOAD` | **60/minute** | `backend/config/settings.py:128` | Upload/download request limit per user |
| Checkpoint Pruning | **10** snapshots | `backend/agent/checkpointer.py:88` | Snapshots retained per thread in Postgres |
| Heartbeat Interval | **15.0** seconds | `backend/chat/streaming.py:124` | SSE comment ping preventing proxy timeouts |
| Default Model | **`gpt-4o-mini`** | `backend/config/settings.py` / `.env` | $0.15/1M in, $0.60/1M out; TTFT < 500ms |
| 50-Turn Conversation Cost | **$0.0274** (~2.7¢) | `COST_AND_SCALING.md:72` | 59% savings from rolling compaction |
| Automated Tests | **91 tests** | `backend/chat/`, `backend/filesvc/` | 100% passing across 7 test suites |

---

## 3. Top Ten Trade-offs Made

1. **SSE over WebSockets**: Chose SSE over HTTP POST for native Bearer authorization headers and simple proxy traversal, sacrificing bidirectional client streaming during generation.
2. **Rolling Summary + Sliding Window over Vector RAG**: Chose rolling summarization to preserve conversational chronology and early constraints without vector DB infrastructure overhead.
3. **Manifest Injection over Full Text Ingestion**: Injected compact file metadata (~150 tokens) and bounded chunk reading (`read_file`), saving ~95% in prompt token overhead.
4. **Plain Values in Spreadsheets over Formulas**: Computed sums and percentages in Python to prevent CSV/Excel DDE formula injection, sacrificing dynamic formula recalculation in Excel.
5. **Semantic Directives over Cell Addresses**: Handled math via `'total_row'` and `'computed_columns'` in Python, eliminating LLM spatial coordinate hallucinations.
6. **In-Process ThreadPool over Celery/Redis**: Used `ThreadPoolExecutor(max_workers=4)` for single-container developer onboarding, accepting CPU contention risk at high concurrency.
7. **Local Docker Volume over AWS S3**: Used `/data` volume storage for zero-dependency local setup, deferring distributed cloud object storage.
8. **Relational Database as Store-of-Truth over Checkpointer**: Maintained `Message` table as authoritative history, treating LangGraph's checkpointer as an execution cache.
9. **Containerized Keycloak over Auth0/Clerk**: Self-hosted Keycloak in Docker to guarantee enterprise data sovereignty, accepting 15s cold boot latency.
10. **Automated Verification Loop over Trusting LLM Output**: Re-opened binary files on disk to assert content presence, adding ~50ms verification latency to eliminate silent LLM truncation.

---

## 4. What Was Cut and Why

- **WebSockets**: Cut due to inability to send standard `Authorization: Bearer` headers during browser handshakes and corporate firewall connection upgrade issues.
- **Dedicated Vector Database (pgvector / Pinecone)**: Cut because structured tool reading with section and row chunking handles 95% of documents (<100 pages) without vector sync complexity.
- **Celery / Redis Message Broker**: Cut to keep local development runnable via a single `docker compose up` command.
- **Sandboxed Arbitrary Code Execution**: Cut because un-sandboxed code execution is a catastrophic RCE risk; replaced with deterministic Pydantic specification generators.
- **Third-Party Identity Providers (Auth0/Clerk)**: Cut to eliminate external user metadata leakage and recurring SaaS subscription fees.

---

## 5. What to Build Next (Scaling Roadmap)

1. **Celery Worker Decoupling**: Extract document parsing and OCR from Uvicorn web containers into isolated Celery workers backed by Redis.
2. **Cloud Object Storage (S3)**: Replace `LocalStorage` with AWS S3 / MinIO via `django-storages[boto3]` using pre-signed upload/download URLs.
3. **PgBouncer Transaction Pooling**: Place PgBouncer in front of PostgreSQL 16 to scale from 100 to 1,000 concurrent streaming users.
4. **Distributed Redis Locks**: Replace in-memory `_active_streams` with Redis locks (`SET lock:thread:<id> px 60000 nx`) across multi-node Uvicorn clusters.
5. **pgvector Hybrid Search**: Integrate `pgvector` inside PostgreSQL 16 for cosine vector embeddings on 500+ page technical manuals.

