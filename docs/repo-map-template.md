# Cross-repository map template

Copy the next three sections into your workspace. Scope the map to repositories its readers may access. Use repo-relative paths and run each validation command from the named repo root.

## Inventory

| Repo | Purpose and owner | Canonical entry point | Contract owned | Revision checked | Validation command |
| --- | --- | --- | --- | --- | --- |
| <repo> | <purpose, team> | <path> | <schema, tool, or interface> | <commit> | <command> |

## Dependencies

Record one row per consumer. Read left to right to trace the impact of a producer change. Search the source for additional consumers when an entry is stale.

| Producer and contract | Consumer and entry point | Evidence in consumer | Status |
| --- | --- | --- | --- |
| <repo, symbol or path> | <repo, adapter or caller> | <path and import, tool call, or registration> | <verified at commit, or inferred> |

## Change trace

- **Change and compatibility** — Which field or behavior changes? What must an older caller still accept?
- **Affected path** — Follow every verified dependency from the contract owner. Inspect inferred links before editing.
- **Proof** — For each affected repo, record the test path, command, expected outcome, and actual result.
- **Rollout and refresh** — Record release order, version pins, and the map entries to refresh after merge.

## Worked example — a fictional tool library

The desk app currently shows whether a drill is available. Staff want it to show a due date when one is known. The proposed addition to the lookup response is an optional date string named `dueOn`. Absence means the due date is unknown. All repo names, paths, and commands below are illustrative.

| Producer | Consumer | Evidence to inspect |
| --- | --- | --- |
| `catalog-contracts/schemas/item.json` | `catalog-mcp/src/tools/get-item.ts` | The wrapper imports the item schema and explicitly selects the fields returned by `get_item`. |
| `catalog-mcp` tool `get_item` | `desk-app/src/catalog/item-client.ts` | The client calls `get_item`, decodes its result, and passes it to `src/catalog/item-card.tsx`. |

| Step | What the coding agent changes | Test and expected result |
| --- | --- | --- |
| 1. Schema | Add `dueOn` as a date-formatted string outside the required field list. Publish the compatible schema version. | In `catalog-contracts`, run `npm test -- tests/item-schema.test.ts`. Both the original fixture and one with a due date validate. |
| 2. MCP wrapper | Update the schema dependency, tool output schema, and field selection. Omit the field when the source has no date. | In `catalog-mcp`, run `npm test -- tests/get-item.contract.test.ts`. Invoke the registered tool with both fixtures. Assert that the dated response retains the exact date and the undated response omits the key. |
| 3. Consuming app | Teach the client decoder to retain the optional field. Render the due date only when present. | In `desk-app`, run `npm test -- tests/item-card.integration.test.ts`. Feed both wrapper responses through the client and card. The dated item shows its date and the older payload still renders. |

Before releasing the wrapper, replay its new response against the currently deployed app decoder. If that decoder rejects unknown fields, deploy the tolerant app first. Then release the wrapper and repeat the lookup through the app. Record the three deployed revisions and test results in the map.
