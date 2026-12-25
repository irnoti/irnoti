# VoIP: call notifications and dial codes

[← All categories](README.md) · [فارسی](../fa/voip-notify.md) · **English** · [العربية](../ar/voip-notify.md) · [Türkçe](../tr/voip-notify.md) · [Русский](../ru/voip-notify.md)

<div>

Click an item to open it.

</div>

<a id="voip-secret-list"></a>
<details>
<summary><code>GET</code> <b>Webhook signing secrets</b> — <code>/voip/notify/secrets</code></summary>

<div>

`GET /voip/notify/secrets`

Key scope: `sms.read` · Sandbox: No

The secrets used to sign call webhook notifications.

The secret value is not returned.

**Example response**

```json
[
  {
    "id": "3",
    "name": "CRM",
    "createdAt": "2026-10-01T08:00:00.000Z"
  }
]
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |

</div>
</details>


<a id="voip-secret-create"></a>
<details>
<summary><code>POST</code> <b>Create a signing secret</b> — <code>/voip/notify/secrets</code></summary>

<div>

`POST /voip/notify/secrets`

Key scope: `sms.send` · Sandbox: No

Creates a new secret and shows it only this one time.

If you do not provide `value`, one is generated automatically (16 to 200 characters). Limit 20 per minute.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `name` | body | `string` | Yes | Name (≤60). |
| `value` | body | `string` | No | Custom value. |

**Example request**

```json
{
  "name": "CRM"
}
```

**Example response**

```json
{
  "id": "3",
  "name": "CRM",
  "value": "whsec_…"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 400 | `validation_error` | The input is invalid (details in the response). |
| 429 | `rate_limited` | The number of requests exceeded the allowed limit; try again after the `Retry-After` time. |

</div>
</details>


<a id="voip-secret-delete"></a>
<details>
<summary><code>DELETE</code> <b>Delete a signing secret</b> — <code>/voip/notify/secrets/{id}</code></summary>

<div>

`DELETE /voip/notify/secrets/{id}`

Key scope: `sms.send` · Sandbox: No

Deletes the secret.

Response with no body (204). Notifications that used it are no longer signed.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Secret ID. |

**Path parameters**

```json
{
  "id": "3"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The secret was not found or does not belong to you. |

</div>
</details>


<a id="voip-notify-jobs"></a>
<details>
<summary><code>GET</code> <b>Recent notifications</b> — <code>/voip/notify/jobs</code></summary>

<div>

`GET /voip/notify/jobs`

Key scope: `sms.read` · Sandbox: No

The most recently sent notifications (webhook, SMS, email) for calls.

Each notification is a persisted job (once per call and stage) that is attempted several times. The call never waits for it.

**Example response**

```json
[
  {
    "id": "41",
    "channel": "webhook",
    "status": "sent",
    "attempts": 1,
    "createdAt": "2026-10-30T09:00:00.000Z"
  }
]
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |

</div>
</details>


<a id="voip-da-list"></a>
<details>
<summary><code>GET</code> <b>Dial codes</b> — <code>/voip/dial-actions</code></summary>

<div>

`GET /voip/dial-actions`

Key scope: `sms.read` · Sandbox: No

Codes that trigger a notification when dialled on a softphone.

For example, dialling `*77` during a call sends the status to your CRM.

**Example response**

```json
[
  {
    "id": "5",
    "code": "*77",
    "name": "اعلان به CRM",
    "enabled": true
  }
]
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |

</div>
</details>


<a id="voip-da-create"></a>
<details>
<summary><code>POST</code> <b>Create a dial code</b> — <code>/voip/dial-actions</code></summary>

<div>

`POST /voip/dial-actions`

Key scope: `sms.send` · Sandbox: No

A new code and notification.

Limit 20 per minute.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `code` | body | `string` | Yes | Dial code (e.g. `*77`). |
| `name` | body | `string` | Yes | Name (≤80). |
| `notify` | body | `object` | Yes | Notification definition: channel (`webhook`, `sms` or `email`) and destination. |
| `enabled` | body | `boolean` | No | Enabled (default true). |

**Example request**

```json
{
  "code": "*77",
  "name": "اعلان به CRM",
  "notify": {
    "channel": "webhook",
    "url": "https://crm.example.com/hook",
    "secretId": "3"
  },
  "enabled": true
}
```

**Example response**

```json
{
  "id": "5",
  "code": "*77"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 400 | `validation_error` | The input is invalid (details in the response). |
| 409 | `conflict` | This code is already defined. |
| 429 | `rate_limited` | The number of requests exceeded the allowed limit; try again after the `Retry-After` time. |

</div>
</details>


<a id="voip-da-update"></a>
<details>
<summary><code>PUT</code> <b>Edit a dial code</b> — <code>/voip/dial-actions/{id}</code></summary>

<div>

`PUT /voip/dial-actions/{id}`

Key scope: `sms.send` · Sandbox: No

Overwrites the definition.

Response with no body (204).

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Code ID. |
| `code` | body | `string` | Yes | Dial code (e.g. `*77`). |
| `name` | body | `string` | Yes | Name (≤80). |
| `notify` | body | `object` | Yes | Notification definition: channel (`webhook`, `sms` or `email`) and destination. |
| `enabled` | body | `boolean` | No | Enabled (default true). |

**Path parameters**

```json
{
  "id": "5"
}
```

**Example request**

```json
{
  "code": "*77",
  "name": "اعلان به CRM",
  "notify": {
    "channel": "webhook",
    "url": "https://crm.example.com/hook",
    "secretId": "3"
  },
  "enabled": true
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 400 | `validation_error` | The input is invalid (details in the response). |
| 404 | `not_found` | The code was not found or does not belong to you. |

</div>
</details>


<a id="voip-da-delete"></a>
<details>
<summary><code>DELETE</code> <b>Delete a dial code</b> — <code>/voip/dial-actions/{id}</code></summary>

<div>

`DELETE /voip/dial-actions/{id}`

Key scope: `sms.send` · Sandbox: No

Deletes the code.

Response with no body (204).

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Code ID. |

**Path parameters**

```json
{
  "id": "5"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The code was not found or does not belong to you. |

</div>
</details>
