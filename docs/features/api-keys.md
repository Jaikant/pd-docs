---
title: 'Manage API Keys'
---
#
## Manage API Keys

The API keys page enables you to manage the API keys you have integrated with the Predictable Dialogs platform, providing you greater control and visibility.

### Accessing the API Keys Management Page

* Sign in to your [Predictable Dialogs account](https://predictabledialogs.com/sign-in).
* Select the **"Keys - Manage API Keys here"** option from the Profile menu.

### Managing Your API Keys

On the **API Keys** page, you can:

* **View** the API keys you have added to your account.
* **Delete** API keys that are no longer needed by clicking the trash icon under the **Actions** column.
* See clearly **where each API Key is used**, such as for an AI Resource or a Vector Store.

![alt text](../../static/img/api-keys/api-keys-screen.webp)

### Setting a Default API Key

You can set one API key as the default for your account. The default API key is automatically selected whenever you create a new AI resource or vector store.

* To set an API key as your default, click the star icon under the **Actions** column.
* The current default API key will be indicated clearly on the screen.

### Creating an AI Resource

When creating a new AI resource:

* Your default API key will be automatically selected.
* You can change the API key by clicking on **"Add or select a key"** if you prefer to use a different one.

![AI Resource Creation](/img/api-keys/ai-res-key.webp)

### Creating a Vector Store

When setting up a new vector store:

* The platform will use your default API key unless you explicitly choose another.
* To change the API key for this specific vector store, click the **Change** link and select from your available keys.

![Vector Store Creation](/img/api-keys/vs-key.webp)

These functionalities provide enhanced control, allowing you to securely and efficiently manage the API keys essential to your workflows.

## OAuth profiles

This page also lists OAuth profiles for your organization. Oauth profiles can be attached to your MCP servers and tools for authentication and authorization.

A built-in Predictable Dialogs profile is created automatically when an MCP server is created. Which is used to authenticate users accessing the mcp server. 

Custom oauth profiles can be used to authenticate and authorize users with your own backend or identity provider.

The oauth profile table shows which MCP server uses which profile for sign-in and which tools use it for authorization. You can edit custom profiles and delete profiles that are no longer in use. The built-in Predictable Dialogs profile cannot be edited.

To create or link a custom profile, open the MCP server's **Access** page and choose **Advanced OAuth**. See [MCP server access](/docs/mcp-servers/access) for details.
