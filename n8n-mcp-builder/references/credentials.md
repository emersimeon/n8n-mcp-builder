# Credentials

Credentials are the single most common cause of "the workflow looks valid but doesn't work." This file is the discipline that prevents that.

## What `newCredential(...)` actually does

```typescript
config: {
  credentials: { openAiApi: newCredential('OpenAI') }
}
```

`newCredential('OpenAI')` does **not** create a credential, attach an API key, or run an OAuth flow. It creates an **empty placeholder by name** on the node. The user must:

1. Open the workflow in the n8n UI.
2. Click the node.
3. Either pick an existing credential of the right type, or create a new one (paste API key, complete OAuth, etc.).

The MCP has no API to do any of this. Credentials are UI-only.

## The `autoAssignedCredentials` field

When `create_workflow_from_code` returns, look at `autoAssignedCredentials`:

```typescript
{
  workflowId: '...',
  autoAssignedCredentials: [
    { nodeName: 'Send Daily Email', credentialName: 'Gmail account' }
  ]
}
```

n8n auto-matches **existing** credentials of the right type to nodes that need them. Anything in your `newCredential(...)` calls that does NOT appear in `autoAssignedCredentials` is unattached and needs manual UI work.

**Always read this field after creation.** Don't skip it.

## Credentials that NEVER auto-assign

- **HTTP Request nodes.** Even if you `newCredential('My API')`, n8n does not auto-attach. The user must manually pick the credential in the UI.
- **Brand-new credential types** the user has never set up before. n8n can't auto-match against credentials that don't exist.

## The credential validation gate

You do not get to say "the workflow is ready" until this entire flow has happened:

```
1. create_workflow_from_code returns successfully
2. Read autoAssignedCredentials
3. Compute the gap: every newCredential(...) you wrote, minus auto-assigned
4. Tell the user explicitly which credentials need attaching:
     - which node (by name)
     - which credential type
     - one-line how-to (e.g. "paste your OpenAI API key", "click Connect to start OAuth")
5. Wait for user confirmation that credentials are attached
6. Run execute_workflow({ workflowId, executionMode: 'manual' })
7. Run get_execution({ workflowId, executionId, includeData: true })
8. If status === 'success' AND output is what you expect: workflow is ready
9. If status === 'error': read data.resultData.runData[nodeName][0].error
   - "Authorization failed" / 401 → credential is wrong (re-paste, re-OAuth)
   - "Insufficient scope" → OAuth needs to be re-done with broader scopes
   - "Model not found" / "Billing required" → wrong account or wrong model name
   - Surface the exact error to the user; don't summarize
10. After resolving errors, re-run from step 6
```

`test_workflow` (pin-data) does NOT count as credential validation — it bypasses credential-using nodes by design.

## Credential type keys (the `kind` field)

The key in `credentials: { kind: newCredential(...) }` must match the type the node expects. Common ones:

| Service | Credential key |
|---|---|
| OpenAI (any model) | `openAiApi` |
| Gmail | `gmailOAuth2` |
| Google Sheets | `googleSheetsOAuth2Api` |
| Google Calendar | `googleCalendarOAuth2Api` |
| Slack | `slackApi` (or `slackOAuth2Api` for OAuth flow) |
| Notion | `notionApi` |
| Airtable | `airtableTokenApi` (PAT) or `airtableOAuth2Api` |
| HTTP Request — Bearer | `httpHeaderAuth` |
| HTTP Request — Basic | `httpBasicAuth` |
| HTTP Request — Custom | `httpCustomAuth` |
| Anthropic | `anthropicApi` |
| Cohere | `cohereApi` |
| Pinecone | `pineconeApi` |

When in doubt: call `get_node_types` for the node, check the `Credentials` interface in the type definition.

## Common credential failure modes

### OAuth scope mismatches
The user OAuth'd Gmail with "Send" scope only, but the workflow uses `getAll` (read). They get a 403. They must re-OAuth with broader scopes — n8n shows this as "Reconnect" in the credential UI.

### Multiple accounts on the same service
User has Gmail credentials for `personal@` and `work@`. n8n auto-matched `personal@` but the user wanted `work@`. Diagnose: ask which account they want, then they switch it in the UI.

### Wrong region / wrong base URL
Some services (Anthropic claims, Azure OpenAI, regional Slack workspaces) require a base URL. The credential dialog has a field for it; user often misses it. The error usually mentions DNS or 404.

### Model / endpoint not on this account
OpenAI returns "model_not_found" if the account doesn't have access to that model (e.g. requesting `gpt-5` on a free tier). Fix is on the user's billing dashboard, not in n8n.

### Expired tokens
PATs and refresh tokens expire. Re-paste / re-OAuth in the credential UI.

## What to tell the user (template)

After `create_workflow_from_code`, when there are unattached credentials:

> Workflow created (ID: `<workflowId>`). It needs **N credentials** attached in the n8n UI before it can run:
>
> 1. Open the workflow: <url from response>
> 2. **Generate AI Digest** node → OpenAI API key
>    - Click the node, click the credential dropdown, pick or create an OpenAI credential, paste your API key.
> 3. **Send Daily Email** node → Gmail OAuth
>    - Click the node, click the credential dropdown, pick or create a Gmail credential, click "Connect my account" and complete the OAuth popup.
>
> Reply when those are attached and I'll run a test execution to make sure they work.

After the user confirms, run `execute_workflow` + `get_execution` and report the result with the actual output.
