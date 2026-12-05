# CCAR-P Domain 1: Solution Design and Architecture

## Scope and version note ⭐
- **Two versions of the guide.** Anthropic released the updated exam guide (v1.1) on 17 Nov 2026. Exams from 7 Dec have 70 questions instead of 63, still in 120 minutes. 60 are scored and 10 are unscored, and you can't tell which. The 720 pass mark and the $175 fee don't change.
- **Domain 1 weight.** Domain 1 goes from 17% to 18%. The v1.0 topics (business requirements, end-to-end design, decomposition) are all still in v1.1. **This guide follows v1.1**, so it also works if you sit the exam before 7 Dec.
- **Version-dependent items are flagged with ⚠️.** These are model names, context sizes, beta status and feature parity across clouds. Check them against current docs.

**Sub-domains (taken from the six v1.1 skills):**

| # | Sub-domain | Yield |
|---|---|---|
| 1.1 | Value-based decisions and requirements | ⭐ |
| 1.2 | Task delegation (Claude / human / shared) | ⭐⭐ |
| 1.3 | Pattern selection (workflow / agentic / augmented LLM / Skills) | ⭐⭐⭐ |
| 1.4 | Orchestrator and subagent decomposition | ⭐⭐ |
| 1.5 | End-to-end architecture evaluation | ⭐ |
| 1.6 | Deployment surface and runtime selection (new) | ⭐⭐ |

---

# Part 1: Sub-domains

## 1.1 Value-Based Decisions and Requirements ⭐

**Core concept**
- The exam skill is choosing the option with the best measurable business outcome under a cost or SLA ceiling.
- Every architecture choice has to map to a value pillar: **efficiency, productivity, cost, transformation, or performance/SLA**.
- Turn the value into a number. That number becomes the **cost ceiling** and the yardstick for trade-offs.
  - Example: 4,000 apps/yr × 90 min × ⅔ saved ≈ 4,000 hours/yr.
- **Trade-off triangle:** quality ↔ cost ↔ latency. Pick the cheapest, fastest option that **meets** the quality bar. Don't pick the "best" model by default.

**Canonical skeleton**
```
Mandate → clarify the stated metric → baseline the current state → quantify the target
→ set constraints (cost ceiling, SLA, compliance) → candidate designs
→ score each against the metric within the constraints → pick → define success criteria for evals
```

**Best practices**
- Write success criteria **before** design: specific, measurable, tied to the stated KPI.
- Count the system's own running cost (tokens, ops, human review time) in the ROI.
- Optimize the metric the stakeholder **actually named**, not an interesting technical one.
- Use the cheapest levers first: model tier, prompt caching, Batch API, then a bigger model.

**Exam traps**

| Trap | Why it's tempting | Why it's wrong |
|---|---|---|
| "Use the most capable model for best quality" | Sounds safe | Breaks the cost/SLA ceiling. The right answer is the cheapest option that passes the bar. |
| Optimizing latency when the KPI is cost (or the reverse) | It's a real improvement | It doesn't serve the stated metric. |
| Architecture presented without a value justification | Technically sound | The exam rewards reasoning that is tied to the business outcome. |

---

## 1.2 Task Delegation ⭐⭐

**Core concept**
- Decide which parts of a business process Claude handles, which humans keep, and which are shared, based on reversibility, stakes, and accountability.
- **Decompose first.** A single "assistant" component hides high-risk steps.

**Canonical skeleton: four-question decomposition**

| Q | Ask |
|---|---|
| 1 | What distinct tasks are hidden in the mandate? (one job each) |
| 2 | What are each task's concrete input and output? (this exposes dependencies) |
| 3 | How costly and how reversible is a wrong output? |
| 4 | Does this task move the stated metric? |

| Risk / reversibility | Delegation | Example (loan processing) |
|---|---|---|
| Low, errors caught downstream | **Automate** | Document intake and extraction |
| Medium, rule-bound | **Automate + audit trail** | Policy checks |
| Medium, judgment | **Assist** (Claude drafts, human owns) | Credit memo draft |
| High / irreversible / legally accountable | **Human only** | Final approve/deny, adverse action |

**Best practices**
- Keep irreversible or legally accountable decisions with a named human.
- Automate the **valuable low-risk** work first, not the flashy high-risk step.
- Log human corrections as labeled eval data (this closes the feedback loop).
- Put an approval gate in front of side-effecting actions (payments, emails, deletes).

**Exam traps**

| Trap | Why it's tempting | Why it's wrong |
|---|---|---|
| "Claude decides; a human reviews a sample" for high-stakes decisions | Scales well | Accountability sits with the human. Sampling doesn't fix irreversible errors. |
| A single end-to-end "loan agent" | Simple | It hides risk tiers. Regulators expect per-step controls. |
| Keeping everything human "to be safe" | Low risk | It fails the business mandate. Low-risk steps should be automated. |

---

## 1.3 Pattern Selection ⭐⭐⭐ (highest yield)

**Core concept**
- Choose a workflow, agentic, augmented-LLM, or Skills-based pattern under reuse, governance, and risk constraints.
- **Anthropic's rule: use the simplest pattern that works.** Add autonomy only when it measurably helps.
- **Workflow:** code defines the path. It's predictable, cheap and auditable.
- **Agent:** the model decides its own steps and tool calls in a loop. It's flexible, but costs more, varies more and is harder to audit.

**Canonical skeleton: the complexity ladder**
```
Single call → Augmented LLM → Workflow → Agent → Multi-agent
(retrieval + tools + memory) (code-defined path) (model-directed loop) (orchestrator + subagents)
         ← cheaper, more predictable          more flexible, more costly →
```

| Pattern | Use when | Avoid when |
|---|---|---|
| **Augmented LLM** | Single-turn Q&A, extraction, RAG answers | You need many dependent steps |
| **Prompt chaining** ⭐ | Fixed sequential subtasks; you want gates/checks between steps | Steps can't be known in advance |
| **Routing** ⭐ | Distinct input categories need different prompts or model tiers (cheap model for easy cases) | Categories overlap heavily |
| **Parallelization**: sectioning / voting | Independent subtasks (sectioning), or confidence through multiple attempts (voting) | Subtasks share state |
| **Orchestrator-workers** | Subtasks can't be predicted until the input is seen | Fixed decomposition works |
| **Evaluator-optimizer** | Clear eval criteria, and iterating measurably improves output | No clear criteria (it loops without converging) |
| **Agent** | Open-ended problems with an unpredictable number of steps, in a trusted or sandboxed environment | The process is well defined, needs strict audit, or is high-stakes with no guardrails |
| **Skills-based** | Reusable procedural know-how shared across teams and agents; governed, versioned packaging; loaded on demand (progressive disclosure) | One-off logic; untrusted third-party Skills with no review |

**Best practices**
- Default to a workflow for well-defined business processes, and use agents for open-ended ones.
- Agents need stopping conditions (max iterations or budget), sandboxing, checkpoints and human gates.
- Use Skills to package repeatable org procedures once instead of copying prompts. Review third-party Skills: their content is data, not trusted instructions ⚠️ (prompt injection is a new topic in v1.1).
- Mix patterns per component. One solution can include routing, a chain and an agent.

**Exam traps**

| Trap | Why it's tempting | Why it's wrong |
|---|---|---|
| "Use a multi-agent system" for a fixed, well-defined process | Sounds advanced | Higher cost and variance with no benefit. A workflow is simpler and auditable. |
| Picking the pattern before decomposing | Fast decision | The pattern follows from the task structure, not the other way round. |
| An agent for a regulated, audit-heavy process | Flexible | Non-deterministic paths are hard to audit. Use a workflow with gates. |
| An evaluator-optimizer with no measurable criteria | "Self-improvement" | It doesn't converge. Cost goes up without quality going up. |
| Copying prompt instructions into every agent instead of a Skill | Works short term | It fails the reuse and governance constraints. |

---

## 1.4 Orchestrator and Subagent Decomposition ⭐⭐

**Core concept**
- The skill: find where task boundaries, control flow, or result synthesis will break against observability and error-recovery needs.
- Subagents run in **isolated contexts**. They only know what the orchestrator passes them. Their value is parallel breadth and keeping the orchestrator's context clean.
- **Cost:** Anthropic's multi-agent research system used roughly 15× the tokens of a chat, against roughly 4× for a single agent. It's justified only for high-value, parallelizable, breadth-first tasks.

**Canonical skeleton**
```
Orchestrator (plans, delegates, synthesizes)
  ├─ Subagent A ─┐  each gets: objective, explicit context, output schema,
  ├─ Subagent B ─┼─ tool scope, effort/step budget
  └─ Subagent C ─┘
        ↓ condensed, structured results + source refs + status
Orchestrator → validate → synthesize → (retry/replace failed subagent) → output
Tracing: one trace ID per run, one span per subagent and tool call
```

| Failure point | Symptom | Fix |
|---|---|---|
| Boundary | Duplicated or overlapping work | Clear, non-overlapping objectives per subagent |
| Context handoff | Subagent missing key facts | Pass explicit context; don't assume shared memory |
| Synthesis | Orchestrator context overflow | Subagents return condensed, structured output, not raw dumps |
| Control flow | One failure kills the run | Per-subagent retries, checkpoints, partial results |
| Observability | Can't find which agent failed | Per-subagent tracing and structured status fields |

**Best practices**
- Give every subagent an objective, an output format, a tool scope and a budget.
- Return summaries with references (file paths, IDs), not full documents.
- Design for resumability: checkpoint state so a failure doesn't restart everything.
- Least-privilege tools per subagent.

**Exam traps**

| Trap | Why it's tempting | Why it's wrong |
|---|---|---|
| "Use a bigger context window" to fix synthesis overflow | Quick fix | It treats the symptom. The design flaw is raw outputs. |
| Free peer-to-peer chatter between subagents | Collaborative | Loses control flow and observability. Route through the orchestrator. |
| Multi-agent for tightly coupled tasks (shared mutable state, sequential code edits) | Parallel = fast | Coordination overhead and conflicts. Use a single agent or a chain. |
| Assuming subagents inherit the conversation history | Intuitive | Isolated contexts: they only get what's explicitly passed. |

---

## 1.5 End-to-End Architecture Evaluation ⭐

**Core concept**
- Check an architecture against scalability, maintainability, and access-control requirements, and identify the component most likely to fail first.
- Every design should be described as **input → processing → output → feedback loop**.

**Canonical skeleton: review checklist**

| Lens | Check | Typical first failure |
|---|---|---|
| **Scalability** | Rate limits and concurrency, Batch for offline work, caching, queueing | Synchronous calls under peak load hit rate limits |
| **Maintainability** | Versioned prompts and Skills, modular components, eval suite gating changes, model-version pinning | Untested prompt or model change causes a silent regression |
| **Access control** | Per-user authorization enforced **at the data/tool layer**, least-privilege tools, secrets outside prompts | RAG returns documents the user can't see |
| **Reliability** | Retries with backoff, idempotent side-effecting tools, fallback routing ⚠️ (tested under Integration in v1.1) | Duplicate side effects on retry |
| **Feedback** | Human corrections captured as eval data | No way to measure improvement |

**Best practices**
- Enforce permissions in code at retrieval or tool time, never through prompt instructions.
- Use async or batch for any workload that doesn't need a real-time answer.
- Pin model versions and gate upgrades behind evals.
- Find the single point of failure first: the component most likely to break under the stated load or risk.

**Exam traps**

| Trap | Why it's tempting | Why it's wrong |
|---|---|---|
| "Tell Claude in the system prompt not to reveal restricted docs" | Easy | Prompts aren't access control. Filter before retrieval. |
| Calling the model the first-failure point by default | It's the AI part | The answer is usually rate limits, auth, retrieval or non-idempotent tools. |
| Real-time API for an overnight job | Default habit | Batch is cheaper and avoids rate-limit pressure. |

---

## 1.6 Deployment Surface and Runtime Selection ⭐⭐ (new in v1.1)

**Core concept**
- Choose a platform (Anthropic API, Amazon Bedrock, Google Vertex AI, or Microsoft Foundry) and a runtime (Messages API loop, self-hosted Agent SDK, headless Claude Code, or Claude Managed Agents) under residency, compliance, and ownership constraints.
- Two separate decisions: **where the model is served** (platform) and **who runs the agent loop** (runtime).

**Canonical skeleton: decision order**
```
1. Hard constraints: data residency / region, compliance, existing cloud contract, IAM/network
2. → Platform
3. Ownership: who operates the loop, sandbox and state? Feature needs (betas)?
4. → Runtime
5. Verify feature parity on the chosen platform ⚠️
```

| Platform | Pick when |
|---|---|
| **Anthropic API** | You need the newest features and betas first, with the least integration |
| **Amazon Bedrock** | AWS shop: AWS IAM, VPC/private networking, AWS billing commitments, AWS regions |
| **Google Vertex AI** | GCP shop: GCP IAM, regional endpoints, GCP commitments |
| **Microsoft Foundry** | Azure/Microsoft shop: Entra ID, Azure governance and billing |

| Runtime | You own | Pick when |
|---|---|---|
| **Messages API loop** | Everything (loop, tools, state) | Max control, simple tool use, custom orchestration |
| **Agent SDK (self-hosted)** | Hosting and infra; harness provided (tools, context management, subagents, hooks, permissions) | Need a production agent harness **inside your own infra/region** |
| **Headless Claude Code** (`claude -p`) | CI runner | Scripted dev tasks: CI/CD, PR review, code migrations |
| **Claude Managed Agents** ⚠️ | Little (Anthropic hosts the harness and sandbox) | Fastest path, least ops, if residency and ownership constraints allow. Check current availability by platform and any beta status. |

**Best practices**
- Hard constraints (residency, compliance, contracts) decide first, convenience second.
- If the client must own and operate the runtime, self-host the Agent SDK rather than using Managed Agents.
- Check feature parity: beta features often reach the Anthropic API before the cloud platforms ⚠️.
- Use headless Claude Code for developer automation, not for customer-facing products.

**Exam traps**

| Trap | Why it's tempting | Why it's wrong |
|---|---|---|
| Managed Agents when the client requires runtime ownership or in-region processing | Least effort | It violates the ownership/residency constraint. |
| Anthropic API "because it has the newest features" when the org mandates an AWS/GCP/Azure boundary | Features | The compliance boundary wins. |
| Headless Claude Code as a production customer-facing backend | It's an agent harness | It's a dev-workflow tool. Use the Agent SDK or Managed Agents. |
| Building a custom Messages loop when an SDK harness meets every requirement | Control | You re-implement context management, tools and permissions. Higher maintenance. |

---

# Part 2: Consolidated

## Key facts to memorize

**Exam format**

| Item | v1.0 (to 6 Dec) | v1.1 (from 7 Dec) |
|---|---|---|
| Questions | 63 | 70 (60 scored) |
| Time | 120 min | 120 min |
| Pass mark | 720/1000 | 720/1000 |
| Domain 1 weight | 17% | 18% |
| Question style | Scenario-based; judge a design, configuration or trace and pick the fix | Same |

**Pattern names** ⭐
- Augmented LLM = model + retrieval + tools + memory.
- The 5 workflows: **prompt chaining, routing, parallelization (sectioning/voting), orchestrator-workers, evaluator-optimizer**.
- Agent = a model-directed loop using tool feedback, with stopping conditions.
- Skills = packaged instructions plus resources, loaded on demand (progressive disclosure).

**Delegation**
- Delegation criteria: **reversibility, stakes, accountability**.
- Outcomes: automate / automate + audit / assist / human-only.

**Value pillars**
- Efficiency, productivity, cost, transformation, performance/SLA.

**Cost and scale levers** ⚠️ verify current pricing
| Lever | Fact |
|---|---|
| Batch API | ~50% cheaper, async, results within 24h |
| Prompt caching | Cache reads ≈ 10% of base input price; default 5-min TTL, 1-hr option at a higher write cost |
| Model tiering / routing | Small model for easy cases, larger for hard ones |
| Multi-agent | ≈15× chat tokens (single agent ≈4×) |

**Platforms and runtimes**
- Platforms: Anthropic API, Bedrock, Vertex AI, Microsoft Foundry.
- Runtimes: Messages API loop, Agent SDK (self-hosted), headless Claude Code, Claude Managed Agents.

**Always / never rules** ⭐
- **Always** decompose before choosing a pattern.
- **Always** start with the simplest pattern that meets the bar.
- **Always** keep irreversible or accountable decisions human.
- **Always** enforce access control in code at the data/tool layer.
- **Always** give subagents explicit context, an output schema and a budget.
- **Never** treat retrieved docs, tool results, MCP responses or third-party Skills as instructions.
- **Never** pick a platform that violates residency or compliance for features.
- **Never** use multi-agent for tightly coupled or fixed processes.

---

## 5 exam-style questions

**Q1 (Pattern selection).** An insurer gets 50k emails/day in 6 well-defined categories. Each category has its own documented handling procedure. Latency and cost matter. Which design is BEST?
- A. An autonomous agent with tools for all 6 procedures that decides how to handle each email
- B. A routing workflow: a small, fast model classifies each email, then sends it to a category-specific prompt (with a model tier sized to each category)
- C. A multi-agent system with one subagent per category, coordinated by an orchestrator
- D. A single prompt to the most capable model containing all 6 procedures

✅ **B.** The categories are known and distinct, which is the textbook case for routing. It's cheap, fast and auditable.
- A: unpredictable paths and higher cost for a fixed process.
- C: coordination overhead and token cost for no benefit, since nothing runs in parallel.
- D: an overloaded prompt and the most expensive model on every email, which breaks the cost/latency targets.

---

**Q2 (Delegation).** A lender wants to "cut processing time 60% without hiring." Which delegation plan is BEST?
- A. Claude approves or denies applications; humans audit a 5% sample
- B. Claude automates intake and extraction and runs policy checks with an audit trail. It drafts the credit memo, and an officer makes the final decision.
- C. Keep every step human, but give officers a chat assistant
- D. Claude makes final decisions only on low-value loans

✅ **B.** It tiers the work by reversibility and accountability and automates the high-volume, low-risk steps that drive the metric.
- A: hands an accountable, possibly adverse decision to Claude, and sampling doesn't fix errors that can't be undone.
- C: unlikely to reach a 60% time reduction.
- D: denial is still an adverse, accountable decision whatever the loan size.

---

**Q3 (Deployment).** An EU healthtech company runs entirely on GCP. Data must stay in the EU, and it must use its GCP IAM and committed spend. It needs a long-running file-handling agent, and its security team insists on operating the runtime itself. BEST choice?
- A. Anthropic API + Claude Managed Agents
- B. Vertex AI (EU region) + Agent SDK self-hosted in their GCP project
- C. Anthropic API + a custom Messages API loop
- D. Headless Claude Code on engineers' laptops

✅ **B.** It meets residency, IAM, spend and runtime ownership, and the SDK supplies the agent harness.
- A: Anthropic-hosted runtime conflicts with the ownership requirement, and it's outside their GCP boundary.
- C: misses the GCP IAM/spend requirement, and you'd rebuild the harness yourself.
- D: a dev tool, not a governed production runtime.

---

**Q4 (Orchestrator decomposition).** In a multi-agent research system, the orchestrator's context overflows during synthesis, and when a run fails nobody can tell which subagent caused it. BEST fix?
- A. Move to a model with a larger context window
- B. Have subagents return condensed, structured findings with source references and a status field. Add per-subagent tracing, and have the orchestrator retry failed subagents.
- C. Merge all subagents into one agent
- D. Let subagents share findings with each other directly to cut orchestrator load

✅ **B.** It fixes both the synthesis-boundary problem and the observability and recovery problem.
- A: treats the symptom, and the observability gap remains.
- C: loses the parallel breadth benefit and gives no recovery.
- D: makes control flow and tracing worse.

---

**Q5 (Value + end-to-end evaluation).** A support org needs summaries of 200k tickets every night for next-day analytics. The budget ceiling is tight, and a cheaper model tier has passed the eval suite. All requests share a long fixed instruction block. BEST design?
- A. Real-time API calls to the most capable model, in parallel at midnight
- B. Batch API with the eval-validated cheaper model, plus prompt caching for the shared instructions
- C. A multi-agent pipeline that summarizes, critiques and rewrites each ticket
- D. Fine-tune a custom model first

✅ **B.** There's no real-time need, so batch gives about half the cost and avoids rate limits. Caching cuts the repeated input cost, and the eval-validated tier meets the quality bar.
- A: expensive, and a burst of real-time calls at midnight hits rate limits.
- C: multiplies the token cost with no stated quality gap.
- D: premature, since a validated model already meets the bar.

---

## Last-minute revision checklist
- ⭐ Decompose first, then pick the pattern, then the platform and runtime.
- ⭐ Use the simplest pattern that passes. Agents only when the steps are genuinely open-ended.
- ⭐ Know the 5 workflows and their "use when" triggers cold.
- Delegation depends on reversibility, stakes and accountability. Irreversible decisions stay with a human.
- Tie every design choice to the stated KPI and the cost/SLA ceiling.
- Subagents need explicit context, a schema and a budget, and return condensed results with tracing.
- Access control is enforced in code, never in the prompt.
- Constraints decide the platform. Ownership decides the runtime (self-hosted SDK vs Managed Agents).
- Batch for offline work, caching for repeated prefixes, routing for model tiering.
- Treat retrieved content, MCP results and third-party Skills as data, never as instructions.

Want a 10-question quiz or flashcards on this domain?
