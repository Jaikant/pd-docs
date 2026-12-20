---
title: 'Agents'
hide_table_of_contents: false
---

Use these endpoints to create and manage agents.

Creating an agent also creates and attaches an [AI resource](./ai-resources) and a primary [skill](./skills). The two sets of instructions work together.

- **Personality** (`agentInstructions`) defines who the chatbot is and how it speaks. These instructions live on the AI resource.
- **Behaviour** (`skillInstructions`) defines what the chatbot does. These live on a skill and describe tasks, steps and rules for the default skill.

All endpoints require:

- `Authorization: Bearer $PD_ACCESS_TOKEN`

## Get Agents

```
GET https://app.predictabledialogs.com/v1/agents
```

Returns a page of agents available to your access token, including their `id` and `skillIds`. The `skillIds` array includes skills attached to the agent. Agents without attached skills return an empty array.

Use the optional `name` query parameter to search by agent name. The search matches any part of the name regardless of capitalization and trims surrounding whitespace. For example, `name=website` matches “My Website Chatbot”. Each matching agent appears once. If there are no matches, the response returns `200 OK` with an empty `data` array. Omit `name` to list all agents. A blank or repeated `name` returns `400 Bad Request`.

When you search by `name`, each result includes `aiResourceId` and `agentInstructions`, as described in [Get Agent](#get-agent). Each result with exactly one attached skill also includes `skillInstructions`. If you omit `name`, the response omits all three fields, even when you use `skip` or `take`.

### Example Request

```bash
curl --get https://app.predictabledialogs.com/v1/agents \
  -H "Authorization: Bearer $PD_ACCESS_TOKEN" \
  --data-urlencode "name=website"
```

### Returns

```json
{
  "skip": 0,
  "take": 30,
  "hasMore": false,
  "data": [
    {
      "id": "cmabc123agent",
      "webId": "cluut0qmh0306ltbnrmpktciw",
      "name": "My Website Chatbot",
      "aiResourceId": "cmabc123resource",
      "agentInstructions": "You are a friendly shopping assistant. Use plain language.",
      "skillIds": ["cmp0ws9yx000iwqpfq37mts20"],
      "skillInstructions": "Ask for the order number before checking order status.",
      "createdAt": "2026-05-02T10:00:00.000Z",
      "updatedAt": "2026-05-02T10:00:00.000Z",
      "isPublic": false,
      "publicSlug": null
    }
  ]
}
```

## Create Agent

```
POST https://app.predictabledialogs.com/v1/agents
```

This request creates the agent using platform defaults and adds a default primary skill. For a custom model and API key, [create a separate AI resource](./ai-resources#create-ai-resource) and [attach it](./ai-resources#attach-ai-resource-to-agent) to replace the default.

### Request Body

All three fields are required. Use `""` for either or both to start with empty instructions.

| Field | Type | Description |
| --- | --- | --- |
| `name` | string | Nonblank agent display name. |
| `agentInstructions` | string | Personality, tone and communication style. |
| `skillInstructions` | string | Behaviour and task rules in Markdown, up to 20,000 characters. Whitespace alone is invalid. |

### Example Request

```bash
curl -X POST https://app.predictabledialogs.com/v1/agents \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $PD_ACCESS_TOKEN" \
  -d '{
    "name": "Order Support",
    "agentInstructions": "You are a patient support assistant. Use short, friendly sentences.",
    "skillInstructions": "## Order tracking\nAsk for the order number before checking order status."
  }'
```

### Start with empty instructions

You can [update the instructions](#update-agent) later.

```bash
curl -X POST https://app.predictabledialogs.com/v1/agents \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $PD_ACCESS_TOKEN" \
  -d '{"name":"Order Support","agentInstructions":"","skillInstructions":""}'
```

### Returns

`201 Created` returns the same fields as [Get Agent](#get-agent). Use `data.skillIds[0]` to [add a tool](./tools#add-a-tool-to-a-skill) to the primary skill.

```json
{
  "data": {
    "id": "cmp0ss8n40005wlwnh9wi6u99",
    "webId": "cluut0qmh0306ltbnrmpktciw",
    "name": "Order Support",
    "aiResourceId": "cmabc123resource",
    "agentInstructions": "You are a patient support assistant. Use short, friendly sentences.",
    "skillIds": ["cmp0ws9yx000iwqpfq37mts20"],
    "skillInstructions": "## Order tracking\nAsk for the order number before checking order status.",
    "createdAt": "2026-05-02T10:00:00.000Z",
    "updatedAt": "2026-05-02T10:00:00.000Z",
    "isPublic": false,
    "publicSlug": null
  }
}
```

### Errors and recovery

Missing, null or non-string fields, a blank name or invalid skill instructions return `400 Bad Request` before creation.

If agent creation fails, the API returns `500 Internal Server Error` with the message `Failed to create agent.`

If the agent was created but setup failed, the `500` response includes its `agentId`. The agent remains in your dashboard with any resources created during setup.

```json
{
  "statusCode": 500,
  "message": "Agent was created but setup could not be completed.",
  "agentId": "cmp0ss8n40005wlwnh9wi6u99"
}
```

Use `agentId` to [inspect the agent](#get-agent). To start over, delete the incomplete agent in the dashboard or [through the API](#delete-agent) before retrying. Repeating the POST creates a separate agent.

## Get Agent

```
GET https://app.predictabledialogs.com/v1/agents/{agentId}
```

Gets a single agent by `agentId`. The response always includes `skillIds`, an array of attached skill IDs. The array is empty if the agent has no skills.

When `skillIds` has exactly one entry, `skillInstructions` contains that skill’s Markdown instructions, including `""` if cleared. With zero or multiple skills, the response omits `skillInstructions`.

The response includes two fields from the agent’s active [AI resource](./ai-resources).

- `aiResourceId` is the ID of the connected AI resource.
- `agentInstructions` contains the instructions stored on that resource. It can be `null` if no instructions are set.

Both fields are `null` if the agent has no connected AI resource or the active resource cannot be identified.

### Example Request

```bash
curl https://app.predictabledialogs.com/v1/agents/cmabc123agent \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $PD_ACCESS_TOKEN"
```

### Returns

```json
{
  "data": {
    "id": "cmabc123agent",
    "webId": "cluut0qmh0306ltbnrmpktciw",
    "name": "My Website Chatbot",
    "aiResourceId": "cmabc123resource",
    "agentInstructions": "You are a friendly shopping assistant. Use plain language.",
    "skillIds": ["cmp0ws9yx000iwqpfq37mts20"],
    "skillInstructions": "Ask for the order number before checking order status.",
    "createdAt": "2026-05-02T10:00:00.000Z",
    "updatedAt": "2026-05-02T10:00:00.000Z",
    "isPublic": false,
    "publicSlug": null
  }
}
```

## Update Agent

```
PATCH https://app.predictabledialogs.com/v1/agents/{agentId}
```

Update the display name, agent instructions, and skill instructions in any combination. Omitted fields stay unchanged. If an update fails validation, none of the requested changes are saved.

### Request Body

```json
{
  "name": "Updated Agent Name",
  "agentInstructions": "You are a patient support assistant. Use short, friendly sentences.",
  "skillInstructions": "Ask for the order number and shipping ZIP code before checking order status."
}
```

- `name` (optional) must be a non-empty string.
- `agentInstructions` (optional) must be a string. It updates the connected AI resource. Send `""` to clear its instructions.
- `skillInstructions` (optional) replaces the complete Markdown instructions of the agent’s sole attached skill. This is the same field as `skillInstructions` in the [Skills API](./skills). Send a string of up to 20,000 characters or `""` to clear it. Whitespace-only strings are invalid.

You can rename an agent or update its skill instructions without connecting an AI resource.

| When | HTTP status | Message |
| --- | --- | --- |
| You send `skillInstructions` and the agent has zero or multiple skills | `400 Bad Request` | `Do not know which skill instruction to update` |
| You send `agentInstructions` without an active AI resource | `400 Bad Request` | `AI resource not connected to agent` |

### Update Display Name Only

```bash
curl -X PATCH https://app.predictabledialogs.com/v1/agents/cmabc123agent \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $PD_ACCESS_TOKEN" \
  -d '{
    "name": "Updated Agent Name"
  }'
```

### Update Agent Instructions Only

```bash
curl -X PATCH https://app.predictabledialogs.com/v1/agents/cmabc123agent \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $PD_ACCESS_TOKEN" \
  -d '{
    "agentInstructions": "You are a patient support assistant. Use short, friendly sentences."
  }'
```

### Update Skill Instructions Only

```bash
curl -X PATCH https://app.predictabledialogs.com/v1/agents/cmabc123agent \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $PD_ACCESS_TOKEN" \
  -d '{
    "skillInstructions": "Ask for the order number and shipping ZIP code before checking order status."
  }'
```

### Update Display Name and Agent Instructions

```bash
curl -X PATCH https://app.predictabledialogs.com/v1/agents/cmabc123agent \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $PD_ACCESS_TOKEN" \
  -d '{
    "name": "Updated Agent Name",
    "agentInstructions": "You are a patient support assistant. Use short, friendly sentences."
  }'
```

### Update Display Name and Skill Instructions

```bash
curl -X PATCH https://app.predictabledialogs.com/v1/agents/cmabc123agent \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $PD_ACCESS_TOKEN" \
  -d '{
    "name": "Updated Agent Name",
    "skillInstructions": "Ask for the order number and shipping ZIP code before checking order status."
  }'
```

### Update Agent and Skill Instructions

```bash
curl -X PATCH https://app.predictabledialogs.com/v1/agents/cmabc123agent \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $PD_ACCESS_TOKEN" \
  -d '{
    "agentInstructions": "You are a patient support assistant. Use short, friendly sentences.",
    "skillInstructions": "Ask for the order number and shipping ZIP code before checking order status."
  }'
```

### Update Display Name, Agent Instructions and Skill Instructions

```bash
curl -X PATCH https://app.predictabledialogs.com/v1/agents/cmabc123agent \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $PD_ACCESS_TOKEN" \
  -d '{
    "name": "Updated Agent Name",
    "agentInstructions": "You are a patient support assistant. Use short, friendly sentences.",
    "skillInstructions": "Ask for the order number and shipping ZIP code before checking order status."
  }'
```

## Delete Agent

```
DELETE https://app.predictabledialogs.com/v1/agents/{agentId}
```

Deletes an agent.

### Example Request

```bash
curl -X DELETE https://app.predictabledialogs.com/v1/agents/cmabc123agent \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $PD_ACCESS_TOKEN"
```

### Returns

```json
{
  "ok": true
}
```
