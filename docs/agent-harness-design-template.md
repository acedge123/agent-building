# Agent harness design template

Copy this template for a specific workflow and replace the prompts with decisions and evidence. It adapts Mark Ajzenstadt's [six-part harness post](https://x.com/mardehamy/status/2130591679942177012); it is not a claim that the controls alone make an agent production-ready. Use it with the [deployment rulebook](agent-deployment-rulebook.md) and [checklist](agent-deployment-checklist.md).

## Workflow and ownership

**Workflow, owner, and intended outcome:** ...

**Inputs, outputs, systems, and definition of correct:** ...

**Failure conditions, escalation path, and prohibited actions:** ...

## Evaluation

**Golden set:** Identify real cases, the expert who verifies expected outcomes, versions, and where cases are stored. Include normal, edge, adversarial, and regression cases without exposing production secrets.

**Release evidence:** Record baseline and candidate results, deterministic checks, human review, thresholds, and a link to the run. Add confirmed failures to the set and rerun it after changes.

## Context and authority

**Context sources and data boundary:** List permitted sources, minimum fields, freshness, and forbidden data. Separate untrusted retrieved text from instructions. Start with read-only access where feasible.

**Tool contract and policy:** List allowed tools, schemas, caller identity, scope, and server-side authorization. Specify fail-closed behavior for unknown tools, invalid inputs, or unavailable policy checks. Authentication, credentials, and payment authority remain outside model control.

**Human gate:** Name the approver, the exact action and data to review, expiration or revision rules, and what happens on denial or timeout. Require approval before irreversible writes.

## Runtime and recovery

**Isolation:** Specify the disposable execution environment, network egress allowlist, data access, resource limits, and cleanup.

**State and retries:** Identify durable checkpoints, retry and time limits, idempotency boundaries, and how to distinguish completed, failed, and unknown outcomes. Document recovery and escalation after interruption.

## Checks, feedback, and operations

**Validation sequence:** List schema, policy, and deterministic checks before any model-based grading; identify the human review gate and the result of each failure.

**Feedback loop:** Record how reviewers report errors, who validates them, and how verified cases become regressions. Do not silently treat model-generated feedback as ground truth.

**Gateway and observability:** Record routing and fallback, per-task and daily budgets, trace identifiers, redaction and retention, cost and latency metrics, alerts, and the owner who responds. Specify how to disable or roll back the workflow.

See [bookmarked practices](bookmarked-agent-practices.md) for the coding-agent and production-readiness tips and their sources.
