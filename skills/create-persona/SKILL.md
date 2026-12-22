---
name: create-persona
description: Create or pick a persona — the appearance and personality entity for a Napster Omniagent. Use when the developer says "create a persona", "design my agent's character", "pick an avatar", "give my agent a personality", or needs a persona ID before building an agent. Covers the catalog, custom personas with a generated avatar, image hosting, and the generation status lifecycle. This produces a persona ID only — it does NOT yet produce a deployable Omniagent; route to [[create-agent]] for that.
---

# create-persona

A **persona** defines who your agent is: its visual appearance and personality. (The voice is chosen separately when you create the agent — see [[create-agent]].) In the API the resource is named `companion` (`/public/companions`), so generated code calls that endpoint while prose says "persona."

You get a persona two ways: pick one from Napster's catalog (ready immediately), or create a custom one (an avatar is generated from your inputs, which takes time). Either way the output is a **persona ID** you pass to [[create-agent]]. A persona on its own is not reachable by end users.

**Why persona and agent are separate resources:** the persona is the stable identity (face, name, personality), the agent is the configuration around it (voice, tools, knowledge, model settings). One persona can front several agents — the same character as a Support agent and a Sales agent with different tools — and the expensive avatar generation runs once, on the persona, no matter how often the agents around it are reconfigured. So before creating a new persona, check whether an existing one should be reused (`GET /public/companions` lists yours); create a new one only for a genuinely new character.

## Option A — pick from the catalog (fastest)

Catalog personas have ready-made avatars and personalities and can be used the moment you create an agent.

```bash
curl "https://napster-api.napster.com/public/companions/napster-stock?pageSize=10" \
  -H "X-Api-Key: $NAPSTER_API_KEY"
```

Filter with `search`, `gender`, `ethnicity`, and paginate with `pageIndex` / `pageSize`. Pick an `id` from the results — that's your persona ID. Done; skip to [[create-agent]].

## Option B — create a custom persona

Use this when the catalog doesn't fit. The `description` is the most important field — it becomes the foundation of the agent's system prompt.

```bash
curl -X POST https://napster-api.napster.com/public/companions \
  -H "X-Api-Key: $NAPSTER_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "firstName": "Alex",
    "lastName": "Chen",
    "description": "A senior tech support specialist with a decade of experience. Warm, patient, detail-oriented. Explains technical concepts in plain language and walks users through solutions step by step. Professional but approachable; light humor to put frustrated users at ease.",
    "pictureUrl": "https://example.com/images/alex.png",
    "gender": "male",
    "ethnicity": "Asian"
  }'
```

```ts
const res = await fetch("https://napster-api.napster.com/public/companions", {
  method: "POST",
  headers: { "X-Api-Key": process.env.NAPSTER_API_KEY!, "Content-Type": "application/json" },
  body: JSON.stringify({
    firstName: "Alex",
    lastName: "Chen",
    description: "A senior tech support specialist… warm, patient, explains things in plain language.",
    pictureUrl: "https://example.com/images/alex.png",
    gender: "male",
    ethnicity: "Asian",
  }),
});
const persona = await res.json();
console.log(persona.id); // comp_…
```

```python
import os, requests

res = requests.post(
    "https://napster-api.napster.com/public/companions",
    headers={"X-Api-Key": os.environ["NAPSTER_API_KEY"]},
    json={
        "firstName": "Alex",
        "lastName": "Chen",
        "description": "A senior tech support specialist… warm, patient, explains things in plain language.",
        "pictureUrl": "https://example.com/images/alex.png",
        "gender": "male",
        "ethnicity": "Asian",
    },
)
print(res.json()["id"])  # comp_…
```

### Fields

<!-- request="POST /public/companions" -->
| Parameter | Type | Required | Description |
|---|---|---|---|
| `description` | string | Yes | Role, personality, tone, communication style. Becomes the agent's base system prompt. |
| `firstName` | string | No | First name. |
| `lastName` | string | No | Last name. |
| `pictureUrl` | string | No | Publicly reachable image URL used to generate the avatar (the `v1` input). |
| `videoUrl` | string | No | Reference video of a person speaking — the `v2` input. Produces the best lip sync and expressions. |
| `version` | string | No | Avatar model: `v1` (default) or `v2`. See below. |
| `gender` | string | No | `male`, `female`, or `nonBinary`. |
| `ethnicity` | string | No | A value from `GET /public/companions/ethnicities`. |
| `tags` | object | No | String key-value labels. |

A `headline` (short tagline, e.g. "Senior Tech Support Specialist") is set after creation with `PATCH /public/companions/{companionId}`.

### Avatar model — v1 vs v2

`version` picks the avatar rendering model:

- **`v1`** (default) — generated from a still image (`pictureUrl`, or auto-generated from the description). Fast, good quality.
- **`v2`** — higher quality with the best lip sync, natural expressions, and cleaner facial hair. Give it a `videoUrl` (a reference video) for the best result, though it also accepts a `pictureUrl`. v2 generation can take significantly longer (up to several hours). **v2 must be enabled for your organization first** — until then, creating a v2 persona fails with `400` and `CompanionV2NotEnabled`, and sessions with an existing v2 persona run on v1. Contact Napster with your organization ID (no extra charge).

Use v2 for customer-facing avatars where realism matters; v1 when speed is more important. For the full comparison, check the docs (`building-your-omniagent/avatar-models`).

<Callout type="info">
Building a persona of a **real person** — their actual likeness and voice? That's a **digital twin**, a different creation path. See [[create-digital-twin]].
</Callout>

### Image hosting

`pictureUrl` is optional. If you omit it, the system generates an avatar for you from the persona's `description`, `gender`, and `ethnicity`. Provide one only when you want a specific look.

When you do provide it, `pictureUrl` must be **publicly reachable over HTTPS** — the API fetches it to generate the avatar. A `localhost` URL, a signed URL that expires, or anything behind auth will fail generation. Host the image on a CDN, object storage with public read, or any static host. For the best result, use a **16:9** image of the person **looking straight into the camera, framed from roughly the waist up**, well-lit.

To get valid `ethnicity` values:

```bash
curl https://napster-api.napster.com/public/companions/ethnicities \
  -H "X-Api-Key: $NAPSTER_API_KEY"
```

## Status lifecycle — custom personas only

A custom persona's avatar is generated asynchronously. Fetch the persona and watch its status:

```bash
curl https://napster-api.napster.com/public/companions/comp_abc123 \
  -H "X-Api-Key: $NAPSTER_API_KEY"
```

The status moves through: `pending` → `avatarGenerationCompleted` → `completed`, or ends at `failed` if generation fails. Generation can take several minutes (allow up to ~15). Catalog personas skip this — they are usable immediately.

You can attach the persona to an agent right away, but everything else waits for **`completed`**: until then, opening a session returns `400 CompanionNotReady`, and editing or deleting the persona returns `400 CompanionNotCompleted`. A quick poll loop (stops at `completed` or `failed`):

```bash
while :; do
  s=$(curl -s https://napster-api.napster.com/public/companions/comp_abc123 \
        -H "X-Api-Key: $NAPSTER_API_KEY" | python3 -c "import sys,json;print(json.load(sys.stdin).get('status',''))")
  echo "status: $s"; case "$s" in completed|failed) break;; esac; sleep 20
done
```

In production, prefer a webhook to polling. If the project has a webhook subscribed to `companion.updated`, it receives the companion on every status change: `avatarGenerationCompleted`, then `completed`. Act on `completed`. See [[monitor-sessions]].

### v2 personas: v1 first, v2 later

A v2 persona is generated in two passes. It reaches `completed` with `versions: ["v1"]` within minutes, and its sessions run on v1. The v2 avatar arrives later (it can take hours), and `v2` joins `versions` when it's ready; `status` stays `completed`. Don't read `["v1"]` at `completed` as a failed v2.

To follow each model, read `versionStates` on the persona:

```json response="GET /public/companions/{companionId}"
{
  "status": "completed",
  "versions": ["v1"],
  "versionStates": [
    { "version": "v1", "status": "completed", "updatedAt": 1797470879 },
    { "version": "v2", "status": "pending", "updatedAt": 1797470862 }
  ]
}
```

Each entry's `status` is `pending`, `completed`, or `failed`. A failed entry adds `error` with a `code`: `sourceDownloadFailed`, `noFaceDetected`, `noAudioTrack`, or `generationFailed`. A v1 persona has only a `v1` entry.

A webhook subscribed to `companion.updated` gets one more event when v2 is ready, with `v2` in `versions`. The payload doesn't carry `versionStates`, so fetch the persona to see whether v2 is still `pending` or has `failed`.

## Common errors

| Symptom | Likely cause | Fix |
|---|---|---|
| `400` on create | Missing `description` | `description` is required |
| `400` on `ethnicity` | Unsupported value | Use a value from `/public/companions/ethnicities` |
| `400 CompanionV2NotEnabled` | `"version": "v2"` but v2 isn't enabled for the org | Request v2 enablement from Napster, or use `v1` |
| `403 InactiveSubscription` on create, update or delete | The organization is out of credits | Add credits. Reads keep working |
| Avatar looks wrong | Low-quality source image | Use a 16:9, well-lit image; person looking into the camera, waist up |

## Next steps

- Build a persona from a **real person** (likeness + voice): [[create-digital-twin]].
- Assemble a deployable agent from this persona: [[create-agent]].
- Add actions the agent can take: [[create-tool]].
- Ground it in your content: [[add-knowledge]].
- Persona issues in depth: [[troubleshoot-omniagent]] § Persona lifecycle.
