---
title: 'Skills'
hide_table_of_contents: false
---

A skill defines the chatbot’s **behaviour** through skill instructions. The runtime combines them with the **personality** stored on the agent’s AI resource called agent Instructions.

[Create Agent](./agents#create-agent) already creates the primary skill, even when `skillInstructions` is `""`. 


## Create a Skill

```http
POST https://app.predictabledialogs.com/v1/skills
```

Creates a Skill and attaches it to the specified agent. The runtime uses it as the default Skill for a new chat turn.

Use this endpoint for an existing agent without an enabled required skill. If the agent already has one, this request returns `409 Conflict`. You can create a skill before attaching an AI resource.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `agentId` | string | Yes | The agent's `data.id` from the Agents API. |
| `skillInstructions` | string | Yes | Markdown up to 20,000 characters or `""`. Whitespace alone is invalid. |

### Example request

```bash
curl -X POST https://app.predictabledialogs.com/v1/skills \
  -H "Authorization: Bearer $PD_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "agentId": "cmp0ss8n40005wlwnh9wi6u99",
    "skillInstructions": "## Support\nAsk for the order number before helping with order status."
  }'
```

### Response

Returns `201 Created` with the new Skill and its generated name.

```json
{
  "data": {
    "id": "cmp0ws9yx000iwqpfq37mts20",
    "agentId": "cmp0ss8n40005wlwnh9wi6u99",
    "name": "My-Website-Chatbot-primary-skill",
    "skillInstructions": "## Support\nAsk for the order number before helping with order status."
  }
}
```

| Status | Meaning |
| --- | --- |
| `400` | The request contains an invalid agent ID or invalid skill instructions. |
| `401` | The bearer token is missing or invalid. |
| `403` | The token does not grant permission for this operation. |
| `404` | The agent could not be found in your account. |
| `409` | The agent already has an enabled required Skill. The existing Skill is preserved. |
| `429` | The request exceeded the rate limit. |

`data.id` is the `skillId` to [update the instructions](#update-skill-instructions) or [add a tool to the Skill](./tools#add-a-tool-to-a-skill).

## Update Skill instructions

```http
PATCH https://app.predictabledialogs.com/v1/skills/{skillId}
```

Send the complete Markdown you want the Skill to use. The new instructions replace the previous text. Attached tools, the AI resource, and the Skill's enabled status stay the same.

To find the IDs for an existing Skill, [list your agents](./agents#get-agents) with `GET /v1/agents`. Use the agent's `id` as `agentId` and choose the Skill's ID from that agent's `skillIds` array.

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `skillId` | Path | string | Yes | ID of the Skill to update. |
| `agentId` | JSON body | string | Yes | ID of the agent the Skill is attached to. |
| `skillInstructions` | JSON body | string | Yes | Complete Markdown up to 20,000 characters or `""` to clear it. Whitespace alone is invalid. |

### Example request

```bash
curl -X PATCH https://app.predictabledialogs.com/v1/skills/cmp0ws9yx000iwqpfq37mts20 \
  -H "Authorization: Bearer $PD_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "agentId": "cmp0ss8n40005wlwnh9wi6u99",
    "skillInstructions": "## Support\nAsk for the order number and shipping ZIP code before checking order status."
  }'
```

### Response

Returns `200 OK` with the updated Skill.

```json
{
  "data": {
    "id": "cmp0ws9yx000iwqpfq37mts20",
    "agentId": "cmp0ss8n40005wlwnh9wi6u99",
    "name": "My-Website-Chatbot-primary-skill",
    "skillInstructions": "## Support\nAsk for the order number and shipping ZIP code before checking order status."
  }
}
```

| Status | Meaning |
| --- | --- |
| `400` | An ID is invalid, or `skillInstructions` is missing, not a string, whitespace-only, or longer than 20,000 characters. |
| `401` | The bearer token is missing or invalid. |
| `403` | The token does not grant permission to update the Skill. |
| `404` | The agent or Skill could not be found in your account, or the Skill is not attached to that agent. |
| `429` | The request exceeded the rate limit. |
