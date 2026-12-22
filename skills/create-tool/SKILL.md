---
name: create-tool
description: Define a function (tool) the Omniagent can call mid-conversation — look up data, trigger workflows, take actions. Use when the developer says "add a tool", "let the agent call my API", "create a function", "give the agent an action", or needs the agent to do something beyond talking. Covers implicit vs explicit execution flows, the JSON-Schema parameters, and writing the tool `prompt` that controls when the agent fires it.
---

# create-tool

A tool (function) lets the agent act during a session — query an order, book an appointment, log an event. You create a tool once with `POST /public/functions`, then attach its ID to an agent's `functions` array ([[create-agent]]). Tools are reusable across agents.

**If the capability already exists as an MCP server** — a vendor's server, or Gmail/Calendar/Drive-style access — attach it with [[add-mcp-servers]] instead. You define no schema and execute no calls. (MCP needs a Realtime API key — not Cascade — and doesn't run on VoIP or SIP.)

## Execution flow — choose one per tool

| Flow | Where the call is delivered | Use when |
|---|---|---|
| `implicit` | To the connected client (the Web SDK in the browser, or your WebSocket client). Your client runs the logic and returns the result. | The action lives client-side — update the UI, read local state. |
| `explicit` | To a `url` you specify (HTTP or WebSocket on your server). | The action needs your backend — a database, an internal API, a third-party system. |

You can mix both in one session.

## Create a tool

Explicit (server-side) example:

```bash
curl -X POST https://napster-api.napster.com/public/functions \
  -H "X-Api-Key: $NAPSTER_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "data": {
      "name": "get_order_status",
      "description": "Look up the current status of a customer order by order ID",
      "parameters": {
        "type": "object",
        "properties": {
          "order_id": { "type": "string", "description": "The unique order identifier" }
        },
        "required": ["order_id"]
      }
    },
    "flow": "explicit",
    "url": "https://your-api.example.com/tools/get-order-status",
    "headers": { "x-internal-key": "…" },
    "prompt": "Use when the user asks about their order, delivery, or shipment status. Before calling, say \"Let me check that for you.\" Do NOT use for returns, refunds, or product questions."
  }'
```

```ts
const res = await fetch("https://napster-api.napster.com/public/functions", {
  method: "POST",
  headers: { "X-Api-Key": process.env.NAPSTER_API_KEY!, "Content-Type": "application/json" },
  body: JSON.stringify({
    data: {
      name: "get_order_status",
      description: "Look up the current status of a customer order by order ID",
      parameters: {
        type: "object",
        properties: { order_id: { type: "string", description: "The unique order identifier" } },
        required: ["order_id"],
      },
    },
    flow: "explicit",
    url: "https://your-api.example.com/tools/get-order-status",
    prompt: "Use when the user asks about their order status. Before calling, say 'Let me check that.' Do NOT use for returns.",
  }),
});
const tool = await res.json();
console.log(tool.id); // get_order_status
```

```python
import os, requests

res = requests.post(
    "https://napster-api.napster.com/public/functions",
    headers={"X-Api-Key": os.environ["NAPSTER_API_KEY"]},
    json={
        "data": {
            "name": "get_order_status",
            "description": "Look up the current status of a customer order by order ID",
            "parameters": {
                "type": "object",
                "properties": {"order_id": {"type": "string", "description": "The unique order identifier"}},
                "required": ["order_id"],
            },
        },
        "flow": "explicit",
        "url": "https://your-api.example.com/tools/get-order-status",
        "prompt": "Use when the user asks about their order status. Do NOT use for returns.",
    },
)
print(res.json()["id"])  # get_order_status
```

Implicit (client-side) tools drop the `url` and set `"flow": "implicit"`. Your client handles the call — see [[session-runtime]] for the `function_implicitly_called` / `send_function_output` event loop.

Need a tool for one session only? Register it mid-session with `set_settings` → `inline_functions` (implicit tools or explicit `http(s)` tools; Realtime and Cascade keys) — see [[session-runtime]].

### Fields

<!-- request="POST /public/functions" -->
| Field | Required | Description |
|---|---|---|
| `data.name` | Yes | Function name the model calls. snake_case, up to 48 characters. Must not match another tool name or MCP server ID in the project. |
| `data.description` | Yes | What the tool does. The model reads this to decide relevance. |
| `data.parameters` | Yes | JSON Schema for the arguments (`type`, `properties`, `required`). |
| `flow` | No | `implicit` or `explicit`. Defaults to `implicit`. |
| `url` | explicit only | HTTP or WebSocket endpoint that receives the call. |
| `headers` | No | Custom headers sent with explicit calls (auth, routing). Reads return the values in full, so use a credential meant only for these calls. |
| `receiveMessages` | No | WebSocket explicit tools only — stream the live conversation to your endpoint. |
| `connectionBehavior` | No | WebSocket explicit tools only — what the *session* does about your server's socket at start: `waitBeforeStart` (`true`: session waits for the socket to connect; `false`: starts after a short wait, tool joins late) and `abortOnFailure` (`true`: session aborted if the socket fails to connect or disconnects later, and on a failed connect with `waitBeforeStart` also `true` the client first gets an `error` event; `false`: session starts, or continues, without the tool). Neither flag applies on SIP and VoIP calls, which wait for every tool's socket and continue without the ones that fail. Tools with the same `wss://` URL share one connection, so a flag set on any of them applies to all. Both default `false` — a **behavior change**: the platform previously always waited and aborted, so existing `wss://` tools now get non-waiting starts unless they opt back in. |
| `prompt` | No (but important) | Controls *when* and *how* the agent calls the tool. See below. |

**WebSocket tool servers get an `initialize` message first**: when the platform connects at session start (a `wss://` URL connects once per session, not per call), the first message is `{"type": "initialize", "data": {"session_id": …, "functions": […], "metadata": {…}}}`. The `metadata` object is **always included** — it carries the connection's `tags` / `external_client_id` / `external_client_profile` (snake_case; fields you didn't set at connection creation are `null`). Set up per-session state there before the first tool call arrives.

**HTTP tool servers get one `POST` per call**, with a JSON body of `{"item_id", "call_id", "name", "arguments", "metadata"}` (`arguments` is an object; `metadata` is the same `tags` / `external_client_id` / `external_client_profile` object, with unset fields `null`). Return the result as a JSON response body within **5 seconds**. A non-2xx status, a body that isn't JSON, or a slower response gives the agent "Failed to fetch information" instead, and nobody is told. Implicit tools get the same `metadata` in each `function_implicitly_called` event.

**Phone calls set `external_client_id` for you.** On SIP and VoIP the platform creates the session, so `metadata.external_client_id` is the number on the other end of the call: on inbound SIP, the part of the caller's SIP URI before the `@`, exactly as your SIP server sends it (it can be an extension, a national number, a number with `+`, or a username); on outbound SIP, the `destination` you passed; on VoIP, the caller's number in E.164 format. Normalize it before matching it against your records.

**WebSocket explicit tools can also push, not just receive** — two message types, sendable on the tool socket at any time (not tied to a tool call). The tool socket is between the platform and the functions server and is INDEPENDENT of the session channel — both messages work for WebRTC sessions too. HTTP tools can't send either (no persistent connection):

- `{"type": "ui_update", "data": <any JSON>}` → relayed verbatim to the CLIENT as an `{"event": "ui_update"}` server event. Drive UI from the backend in sync with the conversation (confirmation cards, progress, page state). One-way, no ack, not stored. Client handling in [[session-runtime]].
- `{"type": "context_update", "data": {"content": "...", "role": "system", "trigger_response": false, "previous_item_id": null}}` → injected into the CONVERSATION context (server-side sibling of the client `send_message` command). `trigger_response: true` makes the agent respond immediately; `false` informs it silently from the next turn; `previous_item_id: null` appends at the end. Canonical pattern — the **deferred tool result**: a slow tool's handler returns an interim ack right away ("tell the user the result is coming"), then sends `context_update` with the real outcome when the work finishes, so the conversation is never blocked on a long-running call.

The tool socket also **receives** `{"type": "function_call_timeout", "data": {"call_id", "function_name"}}` when a call your server is handling times out. Match `call_id` to the pending call and stop waiting on it; a result sent after that doesn't reach the agent.

## The `prompt` field is your main lever

At runtime the API injects your `prompt` into the system instruction next to the auto-generated function signature:

```text
## get_order_status(order_id)
[your prompt here]
```

**Put invocation guidance in `prompt`, not in the persona/agent instructions.** A good prompt covers three things:

1. **When to use it** — concrete user intents. `Use when the user asks to book, reserve, or schedule a table.`
2. **When NOT to use it** — similar-looking intents that should not trigger it. `Do NOT use when the user asks about menu items or hours.`
3. **How to behave** — announce, confirm, or call silently.

Behavior patterns:

- **Proactive (silent):** read-only / no side effects. `Call automatically when the user expresses a clear emotion. Do not announce it.`
- **Preamble (brief ack):** the recommended default. `Before calling, say "Let me check that." Do NOT imply success before the result.`
- **Confirmation (ask first):** anything with side effects — money, bookings, messages. `Describe the details and wait for explicit confirmation before calling.`

Sequencing: `Only call after the user has provided name, date, and time.` / `Only call if check_availability returned slots.`

### Voice-specific discipline

- **Silence reads as "frozen."** Use the preamble pattern for anything slower than instant.
- **Fewer tools is better.** Each tool adds instruction tokens and raises misfire risk. Keep the set tight.
- **Keep prompts short.** Direct sentences, no paragraphs.
- **Don't restate the description** in the prompt — `description` says what it does; `prompt` says when/when-not/how.

### Long-running work — beat the timeout, answer later

Tool calls time out after **10 seconds**, or **5 seconds** for explicit tools with an HTTP URL. The model then receives "Failed to fetch information", and a result sent after that is dropped. Who's told depends on the tool type: for an implicit tool your client gets a `function_call_timeout` event, for a `wss://` tool your functions server gets a `function_call_timeout` message on the tool socket (both carry `{ call_id, function_name }`), and for an HTTP tool nobody is told — the request is cancelled. If the real work can't finish that fast, don't block on it: **respond to the tool call immediately** with an interim acknowledgment — e.g. `{ "status": "working", "message": "Generating that now, I'll have it shortly." }` — then deliver the real outcome when it's ready. HOW you deliver it depends on the tool type (not the session channel):

| Tool type | Late-outcome delivery |
|---|---|
| Explicit, WebSocket `url` | Your functions server sends `context_update` on the tool socket (see above). `trigger_response: true` → agent announces it now; `false` → absorbed silently. |
| Explicit, HTTP `url` | No persistent connection to push through — the work must fit in 5 seconds. If it can't, switch the tool to a `wss://` URL. |
| Implicit | Your CLIENT holds the session: send the outcome later with the `send_message` command (`role: "system"`) — see [[session-runtime]]. |

**Explicit `wss://` tool — your FUNCTIONS SERVER delivers, on the tool socket:**

```json
{
  "type": "context_update",
  "data": {
    "role": "system",
    "trigger_response": true,
    "previous_item_id": null,
    "content": "The order lookup finished: order #ORD-7890 shipped and arrives Friday."
  }
}
```

**Implicit tool — your CLIENT delivers, on the session connection it already holds** (WebRTC: via the Web SDK; WebSocket channel: `ws.send` the same JSON):

```js
// later, once the result is computed — the client injects the outcome:
instance.sendCommand({
  type: "send_message",
  data: {
    role: "system",
    text: "The order lookup finished: order #ORD-7890 shipped and arrives Friday.",
    trigger_response: true,
  },
});
```

## Managing tools

```bash
curl https://napster-api.napster.com/public/functions -H "X-Api-Key: $NAPSTER_API_KEY"            # list
curl https://napster-api.napster.com/public/functions/get_order_status -H "X-Api-Key: $NAPSTER_API_KEY"  # get
curl -X PUT https://napster-api.napster.com/public/functions/get_order_status \
  -H "X-Api-Key: $NAPSTER_API_KEY" -H "Content-Type: application/json" -d '{ … }'                    # update
curl -X DELETE https://napster-api.napster.com/public/functions/get_order_status -H "X-Api-Key: $NAPSTER_API_KEY"
```

The update body is the tool's full definition — the same body as create. The update replaces the tool, so include every field you want to keep. The name can't change: `PUT` ignores `data.name`.

## Common errors

| Symptom | Likely cause | Fix |
|---|---|---|
| Agent never calls the tool | Tool ID not in the agent's `functions` | Attach it via [[create-agent]] / [[manage-agents]] |
| Tool fires at the wrong time | Weak `prompt` | Add explicit "Use when" / "Do NOT use when" conditions |
| Explicit tool times out | Work slower than the window (10 s for `wss://` tools, 5 s for HTTP tools) | Return an interim ack immediately, then deliver the result late — `context_update` for `wss://` tools, or switch an HTTP tool to `wss://` (see "Long-running work" above) |
| HTTP tool always gets "Failed to fetch information" | Non-2xx status, a body that isn't JSON, or slower than 5 s | Return `200` with a JSON body within 5 s. Nobody is notified of these failures, so log on your server |
| Agent goes silent during a call | No preamble in a slow voice tool | Add "Before calling, say …" to the prompt |
| Duplicate side effects | Client handled the same `call_id` twice | Dedupe by `call_id` ([[session-runtime]]) |

## Next steps

- Attach the tool: [[create-agent]] or [[manage-agents]].
- Use an existing service's tools instead of writing your own: [[add-mcp-servers]].
- Handle implicit calls at runtime: [[session-runtime]].
- Function-calling pitfalls: [[troubleshoot-omniagent]] § Function calling.
