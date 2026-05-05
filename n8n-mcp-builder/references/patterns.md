# Workflow Patterns

Canonical shapes for common workflows. Each pattern is full SDK code you can lift and adapt. All patterns assume you've already run `get_sdk_reference` and `get_node_types` for the nodes involved.

## Pattern: Daily digest email

Schedule trigger → AI generation with web search → HTML render → Gmail send.

```typescript
import { workflow, node, trigger, newCredential } from '@n8n/workflow-sdk';

const dailyAt7 = trigger({
  type: 'n8n-nodes-base.scheduleTrigger',
  version: 1.3,
  config: {
    name: 'Daily 7am',
    parameters: { rule: { interval: [{ field: 'days', daysInterval: 1, triggerAtHour: 7, triggerAtMinute: 0 }] } },
    position: [240, 300]
  },
  output: [{ timestamp: '2026-05-04T07:00:00Z' }]
});

const generate = node({
  type: '@n8n/n8n-nodes-langchain.openAi',
  version: 2.3,
  config: {
    name: 'Generate Digest',
    parameters: {
      resource: 'text',
      operation: 'response',
      modelId: { __rl: true, mode: 'list', value: 'gpt-4.1' },
      responses: { values: [
        { type: 'text', role: 'system', content: 'You are an analyst. Use web_search. Return strict JSON.' },
        { type: 'text', role: 'user', content: "Today's briefing." }
      ] },
      simplify: true,
      builtInTools: { webSearch: { searchContextSize: 'high' } },
      options: {
        textFormat: { textOptions: [{ type: 'json_schema', name: 'digest', strict: true, schema: { /* ... */ } }] }
      }
    },
    credentials: { openAiApi: newCredential('OpenAI') },
    position: [540, 300]
  },
  output: [{ subject: 's', items: [] }]
});

const render = node({
  type: 'n8n-nodes-base.code',
  version: 2,
  config: {
    name: 'Render HTML',
    parameters: {
      mode: 'runOnceForAllItems',
      language: 'javaScript',
      jsCode: "const d = $input.first().json;\nconst html = `<h1>${d.subject}</h1>` + d.items.map(i => `<li>${i}</li>`).join('');\nreturn [{ json: { subject: d.subject, html } }];"
    },
    position: [840, 300]
  },
  output: [{ subject: 's', html: '<h1>...</h1>' }]
});

const sendIt = node({
  type: 'n8n-nodes-base.gmail',
  version: 2.2,
  config: {
    name: 'Send Email',
    parameters: {
      resource: 'message',
      operation: 'send',
      sendTo: 'me@example.com',
      subject: '={{ $json.subject }}',
      emailType: 'html',
      message: '={{ $json.html }}',
      options: { appendAttribution: false }
    },
    credentials: { gmailOAuth2: newCredential('Gmail') },
    position: [1140, 300]
  },
  output: [{ id: '1' }]
});

export default workflow('daily-digest', 'Daily Digest')
  .add(dailyAt7).to(generate).to(render).to(sendIt);
```

**Notes:**
- The OpenAI Responses API supports a built-in `webSearch` tool. No external search node needed.
- Use a JSON schema (`textFormat.textOptions[0].schema`) so the model's output is structured. With `simplify: true` you get the parsed object directly.
- HTML composition with `.map().join()` happens inside `jsCode` (Code node runtime, allowed) — not at SDK level.

## Pattern: Webhook handler

Webhook trigger → conditional routing → response.

```typescript
import { workflow, node, trigger, ifElse, newCredential } from '@n8n/workflow-sdk';

const hook = trigger({
  type: 'n8n-nodes-base.webhook',
  version: 2.1,
  config: { name: 'Incoming Webhook', parameters: { path: 'my-hook', httpMethod: 'POST' }, position: [240, 300] },
  output: [{ body: { event: 'created', id: '123' } }]
});

const router = ifElse({
  version: 2.2,
  config: {
    name: 'Is Created Event',
    parameters: { conditions: { conditions: [{ leftValue: '={{ $json.body.event }}', rightValue: 'created', operator: { operation: 'equals', type: 'string' } }] } },
    position: [540, 300]
  }
});

const handleCreated = node({ type: 'n8n-nodes-base.set', version: 3.4, config: { name: 'Handle Created', parameters: {/*...*/ }, position: [840, 200] }, output: [{ ok: true }] });
const handleOther   = node({ type: 'n8n-nodes-base.set', version: 3.4, config: { name: 'Handle Other',   parameters: {/*...*/ }, position: [840, 400] }, output: [{ ok: true }] });

export default workflow('webhook-handler', 'Webhook Handler')
  .add(hook)
  .to(router.onTrue(handleCreated).onFalse(handleOther));
```

**Webhook gotcha:** payload is at `$json.body.<field>`, not `$json.<field>`. Wire all expressions accordingly.

## Pattern: AI agent with multiple tools

```typescript
import { workflow, node, trigger, languageModel, tool, newCredential, fromAi } from '@n8n/workflow-sdk';

const llm = languageModel({
  type: '@n8n/n8n-nodes-langchain.lmChatOpenAi',
  version: 1.3,
  config: { name: 'GPT-4', parameters: {}, credentials: { openAiApi: newCredential('OpenAI') }, position: [540, 500] }
});

const calc = tool({
  type: '@n8n/n8n-nodes-langchain.toolCalculator',
  version: 1,
  config: { name: 'Calculator', parameters: {}, position: [700, 500] }
});

const send = tool({
  type: 'n8n-nodes-base.gmailTool',
  version: 1,
  config: {
    name: 'Send Email',
    parameters: {
      sendTo: fromAi('to', 'Recipient email'),
      subject: fromAi('subject', 'Subject line'),
      message: fromAi('body', 'Email body'),
    },
    credentials: { gmailOAuth2: newCredential('Gmail') },
    position: [860, 500]
  }
});

const start = trigger({ type: 'n8n-nodes-base.manualTrigger', version: 1, config: { name: 'Start', position: [240, 300] }, output: [{}] });

const agent = node({
  type: '@n8n/n8n-nodes-langchain.agent',
  version: 3.1,
  config: {
    name: 'Personal Assistant',
    parameters: { promptType: 'define', text: 'Be helpful. Use tools.' },
    subnodes: { model: llm, tools: [calc, send] },
    position: [540, 300]
  },
  output: [{ output: 'done' }]
});

export default workflow('agent', 'Personal Assistant')
  .add(start).to(agent);
```

**Key insight:** `fromAi('paramName', 'description')` lets the LLM fill in tool parameters dynamically. Without `fromAi`, you'd have to hard-code or reference an upstream node.

## Pattern: Batch processor

Process N records, run a sub-step per record, then aggregate.

```typescript
import { workflow, node, trigger, splitInBatches, nextBatch } from '@n8n/workflow-sdk';

const start = trigger({ type: 'n8n-nodes-base.manualTrigger', version: 1, config: { name: 'Start', position: [240, 300] }, output: [{}] });

const fetchAll = node({ type: 'n8n-nodes-base.httpRequest', version: 4.3, config: { name: 'Fetch All', parameters: { method: 'GET', url: 'https://api.example.com/items' }, position: [540, 300] }, output: [{ id: 1 }, { id: 2 }] });

const batcher = splitInBatches({ version: 3, config: { name: 'Batch', parameters: { batchSize: 10 }, position: [840, 300] } });

const processOne = node({ type: 'n8n-nodes-base.httpRequest', version: 4.3, config: { name: 'Process One', parameters: { method: 'POST', url: 'https://api.example.com/process' }, position: [1140, 400] }, output: [{ id: 1, status: 'ok' }] });

const finalize = node({ type: 'n8n-nodes-base.set', version: 3.4, config: { name: 'Finalize', parameters: {/*...*/}, position: [1140, 200] }, output: [{ summary: 'done' }] });

export default workflow('batch','Batch Processor')
  .add(start)
  .to(fetchAll)
  .to(batcher
    .onDone(finalize)
    .onEachBatch(processOne.to(nextBatch(batcher))));
```

## Pattern: Item-count safety with `executeOnce`

When a node runs once regardless of input count (e.g. summary email).

```typescript
const summarize = node({
  type: 'n8n-nodes-base.set',
  version: 3.4,
  config: {
    name: 'Build Summary',
    parameters: { /* uses $input.all() */ },
    executeOnce: true,
    position: [1140, 300]
  }
});
```

Without `executeOnce: true`, this would run N times if upstream returns N items.

## Pattern: Empty-output safety

Query node that may return 0 items but downstream must run anyway.

```typescript
const lookup = node({
  type: 'n8n-nodes-base.httpRequest',
  version: 4.3,
  config: {
    name: 'Lookup User',
    parameters: { method: 'GET', url: '={{ "https://api/users?email=" + $json.email }}' },
    alwaysOutputData: true,
    position: [540, 300]
  }
});
```

Without `alwaysOutputData: true`, a 0-result lookup silently breaks the chain.

## Pattern: Parallel fetch + Merge

Two independent sources, results combined per item by index.

```typescript
import { workflow, node, trigger, merge } from '@n8n/workflow-sdk';

const start = trigger({ type: 'n8n-nodes-base.manualTrigger', version: 1, config: { name: 'Start', position: [240, 300] }, output: [{}] });

const fetchUsers   = node({ type: 'n8n-nodes-base.httpRequest', version: 4.3, config: { name: 'Fetch Users',   parameters: {/*...*/}, position: [540, 200] }, output: [{ id: 1, name: 'A' }] });
const fetchOrders  = node({ type: 'n8n-nodes-base.httpRequest', version: 4.3, config: { name: 'Fetch Orders',  parameters: {/*...*/}, position: [540, 400] }, output: [{ orderId: 100 }] });
const both         = merge({ version: 3.2, config: { name: 'Combine', parameters: { mode: 'combine', combineBy: 'combineByPosition' }, position: [840, 300] } });
const downstream   = node({ type: 'n8n-nodes-base.set', version: 3.4, config: { name: 'Downstream', parameters: {/*...*/}, position: [1140, 300] }, output: [{ id: 1, name: 'A', orderId: 100 }] });

export default workflow('parallel','Parallel Fetch')
  .add(start).to(fetchUsers.to(both.input(0)))
  .add(start).to(fetchOrders.to(both.input(1)))
  .add(both).to(downstream);
```

## Pattern: Data table CRUD

```typescript
// Search → upsert pattern
import { workflow, node, trigger, newCredential } from '@n8n/workflow-sdk';

// Use search_data_tables / create_data_table / add_data_table_rows / etc. via MCP tools
// to set up the table schema BEFORE building the workflow.
// Inside the workflow, use the @n8n/n8n-nodes-base.dataTable node (or whichever your
// instance exposes) — get_node_types is the source of truth for parameters.
```

When designing a workflow that uses a data table, set up the table FIRST with the data table MCP tools (`search_data_tables`, `create_data_table`, `add_data_table_column`), then build the workflow that uses it.

## Pattern: Multiple triggers in one workflow

```typescript
const webhook   = trigger({ type: 'n8n-nodes-base.webhook',         version: 2.1, config: { name: 'Webhook',  parameters: {/*...*/}, position: [240, 200] }, output: [{ body: {} }] });
const schedule  = trigger({ type: 'n8n-nodes-base.scheduleTrigger', version: 1.3, config: { name: 'Schedule', parameters: {/*...*/}, position: [240, 500] }, output: [{}] });

const onWebhook  = node({/*...*/});
const onSchedule = node({/*...*/});

export default workflow('multi','Multi-trigger')
  .add(webhook).to(onWebhook)
  .add(schedule).to(onSchedule);
```

Each trigger's chain runs in **complete isolation** — they don't share state at runtime. Don't duplicate downstream logic for "isolation." It's already isolated.

## Pattern: Error handler branch

```typescript
const fragile = node({
  type: 'n8n-nodes-base.httpRequest',
  version: 4.3,
  config: {
    name: 'Risky API Call',
    parameters: {/*...*/},
    onError: 'continueErrorOutput',
    position: [540, 300]
  },
  output: [{ ok: true }]
});

const onError = node({ type: 'n8n-nodes-base.set', version: 3.4, config: { name: 'Log Error', parameters: {/*...*/}, position: [840, 500] }, output: [{ logged: true }] });
const onSuccess = node({/*...*/});

export default workflow('safe','Safe Fetch')
  .add(start)
  .to(fragile.to(onSuccess))
  .add(fragile.onError(onError));   // .onError(...) routes the error output
```

`config.onError: 'continueErrorOutput'` enables a separate error output channel that you wire with `.onError(handlerNode)`.

## Pattern: Sticky-note-only documentation

```typescript
import { sticky } from '@n8n/workflow-sdk';

const doc = sticky(
  '## Workflow Overview\n\n1. Schedule fires daily\n2. AI generates content\n3. Email goes out',
  [trigger1, node1, node2, node3],
  { color: 4 }
);

export default workflow('id','name')
  .add(trigger1).to(node1).to(node2).to(node3)
  .add(doc);
```

Use sparingly. Sticky notes are good for non-obvious decisions, not running commentary.
