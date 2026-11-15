---
title: Connect to Codex
---

# Connect to Codex

Before connecting, check the server's access mode on its [Access page](/docs/mcp-servers/access) and copy its endpoint from **Tools**. Follow the OAuth steps for servers using Predictable Dialogs OAuth or a custom OAuth profile, or the access-token steps for servers using access-token authentication. For Public access, save the connection without credentials; no sign-in is required.

## Using the ChatGPT app

The easiest way to add your MCP server is through the ChatGPT desktop app.

### Open the MCP setup page

1. Click your **profile icon** in the bottom-left corner, then click **Settings**.
2. Under **Integrations**, select **Plugins**.
3. Select the **MCPs** tab.
4. Click **Add**, then choose **Add MCP server** from the dropdown. The other options are **Create plugin** and **Add a marketplace**.

![ChatGPT app custom MCP setup with Streamable HTTP selected, showing Name, URL, Bearer token env var, Headers, and Save](/img/mcp-servers/chatgpt-streamable-http.png)

### Enter the connection details

1. Enter a **Name** of your choice, such as `my_mcp_server`. This is a name for the connection in your app; it does **not** need to match the server name in Predictable Dialogs.
2. Select **Streamable HTTP** as the **Type**.
3. In **URL**, paste the complete MCP endpoint copied from **Tools** in the PD dashboard.
4. For OAuth, follow **Option 1**. For access-token authentication, follow **Option 2**. For **Public** access, leave **Bearer token env var** and **Headers** empty, then click **Save**; no sign-in is required.

### Connect with no authentication (Public)

Use this option for servers with the **Public** access 

We don't need to do anything, just click **Save**.

### Connect with OAuth

Use this option for servers using the default Predictable Dialogs OAuth or a custom OAuth profile. 

We don't need to do anything, just click **Save**.

After saving, open **Plugins**, find the MCP server, and click **Authenticate** to start the OAuth sign-in. You can also start sign-in from the Codex CLI with `codex mcp login <mcp-server-name>`, using the name you gave the connection in Codex.

```bash
codex mcp login my_mcp_server
```

### Connect with an access token

Use this option when the MCP server uses access-token authentication. In the ChatGPT app, provide the token using either Headers or an environment variable.

#### Option 1: Use Headers in the ChatGPT app

Under **Headers**, fill in:

| Field | Value |
| --- | --- |
| **Key** | `Authorization` |
| **Value** | `Bearer ` followed by your full PD access token |

For example, the value would look like this:

```text
Bearer sk-1abcdefghijklmnopqrstuvwxyz0
```

This is an example token only. Replace it with the token you created in PD. Do not enter quotes, and use one space between `Bearer` and the token. Leave **Bearer token env var** and **Headers from environment variables** empty when using this method.

Click **Save**. Only the endpoint URL and access token come from the PD dashboard; the connection name is your choice.

#### Option 2: Use a bearer token environment variable in the ChatGPT app

If your token is already available to the app through an environment variable, enter that variable's name, such as `PD_ACCESS_TOKEN`, in **Bearer token env var**. The variable's value must be the raw access token, without the `Bearer` prefix.

Leave the **Headers** authorization entry empty when using this method, then click **Save**. The environment variable must be available to the app process; setting it in a separate terminal does not update an already-running app.

After saving, use the connection in Codex and ask it to call one of your configured tools. If the app offers a restart action to apply the connection, use it.

#### How the app stores your connection

The app writes the configuration for you; you do not need to edit `config.toml`. For a connection named `my_mcp_server` using Headers, the saved entry looks like this:

```toml
[mcp_servers.my_mcp_server]
enabled = true
url = "https://app.predictabledialogs.com/mcp/YOUR_ENDPOINT"

[mcp_servers.my_mcp_server.http_headers]
Authorization = "Bearer sk-1abcdefghijklmnopqrstuvwxyz0"
```

`my_mcp_server` comes from the name entered in the app. It is not a required name or a PD server identifier. The URL and token above are placeholders; your saved entry contains the values you entered. Keep configuration containing tokens private.

#### Use the Codex CLI with an access token

With the Codex CLI installed, you can register the server using a persistent bearer token environment variable.

1. Open your shell startup file in a text editor: `~/.zshrc` for Zsh or `~/.bashrc` for interactive Bash. Add this line, replacing the placeholder with your full PD token:

   ```bash
   export PD_ACCESS_TOKEN="YOUR_PD_ACCESS_TOKEN"
   ```

   Keep this file private and do not commit it to a public dotfiles repository. The value is the raw token, without the `Bearer` prefix.

2. Save the file and reload it in your terminal. Run the command for your shell:

   ```bash
   # Zsh
   source ~/.zshrc
   ```

   ```bash
   # Bash
   source ~/.bashrc
   ```

3. Register the server from that terminal:

   ```bash
   codex mcp add my_mcp_server \
     --url "https://app.predictabledialogs.com/mcp/YOUR_ENDPOINT" \
     --bearer-token-env-var PD_ACCESS_TOKEN
   ```

   Replace the URL with your PD endpoint. You can replace `my_mcp_server` with your preferred connection name. Codex stores the variable name, not its token value.

4. Start a new Codex CLI process from the same terminal with `codex`, so it inherits the variable.

#### App and background processes

The token must be available to the process that connects to the MCP server. Sourcing a shell startup file updates that shell and processes started from it; it does not update an already-running app or background process.

An independently launched app or background service is not guaranteed to read `.zshrc` or `.bashrc`. Supply the variable through that process's launch environment and restart it after changes. For the ChatGPT app, entering the token in **Headers** as described above is the simplest option when its environment is not configured.

Run `codex mcp list` to see the configured server. See the [official Codex MCP documentation](https://developers.openai.com/codex/mcp) for more options.
