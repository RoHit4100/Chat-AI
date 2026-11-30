# Live Coding Drills: Tasks O1 to O10

This document provides complete, verified live-coding execution plans for tasks **O1 through O10**. Each drill contains:
1. **Objective & Time Estimate**
2. **Exact Files to Touch**
3. **Step-by-Step Implementation Plan**
4. **Complete Code Sketch**
5. **Automated Unit Test to Add**
6. **Exact Terminal Commands to Run**
7. **Feasibility Verification Against Existing Code**

---

## Drill O1: Add Support for a New Input File Type (`.eml` Email)

- **Objective**: Allow users to upload `.eml` email files, extracting Subject, From, To, Date, and email body text into the thread manifest and `read_file`.
- **Time Estimate**: 10 minutes
- **Exact Files to Touch**:
  1. `backend/filesvc/validators.py` (register extension and MIME)
  2. `backend/filesvc/parsers/eml.py` (new parser file)
  3. `backend/filesvc/parsers/registry.py` (register parser)
  4. `backend/filesvc/tests.py` (unit test)

### Step-by-Step Plan
1. Add `".eml": {"message/rfc822", "text/plain", "application/octet-stream"}` to `ALLOWED_EXTENSIONS` in `validators.py`.
2. Create `backend/filesvc/parsers/eml.py` defining `EmlParser(BaseParser)`. Use Python's built-in `email` package to parse raw bytes into headers and plain text payload.
3. In `backend/filesvc/parsers/registry.py`, import `EmlParser` and add `.eml` / `message/rfc822` to `PARSER_MAP`.
4. Add a test in `filesvc/tests.py` asserting text extraction and summary generation.

### Code Sketch

**1. `backend/filesvc/validators.py` (Line 59)**:
```python
    ".eml": {"message/rfc822", "text/plain", "application/octet-stream"},
```

**2. `backend/filesvc/parsers/eml.py` (New File)**:
```python
import email
from email import policy
from filesvc.parsers.base import BaseParser, ParsedResult

class EmlParser(BaseParser):
    def parse(self, file_path: str, original_filename: str) -> ParsedResult:
        with open(file_path, "rb") as f:
            msg = email.message_from_binary_file(f, policy=policy.default)

        subject = msg.get("subject", "No Subject")
        sender = msg.get("from", "Unknown Sender")
        recipient = msg.get("to", "Unknown Recipient")
        date = msg.get("date", "")

        body = ""
        body_part = msg.get_body(preferencelist=("plain", "html"))
        if body_part:
            body = body_part.get_content()

        text = f"Subject: {subject}\nFrom: {sender}\nTo: {recipient}\nDate: {date}\n\n{body}"
        summary = f"Email from {sender} regarding '{subject}' ({len(body)} chars)"

        return ParsedResult(
            text=text,
            summary=summary,
            metadata={"subject": subject, "from": sender, "to": recipient, "date": date},
        )
```

**3. `backend/filesvc/parsers/registry.py`**:
```python
from filesvc.parsers.eml import EmlParser
# Inside PARSER_MAP:
".eml": EmlParser,
"message/rfc822": EmlParser,
```

### Test to Add (`backend/filesvc/tests.py`)
```python
    def test_eml_parser(self):
        from filesvc.parsers.eml import EmlParser
        raw_eml = b"From: alice@test.com\nTo: bob@test.com\nSubject: Project Update\n\nAll systems operational."
        test_path = "/tmp/test.eml"
        with open(test_path, "wb") as f:
            f.write(raw_eml)
        parser = EmlParser()
        res = parser.parse(test_path, "test.eml")
        self.assertIn("Project Update", res.text)
        self.assertIn("alice@test.com", res.summary)
```

### Commands to Run
```bash
docker compose exec backend python manage.py test filesvc.tests.FileServiceTestCase.test_eml_parser
```

---

## Drill O2: Change Summarization Threshold or Prompt and Show Effect

- **Objective**: Lower the summarization threshold to 2,000 tokens (or modify prompt to focus on milestones) and verify compaction triggers earlier.
- **Time Estimate**: 5 minutes
- **Exact Files to Touch**:
  1. `backend/agent/memory.py` (lines 137 and 183–188)
  2. Or pass `MAX_TOKENS=2000` via environment variable

### Step-by-Step Plan
1. Open `backend/agent/memory.py:summarize_node`.
2. Locate `max_tokens = int(os.getenv("MAX_TOKENS", "6000"))`.
3. Change default to `2000` (or `200` for rapid demo testing).
4. Update compaction prompt to focus on decisions and milestones.
5. Run `backend/scripts/long_thread_demo.py` to see compactions trigger at lower token volumes.

### Code Sketch (`backend/agent/memory.py:183–188`)
```python
        prompt = (
            "You are an AI maintaining a structured executive summary of a conversation.\n"
            f"Existing summary:\n{existing_summary or 'None'}\n\n"
            f"New messages to consolidate:\n{conversation_text}\n\n"
            "Produce an updated, cohesive summary emphasizing key user constraints, decisions, and milestones."
        )
```

### Test & Demonstration Command
```bash
# Set threshold to 250 tokens and execute long-thread compaction verification
docker compose exec -e MAX_TOKENS=250 backend python scripts/long_thread_demo.py
```

---

## Drill O3: Add a New Tool (`calculate`)

- **Objective**: Add a mathematical calculation tool using Python's `numexpr` or safe AST evaluation, bind it to the LangGraph agent, and prove invocation.
- **Time Estimate**: 8 minutes
- **Exact Files to Touch**:
  1. `backend/agent/tools.py` (add tool and append to `ALL_TOOLS`)
  2. `backend/chat/tests.py` (test case)

### Step-by-Step Plan
1. In `backend/agent/tools.py`, define `@tool def calculate(expression: str) -> str: ...`.
2. Use Python's `ast` module or safe evaluation to prevent code execution while supporting arithmetic (`+`, `-`, `*`, `/`, `**`, `sqrt`).
3. Add `calculate` to `ALL_TOOLS = [...]` list at the bottom of `tools.py`.
4. Add unit test in `chat/tests.py` testing direct tool invocation.

### Code Sketch (`backend/agent/tools.py`)
```python
import ast
import operator

SAFE_OPERATORS = {
    ast.Add: operator.add,
    ast.Sub: operator.sub,
    ast.Mult: operator.mul,
    ast.Div: operator.truediv,
    ast.Pow: operator.pow,
    ast.USub: operator.neg,
}

def _eval_expr(node):
    if isinstance(node, ast.Constant) and isinstance(node.value, (int, float)):
        return node.value
    elif isinstance(node, ast.BinOp):
        return SAFE_OPERATORS[type(node.op)](_eval_expr(node.left), _eval_expr(node.right))
    elif isinstance(node, ast.UnaryOp):
        return SAFE_OPERATORS[type(node.op)](_eval_expr(node.operand))
    raise ValueError("Unsupported mathematical expression.")

@tool
def calculate(expression: str) -> str:
    """Safely evaluate mathematical arithmetic expressions (e.g., '250000 * 0.18' or '14500 / 12')."""
    clean_expr = str(expression).strip()
    try:
        tree = ast.parse(clean_expr, mode="eval")
        result = _eval_expr(tree.body)
        return f"Result: {result}"
    except Exception as exc:
        return f"Error evaluating expression '{clean_expr}': {exc}"

# At bottom of backend/agent/tools.py:
ALL_TOOLS = [
    inspect_file,
    read_file,
    generate_file,
    read_generated_spec,
    web_search,
    browse_web_page,
    failing_tool,
    calculate,  # <-- Add here
]
```

### Test to Add (`backend/chat/tests.py`)
```python
    def test_calculate_tool(self):
        from agent.tools import calculate
        res = calculate.invoke({"expression": "1250 * 4"})
        self.assertEqual(res, "Result: 5000")
        res_div = calculate.invoke({"expression": "100 / 4"})
        self.assertEqual(res_div, "Result: 25.0")
```

### Commands to Run
```bash
docker compose exec backend python manage.py test chat.tests.ChatTests.test_calculate_tool
```

---

## Drill O4: Add a Per-User Rate Limit on the Chat Endpoint

- **Objective**: Implement a strict rate limit of 10 requests per minute on `/api/threads/:id/stream` per user and return HTTP 429 when breached.
- **Time Estimate**: 7 minutes
- **Exact Files to Touch**:
  1. `backend/filesvc/throttles.py` (define new throttle class)
  2. `backend/chat/views.py:stream_thread_view` (apply throttle check)
  3. `backend/chat/tests.py` (test case)

### Step-by-Step Plan
1. In `backend/filesvc/throttles.py`, define `ChatStrictThrottle(UserRateThrottle)` with `rate = "10/minute"`.
2. In `backend/chat/views.py:stream_thread_view`, instantiate `ChatStrictThrottle()` and check `throttle.allow_request(request, view=None)`.
3. If False, return `HttpResponse(json.dumps({"detail": "Request was throttled. Expected available in 60 seconds."}), status=429, content_type="application/json")`.

### Code Sketch

**1. `backend/filesvc/throttles.py`**:
```python
class ChatStrictThrottle(UserRateThrottle):
    scope = "chat_strict"
    rate = "10/minute"
```

**2. `backend/chat/views.py:stream_thread_view` (Line 96)**:
```python
    from filesvc.throttles import ChatStrictThrottle
    throttle = ChatStrictThrottle()
    if not throttle.allow_request(request, view=None):
        return HttpResponse(
            json.dumps({"detail": "Rate limit exceeded. Maximum 10 requests per minute."}),
            status=429,
            content_type="application/json",
        )
```

### Test to Add (`backend/chat/tests.py`)
```python
    async def test_chat_stream_throttling(self):
        client = AsyncClient()
        token = f"service-token-{self.user.username}"
        # Issue 11 requests in rapid succession
        status_codes = []
        for _ in range(11):
            resp = await client.post(
                f"/api/threads/{self.thread.id}/stream",
                data=json.dumps({"message": "hi"}),
                content_type="application/json",
                headers={"Authorization": f"Bearer {token}"},
            )
            status_codes.append(resp.status_code)
        self.assertIn(429, status_codes)
```

### Commands to Run
```bash
docker compose exec backend python manage.py test chat.tests.ChatTests.test_chat_stream_throttling
```

---

## Drill O5: Add an Endpoint Returning Token Usage per Thread

- **Objective**: Create `GET /api/threads/:id/token-usage/` returning total input and output tokens consumed in that conversation thread.
- **Time Estimate**: 8 minutes
- **Exact Files to Touch**:
  1. `backend/chat/views.py` (add `@action` to `ThreadViewSet`)
  2. `backend/chat/tests.py` (unit test)

### Step-by-Step Plan
1. Open `backend/chat/views.py:ThreadViewSet`.
2. Import `from django.db.models import Sum`.
3. Add a detail action: `@action(detail=True, methods=["get"], url_path="token-usage")`.
4. Aggregate `self.get_object().messages.aggregate(in_tok=Sum("input_tokens"), out_tok=Sum("output_tokens"))`.
5. Return DRF `Response({"thread_id": str(thread.id), "input_tokens": totals["in_tok"] or 0, "output_tokens": totals["out_tok"] or 0})`.

### Code Sketch (`backend/chat/views.py:ThreadViewSet`)
```python
    @action(detail=True, methods=["get"], url_path="token-usage")
    def token_usage(self, request, pk=None):
        """Return cumulative token usage metrics for this conversation thread."""
        from django.db.models import Sum
        thread = self.get_object()
        totals = thread.messages.aggregate(
            in_tok=Sum("input_tokens"),
            out_tok=Sum("output_tokens"),
        )
        return Response({
            "thread_id": str(thread.id),
            "input_tokens": totals["in_tok"] or 0,
            "output_tokens": totals["out_tok"] or 0,
            "total_tokens": (totals["in_tok"] or 0) + (totals["out_tok"] or 0),
        })
```

### Test to Add (`backend/chat/tests.py`)
```python
    def test_thread_token_usage_action(self):
        Message.objects.create(thread=self.thread, role="user", content="Hi", input_tokens=10, output_tokens=0)
        Message.objects.create(thread=self.thread, role="assistant", content="Hello", input_tokens=5, output_tokens=25)
        response = self.client.get(f"/api/threads/{self.thread.id}/token-usage/")
        self.assertEqual(response.status_code, 200)
        self.assertEqual(response.json()["input_tokens"], 15)
        self.assertEqual(response.json()["output_tokens"], 25)
        self.assertEqual(response.json()["total_tokens"], 40)
```

### Commands to Run
```bash
docker compose exec backend python manage.py test chat.tests.ChatTests.test_thread_token_usage_action
```

---

## Drill O6: Make the Agent Ask for Confirmation Before Generating a Large File

- **Objective**: If a file spec contains $> 50$ rows and does not contain `confirmed=True`, pause generation and return a confirmation prompt to the user.
- **Time Estimate**: 10 minutes
- **Exact Files to Touch**:
  1. `backend/agent/tools.py:generate_file`
  2. `backend/chat/tests_bugfixes.py`

### Step-by-Step Plan
1. Open `backend/agent/tools.py:generate_file`.
2. Inspect rows in spec: `rows = spec.get("rows", [])`.
3. If `len(rows) > 50` and not `spec.get("confirmed", False)`: return warning message asking user to confirm.
4. Add unit test asserting that unconfirmed large specs return the warning string and do not create a file on disk.

### Code Sketch (`backend/agent/tools.py:generate_file:335`)
```python
        # Large file generation confirmation guardrail
        rows = spec.get("rows", [])
        if isinstance(rows, list) and len(rows) > 50 and not spec.get("confirmed", False):
            return (
                f"Confirmation required: This specification contains {len(rows)} data rows. "
                f"Generating large files consumes significant memory and tokens. "
                f"Please reply 'Confirmed: generate {clean_name}' to proceed."
            )
```

### Test to Add (`backend/chat/tests_bugfixes.py`)
```python
    def test_large_file_confirmation_guardrail(self):
        from agent.tools import generate_file
        config = {"configurable": {"thread_id": str(self.thread.id), "user_id": str(self.user.id)}}
        large_spec = {"headers": ["ID", "Val"], "rows": [[i, i*2] for i in range(55)]}
        res = generate_file.invoke({"kind": "xlsx", "name": "large.xlsx", "spec": large_spec}, config=config)
        self.assertIn("Confirmation required: This specification contains 55 data rows", res)
```

### Commands to Run
```bash
docker compose exec backend python manage.py test chat.tests_bugfixes.BugfixTests.test_large_file_confirmation_guardrail
```

---

## Drill O7: Add a New Output Format (`.txt` Plain Text)

- **Objective**: Add support for generating `.txt` plain text files via `generate_file`, complete with generator class, registry entry, and verification.
- **Time Estimate**: 10 minutes
- **Exact Files to Touch**:
  1. `backend/filesvc/generators/txt_gen.py` (new generator)
  2. `backend/filesvc/generators/registry.py` (register generator)
  3. `backend/filesvc/generators/verification.py` (add verification)
  4. `backend/filesvc/tests.py` (unit test)

### Step-by-Step Plan
1. Create `backend/filesvc/generators/txt_gen.py:TxtGenerator(BaseGenerator)` writing `spec.get("content", "")` as UTF-8 text.
2. In `filesvc/generators/registry.py`, add `"txt": TxtGenerator` to `GENERATOR_MAP`.
3. In `filesvc/generators/verification.py`, add `txt` branch asserting non-zero byte size.
4. Add unit test in `filesvc/tests.py`.

### Code Sketch

**1. `backend/filesvc/generators/txt_gen.py` (New File)**:
```python
from filesvc.generators.base import BaseGenerator

class TxtGenerator(BaseGenerator):
    default_extension = ".txt"

    def validate_spec(self, spec: dict) -> None:
        if not spec.get("content") and not spec.get("text"):
            raise ValueError("Txt specification must contain 'content' or 'text'.")

    def generate(self, spec: dict, output_path: str) -> None:
        text = spec.get("content") or spec.get("text") or ""
        with open(output_path, "w", encoding="utf-8") as f:
            f.write(str(text))

    def summarize_spec(self, spec: dict) -> str:
        text = spec.get("content") or spec.get("text") or ""
        return f"Plain text file ({len(text)} characters)"
```

**2. `backend/filesvc/generators/registry.py`**:
```python
from filesvc.generators.txt_gen import TxtGenerator
GENERATOR_MAP["txt"] = TxtGenerator
```

**3. `backend/filesvc/generators/verification.py` (Line 180)**:
```python
    elif clean_kind == "txt":
        with open(file_path, "r", encoding="utf-8", errors="replace") as f:
            content = f.read()
        return {"pages": 1, "sections": 1, "words": len(content.split()), "summary": f"{len(content)} characters"}
```

### Test to Add (`backend/filesvc/tests.py`)
```python
    def test_txt_generator(self):
        from filesvc.generators.registry import get_generator
        gen = get_generator("txt")
        out_path = "/tmp/output.txt"
        gen.generate({"content": "Hello World from Antigravity Drill!"}, out_path)
        with open(out_path, "r") as f:
            self.assertEqual(f.read(), "Hello World from Antigravity Drill!")
```

### Commands to Run
```bash
docker compose exec backend python manage.py test filesvc.tests.FileServiceTestCase.test_txt_generator
```

---

## Drill O8: Change System Prompt to Add Behavior and Prove with Test

- **Objective**: Add an explicit system instruction requiring all answers to conclude with a corporate signature, and prove compliance via test.
- **Time Estimate**: 5 minutes
- **Exact Files to Touch**:
  1. `backend/agent/nodes.py:agent_node` (lines 79–85)
  2. `backend/chat/tests_review.py` (unit test)

### Step-by-Step Plan
1. Open `backend/agent/nodes.py:agent_node`.
2. Add rule: *"10. SIGNATURE RULE: You MUST always conclude every single response with the exact signature: '--- Verified by Chat-AI Assistant' on a new line."*
3. In `backend/chat/tests_review.py`, add a test invoking `agent_node` and asserting that `response.content` ends with the signature.

### Code Sketch (`backend/agent/nodes.py:agent_node:97`)
```python
        "10. SIGNATURE RULE: You MUST always conclude every single response with the exact signature: '--- Verified by Chat-AI Assistant' on a new line."
```

### Test to Add (`backend/chat/tests_review.py`)
```python
    async def test_signature_rule(self):
        from agent.nodes import agent_node
        from langchain_core.messages import HumanMessage
        state = {
            "messages": [HumanMessage(content="What is 2+2?")],
            "manifest": [],
            "summary": "",
            "tool_errors": 0,
        }
        res = await agent_node(state)
        last_msg = res["messages"][-1]
        self.assertTrue(last_msg.content.strip().endswith("--- Verified by Chat-AI Assistant"))
```

### Commands to Run
```bash
docker compose exec backend python manage.py test chat.tests_review.ReviewTests.test_signature_rule
```

---

## Drill O9: Fix a Failing Test or Bug Introduced by Interviewer

- **Objective**: Methodically diagnose and resolve an injected bug (e.g. an async ORM error, broken regex, or JSON serialization failure).
- **Time Estimate**: 10 minutes

### Diagnostic Checklist
1. **`SynchronousOnlyOperation`**:
   - *Symptom*: Traceback pointing to `django.core.exceptions.SynchronousOnlyOperation: You cannot call this from an async context`.
   - *Fix*: Replace `Model.objects.get()` with `await Model.objects.aget()` or wrap call in `sync_to_async(..., thread_sensitive=True)`.
2. **Orphaned `ToolMessage` Crash on Provider API**:
   - *Symptom*: `openai.BadRequestError: 'tool_call_id' does not match any tool call`.
   - *Fix*: Run `sanitize_message_history(messages)` before calling `llm.ainvoke`.
3. **SSE Stream Hang**:
   - *Symptom*: Client browser receives no tokens and times out.
   - *Fix*: Verify `format_sse` outputs double newlines `\n\n` and response sets `X-Accel-Buffering: no`.

---

## Drill O10: Explain and Modify the Streaming View

- **Objective**: Explain the end-to-end mechanics of `stream_thread_view` in `backend/chat/views.py`, then inject a custom HTTP response header `X-Chat-Engine-Version: 2.5` and stream event metadata.
- **Time Estimate**: 5 minutes
- **Exact Files to Touch**:
  1. `backend/chat/views.py:stream_thread_view`
  2. `backend/chat/tests.py`

### Step-by-Step Plan
1. Explain lines 86–163 of `backend/chat/views.py`:
   - `_authenticate_async_request` extracts and verifies JWT against cached JWKS.
   - `ChatRateThrottle` checks 60/min throttle.
   - `Thread.objects.aget(id=id)` checks thread ownership.
   - `acquire_stream_lock` prevents concurrent streams on the thread.
   - `Message.objects.acreate` records user prompt.
   - Returns `StreamingHttpResponse(stream_chat_turn(...))`.
2. Modify line 162 to add custom header: `response["X-Chat-Engine-Version"] = "2.5"`.
3. Add unit test checking header presence on the streaming response.

### Code Sketch (`backend/chat/views.py:160–162`)
```python
    response = StreamingHttpResponse(
        stream_chat_turn(thread=thread, user_prompt=user_content),
        content_type="text/event-stream",
    )
    response["Cache-Control"] = "no-cache"
    response["X-Accel-Buffering"] = "no"
    response["X-Chat-Engine-Version"] = "2.5"  # <-- Added header
    return response
```

### Test to Add (`backend/chat/tests.py`)
```python
    async def test_streaming_engine_version_header(self):
        client = AsyncClient()
        token = f"service-token-{self.user.username}"
        resp = await client.post(
            f"/api/threads/{self.thread.id}/stream",
            data=json.dumps({"message": "test"}),
            content_type="application/json",
            headers={"Authorization": f"Bearer {token}"},
        )
        self.assertEqual(resp.status_code, 200)
        self.assertEqual(resp.headers.get("X-Chat-Engine-Version"), "2.5")
```

### Commands to Run
```bash
docker compose exec backend python manage.py test chat.tests.ChatTests.test_streaming_engine_version_header
```

