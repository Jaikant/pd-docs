---
title: File uploads
---

import MultipartFileMapping from '../tools/_multipart-file-mapping.mdx';

Direct file uploads through MCP are still under discussion. See [Exploring File Uploads and Downloads in MCP](https://blog.modelcontextprotocol.io/posts/exploring-file-uploads-and-downloads-in-mcp/).

To send a local file through a Predictable Dialogs MCP tool, upload it first using the process below, then pass the returned `sourceUrl` in the tool’s JSON inputs.

```http
POST /v1/uploads/prepare
```

Send a Predictable Dialogs bearer token and a JSON body with a required `filename` and optional `contentType`. Omitting `contentType` uses `application/octet-stream`.

The response includes `url` and `fields` for an S3 multipart POST, and a signed download `sourceUrl`. Both URLs expire after 10 minutes. Use every returned field as provided and append the local file last. The file must be between one byte and 20 MiB.

Send the returned `Content-Type` as a form field in the S3 upload. The upload policy signs the exact `contentType` you declared in prepare, or the default if you omitted it. S3 rejects the upload if that field is missing or has a different value.

## JavaScript

Run this example as an `.mjs` file with Node.js 22 or later. It prepares the upload, sends the file to S3, and prints the download URL.

```js
import { openAsBlob } from 'node:fs';

const filename = 'returns-policy.txt';
const contentType = 'text/plain';
const file = await openAsBlob(filename, { type: contentType });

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

const form = new FormData();
for (const [name, value] of Object.entries(fields)) {
  form.append(name, value);
}
form.append('file', file, filename);

const upload = await fetch(url, { method: 'POST', body: form });
if (!upload.ok) throw new Error(`S3 upload failed (${upload.status})`);
console.log(sourceUrl);
```

## Shell

### Prepare the upload

Call `POST /v1/uploads/prepare` with curl and save the response to `prepare.json`.

```bash
curl --fail-with-body -X POST "https://app.predictabledialogs.com/v1/uploads/prepare" \
  -H "Authorization: Bearer $PD_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  --data '{"filename":"returns-policy.txt","contentType":"text/plain"}' \
  --output prepare.json
```

### Upload the file to S3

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

## Configure the MCP tool to send the file

Set up your [API Action](./tools/api-action#send-a-multipart-form) in the MCP server’s tool editor.

<MultipartFileMapping />

After S3 accepts the upload, call the MCP tool with the returned `sourceUrl` as the value of the input you selected. Predictable Dialogs deletes the staged object after a successful action. S3 expires abandoned objects.
