---
title: 'Website UI'
hide_table_of_contents: false
---

import CreationResponse from './_creation-response.mdx';
import InputSchema from './_input-schema.mdx';

Describe the payload sent to your website with [`inputSchema`](#describing-inputs-with-inputschema). This field is required for Website UI tools. Send it with the [common tool fields](../tools#add-a-tool-to-a-skill).

```json
{
  "type": "website_payload",
  "label": "Show product",
  "assistantUseDescription": "Show the product selected by the visitor.",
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
