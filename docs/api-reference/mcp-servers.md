---
title: 'MCP servers'
hide_table_of_contents: false
---

Manage MCP servers in your token's account. Use a [Predictable Dialogs access token](./authentication).

| Operation | Method | Path |
| --- | --- | --- |
| Create a server | POST | `/v1/mcp-servers` |
| [List servers or search by name](#list-servers) | GET | `/v1/mcp-servers` |
| Get server details | GET | `/v1/mcp-servers/{serverId}` |
| Update a server | PATCH | `/v1/mcp-servers/{serverId}` |
| Delete a server | DELETE | `/v1/mcp-servers/{serverId}` |
| [List tools on an MCP server](./tools#list-tools-on-an-mcp-server) | GET | `/v1/mcp-servers/{serverId}/tools` |
| [Create a tool](./tools#add-a-tool-to-a-skill) | POST | `/v1/mcp-servers/{serverId}/tools` |
| [Attach an existing tool](./tools#attach-an-existing-tool) | POST | `/v1/mcp-servers/{serverId}/tools/attach` |

Use the ID from the server’s tool list to [get a tool by ID](./tools#get-a-tool-by-id) and inspect its saved configuration. For Knowledge tools, see [Manage Knowledge files](./tools#manage-knowledge-files) to list, add or remove files.

## OAuth for API Actions

The server’s `access` setting controls how clients connect. An API Action’s `auth` setting controls how it calls the destination API. These can use different OAuth profiles.

On a server with `access` set to `OAUTH`, [list OAuth profiles](./oauth-profiles) with `GET /v1/oauth-profiles`. Choose a profile linked to the server that allows the destination origin, then [set the action’s authentication](./tools/api-action#use-oauth-on-an-mcp-server) to `mcp_oauth`. A new server’s default Predictable Dialogs profile allows calls to the Predictable Dialogs API.

## Create a server

```http
POST /v1/mcp-servers
```

| JSON field | Type | Required | Description |
| --- | --- | --- | --- |
| `title` | String | Yes | Nonblank display name, up to 128 characters. The API generates a unique endpoint from the title. |

```json
{ "title": "Order support" }
```

A new server starts enabled with Predictable Dialogs OAuth restricted to your account. The response is `201 Created`.

```json
{
  "data": {
    "id": "cmp0ss8n40005wlwnh9wi6u99",
    "title": "Order support",
    "enabled": true,
    "access": "OAUTH",
    "endpoint": "/mcp/order-support",
    "createdAt": "2026-12-14T09:00:00.000Z"
  }
}
```

Use `data.id` as `serverId` in management requests. The `endpoint` is the path MCP clients connect to. Add at least one enabled [tool](./tools) before connecting a client.

## List servers

```http
GET /v1/mcp-servers?skip=0&take=30
```

| Query parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | String | No | Search for any part of a server's `title`, ignoring capitalization and surrounding whitespace. |
| `skip` | Integer | No | Rows to skip, from 0 to 10,000. Defaults to 0. |
| `take` | Integer | No | Page size, from 1 to 100. Defaults to 30. |

Returns `200 OK` with matching servers in `data.items`, newest first. Omit `name` to list all servers in your account. While `data.hasMore` is true, keep the same search term and increase `skip` by `take` to fetch the next page.

### Search by name

For example, `name=support` matches both “Order support” and “Customer Support”. Each matching server appears separately, even if two servers have the same title.

```bash
curl --get https://app.predictabledialogs.com/v1/mcp-servers \
  -H "Authorization: Bearer $PD_ACCESS_TOKEN" \
  --data-urlencode "name=support"
```

```json
{
  "data": {
    "items": [
      {
        "id": "cmp0ss8n40005wlwnh9wi6u99",
        "title": "Order support",
        "enabled": true,
        "access": "OAUTH",
        "endpoint": "/mcp/order-support",
        "createdAt": "2026-12-14T09:00:00.000Z"
      }
    ],
    "hasMore": false
  }
}
```

Use the matching server's `id` as `serverId` to [get server details](#get-server-details). If no servers match, the API returns `200 OK` with an empty `data.items` array and `data.hasMore` set to `false`. A blank or repeated `name` returns `400 Bad Request`.

## Get server details

```http
GET /v1/mcp-servers/{serverId}
```

Returns `200 OK` with the same server fields as creation. Fetch [attached tool summaries](./tools#list-tools-on-an-mcp-server) separately.

## Update a server

```http
PATCH /v1/mcp-servers/{serverId}
```

Send at least one JSON field. Omitted fields keep their current values.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `title` | String | No | Nonblank display name, up to 128 characters. Renaming leaves the endpoint unchanged. |
| `enabled` | Boolean | No | Set to `false` to stop client access while keeping the server and its tools. |
| `endpointSuffix` | String | No | Unique part after `/mcp/`. Use 1–64 letters, digits, underscores or hyphens, starting with a letter or digit. |
| `access` | String | No | `OAUTH` requires a configured server profile. `ACCESS_TOKEN` requires an access token from the same account. `PUBLIC` allows anyone with the URL to connect. |

```json
{ "title": "Customer support", "endpointSuffix": "customer-support" }
```

Returns `200 OK` with the updated server. Changing the endpoint or access mode, or disabling the server, revokes existing OAuth grants. Update client URLs after an endpoint change.

Before switching away from OAuth, disable, remove or change the authentication of any enabled tools that require it. Switching away clears the server's OAuth profile selection. To switch back, select a server profile in [Access](/docs/mcp-servers/access) first.

## Delete a server

```http
DELETE /v1/mcp-servers/{serverId}
```

Send no request body. Success returns `200 OK` with `{"ok":true}`. This removes the endpoint, revokes access and disconnects all attached tools, including items managed only in the dashboard. Tools still linked to a Skill or another server remain available. See [tool deletion and file cleanup](./tools#delete-a-tool).

## Example workflow

This Bash example uses `curl` and `jq`. Set `PD_ACCESS_TOKEN` and set `EXISTING_TOOL_ID` to a Knowledge or API Action tool on a Skill or another server in your account. Find its ID in [List all tools in the account](./tools#list-all-tools-in-the-account). Check the tool's permissions before sharing it.

```bash
set -euo pipefail
servers="https://app.predictabledialogs.com/v1/mcp-servers"
headers=(-H "Authorization: Bearer $PD_ACCESS_TOKEN" -H "Content-Type: application/json")

server_id=$(curl -fsS "${headers[@]}" -d '{"title":"Order support"}' "$servers" | jq -er '.data.id')
tools="$servers/$server_id/tools"

# Create an API Action on the server.
action='{"type":"api_action","toolDisplayName":"Get order","toolDescription":"Look up an order by ID.","method":"GET","url":"https://api.example.com/orders/{orderId}"}'
tool_id=$(curl -fsS "${headers[@]}" -d "$action" "$tools" | jq -er '.data.id')

# Share an existing tool and list both tools.
curl -fsS "${headers[@]}" -d "$(jq -n --arg toolId "$EXISTING_TOOL_ID" '{toolId: $toolId}')" "$tools/attach"
curl -fsS "${headers[@]}" "$tools" | jq '.data.items'

# Rename the new action and remove it. The shared tool stays attached.
curl -fsS "${headers[@]}" -X PATCH -d '{"toolDisplayName":"Find order"}' "$tools/$tool_id"
curl -fsS "${headers[@]}" -X DELETE "$tools/$tool_id"
```

## Errors

| Status | Meaning |
| --- | --- |
| `400` | Invalid ID, body, pagination or access change, or a blank or repeated `name` parameter. |
| `401` | Missing or invalid token. |
| `403` | The token does not grant permission for this operation. |
| `404` | Server unavailable in this account. |
| `409` | Endpoint already in use. |
| `429` | Rate limit exceeded. |
