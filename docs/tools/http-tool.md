---
title: HTTP Tool
sidebar_position: 3
description: Call your own HTTP APIs from an agent skill or MCP server.
---

import MultipartFileMapping from './_multipart-file-mapping.mdx';

# HTTP Tool

**Estimated Time: 5 minutes**

The HTTP Tool lets an agent skill or MCP server call your API endpoints. This action appears as **Custom API** under **Knowledge and actions**.

Use it when the chatbot needs live data or needs to perform an action through your backend, such as looking up an order, creating a lead, updating an account, or triggering an internal workflow.

## Add an HTTP tool

Open your agent's skill, or the **Tools** tab of your [MCP server](/docs/mcp-servers/configuration). In **Knowledge and actions**, click **Action**, then **Use any API**. Configure the endpoint, authentication, and inputs below.

## HTTP Methods

The HTTP Tool supports:

| Method | Use it for |
| --- | --- |
| `GET` | Reading or searching data. Prefer path and query inputs. |
| `POST` | Creating records, submitting forms, or triggering workflows. |
| `PUT` | Replacing a resource. |
| `PATCH` | Updating part of a resource. |
| `DELETE` | Deleting or cancelling a resource. |

Each action has one endpoint URL. Predictable Dialogs calls that endpoint when the assistant chooses the tool.

## Endpoint

Enter the full endpoint URL, including any path or query placeholders the assistant should fill.

Path parameters use braces:

```http
GET https://api.example.com/orders/{orderId}
```

Query parameters are detected when the query value is exactly a placeholder:

```http
GET https://api.example.com/orders?status={status}&customerId={customerId}
```

When the tool runs:

- Path inputs replace matching `{name}` placeholders in the URL.
- Query inputs are sent as URL query parameters.
- With **JSON**, the remaining inputs are sent in the JSON body. With **Multipart form**, the field mappings determine which inputs go in the form.

For `GET` actions, keep inputs in the path or query string unless your API explicitly expects a request body.

## Authentication

Choose one authentication mode for each HTTP Tool.

### No Authentication

Use this for public endpoints or endpoints that do not require credentials.

### Saved Connection

Use an existing API connection that was already saved in Predictable Dialogs. Saved connections let you reuse the same credential across multiple HTTP tools for the same API.

### New Bearer Token

Use this when your endpoint expects:

```http
Authorization: Bearer <token>
```

Give the connection a name and paste the bearer token. Predictable Dialogs stores the credential securely and uses it when the tool runs.

### Pass-through From The Client

For web agents, use this when the HTTP Tool should call your backend with the signed-in website user's token. Predictable Dialogs does not store this token. The web widget requests it from your page through the `getAuthToken` callback and forwards it as a bearer token for the current request.

Set the tool authentication to **Pass-through from the client**, then configure `getAuthToken` in the widget.

**Learn more:** [Pass-through auth](/docs/channels/web/advanced-usage/pass-through-auth)

### OAuth for MCP tools

If the destination API needs to act on behalf of the signed-in MCP user, choose **OAuth** and select an **OAuth profile**. Predictable Dialogs uses that user's delegated access token when it sends the request. This works with both JSON and multipart bodies.

If no profiles are available, configure one in the MCP server's [Access settings](../mcp-servers/access). To verify the action, call it from an authenticated MCP client and complete any authorization prompt.

## Input Schemas

The input schema tells the assistant what information it must provide before calling the endpoint.

You can create the schema in three ways:

- Add inputs one by one in the UI.
- Paste example JSON and let Predictable Dialogs infer the fields.
- Paste an existing supported JSON Schema object.

You can also copy the current schema from the schema editor.

The editor supports **Text**, **Number**, **Integer**, **True/False**, **Object**, **List**, and **Choice**. After importing from example JSON, review the generated fields and mark any required fields or configure choices.

Path and query inputs must be top-level primitive fields. If your endpoint contains `{orderId}`, the schema needs a top-level input named `orderId`. If your endpoint contains `?status={status}`, the schema needs a top-level input named `status`.

Any top-level input marked as **Path** or **Query** is used in the URL. Set **Request body format** under **Request mapping** to control how the action sends the remaining inputs.

### Objects and lists

Use **Object** to group named fields. For example, add a `shippingAddress` input of type **Object**, then use **Add child field** to define `city` and `postalCode` as **Text**.

Use **List** for an array. To send `"tags": ["urgent", "billing"]`, name the input `tags`, choose **List**, and set the **Item** type to **Text**. The item type applies to every entry. Choose **Object** as the item type for a list of objects.

### Allow extra fields

If your API accepts an object whose keys vary from one call to the next, edit the **Object** input and check **Allow extra fields**. This also works for nested objects and for list items of type **Object**.

For example, add a `metadata` input of type **Object** and enable **Allow extra fields**. The assistant can then send a request body like this:

```json
{
  "metadata": {
    "orderId": "12345",
    "urgent": true,
    "tags": ["billing"]
  }
}
```

Extra fields can have any JSON value. Child fields you define still follow their own types and required settings. The checkbox is off by default, so an Object with no child fields accepts only `{}` when supplied.

In JSON Schema, the checkbox corresponds to `"additionalProperties": true` on the specific object that accepts extra keys. Set it inside the schema for `metadata` to allow extra keys inside `metadata`:

```json
{
  "type": "object",
  "properties": {
    "metadata": {
      "type": "object",
      "description": "Additional details for this order.",
      "additionalProperties": true
    }
  },
  "additionalProperties": false
}
```

The schema editor supports boolean values for `additionalProperties`. Omitted values are saved as `false`. The editor does not support supplying a schema to constrain the values of extra fields.

## Send a multipart form

HTTP tools send JSON by default. To upload a file to an API that expects a multipart form, the agent needs a downloadable HTTPS URL for the file. The agent passes that URL when it calls the tool, and the tool attaches the file to the outgoing request.

<MultipartFileMapping />

For programmatic setup, see the [multipart API Action reference](../api-reference/tools/api-action#send-a-multipart-form).

## Testing

Use **Test request** from the builder to send a real JSON or multipart request with sample values. For an input mapped as **File from URL**, provide a downloadable HTTPS URL. The test result shows whether the request succeeded, the HTTP status when available, and the returned response.

For OAuth actions, run the tool from an authenticated MCP client so it can use your delegated credentials.

For pass-through auth tests, enter a temporary token. The token is used only for that test request and is not saved.

After calling the tool, open **Sessions** for an agent or [Activity](/docs/mcp-servers/activity) for an MCP server to inspect the arguments, response, and status.
