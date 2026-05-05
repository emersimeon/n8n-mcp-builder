# SDK Syntax Reference

Rules for writing `@n8n/workflow-sdk` code that survives `validate_workflow`. The SDK enforces a security allowlist — you cannot use arbitrary JavaScript at the SDK level. (Inside Code-node `jsCode` strings the runtime is unrestricted.)

## Import statement

```typescript
import {
  workflow, node, trigger, sticky, placeholder, newCredential,
  ifElse, switchCase, merge, splitInBatches, nextBatch,
  languageModel, memory, tool, outputParser,
  embedding, embeddings, vectorStore, retriever, documentLoader, textSplitter, reranker,
  fromAi, expr,
} from '@n8n/workflow-sdk';
```

Only import what you use. Unused imports are fine but noisy.

## Workflow shape

Every workflow has the same skeleton:

```typescript
const myTrigger = trigger({ type: '...', version: ..., config: { name: 'Start', position: [240, 300] }, output: [{}] });
const myNode    = node({    type: '...', version: ..., config: { name: 'Step',  position: [540, 300], parameters: {...} }, output: [{...}] });

export default workflow('id', 'Display Name')
  .add(myTrigger)
  .to(myNode);
```

Rules:
- `output` is **required** on every node — it's the sample data downstream nodes use to type-check expressions.
- Node `name` should be descriptive (`Fetch Weather`, `Check Temperature`), not generic (`HTTP Request`, `Set`).
- Variable names cannot collide with builder function names. Don't name a variable `node` or `trigger`.
- `position: [x, y]` is the canvas position. Space nodes ~300px apart horizontally.

## Expressions (the `expr()` function)

Any `{{ }}` reference must be wrapped in `expr()`.

```typescript
// Correct
content: expr('Daily Digest - {{ $now.toFormat("MMMM d") }}\n{{ $json.output }}')

// Wrong — variables outside {{ }}, used as plain JavaScript
content: expr('Daily Digest - ' + $now.toFormat('MMMM d') + '\n' + $json.output)
```

**Rules:**
- Use single or double quotes for `expr()`. **Never backticks** — backtick template literals are blocked.
- For multi-line expressions, use string concatenation: `expr('Line 1\n' + 'Line 2 {{ $json.value }}')`
- Variables (`$json`, `$now`, `$workflow`, `$()`) must always live **inside** `{{ }}`.
- `$()` references other nodes by name: `expr('{{ $("Fetch Data").item.json.id }}')`.

**Available variables inside `{{ }}`:**

| Variable | Meaning |
|---|---|
| `$json` | Current item's JSON from the immediate predecessor |
| `$json.body` | Webhook payload — body is one level deep, not at root |
| `$('NodeName').item.json` | Specific node's output by name |
| `$input.first()` / `$input.all()` / `$input.item` | Predecessor input access |
| `$binary` | Binary data of current item |
| `$now` / `$today` | Luxon DateTime; `$now.toISO()`, `$today.plus(1, 'days')` |
| `$itemIndex` / `$runIndex` | Iteration indexes |
| `$execution.id` / `$execution.mode` | `'test'` or `'production'` |
| `$workflow.id` / `$workflow.name` | Workflow metadata |

## Credentials

```typescript
config: {
  // ...
  credentials: { openAiApi: newCredential('OpenAI') },
}
```

- `newCredential('Name')` creates an **empty placeholder** by name. The user attaches the real credential in the n8n UI.
- The credential **type key** (`openAiApi`, `gmailOAuth2`, `slackApi`, etc.) must match what the node expects. Get it from `get_node_types`.
- HTTP Request nodes do **not** auto-assign — even with a `newCredential(...)`, the user must wire it manually.
- Never paste real API keys, OAuth tokens, or fake placeholder strings as credential values. Always use `newCredential`.

## Item count semantics

Most operations run once per input item. If `nodeA` returns 10 items and you chain `.to(nodeB)`, then `nodeB` runs 10 times. This is wrong when `nodeB` is a summary, notification, or report that should fire once.

**Three fixes** (pick the simplest that works):

```typescript
// 1) executeOnce: B runs once regardless of input count
const summarize = node({
  type: 'n8n-nodes-base.set',
  version: 3.4,
  config: { name: 'Summarize', parameters: {...}, executeOnce: true },
});

// 2) Parallel branches + Merge by position (pairs items by index)
const combine = merge({ version: 3.2, config: { name: 'Combine', parameters: { mode: 'combine', combineBy: 'combineByPosition' } } });
workflow('id','name')
  .add(trig).to(branchA.to(combine.input(0)))
  .add(trig).to(branchB.to(combine.input(1)))
  .add(combine).to(downstream);

// 3) Parallel branches + Merge append (concatenates)
const all = merge({ version: 3.2, config: { name: 'All', parameters: { mode: 'append' } } });
```

**Trace it before writing:** for every connection A → B, ask "if A returns N items, should B run N times or once?" If once: `executeOnce`. If combining: parallel + Merge.

## Empty-output handling

A node that queries data (Data Table get, Sheets lookup, HTTP search) may return 0 items. **By default, downstream nodes are skipped silently** — the workflow chain breaks with no error.

Fix: set `alwaysOutputData: true` on any query node whose downstream must still run when results are empty.

```typescript
config: { name: 'Lookup', parameters: {...}, alwaysOutputData: true }
```

Common cases: empty data tables, filtered queries with no matches, conditional lookups, fresh tables.

## Conditional branching

Each branch defines a complete chain — chain multiple steps inside the branch with `.to()`.

```typescript
const checkValid = ifElse({ version: 2.2, config: { name: 'Check Valid', parameters: {...} } });

workflow('id','name')
  .add(trig)
  .to(checkValid
    .onTrue(formatData.to(enrichData.to(saveToDb)))   // 3-node chain on true
    .onFalse(logError));
```

For multi-way routing:

```typescript
const router = switchCase({ version: 3.2, config: { name: 'Route', parameters: {...} } });

workflow('id','name')
  .add(trig)
  .to(router
    .onCase(0, processUrgent.to(notifyTeam))
    .onCase(1, processNormal)
    .onCase(2, archive));
```

## Multiple triggers

A single workflow can have multiple triggers; each runs in complete isolation.

```typescript
workflow('id','name')
  .add(webhookTrigger).to(handleWebhook)
  .add(scheduleTrigger).to(runDaily);
```

Don't duplicate downstream chains for "isolation" — that's already guaranteed.

## Batch processing

```typescript
const batcher = splitInBatches({ version: 3, config: { name: 'Batch', parameters: { batchSize: 10 } } });

workflow('id','name')
  .add(trig)
  .to(fetchAll)
  .to(batcher
    .onDone(finalize)
    .onEachBatch(processOne.to(nextBatch(batcher))));
```

## AI Agents

Three building blocks: `languageModel(...)`, `tool(...)`, `outputParser(...)`. Pass them as `subnodes` on the agent node.

```typescript
const llm = languageModel({
  type: '@n8n/n8n-nodes-langchain.lmChatOpenAi',
  version: 1.3,
  config: { name: 'GPT-4', parameters: {}, credentials: { openAiApi: newCredential('OpenAI') } }
});

const calc = tool({
  type: '@n8n/n8n-nodes-langchain.toolCalculator',
  version: 1,
  config: { name: 'Calculator', parameters: {} }
});

const agent = node({
  type: '@n8n/n8n-nodes-langchain.agent',
  version: 3.1,
  config: {
    name: 'Math Agent',
    parameters: { promptType: 'define', text: 'You can use tools.' },
    subnodes: { model: llm, tools: [calc] }
  },
  output: [{ output: '42' }]
});
```

For tool inputs the agent should fill in dynamically: use `fromAi('paramName', 'description')`:

```typescript
const gmailTool = tool({
  type: 'n8n-nodes-base.gmailTool',
  version: 1,
  config: {
    name: 'Send Email',
    parameters: {
      sendTo: fromAi('recipient', 'Email address'),
      subject: fromAi('subject', 'Email subject'),
      message: fromAi('body', 'Email content'),
    },
    credentials: { gmailOAuth2: newCredential('Gmail') },
  }
});
```

For structured output: pair the agent with `outputParser(...)` and a JSON schema example.

## Code nodes

When templating HTML, transforming complex structures, or doing anything the SDK allowlist blocks, use a Code node. The `jsCode` parameter is a **string**, so it's not subject to the SDK allowlist — at runtime in n8n, `.join`, `.map`, template literals, etc. all work fine.

```typescript
const render = node({
  type: 'n8n-nodes-base.code',
  version: 2,
  config: {
    name: 'Render HTML',
    parameters: {
      mode: 'runOnceForAllItems',
      language: 'javaScript',
      jsCode: "const data = $input.first().json;\nconst rows = data.items.map(i => `<li>${i.name}</li>`).join('');\nreturn [{ json: { html: `<ul>${rows}</ul>` } }];"
    }
  },
  output: [{ html: '<ul>...</ul>' }]
});
```

**Quoting tips for `jsCode`:**
- Use `\n` for newlines and escape inner double quotes (`\"`).
- Avoid using `+ ... .join('\n')` to assemble the `jsCode` string at SDK level — `.join` is on the SDK allowlist blocklist. Just write the whole thing as one quoted string.
- Inside the Code node at runtime: anything goes (template literals, `.map`, `.join`, `.reduce`).

**Code-node return format:** must be `[{ json: {...} }, ...]` — items wrapped in `{ json: ... }`. Not flat objects.

**When NOT to use Code nodes:** prefer dedicated nodes when one exists. Code nodes run sandboxed and are slower. Use Set / Filter / If / Switch / SplitOut / Aggregate / Merge / DateTime / HTML before reaching for Code.

## Sticky notes

```typescript
const intro = sticky(
  '## Workflow Overview\n\nDoes the thing.\n\n1. Step one\n2. Step two',
  [trigger1, node1, node2],
  { color: 4 }
);

workflow('id','name').add(trigger1).to(node1).to(node2).add(intro);
```

Cosmetic — useful for explaining non-obvious choices. Don't write a sticky note that just restates node names.

## Placeholders

`placeholder('hint text')` marks a parameter that the user must fill in via the UI. Useful when you want to scaffold a workflow without committing to a specific value.

```typescript
parameters: { url: placeholder('Your API URL (e.g. https://api.example.com/v1)') }
```

Use directly as the parameter value — never wrap in `expr()`, objects, or arrays.

## SDK allowlist (what's blocked at SDK level)

The SDK parser refuses some JavaScript built-ins. The error looks like:

```
Security violation: 'Method 'X' is not an allowed SDK method' is not allowed
```

Known offenders:
- `Array.prototype.join` (use `+` concatenation or move into a Code node)
- Other arbitrary chained methods on arrays / objects at the top level

Workaround: do the operation inside a Code node's `jsCode` string (which is unrestricted at runtime), or inline the values.

## String quoting

When a string value contains an apostrophe, use double quotes:

```typescript
output: [{ text: "I've arrived" }]
content: "Generate today's briefing."  // NOT 'today's' — that breaks parsing
```

## Comments

Don't add comments to SDK code. The parser ignores them and they don't reach the user. Use `sticky(...)` for canvas-level documentation.
