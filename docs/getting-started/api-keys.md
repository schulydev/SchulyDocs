---
sidebar_position: 9
title: API keys and the public API
---

# API keys and the public API

An API key lets a script or a tool use your Schuly data without a browser sign-in. It works with an AI
app over MCP and with a part of the REST API. A key only reaches your own data.

::: warning Treat a key like a password
Anyone who has the key can read what you allowed. Schuly shows it only once. If it leaks, revoke it.
:::

## Create a key

1. Open [app.schuly.dev](https://app.schuly.dev) and sign in.
2. In the sidebar, under **AI**, choose **MCP**.
3. Under **API keys**, choose **Create key**.
4. Enter a name, choose when the key expires, and set the permissions for each area.
5. Copy the key and store it safely. Schuly doesn't show it again.

Keys start with `schuly_pat_`. Older keys that start with `schuly_mcp_` keep working.

## Choose what a key can do

For each area, such as grades or exams, choose **Off**, **Read**, or **Read & write**. A key only works
where you allowed it, and you can change the permissions later. The change applies right away. The key
list shows where each key works (MCP, REST API) and its scopes.

## Call the API

Send the key as a bearer token:

```sh
curl -H "Authorization: Bearer schuly_pat_YOUR_KEY" https://<server>/api/Exams
```

Replace `<server>` with the address of your Schuly server. A key can only call the operations listed in
the public OpenAPI document, and each one needs the scope shown there. Any other endpoint answers
`403`. The document is at:

```text
https://<server>/openapi/public.json
```

## Limits

- Each key is limited to 120 requests per minute and 10,000 requests per day.
- You can have at most 10 active keys and create at most 10 keys per hour.
- Request bodies are limited to 1 MB.
- When you exceed a limit, the API answers `429` with a `Retry-After` header. Wait that many seconds, then retry.
- A key without an expiry date expires after 90 days.

## See activity and revoke a key

Open a key and choose **Recent activity** to see its latest calls: the surface (MCP or REST), the
method, the route, and the result. Schuly doesn't record request contents. To stop a key, choose **Revoke**.
It stops working immediately.
