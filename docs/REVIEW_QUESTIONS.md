# Review Round Question Bank

Questions likely to come up in the 60-minute review of the take-home (walk through the submission, argue about it, then a technical and managerial round). The interviewers have said they will look at the repo, the demo, `DECISIONS.md`, and expect you to explain every line.

Each section starts with what the interviewer is probing. Question IDs are used by the preparation prompt, so keep them unchanged.

---

## A. Overview and decisions
*Probing: can you explain the whole system and defend your choices.*

- **A1.** Walk us through the architecture end to end in three minutes.
- **A2.** How did you split your 12 to 16 hours? What did you build first and why?
- **A3.** What did you cut, and why those things?
- **A4.** What are you proudest of, and what are you least happy with?
- **A5.** Which requirement was hardest? What did you try that did not work?
- **A6.** If you had two more days, what would you build next?
- **A7.** Which parts did AI tools write and which did you write? How did you verify AI-written code?
- **A8.** Pick any file in the repo. Explain it line by line.

## B. LangGraph agent
*Probing: graph design, state, failure handling.*

- **B1.** Draw the graph. What does each node do?
- **B2.** Why LangGraph instead of a plain tool-calling loop?
- **B3.** What is in the state, and why those fields? What must never go into state?
- **B4.** How do the conditional edges decide where to go next?
- **B5.** What happens when a tool fails? When the model returns invalid tool arguments?
- **B6.** How do you stop infinite tool loops? (recursion limit, error counter)
- **B7.** What does the checkpointer store? Why the Postgres saver, and how is `thread_id` mapped?
- **B8.** How does a thread resume after a restart?
- **B9.** The checkpoint and the `Message` table both hold history. Which one is the source of truth, and what happens if they disagree?
- **B10.** How does regenerate work with checkpoints?
- **B11.** Would you use multiple agents here? Why or why not?
- **B12.** How would you add human-in-the-loop confirmation before a large generation?
- **B13.** How do you handle several tool calls in one model turn?
- **B14.** What does the system prompt say, and why?
- **B15.** How do you test graph routing without a real LLM?
- **B16.** What happens if the chosen model does not support tool calling or images?
- **B17.** How easily can you switch LLM providers? What did you choose and why (cost, latency, quality)?

## C. Memory and long conversations
*Probing: the central design decision of the assignment.*

- **C1.** Explain your memory strategy and why you chose it.
- **C2.** What are the alternatives (trimming, retrieval over old messages, huge context) and their trade-offs?
- **C3.** When does summarization trigger? How do you count tokens? Why those thresholds?
- **C4.** What does a rolling summary lose? How would you detect quality loss?
- **C5.** How do you keep file contents and tool outputs out of the summary and the state?
- **C6.** What if summarization is slow or fails? Does it block the user's answer?
- **C7.** How do files stay available after the messages that mentioned them are summarized?
- **C8.** How does token cost grow per turn in a very long thread?
- **C9.** How would you add long-term memory across threads?
- **C10.** How would you prove the assistant stays coherent over hundreds of messages?

## D. Streaming
*Probing: async correctness, failure modes, production thinking.*

- **D1.** Why SSE instead of WebSockets?
- **D2.** Walk through a request from the user pressing send to a token appearing on screen.
- **D3.** Why ASGI? What breaks on WSGI, and how many concurrent streams can you hold?
- **D4.** Which events do you send (token, status, file, done, error) and why separate them?
- **D5.** The HTTP status is already 200 once streaming starts. How do you report a mid-stream failure?
- **D6.** What happens on Stop or a client disconnect? What is saved?
- **D7.** What are heartbeats for? What do proxies like nginx do to streams?
- **D8.** Why `fetch` with a stream reader instead of `EventSource`?
- **D9.** What prevents two simultaneous streams on one thread?
- **D10.** How do you make sure tool output and summaries never leak into the chat?
- **D11.** What are the pitfalls of the Django ORM inside async views?
- **D12.** How do you count token usage while streaming?

## E. Files in
*Probing: pipeline design and upload security.*

- **E1.** Walk through upload, validation, parsing, manifest and `read_file`.
- **E2.** Why not paste file text into every prompt?
- **E3.** How do you handle a very large spreadsheet or PDF?
- **E4.** How does image understanding work? (vision call, resizing, caching)
- **E5.** How do you handle scanned PDFs and PDFs with form fields?
- **E6.** How do you validate size, extension and real type? Why content sniffing?
- **E7.** What protections exist for ZIP files (zip bombs, path traversal, nested archives)?
- **E8.** How do you defend against prompt injection inside uploaded files? What are the limits of that defense?
- **E9.** Does parsing block the event loop? How would you move it to background jobs?
- **E10.** How does the assistant refer back to a file many turns later?
- **E11.** What happens with corrupt or unsupported files?
- **E12.** Where are files stored? How would you move to S3, and clean up orphaned uploads?
- **E13.** How does chunking in `read_file` work, and what are the output caps?

## F. Files out
*Probing: reliability of generated artifacts.*

- **F1.** How does `generate_file` work? Why a structured spec instead of letting the model write code?
- **F2.** How do revisions and versions work?
- **F3.** How do you verify a generated file is correct before telling the user it is?
- **F4.** Why did you write plain values instead of spreadsheet formulas? What is the trade-off?
- **F5.** Why must the model never write cell addresses?
- **F6.** How do the PDF and DOCX generators handle fonts, Unicode and pagination?
- **F7.** How do you stop the assistant from claiming success when a file is empty or wrong?
- **F8.** How do previews in the UI work for each type?
- **F9.** How are downloads secured?
- **F10.** What if the user asks for a format you do not support?
- **F11.** Why did you skip sandboxed code execution, and how would you add it safely?

## G. Authentication (Keycloak)
*Probing: understanding of OIDC, not just configuration.*

- **G1.** Why Keycloak instead of simple JWT or sessions?
- **G2.** Walk through the login flow, including PKCE.
- **G3.** How does Django validate a token? (JWKS, caching, `iss`, `azp` versus `aud`, `exp`)
- **G4.** Why do the issuer URL and the internal URL differ in Docker, and how did you solve it?
- **G5.** What happens when the access token expires during a stream?
- **G6.** How do you map Keycloak users to Django users?
- **G7.** How do you enforce that users only see their own threads and files? How do you test it?
- **G8.** How do logout, CORS and CSRF behave in this setup?
- **G9.** How would you add roles, such as an admin?
- **G10.** What is safe to keep in the repo (realm export, demo user) and what is not?

## H. Django and backend design
*Probing: clean boundaries and operational sense.*

- **H1.** Walk through the data model. Why these fields and indexes?
- **H2.** Why a plain async view for streaming and DRF elsewhere?
- **H3.** How does rate limiting work? What breaks with several backend instances?
- **H4.** How does startup work in Docker (migrations, healthchecks, checkpointer setup)?
- **H5.** How do you handle errors and logging?
- **H6.** How do you paginate messages, and avoid N+1 queries?
- **H7.** How is configuration handled? Which environment variables matter?
- **H8.** Why one Postgres for both app data and checkpoints? How do you handle connection pooling?

## I. Frontend
*Probing: UX under streaming and failure.*

- **I1.** Walk through the component structure and state management.
- **I2.** Walk through `useChatStream`. How do you handle events split across network chunks?
- **I3.** How do Stop, Regenerate, Retry and an interrupted stream work?
- **I4.** How does auto-scroll behave, and how would you handle very long threads (virtualization)?
- **I5.** How do you keep Markdown rendering safe from XSS?
- **I6.** How do upload progress, drag-and-drop and file chips work?
- **I7.** How do authenticated downloads work without putting the token in a URL?
- **I8.** Which loading, error and empty states exist, and how does mobile width work?

## J. Reliability and security
*Probing: how you think about failure.*

- **J1.** List the main failure modes and how each is handled.
- **J2.** Where do retries happen, and how do you keep them idempotent? How do you handle LLM timeouts and rate limits?
- **J3.** What race conditions can occur (two tabs, double clicks)?
- **J4.** Give the upload security checklist.
- **J5.** What are the risks of tool misuse and data exfiltration through the model?
- **J6.** What do you log, and what do you avoid logging (PII, file contents)?
- **J7.** What happens when the LLM provider is down?
- **J8.** How do you protect against abuse (huge messages, many uploads)?

## K. Testing
*Probing: confidence and honesty about gaps.*

- **K1.** What do you test and why? What is not tested?
- **K2.** How do you test code that depends on an LLM?
- **K3.** How do you test streaming?
- **K4.** Show a test that caught a real bug.
- **K5.** How would you set this up in CI?

## L. Cost and scale
*Probing: the written deliverable, cost and 1,000 concurrent users.*

- **L1.** What is the cost per conversation? Show the formula and a worked example with real numbers.
- **L2.** What breaks first at 1,000 concurrent users, and what breaks at 10,000?
- **L3.** How would you scale SSE connections, the database and workers?
- **L4.** How do you handle LLM rate limits at scale (queues, backoff, quotas)?
- **L5.** How would you reduce cost (prompt caching, smaller models, cheaper summarizer)?
- **L6.** How would you add tracing and token usage per thread (LangSmith or Langfuse)?
- **L7.** How would you keep one heavy user from affecting everyone else?

## M. Evaluation and quality
*Probing: the AI-native skills in the job description.*

- **M1.** How do you know the assistant answers correctly from files? What would an evaluation set look like?
- **M2.** Which metrics would you track (faithfulness, tool-call accuracy, latency, cost)?
- **M3.** How would you catch regressions after changing a prompt or model?
- **M4.** How do you reduce hallucinated numbers in answers and generated files?
- **M5.** What is context engineering in this app? What does the model see at each step?

## N. Debugging stories
*Probing: ownership and honest root-cause thinking. Prepare two stories in detail.*

- **N1.** Tell us about a bug you hit and how you found the root cause. (Examples from this build: the assistant could not read images because only metadata reached the model; generated spreadsheets had a circular `SUM` and empty cells; tool output leaked into the chat stream; summarization triggered too early; replies were cut short by output caps.)
- **N2.** How do you debug a LangGraph run? What do you log or trace?
- **N3.** How would you debug streaming that works locally but hangs behind a proxy?
- **N4.** What did you learn about where AI-generated code tends to be wrong?

## O. Live tasks
*Probing: can you change your own code quickly. Practice each one.*

- **O1.** Add support for a new input file type (for example `.md` or `.eml`).
- **O2.** Change the summarization threshold or prompt and show the effect.
- **O3.** Add a new tool (for example a calculator or a URL fetcher).
- **O4.** Add a per-user rate limit on the chat endpoint.
- **O5.** Add an endpoint that returns token usage per thread.
- **O6.** Make the agent ask for confirmation before generating a file with more than N rows.
- **O7.** Add a new output format (for example `.json` or `.txt`) with a test.
- **O8.** Change the system prompt to add a behavior and prove it with a test.
- **O9.** Fix a failing test or a bug the interviewer introduces.
- **O10.** Explain and then modify the streaming view.

## P. Behavioral and ownership
*Probing: the company values (ownership, high standards, disagree and commit, simplify relentlessly).*

- **P1.** How did you handle ambiguity in the assignment? What questions did you ask?
- **P2.** How did you decide when to stop polishing and ship?
- **P3.** Tell us about a time you disagreed with a decision and then committed to it.
- **P4.** What would you never delegate to an AI coding tool?
- **P5.** What is a simpler way you could have built part of this? Where did you over-engineer?
- **P6.** How do you work with little hand-holding? Give an example.
- **P7.** What would you do in your first 30 days here?

## Q. Product and domain thinking
*Probing: customer obsession and fit with AdsGPT.*

- **Q1.** What would make a real user enjoy this app, and what would annoy them?
- **Q2.** How does the user know when a tool is working, slow or failed?
- **Q3.** Which production metrics would you watch?
- **Q4.** How would this design change for AdsGPT (an agent planning campaigns and calling real ad platform APIs)? Where would approvals, audit logs and idempotency go?
- **Q5.** How would you make the assistant's answers explainable in a regulated domain?

---

## Curveballs to be ready for
- "Delete the checkpointer. What breaks, and what still works?"
- "A user uploads a 200 MB PDF. Walk through what happens."
- "Two people share one thread. What goes wrong?"
- "The summary contains a wrong fact. How does it spread, and how do you fix it?"
- "Why should we trust the totals in the file the assistant generated?"
- "What is the single biggest risk in this codebase today?"
