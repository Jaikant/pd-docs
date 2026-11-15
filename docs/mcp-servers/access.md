---
title: Access
---

# Access

Open your MCP server and choose **Access** in the sidebar to control how people connect to the MCP server. By default the MCP server only allows users from your organization to connect.

![The default MCP server access page with Predictable Dialogs OAuth selected](/img/mcp-servers/access-pd-default.png)

## Predictable Dialogs OAuth

Predictable Dialogs OAuth lets people sign in with their Predictable Dialogs account before connecting.

 You can also change **Who can connect** to **Any PD user** if you want any Predictable Dialogs account to be able to connect.

 On a personal workspace, you are the only member, so only you can connect. Accounts with team access enabled can let their members connect. Team access is available on select accounts; [contact us](mailto:jai@predictabledialogs.com) to enable it.

## Advanced OAuth

Choose **Advanced OAuth** to authenticate users using your backend. 

With this option you can add custom oauth profile.  

![Advanced OAuth with an Okta profile and the built-in Predictable Dialogs profile](/img/mcp-servers/access-advanced-oauth-okta.png)

Use **Add custom profile** to create a profile for an OpenID Connect or OAuth provider, or link an existing custom profile from your organization. Custom profiles let your MCP server use your own identity provider to authenticate people who connect. After adding a profile, select its **Server auth** radio button to use it for the server. 

Switching server authentication revokes existing MCP sign-ins, so users may need to sign in again.

The profile table shows which profile authenticates the server and which tools use each profile. An oauth profile can authenticate the MCP server, authorize individual tools, or do both.

## Public

Choose **Public** to allow connections from anyone who has the endpoint URL. If a client sends an authorization header to a public server, the token must still be valid and belong to the server's organization.

## Access token

Choose **Access token** to require an active Predictable Dialogs access token from the same organization as the server.

1. Follow [Create an access token](/docs/api-reference/authentication#create-an-access-token).
2. In your MCP server's **Access** page, select **Access token** and wait for the saved indication.
3. Open **Tools** and copy the complete MCP endpoint URL. Make sure the server is enabled and has at least one enabled tool.
4. Choose a client guide below to configure the connection.

Include this header in each request to the MCP endpoint:

```http
Authorization: Bearer <your-access-token>
```

Replace `<your-access-token>` with the full token, without the angle brackets. Keep the space after `Bearer`. This token authenticates access to the MCP server; tools continue to use the connections configured in Predictable Dialogs.

## Connect your client

- [Connect to Codex](/docs/mcp-servers/access/connect-codex): use the ChatGPT app or the Codex CLI.
- [Connect to Claude Code](/docs/mcp-servers/access/connect-claude-code): configure the desktop app or CLI.
