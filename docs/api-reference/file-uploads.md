---
title: File uploads
---

import MultipartFileMapping from '../tools/_multipart-file-mapping.mdx';

Direct file uploads through MCP are still under discussion. See [Exploring File Uploads and Downloads in MCP](https://blog.modelcontextprotocol.io/posts/exploring-file-uploads-and-downloads-in-mcp/).

To send a local file through a Predictable Dialogs MCP tool, upload it first using the process below, then pass the returned `sourceUrl` in the tool’s JSON inputs.

## Step 1. Prepare the upload

```http
POST /v1/uploads/prepare
```

Send a Predictable Dialogs bearer token and a JSON body with a required `filename` and optional `contentType`. Omitting `contentType` uses `application/octet-stream`.

The response includes the S3 upload `url`, the signed form `fields` for that upload, and the signed download `sourceUrl` you’ll pass to the MCP tool in step 3. Both URLs expire after 10 minutes.

### JavaScript

Use Node.js 22 or later. Put this snippet and the JavaScript snippet from step 2 in the same `.mjs` file.

```js
const filename = 'returns-policy.txt';
const contentType = 'text/plain';

const prepare = await fetch('https://app.predictabledialogs.com/v1/uploads/prepare', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.PD_ACCESS_TOKEN}`,
    'Content-Type': 'application/json',
  },
  body: JSON.stringify({ filename, contentType }),
});
if (!prepare.ok) throw new Error(`Prepare failed (${prepare.status})`);
const { url, fields, sourceUrl } = await prepare.json();
```

### Shell

Call `POST /v1/uploads/prepare` with curl and save the response to `prepare.json`.

```bash
curl --fail-with-body -X POST "https://app.predictabledialogs.com/v1/uploads/prepare" \
  -H "Authorization: Bearer $PD_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  --data '{"filename":"returns-policy.txt","contentType":"text/plain"}' \
  --output prepare.json
```

## Step 2. Upload the file to S3

Send a new multipart POST to the `url` returned in step 1. Add each entry in `fields` to the form using its original name and value, then add the local file as the last form field, named `file`. The file must be between one byte and 20 MiB.

Include the returned `Content-Type` form field exactly as provided. The upload policy signs the `contentType` you declared in step 1, or the default if you omitted it. S3 rejects the upload if the field is missing or changed.

### JavaScript

Append this snippet to the `.mjs` file from step 1. It uploads the file and prints the `sourceUrl` after S3 accepts it.

```js
import { openAsBlob } from 'node:fs';

const file = await openAsBlob(filename, { type: contentType });
const form = new FormData();
for (const [name, value] of Object.entries(fields)) {
  form.append(name, value);
}
form.append('file', file, filename);

const upload = await fetch(url, { method: 'POST', body: form });
if (!upload.ok) throw new Error(`S3 upload failed (${upload.status})`);
console.log(sourceUrl);
```

### Shell

Use Bash, curl, and jq to send the signed fields from `prepare.json` along with the local file.

```bash
form_args=()
while IFS= read -r field; do
  form_args+=(--form-string "$field")
done < <(jq -r '.fields | to_entries[] | "\(.key)=\(.value)"' prepare.json)

curl --fail-with-body "$(jq -r '.url' prepare.json)" \
  "${form_args[@]}" \
  --form "file=@returns-policy.txt" &&
  jq -r '.sourceUrl' prepare.json
```

## Step 3. Use the MCP tool to send the file {#configure-the-mcp-tool-to-send-the-file}

After S3 accepts the upload in step 2, call the MCP tool with the `sourceUrl` returned by `POST /v1/uploads/prepare` in step 1. Pass that URL as the value of the input you configured. For example, if you named the input `fileUrl`, pass the returned URL in `fileUrl`. If you haven’t configured the tool yet, set up an [API Action](./tools/api-action#send-a-multipart-form) in the MCP server’s tool editor.

<MultipartFileMapping />

Predictable Dialogs deletes the staged object after a successful action. S3 expires abandoned objects.
