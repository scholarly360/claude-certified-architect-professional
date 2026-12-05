# CCAR-P Domain 2 study guide: Claude Models, Prompting and Context Engineering

# Part 1: Subdomains

## 2.1 Model selection ⭐

### Core concept
- Model choice is a **cost / quality / latency** trade-off. Measure it as **cost per successful task**, not cost per token.
- A cheap model that needs retries, longer prompts or human fixes can cost more per task than a stronger model.
- There are two dials: **model tier** and **effort / thinking depth**. Try changing effort before changing tier.
- Anthropic's docs currently recommend Opus 5.5 as the default starting point for most workloads. They suggest Fable 5.2 for demanding reasoning and long-horizon agentic work, or when Opus 5.5 at higher effort still falls short on your evals. ⚠️
- Some problems can't be fixed with prompting. The docs point out that latency and cost often improve more from switching models than from rewriting the prompt.

| Tier (Dec 2026) ⚠️ | Use when |
|---|---|
| Fable / Mythos-class | Hardest reasoning, long-horizon agents |
| Opus | Default for complex work and orchestrators |
| Sonnet | Balanced production workloads at high volume |
| Haiku | Classification, routing, extraction, screening, sub-agents, real-time UX |

At list price, Fable 5.2 costs $8/$40 per million input/output tokens, Opus 5.5 costs $4/$20 and Sonnet 5.5 costs $2/$10. All four current models offer a 1M-token context window and up to 128K output tokens. ⚠️

### Canonical skeleton
```
1. Define success criteria, latency SLO and cost ceiling
2. Baseline with the recommended model at default effort, on the eval set
3. Step DOWN (lower effort, then cheaper tier) until quality drops below the bar
4. Compare cost per SUCCESSFUL task (include retries and human review)
5. Route by task type: Haiku triage → Sonnet/Opus for hard cases (cascade)
6. Use the Batch API for non-urgent volume (~50% discount ⚠️)
7. Re-run evals whenever you migrate to a new model version
```

### Best practices
- ⭐ Pick models with **your own evals**, not public leaderboards.
- Use a **model cascade or router**: a cheap model classifies, and hard cases escalate to a stronger one.
- Tune `effort` before switching tiers. On Claude 4.7 and later, a manual `budget_tokens` setting is rejected with a 400 error. Compare effort levels on your evals rather than mapping old budgets to effort levels.
- Use the List Models endpoint to read capabilities and limits programmatically. Don't parse model IDs.

### Exam traps
| Trap | Why it's tempting | Why it's wrong |
|---|---|---|
| "Always use the most capable model" | It looks like the safest choice for quality | Over-engineering. Fails the latency and cost requirements in the scenario |
| "The cheapest model per token minimizes cost" | It looks cheaper on paper | Retries and errors raise cost per *successful task* |
| "Fine-tune to fix quality" | It's common advice on other platforms | Prompting, model choice and retrieval come first. Fine-tuning is rarely the BEST answer |
| "Always turn on maximum thinking" | More reasoning sounds better | Adds latency and cost. Simple tasks don't benefit |

---

## 2.2 System prompts, templates and guardrails ⭐

### Core concept
- **System prompt** holds the role, persistent behavior, constraints and output contract. **User turn** holds the task-specific input and the query.
- **Templates** separate fixed instructions from `{{variables}}`. Put variables inside XML tags. The fixed part can then be versioned, tested and cached.
- **Guardrails are layered.** A prompt alone is not a security boundary:
  - input screening (a cheap classifier such as Haiku)
  - system-prompt rules that explain *why*
  - structured outputs or a schema
  - output validation
  - human-in-the-loop for high-risk actions
- For agents, the docs recommend letting local, reversible actions run freely, while requiring confirmation for destructive, hard-to-undo or externally visible ones such as force-pushes or posting comments.

### Canonical skeleton
```
SYSTEM:  role (1–2 lines)
         → context / audience
         → rules WITH rationale
         → output format contract
         → <examples>…</examples>
USER:    <documents>…</documents>   (long content FIRST)
         <input>{{variable}}</input>
         task / question            (query LAST)
```

### Best practices
- ⭐ **Explain the reason** for a rule. Giving Claude the reason behind a constraint (for example, that the output will be read aloud by a TTS engine) lets it generalize better than a bare "NEVER" rule.
- ⭐ **Use calm language.** Newer models follow system prompts closely, so all-caps "CRITICAL / MUST" wording can make them overtrigger. Plain "use this tool when…" phrasing usually works.
- **Say what to do, not what to avoid.** For example, ask for flowing prose paragraphs rather than saying "don't use markdown." The prompt's own style also shapes the output, so a markdown-heavy prompt tends to produce markdown-heavy answers.
- **Even a one-line role helps.** The docs recommend setting it in the `system` parameter.

### Exam traps
| Trap | Why it's tempting | Why it's wrong |
|---|---|---|
| "Prefill the assistant turn to force JSON" | It was a classic technique | ⭐ From Claude 4.6 onward, prefilling the final assistant turn returns a 400 error. Steering now belongs in the system or user message. For guaranteed JSON, use structured outputs |
| "Telling the model to keep the system prompt secret makes it confidential" | It looks like a control | It isn't a security boundary. Keep secrets out of prompts and enforce access in code |
| "One giant system prompt with every rule" | It feels thorough | Dilutes attention and adds tokens. Use modular templates or Skills loaded when needed |
| "Prompt instructions alone are sufficient guardrails" | They're cheap and fast | High-risk use cases need layered controls: screening, validation, HITL |

---

## 2.3 Prompt engineering techniques ⭐

### Core concept
- **Prerequisites come before any prompting.** The docs list three: defined success criteria, a way to test against them empirically, and a first-draft prompt.
- Escalate in order and stop as soon as the evals pass:

```
Clear & direct → Examples (3–5) → XML structure → Role
→ Thinking / effort → Prompt chaining → Long-context layout
```

| Technique | Use when | Key detail |
|---|---|---|
| Clear, explicit instructions | Always | Test it on a colleague with little context. If they'd be confused, Claude probably will be too. |
| Few-shot ⭐ | Format or style consistency, edge cases | 3–5 examples that are relevant and varied, wrapped in `<example>`/`<examples>` tags |
| XML tags | Mixed instructions, data and documents | Consistent, descriptive tag names, nested where there's hierarchy |
| Thinking (adaptive + effort) | Multi-step reasoning, math, analysis | Prefer a general instruction to "think thoroughly" over hand-written step plans |
| Prompt chaining | You need to inspect or validate intermediate outputs | The usual pattern is draft → review against criteria → refine, with each step as its own API call. |
| Quote-then-answer | Grounding answers in long documents | Reduces hallucination |

### Best practices
- ⭐ **Eval-driven iteration:** change one thing at a time and re-run the test set.
- **Vary your examples.** Near-identical examples make Claude copy their surface patterns.
- `effort` steers how deep Claude thinks but isn't a token cap. `max_tokens` is the hard ceiling, so check for `stop_reason: "max_tokens"`.
- Ask for self-verification against stated criteria before the final answer, but check the model's guide first because some models already do this.
- Reduce hallucination: allow "I don't know", require quotes or citations, and require reading sources before making claims.

### Exam traps
| Trap | Why it's tempting | Why it's wrong |
|---|---|---|
| "Start by tuning the prompt" | It's the most visible lever | Without success criteria and evals, you can't measure improvement |
| "Use CoT or thinking on every request" | It sounds like it always improves quality | Costs latency and tokens. Use it only where reasoning helps |
| "20 near-identical examples" | More looks better | Leads to overfitting and token bloat. 3–5 *diverse* examples is the guidance |
| "Chaining is outdated now that models are stronger" | Single-call agents are popular | Still the right choice when intermediate outputs need inspection or validation |

---

## 2.4 Context windows and token management ⭐

### Core concept
- **What counts toward the window:** the system prompt, every message (including tool results, images and documents), tool definitions, and the output generated for the turn, including thinking.
- ⭐ **Caching doesn't save space.** A cached prefix still occupies the context window. Caching only lowers cost.
- **Context rot:** accuracy and recall drop as token count rises, so careful curation matters as much as raw window size. A 1M window is not a reason to stuff it.
- **Thinking tokens:** they count toward the window and toward `max_tokens`, are billed as output, and count against rate limits.

### Canonical skeleton: context-budget playbook
```
Measure   → token counting API before sending; read `usage` after
Curate    → just-in-time retrieval (RAG / tools) instead of preloading
Trim      → context editing: clear old tool results / thinking blocks
Compress  → server-side compaction for long conversations ⚠️ beta
Isolate   → sub-agents with clean context return condensed summaries
Persist   → notes or memory files (progress.txt, tests.json) outside the window
Layout    → long documents at the TOP, query at the END
```

### Best practices
- ⭐ **Long-context layout:** for inputs of 20K+ tokens, place documents above the instructions and query. Putting the query last improved quality by up to 30% in Anthropic's tests, especially with multiple documents.
- **Use compaction for long conversations.** The docs name server-side compaction as the main strategy for long conversations and agents. It summarizes earlier context on the server and is in beta for Claude 4.6+ models. ⚠️
- **Clear old tool results** in agent loops. Context editing supports targeted clearing of old tool results and of thinking blocks.
- **Overflow behavior:** input that alone exceeds the window gets a 400 "prompt is too long" error on every model. On Claude 4.5 and newer, if input plus `max_tokens` exceeds the window, the request is accepted and stops with `stop_reason: "model_context_window_exceeded"` if generation hits the limit.
- **Tool use with thinking:** pass the thinking block back unmodified, signature included, along with the tool results.

### Exam traps
| Trap | Why it's tempting | Why it's wrong |
|---|---|---|
| "1M context → load the whole corpus every call" | It's simple | Context rot, cost and latency. Use retrieval and curation |
| "Prompt caching frees context space" | It reduces cost | Cached tokens still fill the window |
| "`effort` limits output tokens" | It sounds like a budget | Only `max_tokens` is a hard cap |
| "Summarize everything manually in app code" | You control it | Built-in compaction and context editing are the BEST answer when available |
| "Put the question first so Claude knows what to look for" | It's intuitive | Anthropic guidance: query at the **end** for long contexts |

---

## 2.5 Prompt reuse strategies ⭐⭐ (most fact-dense subdomain)

### Core concept
- **Reuse levers:**
  1. **Prompt caching** for stable prefixes
  2. **Modular, versioned templates** that separate fixed and variable parts
  3. **Agent Skills**: packaged instructions loaded by progressive disclosure, so only a short description stays in context until the skill is needed ⚠️
  4. **Batch API** combined with caching for bulk jobs
- **Caching rule:** stable content first, volatile content last.

### Canonical skeleton: cache-friendly request
```
[tools]   ← stable              ┐
[system]  ← stable instructions  ├─ cached prefix  ◄ cache_control breakpoint
[docs]    ← stable reference    ┘
[history] ← grows               ◄ automatic caching moves the breakpoint
[new user turn / timestamp / per-request data]  ← NEVER before a breakpoint
```

| Fact ⭐ | Value |
|---|---|
| Prefix order | tools → system → messages. A change at one level invalidates that level and everything after it. |
| TTL | 5 minutes by default, refreshed free on each read. An optional 1-hour TTL costs more to write. |
| Price multipliers | 5-min write 1.25×, 1-hour write 2×, read 0.1× (exceptions: 0.05× for Opus/Sonnet 5.5, 0.025× for Fable/Mythos 5.2 and 5.1). ⚠️ |
| Breakpoints | Up to 4 explicit breakpoints per request. Automatic caching uses one of the slots. |
| Minimum length | 512 tokens on current models. Shorter prompts simply aren't cached, with no error, so check `cache_creation_input_tokens` / `cache_read_input_tokens`. ⚠️ Older models need 1,024–4,096 |
| Automatic caching | A single top-level `cache_control` field, with the breakpoint moving to the last cacheable block on each request. Suited to multi-turn chat. ⚠️ Not supported on Amazon Bedrock |
| Break-even (my arithmetic) | 5-min cache pays off from the **2nd** call. 1-hour cache pays off from the **3rd** call |

### Best practices
- ⭐ Put large, stable content (tool definitions, system prompt, reference docs, few-shot examples) at the front and mark the breakpoint after it.
- Use the 1-hour TTL when reuse gaps are longer than 5 minutes (batch jobs, low-traffic agents).
- **Warm the cache before going parallel.** Concurrent requests won't hit an entry until the first response has started.
- Version templates like code and run evals on every change.

### Exam traps
| Trap | Why it's tempting | Why it's wrong |
|---|---|---|
| ⭐ Timestamp or user ID at the top of the system prompt | It's convenient context | Any change to content before a breakpoint, timestamps included, invalidates the cache → 0% hit rate |
| Toggling tools or `tool_choice` per request | It seems harmless | Changing tool definitions breaks the entire cache, and changing `tool_choice` invalidates the messages level |
| Caching one-off prompts | "Caching always saves money" | The write premium (1.25× or 2×) is wasted without reuse |
| "Cache isn't working, so it must be an API error" | You'd expect an error | Short prompts are silently not cached. Check the usage fields |
| Non-deterministic JSON key order | Invisible in code review | Unstable key ordering in `tool_use` blocks (common in Swift and Go) breaks the prefix |

---

# Part 2: Consolidated sections

## Key facts to memorize

**Models and dials ⚠️**
| Item | Fact |
|---|---|
| Default start | Opus 5.5. Escalate to Fable 5.2 only if evals fail |
| Context and output | 1M context / 128K max output on current models. Older 4.5-era models: 200K |
| Thinking | Adaptive on all current models. `budget_tokens` → 400 error on 4.7+ |
| Effort | Guides depth only. `max_tokens` is the hard cap |
| Prefill | Last-turn prefill → 400 error from Claude 4.6 onward |

**Prompting — always / never**
- ✅ Always: 3–5 varied examples in `<example>` tags, XML structure, role in `system`, explain *why*, documents at top and query last
- ❌ Never: aggressive CAPS/MUST, "don't do X" framing alone, prompting before success criteria and evals exist

**Context**
- Everything counts: system, messages, tools, images, output and thinking
- Cached tokens still occupy the window
- Tools: token counting API, compaction (beta ⚠️), context editing (clear tool results / thinking), sub-agents, memory files
- Overflow: input over the limit → 400. Input + `max_tokens` over the limit (4.5+) → `model_context_window_exceeded`

**Caching**
| | 5-min | 1-hour |
|---|---|---|
| Write | 1.25× | 2× |
| Read | 0.1× (lower on 5.5 / 5.2 models) | same |
| Break-even | 2nd call | 3rd call |

Other caching facts: order is tools → system → messages, 4 breakpoints maximum, 512-token minimum on current models.

## 5 exam-style questions

**Q1 (2.1).** A support-ticket triage system classifies 2M tickets per day into 12 categories with a p95 latency SLO of 800 ms. A prototype on the top-tier model hits 97% accuracy but misses both the latency and budget targets. What is the BEST next step?
- A. Keep the top-tier model and add more compute capacity
- B. Run the same eval set on Haiku and compare accuracy and cost per correctly classified ticket. Escalate only low-confidence tickets to a stronger model
- C. Fine-tune a model on historical tickets
- D. Enable maximum thinking on Sonnet to make up for its lower capability

✅ **B.** This is eval-driven step-down plus a cascade, which meets latency and cost while protecting quality.
- A: doesn't fix per-request latency or cost.
- C: premature and expensive, and cheaper options haven't been tried.
- D: thinking *adds* latency, which is the opposite of what the SLO needs.

**Q2 (2.5).** An agent's prompt-cache hit rate is near 0%. The system prompt starts with `Current time: {{now}}`, followed by 8K tokens of policies, with a cache breakpoint after the policies. What is the BEST fix?
- A. Switch to the 1-hour TTL
- B. Move the timestamp after the cached prefix, into the user turn
- C. Add more cache breakpoints
- D. Shorten the policies to under 512 tokens

✅ **B.** Changing content before a breakpoint invalidates the cache on every request.
- A: the TTL doesn't matter if the prefix changes every time.
- C: extra breakpoints still sit after the changing timestamp.
- D: below the minimum, nothing gets cached at all.

**Q3 (2.2).** A team needs guaranteed JSON from Claude Opus 5.5 and plans to prefill the assistant turn with `{`. What should the architect recommend?
- A. Prefill is fine, so keep it
- B. Add "You MUST output ONLY JSON!!!" to the system prompt
- C. Use structured outputs with a JSON schema, and validate on the application side
- D. Use temperature 0 and few-shot examples only

✅ **C.** Structured outputs give schema-guaranteed output, and validation adds defense in depth.
- A: last-turn prefill returns a 400 error on 4.6+ models.
- B: aggressive wording can cause overtriggering and gives no guarantee.
- D: improves consistency but doesn't guarantee valid JSON.

**Q4 (2.4).** A research agent runs for hours, makes hundreds of tool calls, and degrades in quality late in each session. It's nowhere near the 1M token limit. What is the BEST approach?
- A. Move to a model with a larger context window
- B. Use context editing to clear stale tool results, compaction for history, and sub-agents that return condensed findings
- C. Enable prompt caching for the whole history
- D. Raise `max_tokens`

✅ **B.** This is context rot. Curating what's in the window fixes it, not enlarging the window.
- A: a bigger window means more noise.
- C: caching lowers cost but tokens still occupy the window.
- D: affects output length, not input quality.

**Q5 (2.3).** A new extraction pipeline gives inconsistent output formats. The team has not yet defined what counts as "correct." What should they do FIRST?
- A. Add 15 examples
- B. Turn on adaptive thinking at high effort
- C. Define success criteria and build a test set, then iterate with 3–5 varied examples
- D. Switch to Fable 5.2

✅ **C.** Anthropic's stated prerequisites for prompt engineering are success criteria and empirical tests.
- A: too many examples, and progress can't be measured.
- B: thinking doesn't fix format ambiguity.
- D: an expensive escalation with no evidence it's needed.

## Last-minute revision checklist
- ⭐ Success criteria and evals come **before** prompt engineering or model changes
- ⭐ Start with the recommended model, step down on evals, and judge by **cost per successful task**
- Effort and adaptive thinking replace `budget_tokens`. `max_tokens` is the only hard cap
- Last-turn prefill → 400 on 4.6+. Use structured outputs or system instructions instead
- Explain why, use calm language, and say what to do rather than what to avoid
- 3–5 varied examples in XML tags. Documents at the top, query at the end (up to 30% better)
- Guardrails are layered: screening, prompt rules, schema, validation, HITL
- Cached tokens still fill the window. Fight context rot with editing, compaction and sub-agents
- Cache order is tools → system → messages. Nothing volatile goes before a breakpoint
- Cache writes cost 1.25× (5-min) or 2× (1-hour), reads 0.1× or less. 4 breakpoints, 512-token minimum

**3 key takeaways**
1. The simplest option that passes your evals wins.
2. Context quality matters more than context size.
3. Stable content first, volatile content last, for both caching and clarity.
