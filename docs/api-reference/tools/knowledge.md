---
title: 'Knowledge'
hide_table_of_contents: false
---

import CreationResponse from './_creation-response.mdx';

Knowledge tools (`type: "file_search"`) let the agent search your documents. You can add one in two ways.

- **Existing vector stores.** Send their IDs in a JSON body to the [tool creation endpoint](../tools#add-a-tool-to-a-skill).
- **Uploaded files.** Send a multipart request to the upload endpoint. Predictable Dialogs creates the vector store and Knowledge tool for you.

## From existing vector stores

Supply one to twenty distinct Predictable Dialogs vector store IDs from your organization.

```json
{
  "type": "file_search",
  "label": "Returns policy",
  "assistantUseDescription": "Search the policy when a visitor asks about returns.",
  "vectorStoreIds": ["cmp0ss8n40005wlwnh9wi6u99"]
}
```

## From uploaded files

```http
POST /v1/agents/{agentId}/skills/{skillId}/tools/knowledge/uploads
```

Send a multipart request with a `name` of up to 128 characters, an optional `assistantUseDescription`, an `apiRequestKey`, and one to twenty `files` of up to 20 MiB each. The name labels the store and the tool. The upload uses the agent's bound organization-owned OpenAI key when available. Agents using platform credentials, a non-OpenAI resource, or no AI resource use the platform OpenAI key.

```bash
curl -X POST "https://app.predictabledialogs.com/v1/agents/${AGENT_ID}/skills/${SKILL_ID}/tools/knowledge/uploads" \
  -H "Authorization: Bearer $PD_ACCESS_TOKEN" \
  -F "apiRequestKey=returns-policy-upload-001" \
  -F "name=Returns policy" \
  -F "files=@returns-policy.txt"
```

Use a distinct `apiRequestKey` for each upload. Keys can contain letters, digits, periods, underscores, and hyphens and be up to 128 characters long. Retry the same upload with the same key within five minutes of a successful request to receive the original response. Uploaded files can still be indexing when the API returns.

To call this endpoint from an MCP tool, see [Send a multipart form](./api-action#send-a-multipart-form).

## Tool creation response

<CreationResponse />
