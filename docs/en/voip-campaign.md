# VoIP: call campaigns and voice verification

[← All categories](README.md) · [فارسی](../fa/voip-campaign.md) · **English** · [العربية](../ar/voip-campaign.md) · [Türkçe](../tr/voip-campaign.md) · [Русский](../ru/voip-campaign.md)

<div>

Click an item to open it.

</div>

<a id="voip-camp-list"></a>
<details>
<summary><code>GET</code> <b>Call campaigns</b> — <code>/voip/campaigns</code></summary>

<div>

`GET /voip/campaigns`

Key scope: `sms.read` · Sandbox: No

Message broadcast and phone survey campaigns.

Status: draft, running, paused, finished, cancelled.

**Example response**

```json
[
  {
    "id": "5",
    "name": "یادآوری قسط",
    "kind": "broadcast",
    "status": "running"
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


<a id="voip-camp-create"></a>
<details>
<summary><code>POST</code> <b>Create call campaign</b> — <code>/voip/campaigns</code></summary>

<div>

`POST /voip/campaigns`

Key scope: `sms.send` · Sandbox: No

Creates a campaign; it starts with `start`.

A survey must have at least one option defined. Limit: 10 per minute. The cost is reserved at start.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `name` | body | `string` | Yes | Name (≤120). |
| `kind` | body | `string` | Yes | `broadcast` (message broadcast) or `survey` (keypress survey). |
| `script` | body | `object` | Yes | Speech text or audio file; for a survey, the options (`options`: key → label). |
| `numbers` | body | `string[]` | No | Numbers. |
| `contactGroupId` | body | `string` | No | Phonebook group. One of `numbers` or `contactGroupId` is required. |
| `callerId` | body | `string` | No | Caller ID number. |
| `window` | body | `object` | No | Allowed calling window (hours of the day). |
| `concurrency` | body | `integer` | No | Concurrent calls (default 3). |
| `cps` | body | `integer` | No | Calls per second (default 1). |
| `maxAttempts` | body | `integer` | No | Number of attempts (default 2). |
| `retryDelayMin` | body | `integer` | No | Retry interval (minutes, default 30). |

**Example request**

```json
{
  "name": "نظرسنجی رضایت",
  "kind": "survey",
  "script": {
    "text": "برای رضایت یک و برای نارضایتی دو را بزنید",
    "options": {
      "1": "راضی",
      "2": "ناراضی"
    }
  },
  "numbers": [
    "09121234567"
  ]
}
```

**Example response**

```json
{
  "id": "5",
  "status": "draft"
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


<a id="voip-camp-get"></a>
<details>
<summary><code>GET</code> <b>Campaign details</b> — <code>/voip/campaigns/{id}</code></summary>

<div>

`GET /voip/campaigns/{id}`

Key scope: `sms.read` · Sandbox: No

Campaign progress and counters.

The response also has the number of targets by status (`pending`, `dialing`, `answered`, `noanswer`, `failed`, `skipped`).

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Campaign ID. |

**Path parameters**

```json
{
  "id": "5"
}
```

**Example response**

```json
{
  "id": "5",
  "name": "نظرسنجی رضایت",
  "status": "running",
  "counts": {
    "pending": 10,
    "answered": 32,
    "noanswer": 5
  }
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The campaign was not found or does not belong to you. |

</div>
</details>


<a id="voip-camp-targets"></a>
<details>
<summary><code>GET</code> <b>Campaign audience</b> — <code>/voip/campaigns/{id}/targets</code></summary>

<div>

`GET /voip/campaigns/{id}/targets`

Key scope: `sms.read` · Sandbox: No

Call status for each number.

Filtered with `status` and paginated with `before`.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Campaign ID. |
| `status` | query | `string` | No | Target status. |
| `before` | query | `string` | No | Only smaller IDs. |

**Path parameters**

```json
{
  "id": "5"
}
```

**Example response**

```json
[
  {
    "id": "801",
    "number": "09121234567",
    "status": "answered",
    "dtmf": "1",
    "attempts": 1
  }
]
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The campaign was not found or does not belong to you. |

</div>
</details>


<a id="voip-camp-results"></a>
<details>
<summary><code>GET</code> <b>Campaign results</b> — <code>/voip/campaigns/{id}/results</code></summary>

<div>

`GET /voip/campaigns/{id}/results`

Key scope: `sms.read` · Sandbox: No

Summary of results and the distribution of survey answers.

The number of selections is returned for each option.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Campaign ID. |

**Path parameters**

```json
{
  "id": "5"
}
```

**Example response**

```json
{
  "answered": 32,
  "options": {
    "1": 20,
    "2": 12
  },
  "cost": "640000"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The campaign was not found or does not belong to you. |

</div>
</details>


<a id="voip-camp-start"></a>
<details>
<summary><code>POST</code> <b>Start campaign</b> — <code>/voip/campaigns/{id}/start</code></summary>

<div>

`POST /voip/campaigns/{id}/start`

Key scope: `sms.send` · Sandbox: No

Starts the campaign and reserves the cost.

The campaign's new status is returned.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Campaign ID. |

**Path parameters**

```json
{
  "id": "5"
}
```

**Example response**

```json
{
  "id": "5",
  "status": "running"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The campaign was not found or does not belong to you. |
| 409 | `conflict` | The campaign's status does not allow this action. |
| 402 | `insufficient_balance` | Insufficient credit. |

</div>
</details>


<a id="voip-camp-pause"></a>
<details>
<summary><code>POST</code> <b>Pause campaign</b> — <code>/voip/campaigns/{id}/pause</code></summary>

<div>

`POST /voip/campaigns/{id}/pause`

Key scope: `sms.send` · Sandbox: No

Stops new calls.

The campaign's new status is returned.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Campaign ID. |

**Path parameters**

```json
{
  "id": "5"
}
```

**Example response**

```json
{
  "id": "5",
  "status": "paused"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The campaign was not found or does not belong to you. |
| 409 | `conflict` | The campaign's status does not allow this action. |

</div>
</details>


<a id="voip-camp-cancel"></a>
<details>
<summary><code>POST</code> <b>Cancel campaign</b> — <code>/voip/campaigns/{id}/cancel</code></summary>

<div>

`POST /voip/campaigns/{id}/cancel`

Key scope: `sms.send` · Sandbox: No

Ends the campaign and refunds the remaining cost.

The campaign's new status is returned.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Campaign ID. |

**Path parameters**

```json
{
  "id": "5"
}
```

**Example response**

```json
{
  "id": "5",
  "status": "cancelled"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The campaign was not found or does not belong to you. |
| 409 | `conflict` | The campaign's status does not allow this action. |

</div>
</details>


<a id="voice-confirm-create"></a>
<details>
<summary><code>POST</code> <b>Phone confirmation</b> — <code>/voice-confirm</code></summary>

<div>

`POST /voice-confirm`

Key scope: `sms.send` · Sandbox: No

Calls the person so they can type a code or choose an option.

Suited to confirming a payment, order or identity. Get the result with `GET /voice-confirm/{id}`. Limit: 20 per minute.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `to` | body | `string` | Yes | Recipient's number. |
| `mode` | body | `string` | Yes | `code` (the user types a code) or `choice` (selection by keypress). |
| `prompt` | body | `object` | Yes | Opening message: speech text or audio file. |
| `code` | body | `string` | No | `code` mode: the digits (3 to 8) the user must enter. |
| `options` | body | `object` | No | `choice` mode: key → label (2 to 9 options). |
| `transfers` | body | `object` | No | `choice` mode: key → extension to connect to. |

**Example request**

```json
{
  "to": "09121234567",
  "mode": "choice",
  "prompt": {
    "text": "سفارش شما را تأیید می‌کنید؟ یک برای بله و دو برای خیر"
  },
  "options": {
    "1": "بله",
    "2": "خیر"
  }
}
```

**Example response**

```json
{
  "id": "17",
  "status": "calling"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 400 | `validation_error` | The input is invalid (details in the response). |
| 402 | `insufficient_balance` | Insufficient credit. |
| 429 | `rate_limited` | The number of requests exceeded the allowed limit; try again after the `Retry-After` time. |

</div>
</details>


<a id="voice-confirm-list"></a>
<details>
<summary><code>GET</code> <b>List phone confirmations</b> — <code>/voice-confirm</code></summary>

<div>

`GET /voice-confirm`

Key scope: `sms.read` · Sandbox: No

Recent confirmations and their status.

Status: `calling`, `confirmed`, `rejected`, `no_answer`, `failed`.

**Example response**

```json
[
  {
    "id": "17",
    "to": "09121234567",
    "status": "confirmed",
    "answer": "1"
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


<a id="voice-confirm-get"></a>
<details>
<summary><code>GET</code> <b>Phone confirmation result</b> — <code>/voice-confirm/{id}</code></summary>

<div>

`GET /voice-confirm/{id}`

Key scope: `sms.read` · Sandbox: No

Status and the recipient's answer.

In `code` mode the result is only confirmed or rejected, not the code entered.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Confirmation ID. |

**Path parameters**

```json
{
  "id": "17"
}
```

**Example response**

```json
{
  "id": "17",
  "status": "confirmed",
  "answer": "1"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The confirmation was not found or does not belong to you. |

</div>
</details>


<a id="voip-otp-voices"></a>
<details>
<summary><code>GET</code> <b>Voice verification code voices</b> — <code>/voip/otp-voices</code></summary>

<div>

`GET /voip/otp-voices`

Key scope: `sms.read` · Sandbox: No

List of ready-made voices for voice OTP.

Pass the `code` value in the `voice` field of `POST /voip/otp`; without it, the default voice is used.

**Example response**

```json
[
  {
    "code": "fa-female",
    "nameFa": "فارسی - خانم",
    "description": null,
    "isDefault": true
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
