---
name: n8n-mcp-builder
description: Build, test, and deploy n8n workflows via the n8n cloud instance MCP server (tools like create_workflow_from_code, validate_workflow, execute_workflow). Trigger when the user wants to design or deploy an n8n workflow, references the n8n MCP, or invokes any tool whose name matches search_nodes / get_node_types / validate_workflow / create_workflow_from_code / execute_workflow / get_execution / publish_workflow. Skip for the community n8n-mcp server (different tool names like n8n_create_workflow / n8n_update_partial_workflow).
---

# n8n MCP Builder

Operating manual for building n8n workflows through the **instance MCP server** exposed by n8n cloud (the one that ships `create_workflow_from_code` / `validate_workflow` / `execute_workflow`). Independent of any GitHub plugin.

If a tool call you're using is named like `mcp__<...>__create_workflow_from_code` or `mcp__<...>__validate_workflow`, this is the right skill. If it's named like `n8n_create_workflow` or `n8n_update_partial_workflow`, that's the **community** n8n-mcp server — different tool surface, this skill does not apply.

## Critical rules (read every time)

1. **`validate_workflow` ≠ "works."** It only proves the code parses. Don't say "it works" until `execute_workflow` has succeeded with real credentials and `get_execution` shows clean output. See [references/credentials.md](references/credentials.md).

2. **A non-2xx from `create_workflow_from_code` is ambiguous, not failed.** The gateway sometimes returns 500 while the workflow IS persisted. Always `search_workflows` by name *before* retrying. See [references/failure-recovery.md](references/failure-recovery.md).

3. **Credentials must be attached in the n8n UI.** The MCP cannot create credentials, attach OAuth, or paste API keys. `newCredential('Name')` creates an empty placeholder — the user has to fill it in via the UI before any execution will work. See [references/credentials.md](references/credentials.md).

4. **Always `get_sdk_reference` first** in a fresh context before writing SDK code. The SDK has rules the model will guess wrong (expression syntax, allowlists, item-count semantics).

5. **Always `get_node_types` with discriminators** before configuring a node. Parameter names are exact and version-sensitive; guessing leads to silent validation failures.

## The build loop (canonical, in order)

```
1.  get_sdk_reference({ section: "all" })
2.  search_nodes({ queries: [...] })                  // find node IDs
3.  get_node_types({ nodeIds: [{ nodeId, resource, operation, mode }, ...] })
4.  write SDK code (TypeScript with @n8n/workflow-sdk imports)
5.  validate_workflow({ code })                       // fix and re-validate until valid: true
6.  search_workflows({ query: <intended name> })      // avoid duplicates / detect prior runs
7.  create_workflow_from_code({ code, name, description, projectId, folderId })
       └─ on non-2xx: search_workflows by name BEFORE retrying (rule 2)
8.  inspect autoAssignedCredentials in the response
9.  list missing credentials to the user (node name + credential type + where in UI)
10. user attaches credentials manually in the n8n UI
11. execute_workflow({ workflowId, executionMode: "manual" })   // REAL credential validation
12. get_execution({ workflowId, executionId, includeData: true })
       └─ inspect output, surface any node-level errors
13. publish_workflow({ workflowId })                  // only after 11 + 12 pass
```

For pin-data testing without burning external API quota, swap step 11 for `prepare_test_pin_data` → `test_workflow`. Note: pin-data testing **bypasses credential-using nodes** — it does not validate credentials. You still need at least one real `execute_workflow` run before publishing.

## Vocabulary discipline

These words are not synonyms. Pick the one that's actually true.

| Word | True when |
|---|---|
| **valid** | `validate_workflow` returned `valid: true` |
| **created** | `create_workflow_from_code` returned a workflowId, or `search_workflows` confirms the row exists |
| **runnable** | All `newCredential(...)` placeholders have been filled in via the UI |
| **tested** | `execute_workflow` succeeded AND `get_execution` shows expected output |
| **published** | `publish_workflow` returned `success: true` |

If you haven't run `execute_workflow` and read `get_execution`, you have not tested it. Do not say "tested."

## When to consult each reference

| Situation | Read |
|---|---|
| Writing SDK code, expressions, item-count fixes, Code-node JS | [references/sdk-syntax.md](references/sdk-syntax.md) |
| Looking up a tool's parameters or output shape | [references/tools-reference.md](references/tools-reference.md) |
| Picking a workflow shape (daily digest, webhook, AI agent, batch, etc.) | [references/patterns.md](references/patterns.md) |
| Anything credential-related | [references/credentials.md](references/credentials.md) |
| Got a 500, an ambiguous response, or a validation error you don't recognize | [references/failure-recovery.md](references/failure-recovery.md) |

## Project-shape conventions

- **Naming:** Use a workflow name the user can search for. If they don't specify, propose one and confirm before creating.
- **Project placement:** If the user has multiple n8n projects, call `search_projects` and confirm before creating. Default to the personal project only if they say so.
- **Folders:** `folderId` requires `projectId`. Use `search_folders({ projectId, query })` if the user mentions a folder by name.
- **Sticky notes (`sticky(...)`)**: Useful for documenting workflows but optional. Skip them on first creation; add later if the workflow gets complex.

## Tripwires (things you must not do)

- ❌ Retry `create_workflow_from_code` on 500 without first checking `search_workflows`.
- ❌ Run `publish_workflow` before `execute_workflow` has succeeded.
- ❌ Tell the user "the workflow is ready" when credentials are unattached.
- ❌ Use backtick template literals inside `expr(...)` — only single or double quotes.
- ❌ Use `Array.prototype.join` (or other disallowed methods) at the SDK level — that's a security allowlist violation. Inside Code-node `jsCode` strings is fine.
- ❌ Webhook payload references using `$json.x` — use `$json.body.x`. The body lives one level deep.
- ❌ Forget `executeOnce: true` on nodes that should run once when their predecessor returns N items.
- ❌ Forget `alwaysOutputData: true` on query/lookup nodes whose downstream depends on them running even when 0 items match.

## Quick fixes for common errors

| validate_workflow error | Fix |
|---|---|
| `Method 'X' is not an allowed SDK method` | You used a disallowed method at the SDK level. Inline the value or move the logic into a Code-node `jsCode` string. |
| `Unknown node type` | Wrong `type` string. Re-run `search_nodes` and copy the exact ID. |
| `Invalid parameter X` | Re-run `get_node_types` with the right discriminators. The schema changes per resource/operation/mode. |
| `Expression must be inside {{ }}` | You used `$json` or `$now` or `$()` outside `{{ }}`. Move it inside. |
| `Credentials missing` | You forgot `credentials: { kind: newCredential('Name') }` on a node that requires auth. |

## After every workflow

- Confirm with the user that scheduled triggers are at the right time/timezone (n8n cloud uses UTC unless the trigger node specifies otherwise).
- Document any non-obvious decisions in a `sticky(...)` note on the canvas.
- If you maintain a project log, append the workflow ID, name, and any incidents.
