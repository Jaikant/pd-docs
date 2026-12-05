---
title: 'Skills'
hide_table_of_contents: false
---

A Skill gives an agent instructions for its task. The agent uses its bound AI resource for the model and base instructions. The runtime adds the Skill's Markdown to those instructions.

## Create a Skill

```http
POST https://app.predictabledialogs.com/v1/skills
```

Creates a Skill and attaches it to the specified agent. The runtime uses it as the default Skill for a new chat turn.

For a complete setup:

1. [Create an agent](./agents#create-agent) with `POST /v1/agents`. Save the returned `data.id`.
2. [Create an AI resource](./ai-resources#create-ai-resource) with `POST /v1/ai`, then [attach it to the agent](./ai-resources#attach-ai-resource-to-agent).
3. Create the Skill using the agent's `data.id`. You can also create the Skill before attaching the AI resource.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `agentId` | string | Yes | The agent's `data.id` from the Agents API. |
| `skillMarkdown` | string | Yes | Nonblank Markdown instructions, up to 20,000 characters. |

### Example request

```bash
curl -X POST https://app.predictabledialogs.com/v1/skills \
  -H "Authorization: Bearer $PD_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "agentId": "cmp0ss8n40005wlwnh9wi6u99",
    "skillMarkdown": "## Support\nAsk for the order number before helping with order status."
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
    "skillMarkdown": "## Support\nAsk for the order number before helping with order status."
  }
}
```

| Status | Meaning |
| --- | --- |
| `400` | The agent ID or Skill Markdown is invalid. |
| `401` | The bearer token is missing or invalid. |
| `403` | The delegated OAuth token lacks the `pd:write` scope. |
| `404` | The agent could not be found in the token's organization. |
| `409` | The agent already has an enabled required Skill. The existing Skill is preserved. |
| `429` | The request exceeded the rate limit. |

Once you have a Skill ID, you can [add a tool to the Skill](./tools#add-a-tool-to-a-skill).
