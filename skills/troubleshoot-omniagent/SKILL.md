---
name: troubleshoot-omniagent
description: Diagnose and fix problems with the Napster API across every channel. Use when the developer reports something broken — "401 / unauthorized", "no audio", "mic not working", "the avatar won't load", "the agent won't call my function", "persona stuck pending", "SIP won't register", "session won't connect", "iframe blocks the mic", or "it works locally but not in production". Organized by area so you can jump to the symptom. Cross-links to the skill that prevents each problem.
---

# troubleshoot-omniagent

The pitfall index for the Napster API, organized by area. Find the area, scan the symptom-to-fix table, then follow the cross-link to the skill that gets it right the first time.

When this skill and the live docs disagree, **the docs win** — re-check with the docs MCP server (`fetch-page`, `get-api-spec`) and the Swagger at `https://napster-api.napster.com`.

## Authentication and API keys

| Symptom | Likely cause | Fix |
|---|---|---|
| `401 Unauthorized` on every call | Key missing/expired/invalid | Re-check `NAPSTER_API_KEY`; regenerate in the dashboard |
| `401` despite a correct key | Wrong header | Use `X-Api-Key: <key>`, not `Authorization: Bearer` |
| Works locally, 401 in CI/prod | Env var not set in that environment | Add `NAPSTER_API_KEY` to the secret store |
| Microsoft Foundry model config: session fails to start with `provider_connection_aborted` `invalid_credentials` | **Napster.API** has no role on the Foundry resource, the role hasn't taken effect yet, the model config's tenant ID is wrong, or the host in the project endpoint doesn't exist | Assign **Foundry User** to **Napster.API** in the resource's Access control (IAM), wait a few minutes, check the tenant ID, and copy the project endpoint again from Foundry ([[configure-model]]) |
| Microsoft Foundry: `invalid_model` | Foundry can't find the agent: wrong project in the endpoint, agent name, or agent version | Copy the values again from Foundry; the agent name is case-sensitive |
| Microsoft Foundry: `invalid_voice` | Foundry rejected the voice in the agent's voice settings | Pick another voice in Foundry, save, and update the agent version on the model config |
| Microsoft Foundry: session fails to start or ends with `connection_failed` | Any other Foundry error, or Foundry closed the connection | Open a new session; if it keeps failing, check the agent in the Foundry playground |
| `403 InactiveSubscription` | The organization is out of credits. Starting sessions and creating, changing or deleting companions, digital twins, recordings and SIP connections are blocked; reads and agent, tool, knowledge and FAQ management keep working | Add credits. The key stays valid, so don't rotate it |
| `403` where you expected `400` (`DigitalTwinConsentRequired`, `RecordingsApiNotEnabled`) | Access-denied errors return `403` since 1.7 | Check for `403` in your error handling |
| Resource "not found" that you created | Key scoped to a different project | Use the key for the project the resource lives in |
| Key visible in browser network tab | API key used client-side | Move issuance server-side; browser gets a token only |

Prevention: [[setup-api-key]], [[deploy-webrtc]] (token pattern).

## Persona creation and status lifecycle

| Symptom | Likely cause | Fix |
|---|---|---|
| `400` creating a persona | Missing `description` | `description` is required |
| `400` on `ethnicity` | Unsupported value | Use a value from `/public/companions/ethnicities` |
| Avatar looks wrong/distorted | Low-quality source image | Use a 16:9, well-lit image; person looking into the camera, waist up |
| `400 CompanionNotReady` opening a session with a new custom persona | Still `pending` / `avatarGenerationCompleted` | Wait for `completed`, then reconnect |
| v2 persona is `completed` but `versions` is `["v1"]`, and sessions look like v1 | v2 is generated after v1 and can take hours | Check the `v2` entry in `versionStates`: wait while it's `pending`; if it's `failed`, its `error.code` says why |
| `400 CompanionNotCompleted` editing or deleting the persona | Still generating | Edits and deletes require `completed` |

Prevention: [[create-persona]].

## Audio and microphone (WebRTC)

| Symptom | Likely cause | Fix |
|---|---|---|
| Avatar mounts but never speaks | Mic permission denied | The SDK shows a card asking the visitor to allow the microphone in the browser's site settings, with a **Check again** button. For your own UI, watch `onSessionStatusChange` for `permissionBlocked`. Don't call `getUserMedia` yourself before `init` — if it stops on a denial, the SDK's card never shows |
| Mic prompt never appears | Insecure context | Serve over `https` or `http://localhost`, not `file://` |
| No prompt in VS Code preview | Simple Browser blocks media | Open in Chrome/Edge/Firefox/Safari |
| `NotAllowedError` / "Failed to access user media" in `onError` | Microphone blocked | Reported on the first denial only, not when a **Check again** retry is refused. The SDK's blocked card handles recovery |
| Widget floats in the corner instead of in your container | `layout.type` isn't `"inline"` | Set `layout: { type: "inline", mountContainer }`. The floating widget always mounts on `document.body`. With persistence on, the widget always floats |
| Avatar overflows / misaligned, or controls cut off | Mount container not bounded, or too small | Use the `.omniagent-mount` box from `omniagent-ui.css` with `style.className: "omniagent-sdk-root"` ([[deploy-webrtc]]). The console warns when an inline container is smaller than the controls need |
| `init() requires a getToken() function` | Web SDK 1.x code on 2.0 | Pass a function that fetches and returns the token, not the token ([[deploy-webrtc]]) |
| `sendCommand is not a function` | `init()` not awaited, or the launcher (`button.enabled`) is on | `await NapsterCompanionApiSdk.init(...)`. With the launcher, `init` resolves to a controller: use the instance `start()` returns, or `getInstance()` |
| First command ignored (`Transport not available` in the console) | Sent before the session was live | `init` resolves before the session connects. Send it from `onAvatarReady` when `isReady` is `true` |
| "SDK is already initialized" | A second `init` before `destroy()`, often React StrictMode's double mount | Call `destroy()` first; use the StrictMode-safe pattern in [[deploy-webrtc]] |
| Session closes right after the client connects, with a `provider_connection_aborted` event | The provider rejected the config. `data.error.code` is `invalid_voice` (bad `voiceId`), `invalid_model` (the model or deployment on the model config), `invalid_credentials` (the model config's provider credentials), `instructions_too_long`, or `connection_failed` | Fix the agent or its model config and open a new session ([[create-agent]], [[configure-model]]). In the Web SDK it reaches `onError` |
| `onError` gets `Connection closed before the session started` | The server closed the connection before the session went live. The text after the colon, when there is one, is the server's reason. Often a tool or MCP server the agent needs can't be reached | Check that the agent's tool and MCP servers are up and reachable from the internet ([[create-tool]], [[add-mcp-servers]]) |
| Session closes with `avatar_allocation_failed` | The avatar couldn't start: `avatar_state_changed` with `failed` (`error_details.code` `initialization_failed` or `video_unavailable`) | Open a new session. It reaches `onError` in the Web SDK |
| Video never appears, audio keeps going | Deferred video couldn't load: `avatar_state_changed` with `video_failed` | The session continues on audio. It reaches `onError` without ending the session |
| Green-screen ghost / halo / color showing through | Server and SDK out of sync | Set BOTH `useGreenVideo: true` on the webrtc channel config AND `style.view: "silhouette"` in the SDK init — they have to match |

Prevention: [[deploy-webrtc]], [[session-runtime]].

## Audio (WebSocket)

| Symptom | Likely cause | Fix |
|---|---|---|
| Socket refused / `401` | Token dropped or duplicated | Connect to the decoded `url` as-is — the token is already embedded; don't append a second `?token=` |
| Decode/`atob` throws | Used token raw | Base64-decode to `{ url, token, connection, expiresAt }` first |
| Silence or garbled audio | Wrong audio format | PCM16, 16 kHz, mono, base64 in both directions |
| Agent interrupts itself constantly | No echo cancellation | `getUserMedia({ audio: { echoCancellation: true } })` |
| Agent won't stop on barge-in | Buffered audio not cleared | Flush playback on `speech_started` |
| Can't set socket headers in browser | Browser WebSocket can't send an `Authorization` header | You don't need one — the token is already embedded in the decoded `url`; connect to `url` as-is |
| Session `failed` with `closeReason: "connection_timeout"` | Socket opened after `expiresAt` | Open the decoded `url` right after creating the connection |

Prevention: [[deploy-websocket]].

## Phone channel (VoIP and SIP)

| Symptom | Likely cause | Fix |
|---|---|---|
| (VoIP) Calls ring, agent never answers | Webhook not set / set on wrong number | Set `voipEndpoint` as the incoming-call webhook for that number at your provider |
| (SIP) `sipStatus` is `registrationFailed` | Provider refused the registration | Check `/errors`; `401` / `403` / `407` = credentials; another `4xx` = refused by the provider ([[deploy-phone]]) |
| (SIP) `sipStatus` stuck `registering`, no errors | Server unreachable or wrong transport | Verify server, port, and `settings.transport` |
| (SIP) `lifecycleStatus: Failed` | Listener couldn't start | Read `status.message`; recheck `settings` |
| (SIP) Calls ring, agent never answers | Number not routed to the trunk | Fix provider-side routing to the SIP endpoint |
| (SIP) Agent won't transfer (with handoff off, it tells callers a transfer isn't available), or sends callers to the wrong team | Handoff off, `transferExtension` missing, or a vague route `purpose` | Enable `humanHandoff` on the SIP channel config with `transferExtension` (required when enabled or when `routes` is set). For several teams add `routes` (up to 10 `{ extension, purpose }`) with specific purposes; calls that match no purpose go to `transferExtension` |
| (VoIP) Need human handoff | Not supported on VoIP | Human handoff is SIP only; switch the agent to the SIP path |
| (SIP) Transfer refused, caller stays with the agent | Your phone system rejected the extension | If the extension starts with `+`, the agent first retries once without it. Check the extension and your phone system's dial plan |
| (SIP) Session closes with `transfer_failed` | Your phone system accepted the transfer, then it failed | Check the destination on your phone system. The `session.humanHandoff.started` webhook still fires ([[monitor-sessions]]) |
| (SIP) Session closes with `call_gone` or `media_timeout` | The call ended without a normal hang-up, or no audio arrived for 30 seconds | Check your SIP server and network between it and the platform |
| Call hangs up after 3 minutes of silence (`idle_timeout`) | Phone calls always close after 3 minutes without anyone speaking | Expected; `disableIdleTimeout` doesn't apply to SIP or VoIP |
| Agent talks over the caller | Phone-side VAD too sensitive | Raise `silence_duration_ms` via the channel `providerSettings` override |
| (SIP) Outbound `call` rejected on `destination` | SIP URI, spaces, or `*` / `#` in the number | Digits only: `+` followed by 7–15 digits, or up to 15 digits |
| `400 TelephonyChannelNotAllowed` adding a SIP/VoIP channel | The agent is in puppeteer mode | Use `mode: "conversation"` for phone agents |

Prevention: [[deploy-phone]].

## Function calling

| Symptom | Likely cause | Fix |
|---|---|---|
| Agent never calls a tool | Tool not attached to the agent | Add the ID to the agent's `functions` ([[create-agent]]) |
| Tool fires at the wrong time | Weak tool `prompt` | Add explicit "Use when" / "Do NOT use when" ([[create-tool]]) |
| Side effects happen twice | Same `call_id` handled twice | Dedupe by `call_id` in a `Set` |
| `JSON.parse(arguments)` throws | `arguments` already an object | Use it directly, don't parse |
| Tool result ignored / odd reasoning | `output` stringified | Send a plain object, not a JSON string |
| `function_call_timeout` fires | Handler slower than the 10 s window. Only implicit tools tell the client; a `wss://` server gets it on the tool socket | Return an interim ack immediately, then deliver the result late: `context_update` on the tool socket (explicit `wss://` tools) or client `send_message` (implicit) — see [[create-tool]] § Long-running work |
| Explicit tool never reached | Bad `url` / unreachable server | Verify the endpoint and any auth `headers` |
| HTTP tool always returns "Failed to fetch information" | Slower than 5 s, a non-2xx status, or a body that isn't JSON | Return `200` with a JSON body within 5 seconds. Nobody is notified, so log on your server ([[create-tool]]) |
| Late `send_function_output` ignored | Sent after the 10 s timeout (`function_call_timeout` carries `{ call_id, function_name }`) | Results after the timeout are dropped; send an interim result first |
| MCP tools missing or failing mid-session | `mcp_tools` `action: "failed"` (bad URL or credentials), or a per-user token expired | Fix the registration; refresh the token with `set_settings` `mcp.authorizations` ([[add-mcp-servers]]) |

Prevention: [[create-tool]], [[session-runtime]].

## Knowledge base and FAQ

| Symptom | Likely cause | Fix |
|---|---|---|
| File never processes | URL not publicly reachable | Host on public HTTPS |
| Upload rejected | Unsupported type / over size limit | Check supported formats and limits |
| `400 KnowledgeBaseFileLimitReached` | At the 30-file per-collection limit | Delete unused files or merge documents ([[add-knowledge]]) |
| `400` on `faqCollections`: "At most 1 FAQ collection can be attached." | More than one FAQ collection on the agent, channel config or connection | Merge the Q&A pairs into one collection |
| `400 FaqLimitExceeded` | Collection over 50 Q&A pairs | Trim or consolidate; 50 is the maximum |
| FAQ answer not returned | User's wording too far from the FAQ question | Matching is semantic, not exact — phrase the FAQ question the way users actually ask, add variants for distinct intents |

Prevention: [[add-knowledge]].

## Session and runtime

| Symptom | Likely cause | Fix |
|---|---|---|
| `400` when creating a connection | Something the API checks itself: missing `voiceId`, a digital twin whose cloned voice isn't ready, a tool / FAQ collection / MCP server that doesn't exist, MCP on an unsupported model config (`UnsupportedProvider`), a missing per-user MCP token (`McpAuthorizationRequired`), puppeteer mode on a non-Cascade model config (`UnsupportedSessionMode`), a model config whose provider isn't enabled for your organization (`ProviderNotEnabled`), an agent with no model config (`ModelConfigRequired` — [[configure-model]]) | Read the error code, fix, retry. Voice, credential and instruction-length problems are NOT `400`s — they arrive as `provider_connection_aborted` after the client connects |
| `429 RequestRateLimitExceeded` on connect | Connection endpoints are limited to 1 request per second per API key, shared by `POST /public/connections`, `POST /public/ws-connections`, `POST /public/agents/{id}/connections` and `DELETE /public/connections/{id}` | Honor the `Retry-After` header (seconds) before retrying — don't hardcode a wait |
| `409 ConcurrentSessionLimitReached` | At the 5-concurrent-sessions-per-transport cap (WebRTC/WebSocket/VoIP/SIP tracked separately) | Close idle sessions — they count until closed; contact support for higher limits |
| Agent doesn't greet | No auto-greeting | Set `initialSpeech` on the agent, channel config, or connection, or send the greeting nudge on ready ([[session-runtime]]) |
| Memory not recalled | Missing/changing `externalClientId` | Stable ID matching `^[A-Za-z0-9_-]{1,32}$` |
| `externalClientId` rejected | Doesn't match the regex | Hash UUIDs/emails to ≤32 allowed chars |
| Session closes with `closeReason: "idle_timeout"` | 3 minutes with no audio, messages, or commands (the client gets `avatar_connection_warning` with `disconnect_after` 60 / 30 / 10) | Send `reset_inactivity_timeout` while the user is quiet ([[session-runtime]]), or set `disableIdleTimeout: true` on the agent. That doesn't apply to phone calls |
| Session closes with `session_expired` / `no_credits_left` | Provider's maximum session length reached / org out of credits | Reconnect / add credits |
| Need to end a live session from your backend | — | `DELETE /public/connections/{id}` (webrtc, websocket, kiosk only; sip/voip → `400 ConnectionAbortNotSupported`) |
| `set_settings` `temperature` / `turn_detection` has no effect | Cascade model config: mid-session only `instructions` and `inline_functions` change | Set them on the agent before the session |
| Barge-in not detectable from `speech_started` (Cascade) | On Cascade, user speech events arrive after the transcript | Expect late speech events; cancellations report `reason: "interrupted"` |
| Events look empty | Reading the wrong field | Log the whole message; the event name is in `event`, and `message_received` fields (including MCP and tool frames) are under `data.message` |
| `error` event | A `set_settings` was rejected (invalid value, or not supported on the channel, such as `modality: "text"` on WebRTC; nothing is applied), a required WebSocket tool couldn't connect (`function_connection_failed`), or a WebSocket session couldn't start | Log `data.message`, but don't match on its text ([[session-runtime]]) |
| `set_settings` has no effect at all | Microsoft Foundry model config — `set_settings` isn't supported | Change the agent in Foundry, save, and update `agentVersion` on the model config |
| `set_settings.instructions` wiped the persona | It replaces the full prompt | For context use `send_message role:system` instead |

Prevention: [[session-runtime]].

## Browser, secure context, iframe

| Symptom | Likely cause | Fix |
|---|---|---|
| Mic blocked only inside an iframe | Missing permissions | `<iframe allow="microphone">`, plus `display-capture` for screen sharing |
| Nothing works on `file://` | Not a secure context | Serve over `http://localhost` or `https` |
| CORS error calling your token endpoint | Cross-origin without headers | Serve token endpoint same-origin or set CORS |
| Mixed-content warning | `http` resource on an `https` page | Serve all resources over `https` |
| CSP blocks the SDK | Strict `script-src`/`connect-src` | Allow the SDK origin and the API/WS origins |

Prevention: [[deploy-webrtc]].

## Production deployment

| Symptom | Likely cause | Fix |
|---|---|---|
| API key leaked to the browser | Key used client-side | Issue tokens server-side; never ship the key |
| Token endpoint abused | No auth / rate limit | Authenticate callers and rate-limit `/token` |
| Stale SDK in production | Served `node_modules` | Re-copy the standalone bundle on each bump (no-bundler path) |
| Works in dev, fails deployed | Env vars / origins differ | Set `NAPSTER_API_KEY` and allow prod origins |
| Wrong agent answering | Wrong `AGENT_ID` in env | Point the token endpoint at the right agent |

Prevention: [[deploy-webrtc]] § Production, [[setup-api-key]].

## Browser console hygiene

When something is wrong and the table didn't pin it down, log every SDK event at the top of your handler and reproduce:

```js
function handleData(msg) {
  console.log("[omniagent]", msg.event ?? msg.type, msg);
  // … your handling
}
```

Most "silent" failures (denied mic, unbound function, empty transcription) are obvious once every event is visible. Check the Network tab too: the token request should be `200` with a `token`, and there should be no CORS/CSP/mixed-content errors.

## When the docs disagree with this skill

This skill is a fast index, not the contract. The authority is the live documentation (docs MCP server: `get-overview`, `list-pages`, `search-docs`, `fetch-page`, `get-api-spec`) and the Swagger at `https://napster-api.napster.com`. If a field name, endpoint, or value here differs from the docs, follow the docs and treat this skill as out of date.
