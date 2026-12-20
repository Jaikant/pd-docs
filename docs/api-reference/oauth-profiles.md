---
title: 'OAuth profiles'
hide_table_of_contents: false
---

## List OAuth profiles

```http
GET /v1/oauth-profiles
```

List all OAuth profiles in your account, including profiles that have no linked MCP servers. Use a profile’s `id` as `auth.oauthProfileId` when [creating or updating an API Action](./tools/api-action#use-oauth-on-an-mcp-server).

| Query parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `skip` | Integer | No | Number of records to skip, from 0 to 10,000. Defaults to 0. |
| `take` | Integer | No | Profiles per request, from 1 to 100. Defaults to 30. |

### Example request

```bash
curl -fsS "https://app.predictabledialogs.com/v1/oauth-profiles?skip=0&take=20" \
  -H "Authorization: Bearer $PD_ACCESS_TOKEN"
```

### Response

Returns `200 OK` with one entry per profile. While `hasMore` is true, increase `skip` by `take` for the next request. An empty page returns `data: []`.

```json
{
  "skip": 0,
  "take": 20,
  "hasMore": false,
  "data": [
    {
      "id": "cmp0ss8n40005wlwnh9wi6u93",
      "name": "https://login.example.com",
      "allowedOrigins": ["https://api.example.com"],
      "mcpServerIds": ["cmp0ss8n40005wlwnh9wi6u99"]
    }
  ]
}
```

| Field | Type | Description |
| --- | --- | --- |
| `id` | String | Unique ID to use as `oauthProfileId`. |
| `name` | String | Provider display name. Multiple profiles can have the same name. |
| `allowedOrigins` | String array | Destination API origins the profile allows. Each origin includes the scheme, host and any nondefault port. |
| `mcpServerIds` | String array | IDs of linked MCP servers. An empty array means the profile has no server links. |

### Choose a profile for an API Action

1. [Find your MCP server](./mcp-servers#list-servers) and confirm that its `access` is `OAUTH`.
2. Choose a profile whose `mcpServerIds` includes the server ID and whose `allowedOrigins` includes the destination URL’s origin. For example, `https://api.example.com/orders` requires `https://api.example.com`.
3. Copy the profile’s `id` into `auth.oauthProfileId`. For an action shared across servers, the same profile must be linked to every server.

If no profile matches, use [Access in the dashboard](/docs/mcp-servers/access#advanced-oauth) to create or link a profile. The external API lists profiles without exposing client secrets or tokens. Manage profiles in the dashboard.

| Status | Meaning |
| --- | --- |
| `400` | Invalid pagination. |
| `401` | Missing or invalid access token. |
| `403` | The token does not grant permission to list profiles. |
| `429` | Rate limit exceeded. |
