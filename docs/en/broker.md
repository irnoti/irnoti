# Event broker

[← All categories](README.md) · [فارسی](../fa/broker.md) · **English** · [العربية](../ar/broker.md) · [Türkçe](../tr/broker.md) · [Русский](../ru/broker.md)

<div>

Click an item to open it.

</div>

<a id="broker-list"></a>
<details>
<summary><code>GET</code> <b>List services</b> — <code>/broker/bots</code></summary>

<div>

`GET /broker/bots`

Key scope: `broker.read` · Sandbox: No

List of the links registered in the broker, with service, dedicated link and status.

`entitled` indicates whether you currently have access to the broker. When the subscription/add-on is not active, links become `suspended`, and they come back automatically once it is active again.

**Response fields:** `entitled` current access to the broker, `needsSubscription` subscription required, `maxBots` the maximum number of bots and `bots` the list of bots.

**Fields of each bot:**
- `id` — bot ID in the broker; `service` — service type; `label` — display name; `username` — Telegram bot username (`null` for other services).
- `link` — the broker address you should use instead of the service's original address.
- `suspended` — `true` means the link is currently suspended (subscription/add-on not active) and requests are rejected.
- `syncing` — `true` means the link's state is not yet synchronized with your current access and will be corrected automatically soon.
- `syncError` — last synchronization error; `null` normally.
- `webhookUrl` / `webhookSetAt` — webhook address and the time it was set; `null` if not set.
- `createdAt` — creation time (ISO 8601, UTC).

**Example response**

```json
{
  "entitled": true,
  "needsSubscription": false,
  "maxBots": 3,
  "bots": [
    {
      "id": "31",
      "service": "telegram",
      "label": "ربات فروشگاه",
      "username": "my_shop_bot",
      "link": "https://broker.irnoti.com/b3f9a1c2/9e1f0c…",
      "suspended": false,
      "syncing": false,
      "syncError": null,
      "webhookUrl": null,
      "webhookSetAt": null,
      "createdAt": "2026-10-12T08:00:00.000Z"
    }
  ]
}
```

</div>
</details>


<a id="broker-get"></a>
<details>
<summary><code>GET</code> <b>View a bot</b> — <code>/broker/bots/{id}</code></summary>

<div>

`GET /broker/bots/{id}`

Key scope: `broker.read` · Sandbox: No

Details of a bot, including the link and the registered webhook address.

**Fields of each bot:**
- `id` — bot ID in the broker; `service` — service type; `label` — display name; `username` — Telegram bot username (`null` for other services).
- `link` — the broker address you should use instead of the service's original address.
- `suspended` — `true` means the link is currently suspended (subscription/add-on not active) and requests are rejected.
- `syncing` — `true` means the link's state is not yet synchronized with your current access and will be corrected automatically soon.
- `syncError` — last synchronization error; `null` normally.
- `webhookUrl` / `webhookSetAt` — webhook address and the time it was set; `null` if not set.
- `createdAt` — creation time (ISO 8601, UTC).

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Bot ID in the broker. |

**Path parameters**

```json
{
  "id": "31"
}
```

**Example response**

```json
{
  "id": "31",
  "label": "ربات فروشگاه",
  "username": "my_shop_bot",
  "link": "https://broker.irnoti.com/b3f9a1c2/9e1f0c…",
  "suspended": false,
  "syncing": false,
  "syncError": null,
  "webhookUrl": null,
  "webhookSetAt": null,
  "createdAt": "2026-10-12T08:00:00.000Z"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 404 | `` | Bot not found. |

</div>
</details>


<a id="broker-create"></a>
<details>
<summary><code>POST</code> <b>Register service</b> — <code>/broker/bots</code></summary>

<div>

`POST /broker/bots`

Key scope: `broker.write` · Sandbox: No

Choose the service, register its token or key, and get a dedicated link.

`service` is one of `telegram` (default), `gemini`, `openai`, `anthropic`, `groq`, `openrouter`, `mistral`, `deepseek`, `elevenlabs`, `github`, `stripe`, `sendgrid`. The credential is checked through the broker (Telegram with `getMe`, the others with a lightweight request to that service) and stored encrypted; it is never returned in responses. Put the link in place of the service's original address and do not send an authentication header. The `request`, `updates` and `webhook` methods are for `telegram` only. An API key works only when your subscription includes the "Web service key" and broker features.

**Response fields:** `id`, `service`, `label`, `username`, `link`, `webhookUrl` and `suspended`, as in the bot list. The token is never returned.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `service` | body | `string` | No | Service type; default telegram. |
| `label` | body | `string` | Yes | Custom name (maximum 80 characters). |
| `token` | body | `string` | Yes | Bot token (from BotFather) or the service's API key. |

**Example request**

```json
{
  "service": "openai",
  "label": "دستیار فروشگاه",
  "token": "sk-xxxxxxxxxxxxxxxxxxxxxxxxxxxx"
}
```

**Example response**

```json
{
  "id": "31",
  "service": "openai",
  "label": "دستیار فروشگاه",
  "username": null,
  "link": "https://broker.irnoti.com/ok3f9a1c2/9e1f0c…",
  "webhookUrl": null,
  "suspended": false
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 400 | `invalid_token` | The target service did not accept the credential. |
| 409 | `bot_limit` | You have reached the maximum number of links. |
| 409 | `bot_exists` | This bot has already been registered. |
| 403 | `subscription_required` | An active subscription is required. |

</div>
</details>


<a id="broker-rename"></a>
<details>
<summary><code>PATCH</code> <b>Edit name</b> — <code>/broker/bots/{id}</code></summary>

<div>

`PATCH /broker/bots/{id}`

Key scope: `broker.write` · Sandbox: No

Change the bot's display name.

A successful response has no body (204).

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Bot ID in the broker. |
| `label` | body | `string` | Yes | New name. |

**Path parameters**

```json
{
  "id": "31"
}
```

**Example request**

```json
{
  "label": "ربات پشتیبانی"
}
```

</div>
</details>


<a id="broker-token"></a>
<details>
<summary><code>PUT</code> <b>Replace token</b> — <code>/broker/bots/{id}/token</code></summary>

<div>

`PUT /broker/bots/{id}/token`

Key scope: `broker.write` · Sandbox: No

After generating a new token in BotFather, replace it for this same bot.

A new link is created, the previous registration is removed and the previous webhook is cleared (set it again).

**Response:** `link` — the new broker address; the previous address no longer works.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Bot ID in the broker. |
| `token` | body | `string` | Yes | New token. |

**Path parameters**

```json
{
  "id": "31"
}
```

**Example request**

```json
{
  "token": "987654321:BBxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
}
```

**Example response**

```json
{
  "link": "https://broker.irnoti.com/c7d2e4aa/1a2b3c…"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 409 | `same_token` | This is the same as the current token. |

</div>
</details>


<a id="broker-rotate"></a>
<details>
<summary><code>POST</code> <b>New link</b> — <code>/broker/bots/{id}/rotate</code></summary>

<div>

`POST /broker/bots/{id}/rotate`

Key scope: `broker.write` · Sandbox: No

If the link has leaked, create a fresh one; the previous link stops working.

**Response:** `link` — the new broker address for the same token; the previous address no longer works.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Bot ID in the broker. |

**Path parameters**

```json
{
  "id": "31"
}
```

**Example response**

```json
{
  "link": "https://broker.irnoti.com/b3f9a1c2/77aa00…"
}
```

</div>
</details>


<a id="broker-delete"></a>
<details>
<summary><code>DELETE</code> <b>Delete bot</b> — <code>/broker/bots/{id}</code></summary>

<div>

`DELETE /broker/bots/{id}`

Key scope: `broker.write` · Sandbox: No

Remove the bot from the broker; the link and the broker registration are deleted.

A successful response has no body (204). The bot itself remains untouched in Telegram.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Bot ID in the broker. |

**Path parameters**

```json
{
  "id": "31"
}
```

</div>
</details>


<a id="broker-request"></a>
<details>
<summary><code>POST</code> <b>Send a request to Telegram</b> — <code>/broker/bots/{id}/request</code></summary>

<div>

`POST /broker/bots/{id}/request`

Key scope: `broker.request` · Sandbox: No

Run any Bot API method (sendMessage, sendPhoto, getChat, …) through the broker (telegram service only).

`method` is the Telegram method name and `params` its parameters (JSON). Telegram's own reply is returned in `response` and its HTTP code in `status`; Telegram errors also come back here. Direct file upload (multipart) is not supported; provide a `file_id` or URL, or work directly with the bot link. The `logOut` and `close` methods are not allowed, and `setWebhook` / `deleteWebhook` are recorded just like the webhook endpoints.

**Response:** `status` is the HTTP code returned by the target service and `response` is the body of that reply (unchanged).

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Bot ID in the broker. |
| `method` | body | `string` | Yes | Bot API method name. |
| `params` | body | `object` | No | Method parameters. |

**Path parameters**

```json
{
  "id": "31"
}
```

**Example request**

```json
{
  "method": "sendMessage",
  "params": {
    "chat_id": 123456789,
    "text": "سلام از ایران 👋"
  }
}
```

**Example response**

```json
{
  "status": 200,
  "response": {
    "ok": true,
    "result": {
      "message_id": 55,
      "chat": {
        "id": 123456789
      },
      "text": "سلام از ایران 👋"
    }
  }
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 400 | `invalid_method` | The method name is invalid or not allowed. |
| 403 | `subscription_required` | The broker subscription or add-on is not active. |
| 503 | `broker_unavailable` | Could not connect to the broker; try again shortly. |

</div>
</details>


<a id="broker-updates"></a>
<details>
<summary><code>POST</code> <b>Receive updates (polling)</b> — <code>/broker/bots/{id}/updates</code></summary>

<div>

`POST /broker/bots/{id}/updates`

Key scope: `broker.request` · Sandbox: No

Read the messages the bot has received (getUpdates), without needing a webhook server.

Works only when no webhook is set (a Telegram rule). To acknowledge receipt, set `offset` to the last `update_id` + 1. `timeout` of up to 25 seconds for long polling.

**Response:** `status` is the HTTP code returned by the target service and `response` is the body of that reply (unchanged).

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Bot ID in the broker. |
| `offset` | body | `number` | No | ID of the first update wanted. |
| `limit` | body | `number` | No | 1 to 100 (default 100). |
| `timeout` | body | `number` | No | Seconds, maximum 25. |
| `allowedUpdates` | body | `string[]` | No | Types of updates wanted. |

**Path parameters**

```json
{
  "id": "31"
}
```

**Example request**

```json
{
  "limit": 10,
  "timeout": 10
}
```

**Example response**

```json
{
  "status": 200,
  "response": {
    "ok": true,
    "result": [
      {
        "update_id": 801,
        "message": {
          "message_id": 5,
          "text": "سلام",
          "chat": {
            "id": 123456789
          }
        }
      }
    ]
  }
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 200 | `` | If a webhook is active, Telegram returns a 409 error in response; delete the webhook first. |

</div>
</details>


<a id="broker-webhook-get"></a>
<details>
<summary><code>GET</code> <b>Webhook status</b> — <code>/broker/bots/{id}/webhook</code></summary>

<div>

`GET /broker/bots/{id}/webhook`

Key scope: `broker.read` · Sandbox: No

The configured callback address (webhook) and its delivery status.

`url` is your own server's address (not the broker's internal address). `info` is Telegram's getWebhookInfo response (queued updates, last error).

**Response fields:** `url` your webhook address, `setAt` time it was set, `status` Telegram's HTTP code and `info` the `getWebhookInfo` body.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Bot ID in the broker. |

**Path parameters**

```json
{
  "id": "31"
}
```

**Example response**

```json
{
  "url": "https://shop.example.ir/telegram",
  "setAt": "2026-10-12T08:30:00.000Z",
  "status": 200,
  "info": {
    "ok": true,
    "result": {
      "url": "https://shop.example.ir/telegram",
      "pending_update_count": 0
    }
  }
}
```

</div>
</details>


<a id="broker-webhook-set"></a>
<details>
<summary><code>PUT</code> <b>Set callback address (webhook)</b> — <code>/broker/bots/{id}/webhook</code></summary>

<div>

`PUT /broker/bots/{id}/webhook`

Key scope: `broker.write` · Sandbox: No

Provide your own server's address; Telegram updates are POSTed to it through the broker.

The address must be a public http/https address (internal network addresses are rejected). If you provide `secretToken`, the broker sends it in the `X-Telegram-Bot-Api-Secret-Token` header of every request so you can verify authenticity. The address is also shown in the panel. Your server's response (for example an inline reply) is passed back to Telegram.

**Response:** `status` is the HTTP code returned by the target service and `response` is the body of that reply (unchanged).

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Bot ID in the broker. |
| `url` | body | `string` | Yes | Your server's webhook address. |
| `secretToken` | body | `string` | No | Maximum 256 characters: Latin letters, digits, _ and -. |
| `allowedUpdates` | body | `string[]` | No | For example ["message", "callback_query"]. |
| `dropPendingUpdates` | body | `boolean` | No | Clear pending updates. |

**Path parameters**

```json
{
  "id": "31"
}
```

**Example request**

```json
{
  "url": "https://shop.example.ir/telegram",
  "secretToken": "my_secret_123"
}
```

**Example response**

```json
{
  "status": 200,
  "response": {
    "ok": true,
    "result": true,
    "description": "Webhook was set"
  }
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 400 | `invalid_webhook_url` | The address is invalid or internal. |

</div>
</details>


<a id="broker-webhook-delete"></a>
<details>
<summary><code>DELETE</code> <b>Delete webhook</b> — <code>/broker/bots/{id}/webhook</code></summary>

<div>

`DELETE /broker/bots/{id}/webhook`

Key scope: `broker.write` · Sandbox: No

Remove the webhook (to use getUpdates).

Optional body: `{ "dropPendingUpdates": true }`.

**Response:** `status` is the HTTP code returned by the target service and `response` is the body of that reply (unchanged).

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Bot ID in the broker. |

**Path parameters**

```json
{
  "id": "31"
}
```

**Example response**

```json
{
  "status": 200,
  "response": {
    "ok": true,
    "result": true
  }
}
```

</div>
</details>


<a id="broker-move"></a>
<details>
<summary><code>POST</code> <b>Transfer bot to a project</b> — <code>/broker/bots/{id}/move</code></summary>

<div>

`POST /broker/bots/{id}/move`

Key scope: `broker.write` · Sandbox: No

Transfers the bot to an organizational project.

Only the account owner can do this. After the transfer, project members have access to the bot according to their roles.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Bot ID. |
| `projectId` | body | `string` | Yes | Destination project ID. |

**Path parameters**

```json
{
  "id": "31"
}
```

**Example request**

```json
{
  "projectId": "4"
}
```

**Example response**

```json
{
  "id": "31",
  "projectId": "4"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The bot or project was not found or does not belong to you. |

</div>
</details>
