# VoIP: call recording and voice messages

[← All categories](README.md) · [فارسی](../fa/voip-records.md) · **English** · [العربية](../ar/voip-records.md) · [Türkçe](../tr/voip-records.md) · [Русский](../ru/voip-records.md)

<div>

Click an item to open it.

</div>

<a id="voip-rec-list"></a>
<details>
<summary><code>GET</code> <b>Recordings and voice messages</b> — <code>/voip/recordings</code></summary>

<div>

`GET /voip/recordings`

Key scope: `sms.read` · Sandbox: No

Call recordings and voicemail box.

`kind=call|voicemail`, `unheard=1` unheard only, `search` in number and transcript text.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `kind` | query | `string` | No | `call` or `voicemail`. |
| `search` | query | `string` | No | Search term (2 to 100 characters). |
| `before` | query | `string` | No | Only smaller IDs. |
| `unheard` | query | `string` | No | `1` or `true`. |

**Query parameters**

```json
{
  "kind": "voicemail",
  "unheard": "1"
}
```

**Example response**

```json
[
  {
    "id": "33",
    "kind": "voicemail",
    "from": "09121234567",
    "durationSec": 24,
    "heard": false,
    "transcript": null,
    "createdAt": "2026-10-30T09:12:00.000Z"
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


<a id="voip-rec-get"></a>
<details>
<summary><code>GET</code> <b>Recording details</b> — <code>/voip/recordings/{id}</code></summary>

<div>

`GET /voip/recordings/{id}`

Key scope: `sms.read` · Sandbox: No

Properties of a recording or voice message.

The audio file is obtained with a temporary link (`link`).

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Recording ID. |

**Path parameters**

```json
{
  "id": "33"
}
```

**Example response**

```json
{
  "id": "33",
  "kind": "voicemail",
  "durationSec": 24,
  "transcript": null
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The recording was not found or does not belong to you. |

</div>
</details>


<a id="voip-rec-link"></a>
<details>
<summary><code>POST</code> <b>Temporary listening link</b> — <code>/voip/recordings/{id}/link</code></summary>

<div>

`POST /voip/recordings/{id}/link`

Key scope: `sms.read` · Sandbox: No

A short-lived, keyless URL for playing the file.

The link expires after `expiresAt`; generate it for the end user rather than storing it permanently.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Recording ID. |

**Path parameters**

```json
{
  "id": "33"
}
```

**Example response**

```json
{
  "url": "/api/v1/public/voip-recordings/tok_abc",
  "expiresAt": "2026-10-30T10:30:00.000Z"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The recording was not found or does not belong to you. |

</div>
</details>


<a id="voip-rec-transcribe"></a>
<details>
<summary><code>POST</code> <b>Transcribe recording</b> — <code>/voip/recordings/{id}/transcribe</code></summary>

<div>

`POST /voip/recordings/{id}/transcribe`

Key scope: `sms.send` · Sandbox: No

Converts the recording to text.

The cost is deducted from AI credit. Limit: 20 per minute.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Recording ID. |

**Path parameters**

```json
{
  "id": "33"
}
```

**Example response**

```json
{
  "id": "33",
  "transcript": "سلام، لطفاً با من تماس بگیرید."
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The recording was not found or does not belong to you. |
| 402 | `insufficient_balance` | Insufficient credit. |
| 429 | `rate_limited` | The number of requests exceeded the allowed limit; try again after the `Retry-After` time. |

</div>
</details>


<a id="voip-rec-delete"></a>
<details>
<summary><code>DELETE</code> <b>Delete recording</b> — <code>/voip/recordings/{id}</code></summary>

<div>

`DELETE /voip/recordings/{id}`

Key scope: `sms.send` · Sandbox: No

Permanently deletes the recording.

Response with no body (204).

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Recording ID. |

**Path parameters**

```json
{
  "id": "33"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The recording was not found or does not belong to you. |

</div>
</details>
