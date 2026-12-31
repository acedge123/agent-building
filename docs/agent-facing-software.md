# Building software that agents can use

A useful test for an agent-facing feature is what happens after a timeout. Can a fresh agent tell whether the action happened, whether it may retry, and what to tell the user? The answer depends as much on the application contract as on the model.

## Give coding agents a reproducible starting point

- Put the supported runtime, install command, offline check, and entry point in the README. Run those commands from a clean checkout in CI. Declare compilers and test runners in the project so a developer's global install cannot hide a missing dependency.
- Keep shared engineering rules in one versioned playbook. Use each coding tool's instruction file for local details such as the migration owner, generated directories, or the command that exercises the affected package. Link back to the shared rules.
- Put an acceptance example beside the implementation. Describe the starting state, the action, the expected result, and which records may change. Include a failure case a happy-path demo would miss.
- Use fixture identities and fake downstream services for the default test run. Keep a separate integration check for live wiring. For a release comparison, pin the fixtures, configuration, and code revision so another builder can reproduce the result.

## Wrap a business operation in MCP

A Model Context Protocol (MCP) tool should describe an action a caller can understand and verify. Keep the wrapper thin. Parse the input, derive the actor and tenant from the authenticated request, call the same application service as the UI, and translate the result into a documented response.

| Contract question | Example for a review request |
| --- | --- |
| What does success mean? | The service has recorded a request for review. Approval and execution are separate actions. |
| What does the caller supply? | A record ID, the revision the user reviewed, and an idempotency key retained across retries. Describe required fields and what an omitted value means. |
| What does the server decide? | Ownership, permitted action, current revision, and whether the authenticated user has approved the required scope. A caller-supplied confirmation flag alone grants no authority. |
| What can the agent report? | Return a stable request ID, recorded revision, status, and a review link when available. If delivery is queued, return that state explicitly. |
| What can the agent do after failure? | Return a structured reason and recovery action. A stale revision requires a fresh read and renewed approval. A pending operation can be checked by ID. |

Give read tools explicit filters, bounded pages, and a continuation cursor when more results exist. Return only the fields the task needs. Keep the contract stable across runtimes and test it through the published tool interface.

## Make retries safe across system boundaries

1. Bind the idempotency key to the tenant, operation, and request contents. Persist it with the business change under a uniqueness constraint. An identical replay returns the recorded receipt. Reuse with different inputs returns a conflict.
2. If a second system must act, save the pending delivery in the same transaction as the local change. A worker can resume it after a restart. Pass a stable operation ID downstream where the receiver supports deduplication.
3. If the receiver times out after it may have accepted the action, look up the original operation before retrying. Where the receiver offers neither lookup nor deduplication, hold the request for reconciliation.
4. Test two simultaneous calls, a stale revision, an out-of-order event, and a crash after downstream acceptance. Assert the number of durable changes and external effects as well as the returned status.

## Govern the use of data and tools

A user may be allowed to read an internal figure for reporting while needing separate approval to send it outside the organization. Enforce policy at the service boundary using the authenticated identity, tenant, action, data, and destination. Apply the same decision when a different agent runtime calls the tool.

Version skills and their tool permissions together. Name who can approve a change in purpose, data access, destination, or spending authority. Give reviewers a preview of the proposed effect, and bind approval to that revision.

Trace every agent call to a business system, including reads, denials, retries, and downstream failures. Record a correlation ID, actor, tool and policy versions, decision, and outcome. Keep credentials and sensitive payloads out of logs. Track cost per completed workflow so repeated attempts remain visible.

## A release test worth keeping

With two fictional tenants and a fake review service, submit one approved request. Have the service accept it and drop the response, then restart the worker and replay the request. Verify that the first tenant can retrieve the original receipt, the second tenant cannot read it, exactly one review item exists, and the audit trail explains the interrupted delivery. Run this through the same MCP entry point an agent will use.
