# CCAR-P Domain 4: Evaluation, Testing & Optimization 

# Part 1: Sub-domains

## 4.1 Success Criteria & Evaluation Metrics ⭐

### Core concept
- **What it is:** Before you write or tune a prompt, define what "good" means in terms you can measure.
- **Why it matters:** Without criteria you can't tell whether a change helped. Every later decision (switching models, caching, an A/B result) depends on them.
- **When:** Always first. That includes before choosing a model.

**Good criteria (Anthropic):** specific, measurable, achievable, relevant. They usually span several dimensions.

| Dimension | Example metric |
|---|---|
| Task fidelity / accuracy | % exact match, F1, rubric score |
| Consistency | Cosine similarity across paraphrased inputs |
| Relevance / coherence | ROUGE-L (summaries), LLM Likert score |
| Tone / style | LLM-graded Likert 1–5 |
| Privacy / safety | Binary LLM classifier (PII leaked: yes/no) |
| Context utilization | Ordinal scale (did it use the history?) |
| Latency | TTFT, total response time, p95/p99 |
| Cost | $ per request, tokens per task |
| Security | Prompt-injection success rate, jailbreak rate |

**Trade-off triangle:** quality ↔ cost ↔ latency.
- Fix a quality floor first.
- Then minimize cost and latency without dropping below that floor.

### Canonical skeleton
```
Business goal → measurable criteria (with thresholds) → pick a metric per criterion
→ set a quality floor + latency/cost budgets → baseline current system
```
Example: "Sentiment F1 ≥ 0.85 on a held-out set of 10k tweets, p95 latency < 2 s, < $0.002/request."

### Best practices
- ⭐ Make every criterion quantitative. "Good performance" is not a criterion. "F1 ≥ 0.85 on held-out set" is.
- Use several dimensions, including safety and security, not accuracy alone.
- Tie thresholds to business impact. For example, a 99% target may be needed for medical triage but not for marketing copy.
- Measure the baseline before you optimize.

### Exam traps

| Trap | Why it's tempting | Why it's wrong |
|---|---|---|
| "Optimize for accuracy only" | Accuracy feels like the main goal | Production systems fail on latency, cost and safety too |
| Vague criteria ("users like it") | It sounds customer-centric | You can't automate or regression-test it |
| Pick the model first, then define criteria | It feels like progress | The criteria decide which model fits. Doing it the other way round is backwards. |

---

## 4.2 Test Sets & Grading Frameworks ⭐⭐

### Core concept
An eval is a test set plus a grader. Anthropic's three grading methods:

| Grader | Speed / cost | Flexibility | Use when |
|---|---|---|---|
| **Code-based** (exact or string match, regex, schema check, unit tests) | Fastest, cheapest, deterministic | Low | There's an objective answer: classification, JSON validity, extraction |
| **LLM-as-judge** | Fast, scalable | High | Subjective qualities: tone, coherence, faithfulness. **Validate the judge against human labels first.** |
| **Human** | Slow, expensive | Highest | Calibrating judges, high-stakes spot checks, ambiguous cases. Avoid as the main grader at scale. |

⭐ **Anthropic's rule:** use the **fastest, most reliable** method that works: code > LLM > human. **Volume beats perfection.** Many automated cases with slightly noisier grading beat a few hand-graded ones.

**Agent evals** (Anthropic's 2026 guidance on agent evals):
- **Grade the outcome, not the path.** Agents can take valid routes you didn't expect.
- Use multiple trials:
  - **pass@k**: at least 1 of k trials succeeds. Fits tasks where one good answer is enough.
  - **pass^k**: all k trials succeed. Fits reliability-critical, customer-facing work.
- Keep two kinds of eval:
  - **Capability evals**: hard tasks where you expect to improve.
  - **Regression evals**: these should stay near 100%.
- Read transcripts to check that graders are fair.
- Watch for **eval saturation**. A suite that always passes no longer gives signal.

### Canonical skeleton
```
1. Define criteria (4.1)
2. Build test set: real traffic samples + edge cases + adversarial cases + "should refuse/say I don't know" cases
3. Choose grader per criterion (code → LLM → human)
4. Calibrate LLM judge vs. human labels (agreement check)
5. Run eval (multiple trials if non-deterministic/agentic)
6. Analyze failures by category → change ONE variable → re-run
7. Freeze passing cases into regression suite → run in CI on every prompt/model change
```

### LLM-judge best practices (from Anthropic docs)
- Give a **detailed, clear rubric**. For example: "Answer must mention X. Fail if it mentions Y."
- Ask for an **empirical, specific output** such as `correct`/`incorrect` or a 1–5 score. Free text is hard to aggregate.
- Have the judge **reason first, then output a score**. Keep only the score.
- Use a **different or stronger model** as the judge where you can. Swap A/B positions to cancel position bias.
- Console Evaluation tool:
  - generates test cases with `{{variables}}`
  - compares prompt versions side by side
  - grades on a 5-point scale

### Best practices
- ⭐ Automate grading and run evals in CI or regression on every change.
- ⭐ Include edge cases: empty input, irrelevant input, multilingual, adversarial and injection attempts, very long inputs.
- Draw the test set from **real production distributions**, not only cases the team made up.
- Keep a held-out set you never tune prompts against, to avoid overfitting.
- Version prompts, test sets and grader rubrics together.

### Exam traps

| Trap | Why it's tempting | Why it's wrong |
|---|---|---|
| "Human review of every output is the gold standard, so use it" | Highest quality | Doesn't scale. Anthropic says to automate and use humans to calibrate. |
| Use an LLM judge for a JSON schema check | LLM judges are flexible | Code is cheaper, deterministic and more reliable for objective checks |
| Trust an LLM judge without validating it | It's convenient | The judge can be biased (position, verbosity, self-preference). Measure its agreement with humans. |
| Small, perfect hand-curated set | Quality over quantity feels right | Anthropic explicitly favors volume with automated grading |
| Grade an agent by whether it followed the expected tool sequence | Easy to check | Penalizes valid alternative paths. Grade outcomes. |
| A single run proves the agent works | Saves cost | Outputs vary from run to run. Use pass^k for reliability. |

---

## 4.3 A/B Testing & Experimentation ⭐

### Core concept
Offline evals tell you whether a change is safe to ship. Online A/B tests tell you whether it actually helps real users. Use both: offline first as the gate, online second for proof.

| Method | Purpose | Risk |
|---|---|---|
| Offline eval (same test set, both variants) | Fast, cheap gate | May not match real traffic |
| **Shadow mode** (new variant runs in parallel; output not shown) | Compare on real traffic with zero user impact | Costs twice the compute |
| **Canary** (1–5% of traffic) | Limit the damage if it goes wrong | Small sample, so slow to reach significance |
| Full A/B (randomized split) | Causal measurement of business KPIs | Needs an adequate sample size and a pre-registered metric |

### Canonical skeleton
```
Hypothesis → primary metric + guardrail metrics (latency, cost, safety) chosen BEFORE test
→ offline eval passes → shadow → canary → randomized A/B
→ statistical significance check → ship or roll back (keep rollback path)
```

### Best practices
- ⭐ Change **one variable at a time**: prompt, model or parameters, not all at once.
- Set **guardrail metrics**. A win on quality that breaks the latency or cost budget is not a win.
- Pin model versions with dated snapshot IDs, not aliases, so results are reproducible. 🔄
- For pairwise LLM-judge comparisons, randomize which output is shown as A and which as B.

### Exam traps

| Trap | Why it's wrong |
|---|---|
| Ship whichever variant "looks better" in 20 manual samples | Not statistically meaningful, and anecdotal |
| Change the prompt and the model together, then A/B | You can't attribute the result to either change |
| Skip offline eval and A/B straight in production | Real users are exposed to regressions |
| Use a model alias (`-latest`) in an experiment | The model can change underneath you and invalidate the comparison |

---

## 4.4 Failure Diagnosis: Prompt Failure vs. Hallucination vs. Model Mismatch ⭐⭐⭐

### Core concept
The exam tests whether you pick the **right fix for the root cause**. Diagnose before you treat.

| Failure type | Symptoms | Primary fixes |
|---|---|---|
| **Prompt failure** | Wrong format, ignores instructions, inconsistent output, misreads the task. Usually **reproducible** and fixable with clarity. | Clearer, explicit instructions. Examples (multishot). XML tags. Role/system prompt. Structured outputs / JSON schema / strict tool use. Break into a chain. |
| **Hallucination** | Confident, fluent but **factually wrong or unsupported** claims. Invented citations. | Allow "I don't know". Ground in supplied documents (RAG). **Extract direct quotes first**, then answer. Require citations and retract unsupported claims. Restrict to the given context. Chain-of-thought verification. Best-of-N consistency check. |
| **Model mismatch** | Output stays poor after a good prompt (task beyond capability), **or** quality is fine but cost/latency is too high (model is overpowered) | Move up a tier for capability (Haiku → Sonnet → Opus). Move down for cost and latency once evals pass. Use extended thinking for multi-step reasoning. Route by task difficulty. |
| **Context / retrieval failure** (often mistaken for hallucination) | Answer is wrong because the right document wasn't retrieved, or got lost in a long context | Fix retrieval (chunking, hybrid search, reranking). Put long documents **at the top** with the query at the end. Context editing / compaction. 🔄 |

### Canonical skeleton (diagnostic decision tree)
```
Failure observed
├─ Is the correct info in the context?
│   ├─ No → RETRIEVAL/CONTEXT problem → fix RAG, not the prompt
│   └─ Yes → Does output contradict/invent beyond context?
│        ├─ Yes → HALLUCINATION → grounding, quotes, "I don't know", citations
│        └─ No → Does it ignore instructions/format?
│             ├─ Yes → PROMPT problem → clarify, examples, structured outputs
│             └─ No (still wrong after strong prompt) → MODEL MISMATCH → upgrade tier / thinking
```

### Best practices
- ⭐ Reproduce the failure first (same input, several runs). Then categorize failures across the eval set. Don't chase single anecdotes.
- ⭐ Read the transcript. Look at the full context sent, retrieved chunks and tool results.
- Fix in order of cost: prompt → grounding or retrieval → bigger model or thinking → fine-tuning, which is rarely the answer on the exam.
- For format inconsistency, **structured outputs / strict tool use** guarantee schema compliance. That beats begging in the prompt.

### Exam traps

| Trap | Why it's tempting | Why it's wrong |
|---|---|---|
| "Hallucination → lower temperature to 0" | Sounds like it makes output deterministic | Determinism ≠ factuality. Temperature 0 can repeat the same wrong fact every time. Grounding is the fix. |
| "Hallucination → upgrade to Opus" | Bigger means smarter | If the information isn't in the context, any model may invent it. Fix grounding or retrieval first. |
| "Wrong answers → fine-tune" | Feels powerful | Expensive and slow. Prompt, grounding and retrieval fixes come first. |
| "Format errors → add 'IMPORTANT: output JSON' in caps" | Common habit | Structured outputs or strict tool schemas guarantee the format. Shouting doesn't. |
| Blaming the model for a RAG miss | The symptom looks like hallucination | The root cause is retrieval. Check whether the context contained the answer. |
| Prefill to force format | Classic technique | 🔄 Not supported on the newest models. Prefer structured outputs. |

---

## 4.5 Cost, Latency & Token Optimization ⭐⭐⭐

### Core concept
Optimize only **after** you have a quality baseline. Every optimization has to be re-checked against the eval.

| Lever | Saves | Key facts | Use when |
|---|---|---|---|
| ⭐ **Prompt caching** | Cost (up to ~90% on cached input) and latency (TTFT) | Cache **read = 0.1× base input price**. **Write = 1.25×** (5-min TTL) or **2×** (1-hour TTL). Default TTL is **5 min**, refreshed on each hit. **Up to 4 breakpoints** (`cache_control`). Prefix order: **tools → system → messages**. Any change invalidates the cache downstream. Minimum cacheable length 🔄 is about 1024–4096 tokens depending on model. | A large stable prefix reused across calls: system prompt, documents, tool definitions, few-shot examples, long multi-turn chats |
| ⭐ **Message Batches API** | **50% off** | Async. Most batches finish within 1 hour, max **24 h**. Up to **100,000 requests / 256 MB** per batch. Results kept **29 days**. Can be combined with caching. | Non-real-time bulk work: evals, classification backfills, nightly reports |
| **Model selection / routing** | Cost and latency | Haiku (fast and cheap) → Sonnet (balanced) → Opus (most capable) | Route easy requests to small models. Escalate hard ones. |
| **Streaming** | *Perceived* latency | Improves time to first token for users. Total compute is unchanged. | Chat UIs, long outputs |
| **Shorter output** | Cost and latency | Output tokens cost more and dominate generation time. Ask for concise output, set `max_tokens`. | Verbose responses |
| **Trim prompt / context** | Cost | Remove redundant instructions. Summarize or compact history. Context editing. 🔄 | Long agent loops |
| **Extended thinking / effort control** 🔄 | Quality vs. cost | Thinking tokens are billed as output. Set a budget or effort level that fits the task. | Turn it on only where reasoning measurably helps on evals |
| **Token counting endpoint** | Planning | Free (rate-limited) estimate before you send | Budgeting, context-limit checks |

**Latency metrics:** TTFT (time to first token), output tokens/sec, end-to-end p50/p95/p99.

**Usage fields to monitor:** `input_tokens`, `output_tokens`, `cache_creation_input_tokens`, `cache_read_input_tokens`.

### Canonical skeleton
```
Baseline quality (eval) + baseline cost/latency
→ cache stable prefix → batch anything async → right-size model (test cheaper model on SAME eval)
→ cap/shorten output → stream for UX → re-run eval: quality floor still met? → ship
```

### Best practices
- ⭐ Put **static content first** (tools, system prompt, documents) and **dynamic content last** so caching works.
- ⭐ Downgrade a model only after it passes the same eval suite. Never "because it's cheaper."
- Batch everything that doesn't need a real-time answer, including running your own evals.
- Watch the cache hit rate (`cache_read_input_tokens`). A low rate usually means a changing prefix, such as a timestamp in the system prompt.

### Exam traps

| Trap | Why it's tempting | Why it's wrong |
|---|---|---|
| "Streaming reduces cost/total latency" | It feels faster | It only improves *perceived* latency and TTFT. Token cost is unchanged. |
| "Use Batch for a real-time chatbot to save 50%" | Big discount | Up to 24 h turnaround. Async only. |
| Put a timestamp or user ID at the top of the system prompt | Personalization | Breaks the cache prefix on every request |
| "Caching helps every request" | Free speed | Writes cost 1.25–2×. One-off prompts or prefixes below the minimum length gain nothing or lose money. |
| "Switch everything to Haiku to cut cost" | Cheapest | May break the quality floor. Validate with evals and route by difficulty. |
| "Always enable extended thinking for max quality" | More reasoning | Adds output-token cost and latency. Use it only where evals show a gain. |

---

## 4.6 Production Monitoring & Observability ⭐

### Core concept
Evals don't stop at launch. Production inputs drift, models get deprecated and prompts get edited. Monitoring turns production traffic into new eval cases.

| Monitor | Signal |
|---|---|
| Quality | Sampled LLM-judge scores, user feedback (thumbs, escalations), task success rate |
| Safety / security | Refusal rate, policy-violation rate, injection attempts, PII leakage |
| Performance | TTFT, p95/p99 latency, error and timeout rate, `429`/`529` (rate limit / overloaded) |
| Cost | Tokens per request, cache hit rate, $ per feature or tenant (Usage & Cost Admin API 🔄) |
| Drift | Shift in input distribution, new topics, score trend over time |

**Tooling:**
- Claude Code exports **OpenTelemetry** metrics.
- The API returns a `usage` block on every response.
- Log full request, response, model ID and prompt version per call, for traceability.

### Canonical skeleton (continuous eval loop)
```
Production traffic → log (prompt version, model ID, usage, latency) → sample + auto-grade
→ dashboards/alerts on thresholds → triage failures → add to regression test set → fix → eval → redeploy
```

### Best practices
- ⭐ Turn production failures into regression test cases. This is the flywheel.
- Alert on **guardrail thresholds** (latency, cost, safety), not only on errors.
- Pin model snapshots and track deprecation dates. Re-run the full eval suite before migrating. 🔄
- Retry with exponential backoff on `429`/`529`, and use fallbacks.

### Exam traps

| Trap | Why it's wrong |
|---|---|
| "The eval passed at launch, so we're done" | Drift and model updates make continuous monitoring necessary |
| Monitor only uptime and errors | A 200 OK can still carry a hallucinated answer. Quality needs sampled grading. |
| Log outputs without prompt version or model ID | You can't attribute regressions |

---

# Part 2: Consolidated

## 5. Key facts to memorize

### Eval fundamentals

| Fact | Value |
|---|---|
| Criteria properties | Specific, Measurable, Achievable, Relevant |
| ⭐ Grader preference order | Code → LLM → Human |
| ⭐ Volume vs. quality | Favor **volume** with automated grading |
| LLM-judge recipe | Detailed rubric + reason-then-score + discrete output + validate against humans |
| Agent reliability metric | **pass^k** (all k succeed). pass@k = at least one succeeds. |
| Agent grading | Grade **outcomes**, not paths |
| Eval types | Capability (hill-climb) vs. Regression (stay ~100%) |
| Metric ↔ use | ROUGE-L for summaries. Cosine similarity for consistency. F1 for classification. Exact match for extraction. Likert for tone. Binary for privacy. |

### Hallucination toolkit (Anthropic)
- Allow "I don't know".
- Extract direct quotes, then answer.
- Cite and retract unsupported claims.
- Restrict answers to the provided context.
- Chain-of-thought verification.
- Best-of-N comparison.
- Iterative refinement.

### Cost & latency numbers 🔄 (verify per model)

| Item | Value |
|---|---|
| ⭐ Cache read | 0.1× base input |
| ⭐ Cache write | 1.25× (5-min TTL), 2× (1-h TTL) |
| Cache breakpoints | Max 4 |
| Cache prefix order | tools → system → messages |
| Default cache TTL | 5 min (refreshed on hit) |
| ⭐ Batch discount | 50% |
| Batch completion | Usually < 1 h, max 24 h |
| Batch limits | 100k requests or 256 MB. Results kept 29 days. |
| Token counting API | Free, rate-limited |
| Extended thinking min budget | 1,024 tokens (models that use `budget_tokens`) |

### Always / never rules
- ✅ **Always** define criteria and a baseline before optimizing.
- ✅ **Always** re-run evals after any prompt, model or parameter change.
- ✅ **Always** put static content first for caching.
- ✅ **Always** pin model snapshot IDs in production and experiments.
- ❌ **Never** fix hallucination with temperature alone.
- ❌ **Never** use the Batch API for real-time paths.
- ❌ **Never** trust an unvalidated LLM judge.
- ❌ **Never** change several variables in one experiment.

---

## 6. Exam-style questions

**Q1 (4.4 ⭐).** A RAG-based support assistant sometimes states refund policies that don't exist. Logs show the correct policy document *was* retrieved and is in the context. What is the BEST first fix?
- A. Upgrade from Sonnet to Opus
- B. Set temperature to 0
- C. Have Claude extract relevant direct quotes from the policy before answering, answer only from them, and say "I don't know" when no quote supports the answer
- D. Fine-tune a model on the policy documents

**Answer: C.** The information is in the context, so this is grounding-failure hallucination. Quote-first grounding plus permission to abstain is Anthropic's main mitigation.
- **A is wrong:** a bigger model doesn't address the missing grounding constraint, and it's costlier.
- **B is wrong:** it makes the output deterministic, not factual.
- **D is wrong:** it's expensive and slow, and the facts change. Grounding is the right tool.

---

**Q2 (4.2 ⭐).** You need to evaluate 5,000 outputs per release for (1) valid JSON matching a schema and (2) empathetic tone. Which grading design is BEST?
- A. Human reviewers grade both criteria on a 500-item sample
- B. Code-based schema validation for (1). A rubric-based LLM judge for (2), calibrated against a small human-labeled set.
- C. An LLM judge for both criteria to keep one pipeline
- D. Exact-match comparison against reference outputs for both

**Answer: B.** It matches each grader to its criterion (code for objective checks, LLM for subjective ones) and validates the judge.
- **A is wrong:** it's slow and costly, and gives lower volume than Anthropic recommends.
- **C is wrong:** using an LLM for a deterministic check is costlier and less reliable.
- **D is wrong:** exact match can't measure tone, and valid JSON can vary.

---

**Q3 (4.5 ⭐⭐).** An app sends a 40k-token product manual plus the user's question on every call. Traffic is steady at hundreds of requests per minute. Input cost dominates, and TTFT is high. What is the BEST change?
- A. Move all requests to the Message Batches API
- B. Put the manual in the system prompt before the question with a `cache_control` breakpoint, and keep per-user content after it
- C. Enable streaming
- D. Put the current timestamp and user ID at the start of the system prompt, then cache the system prompt

**Answer: B.** It caches a large, stable, often-reused prefix. Reads cost 0.1×, which cuts both cost and TTFT.
- **A is wrong:** batch takes up to 24 h, which isn't acceptable for interactive use.
- **C is wrong:** it improves perceived latency only, not cost.
- **D is wrong:** dynamic content at the start invalidates the cache on every request.

---

**Q4 (4.3).** A team wants to replace Sonnet with Haiku and also rewrite the prompt to cut cost. What is the BEST rollout plan?
- A. Ship both changes together and watch CSAT for a week
- B. Test the new prompt on Sonnet first, then Haiku with the new prompt, each on the offline eval suite against quality, latency and cost guardrails. Then shadow, then canary, then a randomized A/B.
- C. Have two engineers review 30 outputs and decide
- D. Switch to Haiku using the `-latest` alias so future improvements apply automatically

**Answer: B.** One variable at a time, an offline gate, guardrail metrics and staged exposure.
- **A is wrong:** the changes are confounded and real users are exposed to regressions.
- **C is wrong:** the sample is too small and anecdotal.
- **D is wrong:** an alias isn't reproducible and the model can change mid-experiment.

---

**Q5 (4.2 / 4.6).** An autonomous agent that processes customer refunds passes its eval when given one attempt per task. Production shows sporadic wrong refunds. What is the BEST eval improvement?
- A. Measure pass@k with k=5
- B. Measure pass^k (all k trials must succeed), grade final refund outcomes rather than tool-call sequences, and add production failures to the regression suite
- C. Require the agent to follow a fixed tool-call order and grade order compliance
- D. Lower temperature and keep single-trial evals

**Answer: B.** For customer-facing, high-stakes actions you need consistency (pass^k), grading on outcomes and a production-to-regression loop.
- **A is wrong:** pass@k rewards succeeding once and hides inconsistency.
- **C is wrong:** it penalizes valid alternative paths, so you grade the path instead of the outcome.
- **D is wrong:** it doesn't measure reliability, and a single trial misses intermittent failures.

---

## Last-minute revision checklist
- ⭐ Criteria and a baseline come first. Optimize second. Re-run evals after every change.
- ⭐ Grader order: code → LLM → human. Volume beats perfection. Validate every LLM judge.
- ⭐ Diagnose before fixing:
  - Context missing → fix retrieval.
  - Information present but answer invented → grounding.
  - Instructions ignored → fix the prompt or use structured outputs.
  - Still fails → use a stronger model.
- ⭐ Hallucination fixes: quotes first, "I don't know", citations. Never temperature alone.
- ⭐ Caching: static prefix first. Read 0.1×, write 1.25× or 2×. 4 breakpoints. 5-min default TTL.
- ⭐ Batch: 50% off, ≤24 h, async only.
- Streaming improves perceived latency only, not cost.
- Agents: grade outcomes. Use pass^k for reliability and pass@k when one success is enough.
- A/B: one variable at a time, guardrail metrics, shadow → canary → A/B, pinned snapshots.
- Production failures become regression cases. Monitor quality, not just uptime.
