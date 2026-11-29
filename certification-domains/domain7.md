# **Claude Certified Architect – Professional (CCAR-P)**

# **Domain 7: Developer Productivity and Operational Enablement (8%)**

**Exam scope:** December 2026 blueprint, effective December 7, 2026. Product capabilities are verified against documentation available as of November 29, 2026; subsequent December releases cannot yet be verified.

This domain tests your ability to scale Claude-assisted software development across enterprise teams without compromising security, operational reliability, engineering standards, or human accountability.

The emphasis is not simply on using Claude Code to generate code. It is on configuring, packaging, distributing, governing, and operationalizing AI-assisted engineering workflows.

## **Official sub-domains**

| Sub-domain                                           | Primary examination focus                                                | Study priority |
| ---------------------------------------------------- | ------------------------------------------------------------------------ | -------------- |
| 7.1 Packaging and Distributing Claude Code Workflows | Plugins, Skills, hooks, marketplaces, managed settings                   | ⭐ Very high    |
| 7.2 Agent SDK and Claude Code Configuration          | Permission modes, hooks, subagents, headless execution, CI/CD            | ⭐ Very high    |
| 7.3 Accountability for AI-Generated Code             | Human ownership, code reviews, quality gates, engineering accountability | High           |

The study priorities are recommended preparation priorities, not official individual sub-domain weightings.

### **Central architectural principle**

> Standardize reusable workflows centrally, enforce non-negotiable controls programmatically, delegate implementation flexibility to teams, and retain human accountability for production changes.

# **Part 1: Per Sub-Domain Breakdown**

## **7.1 Packaging and Distributing Claude Code Workflows**

### **1. Core Concept**

A successful Claude Code workflow developed by one engineering team should be reusable across the organization without requiring every team to independently recreate its prompts, tools, agents, and security controls.

Claude Code **plugins** provide the packaging mechanism, **marketplaces** provide the distribution mechanism, and **managed settings** provide centralized governance.

⭐ The important distinction is between distributing a workflow and enforcing a policy. Installing a plugin does not, by itself, establish an enterprise security boundary.

### **Claude Code extensibility components**

| Component        | Purpose                                  | Example                                       |
| ---------------- | ---------------------------------------- | --------------------------------------------- |
| `CLAUDE.md`      | Persistent project instructions          | Coding conventions and architecture standards |
| Skills           | Reusable procedures and domain knowledge | Database migration procedure                  |
| Commands         | Explicitly invoked workflows             | `/review-pr`                                  |
| Hooks            | Event-driven programmatic controls       | Block unauthorized shell commands             |
| Subagents        | Specialized agents with separate context | Security reviewer                             |
| MCP servers      | External tools and data connectivity     | Jira, GitHub, internal APIs                   |
| Plugins          | Installable bundle of capabilities       | Enterprise engineering toolkit                |
| Marketplace      | Plugin discovery and distribution        | Internal approved plugin catalog              |
| Managed settings | Centralized configuration enforcement    | Restrict unapproved MCP servers               |

Skills are generally preferred over standalone custom commands for new reusable procedures.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://code.claude.com\&sz=32)

Claude Code Docs+1



### **⭐ Choosing the right extension mechanism**

| Requirement                                           | Best mechanism                       |
| ----------------------------------------------------- | ------------------------------------ |
| Explain repository naming conventions                 | `CLAUDE.md`                          |
| Teach Claude a reusable business procedure            | Skill                                |
| Execute validation after every file modification      | Hook                                 |
| Prevent a prohibited tool invocation                  | Permission rule or `PreToolUse` hook |
| Delegate security analysis to a specialist            | Subagent                             |
| Connect to an enterprise ticketing system             | MCP                                  |
| Distribute all these capabilities together            | Plugin                               |
| Make approved plugins discoverable                    | Marketplace                          |
| Prevent developers from overriding mandatory controls | Managed settings                     |

### **2. Canonical Skeleton**

#### **Enterprise plugin distribution architecture**

**Pilot engineering team**

Develop, test and validate workflow

#### **Versioned enterprise plugin**

Skills

Hooks

Subagents

Commands

MCP config

Scripts

**Approved internal marketplace**

Discovery, distribution and updates

**Managed settings**

Permissions · Approved integrations · Mandatory controls

**Team A**

Claude Code

**Team B**

Claude Code

**CI/CD**

Claude Code

**Monitoring and feedback**

Usage, policy violations, quality and productivity

#### **Standard plugin directory structure**

```
enterprise-engineering/
├── .claude-plugin/
│   └── plugin.json
├── skills/
│   ├── code-review/
│   │   └── SKILL.md
│   └── migration/
│       └── SKILL.md
├── commands/
│   └── review-pr.md
├── agents/
│   └── security-reviewer.md
├── hooks/
│   └── hooks.json
├── scripts/
│   └── validate-command.py
└── .mcp.json
```

#### **Example plugin manifest**

`.claude-plugin/plugin.json`

```
{
  "name": "enterprise-engineering",
  "version": "1.0.0",
  "description": "Standard enterprise development workflows",
  "author": {
    "name": "Engineering Platform Team"
  }
}
```

Claude Code discovers components in their conventional locations. The manifest can also specify custom component paths.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://code.claude.com\&sz=32)

Claude Code Docs+1



#### **Plugin marketplace commands**

```
/plugin marketplace add my-org/claude-marketplace

/plugin install enterprise-engineering@corporate

/enterprise-engineering:review-pr
```

Plugin components use namespacing to avoid naming collisions between independently installed plugins. The commands above are illustrative; the marketplace and plugin names are fictional.

### **⭐ Central governance vs. team autonomy**

| Centrally enforced                    | Team configurable         |
| ------------------------------------- | ------------------------- |
| Prohibited tools and commands         | Coding conventions        |
| Approved MCP integrations             | Framework-specific Skills |
| Marketplace restrictions              | Test commands             |
| Mandatory security controls           | Repository instructions   |
| Credential-handling policies          | Task-specific subagents   |
| Production access restrictions        | Development workflows     |
| Minimum release approval requirements | Documentation templates   |

A good enterprise design does not centrally prescribe every developer action. It centralizes controls that cannot be optional and allows teams to customize low-risk implementation details.

### **Configuration scopes**

| Scope   | Location                                                       | Purpose                                |
| ------- | -------------------------------------------------------------- | -------------------------------------- |
| Managed | `managed-settings.json` or administrator-managed configuration | Organizational policy                  |
| Project | `.claude/settings.json`                                        | Shared repository configuration        |
| User    | `~/.claude/settings.json`                                      | Personal preferences across projects   |
| Local   | `.claude/settings.local.json`                                  | Personal repository-specific overrides |

Typical precedence, from highest to lowest:

```
Managed settings
       ↓
Command-line arguments
       ↓
Local project settings
       ↓
Shared project settings
       ↓
User settings
```

Permission lists have additional merging and evaluation semantics. Do not assume ordinary configuration precedence permits a lower-level allow rule to defeat a deny rule.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://code.claude.com\&sz=32)

Claude Code Docs+1



### **High-yield managed settings**

| Configuration                              | Purpose                                                      |
| ------------------------------------------ | ------------------------------------------------------------ |
| `strictKnownMarketplaces`                  | Restrict permitted marketplace sources                       |
| `extraKnownMarketplaces`                   | Register additional marketplaces                             |
| `enabledPlugins`                           | Configure plugin enablement                                  |
| `allowManagedHooksOnly`                    | Restrict hook execution to permitted managed sources         |
| `allowedMcpServers`                        | Define approved MCP servers                                  |
| `deniedMcpServers`                         | Block specified MCP servers                                  |
| `allowManagedMcpServersOnly`               | Restrict which configuration sources can approve MCP servers |
| `permissions.deny`                         | Prohibit specified tool operations                           |
| `permissions.disableBypassPermissionsMode` | Prevent permission-bypass mode                               |

Exact availability and enforcement behavior depend on the installed Claude Code version and administration surface. In particular, restricting hooks can affect hooks bundled with plugins.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://code.claude.com\&sz=32)

Claude Code Docs+2



### **Architectural trade-offs**

| Approach                        | Advantage                                | Limitation                          |
| ------------------------------- | ---------------------------------------- | ----------------------------------- |
| Copy configuration manually     | Fast initial implementation              | Configuration drift                 |
| Shared repository configuration | Simple team collaboration                | Limited cross-repository governance |
| Plugin and marketplace          | Reusability and centralized distribution | Plugin lifecycle management         |
| Managed settings                | Enforceable organizational controls      | Reduced local flexibility           |
| Third-party plugins             | Faster capability adoption               | Supply-chain and trust risks        |

### **3. Best Practices**

- ⭐ Package proven workflows as versioned plugins and distribute them through approved marketplaces.
- Keep general repository instructions in `CLAUDE.md`; move detailed, reusable procedures into Skills.
- Enforce mandatory security requirements through managed settings, permission rules, hooks, and infrastructure controls.
- Review third-party plugins, executable scripts, dependencies, and MCP connections before approving distribution.
- Test plugin updates against representative workflows before broad rollout, with a rollback mechanism for defective releases.

**Exam decision rule:** If a workflow works for one team and must be reused across many teams, think **plugin + marketplace + managed settings**, not duplicated prompts.

## **7.2 Agent SDK and Claude Code Configuration**

### **1. Core Concept**

The Claude Agent SDK exposes the agent runtime behind Claude Code through programmatic interfaces. It allows developers to embed agentic capabilities into applications, scripts, CI/CD pipelines, and operational automation.

The architect must configure:

- Which tools the agent can access.
- Which actions require approval.
- Which actions are prohibited.
- Which operations can execute unattended.
- How specialized tasks are delegated.
- When an agent should stop.
- How agent activity is monitored and audited.

⭐ The highest-yield topic in this sub-domain is **permission-mode selection under different automation and security constraints**.

### **Claude Code vs. Claude Agent SDK**

| Dimension                      | Claude Code                             | Claude Agent SDK                |
| ------------------------------ | --------------------------------------- | ------------------------------- |
| Primary interface              | CLI, IDE and other supported interfaces | Python and TypeScript           |
| Primary use case               | AI-assisted software engineering        | Programmatic agent workflows    |
| Agent loop                     | Built in                                | Built in                        |
| File and shell tools           | Supported                               | Supported                       |
| Hooks                          | Supported                               | Supported                       |
| Subagents                      | Supported                               | Supported                       |
| MCP                            | Supported                               | Supported                       |
| Headless execution             | `claude -p`                             | SDK `query()`                   |
| Custom application integration | CLI invocation                          | Native programmatic integration |

Use headless Claude Code for straightforward scripting and CI integration. Use the Agent SDK when the application needs richer control over tool execution, events, sessions, approvals, and orchestration.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://code.claude.com\&sz=32)

Claude Code Docs+1



### **⭐ Permission modes**

| Permission mode     | Behavior                                                                | Best use case                              |
| ------------------- | ----------------------------------------------------------------------- | ------------------------------------------ |
| `default`           | Approval required for actions not already permitted                     | Interactive development                    |
| `acceptEdits`       | Automatically approves file edits and certain filesystem operations     | Controlled implementation tasks            |
| `plan`              | Primarily permits investigation and planning rather than implementation | Architecture analysis                      |
| `auto`              | Uses a classifier to assess actions and reduce routine approval prompts | Supervised or constrained autonomous work  |
| `dontAsk`           | Rejects operations that would otherwise require approval                | Restricted unattended CI jobs              |
| `bypassPermissions` | Skips most permission checks requiring user interaction                 | Strongly isolated, disposable environments |

Availability and detailed behavior can differ across SDK versions, Claude Code releases, models, and organizational configurations. In newer releases, `plan` can also interact with classifier-based approvals. Do not treat a permission mode as a substitute for infrastructure isolation.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://code.claude.com\&sz=32)

Claude Code Docs+1



### **⭐&#x20;**`dontAsk`**&#x20;vs.&#x20;**`bypassPermissions`

This is an especially important exam distinction.

`dontAsk`

No routine prompts. Unapproved operations that need permission are rejected.

`bypassPermissions`

Broad execution capability. Requires strong external isolation and remaining applicable controls.

\*Simplified flow. Explicit prohibitions, applicable hooks and external security boundaries may still prevent execution.

Both are useful for automation, but their security postures differ substantially.

- `dontAsk`: deny rather than interrupt.
- `bypassPermissions`: skip most approval prompts.

If a CI job must run unattended while retaining restrictive permissions, `dontAsk` is generally the stronger answer.

### **⭐ Permission evaluation**

Claude Code evaluates matching permission rules in this order:

```
Deny → Ask → Allow
```

| Rule    | Effect                                                |
| ------- | ----------------------------------------------------- |
| `deny`  | Reject matching operations                            |
| `ask`   | Require approval, subject to applicable mode behavior |
| `allow` | Preapprove matching operations                        |

A matching deny rule takes precedence over an allow rule, even if the allow rule is more specific.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://code.claude.com\&sz=32)

Claude Code Docs



#### **Example project configuration**

```
{
  "permissions": {
    "defaultMode": "dontAsk",
    "allow": [
      "Read",
      "Grep",
      "Glob",
      "Bash(pytest *)"
    ],
    "deny": [
      "Read(./.env)",
      "Edit(./secrets/**)",
      "Bash(git push *)",
      "Bash(terraform apply *)"
    ]
  }
}
```

This configuration illustrates a restricted code-analysis and testing workflow.

**Important:** It is not a complete security sandbox. For example, permitting a test runner can indirectly permit code execution through the tests. Production configurations must also constrain filesystem access, credentials, subprocesses, and network connectivity.

### **⭐ Hooks**

Hooks attach programmatic behavior to agent lifecycle events. Unlike natural-language instructions, command-based hooks can execute predefined checks independently of the model's judgment.

| Hook event           | Execution point                | Common use case                   |
| -------------------- | ------------------------------ | --------------------------------- |
| `PreToolUse`         | Before a tool executes         | Validate or block an operation    |
| `PostToolUse`        | After a tool executes          | Audit, lint or format             |
| `PostToolUseFailure` | After tool execution fails     | Failure telemetry                 |
| `UserPromptSubmit`   | When a prompt is submitted     | Validate input                    |
| `PermissionRequest`  | When permission is requested   | Custom approval policy            |
| `SessionStart`       | At session initialization      | Initialize environment or context |
| `Stop`               | When Claude attempts to finish | Check task completion             |
| `SubagentStart`      | When a subagent starts         | Track delegation                  |
| `SubagentStop`       | When a subagent finishes       | Validate specialist output        |
| `PreCompact`         | Before context compaction      | Preserve important external state |

### **Hook selection by control objective**

| Requirement                       | Appropriate hook                 |
| --------------------------------- | -------------------------------- |
| Prevent destructive commands      | `PreToolUse`                     |
| Prevent unauthorized file writes  | `PreToolUse`                     |
| Format code after editing         | `PostToolUse`                    |
| Record executed operations        | `PostToolUse`                    |
| Capture tool failures             | `PostToolUseFailure`             |
| Prevent premature task completion | `Stop`                           |
| Track specialist agent activity   | `SubagentStart` / `SubagentStop` |

⭐ `PostToolUse` cannot prevent an action that has already happened.

### **Hook exit codes**

| Exit code           | Meaning                                                                  |
| ------------------- | ------------------------------------------------------------------------ |
| `0`                 | Successful hook execution; structured output may carry a decision        |
| `2`                 | Blocking error for events that support blocking                          |
| Other nonzero codes | Generally non-blocking errors unless additional failure behavior applies |

For a `PreToolUse` command hook, exit code `2` can prevent a tool invocation. For `PostToolUse`, the same code cannot undo the operation.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://code.claude.com\&sz=32)

Claude Code Docs+1



### **Example hook configuration**

```
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "python /opt/company/validate_command.py"
          }
        ]
      }
    ]
  }
}
```

Conceptual execution flow:

```
Claude proposes shell command
            ↓
PreToolUse hook receives tool input
            ↓
Enterprise policy validation
            ↓
      Allowed?
       /    \
     Yes     No
      ↓       ↓
 Continue    Block
              ↓
       Return policy reason
```

For mandatory security checks, explicitly test timeout, malformed output, missing script, and hook-failure behavior. Do not assume that every hook error automatically blocks execution.

### **⭐ Subagent configuration**

Subagents are appropriate when a task benefits from specialized instructions, limited tool access, separate working context, or parallel execution.

Examples include:

| Subagent             | Responsibility                 | Tool access                   |
| -------------------- | ------------------------------ | ----------------------------- |
| Code reviewer        | Detect defects                 | Read, Grep, Glob              |
| Security reviewer    | Identify vulnerabilities       | Read, Grep, approved scanners |
| Test engineer        | Generate and execute tests     | Read, Edit, restricted Bash   |
| Documentation agent  | Update technical documentation | Read, scoped Edit             |
| Implementation agent | Implement approved changes     | Read, Edit, restricted Bash   |

#### **Example subagent definition**

`.claude/agents/security-reviewer.md`

```
---
name: security-reviewer
description: Review code changes for security vulnerabilities.
tools: Read, Grep, Glob
model: sonnet
---

Analyze the proposed changes for:

- Authentication and authorization defects
- Injection vulnerabilities
- Sensitive data exposure
- Insecure dependencies

Return findings with severity, evidence,
affected files, and recommended remediation.

Do not modify source code.
```

The restricted tool configuration is more important than the instruction not to modify code.

Subagents can use dedicated models, prompts, tool configurations and permission modes. Separate context also helps keep verbose research and analysis out of the parent agent's context.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://code.claude.com\&sz=32)

Claude Code Docs



### **When to use subagents**

| Scenario                                     | Decision                        |
| -------------------------------------------- | ------------------------------- |
| Small, straightforward edit                  | Single agent                    |
| Independent security and performance reviews | Parallel specialized subagents  |
| Large repository exploration                 | Research subagent               |
| Analysis that must not modify source code    | Read-only subagent              |
| Routine formatting                           | Deterministic formatter or hook |
| Sequential tasks sharing substantial context | Single agent may be simpler     |

Subagents introduce additional model calls and orchestration overhead. Use them when specialization, isolation, or parallelism justifies the extra cost.

### **2. Canonical Skeleton**

#### **Secure unattended CI/CD architecture**

**Issue / Pull request / CI event**

**Isolated CI runner**

Short-lived credentials · Restricted network · Limited filesystem

**Claude Code / Agent SDK**

dontAsk · Scoped permissions · Execution budget

**Pre-execution policy checks**

Managed rules and PreToolUse hooks

Implementation

Security review

Testing

**Automated quality gates**

Unit tests · Lint · SAST · Dependency checks

**Pull request and human approval**

Review diff, evidence and residual risk

**Protected merge and deployment**

### **Headless Claude Code**

```
claude -p "Review the proposed code changes" \
  --permission-mode dontAsk \
  --allowedTools "Read,Grep,Glob" \
  --max-turns 10 \
  --output-format json
```

Important CLI parameters:

| Parameter                     | Purpose                                   |
| ----------------------------- | ----------------------------------------- |
| `-p`                          | Non-interactive execution                 |
| `--permission-mode`           | Permission behavior                       |
| `--allowedTools`              | Preapproved tool operations               |
| `--disallowedTools`           | Prohibited tools or operations            |
| `--max-turns`                 | Bound agent iteration                     |
| `--max-budget-usd`            | Configure spending limits where supported |
| `--output-format json`        | Machine-readable output                   |
| `--output-format stream-json` | Streaming structured events               |
| `--resume`                    | Resume an existing session                |
| `--continue`                  | Continue the most recent conversation     |

⭐ `--allowedTools` is a preapproval mechanism, not necessarily an exclusive list of tools available to the agent. Other operations that require no approval may still run.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://code.claude.com\&sz=32)

Claude Code Docs+1



### **Claude Agent SDK — Python skeleton**

```
import asyncio
from claude_agent_sdk import query, ClaudeAgentOptions


async def main():
    options = ClaudeAgentOptions(
        cwd="/workspace/repository",
        permission_mode="dontAsk",
        allowed_tools=["Read", "Grep", "Glob"],
        disallowed_tools=["Bash", "Write", "Edit"],
        max_turns=10,
        setting_sources=["project"]
    )

    async for message in query(
        prompt="Review this repository for security defects.",
        options=options
    ):
        print(message)


asyncio.run(main())
```

This illustrates the configuration of a restricted review agent rather than a complete production implementation. It has not been executed here.

### **Agent SDK configuration concepts**

| Configuration      | Purpose                                  |
| ------------------ | ---------------------------------------- |
| `allowed_tools`    | Preapprove specified operations          |
| `disallowed_tools` | Deny specified operations                |
| `permission_mode`  | Global permission behavior               |
| `can_use_tool`     | Application-controlled approval callback |
| `hooks`            | Lifecycle-based programmatic controls    |
| `agents`           | Programmatic subagent definitions        |
| `mcp_servers`      | External tool configuration              |
| `setting_sources`  | Select filesystem configuration sources  |
| `max_turns`        | Bound the agent loop                     |
| `cwd`              | Establish working directory              |

Python generally uses snake_case; TypeScript commonly uses camelCase.

### **⭐ Approval callback vs. hook**

| Mechanism                     | Best use case                        |
| ----------------------------- | ------------------------------------ |
| `canUseTool` / `can_use_tool` | Application-mediated approval        |
| `PreToolUse`                  | Inspection before execution          |
| Permission rules              | Static authorization policy          |
| OS sandbox                    | Filesystem and network isolation     |
| IAM                           | Enforce identity-level authorization |

An approval callback is not necessarily called for every tool invocation. A tool already approved through another permission mechanism can bypass the callback.

If a requirement must apply consistently before execution, use the appropriate pre-execution control and reinforce it with infrastructure permissions.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://code.claude.com\&sz=32)

Claude Code Docs+1



### **3. Best Practices**

- ⭐ Select the most restrictive permission mode compatible with the workflow; prefer scoped approvals over broad permission bypass.
- Use programmatic pre-execution checks for security requirements and post-execution checks for verification.
- Run unattended agents with isolated workspaces, minimal credentials, restricted network access, timeouts and execution budgets.
- Configure subagents according to least privilege, and select model tiers according to measured task complexity and quality.
- Give Claude objective verification mechanisms such as test suites, acceptance criteria and lint checks instead of relying on its self-reported completion.

## **7.3 Accountability for AI-Generated Code**

### **1. Core Concept**

AI-assisted development changes how code is produced, but it does not transfer engineering accountability to the AI model.

The developer and responsible engineering team remain accountable for:

- Functional correctness.
- Security vulnerabilities.
- Architectural compliance.
- Maintainability.
- Licensing and intellectual property obligations.
- Production behavior and operational incidents.

⭐ AI-generated code should be subject to the same engineering standards as human-written code.

The architect must distinguish between **generation, verification, authorization, and ownership**. These are separate responsibilities.

### **Responsibility allocation**

| Activity                             | Claude                | Human / engineering team       |
| ------------------------------------ | --------------------- | ------------------------------ |
| Generate implementation              | Primary contributor   | Define requirements            |
| Generate tests                       | Assist                | Validate test coverage         |
| Identify defects                     | Assist                | Assess findings                |
| Propose architectural changes        | Assist                | Approve decisions              |
| Review security vulnerabilities      | Assist                | Accept or reject residual risk |
| Approve production changes           | Provide evidence      | Retain authority               |
| Own production incidents             | Support investigation | Accountable                    |
| Accept business and compliance risks | Provide analysis      | Authorized stakeholder         |

### **⭐ Automated verification vs. human review**

| Control           | Detects                                   | Limitation                                 |
| ----------------- | ----------------------------------------- | ------------------------------------------ |
| Unit tests        | Functional defects                        | Limited to covered behaviors               |
| Integration tests | Component interaction failures            | Environment-dependent coverage             |
| Linting           | Style and static code issues              | Cannot establish business correctness      |
| SAST              | Static security vulnerabilities           | False positives and coverage gaps          |
| SCA               | Dependency and licensing risks            | Does not prove safe implementation         |
| Secret scanning   | Exposed credentials                       | Cannot detect all data-handling violations |
| AI code review    | Broad potential defects                   | Probabilistic judgments                    |
| Human code review | Context, design and business implications | Time and reviewer expertise                |

A strong workflow combines objective automated checks, risk-based human review, and enforceable merge controls.

Anthropic's engineering guidance emphasizes giving Claude concrete checks to verify its work rather than relying on unverified claims of completion.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://code.claude.com\&sz=32)

Claude Code Docs+1



### **2. Canonical Skeleton**

#### **Accountable AI-assisted development lifecycle**

1\. Define requirements

Human-owned specification and acceptance criteria

2\. Generate implementation

Claude produces code and proposed tests

3\. Verify automatically

Tests, linting, security and dependency scans

4\. Review changes

Human reviewer examines diff and supporting evidence

5\. Authorize merge

Protected branch and required approvals

6\. Deploy and monitor

Controlled release, telemetry and incident ownership

### **Separation of duties**

```
AI implementation agent
         ↓
Independent verification
         ↓
Human code owner
         ↓
Protected repository merge
         ↓
Controlled deployment
```

An agent that generates a change should not be the sole authority determining whether that change is safe for production.

### **Risk-based review**

| Change category                  | Appropriate review                       |
| -------------------------------- | ---------------------------------------- |
| Formatting and documentation     | Lightweight verification                 |
| Routine business logic           | Standard peer review and tests           |
| Authentication and authorization | Security-focused review                  |
| Financial transaction logic      | Domain expert and engineering review     |
| Database migrations              | Migration validation and rollback review |
| Production infrastructure        | Authorized change approval               |
| Privacy-sensitive processing     | Security and privacy review              |

The objective is not to require manual approval for every line of code. It is to place effective controls at meaningful risk and release boundaries.

### **Measuring developer productivity**

Do not measure success exclusively through generated code volume.

| Metric                          | What it measures                        |
| ------------------------------- | --------------------------------------- |
| PR cycle time                   | Time from change initiation to merge    |
| Lead time for changes           | Speed of delivering changes             |
| Deployment frequency            | Delivery throughput                     |
| Change failure rate             | Reliability of releases                 |
| Failed deployment recovery time | Operational recovery                    |
| Escaped defect rate             | Quality problems reaching production    |
| Review effort                   | Human verification burden               |
| Rework rate                     | Defects and implementation inefficiency |
| Cost per accepted change        | AI workflow economics                   |
| Developer adoption              | Actual workflow usage                   |

⭐ Productivity improvement should be evaluated alongside code quality and operational outcomes.

Generating code twice as quickly provides limited value if security review effort, rework, and production incidents increase disproportionately.

These are recommended operational metrics, not prescribed examination thresholds.

### **3. Best Practices**

- Maintain an identifiable human owner for production code, including AI-generated contributions.
- Provide Claude with explicit acceptance criteria and executable verification checks.
- Use independent review and stronger approval requirements for security-sensitive or high-impact changes.
- Enforce mandatory checks through repository branch protection and CI/CD policy rather than prompt instructions.
- Evaluate developer productivity using delivery speed, quality, rework, cost, and operational reliability together.

# **Part 2: Consolidated Sections**

## **4. Exam Traps**

| Trap                                                 | Why it is tempting                             | Why it is wrong                                                                     |
| ---------------------------------------------------- | ---------------------------------------------- | ----------------------------------------------------------------------------------- |
| ⭐ Use `CLAUDE.md` to prohibit destructive commands   | Instructions are easy to distribute            | Prompt instructions do not enforce authorization                                    |
| ⭐ Use `bypassPermissions` for every unattended job   | Eliminates approval interruptions              | Grants unnecessarily broad execution capability                                     |
| `dontAsk` automatically approves everything          | It does not display approval prompts           | Operations requiring unresolved approval are denied                                 |
| `acceptEdits` approves every tool                    | File editing becomes automatic                 | Other operations may still require approval                                         |
| `plan` is a complete security sandbox                | Intended for planning                          | Planning mode is not an infrastructure security boundary                            |
| ⭐ `auto` guarantees safe operations                  | Uses a safety classifier                       | Classifier judgments are not deterministic authorization                            |
| ⭐ `allowedTools` defines the only available tools    | Sounds like a strict allowlist                 | It primarily specifies preapproved operations                                       |
| A specific allow rule overrides a broader deny rule  | Common authorization-system assumption         | Claude Code evaluates deny before allow                                             |
| ⭐ Use `PostToolUse` to prevent unauthorized changes  | Hook is associated with the relevant tool      | The operation has already executed                                                  |
| Every hook failure prevents execution                | Hooks appear to be enforcement controls        | Failure semantics vary by event and configuration                                   |
| Exit code `1` always blocks a tool call              | Conventional shell error code                  | Claude Code commonly uses exit code `2` for blocking                                |
| `canUseTool` inspects every tool call                | It is an approval callback                     | Previously approved calls can bypass it                                             |
| Installing a plugin enforces enterprise policy       | Plugin contains approved workflows             | Distribution and enforcement are separate concerns                                  |
| Marketplace approval guarantees every plugin is safe | The source is approved                         | Plugin contents, scripts and dependencies still require review                      |
| Project settings override managed settings           | Teams need local flexibility                   | Managed policy has higher precedence                                                |
| Subagents should inherit all parent tools            | Simplifies configuration                       | Violates least privilege                                                            |
| Use subagents for every simple task                  | Multi-agent architectures appear sophisticated | Adds unnecessary latency, cost and complexity                                       |
| AI-generated tests passing proves correctness        | Automated evidence looks objective             | Tests may omit important requirements and failure cases                             |
| ⭐ AI code review replaces human ownership            | Faster than manual review                      | Accountability remains with the responsible engineering team                        |
| Measure productivity by lines of code                | Easy to quantify                               | Code volume does not measure delivered business value                               |
| Container isolation alone is sufficient              | Containers provide process isolation           | Mounted secrets, host access and network permissions can expose sensitive resources |
| Give the agent production deployment credentials     | Enables end-to-end automation                  | Violates least privilege when those permissions are unnecessary                     |

## **5. Key Facts to Memorize**

### **A. Extension and distribution mechanisms**

| Feature              | Memorize                                        |
| -------------------- | ----------------------------------------------- |
| `CLAUDE.md`          | Persistent natural-language instructions        |
| `SKILL.md`           | Reusable procedural knowledge                   |
| Plugin               | Installable capability bundle                   |
| Marketplace          | Plugin discovery and distribution               |
| Hook                 | Event-driven automation or control              |
| Subagent             | Specialized agent with separate context         |
| MCP                  | Standardized external tool and data integration |
| Managed settings     | Centrally administered policy                   |
| Plugin namespace     | `/plugin-name:skill-name`                       |
| Plugin manifest      | `.claude-plugin/plugin.json`                    |
| Marketplace manifest | `.claude-plugin/marketplace.json`               |

### **B. Permission modes**

| Mode                | Memory shortcut              |
| ------------------- | ---------------------------- |
| `default`           | Ask when needed              |
| `acceptEdits`       | Approve routine edits        |
| `plan`              | Investigate and plan         |
| `auto`              | Classifier-assisted approval |
| `dontAsk`           | Deny rather than ask         |
| `bypassPermissions` | Skip routine approvals       |

⭐ Permission-rule precedence:

```
DENY > ASK > ALLOW
```

### **C. Configuration paths**

| Path                          | Purpose                        |
| ----------------------------- | ------------------------------ |
| `CLAUDE.md`                   | Project instructions           |
| `~/.claude/settings.json`     | User settings                  |
| `.claude/settings.json`       | Shared project settings        |
| `.claude/settings.local.json` | Local project overrides        |
| `.claude/agents/`             | Project subagents              |
| `.claude/skills/`             | Project Skills                 |
| `.claude/commands/`           | Custom commands                |
| `.mcp.json`                   | Project MCP configuration      |
| `managed-settings.json`       | Administrator-managed settings |
| `hooks/hooks.json`            | Plugin hook configuration      |

### **D. Hook behavior**

| Requirement                   | Remember                                 |
| ----------------------------- | ---------------------------------------- |
| Block before execution        | `PreToolUse`                             |
| Validate after execution      | `PostToolUse`                            |
| Capture execution failure     | `PostToolUseFailure`                     |
| Intercept permission requests | `PermissionRequest`                      |
| Prevent premature completion  | `Stop`                                   |
| Command hook success          | Exit code `0`                            |
| Blocking error                | Exit code `2`, where supported           |
| Mandatory failure handling    | Explicitly validate fail-closed behavior |

### **E. Agent SDK and headless execution**

| Feature              | Purpose                          |
| -------------------- | -------------------------------- |
| `query()`            | Programmatic agent execution     |
| `ClaudeAgentOptions` | Python agent configuration       |
| `claude -p`          | Non-interactive CLI execution    |
| `allowed_tools`      | Tool preapproval                 |
| `disallowed_tools`   | Tool denial                      |
| `can_use_tool`       | Approval callback                |
| `setting_sources`    | Configuration-source selection   |
| `max_turns`          | Bound agent iteration            |
| `--max-budget-usd`   | Spending control where supported |
| `stream-json`        | Structured streaming output      |

### **F. Accountability and verification**

| Concept              | Memorize                                             |
| -------------------- | ---------------------------------------------------- |
| Code ownership       | Human engineering team                               |
| Authorization        | Enforced by runtime and infrastructure controls      |
| Verification         | Tests, scanners and review                           |
| Production approval  | Authorized release process                           |
| Separation of duties | Generation is distinct from approval                 |
| Traceability         | Identity, changes, test results and approval records |
| Productivity         | Speed combined with quality and cost                 |
| Least privilege      | Minimum access needed to complete the task           |

### **G. Thresholds and limits**

Unlike domains focused on API economics and model capabilities, Domain 7 is primarily concerned with configuration choices and control placement.

There are no universal architectural thresholds for the following:

| Parameter                 | Selection criterion                              |
| ------------------------- | ------------------------------------------------ |
| Maximum agent turns       | Workflow complexity and termination requirements |
| Agent budget              | Cost ceiling per completed task                  |
| Number of subagents       | Specialization and parallelism benefits          |
| Test coverage target      | Application risk and engineering standards       |
| Number of human reviewers | Change impact and organizational policy          |
| CI timeout                | Expected execution duration and operational SLA  |
| Model tier                | Quality, latency and cost requirements           |

Do not memorize arbitrary thresholds as Anthropic-mandated requirements.

### **H. ⭐ Always/Never rules**

| Always                                                | Never                                                        |
| ----------------------------------------------------- | ------------------------------------------------------------ |
| Enforce critical security boundaries programmatically | Treat natural-language instructions as authorization         |
| Apply least privilege                                 | Grant broad permissions merely for convenience               |
| Distinguish distribution from enforcement             | Treat a plugin as a complete security boundary               |
| Validate actions before irreversible effects          | Depend exclusively on post-execution logging                 |
| Bound unattended agent execution                      | Permit unbounded execution without operational controls      |
| Preserve human accountability                         | Treat AI approval as equivalent to authorized human approval |
| Verify generated code objectively                     | Trust self-reported task completion                          |
| Review plugin supply-chain risks                      | Assume all marketplace content is trustworthy                |

## **6. Exam-Style Questions**

The following are original practice questions designed to reflect the architect-level reasoning expected in the examination. They are not actual examination questions.

### **Question 1 — Enterprise workflow distribution**

**Sub-domain:** 7.1 — Packaging and Distributing Claude Code Workflows

A financial services organization has 60 engineering teams. One team has developed a successful Claude Code workflow containing reusable Skills, a security-review subagent, validation hooks, and an MCP integration.

The organization wants to distribute the workflow across all teams. Security policies must not be overridden locally, but teams must remain free to customize framework-specific development procedures.

Which architecture BEST satisfies these requirements?

**A.** Copy the complete .claude directory into every repository and ask teams to preserve the security configuration.

**B.** Distribute a common CLAUDE.md containing all workflow and security instructions.

**C.** Package the workflow as a versioned plugin, distribute it through an approved marketplace, and enforce mandatory restrictions through managed settings.

**D.** Create a centrally hosted MCP server containing all prompts, hooks and security policies.

Check answer

### **Question 2 — Unattended execution**

**Sub-domain:** 7.2 — Agent SDK and Claude Code Configuration

A software company runs Claude Code in a nightly CI pipeline. The agent must analyze source code and execute approved tests. No human operator is available to approve tool requests.

The security team requires unapproved operations to be rejected rather than executed or left waiting for authorization.

Which configuration is BEST?

**A.** Enable bypassPermissions because the workflow must execute without interaction.

**B.** Use dontAsk with scoped tool approvals, explicit prohibitions and an isolated runner.

**C.** Use acceptEdits and grant unrestricted Bash access to prevent execution failures.

**D.** Use auto mode with no explicit permissions because its classifier determines whether every operation is safe.

Check answer

### **Question 3 — Hook placement**

**Sub-domain:** 7.2 — Agent SDK and Claude Code Configuration

An enterprise development agent can execute shell commands. During an unattended session, it attempted an infrastructure modification that violated company policy.

The organization wants to preserve approved shell operations but prevent unauthorized infrastructure changes before they occur.

Which solution is BEST?

**A.** Add a stronger instruction to CLAUDE.md describing prohibited infrastructure changes.

**B.** Use a PostToolUse hook to detect and log unauthorized infrastructure changes.

**C.** Increase the model's reasoning effort before executing shell commands.

**D.** Use a PreToolUse policy check and enforce corresponding restrictions through IAM and runtime isolation.

Check answer

### **Question 4 — Subagent least privilege**

**Sub-domain:** 7.2 — Agent SDK and Claude Code Configuration

A Claude Code implementation agent has permissions to read and modify application source code. The team wants to introduce a separate security-review agent that identifies vulnerabilities and produces remediation recommendations.

The security-review agent must not modify application files.

Which configuration BEST satisfies the requirement?

**A.** Define a security-review subagent with Read, Grep and Glob tools, and return structured findings to the parent agent.

**B.** Let the security reviewer inherit all parent tools and instruct it not to modify files.

**C.** Give the reviewer unrestricted Bash access so it can perform comprehensive analysis.

**D.** Run a separate implementation agent with acceptEdits and instruct it to perform a security review.

Check answer

### **Question 5 — Accountability for generated code**

**Sub-domain:** 7.3 — Accountability for AI-Generated Code

An engineering team adopts Claude Code for application development. The agent generates implementation code, creates unit tests and performs an initial review.

Management wants to reduce development cycle time without weakening accountability for production changes.

Which approach is BEST?

**A.** Allow automatic merging whenever the generated tests pass.

**B.** Require a second Claude agent to approve the implementation before automatically merging.

**C.** Require objective CI checks, an authorized human code-owner review and protected branch enforcement.

**D.** Require developers to manually rewrite every AI-generated change before merging.

Check answer

Practice assessment

# **0 / 5**

0 answered · 0 checked

Reset practice questions

## **7. Official Anthropic Documentation for Further Study**

| Resource                                                                                                     | Preparation priority |
| ------------------------------------------------------------------------------------------------------------ | -------------------- |
| [Claude Code permissions](https://code.claude.com/docs/en/permissions?utm_source=chatgpt.com)                | ⭐ Very high          |
| [Claude Agent SDK permissions](https://code.claude.com/docs/en/agent-sdk/permissions?utm_source=chatgpt.com) | ⭐ Very high          |
| [Managed settings](https://code.claude.com/docs/en/managed-settings?utm_source=chatgpt.com)                  | ⭐ Very high          |
| [Hooks reference](https://code.claude.com/docs/en/hooks?utm_source=chatgpt.com)                              | ⭐ Very high          |
| [Plugin reference](https://code.claude.com/docs/en/plugins-reference?utm_source=chatgpt.com)                 | High                 |
| [Plugin marketplaces](https://code.claude.com/docs/en/plugin-marketplaces?utm_source=chatgpt.com)            | High                 |
| [Subagents](https://code.claude.com/docs/en/sub-agents?utm_source=chatgpt.com)                               | High                 |
| [Headless execution](https://code.claude.com/docs/en/headless?utm_source=chatgpt.com)                        | High                 |
| [GitHub Actions integration](https://code.claude.com/docs/en/github-actions?utm_source=chatgpt.com)          | High                 |
| [Claude Code security](https://code.claude.com/docs/en/security?utm_source=chatgpt.com)                      | High                 |
| [Claude Code best practices](https://code.claude.com/docs/en/best-practices?utm_source=chatgpt.com)          | High                 |

## **Last-Minute Revision Checklist**

0 of 10 topics revised

0%

Plugin vs. Skill vs. hook vs. subagent vs. marketplace.

Managed, project, local and user configuration precedence.

Centralized security policy vs. team-level customization.

All six permission modes and their intended use cases.

dontAsk vs. bypassPermissions vs. auto.

Permission-rule precedence: deny → ask → allow.

PreToolUse vs. PostToolUse vs. Stop and hook exit codes.

Least-privilege subagents, headless execution and Agent SDK configuration.

Isolated CI runners, execution budgets and protected release gates.

Human code ownership, objective verification and engineering accountability.

**Final exam heuristic:** Prefer enforceable controls over prompt instructions, least privilege over convenience, reusable governed workflows over duplicated configurations, and human accountability over unrestricted AI autonomy.
