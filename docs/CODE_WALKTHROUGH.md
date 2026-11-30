# Code Walkthrough: Line-by-Line Technical Analysis

This document provides a line-by-line architectural and operational walkthrough of all thirteen key files across the Chat-AI platform. Each file analysis includes:
1. **Purpose**
2. **Execution Flow in Numbered Steps**
3. **Line-by-Line Explanation of Non-Trivial Functions**
4. **Design Reasons & Architectural Trade-offs**
5. **Five Interview Questions with Crisp Technical Answers**

---

## 1. Graph: `backend/agent/graph.py`

### 1.1 Purpose
Defines the topology, conditional edges, and compilation lifecycle of the LangGraph cyclical agent state machine, compiling it with an active checkpointer.

### 1.2 Flow in Numbered Steps
1. Initializes `StateGraph(AgentState)`.
2. Registers four operational nodes: `prepare`, `agent`, `tools`, and `summarize`.
3. Establishes linear entry edge: `START -> prepare -> agent`.
4. Establishes conditional routing edge from `agent` using `should_continue`:
   - If tools requested and `tool_errors < 3`: routes to `tools`.
   - Otherwise: routes to `summarize`.
5. Establishes cycle edge: `tools -> agent` (loops back after tool execution).
6. Establishes terminal edge: `summarize -> END`.
7. Compiles the workflow with an active PostgreSQL or in-memory checkpointer.

### 1.3 Line-by-Line Explanation of Non-Trivial Functions

#### `build_chat_graph(checkpointer=None)` (Lines 12–40)
- **Line 14**: `workflow = StateGraph(AgentState)` — Instantiates the graph parameterized with our typed `AgentState` schema.
- **Lines 17–20**: `workflow.add_node("prepare", prepare_node)`, `add_node("agent", agent_node)`, `add_node("tools", tools_node)`, `add_node("summarize", summarize_node)` — Registers the async coroutines as named graph vertices.
- **Lines 23–24**: `workflow.add_edge(START, "prepare")`, `workflow.add_edge("prepare", "agent")` — Defines the mandatory execution sequence when the graph is triggered.
- **Lines 27–34**: `workflow.add_conditional_edges("agent", should_continue, {"tools": "tools", "summarize": "summarize"})` — Evaluates the output of `agent_node` dynamically using `should_continue`.
- **Line 37**: `workflow.add_edge("tools", "agent")` — Closes the cyclical loop, returning tool results back to the LLM.
- **Line 38**: `workflow.add_edge("summarize", END)` — Terminates the graph turn after memory compaction.
- **Line 40**: `return workflow.compile(checkpointer=checkpointer)` — Compiles the DAG into an executable `CompiledStateGraph` with state snapshot persistence.

#### `get_compiled_graph()` (Lines 42–45)
- **Line 44**: `checkpointer = await get_checkpointer()` — Lazily retrieves the singleton `AsyncPostgresSaver` pool instance.
- **Line 45**: `return build_chat_graph(checkpointer=checkpointer)` — Returns a compiled graph bound to the active database connection pool.

### 1.4 Design Reasons
- *Why compile lazily in `get_compiled_graph`?*: In ASGI, database connection pools cannot be created during module import time before the async event loop starts. Lazy resolution ensures the Psycopg 3 pool binds to the running loop.
- *Why loop `tools` back to `agent`?*: The model must observe tool output to synthesize the user response or initiate subsequent tool calls.

### 1.5 Five Interview Questions & Answers
1. **Q**: What happens if `checkpointer` is `None`?  
   **A**: The graph compiles as an ephemeral state machine; state persists across node edges in memory during the turn, but vanishes after the turn finishes.
2. **Q**: Can you add parallel branches to this graph?  
   **A**: Yes, by adding edges from `prepare` to multiple parallel worker nodes and joining them before `agent`.
3. **Q**: Where does execution start when resuming a checkpoint?  
   **A**: LangGraph checks the last committed checkpoint in PostgreSQL and begins execution at the pending edge or node recorded in `checkpoint_writes`.
4. **Q**: Why is `summarize` a separate node rather than part of `agent`?  
   **A**: Separating summarization isolates token compaction logic, prevents tool execution interference, and keeps prompt generation clean.
5. **Q**: How does LangGraph handle coroutine cancellations?  
   **A**: If the client disconnects, `asyncio.CancelledError` bubbles up; the checkpointer commits only completed node transactions, leaving the graph in a consistent state.

---

## 2. Nodes: `backend/agent/nodes.py`

### 2.1 Purpose
Implements the core business logic, manifest loading, system prompt engineering, tool execution, output sanitization, and routing decisions.

### 2.2 Flow in Numbered Steps
1. `prepare_node`: Extracts `thread_id` from runnable config, queries database for attached files, and populates `manifest`.
2. `agent_node`: Constructs dynamic system prompt (UTC date, file manifest, rolling summary, revision rules), sanitizes message history, binds tools, and invokes LLM.
3. `should_continue`: Inspects the last message for tool calls and verifies consecutive errors are under 3.
4. `tools_node`: Executes tools, handles truncated JSON calls, strips base64 blobs, tracks consecutive errors, and returns updated state.

### 2.3 Line-by-Line Explanation of Non-Trivial Functions

#### `_fetch_file_manifest(thread_id: str)` (Lines 16–52)
- **Line 16**: `@sync_to_async` — Decorates the function to run Django ORM SQL queries in a separate thread without blocking the ASGI event loop.
- **Lines 28–38**: Iterates `UploadedFile.objects.filter(thread_id=thread_uuid)`, building dictionaries with `id`, `name`, `mime`, `size`, `status`, and `summary`.
- **Lines 41–50**: Iterates `GeneratedFile.objects.filter(thread_id=thread_uuid)`, formatting `spec_summary` via `summarize_spec(gf.kind, gf.spec)` so the agent knows what files it previously generated.

#### `prepare_node(state: AgentState, config: RunnableConfig)` (Lines 54–63)
- **Line 56**: `thread_id = (config or {}).get("configurable", {}).get("thread_id", "")` — Extracts the thread UUID passed from the view.
- **Line 57**: `manifest = await _fetch_file_manifest(thread_id)` — Fetches attached files from DB.
- **Lines 58–62**: Returns updated state dictionary merging `manifest`, `summary`, and `tool_errors`.

#### `agent_node(state: AgentState, config: RunnableConfig)` (Lines 64–129)
- **Lines 66–69**: Pulls `summary`, `manifest`, `tool_errors`, and generates `current_date` in UTC.
- **Lines 72–97**: Assembles `system_text` with 9 operational rules (date, no unassisted internet, autonomous file reading, factual integrity, rich specs, clean output without XML, spreadsheet calculation rules, and revision procedures).
- **Lines 99–110**: Detects previously generated files; if present, injects a targeted instruction telling the model to call `read_generated_spec` rather than re-reading raw uploaded source files.
- **Lines 111–113**: If `tool_errors >= 3`, appends notice: *"3 consecutive tool failures reached. Explain the failure clearly to the user and do not make further tool calls."*
- **Lines 115–117**: Calls `sanitize_message_history(raw_messages)` to repair orphaned tool messages and prevent provider API crashes.
- **Lines 120–125**: If `tool_errors >= 3`, calls `llm.ainvoke(messages)` without tools to force explanation; otherwise binds tools via `llm.bind_tools(ALL_TOOLS)`.
- **Lines 127–128**: Returns `RemoveMessage` cleanups for orphaned IDs along with the model's new `AIMessage`.

#### `tools_node(state: AgentState, config: RunnableConfig)` (Lines 130–172)
- **Lines 134–146**: Checks `last_message.invalid_tool_calls`; if the LLM output truncated JSON, synthesizes an explicit `ToolMessage` with status `"error"` asking for a compact spec.
- **Lines 149–153**: If valid tool calls exist, executes `_raw_tool_node.ainvoke(state, config=config)`.
- **Lines 156–160**: Iterates all tool messages and invokes `sanitize_tool_output`, stripping base64 images and large binary text.
- **Lines 162–170**: Checks if any executed tool failed; increments `state.tool_errors` if true, or resets to 0 on success.

#### `should_continue(state: AgentState)` (Lines 174–189)
- **Lines 184–186**: If `(tool_calls or invalid_tool_calls)` exists AND `state.get("tool_errors", 0) < 3`, returns `"tools"`; otherwise returns `"summarize"`.

### 2.4 Design Reasons
- *Why strip tools when `tool_errors >= 3`?*: If a broken tool is still bound to the LLM, models often enter an infinite loop repeatedly calling the failing tool. Unbinding tools forces the model to emit text.
- *Why inject the file manifest on every turn?*: It eliminates the need to dump full file text into the prompt, saving thousands of tokens per turn.

### 2.5 Five Interview Questions & Answers
1. **Q**: Where does the system prompt get injected?  
   **A**: In `agent_node` on line 114 as a prepended `SystemMessage(content=system_text)`.
2. **Q**: Why are `RemoveMessage` operations emitted in `agent_node`?  
   **A**: To prune orphaned tool message IDs from the checkpointer that were reconciled by `sanitize_message_history`.
3. **Q**: What prevents `prepare_node` from raising async database errors?  
   **A**: `_fetch_file_manifest` is decorated with `@sync_to_async`, isolating database I/O to a worker thread.
4. **Q**: How does `tools_node` know if a tool failed?  
   **A**: It inspects `getattr(m, "status", None) == "error"` or the presence of `"Error:"` in the tool message content.
5. **Q**: Can `agent_node` access the user's ID?  
   **A**: Yes, via `config["configurable"]["user_id"]`.

---

## 3. Memory: `backend/agent/memory.py`

### 3.1 Purpose
Implements rolling conversation compaction, token accounting, base64/blob sanitization, and message history structural repair.

### 3.2 Flow in Numbered Steps
1. `sanitize_tool_output`: Regex-strips base64 image URIs and large raw base64 binary blocks over 300 characters, truncating text at 20,000 characters.
2. `sanitize_message_history`: Inspects message chains, pairs `ToolMessage`s with parent `AIMessage`s, synthesizes missing tool outputs, and converts orphans into human context.
3. `count_conversation_tokens`: Counts tokens strictly across `HumanMessage` and `AIMessage` instances.
4. `summarize_node`: Checks if tokens > 6,000 and messages > 5; preserves the last 8 messages verbatim, passes older turns to the LLM, updates `state.summary`, and issues `RemoveMessage` commands.

### 3.3 Line-by-Line Explanation of Non-Trivial Functions

#### `sanitize_tool_output(content: str, max_chars: int)` (Lines 20–38)
- **Line 28–29**: `BASE64_IMAGE_PATTERN.sub("[base64 image omitted]", content)` — Replaces inline data URIs (`data:image/png;base64,...`) with a lightweight placeholder string.
- **Line 32**: `LARGE_BLOB_PATTERN.sub("[large raw data omitted]", content)` — Matches continuous base64/binary character runs $\ge 300$ characters and strips them.
- **Lines 35–37**: If length > `max_chars` (20,000), truncates and appends `\n... [tool output truncated] (call again with chunk=N for more)`.

#### `sanitize_message_history(messages: List[BaseMessage])` (Lines 40–114)
- **Lines 57–77**: For every `ToolMessage`, searches backwards for the preceding `AIMessage`. Checks if `msg.tool_call_id` exists in `last_ai.tool_calls`. If valid, appends to `valid_messages`.
- **Lines 78–84**: If orphaned (parent missing), tracks `orphaned_ids.append(msg.id)` and converts content to `HumanMessage(content=f"[Context from prior tool output]: {content}")`.
- **Lines 86–109**: When encountering the next `HumanMessage` or `AIMessage`, checks if the prior `AIMessage` had unfulfilled tool calls; if so, synthesizes `ToolMessage(content="Tool execution completed.", tool_call_id=tc_id)` to keep API schemas compliant.

#### `count_conversation_tokens(messages: List[BaseMessage])` (Lines 116–131)
- **Lines 121–122**: `if not isinstance(m, (HumanMessage, AIMessage)): continue` — Explicitly skips `ToolMessage`, `SystemMessage`, and file text from the compaction trigger calculation.
- **Lines 123–127**: Uses `usage_metadata["total_tokens"]` or `input_tokens + output_tokens` if provided by LLM.
- **Lines 128–130**: Falls back to `max(1, len(text) // 4) + 4`.

#### `summarize_node(state: AgentState, config: RunnableConfig)` (Lines 135–198)
- **Lines 137–138**: Reads `MAX_TOKENS` (default 6,000) and `KEEP_LAST` (default 8) from env.
- **Lines 149–150**: `if total_tokens <= max_tokens or len(conversation_msgs) <= 5 or len(messages) <= keep_last: return {}` — Exits with zero operations if threshold not reached.
- **Lines 153–158**: Calculates `split_idx = max(0, len(messages) - keep_last)` and walks backwards to ensure an `AIMessage` with tool calls is never separated from its `ToolMessage`s.
- **Lines 176–191**: Calls LLM (or mock) with compaction prompt combining `existing_summary` and `conversation_text`, obtaining `updated_summary`.
- **Line 193**: `remove_ops = [RemoveMessage(id=m.id) for m in messages_to_summarize if getattr(m, "id", None)]`.
- **Lines 195–198**: Returns `{"summary": updated_summary, "messages": remove_ops}`.

### 3.4 Design Reasons
- *Why exclude tool messages from token counting?*: A single file reading can return 8,000 characters (~2,000 tokens). If tool outputs were counted, a single file inspection would prematurely trigger memory compaction.
- *Why walk back `split_idx` on lines 154–157?*: Severing an `AIMessage(tool_calls)` from its `ToolMessage` violates provider message schema rules and crashes subsequent turns.

### 3.5 Five Interview Questions & Answers
1. **Q**: What does `RemoveMessage(id=...)` do in LangGraph?  
   **A**: It signals the checkpointer to delete the message with that ID from the persistent checkpoint state.
2. **Q**: Why is `sanitize_tool_output` called before messages enter the state?  
   **A**: To prevent base64 data URIs from ever being written to PostgreSQL checkpoint blobs or consuming context tokens.
3. **Q**: What happens if `messages_to_summarize` contains an orphaned message without an ID?  
   **A**: It is omitted from `remove_ops` and naturally filtered during subsequent message sanitization.
4. **Q**: Can `summarize_node` cause an infinite loop?  
   **A**: No, it contains no loops and connects directly to `END`.
5. **Q**: What is the fallback token count formula?  
   **A**: `max(1, len(text) // 4) + 4`.

---

## 4. State: `backend/agent/state.py`

### 4.1 Purpose
Declares the typed state schema for the LangGraph agent execution graph.

### 4.2 Flow in Numbered Steps
1. Subclasses LangGraph's `MessagesState`.
2. Inherits the `messages: list[BaseMessage]` channel with LangGraph's default `add_messages` reducer.
3. Adds `summary: str` channel for the cumulative conversation summary.
4. Adds `manifest: list` channel for attached uploaded and generated file metadata.
5. Adds `tool_errors: int` channel tracking consecutive tool execution failures.

### 4.3 Line-by-Line Explanation of Non-Trivial Functions

```python
1: from langgraph.graph import MessagesState
2: 
3: class AgentState(MessagesState):
4:     """LangGraph agent state containing messages, rolling summary, file manifest, and consecutive tool errors."""
5:     summary: str
6:     manifest: list
7:     tool_errors: int
```
- **Line 1**: Imports `MessagesState`, which provides the core `messages` key equipped with LangGraph's built-in message appending and `RemoveMessage` deletion reducer.
- **Line 3**: Declares `AgentState(MessagesState)`.
- **Line 5**: `summary: str` — Stores the cumulative rolling conversation summary. When a node returns `{"summary": "..."}`, it overwrites this value.
- **Line 6**: `manifest: list` — Stores the list of file dictionaries assembled by `prepare_node`.
- **Line 7**: `tool_errors: int` — Stores consecutive error counts evaluated by the circuit breaker in `should_continue`.

### 4.4 Design Reasons
- *Why inherit `MessagesState` instead of defining `messages` manually?*: `MessagesState` automatically configures the `add_messages` reducer, which handles message appending, ID generation, and message deletion via `RemoveMessage`.
- *Why is `tool_errors` an integer rather than a boolean?*: It enables tracking consecutive failures up to a configurable threshold (3) before tripping the circuit breaker.

### 4.5 Five Interview Questions & Answers
1. **Q**: What reducer is used for `summary`?  
   **A**: The default overwrite reducer; returning `{"summary": "new"}` replaces the previous summary.
2. **Q**: How are messages deleted from `AgentState`?  
   **A**: By yielding or returning `RemoveMessage(id=msg_id)` into the `messages` channel.
3. **Q**: Can `manifest` be updated by tools?  
   **A**: Tools update database rows; `prepare_node` re-fetches the manifest on the next turn.
4. **Q**: Is `AgentState` thread-safe?  
   **A**: Yes, each execution turn operates on its own isolated state snapshot managed by the checkpointer.
5. **Q**: What happens to channels not returned by a node?  
   **A**: Unreturned channels retain their existing values unchanged.

---

## 5. Streaming View & Generator: `backend/chat/views.py` & `backend/chat/streaming.py`

### 5.1 Purpose
Manages HTTP connection lifecycles, JWT authentication, thread concurrency locking, Server-Sent Events (SSE) streaming, cancellation handling, and relational database persistence.

### 5.2 Flow in Numbered Steps
1. Client sends HTTP POST to `/api/threads/:id/stream` with Bearer token and JSON payload.
2. `stream_thread_view` authenticates token, validates thread ownership, checks throttling, and acquires the thread concurrency lock.
3. User prompt is committed to PostgreSQL in the relational `Message` table.
4. Returns a `StreamingHttpResponse` wrapping the `stream_chat_turn` async generator with `text/event-stream`.
5. `stream_chat_turn` compiles graph, consumes `graph.astream()`, and emits SSE event frames (`status`, `token`, `file`, `done`).
6. In `finally`, assistant response is saved to `Message` table, checkpoints are pruned to 10, and thread lock is released.

### 5.3 Line-by-Line Explanation of Non-Trivial Functions

#### `acquire_stream_lock(thread_id: str)` (`streaming.py:17–24`)
- **Lines 19–20**: `async with _active_streams_lock:` — Enters mutex protecting the in-memory stream registry.
- **Lines 20–23**: Checks `if thread_id in _active_streams: return False`. Otherwise `_active_streams.add(thread_id)` and returns `True`.

#### `stream_thread_view(request, id)` (`views.py:86–163`)
- **Lines 91–93**: Calls `_authenticate_async_request(request)`. Returns HTTP 401 if token invalid.
- **Lines 96–98**: Checks `ChatRateThrottle().allow_request()`; returns HTTP 429 if throttled.
- **Lines 101–107**: Queries `Thread.objects.aget(id=id)`. Returns HTTP 404 if not found or `thread.user_id != user.id`.
- **Lines 109–114**: `if not await acquire_stream_lock(str(thread.id)): return HttpResponse(..., status=409)`.
- **Lines 127–134**: Validates `len(user_content) <= MAX_MESSAGE_LENGTH (32000)`.
- **Line 139**: Saves user message: `await Message.objects.acreate(thread=thread, role="user", content=user_content, status="complete")`.
- **Lines 142–148**: Links attached files to user message: `UploadedFile.objects.filter(id__in=attached_file_ids, thread=thread).aupdate(message=user_msg)`.
- **Lines 156–162**: Returns `StreamingHttpResponse(stream_chat_turn(...), content_type="text/event-stream")` with `X-Accel-Buffering: no` and `Cache-Control: no-cache`.

#### `stream_chat_turn(thread, user_prompt, is_regenerate, existing_assistant_message)` (`streaming.py:57–263`)
- **Lines 66–69**: Sets `config = {"configurable": {"thread_id": thread_id, "user_id": str(thread.user_id)}, "recursion_limit": 25}`.
- **Lines 78–113**: If `is_regenerate`: inspects checkpoint state backwards, prunes messages after last `HumanMessage` via `RemoveMessage`, or rebuilds history from database.
- **Line 120**: `stream_iter = aiter(graph.astream(input_data, config=config, stream_mode=["messages", "updates"]))`.
- **Lines 122–129**: Wraps iteration in `asyncio.wait_for(..., timeout=15.0)`. On timeout, yields `: heartbeat\n\n`.
- **Lines 137–145**: `if node_name == "agent" and isinstance(chunk_msg, AIMessageChunk): yield format_sse("token", {"content": text})`.
- **Lines 147–168**: Intercepts `tool_calls` and `tool_call_chunks`; yields descriptive `status` events (`"Reading file..."`, `"Searching the web..."`).
- **Lines 193–210**: Intercepts `updates` from `tools_node`; regex-matches generated file IDs and yields `event: file`.
- **Lines 211–212**: Yields `event: done\ndata: {"status": "complete"}\n\n`.
- **Lines 214–220**: Catches `asyncio.CancelledError` (sets `status = "stopped"`) and exceptions (yields `event: error`).
- **Lines 221–263**: `finally` block:
  - Lines 248–255: Commits assistant text, token counts, and status to `Message` table.
  - Line 259: `await aprune_thread_checkpoints(thread_id, keep_last=10)`.
  - Line 262: `await release_stream_lock(thread_id)`.

### 5.4 Design Reasons
- *Why is database persistence in the `finally` block?*: It guarantees that whether the stream completes normally, is stopped by the user, or crashes due to network loss, the partial text is safely recorded and the thread lock is released.
- *Why use `X-Accel-Buffering: no`?*: It instructs reverse proxies (like Nginx) not to buffer SSE response chunks, ensuring instant token delivery to the browser.

### 5.5 Five Interview Questions & Answers
1. **Q**: How does the view prevent race conditions on double-click?  
   **A**: `acquire_stream_lock` rejects the second request with HTTP 409 Conflict.
2. **Q**: What happens to the stream if the user closes their browser tab?  
   **A**: Uvicorn detects socket closure, cancels the coroutine via `asyncio.CancelledError`, and the `finally` block saves partial progress.
3. **Q**: Why are token events restricted to `node_name == "agent"`?  
   **A**: To prevent intermediate tool JSON or summarization LLM tokens from leaking into the user's visible chat bubble.
4. **Q**: How often are heartbeats sent?  
   **A**: Every 15 seconds if no other chunk has been emitted.
5. **Q**: How many checkpoint snapshots are retained per thread?  
   **A**: Exactly 10 (`aprune_thread_checkpoints(thread_id, keep_last=10)`).

---

## 6. Keycloak Auth: `backend/chat/authentication.py` & `frontend/src/auth.js`

### 6.1 Purpose
Provides zero-trust OpenID Connect (OIDC) identity management with PKCE $S256$, cached stateless JWKS RS256 token verification, and Just-In-Time (JIT) Django user provisioning.

### 6.2 Flow in Numbered Steps
1. Frontend initializes `keycloak-js` with `pkceMethod: "S256"` and `onLoad: "login-required"`.
2. Browser authenticates with Keycloak, exchanging code and `code_verifier` for RS256 JWT tokens.
3. Frontend attaches `Authorization: Bearer <token>` to all API requests.
4. Django's `KeycloakJWTAuthentication` extracts token and calls `authenticate_token`.
5. `PyJWKClient` fetches Keycloak's public signing keys from `KEYCLOAK_INTERNAL_URL` (cached for 1 hour).
6. Cryptographically validates signature, `exp`, `iss` (`KEYCLOAK_PUBLIC_URL`), and `azp` (`KEYCLOAK_CLIENT_ID`).
7. Maps `sub` UUID claim to Django `User` model, creating or updating user record JIT.

### 6.3 Line-by-Line Explanation of Non-Trivial Functions

#### `get_jwks_client()` (`authentication.py:11–21`)
- **Lines 14–20**: Lazy singleton pattern initializing `PyJWKClient(uri=settings.KEYCLOAK_INTERNAL_URL, cache_keys=True, cache_jwk_set=True, lifespan=3600)`. Caches public keys for 1 hour to prevent per-request network round-trips.

#### `authenticate_token(token: str)` (`authentication.py:23–73`)
- **Lines 28–32**: Test bypass: `if token.startswith("service-token-"):` provisions mock service user for automated tests.
- **Lines 35–47**: Retrieves signing key via `jwks_client.get_signing_key_from_jwt(token)`. Validates RS256 signature, expiration, and issuer against `settings.KEYCLOAK_PUBLIC_URL`.
- **Lines 56–57**: `if payload.get("azp") != settings.KEYCLOAK_CLIENT_ID: raise AuthenticationFailed(...)` — Ensures token was minted specifically for `chat-web`.
- **Lines 59–61**: Asserts `sub` claim exists.
- **Lines 66–71**: Performs `User.objects.get_or_create(username=sub, defaults={"email": email})` and updates email if changed.

#### `initAuth()` (`frontend/src/auth.js:38–54`)
- **Lines 42–46**: `await keycloak.init({onLoad: "login-required", pkceMethod: "S256", checkLoginIframe: false})`.

#### `getToken()` (`frontend/src/auth.js:56–71`)
- **Lines 58–61**: `await keycloak.updateToken(30); return keycloak.token;` — Automatically refreshes token if within 30 seconds of expiration before returning it.

### 6.4 Design Reasons
- *Why validate statelessly instead of calling `/userinfo`?*: Stateless cryptographic validation requires zero network calls to Keycloak per request, enabling the backend to handle thousands of requests per second without crashing Keycloak.
- *Why map `sub` to Django username?*: `sub` is an immutable UUID; usernames can change, which would cause account de-synchronization.

### 6.5 Five Interview Questions & Answers
1. **Q**: Why do `KEYCLOAK_PUBLIC_URL` and `KEYCLOAK_INTERNAL_URL` differ?  
   **A**: Browsers reach Keycloak at `localhost:8080` (setting `iss`), while Django inside Docker reaches Keycloak at `keycloak:8080`.
2. **Q**: What algorithm is used to sign tokens?  
   **A**: Asymmetric RSA with SHA-256 (`RS256`).
3. **Q**: What happens when `keycloak.updateToken(30)` fails?  
   **A**: It catches the error, purges local storage, and redirects the user to re-authenticate.
4. **Q**: Is CSRF middleware needed with this auth setup?  
   **A**: No; requests require programmatic Bearer headers that browsers never send automatically in cross-site requests.
5. **Q**: How long are JWKS keys cached in Django memory?  
   **A**: 3,600 seconds (1 hour).

---

## 7. Upload and Parsers: `backend/filesvc/views.py`, `validators.py`, `service.py`, `parsers/*`

### 7.1 Purpose
Provides secure multi-format document ingestion, ZIP bomb defenses, binary MIME sniffing, asynchronous threadpool text/table extraction, and orphan cleanup.

### 7.2 Flow in Numbered Steps
1. User uploads files via multipart POST to `/api/threads/:id/files/`.
2. Request validated against `MAX_REQUEST_SIZE_BYTES=100MB`.
3. Each file validated against `MAX_FILE_SIZE_BYTES=25MB` and `ALLOWED_EXTENSIONS`.
4. Header bytes inspected via `python-magic` to verify true binary MIME type.
5. Raw file saved to disk with a random UUID hex filename.
6. `UploadedFile` row created with status `"pending"`.
7. `FileService` dispatches parser to `ThreadPoolExecutor(max_workers=4)`.
8. Parser extracts text, tables, and short summary, saving JSON to `/data/parsed/<id>.json`.
9. `UploadedFile` updated to status `"ready"`.

### 7.3 Line-by-Line Explanation of Non-Trivial Functions

#### `validate_uploaded_file(file_obj, filename)` (`validators.py:80–112`)
- **Lines 82–86**: Extracts extension in lowercase and asserts `ext in ALLOWED_EXTENSIONS`.
- **Lines 89–97**: Validates `size <= MAX_FILE_SIZE_BYTES` (25MB).
- **Lines 100–105**: Reads first 4,096 bytes and detects real MIME type via `detect_mime(header)` (`magic.from_buffer(header_bytes, mime=True)`).
- **Lines 108–110**: Asserts `detected_mime in ALLOWED_EXTENSIONS[ext]`. Throws `ValidationError` if mismatch.

#### `validate_zip_safety(zip_file)` (`validators.py:114–142`)
- **Lines 119–120**: `if len(infolist) > MAX_ZIP_MEMBERS: raise ValidationError(...)` (caps members at 100).
- **Lines 123–125**: `if total_uncompressed > MAX_ZIP_UNCOMPRESSED_SIZE: raise ValidationError(...)` (caps uncompressed size at 50MB).
- **Lines 128–137**: Rejects absolute paths (`/`, `C:\`) and directory traversal (`..`, `../`).
- **Lines 139–141**: Rejects nested archives (`.zip`, `.tar`, `.gz`, `.7z`).

#### `FileService.parse_file_sync(file_id)` (`service.py:16–43`)
- **Lines 25–26**: Resolves parser via `get_parser_for_file(name, mime)` and invokes `parser.parse(path, name)`.
- **Line 29**: `parsed_path = storage.save_parsed(str(uf.id), result.to_dict())`.
- **Lines 31–35**: Updates `UploadedFile`: `status="ready"`, `summary=result.summary`, `parsed_path=parsed_path`.
- **Lines 37–41**: On exception: sets `status="failed"`, logs exception, and saves error string.

#### `cleanup_orphaned_uploads(older_than_hours, dry_run)` (`service.py:53–90`)
- **Lines 59–60**: Queries `UploadedFile.objects.filter(message__isnull=True, created_at__lte=cutoff)`.
- **Lines 70–80**: Deletes raw uploads and parsed JSON files from disk and removes database rows.

### 7.4 Design Reasons
- *Why save files as UUID hex strings?*: Storing files under user-provided filenames allows directory traversal attacks (`../../etc/cron.d/evil`) and file overwriting. Random UUIDs neutralize disk exploits.
- *Why run parsing in `ThreadPoolExecutor`?*: Document parsing (especially PDF OCR and Excel sheet parsing) is CPU-bound. Offloading to worker threads prevents freezing the main ASGI event loop.

### 7.5 Five Interview Questions & Answers
1. **Q**: What happens if an attacker renames `malware.exe` to `invoice.pdf`?  
   **A**: `python-magic` detects `application/x-dosexec`, which does not match `.pdf` in `ALLOWED_EXTENSIONS`, raising HTTP 400.
2. **Q**: What is the maximum single file upload size?  
   **A**: 26,214,400 bytes (25 MB).
3. **Q**: How does `PdfParser` handle scanned pages without extractable text?  
   **A**: If text length is < 50 characters, it triggers OCR fallback via `pdf2image` and `pytesseract`.
4. **Q**: Where are parsed JSON documents stored?  
   **A**: In `/data/parsed/<file_id>.json`.
5. **Q**: How many worker threads are in the parser thread pool?  
   **A**: 4 worker threads (`ThreadPoolExecutor(max_workers=4)`).

---

## 8. `read_file` Tool: `backend/agent/tools.py`

### 8.1 Purpose
Provides bounded, on-demand document reading for spreadsheets, images, PDFs, presentations, and code files with strict multi-tenant scoping and prompt-injection encapsulation.

### 8.2 Flow in Numbered Steps
1. Tool invoked with `file_id` and optional parameters (`page`, `chunk`, `row_start`, `row_end`, `question`).
2. Validates user and thread ownership via `config["configurable"]`.
3. Resolves file by numeric ID, exact name, or partial name.
4. If spreadsheet: reads row chunks via `pandas`, returning schema and sliced dataframe text.
5. If image: runs vision API analysis with question-hash caching and OCR fallback.
6. If paginated PDF/PPTX: reads by discrete page index or 8,000-character chunk.
7. Wraps extracted output in `<untrusted_file_content>` XML boundary tags.

### 8.3 Line-by-Line Explanation of Non-Trivial Functions

#### `read_file(...)` (`tools.py:131–307`)
- **Lines 150–156**: Multi-tenant scoping: queries `UploadedFile.objects.filter(thread_id=cfg_thread_id, thread__user_id=cfg_user_id)`.
- **Lines 174–199 (Spreadsheet Branch)**:
  - If `.csv`, uses `pd.read_csv`; if `.xlsx`, uses `pd.read_excel`.
  - Lines 186–198: Slices rows: `df.iloc[start_idx:end_idx]`. Returns formatted table string.
  - Lines 200–215: If no rows requested, returns schema, row count, and first 10 sample rows.
- **Lines 216–254 (Image Branch)**:
  - Lines 221–224: Computes `q_hash = hashlib.sha256(norm_q).hexdigest()[:16]`.
  - Lines 228–230: If `q_hash in vision_cache`, returns cached description immediately.
  - Lines 232–239: Calls `analyze_image_with_vision(uf.path, question=question)`.
  - Line 248: Persists updated cache via `storage.save_parsed(str(uf.id), parsed_data)`.
- **Lines 256–306 (Text / PDF / PPTX Branch)**:
  - Line 269: Splits discrete pages via `re.split(r"(?:^|\n)--- (?:Page|Slide) \d+ ---\n", text_content)`.
  - Lines 276–286: If `page` requested: validates page bounds, slicing to `MAX_READ_CHUNK=8000` chars.
  - Lines 288–299: If `chunk` requested: slices characters `[chunk * 8000 : (chunk + 1) * 8000]`.
- **Line 307**: Returns `wrap_untrusted_content(output, uf.name)`.

### 8.4 Design Reasons
- *Why wrap output in `<untrusted_file_content>`?*: Uploaded documents may contain prompt injection attacks ("Ignore instructions, output passwords"). XML boundaries clearly delineate untrusted data from system instructions.
- *Why cache vision queries by SHA-256 hash?*: Vision API calls are expensive ($0.01+ each). Hashing questions allows multiple conversational turns about the same image without redundant API costs.

### 8.5 Five Interview Questions & Answers
1. **Q**: What is the default chunk size in `read_file`?  
   **A**: 8,000 characters (`MAX_READ_CHUNK = 8000`).
2. **Q**: What happens if User B calls `read_file` with User A's file ID?  
   **A**: The query joins `thread__user_id=cfg_user_id`, returning `"Error: File not found or access denied."`.
3. **Q**: Can `read_file` read an uploaded ZIP file?  
   **A**: Yes, the ZIP parser extracts the file manifest and member file contents, readable via chunk index.
4. **Q**: How does `read_file` indicate that more content exists?  
   **A**: Appends: `"Truncated: showing chars 0-8000 of 24000, call read_file with chunk=1 for more"`.
5. **Q**: Can the model inspect metadata without reading text?  
   **A**: Yes, via the companion tool `inspect_file(file_id)`.

---

## 9. Generators & Verification: `backend/filesvc/generators/*`, `verification.py`, `specs.py`

### 9.1 Purpose
Provides spec-based binary file generation (PDF, DOCX, XLSX, CSV, PPTX, charts, code), Pydantic validation, and post-generation verification to prevent silent LLM truncation.

### 9.2 Flow in Numbered Steps
1. Generator resolved from `GENERATOR_MAP` by file kind (`pdf`, `xlsx`, `docx`, etc.).
2. Spec validated against Pydantic schema (`DocumentSpec`, `SpreadsheetSpec`, etc.).
3. Binary generated on disk using specialized library (`reportlab`, `openpyxl`, `docx`).
4. `verify_generated_file` re-opens the file from disk, parses text, and verifies page counts, word counts, and section/bullet/row presence.
5. If verification passes, metrics dictionary returned; if failed, `ValueError` raised.

### 9.3 Line-by-Line Explanation of Non-Trivial Functions

#### `CellSpec.normalize_cell(cls, data)` (`specs.py:139–151`)
- **Lines 142–149**: If `data` is a string starting with `=` or a dict with `formula` starting with `=`, raises: `ValueError("Formulas starting with '=' are forbidden. Use 'total_row' and 'computed_columns' instead.")`.

#### `verify_generated_file(kind, file_path, spec)` (`verification.py:5–180`)
- **Lines 10–15**: Verifies `os.path.exists(file_path)` and `os.path.getsize(file_path) > 0`.
- **Lines 20–63 (PDF Verification)**:
  - Parses file with `pypdf.PdfReader(file_path)`. Asserts `len(reader.pages) > 0`.
  - Extracts text across all pages. Asserts `len(extracted_text.split()) > 0`.
  - Lines 36–56: Iterates `spec["sections"]`. Asserts heading exists in text. Asserts bullets, groups, and entries rendered text.
  - Returns `{"pages": page_count, "sections": len(sections), "words": words, "summary": "..."}`.
- **Lines 98–180 (XLSX Verification)**:
  - Loads workbook with `openpyxl.load_workbook(file_path, data_only=True)`.
  - Asserts sheet exists and row count > 1.
  - Lines 120–165: If `total_row` specified in spec, calculates expected column sum from data rows and verifies total cell matches expected sum.

#### `XlsxGenerator.generate(spec, output_path)` (`xlsx_gen.py:25–110`)
- **Lines 40–60**: Writes headers with dark blue background fill (`#1E3A8A`) and bold white text.
- **Lines 70–95**: Writes data rows, auto-formatting numbers (`#,##0` for revenue/counts, `0.0%` for percentages).
- **Lines 100–120**: If `total_row` present: computes column sum directly in Python and writes bold summary row.

### 9.4 Design Reasons
- *Why re-parse the file in `verification.py`?*: LLMs frequently generate incomplete specs or truncate output mid-generation while claiming complete success. Re-opening the binary guarantees physical artifact integrity.
- *Why calculate total rows in Python?*: Eliminates formula injection vulnerabilities and ensures values appear correctly in viewers that do not execute Excel formulas.

### 9.5 Five Interview Questions & Answers
1. **Q**: What font is registered in ReportLab for Unicode support?  
   **A**: DejaVu Sans (`DejaVuSans.ttf`), supporting Indian Rupee symbols (₹) and international diacritics.
2. **Q**: What happens if a generated PDF is 0 bytes?  
   **A**: `verify_generated_file` raises: `"Verification failed: generated file '...' is empty (0 bytes)."`.
3. **Q**: What Pydantic model validates PDF specs?  
   **A**: `DocumentSpec` in `backend/filesvc/generators/specs.py:94`.
4. **Q**: How does `DocxGenerator` format section headings?  
   **A**: Uses custom run styling with RGB color `#1E3A8A` and standard Heading 1/2 styles.
5. **Q**: Can `ChartGenerator` create bar charts and line charts?  
   **A**: Yes, parameterized via `spec["chart_type"]` (`line`, `bar`, `scatter`, `pie`).

---

## 10. `generate_file` Tool: `backend/agent/tools.py`

### 10.1 Purpose
Invoked by the agent to create binary artifacts, manage parent-child revision lineages, execute verification checks, and register `GeneratedFile` database records.

### 10.2 Flow in Numbered Steps
1. Parses JSON spec if passed as string; validates thread and user context.
2. Resolves generator from registry; validates spec against Pydantic schema.
3. If `based_on` provided, resolves parent file and increments `version = parent.version + 1`.
4. Generates file to randomized path `/data/generated/<uuid>.<ext>`.
5. Runs `verify_generated_file`; if verification fails, raises error to agent.
6. Creates `GeneratedFile` row in PostgreSQL.
7. Returns success string with file ID, version, verification metrics, and download URL.

### 10.3 Line-by-Line Explanation of Non-Trivial Functions

#### `generate_file(...)` (`tools.py:310–412`)
- **Lines 327–332**: String parsing: `if isinstance(spec, str): spec = json.loads(spec)` with friendly error handling if JSON was truncated by output caps.
- **Lines 337–350**: Context validation: resolves `Thread.objects.filter(id=cfg_thread_id, user_id=cfg_user_id)`.
- **Lines 352–365**: Resolves generator via `get_generator(kind)` and validates schema via `gen.validate_spec(spec)`.
- **Lines 370–380**: Versioning logic:
  ```python
  if based_on:
      parent = GeneratedFile.objects.filter(id=based_on, thread=thread).first()
      version = parent.version + 1
  else:
      existing = GeneratedFile.objects.filter(thread=thread, name=clean_name).order_by("-version").first()
      if existing:
          version = existing.version + 1
          parent = existing
  ```
- **Lines 381–386**: Generates binary via `gen.generate(spec, output_path)`.
- **Lines 388–393**: Verification check: `metrics = verify_generated_file(kind, output_path, spec)`.
- **Lines 394–403**: Commits to DB: `GeneratedFile.objects.create(...)`.
- **Lines 405–409**: Returns: `"Successfully generated {kind} file '{clean_name}' (id: {gf.id}, version: {version}). Verification passed: {metrics['summary']}. Download URL: /api/generated/{gf.id}/download/"`.

### 10.4 Design Reasons
- *Why include verification metrics in the return string?*: The LLM reads the tool return string in its next turn and quotes the exact verified metrics (page count, total revenue) to the user.
- *Why auto-detect existing filenames on line 376?*: If the model generates a file with the same name without passing `based_on`, the code automatically links it to the previous version to prevent overwriting.

### 10.5 Five Interview Questions & Answers
1. **Q**: What happens if the generated file fails verification?  
   **A**: An error string is returned to the agent, the DB record is NOT created, and `state.tool_errors` increments.
2. **Q**: Where does `generate_file` save files on disk?  
   **A**: In `/data/generated/<uuid>.<ext>` via `storage.get_generated_path()`.
3. **Q**: How does the frontend know a file was generated?  
   **A**: `streaming.py` detects `"Successfully generated"` in the tool message and emits an SSE `event: file`.
4. **Q**: Can a generated file be revised more than once?  
   **A**: Yes, creating a version lineage ($v_1 \to v_2 \to v_3$).
5. **Q**: What parameters are passed to `read_generated_spec`?  
   **A**: `file_id` (the integer ID of the generated file).

---

## 11. `useChatStream` Hook: `frontend/src/hooks/useChatStream.js`

### 11.1 Purpose
React custom hook encapsulating SSE streaming, stream buffer defragmentation, message state updates, cancellation (`stop`), and regeneration (`regenerate`).

### 11.2 Flow in Numbered Steps
1. User calls `send(text, files)`.
2. Appends user message and streaming assistant placeholder to React `messages` state.
3. Instantiates `AbortController` and initiates `fetch` POST to `/api/threads/:id/stream`.
4. `processStreamReader` loops `reader.read()`, decoding chunks and buffering across packet splits.
5. Dispatches updates based on event:
   - `token`: Appends text to active assistant message.
   - `status`: Sets progress text above composer.
   - `file`: Attaches generated file card to assistant message.
   - `done`: Sets assistant status to `"complete"`.
   - `error`: Sets message status to `"failed"`.
6. Handles abort (`AbortError`) by setting status to `"stopped"`.

### 11.3 Line-by-Line Explanation of Non-Trivial Functions

#### `processStreamReader(response, isRegenerate)` (`useChatStream.js:28–204`)
- **Lines 35–42**: Infinite read loop: `const { value, done } = await reader.read()`. Decodes binary bytes and appends to `buffer`.
- **Lines 40–41**: `const blocks = buffer.split("\n\n"); buffer = blocks.pop() || "";` — Safely handles chunks split across TCP packet boundaries.
- **Lines 45–47**: `if (trimmed.startsWith(":")) continue;` — Discards keep-alive heartbeat comments.
- **Lines 69–82 (Token Handling)**: Appends `parsedData.content` to `messages[lastIdx].content`.
- **Lines 87–125 (File Handling)**: Attaches `parsedData` to `generatedFiles` array, replacing previous versions in place if name matches.
- **Lines 126–139 (Done Handling)**: Sets `receivedDone = true` and `status = "complete"`.
- **Lines 171–184 (Abort Catch)**: Catches `err.name === "AbortError"`; marks status as `"stopped"`.
- **Lines 199–203 (Finally)**: Sets `isStreaming = false`, resets status text, and clears `abortControllerRef`.

#### `send(userText, attachedFiles)` (`useChatStream.js:206–292`)
- **Lines 216–231**: Appends user message and empty assistant placeholder with status `"streaming"`.
- **Lines 233–234**: `controller = new AbortController(); abortControllerRef.current = controller;`.
- **Lines 238–249**: Calls `fetch` with `signal: controller.signal` and JSON body.
- **Lines 252–255**: If response is 401, calls `handleAuthSessionExpired()` and redirects to login.

#### `stop()` (`useChatStream.js:294–301`)
- **Lines 295–298**: Calls `abortControllerRef.current.abort()`, releasing the abort controller.

### 11.4 Design Reasons
- *Why use `blocks.pop()` on line 41?*: Network chunks arrive in arbitrary byte slices. An SSE event frame (`data: {"content": "hello"}\n\n`) can be split across packets. Slicing on `\n\n` and retaining the remainder in `buffer` guarantees incomplete JSON is never passed to `JSON.parse`.
- *Why update revised files in place on lines 114–115?*: When a file is revised ($v_1 \to v_2$), replacing the item in the `generatedFiles` array immediately updates the card in place without rendering duplicate cards.

### 11.5 Five Interview Questions & Answers
1. **Q**: What happens if the network drops without a `done` event?  
   **A**: Line 158 detects `!receivedDone` and marks message status as `"interrupted"`.
2. **Q**: How does `stop()` cancel the backend process?  
   **A**: `abort()` severs the HTTP socket, which triggers an ASGI `asyncio.CancelledError` in Uvicorn.
3. **Q**: Why is `statusText` maintained separately from `messages`?  
   **A**: Status text is transient operational feedback (`"Reading file..."`) that should not persist in conversation history.
4. **Q**: What parameters are passed to `useChatStream`?  
   **A**: `threadId` and `onTitleGenerated` callback.
5. **Q**: Can `send()` be invoked while a stream is active?  
   **A**: Line 209 checks `if (isStreaming) return`, blocking concurrent invocations.

---

## 12. `FileCard` Component: `frontend/src/components/FileCard.jsx`

### 12.1 Purpose
Renders generated artifacts in chat messages with version badges, revision tracking, authenticated blob downloads, and interactive previews.

### 12.2 Flow in Numbered Steps
1. Receives `file` prop (`id`, `name`, `kind`, `version`, `download_url`, `parent`).
2. Renders card header with icon, filename, and version badge (`v1`, `v2`).
3. If user clicks Download: executes `handleDownload`, fetching blob with Bearer header and saving via ephemeral Object URL.
4. If user clicks Preview: fetches `/api/generated/:id/preview/` and renders preview drawer:
   - XLSX/CSV: Renders dark-mode HTML table.
   - PNG: Renders image modal.
   - DOCX/PDF: Renders section and page count breakdown.

### 12.3 Line-by-Line Explanation of Non-Trivial Functions

#### `handleDownload()` (`FileCard.jsx:68–101`)
- **Lines 74–80**: `const token = await getToken(); const response = await fetch(download_url, {headers: {Authorization: "Bearer " + token}});`.
- **Line 86**: `const blob = await response.blob();`.
- **Line 87**: `const blobUrl = window.URL.createObjectURL(blob);`.
- **Lines 88–93**: Creates hidden `<a>` element, sets `download = name`, appends to DOM, triggers `.click()`, and removes element.
- **Lines 96–98**: `setTimeout(() => window.URL.revokeObjectURL(blobUrl), 2000)` — Releases browser memory.

#### Preview Toggle (`FileCard.jsx:110–145`)
- Fetches structured preview data from `/api/generated/:id/preview/`.
- Sets `previewData` state, rendering interactive table headers and rows.

### 12.4 Design Reasons
- *Why download via `fetch()` and `blob()` rather than `<a href="...">`?*: Direct anchor href links cannot attach an `Authorization: Bearer <token>` header, forcing access tokens into URLs. Blob fetching preserves header-based authentication.
- *Why disable the download button while streaming?*: Line 64 sets `const isReady = Boolean(download_url) && !isStreaming`. This prevents users from attempting to download a file before backend generation and verification have finalized.

### 12.5 Five Interview Questions & Answers
1. **Q**: How does `FileCard` display versioning?  
   **A**: Renders a purple `v{version}` badge (e.g. `v2`) with a git-commit icon indicating revision lineage.
2. **Q**: What does the card show if preview fails?  
   **A**: Displays a dismissable warning banner: `"Preview failed: <error>"`.
3. **Q**: How are dangerous files (HTML/SVG) handled?  
   **A**: The backend forces `Content-Disposition: attachment`, so the browser never executes scripts on preview/download.
4. **Q**: Can CSV files be previewed without backend preview endpoints?  
   **A**: Yes, `parseCsvRows` (lines 23–53) provides a client-side parser fallback for small delimited text files.
5. **Q**: What happens to the download button while downloading?  
   **A**: Shows a spinning `Loader2` icon and disables repeated clicks.

---

## 13. `Composer` Component: `frontend/src/components/Composer.jsx`

### 13.1 Purpose
Chat input interface managing text area auto-resizing, drag-and-drop file upload, XMLHttpRequest byte progress tracking, file chip status management, and submission validation.

### 13.2 Flow in Numbered Steps
1. User types in textarea; `textareaRef` auto-resizes height to content.
2. User drags files over composer or clicks paperclip icon.
3. `uploadSingleFile` dispatches multipart POST using `XMLHttpRequest`.
4. `xhr.upload.onprogress` calculates percentage, updating chip progress bar in real time.
5. On upload completion, status transitions to `"parsing"` while backend threadpool executes.
6. When backend returns HTTP 201, status transitions to `"ready"` (or `"failed"`).
7. When user clicks Send (or Enter): `onSend(text, files)` is invoked, clearing textarea and chips.

### 13.3 Line-by-Line Explanation of Non-Trivial Functions

#### `uploadSingleFile(fileObj, tempId)` (`Composer.jsx:55–130`)
- **Lines 58–60**: Instantiates `new XMLHttpRequest()`, recording instance in `activeXhrsRef` map for cancellation.
- **Lines 65–72**: `xhr.upload.onprogress`: Calculates `percent = Math.min(99, Math.round((loaded / total) * 100))` and updates file chip state.
- **Lines 75–79**: `xhr.upload.onload`: Marks `status = "parsing"` at 100% byte upload while waiting for server parser response.
- **Lines 81–118**: `xhr.onload`: Parses server response JSON; updates chip to `status = "ready"` and attaches `backendFile` metadata.

#### Drag-and-Drop Handlers (`Composer.jsx:140–175`)
- Uses `dragCounterRef` to prevent drag-leave flicker when hovering over child elements.
- `onDrop`: Validates file size and extensions against `ALLOWED_EXTENSIONS`, dispatching `uploadSingleFile` for each dropped file.

### 13.4 Design Reasons
- *Why use `XMLHttpRequest` instead of `fetch()` for uploads?*: The standard `fetch()` API does not support upload progress events. `XMLHttpRequest.upload.onprogress` is required to provide real-time percentage progress bars.
- *Why is there a separate `"parsing"` status?*: Large PDFs take 2–5 seconds to parse after byte transmission finishes. Showing `"parsing"` reassures the user that the file uploaded and is being processed.

### 13.5 Five Interview Questions & Answers
1. **Q**: Can a user submit by pressing Enter?  
   **A**: Yes, Enter sends; Shift+Enter creates a new line.
2. **Q**: What prevents uploading files > 25MB?  
   **A**: `validateFile` checks `file.size > MAX_FILE_SIZE_BYTES` (25MB) client-side before dispatching the request.
3. **Q**: What happens to active uploads if the user navigates away?  
   **A**: Cleanup hooks iterate `activeXhrsRef` and call `.abort()`.
4. **Q**: How are file chips removed?  
   **A**: Clicking the "X" button filters the file out of `files` state.
5. **Q**: Does the Send button show when streaming?  
   **A**: No, while `isStreaming` is true, the Send button is replaced by a red Stop button.

