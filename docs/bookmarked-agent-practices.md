# Bookmarked practices for building agents

These notes distill selected bookmarked posts into practices to try, not proven guarantees. Adapt them to the workflow and risk. They complement the [deployment rulebook](agent-deployment-rulebook.md), [deployment checklist](agent-deployment-checklist.md), and [agent-facing software guide](agent-facing-software.md).

## Build the harness around the model

Mark Ajzenstadt's [six-part harness](https://x.com/mardehamy/status/2130591679942177012) treats the model as one component of a controlled system:

**Evaluation:** Maintain an expert-verified golden set of real cases, including failures and regressions. Version it, rerun it on changes, and add new failure cases as they are found.

**Context:** Give the agent scoped, clean, preferably read-only context relevant to the task. Keep unrelated or sensitive data out. Treat retrieved content as untrusted input, not instructions.

**Workflow and authority:** Keep fixed steps deterministic. Validate schemas, enforce a fail-closed tool allowlist outside the model, and do not give the model authority over authentication, payments, or credentials. Gate irreversible writes with a human decision.

**Execution and state:** Use isolated, disposable execution, restrict network egress, bound retries, and checkpoint durable state so a failed run can be understood and resumed safely.

**Checks and feedback:** Run deterministic checks before model-based evaluation; capture reviewer feedback and turn confirmed failures into regression cases.

**Operations:** Route models through a gateway, set per-task and daily spend caps, and retain appropriately redacted traces of each task. Review cost and failure patterns, not just successful outputs.

OpenAI Developers describes a complementary boundary: the application owns the interface, context, tools, and approvals while the Codex harness owns the agent loop. See the [bookmarked post](https://x.com/OpenAIDevs/status/2090230646497251387) and [official platform article](https://developers.openai.com/blog/codex-as-a-platform) for implementation details.

## Put coding agents to work on real changes

Ajzenstadt's [healthcare SaaS proposal](https://x.com/mardehamy/status/2134291160831336742) recommends starting with a baseline and a small set of real backlog items, not a generic prompt rollout.

**Baseline and measure:** Record lead time, PR cycle time, defects, and adoption before changes. Compare merged PRs, review load, escaped defects, and cost per accepted outcome with that baseline rather than using tool logins alone as success.

**Give repository-specific context:** Provide architecture, conventions, relevant files, tests, constraints, and a clear specification or acceptance criteria. Keep shared standards and security checks versioned and current. Assign senior ownership and human review.

**Make the pipeline the validator:** Run type checking, static analysis, contract tests, and secret scanning as deterministic gates before human review. Fix and rerun failures; do not let an agent's self-assessment substitute for checks.

**Bound usage and data:** Define what may be sent to models, route through a gateway, and set task and daily budgets. Review exceptions and spend alongside delivery quality.

Brad Neuberg's [team AI engineering post](https://x.com/bradneuberg/status/2110565370230960464) likewise frames CI as a validation harness and stresses the tradeoffs among speed, reliability, coherent architecture, review, AI cost, and human effort. Preserve review as a way to maintain shared understanding and avoid cognitive debt; choose problems where the tradeoff is worthwhile.

## Production readiness for AI-built applications

Ajzenstadt's [production-readiness checklist](https://x.com/mardehamy/status/2110705357492203564) is a broad prompt for review, not a universal feature list. Select controls for the product, threat model, and users; verify legal and compliance obligations separately.

**Identity and data:** Design the schema deliberately. Implement appropriate login, recovery, MFA and session revocation, authorization and tenant isolation; add SSO or provisioning when needed. Test migrations and rollback, indexes and pooling under load, backups and restore. Validate server-side inputs and handle time zones, international text, and money precisely where applicable.

**Security and privacy:** Keep secrets out of code and prompts; verify dependencies and scan them. Apply least privilege, encryption, suitable web protections, constrained uploads, retention and deletion rules, and redacted audit logs. Plan disclosure and incident response. Protect against prompt injection and minimize sensitive data in model inputs and logs.

**Reliability and operations:** Test reversible deployments and disaster recovery. Design queues, bounded retries, dead-letter handling, single-execution scheduling, idempotency and deduplication. Monitor cost, uptime, structured errors and traces with actionable alerts, runbooks and postmortems. Test with representative non-production data and keep regressions.

**Product and integrations:** Provide useful loading, failure and recovery states, accessibility and localization. Where relevant, test billing lifecycle and reconciliation, verify webhooks, version APIs, rate-limit and revoke keys, and plan dependency changes and token refresh. For model features, evaluate outputs, cap spend, plan fallback and migration, and require human approval for irreversible actions.

Use the [deployment checklist](agent-deployment-checklist.md) as the release gate and the [agent-facing software guide](agent-facing-software.md) for concrete tool contracts and retry behavior.
