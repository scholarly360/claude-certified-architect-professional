# CCAR-P Domain 3: Integration 

## 3.1 Tools, access & security

### Core concept
- Each tool you give an agent extends its **blast radius** (how much damage a mistake or attack can do). The architect's job is to make capability match the task, and nothing more.
- ⭐ **Least privilege** applies at every layer:
  - which tools the agent can see
  - which scopes each credential has
  - which actions run without a human approving them
- ⭐ **Prompt injection is an integration problem.** Any tool output (a web page, an email, a document) can carry instructions. Instructions in a prompt reduce the risk. Architecture removes it.
- **Trade-off:** more tools and broader scopes give flexibility but add attack surface, and accuracy drops when the agent has to choose among many tools.

### Canonical skeleton: the tool and access review
```
1. Inventory      → list every tool, MCP server, credential, scope
2. Map to task    → which capability does each user story actually need?
3. Strip          → remove unused tools; split read vs write tools
4. Scope creds    → per-user, short-lived, narrowest OAuth scopes
5. Gate actions   → irreversible/high-impact = human approval (ask), deny-by-default
6. Isolate        → sandbox code exec, egress allowlist, separate untrusted-content agents
7. Audit & log    → every tool call attributable to a user + agent identity
```

| Control | Mechanism (Claude ecosystem) |
|---|---|
| Tool visibility | `tools` list per request; `allowed_tools` / `disallowed_tools` in the Agent SDK; per-subagent tool lists |
| Action gating | Claude Code / Agent SDK permission modes: allow / ask / deny rules (**deny wins**); `PreToolUse` hooks for deterministic blocks |
| Credential scope | MCP authorization based on OAuth 2.1; tokens issued *for that MCP server* (audience-bound) |
| Isolation | Sandboxed bash/code execution; filesystem and network allowlists |

### Best practices
- ⭐ Prefer **deterministic enforcement** (permissions, hooks, scoped tokens) over system-prompt rules for anything security-critical.
- Split tools that read from tools that write (for example `get_invoice` and `issue_refund`). Put human approval on the write side.
- ⭐ **Act as the user, not as a super-user.** Use per-user delegated credentials so the agent can never exceed what the end user is allowed to do.
- **Lethal trifecta:** when an agent combines untrusted input, sensitive data, and an outbound channel, break at least one leg. Common breaks: a quarantined reader agent with no tools, or an egress allowlist.
- Log every tool call with user, agent, arguments, and result so you have an audit trail and can reconstruct incidents.

### Exam traps
| Trap | Why it's tempting | Why it's wrong |
|---|---|---|
| "Add a system-prompt instruction: *never delete records*." | Cheap and fast | A prompt is probabilistic. Remove the tool, or deny or gate it. |
| One shared service-account API key for all users | Simple to operate | Breaks per-user authZ and auditability, and widens blast radius |
| ⭐ The MCP server forwards the client's token to downstream APIs ("token passthrough") | Saves an auth hop | The MCP spec **forbids** this. It enables confused-deputy attacks. The server must get its own token scoped to the downstream API. |
| "Fine-tune the model to resist injection" | Sounds robust | Doesn't remove the vector. Fix it with isolation, least privilege, and human-in-the-loop (HITL). |
| Give the agent every tool "in case it needs it" | Flexibility | Larger attack surface, and tool-selection accuracy degrades |

---

## 3.2 Retrieval & context architecture (RAG)

### Core concept
- **RAG pulls in only the relevant slices of a corpus at query time.** Use it when the corpus is too big for the context window, changes often, or needs access control at the document level.
- ⭐ **Rule of thumb from Anthropic:** if the whole knowledge base fits in under about 200K tokens (roughly 500 pages), skip RAG. Put it all in the prompt and use **prompt caching**.
- Choose the chunking and retrieval method based on:
  - **Document structure:** headings, tables, code
  - **Data traits:** exact identifiers vs. prose
  - **Query patterns:** keyword lookup vs. semantic question vs. multi-hop

### Canonical skeleton
```
INGEST:  parse/clean → structure-aware chunk → (contextualize chunk) → embed + BM25 index → store w/ metadata + ACLs
QUERY:   rewrite/expand query → hybrid retrieve (vector + BM25) → rank-fuse → rerank → top-K
ASSEMBLE: order chunks, add source metadata → (search_result blocks / Citations) → generate → cite
EVAL:    retrieval metrics (recall@K, precision, MRR) separately from answer metrics (faithfulness, relevance)
```

| Data / query pattern | Chunking & retrieval choice |
|---|---|
| Structured docs (manuals, policies) | Chunk by heading or section. Keep the header path as metadata. |
| Exact IDs, error codes, SKUs, legal citations | ⭐ Add **BM25 / lexical** search. Embeddings alone miss exact tokens. |
| Tables / code | Keep each unit whole. Never split mid-table or mid-function. |
| Paraphrased or semantic questions | Dense embeddings (Anthropic points users to Voyage AI; it has no first-party embedding model) |
| Multi-hop / "compare across docs" | Agentic retrieval: Claude calls search tools iteratively |
| Permissioned content | Filter by ACL metadata **at retrieval time**, before anything reaches Claude |

### ⭐ Contextual Retrieval (Anthropic, 2024)
- **How it works:** before indexing, Claude writes a short context (about 50–100 tokens) explaining where each chunk sits in its document, and that context is prepended to the chunk for both embeddings and BM25.
- **Reported cut in failed retrievals (top-20):**
  - contextual embeddings: **−35%**
  - plus contextual BM25: **−49%**
  - plus reranking: **−67%**
- **Cost:** prompt caching makes it cheap, because the full document is cached while each chunk is contextualized.

### Best practices
- Use hybrid search (vector + BM25) with reranking as the production default for mixed query types.
- Evaluate retrieval separately from generation, or you can't tell where the failure is.
- Put long documents at the **top** of the prompt and the query at the end. Wrap them in XML tags with source metadata.
- Use `search_result` content blocks or the Citations feature so answers can be traced to their source.
- Enforce access control in the retriever, never through prompt instructions.

### Exam traps
| Trap | Why it's tempting | Why it's wrong |
|---|---|---|
| "Use a bigger context window instead of fixing retrieval" | 🔶 Large windows (1M in beta on some models) exist | Higher cost and latency, and attention gets diluted. Only valid when the corpus is small and stable. |
| Fixed 512-token chunks for everything | Easy default | Splits tables and sections apart. Chunk by structure. |
| Pure vector search for part-number lookups | "Semantic is better" | Exact tokens need lexical matching |
| Raise top-K to fix poor answers | Seems to boost recall | Adds noise. Rerank instead. |
| Filter restricted docs by telling Claude "don't reveal X" | Quick | The data already leaked into context. Filter in the retriever. |
| Build RAG for a 100-page FAQ | "RAG is best practice" | Fits in context. Caching the full text is simpler and more accurate. |

---

## 3.3 Protocols, observability & performance

### Core concept: picking an integration channel
| Option | Use when | Trade-off |
|---|---|---|
| ⭐ **MCP** (tools / resources / prompts; stdio or Streamable HTTP) | Reusable integration across many clients or agents, or standardized discovery and auth | Adds a server hop, and tool definitions cost tokens |
| **Direct API / custom tool** | One app, tight latency, full control over schema | No reuse, so you write N integrations for N apps |
| **CLI / bash** | Developer or agent environments (Claude Code) where mature CLIs exist (`git`, `gh`) | Needs sandboxing, and output must be parsed or trimmed |
| **Agent-to-agent** (subagents; A2A-style protocols) | Distinct domains, parallel work, context isolation | Coordination overhead, more tokens, harder to debug |
| **Code execution over MCP** | Many tools or large intermediate data | 🔶 Anthropic reports about 150K → 2K tokens by keeping data in the sandbox. Needs a secure execution environment. |

### ⭐ Progressive discovery vs. monolithic context
```
Monolithic: load all tool defs/docs up front → simple, but token-heavy, slower, worse tool selection
Progressive: load index/metadata → fetch details on demand
   • Tool Search Tool + defer_loading: true   (keep 3–5 core tools always loaded)
   • Agent Skills: name/description (~100 tokens) → SKILL.md → bundled files
   • Just-in-time retrieval: agent holds file paths/IDs, reads when needed
```
- **Pick progressive** when there are many tools (🔶 the rule of thumb is more than about 10 tools or 10K+ tokens of definitions) or large or variable reference material.
- **Pick monolithic** when the set is small, stable, and used on almost every request. It caches well and avoids extra round-trips.

### Latency and cost levers
| Lever | Effect |
|---|---|
| ⭐ Prompt caching | Cache reads cost about 0.1× input price. 🔶 TTL is 5 min by default, with a 1-hour option. Up to 4 breakpoints. Put stable content first. |
| Streaming | Lower *perceived* latency (time to first token) |
| Model routing (Haiku → Sonnet → Opus) | Cheap and fast model for simple steps, escalate when hard |
| Parallel tool calls / parallel subagents | Lower wall-clock time, higher token use |
| Message Batches API | About 50% cheaper, asynchronous (up to 24h). Never for interactive use. |
| Concise tool responses (`response_format`, pagination, truncation) | Fewer tokens. Claude Code caps tool output at about 25K tokens by default 🔶 |

### Scalable observability (minimum set)
- **Per request:** model, `usage` (input, output, `cache_creation_input_tokens`, `cache_read_input_tokens`), latency, `stop_reason`, `request-id`.
- **Per tool call:** name, arguments, result size, errors, duration.
- **Agent traces:** span per turn, tool call, and subagent. Claude Code and the Agent SDK export OpenTelemetry.
- **Fleet level:** the Usage & Cost Admin API, 429/529 rates with backoff that respects `retry-after`, and cache-hit ratio.
- **Quality:** sampled production transcripts fed back into eval sets (links to Domain 4).

### Best practices
- Write tools for agents, not as thin API wrappers:
  - consolidate workflows (`schedule_event` rather than `list_users` + `list_events` + `create_event`)
  - namespace tool names
  - return meaningful fields
  - give actionable error messages
- ⭐ Default to MCP for anything reused across teams or clients, and a direct tool for one-off, latency-critical paths.
- Use subagents to *isolate context*, returning condensed summaries rather than raw transcripts.
- Instrument before you scale. Alert on cost per task, error rate, and cache-hit-rate regressions.

### Exam traps
| Trap | Why it's tempting | Why it's wrong |
|---|---|---|
| "Always use multi-agent for complex tasks" | Sounds advanced | Multi-agent uses several times more tokens. Use one agent unless the task parallelizes or needs context isolation. |
| Load all 80 MCP tool definitions every call | Everything is available | Burns context and hurts tool selection. Use Tool Search or deferred loading. |
| Use the Batch API to cut latency | Cost word association | Batch *adds* latency. It cuts cost. |
| Caching dynamic content at the start of the prompt | Caching sounds always good | A prefix that changes on every call never gets a cache hit. Order prompts stable → variable. |
| Logs of only final answers | Cheaper storage | Can't diagnose tool or retrieval failures. You need per-step traces. |
| SSE as the recommended remote MCP transport | It was in older docs | 🔶 Replaced by **Streamable HTTP** |

---

# Part 2

## Key facts to memorize

**Blueprint**
| Item | Value |
|---|---|
| Domain 3 weight | 19% (largest), v1.0 July 2026 guide |
| Sub-domains | Tools/access/security · Retrieval/context · Protocols/observability/performance |
| Pass mark | 720 / 1000 🔶 confirm against the Dec 7 guide |

**Security rules**
| Rule | |
|---|---|
| ⭐ Always | Least privilege. Deterministic enforcement beats prompt rules. Per-user delegated auth. |
| ⭐ Never | MCP token passthrough. Shared super-user keys. ACL enforcement in the prompt. |
| Permission precedence | deny > ask > allow |
| MCP auth | OAuth 2.1, audience-bound tokens. Guards against confused deputy. |
| Injection defense | Isolate untrusted content, cut the lethal trifecta, HITL on irreversible actions |

**RAG numbers**
| Fact | Value |
|---|---|
| ⭐ Skip-RAG threshold | KB under about 200K tokens (~500 pages) → full context plus caching |
| Contextual chunk prefix | ~50–100 tokens |
| Failure reduction | −35% (ctx embeddings) / −49% (+BM25) / −67% (+rerank) |
| Embeddings | Voyage AI recommended. No Anthropic embedding model. |
| Citation features | `search_result` blocks, Citations API |

**Protocols and performance**
| Fact | Value |
|---|---|
| MCP primitives | Tools (model-controlled), Resources (app-controlled), Prompts (user-controlled) |
| MCP transports | stdio (local), Streamable HTTP (remote) |
| Tool Search | `defer_loading: true`. 🔶 Consider it at >10 tools / >10K tokens of definitions. Keep 3–5 core tools loaded. |
| Skills | Three-level progressive disclosure: metadata → SKILL.md → files |
| Cache pricing 🔶 | Read 0.1×, write 1.25× (5-min) / 2× (1-hr). Max 4 breakpoints. Minimum cacheable length varies by model. |
| Batch API | ~50% off, ≤24h, asynchronous |
| Errors | 429 rate limit (honor `retry-after`), 529 overloaded |

---

## 5 exam-style questions

**Q1 (3.1).** A support agent can read tickets, look up orders, and issue refunds through a single internal API key with admin scope. Security found that a crafted ticket made the agent refund the wrong account. What is the BEST remediation?
- A. Add a system-prompt rule to ignore instructions found inside tickets
- B. Split refunds into a separate tool that uses per-user scoped credentials and requires human approval above a threshold, and drop the admin key
- C. Switch to a larger model that resists injection better
- D. Add an output classifier that flags refund messages

**✅ B.** It removes the excess privilege and adds a deterministic gate on the irreversible action.
- **A:** a probabilistic mitigation, and the admin key stays.
- **C:** model strength doesn't remove the attack vector.
- **D:** detects after the fact and still leaves the privileged path open.

---

**Q2 (3.1).** Your team is building a remote MCP server that calls a third-party CRM on behalf of users. A developer suggests forwarding the OAuth token the MCP client sends straight to the CRM. What should the architect do?
- A. Approve it, since it avoids a second auth flow
- B. Approve it, as long as TLS is enforced end-to-end
- C. Reject it. The server should validate tokens issued for itself and obtain separately scoped credentials for the CRM.
- D. Reject it and use one shared CRM service account for all users

**✅ C.** The MCP spec forbids token passthrough because of confused-deputy risk. Tokens must be audience-bound.
- **A and B:** TLS doesn't fix audience or scope misuse.
- **D:** loses per-user authorization and auditability.

---

**Q3 (3.2).** A RAG assistant over 40K pages of engineering manuals answers conceptual questions well but often misses queries such as "fault E-4471 on model RX-9". What is the BEST change?
- A. Increase top-K from 5 to 30
- B. Add BM25 hybrid search with contextualized chunks, then rerank
- C. Move the whole corpus into a 1M-token context
- D. Fine-tune the embedding model on manual text

**✅ B.** Exact codes need lexical matching, and adding context plus reranking is Anthropic's documented best combination.
- **A:** adds noise without fixing exact-match misses.
- **C:** 40K pages far exceeds the window, and would be costly and slow even if it fit.
- **D:** expensive, and dense embeddings still handle rare exact tokens poorly.

---

**Q4 (3.3).** An agent connects to 9 MCP servers exposing 120 tools. About 60K tokens of definitions load on every request, latency is high, and Claude often picks the wrong tool. Most requests use the same 4 tools. What is the BEST approach?
- A. Split the work into 9 subagents, one per server
- B. Enable Tool Search with `defer_loading` on rarely used tools and keep the 4 core tools always loaded
- C. Cache the tool definitions with prompt caching and change nothing else
- D. Merge all 120 tools into one generic `call_api(endpoint, params)` tool

**✅ B.** Progressive discovery cuts token cost and improves selection accuracy.
- **A:** large coordination and token overhead for what is a discovery problem.
- **C:** lowers cost, but doesn't fix selection accuracy or context crowding.
- **D:** loses schema guidance, so the agent makes more errors and is harder to secure.

---

**Q5 (3.3).** A production agent's cost per task jumped 3× after a release. Answer quality is unchanged. What should the architect check FIRST?
- A. Whether the model version changed
- B. Per-request `usage` fields, specifically `cache_read_input_tokens` vs `cache_creation_input_tokens`, to spot a cache-hit regression from prompt reordering
- C. User satisfaction scores
- D. Rate-limit (429) counts

**✅ B.** A common cause of sudden cost jumps is a dynamic value placed before the cache breakpoint, and the usage fields show it right away.
- **A:** possible, but the release notes would show it, and token telemetry is more direct.
- **C:** a quality metric, not a cost one.
- **D:** 429s affect throughput, not cost per task.

---

## Last-minute revision checklist
- ⭐ Integration is 19%, the heaviest domain. Check whether your exam falls before or after the Dec 7 content update.
- ⭐ Security goes in architecture (permissions, hooks, scoped tokens), not in prompts.
- ⭐ No MCP token passthrough. Use audience-bound, per-user OAuth.
- Read and write tools are separate. Irreversible actions need human approval. Deny beats allow.
- ⭐ KB under about 200K tokens → full context plus caching, no RAG.
- Exact IDs → BM25 hybrid. Contextual Retrieval + rerank gives −67% retrieval failures.
- Enforce ACLs in the retriever, and evaluate retrieval separately from generation.
- MCP for reuse, direct API for one-off low latency, CLI in sandboxes, multi-agent only when work parallelizes or needs isolation.
- ⭐ Many tools → Tool Search or `defer_loading`. Skills use three-level progressive disclosure.
- Batch cuts cost, not latency. Order prompts stable → dynamic for caching. Watch the cache-read token fields.
