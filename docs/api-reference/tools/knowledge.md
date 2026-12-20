---
title: 'Knowledge'
hide_table_of_contents: false
---

import CreationResponse from './_creation-response.mdx';

Knowledge tools (`type: "file_search"`) let an agent or MCP client search your documents.

To create a Knowledge tool, upload one or more files in a multipart request.

```http
POST /v1/agents/{agentId}/skills/{skillId}/tools/knowledge/uploads
POST /v1/mcp-servers/{serverId}/tools/knowledge/uploads
```

Send the following fields in a `multipart/form-data` request.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `toolDisplayName` | String | Yes | Nonblank display label, up to 128 characters. |
| `toolDescription` | String | No | Tells the agent when to use the Knowledge tool. If supplied, it must be nonblank. |
| `apiRequestKey` | String | Yes | Identifies the upload so you can retry it without creating another tool. Use a unique key for each new upload. The key must be 1 to 128 characters and may contain letters, digits, periods, underscores, and hyphens. |
| `files` | File | Yes | The documents the agent will search. Send 1 to 20 files as separate parts named `files`, with a maximum of 20 MiB per file. |


```bash
curl -X POST "https://app.predictabledialogs.com/v1/agents/${AGENT_ID}/skills/${SKILL_ID}/tools/knowledge/uploads" \
  -H "Authorization: Bearer $PD_ACCESS_TOKEN" \
  -F "apiRequestKey=returns-policy-upload-001" \
  -F "toolDisplayName=Returns policy" \
  -F "files=@returns-policy.txt"
```

For a server upload, use `https://app.predictabledialogs.com/v1/mcp-servers/${SERVER_ID}/tools/knowledge/uploads` with the same form fields. New MCP uploads use the platform OpenAI key.

Retry the same upload at the same URL with the same `apiRequestKey` within five minutes of a successful request to receive the original response. Uploaded files can still be indexing when the API returns.

To call this endpoint from an MCP tool, see [Send a multipart form](./api-action#send-a-multipart-form).

## Tool creation response

<CreationResponse />

## Manage a saved tool

### Get a saved tool

```http
GET /v1/tools/{toolId}
```

[Get a tool by ID](../tools#get-a-tool-by-id) returns all files in the tool in a single response, newest first. An empty tool returns `files: []`.

```json
{
  "data": {
    "id": "cmp0ss8n40005wlwnh9wi6u95",
    "type": "file_search",
    "toolName": "returns",
    "toolDisplayName": "returns",
    "toolDescription": "Answer questions about returns.",
    "agentIds": [],
    "mcpServerIds": [
      "cmp0ss8n40005wlwnh9wi6u98"
    ],
    "files": [
      {
        "id": "cmp0ss8n40005wlwnh9wi6u93",
        "filename": "returns-policy.pdf",
        "mimeType": "application/pdf",
        "status": "COMPLETED",
        "usageBytes": 24576,
        "createdAt": "2026-12-15T09:00:00.000Z"
      }
    ]
  }
}
```

Use a file’s `id` to [remove it](#remove-files-from-a-saved-tool). For paginated results and indexing status descriptions, see [List files in a saved tool](#list-files-in-a-saved-tool).

### Update the tool name and description

```http
PATCH /v1/agents/{agentId}/skills/{skillId}/tools/{toolId}
PATCH /v1/mcp-servers/{serverId}/tools/{toolId}
```

Use the path for the Skill or server and `data.id` from creation as `toolId`. Send either field or both. An omitted field keeps its saved value.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `toolDisplayName` | String | No | Nonblank display label, up to 128 characters. |
| `toolDescription` | String | No | Nonblank description of when the agent should use the tool. |

Supply at least one field. The API returns `400` if you include any other fields.

To change only the display label, send `{"toolDisplayName":"Refund policy"}`. To change only the description, send `{"toolDescription":"Search the policy for refund questions."}`.

To remove it, see [Delete a tool](../tools#delete-a-tool).

### Add files to a saved tool

```http
POST /v1/agents/{agentId}/skills/{skillId}/tools/{toolId}/files
POST /v1/mcp-servers/{serverId}/tools/{toolId}/files
```

Send the following fields in a `multipart/form-data` request.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `apiRequestKey` | String | Yes | Identifies the upload so you can retry it without appending the files again. Use a unique key for each new upload. The key must be 1 to 128 characters and may contain letters, digits, periods, underscores, and hyphens. |
| `files` | File | Yes | Send 1 to 20 files as separate parts named `files`, with a maximum of 20 MiB per file. |

Use the tool ID from the creation response.

```bash
curl --fail -sS -X POST "https://app.predictabledialogs.com/v1/agents/${AGENT_ID}/skills/${SKILL_ID}/tools/${TOOL_ID}/files" \
  -H "Authorization: Bearer $PD_ACCESS_TOKEN" \
  -F "apiRequestKey=returns-policy-append-001" \
  -F "files=@holiday-returns.txt"
```

Success returns `201 Created` with `{"ok":true}`. Indexing may still be in progress. Once indexing finishes, other tools that share this knowledge can also search the new files.

Retry the same upload with the same `apiRequestKey` within five minutes of success to receive the original response. The API returns `400` with `No knowledge found for this tool.` if the tool has no connected knowledge, and `404` if the tool is unavailable on the specified Skill or MCP server.

### List files in a saved tool

```http
GET /v1/agents/{agentId}/skills/{skillId}/tools/{toolId}/files
GET /v1/mcp-servers/{serverId}/tools/{toolId}/files
```

Use the tool ID from creation or [List tools](../tools#list-tools). This endpoint lists all files in the tool, including files still being indexed.

| Query parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `skip` | Integer | No | Number of records to skip, from 0 to 10,000. Defaults to 0. |
| `take` | Integer | No | Files per request, from 1 to 100. Defaults to 30. |

```bash
curl --fail -sS "https://app.predictabledialogs.com/v1/agents/${AGENT_ID}/skills/${SKILL_ID}/tools/${TOOL_ID}/files?skip=0&take=20" \
  -H "Authorization: Bearer $PD_ACCESS_TOKEN"
```

A successful request returns `200 OK` with the newest files first. While `hasMore` is true, increase `skip` by `take` for the next request. An empty page returns an empty `data` array.

```json
{
  "skip": 0,
  "take": 20,
  "hasMore": false,
  "data": [
    {
      "id": "cmp0ss8n40005wlwnh9wi6u99",
      "filename": "returns-policy.pdf",
      "mimeType": "application/pdf",
      "status": "COMPLETED",
      "usageBytes": 24576,
      "createdAt": "2026-12-15T09:00:00.000Z"
    }
  ]
}
```

Use each file's `id` for removal. Indexing status can be `PENDING`, `PROCESSING`, `COMPLETED`, `FAILED` or `CANCELLED`. `usageBytes` measures indexed storage usage and can differ from the original file size. The `filename`, `mimeType` and `usageBytes` fields can be `null` when unavailable.

### Remove files from a saved tool

```http
DELETE /v1/agents/{agentId}/skills/{skillId}/tools/{toolId}/files
DELETE /v1/mcp-servers/{serverId}/tools/{toolId}/files
```

:::warning Shared files
**Every tool and assistant sharing a removed file loses access to it.** Removing the last file leaves the Knowledge tool intact.
:::

Send a JSON body, even when removing just one file.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `fileIds` | String array | Yes | 1 to 20 distinct file IDs from [List files in a saved tool](#list-files-in-a-saved-tool). |

To remove one file from a tool on a Skill, send an array with one ID.

```bash
curl --fail -sS -X DELETE "https://app.predictabledialogs.com/v1/agents/${AGENT_ID}/skills/${SKILL_ID}/tools/${TOOL_ID}/files" \
  -H "Authorization: Bearer $PD_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"fileIds":["cmp0ss8n40005wlwnh9wi6u99"]}'
```

To remove multiple files from a tool on an MCP server, include all IDs in the same array.

```bash
curl --fail -sS -X DELETE "https://app.predictabledialogs.com/v1/mcp-servers/${SERVER_ID}/tools/${TOOL_ID}/files" \
  -H "Authorization: Bearer $PD_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"fileIds":["cmp0ss8n40005wlwnh9wi6u99","cmp0ss8n40005wlwnh9wi6u98"]}'
```

The API checks every ID before removing any files. If any file is missing or unavailable on this tool, the request returns `404` and no files are removed.

Once processing starts, check `ok` in the `200 OK` response. When all files are removed, `ok` is true and `failedFileIds` is empty. If some removals fail, successful removals still take effect. Retry only the IDs in `failedFileIds`.

```json
{
  "ok": false,
  "removedFileIds": ["cmp0ss8n40005wlwnh9wi6u99"],
  "failedFileIds": ["cmp0ss8n40005wlwnh9wi6u98"]
}
```

Predictable Dialogs deletes the local record for each removed file and attempts to delete the file from OpenAI.

#### Errors when listing or removing files

| Status | Meaning |
| --- | --- |
| `400` | Invalid pagination, malformed ID, non-Knowledge tool, or missing, empty, duplicate or excessive file IDs. |
| `401` | Missing or invalid credentials. |
| `403` | Insufficient permissions. |
| `404` | The tool is unavailable on the specified Skill or MCP server, or a requested file is unavailable on the tool. |
| `429` | Rate limit exceeded. |

### What happens to stored files when you delete a Knowledge tool

Removing a Knowledge tool from one Skill or server preserves the tool and files wherever it is still attached. For example, if a Skill and a server share a tool, deleting the server leaves the Skill's tool intact.

After the last attachment is removed, Predictable Dialogs keeps files shared with other tools or assistants. See [Delete a tool](../tools#delete-a-tool) for details.
