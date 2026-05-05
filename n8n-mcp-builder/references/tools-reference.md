# Instance MCP Tools Reference

Authoritative spec for the n8n cloud instance MCP server. Use this when a tool's parameters or output shape is unclear.

The MCP namespace prefix on these tools is implementation-specific (often a UUID like `mcp__<uuid>__*` or a name like `mcp__n8n-mcp__*`). The bare name (e.g. `validate_workflow`) is what matters.

## Discovery

### `get_sdk_reference`
Loads SDK syntax rules, expressions, patterns, design guidance into context. Call FIRST in any fresh conversation before writing SDK code.

| Param | Type | Required | Default | Values |
|---|---|---|---|---|
| `section` | string | No | `"all"` | `patterns` / `expressions` / `functions` / `rules` / `import` / `guidelines` / `design` / `all` |

### `search_nodes`
Find node IDs and discriminators (resource/operation/mode).

| Param | Type | Required |
|---|---|---|
| `queries` | string[] | Yes (min 1) |

Queries can be service names (`gmail`, `openai`), trigger types (`webhook`, `schedule trigger`), or utility names (`set`, `if`, `merge`, `code`, `html`).

### `get_node_types`
TypeScript definitions for exact parameter shapes. **Always call before writing a non-trivial node** — parameters are version- and discriminator-sensitive.

| Param | Type | Required |
|---|---|---|
| `nodeIds` | array | Yes (min 1) |

Each `nodeIds` element is a string (`"n8n-nodes-base.set"`) or object:

```typescript
{ nodeId: 'n8n-nodes-base.gmail', resource: 'message', operation: 'send' }
{ nodeId: 'n8n-nodes-base.code', mode: 'runOnceForAllItems' }
{ nodeId: 'n8n-nodes-base.scheduleTrigger', version: '1.3' }
```

### `get_suggested_nodes`
Curated node recommendations by category.

| Param | Type | Required |
|---|---|---|
| `categories` | string[] | Yes (min 1) |

Categories: `chatbot`, `notification`, `scheduling`, `data_transformation`, `data_persistence`, `data_extraction`, `document_processing`, `form_input`, `content_generation`, `triage`, `find_research`.

### `search_projects`
| Param | Type | Required | Notes |
|---|---|---|---|
| `query` | string | No | Partial match on name |
| `type` | enum | No | `personal` / `team` |
| `limit` | int | No | Max 100 |

Output: `data[]{id, name, type}`.

### `search_folders`
| Param | Type | Required |
|---|---|---|
| `projectId` | string | Yes |
| `query` | string | No |
| `limit` | int | No (max 100) |

### `search_workflows`
List workflows the user has access to.

| Param | Type | Required |
|---|---|---|
| `query` | string | No |
| `projectId` | string | No |
| `limit` | int | No (max 200) |

Output: `data[]{id, name, description, active, createdAt, updatedAt, triggerCount, scopes, canExecute, availableInMCP}`. Always use this **before retrying** any failed `create_workflow_from_code` call.

### `get_workflow_details`
Full workflow including nodes, connections, trigger info.

| Param | Type | Required |
|---|---|---|
| `workflowId` | string | Yes |

Credentials are stripped from the response.

## Builder

### `validate_workflow`
Parses SDK code into a workflow. Returns shape-check errors — does NOT execute.

| Param | Type | Required |
|---|---|---|
| `code` | string | Yes |

Output:
```typescript
{ valid, nodeCount, warnings: [{code, message, nodeName, parameterPath}], errors: [...] }
```

**Always call before `create_workflow_from_code`.** Iterate validate → fix → validate until `valid: true`.

### `create_workflow_from_code`
Saves a validated workflow as a draft.

| Param | Type | Required | Notes |
|---|---|---|---|
| `code` | string | Yes | Pass code that already validated |
| `name` | string | No | Max 128 |
| `description` | string | No | Max 255 |
| `projectId` | string | No | Defaults to personal project |
| `folderId` | string | No | Requires `projectId` |

Output:
```typescript
{ workflowId, name, nodeCount, url, autoAssignedCredentials: [{nodeName, credentialName}], note }
```

**Auto-assignment caveat:** Existing credentials get matched by node type. **HTTP Request nodes are skipped** — always require manual UI attachment.

**Failure handling:** If this returns non-2xx (especially 500 with no body), the workflow may have been created anyway. ALWAYS run `search_workflows({ query: <name> })` before retrying. See [failure-recovery.md](failure-recovery.md).

### `update_workflow`
Replaces an existing workflow's code.

| Param | Type | Required |
|---|---|---|
| `workflowId` | string | Yes |
| `code` | string | Yes |
| `name` | string | No |
| `description` | string | No |

Output: same shape as `create_workflow_from_code`. Preserves user-attached credentials by matching nodes by name + type. **Same 500-retry caveat applies** — list before retrying.

### `archive_workflow`
Soft delete. Idempotent.

| Param | Type | Required |
|---|---|---|
| `workflowId` | string | Yes |

Output: `{ archived, workflowId, name }`.

## Execution

### `prepare_test_pin_data`
Generate JSON Schemas for nodes that need pin data (triggers, credential-using nodes, HTTP Request).

| Param | Type | Required |
|---|---|---|
| `workflowId` | string | Yes |

Output:
```typescript
{
  nodeSchemasToGenerate: Record<string, JsonSchema>,
  nodesWithoutSchema: string[],
  nodesSkipped: string[],
  coverage: { withSchemaFromExecution, withSchemaFromDefinition, withoutSchema, skipped, total }
}
```

For nodes in `nodesWithoutSchema`, default the pin data to `[{"json": {}}]`.

### `test_workflow`
Pin-data test run. Triggers, credential-using nodes, and HTTP Request nodes are pinned (use simulated data). Logic nodes (Set, If, Code, etc.) execute normally.

| Param | Type | Required |
|---|---|---|
| `workflowId` | string | Yes |
| `pinData` | `Record<string, Array<{json: object}>>` | Yes |
| `triggerNodeName` | string | No |

**Pin-data shape gotcha:** items must be `{ "json": { ... } }`, not flat objects.

Output: `{ executionId, status, error }`. Synchronous, 5-min hard timeout.

**This does NOT validate credentials** — credential-using nodes are pinned. To validate credentials, use `execute_workflow`.

### `execute_workflow`
Real execution. Hits real APIs, uses real credentials. The only call that proves the workflow actually works.

| Param | Type | Required | Default |
|---|---|---|---|
| `workflowId` | string | Yes | |
| `executionMode` | `manual` / `production` | No | `production` |
| `inputs` | object | No | discriminated by `type` |

`inputs` variants:

| `type` | Fields |
|---|---|
| `chat` | `chatInput: string` |
| `form` | `formData: Record<string, unknown>` |
| `webhook` | `webhookData: { method?, query?, body?, headers? }` |

Supported triggers: Webhook, Chat, Form, Manual, Schedule. **Multi-step forms and human-in-the-loop are NOT supported via MCP.**

Output: `{ executionId, status, error }` where status ∈ `success` / `error` / `running` / `waiting` / `canceled` / `crashed` / `new` / `unknown`.

### `get_execution`
Inspect a previous run. Use after `execute_workflow` to see actual node outputs and error messages.

| Param | Type | Required |
|---|---|---|
| `workflowId` | string | Yes |
| `executionId` | string | Yes |
| `includeData` | bool | No (default false) |
| `nodeNames` | string[] | No (limit data to these nodes) |
| `truncateData` | int | No (cap items per node) |

Output:
```typescript
{
  execution: { id, workflowId, mode, status, startedAt, stoppedAt, retryOf, retrySuccessId, waitTill },
  data?: ...,    // only if includeData: true
  error?: ...
}
```

If a run failed, `data.resultData.runData[<nodeName>][0].error` typically contains the credential or API error. Always set `includeData: true` when diagnosing failures.

### `cancelWorkflowInstance` / `getWorkflowInstance` / `getWorkflowInstancesList`
For polling long-running async workflows. Most users won't need these directly.

## Lifecycle

### `publish_workflow`
Activate the current draft.

| Param | Type | Required |
|---|---|---|
| `workflowId` | string | Yes |
| `versionId` | string | No |

Output: `{ success, workflowId, activeVersionId, error }`.

### `unpublish_workflow`
Deactivate.

| Param | Type | Required |
|---|---|---|
| `workflowId` | string | Yes |

## Data tables (if your n8n version supports them)

### `search_data_tables`
| Param | Type | Required |
|---|---|---|
| `query` | string | No |
| `projectId` | string | No |
| `limit` | int | No (max 100) |

### `create_data_table`
| Param | Type | Required |
|---|---|---|
| `projectId` | string | Yes |
| `name` | string | Yes (1–128) |
| `columns` | array | Yes (min 1) |

`columns[]` shape: `{ name, type }` where `type ∈ string / number / boolean / date`. Names must match `^[a-zA-Z][a-zA-Z0-9_]*$`, max 63 chars.

### `add_data_table_column` / `delete_data_table_column` / `rename_data_table_column`
| Param | Type | Required |
|---|---|---|
| `dataTableId` | string | Yes |
| `projectId` | string | Yes |
| `columnId` (or `name` for add) | string | Yes |

**Column type is immutable** through MCP after creation. Deletes are permanent.

### `add_data_table_rows`
| Param | Type | Required |
|---|---|---|
| `dataTableId` | string | Yes |
| `projectId` | string | Yes |
| `rows` | array | Yes (min 1, max 1000) |

Row values must be string / number / boolean / null. Keys must match existing column names.

Output: `{ success, insertedCount }`.

## What's NOT supported

These appear in the community `n8n-mcp` package but **NOT** on the cloud instance MCP. Don't try to call them.

| Community tool | Status on instance MCP |
|---|---|
| `n8n_create_workflow` (raw nodes/connections) | Use `create_workflow_from_code` instead |
| `n8n_update_partial_workflow` (diff ops) | Use `update_workflow` (full code replace) |
| `n8n_autofix_workflow` | Not supported — fix manually |
| `n8n_deploy_template` | Not supported |
| `n8n_manage_credentials` | Not supported — credentials are UI-only |
| `n8n_audit_instance` | Not supported |
| `validate_node` (single-node) | Validate at the workflow level instead |
