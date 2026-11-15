---
title: Create MCP server
---

# Create MCP server

An MCP server exposes your tools to external agents through a single endpoint. You can share knowledge, connect apps, or make your own APIs available to a client that supports remote MCP servers.

## Create your server

1. [Sign in to Predictable Dialogs](https://predictabledialogs.com/sign-in).
2. On the dashboard, click **Create MCP server**.
3. Enter a server name (optional).
4. Click **Create**.

Predictable Dialogs generates its endpoint automatically and enables OAuth access. By default, only members of the server's organization can connect. On a personal workspace, you are the only member. See [MCP server access](/docs/mcp-servers/access) to learn about other access modes and sign-in profiles.

## Edit the endpoint after creation

Optionally you can **Edit endpoint** if you want to.
You can edit it from either of these menus:

- The three-dot action menu on your server's card on the **MCP servers** page.
- The three-dot menu at the top of the server's **Tools** page.

Enter the part after `/mcp/` and save. You do not need to enter the full URL. If the endpoint is already in use, choose a different value.

Copy the updated URL and update any connected MCP clients to use it.

## Next steps

Open **Access** in the server sidebar to change who can connect or how they sign in. See [MCP server access](/docs/mcp-servers/access) for OAuth options including adding your own auth server, Public access, and access tokens.

Follow [Configuration and tools](/docs/mcp-servers/configuration) to add tools and connect the endpoint to an external agent. Once a client calls a tool, inspect the result in [Activity](/docs/mcp-servers/activity).
