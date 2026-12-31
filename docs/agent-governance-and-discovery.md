# Governing agent access, skills, and spend

Use these recommendations when a personal workflow is ready for other people to rely on. Record the choices for each workflow in the [harness design template](agent-harness-design-template.md). The [bookmarked engineering practices](bookmarked-agent-practices.md) cover the broader harness and development workflow.

## Choose the gateway by the routes it can govern

Draw the path of one real request from the assistant to the model, the MCP tool, and the business system. Mark where each hop authenticates the caller, authorizes the operation, records the decision, and can revoke access. Repeat for background jobs and direct API integrations. A model gateway can record a prompt while having no visibility into the write that follows it.

Snowflake Cortex AI Gateway is one candidate for model routing. Keep the gateway choice independent of the agent runtime. A team can use a governed data platform through MCP while running the agent elsewhere. Compare candidates on coverage of the required paths, identity propagation, revocation, trace correlation, and enforceable spend limits. Give each control an owner.

**Pilot test.** Using a fixture account, run an allowed read and a denied write from each proposed runtime. Revoke the identity and repeat. Follow the same run ID through the model call, tool decision, and destination. Record any uncovered path before approving that runtime for the workflow.

## Discover demand from employee requests

Before choosing what to build, sample approved employee LLM channels over a defined pilot period. Evaluate a data loss prevention (DLP) tool such as Nightfall alongside existing controls. Verify which browser, API, and MCP routes it actually observes using synthetic requests. Label unobserved channels as unknown. A DLP alert feed alone will overrepresent sensitive requests.

Tell participants what is collected and why. Prefer redacted task categories and aggregate counts, restrict raw-event access, and set a deletion date. Separate security incident handling from workflow discovery. Pair aggregated signals with voluntary examples from employees to understand the intended outcome.

For example, repeated requests to summarize a weekly report suggest a read-only pilot. Requests to send that report outside the company introduce a new recipient and approval decision. Track those as two use cases even if the prompts look similar.

## Grant authority to a workflow and review its skills

Give each deployed workflow a scoped identity. Keep administrator credentials out of agent runs. For user-delegated actions, enforce both the user's rights and the workflow's narrower permissions. Record allowed sources, purpose, destination, tools, and operations. Test retrieval indexes and cached results with two fixture identities as well as testing the source API.

| Change | Review before release |
| --- | --- |
| A personal skill becomes shared | The workflow owner checks inputs, intended use, examples, and failure cases. Put the skill, owner, tests, and version in a shared registry. |
| A shared skill changes wording or logic | The owner reviews the diff and representative outputs. Run regression cases and retain the last approved version for rollback. |
| A skill gains a data source, external recipient, write tool, scheduled trigger, or higher budget | The business owner and the relevant data, platform, or budget owner approve the expanded authority. Test denied cases, pause, and revocation. |

A human approving each proposed write still leaves the agent technically able to write. Classify the workflow by what its credentials and tools can do. Bind approval to the specific action and revision, and log the outcome.

## Budget for an accepted result

Before a pilot, give the workflow an owner, a monthly budget, and per-run limits for tokens, tool calls, and retries. Estimate spend from expected volume and input/output tokens at the chosen model's rates. Add retrieval, metered tools, and allocated seat costs where relevant. Attribute usage by workflow and department across providers.

A practical starting point is an alert at 80% of the monthly budget. Document which limits the runtime can enforce, what happens at the ceiling, and who can pause or resume work. Test the ceiling on a fixture run. Revisit it when volume, model, or tool mix changes.

Compare models on the same acceptance cases. Divide total operating cost, including failed attempts, review time, and rework, by the number of accepted results. For example, 80 accepted results from 100 attempts costing $40 plus $20 of review time cost $0.75 each. Choose the least expensive configuration that meets the quality and latency targets.

## Give agents a map across repositories

Keep an access-controlled index with one row per repository. Record its purpose, owner, canonical entry point, contracts it owns, consumers, validation command, and last indexed commit. Publish a human-readable inventory and a machine-readable dependency graph. For each relationship, record its direction, evidence path, and whether it was inferred or verified. Shared package names alone are weak evidence.

For a tool response change, an agent should be able to start at the schema owner, follow the map to the MCP wrapper and consuming app, then find the contract tests in each repo. Have a fresh agent try that walk before relying on the map. Refresh entries on relevant changes and periodically check for moved or archived repos. Filter the index to the reader's access and keep internal names, endpoints, and credentials out of public examples.

Use the [cross-repository map template and worked example](repo-map-template.md) to document and test that walk.
