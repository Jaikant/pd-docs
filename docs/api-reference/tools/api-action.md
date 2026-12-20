---
title: 'API Action'
hide_table_of_contents: false
---

import CreationResponse from './_creation-response.mdx';
import InputSchema from './_input-schema.mdx';

An API Action calls an HTTP or HTTPS endpoint for an agent or MCP client.

```http
POST /v1/agents/{agentId}/skills/{skillId}/tools
POST /v1/mcp-servers/{serverId}/tools
```

Send the [common tool fields](../tools#add-a-tool-to-a-skill) and the applicable fields below.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `method` | string | Yes | `GET`, `POST`, `PUT`, `PATCH`, or `DELETE`. |
| `url` | string | Yes | An HTTP or HTTPS URL. Use `{placeholders}` for dynamic path values, such as `/orders/{orderId}`. For dynamic query values, use either a URL placeholder, such as `?limit={limit}`, or the `queryParams` field. Fixed query values such as `locale=en` are sent as written. |
| **`auth`** | object | No | Omit for no authentication. Otherwise, supply `type` and only the field required for that type below. See [Authentication examples](#authentication-examples). |
| ↳ `auth.type` | string | When `auth` is present | Use `bearer` to create a connection, `existing` to reuse one, or `mcp_oauth` for [OAuth on an MCP server](#use-oauth-on-an-mcp-server). |
| ↳ `auth.token` | string | When `auth.type` is `bearer` | A nonblank token for the destination API, without the `Bearer` prefix. |
| ↳ `auth.apiConnectionId` | string | When `auth.type` is `existing` | ID of a bearer connection in your account. Its URL origin must match the Action’s `url`. |
| ↳ `auth.oauthProfileId` | string | When `auth.type` is `mcp_oauth` | ID from [List OAuth profiles](../oauth-profiles). |
| `inputSchema` | object | No | Defines the arguments the caller supplies. Omit it if the Action has no inputs. See [Describing inputs](#describing-inputs-with-inputschema). |
| `bodyFormat` | string | No | Format of the HTTP request body sent to the endpoint. Defaults to `json`. Allowed values are `json` and `multipart`. |
| **`formFields`** | object[] | When `bodyFormat` is `multipart` | Maps tool arguments to the endpoint’s multipart form fields. Supply 1–40 objects. See [Send a multipart form](#send-a-multipart-form). |
| ↳ `formFields[].input` | string | Yes, per object | Name of a top-level property in `inputSchema.properties` used for the request body. Path and query inputs cannot be used here. |
| ↳ `formFields[].field` | string | Yes, per object | Form field name expected by the destination API. Maximum 128 characters. |
| ↳ `formFields[].type` | string | Yes, per object | Use `text` to send the tool input’s scalar value as a multipart text field. Use `file` to download a file from the HTTPS URL supplied in the tool input and send its contents as a multipart file field. |
| `queryParams` | string[] | No | Names of `inputSchema.properties` fields to send as query parameters without adding placeholders to the URL. For example, with URL `/orders`, `["limit"]` sends the `limit` field under the query key `limit`. You can omit `queryParams` for fields already referenced by URL query placeholders. |

## Authentication examples

**No authentication.** Omit `auth` from the POST body. You still need your Predictable Dialogs access token to create the tool.

**Create a bearer connection.** Include this field in the POST body. The Action adds the `Bearer` prefix when it calls the destination API.

```json
{
  "auth": {
    "type": "bearer",
    "token": "your-destination-api-token"
  }
}
```

**Reuse a bearer connection.** Supply the connection ID. The connection and the destination URL must use the same scheme, host and port.

```json
{
  "auth": {
    "type": "existing",
    "apiConnectionId": "cmp0ss8n40005wlwnh9wi6u93"
  }
}
```

### Use OAuth on an MCP server

Use `GET /v1/oauth-profiles` to [choose a profile](../oauth-profiles#choose-a-profile-for-an-api-action). For this example, the profile must be linked to the server and allow `https://api.example.com`. The server must use `OAUTH` access. The profile the action uses to call the API can differ from the one clients use to connect to the server.

**Create an action.** Send the complete tool definition to `POST /v1/mcp-servers/{serverId}/tools`.

```json
{
  "type": "api_action",
  "toolDisplayName": "Get my orders",
  "toolDescription": "List the signed-in user's orders.",
  "method": "GET",
  "url": "https://api.example.com/orders",
  "auth": {
    "type": "mcp_oauth",
    "oauthProfileId": "cmp0ss8n40005wlwnh9wi6u93"
  }
}
```

**Switch an existing action to OAuth or change its profile.** Send just the following body to `PATCH /v1/mcp-servers/{serverId}/tools/{toolId}`. Other settings stay the same.

```json
{
  "auth": {
    "type": "mcp_oauth",
    "oauthProfileId": "cmp0ss8n40005wlwnh9wi6u93"
  }
}
```

Changing authentication affects every attachment. If several servers share the action, each must use `OAUTH` access and have the same profile linked. An action attached to a Skill cannot use `mcp_oauth`, even through an MCP server. Incompatible attachments, an unavailable profile or a destination outside the profile’s allowed origins return `400 Bad Request`.

## Example request without authentication

```json
{
  "type": "api_action",
  "toolDisplayName": "Get order status",
  "toolDescription": "Look up an order once the visitor provides the order ID and what details to include.",
  "method": "GET",
  "url": "https://example.com/orders/{orderId}?include={detail}&locale=en",
  "inputSchema": {
    "type": "object",
    "properties": {
      "orderId": {
        "type": "string",
        "description": "The order number shown on the receipt."
      },
      "detail": {
        "type": "string",
        "description": "The details the visitor wants to see, such as shipping or items."
      }
    },
    "required": ["detail"]
  }
}
```

## Tool inputs and outgoing requests {#how-inputs-are-sent}

MCP clients pass tool inputs as JSON arguments. The API Action uses those values to build the HTTP request it sends to the configured endpoint. The **Request mapping** step controls the body of that outgoing request.

When creating an API Action in the editor, follow **Action → Request → Inputs → Request mapping**. Define the values the caller supplies under **Inputs**. In **Request mapping**, keep the default **JSON** and select **Save**, or choose **Multipart form** if the endpoint expects form fields. For a saved action, open **Request mapping** from the manage view.

Add a field to `inputSchema.properties` for every value the agent supplies, whether the action uses it in the URL path, the query string, or the request body. Give each field a `type` and a `description` that tells the agent what value to provide. Path and query inputs must be top-level primitive fields.

Use a URL placeholder when the agent needs to supply a value that can change from one call to the next. For a dynamic path value, put the placeholder where the value belongs, as in `/orders/{orderId}`. For a dynamic query value, add a placeholder after `=`, as in `?include={detail}`, or leave it out of the URL and list the field in `queryParams`.

Use the name inside the braces as the field name in `inputSchema.properties`. In `/orders/{orderId}?include={detail}`, define `orderId` and `detail`. The Action puts `orderId` in the path and sends `detail` under the query key `include`. Leave fixed query values such as `locale=en` directly in the URL.

| Input | In the URL | Request configuration | Sent as | Required |
| --- | --- | --- | --- | --- |
| Path value | `/orders/{orderId}` | Define `orderId` in `inputSchema.properties`. | Path segment | Always required |
| Query value from a placeholder | `?include={detail}` | Define `detail` in `inputSchema.properties`. | `include=<value>` | Only if listed in `required` |
| Query value without a placeholder | None | Define `limit` in `inputSchema.properties` and set `queryParams` to `["limit"]`. | `?limit=10` if the agent supplies `10` | Only if listed in `required` |
| JSON body field | None | Define `note` in `inputSchema.properties`. | JSON body, including for `GET` and `DELETE` | Only if listed in `required` |
| Fixed query value | `?locale=en` | None | As written | N/A |

For JSON actions, values outside the path and query inputs go in the JSON body. For multipart actions, `formFields` selects which body inputs are sent.

## Send a multipart form

`formFields` maps tool inputs to multipart fields on the destination API. The caller supplies the values, including any file URLs, when invoking the tool.

In **Request mapping**, set **Request body format** to **Multipart form**. Add a row for each **Tool input**, enter the **API form field** expected by the endpoint, and choose **Text** or **File from URL** under **Send as**.

Multipart supports `POST`, `PUT`, and `PATCH`. If the endpoint uses delegated OAuth, [set the action’s OAuth profile](#use-oauth-on-an-mcp-server) or select **OAuth** and its profile in the MCP tool editor, then run the action from an authenticated MCP client.

When creating the tool through the API, include `formFields` alongside `inputSchema`. Each mapping requires exactly three properties. There are no optional properties.

- `input` names the tool argument to read. Use a top-level property of `inputSchema.properties` that is available for the request body.
- `field` names the multipart field the endpoint receives. It must be nonblank, contain at most 128 characters, and exclude double quotes, backslashes, and control characters.
- `type` determines how the action sends the argument.
  - `text` (**Text**) accepts a `string`, `number`, `integer`, or `boolean`. The action converts the value to a string and sends it as a multipart text field.
  - `file` (**File from URL**) accepts an HTTPS URL string or an array of HTTPS URL strings. Predictable Dialogs downloads each file and sends its contents in a separate part under the same field name. Each file may be up to 20 MiB.

`inputSchema.required` determines which arguments the caller must supply. If the caller omits an optional argument, the action skips its multipart field.

In this example, the action sends `toolDisplayName` and `apiRequestKey` as text and uploads the file from `sourceUrl` under the field name `files`.

```json
{
  "bodyFormat": "multipart",
  "formFields": [
    { "input": "toolDisplayName", "field": "toolDisplayName", "type": "text" },
    { "input": "apiRequestKey", "field": "apiRequestKey", "type": "text" },
    { "input": "sourceUrl", "field": "files", "type": "file" }
  ]
}
```

### Example: Upload a file to Knowledge through MCP

For a local file, configure two API Actions on the same MCP server. Use a Predictable Dialogs bearer connection or OAuth profile.

1. **Prepare upload.** Configure a JSON `POST` to `https://app.predictabledialogs.com/v1/uploads/prepare`. In **Inputs**, add required `filename` and optional `contentType` strings. Keep **JSON** in **Request mapping**. The client uses the returned policy to [upload the local file](../file-uploads).
2. **Finish Knowledge upload.** Configure a `POST` to `https://app.predictabledialogs.com/v1/agents/{agentId}/skills/{skillId}/tools/knowledge/uploads`. For a server destination, use `https://app.predictabledialogs.com/v1/mcp-servers/{serverId}/tools/knowledge/uploads`. Set the URL to your target IDs or supply them as path inputs. In **Inputs**, add required strings named `toolDisplayName`, `apiRequestKey`, and `sourceUrl`. In **Request mapping**, select **Multipart form** and use the mappings below.

The MCP client sends JSON arguments like these, plus any path inputs defined by the action.

```json
{
  "toolDisplayName": "Jai Coffee",
  "apiRequestKey": "jai-coffee-upload-001",
  "sourceUrl": "https://files.example.com/jai-coffee.txt"
}
```

The action sends one multipart request to the Knowledge endpoint.

| Tool input | Value supplied during the tool call | What the destination API receives |
| --- | --- | --- |
| `toolDisplayName` | `"Jai Coffee"` | Text field named `toolDisplayName` |
| `apiRequestKey` | `"jai-coffee-upload-001"` | Text field named `apiRequestKey` |
| `sourceUrl` | `"https://files.example.com/jai-coffee.txt"` | Contents of `jai-coffee.txt` in the file field named `files` |

Invoke finish directly if the file already has a downloadable HTTPS URL. For retries, use the same `apiRequestKey` and inputs.

## Examples

Use the common tool fields from the main example. Each snippet highlights the relevant schema fields and any additional configuration.

**Use a non-string path input.** For `/orders/{orderId}`, define the ID as an integer.

```json
{
  "inputSchema": {
    "type": "object",
    "properties": {
      "orderId": {
        "type": "integer",
        "description": "The order number shown on the receipt."
      }
    }
  }
}
```

**Limit the allowed values for an optional query input.** For `?include={detail}`, this schema allows `shipping` or `items`. The Action omits `include` when the agent supplies no value.

```json
{
  "inputSchema": {
    "type": "object",
    "properties": {
      "detail": {
        "type": "string",
        "description": "The extra details the visitor wants to see.",
        "enum": ["shipping", "items"]
      }
    }
  }
}
```

**Add a query input without a placeholder.** For `/orders`, send `limit` as a query value using `queryParams`.

```json
{
  "queryParams": ["limit"],
  "inputSchema": {
    "type": "object",
    "properties": {
      "limit": {
        "type": "integer",
        "description": "The maximum number of orders to return."
      }
    }
  }
}
```

**Send a JSON body.** For a `POST` to `/orders/{orderId}/notes`, send `note` in the JSON body.

```json
{
  "inputSchema": {
    "type": "object",
    "properties": {
      "orderId": {
        "type": "string",
        "description": "The order number shown on the receipt."
      },
      "note": {
        "type": "string",
        "description": "The note the visitor wants to add to the order."
      }
    },
    "required": ["note"]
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

[Get a tool by ID](../tools#get-a-tool-by-id) returns the full URL with placeholders, the saved input schema and the effective request mapping. `queryParams` includes inputs mapped through URL query placeholders. JSON actions return an empty `formFields` array.

```json
{
  "data": {
    "id": "cmp0ss8n40005wlwnh9wi6u99",
    "type": "api_action",
    "toolDisplayName": "Get order",
    "toolName": "get_order",
    "toolDescription": "Look up an order by ID.",
    "skillId": "cmp0ss8n40005wlwnh9wi6u90",
    "agentIds": [
      "cmp0ss8n40005wlwnh9wi6u91"
    ],
    "mcpServerIds": [
      "cmp0ss8n40005wlwnh9wi6u98"
    ],
    "method": "GET",
    "url": "https://api.example.com/orders/{orderId}",
    "auth": {
      "type": "existing",
      "apiConnectionId": "cmp0ss8n40005wlwnh9wi6u93"
    },
    "inputSchema": {
      "type": "object",
      "properties": {
        "orderId": {
          "type": "string",
          "description": "The order ID."
        },
        "include": {
          "type": "string",
          "description": "Extra details to include."
        }
      },
      "required": [
        "orderId"
      ]
    },
    "bodyFormat": "json",
    "formFields": [],
    "queryParams": [
      "include"
    ]
  }
}
```

#### Returned authentication details

`data.auth` describes the saved connection. The API never returns stored tokens, API keys or OAuth secrets. A bearer token supplied during creation becomes an existing connection.

| Returned `auth.type` | Additional fields |
| --- | --- |
| `none` | None |
| `existing` | `apiConnectionId` of the bearer connection |
| `mcp_oauth` | `oauthProfileId` of the [OAuth profile](../oauth-profiles) used by the action |
| `pass_through` | None |
| `api_key_header` | `apiConnectionId` |

Only `pass_through` and `api_key_header` are read-only through this API. You can reuse the returned `mcp_oauth` object when [creating or updating a compatible MCP action](#use-oauth-on-an-mcp-server).

### Update a saved tool

```http
PATCH /v1/agents/{agentId}/skills/{skillId}/tools/{toolId}
PATCH /v1/mcp-servers/{serverId}/tools/{toolId}
```

Use the ID from the creation response to [update the configuration](../tools#update-a-tool) or [delete the tool](../tools#delete-a-tool).

Send at least one supported field. Omitted fields keep their saved values. Each supplied array or input schema replaces that entire field.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `toolDisplayName` | String | No | Nonblank display label, up to 128 characters. |
| `toolDescription` | String | No | Nonblank assistant-use description. |
| `method` | String | No | HTTP method using the supported creation values. |
| `url` | String | No | Complete destination URL, including placeholders. |
| `auth` | Object | No | Omit to keep the current authentication. Supply a [bearer connection](#authentication-examples) or [MCP OAuth profile](#use-oauth-on-an-mcp-server) to replace it. Send `{"auth":{"type":"none"}}` to remove it (PATCH only). |
| `inputSchema` | Object | No | Complete replacement input schema. |
| `bodyFormat` | String | No | `json` or `multipart`. Multipart requires a compatible method and form mappings. |
| **`formFields`** | object[] | Only when switching to `multipart` | Supply 1–40 objects to replace all multipart mappings. Omit to keep existing mappings. See [Send a multipart form](#send-a-multipart-form). |
| ↳ `formFields[].input` | string | Yes, per object | Name of a top-level property in `inputSchema.properties` used for the request body. Path and query inputs cannot be used here. |
| ↳ `formFields[].field` | string | Yes, per object | Form field name expected by the destination API. Maximum 128 characters. |
| ↳ `formFields[].type` | string | Yes, per object | Use `text` to send the tool input’s scalar value as a multipart text field. Use `file` to download a file from the HTTPS URL supplied in the tool input and send its contents as a multipart file field. |
| `queryParams` | String array | No | Complete explicit query selection. Each input must exist in the resulting input schema as a top-level primitive. |

When changing the URL to a different origin on an authenticated action, include `auth` in the same PATCH. For OAuth, supply a profile that allows the new origin, even if the profile ID stays the same.

Send `{"queryParams":["limit"]}` to select an existing input as a query parameter. Send `{"queryParams":[]}` to clear explicit selections. URL query placeholders still contribute their mappings. Include `inputSchema` in the same patch when adding a new input.

This example creates an API Action and changes its URL. Set `API_CONNECTION_ID` to an existing bearer connection matching the URL origin.

```bash
tools="https://app.predictabledialogs.com/v1/agents/$AGENT_ID/skills/$SKILL_ID/tools"
headers=(-H "Authorization: Bearer $PD_ACCESS_TOKEN" -H "Content-Type: application/json")
body=$(jq -n --arg connectionId "$API_CONNECTION_ID" '{
  "type": "api_action",
  "toolDisplayName": "Get order",
  "toolDescription": "Look up an order by its ID.",
  "method": "GET",
  "url": "https://api.example.com/orders/{orderId}",
  "auth": {"type": "existing", "apiConnectionId": $connectionId}
}')

# Create the tool.
curl --fail -sS -X POST "${headers[@]}" -d "$body" "$tools" -o created-tool.json

# Read the tool ID from the creation response.
tool_id=$(jq -er '.data.id' created-tool.json)

# Update the destination URL.
updated='{"url":"https://api.example.com/v2/orders/{orderId}"}'
curl --fail -sS -X PATCH "${headers[@]}" -d "$updated" "$tools/$tool_id"
```
