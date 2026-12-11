---
title: 'API Action'
hide_table_of_contents: false
---

import CreationResponse from './_creation-response.mdx';
import InputSchema from './_input-schema.mdx';

An API Action calls an HTTP or HTTPS endpoint when the agent uses the tool. Send the [common tool fields](../tools#add-a-tool-to-a-skill) and the applicable fields below.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `method` | string | Yes | `GET`, `POST`, `PUT`, `PATCH`, or `DELETE`. |
| `url` | string | Yes | An HTTP or HTTPS URL. Use `{placeholders}` for dynamic path values, such as `/orders/{orderId}`. For dynamic query values, use either a URL placeholder, such as `?limit={limit}`, or the `queryParams` field. Fixed query values such as `locale=en` are sent as written. |
| `auth` | object | No | Chooses how the Action authenticates to the endpoint. |
| `inputSchema` | object | No | Defines the arguments the caller supplies. Omit it if the Action has no inputs. See [Describing inputs](#describing-inputs-with-inputschema). |
| `bodyFormat` | string | No | Format of the HTTP request body sent to the endpoint. Defaults to `json`. |
| `formFields` | object[] | For multipart | Maps tool arguments to the endpoint’s multipart form fields. |
| `queryParams` | string[] | No | Names of `inputSchema.properties` fields to send as query parameters without adding placeholders to the URL. For example, with URL `/orders`, `["limit"]` sends the `limit` field under the query key `limit`. You can omit `queryParams` for fields already referenced by URL query placeholders. |

| `auth` value | Result |
| --- | --- |
| `{ "type": "existing", "apiConnectionId": "..." }` | Uses a bearer connection from your organization. Its origin must match the URL. |
| `{ "type": "bearer", "token": "..." }` | Creates a bearer connection. |
| Omitted | Calls the endpoint without authentication. |

```json
{
  "type": "api_action",
  "label": "Get order status",
  "assistantUseDescription": "Look up an order once the visitor provides the order ID and what details to include.",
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

When creating an API Action in the editor, follow **Action → Request → Inputs → Request mapping (optional)**. Define the values the caller supplies under **Inputs**. In **Request mapping**, keep the default **JSON** and select **Save**, or choose **Multipart form** if the endpoint expects form fields. For a saved action, open **Request mapping** from the manage view.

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

In **Request mapping**, set **Request body format** to **Multipart form**. Add a row for each **Tool input** and enter the **API form field** expected by the endpoint. Choose **Text** for scalar values or **File from URL** to download a file over HTTPS and send its bytes. An array of URLs produces one part per file. Each file may be up to 20 MiB.

Multipart supports `POST`, `PUT`, and `PATCH`. If the endpoint uses delegated OAuth, select **OAuth** and its profile in the MCP tool editor, then run the action from an authenticated MCP client.

When creating the tool through the API, include the mappings alongside `inputSchema`.

```json
{
  "bodyFormat": "multipart",
  "formFields": [
    { "input": "name", "field": "name", "type": "text" },
    { "input": "apiRequestKey", "field": "apiRequestKey", "type": "text" },
    { "input": "sourceUrl", "field": "files", "type": "file" }
  ]
}
```

### Example: Upload a file to Knowledge through MCP

For a local file, configure two API Actions on the same MCP server. Use a Predictable Dialogs bearer connection or OAuth profile.

1. **Prepare upload.** Configure a JSON `POST` to `https://app.predictabledialogs.com/v1/uploads/prepare`. In **Inputs**, add required `filename` and optional `contentType` strings. Keep **JSON** in **Request mapping**. The client uses the returned policy to [upload the local file](../file-uploads).
2. **Finish Knowledge upload.** Configure a `POST` to `https://app.predictabledialogs.com/v1/agents/{agentId}/skills/{skillId}/tools/knowledge/uploads`. Set the URL to your target IDs or supply them as path inputs. In **Inputs**, add required strings named `name`, `apiRequestKey`, and `sourceUrl`. In **Request mapping**, select **Multipart form** and use the mappings below.

The MCP client sends JSON arguments like these, plus any path inputs defined by the action.

```json
{
  "name": "Jai Coffee",
  "apiRequestKey": "jai-coffee-upload-001",
  "sourceUrl": "https://files.example.com/jai-coffee.txt"
}
```

The action sends one multipart request to the Knowledge endpoint.

| Tool input | API form field | Send as |
| --- | --- | --- |
| `name` | `name` | **Text** |
| `apiRequestKey` | `apiRequestKey` | **Text** |
| `sourceUrl` | `files` | **File from URL** sends the downloaded file bytes |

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
