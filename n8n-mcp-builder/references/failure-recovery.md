# Failure Recovery

How to interpret and respond to errors from the instance MCP. Every section here is tied to a real failure mode — not theoretical.

## The 500-with-no-body bug (mandatory rule)

`create_workflow_from_code` and `update_workflow` can return HTTP **500 with no error body** while the workflow IS persisted server-side. The MCP gateway times out before the n8n backend finishes the write, but the write completes anyway.

**Treat any non-2xx from these tools as ambiguous, never as failed.**

### Recovery procedure

```
1. Note the workflow name you tried to create.
2. Wait briefly (the write may still be in flight).
3. Call search_workflows({ query: <name> }).
4. If a workflow with that name AND a recent createdAt exists → it succeeded.
   - Use that workflowId.
   - Tell the user: "the gateway returned an error but the workflow was actually created — using ID X."
5. If nothing matches → retry the create ONCE.
6. If the retry also fails → STOP. Report to the user with the exact error and the search result. Don't keep trying.
```

**Why this exists:** On 2026-05-04, naive retry on 500 produced 4 duplicate "AI Daily Briefing" workflows. The fix is the search-before-retry pattern.

### What "non-2xx" includes

- HTTP 500 with no body (most common)
- HTTP 504 gateway timeout
- HTTP 502 bad gateway
- Tool-call errors that say `Tool call failed: <status>` with no detail

Treat all of them the same way: list before retrying.

## `validate_workflow` errors

`validate_workflow` returns either `{ valid: true, ... }` or `{ valid: false, errors: [...] }`. The errors are usually clear; here are the recurring ones.

### `Security violation: 'Method 'X' is not an allowed SDK method' is not allowed`

You used a JS method that's blocked by the SDK security allowlist (e.g. `Array.prototype.join`, certain higher-order chains).

**Fix options:**
1. Inline the value as a single string literal.
2. Use `+` concatenation across lines instead of `.join('\n')`.
3. Move the operation into a Code node's `jsCode` string — that runtime is unrestricted.

```typescript
// WRONG at SDK level
jsCode: ['line 1', 'line 2'].join('\n')

// CORRECT
jsCode: "line 1\nline 2"

// CORRECT (multiline literal)
jsCode: 'line 1\n' +
        'line 2'
```

### `Failed to parse generated workflow code`

A syntax error in the SDK code itself. Usually:
- Unescaped apostrophe in a single-quoted string (`'today's news'`) — switch to double quotes.
- Unclosed template literal or expression.
- Wrong import (importing something that doesn't exist in `@n8n/workflow-sdk`).

### `Unknown node type: ...`

The `type` string is wrong. Re-run `search_nodes` and copy the exact ID from the result.

### `Invalid parameter <X> for ...`

The parameter doesn't exist on this node version / discriminator combo. Re-run `get_node_types` with the right `resource` / `operation` / `mode` values. Parameter names change across versions.

### `Expression must be inside {{ }}`

You used `$json`, `$now`, `$('NodeName')` outside `{{ }}` (probably as plain JavaScript variables). Move them inside an `expr('{{ ... }}')`.

```typescript
// WRONG
content: expr('Total: ' + $json.count)

// CORRECT
content: expr('Total: {{ $json.count }}')
```

### `Credentials missing` / `node requires credentials`

You declared a node that needs auth but didn't include `credentials: { kind: newCredential('Name') }`. Add it.

## `execute_workflow` errors

When `execute_workflow` succeeds at the API level but the run itself fails (`status: 'error'`), use `get_execution({ ..., includeData: true })` and inspect `data.resultData.runData[<nodeName>][0].error`.

### Authorization / 401 / "Invalid API key"
Credential is wrong or missing. User needs to re-paste / re-OAuth in the n8n UI on the credential settings.

### "Insufficient scope" / 403
OAuth credential exists but was granted with too-narrow scopes. User needs to disconnect and reconnect, picking the right scopes.

### "Model not found" / "model_not_found"
Wrong model name OR the user's account doesn't have access to that model. Check spelling first; if correct, the user needs to fix it on their OpenAI/Anthropic billing dashboard.

### Webhook payload errors
Common cause: referencing `$json.fieldName` when the data is at `$json.body.fieldName`. Webhooks always nest the body one level deep.

### Timeout
`execute_workflow` has a 5-minute soft timeout for `test_workflow`. For real long-running workflows, use `executionMode: 'production'` and rely on async polling via `getWorkflowInstance`.

### "Node X has 0 items"
A query/lookup node returned no matches and the chain broke silently. Set `alwaysOutputData: true` on that node.

## `test_workflow` errors

### "Pin data invalid"
Items must be wrapped: `[{ json: { ... } }, ...]`, not flat objects. Re-shape the pinData and retry.

### "Schema not found for node X"
That node didn't have a generated schema and ended up in `nodesWithoutSchema`. Default it to `[{ json: {} }]` in pinData.

### Pin-data run "succeeded" but didn't validate the actual integration
Pin-data runs **bypass credential-using nodes**. They prove logic-node correctness, not API integration. To validate credentials, use `execute_workflow` instead.

## `publish_workflow` errors

### "Workflow has no triggers"
You forgot to include a trigger node, or the trigger isn't a real trigger. Webhook, Schedule, Chat, Form, and Manual all qualify.

### "Validation failed at publish"
Sometimes a workflow that passed `validate_workflow` fails at publish because publish runs additional checks (e.g. credential presence on activated triggers). Inspect the error and fix the specific node.

## When to give up vs. retry

| Symptom | Action |
|---|---|
| 500 from create/update, first time | List → retry once if no match |
| 500 from create/update, after retry | Stop, report to user |
| `validate_workflow` `valid: false` | Fix the specific error and re-validate |
| `execute_workflow` `status: 'error'` with credential message | Tell user to fix credential, do not retry blindly |
| `execute_workflow` `status: 'error'` without clear cause | Set `includeData: true` and read the actual error |
| Same error 3+ times after fixes | Stop. Something deeper is wrong. Surface to the user, don't keep iterating |

## Diagnostic recipe

When something fails and you don't know why:

```
1. search_workflows({ query: <name> })           // is it actually there?
2. get_workflow_details({ workflowId })          // is the structure what you think?
3. get_execution({ workflowId, executionId, includeData: true })   // what really happened?
4. Read the FIRST error in the chain — downstream errors are usually consequences, not causes.
```

## Incident log

Append every new failure mode here. Each entry is a tripwire for the next agent.

### 2026-05-04 — Duplicate workflows from naive 500 retry
- Got `Tool call failed: 500` (no body) from `create_workflow_from_code` twice in a row.
- Retried each time, ended up with 4 copies of "AI Daily Briefing" in the user's project.
- The 500s were gateway-side; the n8n backend persisted all 4 writes.
- **Fix codified:** the "list before retry" rule above. Every non-2xx from create/update must trigger `search_workflows` BEFORE retry.

### 2026-05-04 — "Valid" claimed without execution
- Said `validate_workflow` passing meant the workflow worked.
- It does NOT — only that the code parsed.
- User pushback: credential validation requires `execute_workflow` against real credentials.
- **Fix codified:** the credential validation gate in [credentials.md](credentials.md). Don't say "ready" until `execute_workflow` succeeds and `get_execution` shows expected output.

### 2026-05-04 — `.join` blocked at SDK level
- Wrote `jsCode: [...lines].join('\n')` to assemble Code-node code at the SDK layer.
- `validate_workflow` rejected with `Security violation: 'Method 'join' is not an allowed SDK method'`.
- The block applies to the **SDK level**, not Code-node `jsCode` strings at runtime.
- **Fix:** Wrote `jsCode` as a single quoted string with `\n` escapes. Inside the Code node at runtime, `.join`, `.map`, template literals all work.

<!-- Add new entries above this line -->
