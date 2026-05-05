# n8n MCP Builder

A drop-in operating manual for building n8n workflows through the **instance MCP server** that ships with n8n cloud (the one exposing `create_workflow_from_code`, `validate_workflow`, `execute_workflow`, etc.).

Self-contained. No dependency on the `czlonkowski/n8n-skills` GitHub plugin or the community `n8n-mcp` package — those target a different MCP surface with different tool names.

## What's in here

| File | Purpose |
|---|---|
| [SKILL.md](SKILL.md) | Entry point — triggers, the canonical build loop, critical rules, vocabulary discipline |
| [references/sdk-syntax.md](references/sdk-syntax.md) | Expression syntax, allowlists, item-count rules, Code-node gotchas |
| [references/tools-reference.md](references/tools-reference.md) | Tool-by-tool spec for the instance MCP |
| [references/patterns.md](references/patterns.md) | Canonical workflow shapes (digest, webhook, AI agent, batch, data table CRUD) |
| [references/credentials.md](references/credentials.md) | Credential placeholders, attachment flow, validation gate |
| [references/failure-recovery.md](references/failure-recovery.md) | 500 retries, validation errors, incident log |

## How to drop it in

### Option 1 — Project docs only (no auto-triggering)
Leave the directory in your project. Reference it from your agent's prompt or open files when you start n8n work:

```
@n8n-mcp-builder/SKILL.md
```

The model will follow the rules in `SKILL.md` and consult the references as needed.

### Option 2 — Install as a Claude Code skill (auto-triggers)
Move the directory to your skills folder:

```bash
mv n8n-mcp-builder ~/.claude/skills/
```

The frontmatter on `SKILL.md` makes it auto-trigger when the user mentions n8n MCP work or invokes one of the relevant tool names.

### Option 3 — Bundle as a plugin
Wrap the directory in a plugin manifest if you want to distribute it. The skill format is plugin-compatible.

## What problem does this solve

The instance n8n MCP is more capable than the community version (it has a real workflow builder + execution surface), but it has its own footguns:

- `validate_workflow` only checks parsing, not runtime — easy to claim "valid" when nothing runs.
- `create_workflow_from_code` can return HTTP 500 while still persisting the workflow — naive retry produces duplicate workflows.
- The MCP cannot attach credentials — workflows always need a manual UI step before they can actually run.
- The SDK has a security allowlist that blocks common JS methods like `.join` at the SDK level (but allows them inside Code-node `jsCode` strings).
- Webhook payloads live under `$json.body`, not `$json` directly — silent miswiring.

This skill encodes the lessons so a fresh agent doesn't relearn them by breaking your workspace.

## Maintenance

When something new goes wrong, append it to the incident log at the bottom of [references/failure-recovery.md](references/failure-recovery.md). The log is the early-warning system — the entries are tripwires for the next agent.
