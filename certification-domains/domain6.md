Claude Certified Architect – Professional (CCAR-P)
Domain 6: Stakeholder Communication and Lifecycle Management (7%)
Exam weight: 7% — approximately 4–5 of the 60 scored questions.

Scope: December 2026 certification objectives, with Claude product capabilities verified through November 29, 2026. December 2026 product changes cannot yet be verified.
Official sub-domains
#	Sub-domain	Primary competency
6.1	Unsupportable Commitments in Requirements and SLAs	Identifying unrealistic commitments and resolving architectural constraints
6.2	Architecture Decision Records	Communicating architectural decisions, trade-offs, and residual risks
6.3	Operational Handoff Completeness	Ensuring production readiness, operational ownership, and maintainability

What the exam is really testing
This domain tests whether you can operate as a production AI solutions architect, rather than simply as an LLM application developer.

Expect scenarios involving discovery notes, SLA commitments, architecture decision records (ADRs), operational documentation, and conflicting stakeholder requirements.

The underlying decision principles are:
- ⭐ Distinguish probabilistic model behavior from deterministic application guarantees.
- ⭐ Identify binding business, security, regulatory, and operational constraints.
- Translate business expectations into measurable acceptance criteria.
- Document architectural trade-offs without overstating model capabilities.
- Ensure the receiving operations team can independently support the solution.

Part 1: Per Sub-Domain Breakdown
6.1 Unsupportable Commitments in Requirements and SLAs
Core Concept
An architect must identify business commitments that the proposed Claude architecture cannot reliably fulfill and resolve them before implementation or contractual acceptance.

Unlike traditional deterministic software, LLM-based systems introduce variability in:
- Factual accuracy and response consistency.
- Reasoning quality and instruction following.
- Token consumption and inference latency.
- Tool execution and external dependencies.
- Model availability and behavioral changes.
The architect must distinguish between what Claude can achieve statistically and what the surrounding application can enforce deterministically.

⭐ Never translate observed model performance directly into an unconditional contractual guarantee.
SLA, SLO and SLI
Term	Definition	Example
SLI — Service Level Indicator	Actual measured performance	Observed p95 latency of 2.8 seconds
SLO — Service Level Objective	Target performance level	p95 latency within 3 seconds
SLA — Service Level Agreement	Formal service commitment, potentially with contractual consequences	99.9% monthly service availability
Acceptance criterion	Condition that must be satisfied before acceptance	At least 98% extraction accuracy on an agreed test dataset
Error budget	Permitted failure within an SLO	0.1% unsuccessful requests under a 99.9% success SLO

Identifying unsupportable commitments
Stakeholder requirement	Problem	Recommended architectural response
100% factual accuracy	Generative outputs are probabilistic	Grounding, validation and human escalation
Zero hallucinations	Cannot be guaranteed through prompting alone	Evidence-based responses, abstention and verification
Every response within two seconds	Inference and tool latency vary	Percentile-based latency target, bounded processing and fallback
Identical output for identical input	Model behavior is not strictly deterministic	Persist approved results or use deterministic business logic
Unlimited concurrent requests	Provider quotas and infrastructure capacity are finite	Capacity planning, throttling and queues
Fixed cost regardless of usage	Token consumption and tool usage vary	Request budgets, usage caps and workload assumptions
100% autonomous processing	Exceptions and high-risk cases require intervention	Risk-based human approval
Guaranteed access to the newest Claude features	Deployment surfaces differ in feature availability	Document platform-specific availability and constraints
No customer data leaves a jurisdiction	Depends on the entire processing architecture	Verify residency across inference, storage, tools and logging

⭐ Translate vague requirements into measurable commitments
Consider an enterprise contract extraction application.

Poorly defined requirement:
Claude must extract all contractual obligations accurately and immediately.

Better-defined requirement:
Dimension	Example acceptance criterion
Recall	At least 98% for critical obligations
Precision	At least 95% across supported obligation categories
Latency	p95 processing time within 30 seconds for supported document sizes
Coverage	English-language contracts within defined document limits
Exceptions	Ambiguous obligations routed to legal reviewers
Security	All document access subject to tenant authorization
Evaluation	Representative, independently annotated contract dataset

These thresholds are illustrative business targets, not Anthropic guarantees.
Architectural trade-offs
Business priority	Appropriate approach	Trade-off
Low latency	Faster model tier, shorter context, streaming	Potential reduction in reasoning quality
High accuracy	Stronger model, retrieval, verification	Higher cost and latency
Low processing cost	Prompt caching, batch processing, model routing	Batch processing introduces delay
Strong consistency	Structured outputs and deterministic validation	Schema compliance does not guarantee semantic correctness
High availability	Queues, retries, approved fallback paths	Increased architectural complexity
High-risk decisions	Human approval before execution	Lower straight-through processing rate

Anthropic's latency and optimization guidance emphasizes selecting an appropriate model, limiting unnecessary tokens, caching reusable context and measuring performance against the actual workload. 

Claude Platform Docs+1

Canonical Skeleton
Stakeholder requirements
Business outcomes, constraints and expectations

Classify binding requirements and preferences

Assess technical feasibility
Model, deployment surface, quotas, tools and dependencies

Supportable

Define measurable acceptance criteria


Unsupportable

Clarify requirement or redesign architecture




Benchmark against representative workloads

Stakeholder agreement
SLA, SLO, acceptance criteria and residual risks

Best Practices
- ⭐ Define specific, measurable and task-relevant success criteria before optimizing prompts or selecting models.
- Evaluate representative workloads, including edge cases, rather than relying on demonstrations.
- Use deterministic graders for objectively verifiable outputs, LLM-based graders for nuanced judgments, and domain experts for consequential decisions.
- Start with the simplest architecture that satisfies the requirements; introduce agentic complexity only when it delivers measurable value.
- Communicate limitations, exception handling and performance assumptions explicitly.

Claude Platform Docs+2

6.2 Architecture Decision Records
Core Concept
An Architecture Decision Record (ADR) documents a significant architectural decision, the circumstances that led to it, the alternatives considered, and the consequences of adopting it.

For Claude-based systems, ADRs are particularly important because architectural decisions frequently involve competing requirements across:
Stakeholder	Typical concern
Business sponsor	ROI, productivity and business outcomes
Product owner	User experience and feature availability
Security team	Access control, prompt injection and data leakage
Legal and compliance	Residency, retention and regulatory obligations
Finance	Token costs and operational expenditure
Engineering	Maintainability, integration and scalability
Operations	Reliability, observability and incident response

An effective ADR explains why an architecture was selected under specific constraints, not merely what technologies were selected.

⭐ The best exam answer will usually make the trade-off and remaining risk explicit rather than claiming that all stakeholder requirements can be satisfied.
Binding constraints versus preferences
Requirement	Classification
Customer data must remain within an approved processing boundary	Binding constraint
Only authorized users can retrieve customer documents	Binding constraint
Maximum expenditure defined by an approved budget	Binding constraint
Product team prefers access to the newest model	Preference unless contractually required
Engineering prefers a managed runtime	Preference
Users prefer faster responses	Preference unless defined as a binding SLO

When a preference conflicts with a binding constraint, the binding constraint takes precedence.
⭐ Typical Claude architectural decisions
Decision	Alternatives	Trade-off to document
Deployment surface	Anthropic API, Amazon Bedrock, Google Vertex AI, Microsoft Foundry	Data custody, residency, feature availability
Model selection	Haiku, Sonnet, Opus	Quality, latency and cost
Agent runtime	Messages API loop, self-hosted Agent SDK, Claude Managed Agents	Operational ownership, control, hosting and state management
Retrieval	RAG, agentic search, full-corpus context	Retrieval quality, latency and token consumption
Integration	MCP, direct API, CLI	Standardization, security, performance
Processing	Synchronous API, Message Batches API	Responsiveness versus cost
Human oversight	Manual approval, risk-based approval, autonomous execution	Throughput versus risk
Model upgrades	Version pinning, controlled migration, automatic updates	Stability versus access to improvements

Availability of individual capabilities varies by model and deployment surface.
Canonical Skeleton
Architecture Decision Record
│
├── 1. Title, status and decision owner
├── 2. Business context
├── 3. Stakeholders and requirements
├── 4. Binding constraints and assumptions
├── 5. Alternatives considered
├── 6. Evidence and evaluation results
├── 7. Selected architecture and rationale
├── 8. Trade-offs and consequences
├── 9. Residual risks and mitigations
└── 10. Review triggers and approval


Example ADR
ADR-017: Model routing for enterprise contract analysis
Field	Decision
Status	Accepted
Business objective	Reduce contract review costs
Binding requirement	Maintain at least 98% recall for critical clauses
Alternative A	Process every contract using Opus
Alternative B	Process every contract using Haiku
Alternative C	Route routine extraction to Haiku and complex cases to Sonnet or Opus
Selected option	Alternative C
Rationale	Representative evaluations demonstrate that routing satisfies quality and budget requirements
Consequence	Additional routing and orchestration complexity
Residual risk	Difficult contracts may be incorrectly classified as routine
Mitigation	Validate routing decisions, escalate uncertain cases and sample routine cases for review
Risk owner	Application owner
Review trigger	Quality regression, cost increase or model migration

The critical distinction is that the evaluation provides evidence supporting the decision, not proof that future model behavior will always satisfy the target.
⭐ Residual risk
Residual risk is the risk that remains after mitigation controls have been implemented.
Original risk	Mitigation	Residual risk
Hallucinated contract terms	RAG and citation validation	Misinterpretation of correctly retrieved evidence
Unauthorized tool execution	Scoped permissions and approval gates	Authorized users may still approve inappropriate actions
Model quality regression	Version pinning and regression evaluations	Unexpected behavior on previously unseen inputs
Excessive token expenditure	Token limits and budget controls	Retries and legitimate complex workloads may consume additional resources
Provider outage	Circuit breaker and approved fallback	Fallback may provide reduced functionality

An ADR should neither hide residual risk nor represent mitigations as eliminating every possible failure.
Best Practices
The following ADR practices apply Anthropic's architectural and evaluation guidance to enterprise decision documentation; they are not a mandatory Anthropic ADR format.
- ⭐ Justify architectural decisions using measured task performance rather than generic model benchmarks.
- Prefer simpler workflows when they meet the requirement; document why additional autonomy is necessary.
- Make model, runtime and deployment-surface limitations explicit.
- Record known uncertainties, remaining risks, mitigation controls and human oversight boundaries.
- Revisit architectural decisions when model availability, workload characteristics or business constraints change.

Anthropic+3

6.3 Operational Handoff Completeness
Core Concept
Operational handoff transfers responsibility for a Claude-powered system from the implementation team to the team responsible for running, maintaining and supporting it.

A successful handoff must enable the receiving team to independently:
- Deploy and configure the application.
- Monitor quality, reliability and cost.
- Diagnose failures.
- Recover from incidents.
- Manage model and prompt changes.
- Maintain security and compliance controls.
- Escalate unresolved issues.
⭐ A working application is not necessarily an operationally ready application.
Essential operational handoff artifacts
Artifact	Required contents
Architecture documentation	Components, data flows, trust boundaries and dependencies
ADRs	Design rationale, alternatives and accepted risks
Deployment guide	Infrastructure, environments, configuration and deployment procedures
Model inventory	Model IDs, versions, deployment surfaces and retirement dependencies
Prompt inventory	System prompts, templates, versions and ownership
Agent configuration	Tools, Skills, subagents, permissions and execution boundaries
Evaluation suite	Test datasets, grading logic, baselines and release thresholds
Dependency inventory	APIs, MCP servers, databases, retrieval services and owners
Security documentation	IAM, secrets management, access controls and retention policies
Monitoring dashboards	Quality, latency, availability, usage and cost
Incident runbook	Diagnosis, mitigation, recovery and escalation procedures
Rollback procedure	Previous deployable configuration and restoration instructions
Capacity plan	Expected load, provider quotas, concurrency and scaling assumptions
Ownership matrix	Accountable owners, support responsibilities and escalation contacts

⭐ Claude-specific operational dependencies
Dependency	What must be documented
Claude model	Exact model identifier and supported replacement
API credentials	Secret location, rotation procedure and access ownership
Rate limits	RPM, ITPM, OTPM and quota increase procedure
Prompt caching	Cache breakpoints, TTL, expected hit rate and monitoring
Extended/adaptive thinking	Configured reasoning settings, supported models and cost implications
Message Batches API	Submission, polling, result retrieval and expired-request handling
MCP	Server endpoints, authentication, permissions and failure handling
Agent Skills	Version, dependencies, allowed capabilities and owner
Agent runtime	Session persistence, sandboxing and execution limits
Retrieval pipeline	Index refresh frequency, authorization and freshness assumptions
Usage reporting	Workspace attribution, budget thresholds and reporting access

Production monitoring
Traditional infrastructure monitoring is insufficient for an LLM application. A system can return HTTP 200 responses while producing incorrect business outcomes.
Illustrative production monitoring dashboard
Example application metrics — not universal Claude thresholdsService availability99.96%
Target ≥ 99.9%

Critical obligation recall94.2%
Target ≥ 98%

End-to-end p95 latency2.4s
Target ≤ 3s

Cost per successful task$0.14
Target ≤ $0.10



Quality by document category
NDAs

99.1%




Service agreements

98.4%




Supplier contracts

95.2%




Complex amendments

87.3%




The infrastructure is healthy, but the business quality target is being violated.
Key monitoring dimensions
Dimension	Metrics
Quality	Accuracy, precision, recall, groundedness, task completion
Performance	TTFT, end-to-end latency, p50, p95, p99
Reliability	Error rate, timeout rate, retry rate, availability
Cost	Input/output tokens, cost per task, monthly expenditure
Caching	Cache reads, cache writes, cache hit rate
Agent execution	Tool failure rate, iterations, successful completion
Human oversight	Escalation rate, rejection rate, correction rate
Security	Unauthorized access attempts, policy violations, injection detections

Anthropic provides usage and cost reporting capabilities that can support consumption monitoring and workspace-level attribution. These should be complemented by application-specific quality and operational telemetry. 

Claude Platform Docs+1

⭐ Incident response runbook
Failure	Likely cause	Operational response
HTTP 429	Rate limit or applicable provider limit	Inspect error details, respect retry-after when present, throttle and queue requests
HTTP 529	Temporary API overload	Bounded retry with exponential backoff and jitter
HTTP 401	Authentication failure	Verify credentials and secret configuration
HTTP 403	Insufficient permissions	Validate access policy; do not bypass authorization
Token limit reached	Output budget exhausted	Inspect stop_reason, adjust budget or split workload
Quality degradation	Prompt, model, retrieval or tool regression	Inspect traces, reproduce failure and run targeted evaluations
Increased costs	Longer context, more output tokens or additional agent calls	Examine token telemetry, cache utilization and execution loops
MCP server unavailable	Integration dependency failure	Apply timeout, circuit breaker and approved fallback
Incorrect external action	Tool validation or orchestration failure	Contain incident, inspect audit trail and prevent duplicate execution
Model retirement	Lifecycle dependency	Execute tested migration plan before retirement

For the first-party Claude API, 429 and 529 represent different failure conditions. An effective runbook distinguishes transient failures from authentication, configuration and spending-limit problems. 

Claude Platform Docs+1

Model lifecycle management
Model deprecation announced
          ↓
Identify affected applications
          ↓
Select supported replacement
          ↓
Run regression evaluations
          ↓
Compare quality, latency, safety and cost
          ↓
Adjust prompts and configuration
          ↓
Stakeholder / release approval
          ↓
Canary deployment
          ↓
Monitor production performance
          ↓
Full rollout or approved rollback
          ↓
Update documentation and baselines


⭐ Version pinning reduces uncontrolled changes; it does not eliminate the need for migration planning.

Anthropic maintains model retirement schedules. Once a model is retired, continuing to reference its pinned identifier does not preserve access. Retirement schedules may differ across deployment surfaces. 

Claude Platform Docs

Canonical Skeleton
Development team
Implementation, architecture and evaluation evidence

Deployment
Infrastructure, configuration, dependencies

Observability
Quality, cost, latency, errors

Recovery
Runbooks, rollback, fallback

Governance
Ownership, risks, security controls



Operational readiness review
Deployment rehearsal, incident simulation and recovery validation

Production operations team
Explicit ownership and acceptance

Continuous monitoring, evaluation and controlled change

Best Practices
- ⭐ Combine automated evaluations, production monitoring and periodic human review to detect quality regressions.
- Maintain reproducible versions of prompts, model configurations, Skills and tool definitions.
- Monitor token consumption, workspace expenditure, quotas and external dependencies.
- Provide actionable runbooks that distinguish retryable failures from permanent errors.
- Track model deprecation announcements and validate replacements before production migration.

Anthropic+3

Part 2: Consolidated Sections
4. Exam Traps
These are likely distractor patterns derived from the domain's competencies, not actual examination questions.
Trap	Why it is tempting	Why it is wrong
⭐ Promise 100% accuracy using Opus	Stronger models generally improve reasoning	A stronger model does not guarantee factual correctness
⭐ Use temperature=0 to guarantee identical outputs	Lower sampling randomness improves consistency where supported	It does not guarantee determinism
Treat structured outputs as factual validation	Schema-constrained outputs are machine-readable	Correct structure does not imply correct content
Use average latency as the only SLA metric	Easy to calculate and communicate	Hides poor tail latency and slow requests
Use streaming to guarantee lower total latency	Users receive the beginning of a response sooner	Streaming primarily improves perceived responsiveness
Use batch processing for strict real-time SLAs	Significant token cost savings	Asynchronous processing is incompatible with strict interactive deadlines
Assume RAG eliminates hallucinations	Responses have access to external evidence	Retrieval and interpretation can still fail
Guarantee quality based on a successful PoC	Demonstrations provide convincing results	PoCs may not represent production workloads
Use generic benchmark scores as business acceptance criteria	Easy model comparison	Benchmarks may not measure the actual business task
⭐ Choose a managed runtime despite a conflicting residency obligation	Reduces operational complexity	Binding compliance constraints take priority
Select the architecture preferred by most stakeholders	Appears collaborative	Majority preference cannot override mandatory requirements
Write an ADR containing only the selected technology	Concise documentation	Omits rationale, alternatives, assumptions and consequences
⭐ Claim mitigation eliminates all residual risk	Makes approval easier	Conceals remaining exposure and uncertainty
Treat zero data retention as data residency	Both concern data governance	Retention and geographic processing are different obligations
Automatically upgrade to the newest model	Newer models may perform better	Model changes may introduce regressions
⭐ Assume a pinned model remains available indefinitely	Protects against uncontrolled upgrades	Providers can retire pinned models
Monitor only HTTP errors and uptime	Standard operational practice	Semantic failures can occur with successful API responses
Retry every failed API request	Automatic retries improve resilience	Permanent errors require corrective action
Retry side-effecting tools without idempotency	May complete failed operations	Can produce duplicate business actions
Hand over source code without a runbook	Engineers can inspect the implementation	Operations cannot reliably diagnose and recover from incidents
Record complete prompts and responses in every log	Maximizes debugging information	Can expose confidential or regulated information
Make all workflows require human approval	Appears safer	Creates unnecessary operational bottlenecks in low-risk paths
Treat provider uptime as application uptime	Claude is a major dependency	Retrieval, authentication, tools and other components can fail independently
Use an LLM's self-reported confidence as calibrated probability	Provides a convenient routing score	Self-reported confidence requires independent validation


5. Key Facts to Memorize
5.1 Requirements and SLA terminology
Concept	Key fact
⭐ SLI	Measured service behavior
⭐ SLO	Target service behavior
⭐ SLA	Formal service commitment
Binding constraint	Non-negotiable requirement
Preference	Desirable but negotiable characteristic
Acceptance criterion	Measurable condition for accepting a solution
Functional requirement	What the system must do
Non-functional requirement	How well or under what conditions it must operate
Baseline	Reference performance used for comparison
Error budget	Permissible failure under a specified SLO
Abstention	Declining to provide an unsupported answer
Straight-through processing	Completing a business process without manual intervention
Tail latency	Latency experienced by the slowest portion of requests

5.2 Quality and performance metrics
Metric	Definition
Accuracy	Correct predictions divided by total predictions
Precision	True positives divided by all predicted positives
Recall	True positives divided by all actual positives
F1 score	Harmonic mean of precision and recall
Groundedness	Degree to which a response is supported by available evidence
Task success rate	Successfully completed tasks divided by attempted tasks
Escalation rate	Proportion of cases routed for additional intervention
TTFT	Time to first token
End-to-end latency	Total elapsed time until task completion
p95 latency	Latency at or below which approximately 95% of observations fall
MTTR	Mean time to repair or recover, as defined by the organization
MTTD	Mean time to detect
Cost per successful task	Total processing expenditure divided by successfully completed tasks

⭐ Select the metric that corresponds to the business failure being avoided.

For example, recall may be more important than precision when missing a critical contractual obligation creates greater risk than reviewing an unnecessary extraction.
5.3 Availability targets
Monthly availability and error budget
Illustrative 30-day measurement periodAvailability	Permitted downtime
99%	7h 12m
99.9%	43m 12s
99.95%	21m 36s
99.99%	4m 19s


These are mathematical availability budgets, not contractual commitments from Anthropic.
5.4 Claude capabilities and operational facts
Feature	Fact to memorize
⭐ Message Batches API	Asynchronous processing with a 50% token pricing discount compared with standard API pricing
Batch expiration	Requests not completed within the 24-hour batch processing window can expire
Prompt caching	Reuses processed prompt prefixes to reduce latency and cost
Default cache TTL	5 minutes
Extended cache TTL	1 hour, where supported
Streaming	Delivers partial responses as they are generated
Structured outputs	Constrains response structure using a supported schema
Structured output exceptions	Refusals and token-limit termination can produce non-conforming outputs
stop_reason	Indicates why model generation stopped
request-id	Useful for request correlation and provider support
RPM	Requests per minute
ITPM	Input tokens per minute
OTPM	Output tokens per minute
retry-after	Indicates how long to wait before retrying when provided
Usage and Cost API	Supports programmatic usage and expenditure reporting
Workspaces	Provide administrative separation and usage attribution
Model pinning	Reduces unintended version changes
Model deprecation	Notification that an existing model is approaching retirement
Model retirement	Model is no longer accessible on the relevant deployment surface


Claude Platform Docs+6
Feature availability, quotas, pricing and model support are version- and platform-dependent. There is no universal RPM, ITPM or OTPM limit for every Claude deployment.
5.5 API error codes
HTTP code	Error	Typical action
400	Invalid request	Correct request or configuration
401	Authentication failure	Verify credentials
403	Permission denied	Correct authorization
404	Resource not found	Verify resource or model availability
413	Request too large	Reduce or split request
⭐ 429	Rate limit or applicable usage limit	Inspect details, throttle or resolve limit
500	Internal server error	Bounded retry when appropriate
504	Timeout	Inspect timeout budget and processing duration
⭐ 529	Overloaded	Backoff, jitter and bounded retry


Claude Platform Docs+1
5.6 Architecture decision and lifecycle terminology
Concept	Meaning
⭐ ADR	Records the rationale and consequences of an architectural decision
Residual risk	Remaining risk after mitigation
Risk acceptance	Authorized decision to tolerate a defined remaining risk
Review trigger	Event requiring reconsideration of an existing decision
Regression evaluation	Checks whether a change has degraded existing behavior
Canary deployment	Gradually releases a new configuration to limited production traffic
Shadow deployment	Evaluates a candidate using production-like traffic without returning its output to users or executing side effects
Rollback	Restores a supported, previously validated configuration
Circuit breaker	Temporarily prevents calls to a failing dependency
Idempotency	Repeated execution does not produce additional unintended effects
Graceful degradation	Preserves acceptable functionality when a dependency fails
Runbook	Documented operational diagnosis and recovery procedure
RACI	Responsible, Accountable, Consulted, Informed
RTO	Target time to restore service after disruption
RPO	Maximum tolerable data loss expressed as a time interval

5.7 Always/Never decision rules
Always	Never
Validate model quality against representative workloads	Guarantee zero hallucinations from prompting alone
Prioritize binding constraints	Override mandatory compliance for convenience
Document assumptions and residual risks	Present probabilistic behavior as deterministic
Use measurable business acceptance criteria	Substitute generic benchmarks for task-specific evaluations
Maintain operational ownership and escalation procedures	Assume source code alone constitutes handoff
Regression-test model and prompt changes	Automatically upgrade production models without appropriate validation
Distinguish semantic failures from infrastructure failures	Assume HTTP 200 means business success
Use bounded retries and appropriate idempotency	Retry irreversible actions blindly
Document provider and tool dependencies	Assume managed hosting eliminates operational responsibility
Validate fallback behavior	Route sensitive data to an unapproved deployment surface


6. Five Exam-Style Questions
The following are original practice questions. The distribution is two questions on requirements and SLAs, one on ADRs, and two on operational handoff. Individual sub-domain exam weights are not specified.
Domain 6 practice examination
5 questions · Single best answer

0/5



6.1 — Unsupportable Commitments in Requirements and SLAsQuestion 1: Unrealistic accuracy commitment
A legal technology company is developing a Claude-powered contract analysis application. Discovery notes contain three requirements: 100% recall for critical termination clauses, fully autonomous processing, and a p95 response time of 15 seconds. Evaluation results show 97% recall, with ambiguous contractual language responsible for most failures. Which approach is BEST?
A. Upgrade to the most capable Claude model and retain the existing commitments.

B. Introduce a system prompt requiring Claude to identify every termination clause and eliminate hallucinations.

C. Renegotiate the recall commitment using representative evaluation evidence and introduce a review path for ambiguous or high-risk contracts.

D. Use structured outputs to guarantee that every termination clause appears in the response.

Check answerReveal explanation


6.1 — Unsupportable Commitments in Requirements and SLAsQuestion 2: Cost versus latency commitment
An enterprise assistant must complete interactive requests within a p95 latency target of three seconds. Finance requests a 50% reduction in inference expenditure. An architect proposes replacing all synchronous Claude API calls with the Message Batches API. What should the reviewing architect recommend?
A. Reject batch processing for the interactive path; evaluate caching and model routing while reserving batch processing for offline workloads.

B. Accept the proposal because most batches finish within an hour.

C. Accept the proposal and stream partial batch results to satisfy the latency requirement.

D. Switch every request to the cheapest model without performing additional evaluations.

Check answerReveal explanation


6.2 — Architecture Decision RecordsQuestion 3: Missing architectural trade-off
A regulated enterprise requires customer data to remain within an approved cloud processing boundary. Its product team wants immediate access to newly released Claude features. The proposed ADR selects an approved cloud deployment surface but states that all future Claude capabilities will be available immediately. Which ADR revision is BEST?
A. Remove the residency requirement because the selected provider is enterprise-grade.

B. Retain the claim because deployment surfaces provide identical capabilities.

C. Replace the residency requirement with a zero-data-retention configuration.

D. Record residency as binding, document potential feature-availability delays, verify capabilities against the selected surface and establish a review trigger.

Check answerReveal explanation


6.3 — Operational Handoff CompletenessQuestion 4: Missing quality monitoring
A Claude-powered customer support agent has been handed over to operations. The monitoring dashboard reports 99.99% uptime, normal response latency and no unusual HTTP errors. Customers nevertheless report that the agent is providing incorrect policy information after a retrieval index update. Which addition to the handoff package would BEST address this gap?
A. Increase infrastructure monitoring frequency from five minutes to one minute.

B. Add groundedness and retrieval-quality evaluations, index version tracking, alert thresholds and an index rollback runbook.

C. Configure automatic retries whenever the agent returns HTTP 200.

D. Increase the model's reasoning effort for all customer requests.

Check answerReveal explanation


6.3 — Operational Handoff CompletenessQuestion 5: Model retirement and migration
A production Claude application uses a pinned model version scheduled for retirement in 30 days. The operations team receives a handoff package containing deployment instructions, API configuration and infrastructure dashboards. It contains no evaluation baseline or model migration procedure. Which action is BEST before accepting operational ownership?
A. Remove version pinning so the application automatically uses whichever model is newest.

B. Retain the pinned identifier indefinitely because version pinning prevents retirement.

C. Require a representative regression suite, replacement-model validation, migration ownership, staged rollout and a rollback or fallback plan within the retirement timeline.

D. Delay all migration activities until the provider retires the existing model.

Check answerReveal explanation


Show all answers
 Reset quiz


High-Yield Exam Decision Framework
When presented with a Domain 6 scenario, identify the defective artifact first.
Scenario presents	Look for	Best corrective action
Discovery notes	Unsupported business expectation	Clarify requirement or redesign
Draft SLA	Unmeasurable or unrealistic guarantee	Define bounded, measurable commitments
Architecture proposal	Conflict with mandatory constraint	Prioritize binding constraint
Draft ADR	Missing trade-off or assumption	Document rationale and consequences
Risk acceptance record	Overstated mitigation effectiveness	Document residual risk
Handoff package	Missing dependency or ownership	Document dependency and accountable owner
Monitoring dashboard	Missing semantic quality signal	Introduce task-specific monitoring
Incident runbook	Missing recovery procedure	Document diagnosis, recovery and escalation
Model retirement notice	Missing migration plan	Evaluate replacement and stage migration

⭐ The three central principles of Domain 6
Sub-domain	Principle
Requirements and SLAs	Promise only what the architecture can support and evidence.
Architecture Decision Records	Explain the decision, trade-off and remaining risk.
Operational Handoff	Ensure another team can independently operate, diagnose and recover the system.


Last-Minute Revision Checklist
- [ ] ⭐ Distinguish deterministic application controls from probabilistic model behavior.
- [ ] Memorize the difference between SLA, SLO and SLI.
- [ ] Recognize unsupported commitments involving accuracy, latency, cost and autonomy.
- [ ] Prioritize binding constraints over stakeholder preferences.
- [ ] ⭐ Remember ADR components: context, alternatives, decision, rationale, consequences and residual risk.
- [ ] Distinguish structured output compliance from semantic correctness.
- [ ] Remember batch processing, caching, streaming and their respective trade-offs.
- [ ] Understand model pinning, deprecation, regression evaluation and controlled migration.
- [ ] Distinguish HTTP 429 from 529 and understand bounded retries and idempotency.
- [ ] ⭐ Verify that operational handoff covers quality monitoring, dependencies, ownership, runbooks, escalation and rollback.
