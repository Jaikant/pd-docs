---
title: 'Website UI'
hide_table_of_contents: false
---

import CreationResponse from './_creation-response.mdx';
import InputSchema from './_input-schema.mdx';

The external API supports Website UI tools on agent Skills only.

Describe the payload sent to your website with [`inputSchema`](#describing-inputs-with-inputschema). This field is required for Website UI tools. Send it with the [common tool fields](../tools#add-a-tool-to-a-skill).

```json
{
  "type": "website_payload",
  "toolDisplayName": "Show product",
  "toolDescription": "Show the product selected by the visitor.",
  "inputSchema": {
    "type": "object",
    "properties": {
      "productId": {
        "type": "string",
        "description": "The ID of the product the visitor selected."
      }
    },
    "required": ["productId"]
  }
}
```

## Describing inputs with `inputSchema`

<InputSchema />

## Tool creation response

<CreationResponse />

## Manage a saved tool

### Get a saved tool

```http
GET /v1/tools/{toolId}
```

[Get a tool by ID](../tools#get-a-tool-by-id) returns the saved JSON schema for the payload sent to your website.

```json
{
  "data": {
    "id": "cmp0ss8n40005wlwnh9wi6u94",
    "type": "website_payload",
    "toolDisplayName": "Show product",
    "toolName": "show_product",
    "toolDescription": "Display the selected product.",
    "skillId": "cmp0ss8n40005wlwnh9wi6u90",
    "agentIds": [
      "cmp0ss8n40005wlwnh9wi6u91"
    ],
    "mcpServerIds": [],
    "inputSchema": {
      "type": "object",
      "properties": {
        "productId": {
          "type": "string",
          "description": "The selected product ID."
        }
      },
      "required": [
        "productId"
      ]
    }
  }
}
```

### Update a saved tool

Use the ID from the creation response to [update the configuration](../tools#update-a-tool) or [delete the tool](../tools#delete-a-tool).

Send at least one supported field. Omitted fields keep their saved values. Each supplied array or input schema replaces that entire field.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `toolDisplayName` | String | No | Nonblank display label, up to 128 characters. |
| `toolDescription` | String | No | Nonblank assistant-use description. |
| `inputSchema` | Object | No | Complete replacement payload schema. |

This example creates a Website UI tool and patches its description. It uses `jq` to read the creation response.

```bash
tools="https://app.predictabledialogs.com/v1/agents/$AGENT_ID/skills/$SKILL_ID/tools"
headers=(-H "Authorization: Bearer $PD_ACCESS_TOKEN" -H "Content-Type: application/json")
body='{"type":"website_payload","toolDisplayName":"Show product","toolDescription":"Show a product.","inputSchema":{"type":"object","properties":{"sku":{"type":"string","description":"Product SKU"}},"required":["sku"]}}'

# Create the tool.
curl --fail -sS -X POST "${headers[@]}" -d "$body" "$tools" -o created-tool.json

# Read the tool ID from the creation response.
tool_id=$(jq -er '.data.id' created-tool.json)

# Update the tool's description.
updated='{"toolDescription":"Show the product selected by the visitor."}'
curl --fail -sS -X PATCH "${headers[@]}" -d "$updated" "$tools/$tool_id"
```
