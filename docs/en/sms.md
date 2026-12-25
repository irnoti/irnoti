# SMS

[← All categories](README.md) · [فارسی](../fa/sms.md) · **English** · [العربية](../ar/sms.md) · [Türkçe](../tr/sms.md) · [Русский](../ru/sms.md)

<div>

Click an item to open it.

</div>

<a id="send-sos"></a>
<details>
<summary><code>POST</code> <b>Guaranteed delivery (SOS)</b> — <code>/sms/sos</code></summary>

<div>

`POST /sms/sos`

Key scope: `sms.send` · Sandbox: No

Send critical messages over the platform's routes with automatic provider failover.

Unlike a normal send, which depends on your line's provider, the message is sent over the platform's active routes (in priority order), and if one provider fails, the next one is tried automatically. For urgent messages only, with a maximum of 200 recipients; it is billed at a separate tariff (`sms.sos`), and if no SOS tariff is defined for your user group you receive a 422 error.

**Response fields:** `batchId`, `count`, `totalPrice` and `replayed`, as in `POST /sms/send`. Track the status of each message with `GET /sms/messages/{id}`.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `to` | body | `string \| string[]` | Yes | Recipient number(s); maximum 200. |
| `text` | body | `string` | Yes | Message text (maximum 1000 characters). |
| `Idempotency-Key` | header | `string` | No | Unique key (maximum 100 characters). Sending again with the same key does not create a duplicate message and returns the previous result. |

**Headers**

```json
{
  "Idempotency-Key": "alert-77"
}
```

**Example request**

```json
{
  "to": [
    "09121234567"
  ],
  "text": "هشدار: قطعی سرویس"
}
```

**Example response**

```json
{
  "batchId": "920",
  "count": 1,
  "totalPrice": "5000",
  "replayed": false
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 400 | `validation_error` | More than 200 recipients, or invalid input. |
| 402 | `insufficient_balance` | Insufficient credit. |
| 409 | `conflict` | No sending route is currently available. |
| 422 | `no_price` | No tariff is defined for the SOS service. |

</div>
</details>


<a id="send-sms"></a>
<details>
<summary><code>POST</code> <b>Send SMS</b> — <code>/sms/send</code></summary>

<div>

`POST /sms/send`

Key scope: `sms.send` · Sandbox: Yes

Send one text to one or more recipients, or to phonebook groups.

Sends the text to the recipient numbers. Numbers are normalized automatically and duplicates are removed; if even one number is invalid, the whole request is rejected and nothing is charged. The cost is reserved before sending and finalized after sending; failed messages are refunded automatically. To test at no cost, use a test key and `lineId: "sandbox"`.

**Response fields:**
- `batchId` — send batch ID; used to cancel/pause/resume (`/sms/batches/{id}/…`) and for tracking. View the messages of each batch with `GET /sms/messages`.
- `count` — number of messages recorded (after removing duplicates and blocked items).
- `totalPrice` — total reserved cost in rial (string).
- `replayed` — `true` means this same `Idempotency-Key` had already been recorded and the result of that earlier send was returned; no new message was created and nothing was charged.
- `scheduledAt` — only for scheduled sends.
- `blocked` — only when the firewall has rejected some messages; their count (they are not charged).
- `held` — only when the firewall has held some messages for review; their count.

A successful response means the messages were **accepted and queued**, not that they were delivered; check the status of each message with `GET /sms/messages/{id}` (`queued` → `sent` → `delivered` or `failed`).

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `lineId` | body | `string` | Yes | Sender line ID (from `GET /sms/lines`). For a test key, use `sandbox`. |
| `to` | body | `string \| string[]` | No | Recipient number(s); the formats `09121234567`, `+989121234567` and Persian digits are accepted. Maximum 10,000 numbers. |
| `groupIds` | body | `string[]` | No | Phonebook group IDs; unsubscribed contacts are removed. At least one of `to` or `groupIds` is required. |
| `text` | body | `string` | Yes | Message text (maximum 1000 characters). Persian: 70 characters in a single-part message and 67 characters per part of a multipart message. |
| `scheduledAt` | body | `string (ISO 8601)` | No | Future send time (at least 1 minute and at most 60 days ahead). The cost is reserved immediately and the message is sent at the scheduled time; until then it can be cancelled with `POST /sms/batches/{batchId}/cancel`. List: `GET /sms/scheduled`. |
| `gradual` | body | `{ chunkSize, intervalMinutes }` | No | Gradual sending: every `intervalMinutes` minutes (1 to 1440), `chunkSize` messages (1 to 10,000) are released. The total cost is reserved up front; pause/resume/cancel: `POST /sms/batches/{batchId}/pause\|resume\|cancel` (cancel refunds only the remainder). Can be combined with `scheduledAt`. |
| `sosFallback` | body | `boolean` | No | If the message ultimately does not arrive (the provider rejects it or a "not delivered" report comes back), resend it once via guaranteed delivery (SOS) over SOS lines at the SOS tariff. Default false. |
| `Idempotency-Key` | header | `string` | No | Unique key (maximum 100 characters). Sending again with the same key does not create a duplicate message and returns the previous result. |

**Headers**

```json
{
  "Idempotency-Key": "order-1042"
}
```

**Example request**

```json
{
  "lineId": "1",
  "to": [
    "09121234567",
    "09351234567"
  ],
  "text": "سفارش شما ارسال شد"
}
```

**Example response**

```json
{
  "batchId": "918",
  "count": 2,
  "totalPrice": "1960",
  "replayed": false
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 400 | `invalid_recipients` | One or more numbers are invalid (listed in `details`). |
| 402 | `insufficient_balance` | Insufficient credit. |
| 403 | `` | Account identity verification is not complete, or the key lacks the `sms.send` scope. |
| 404 | `` | The line does not exist or is not available to you. |
| 422 | `no_price` | No tariff is defined for this service. |

</div>
</details>


<a id="quote-sms"></a>
<details>
<summary><code>POST</code> <b>Cost estimate</b> — <code>/sms/quote</code></summary>

<div>

`POST /sms/quote`

Key scope: `sms.read` · Sandbox: Yes

Returns the exact cost of a send without sending and without deducting credit.

Performs the same calculation as `POST /sms/send` (number of parts, operator tariff and volume) but creates nothing.

**Response fields:**
- `count` — number of valid recipients (after removing duplicates).
- `parts` — number of SMS parts per recipient (based on length and character type).
- `totalPrice` — total cost in rial (string).
- `blocked` / `held` — only when the firewall rejects or holds some messages.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `lineId` | body | `string` | Yes | Sender line ID. |
| `to` | body | `string \| string[]` | No | Recipients. |
| `groupIds` | body | `string[]` | No | Phonebook groups. |
| `text` | body | `string` | Yes | Message text. |

**Example request**

```json
{
  "lineId": "1",
  "to": [
    "09121234567"
  ],
  "text": "سلام"
}
```

**Example response**

```json
{
  "count": 1,
  "parts": 1,
  "totalPrice": "980"
}
```

</div>
</details>


<a id="send-pattern"></a>
<details>
<summary><code>POST</code> <b>Send pattern (template)</b> — <code>/sms/pattern</code></summary>

<div>

`POST /sms/pattern`

Key scope: `sms.send` · Sandbox: Yes

Send a message based on an approved template with parameter substitution — suited to verification codes and transactional messages.

First create the template in the panel ("Message templates") and wait for approval. Variables are written in the text as `{name}` and must all be supplied in `params`.

**Response fields:**
- `batchId` — send batch ID; used to cancel/pause/resume (`/sms/batches/{id}/…`) and for tracking. View the messages of each batch with `GET /sms/messages`.
- `count` — number of messages recorded (after removing duplicates and blocked items).
- `totalPrice` — total reserved cost in rial (string).
- `replayed` — `true` means this same `Idempotency-Key` had already been recorded and the result of that earlier send was returned; no new message was created and nothing was charged.
- `scheduledAt` — only for scheduled sends.
- `blocked` — only when the firewall has rejected some messages; their count (they are not charged).
- `held` — only when the firewall has held some messages for review; their count.

A successful response means the messages were **accepted and queued**, not that they were delivered; check the status of each message with `GET /sms/messages/{id}` (`queued` → `sent` → `delivered` or `failed`).

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `code` | body | `string` | Yes | The template code shown after you create the template in the panel. |
| `to` | body | `string` | Yes | Recipient number (one number). |
| `params` | body | `object` | No | Values of the template variables, for example `{"code": "4821"}`. |
| `sosFallback` | body | `boolean` | No | SOS fallback for this send; if omitted, the template's own setting (on/off in the panel) applies. The SOS message is sent with the same rendered text. |
| `Idempotency-Key` | header | `string` | No | Unique key (maximum 100 characters). Sending again with the same key does not create a duplicate message and returns the previous result. |

**Example request**

```json
{
  "code": "k3f9a2",
  "to": "09121234567",
  "params": {
    "code": "4821"
  }
}
```

**Example response**

```json
{
  "batchId": "919",
  "count": 1,
  "totalPrice": "980",
  "replayed": false
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 400 | `missing_params` | One of the template variables is missing from `params`. |
| 403 | `` | The template has not been approved yet. |
| 404 | `` | Template not found. |

</div>
</details>


<a id="list-messages"></a>
<details>
<summary><code>GET</code> <b>Message list</b> — <code>/sms/messages</code></summary>

<div>

`GET /sms/messages`

Key scope: `sms.read` · Sandbox: Yes

Recently sent messages with delivery status.

Newest first. For pagination use `before` (the ID of the last message on the previous page). The output is an array of messages.

**Fields of each message:**
- `id` — message ID (string).
- `kind` — type: `normal` (regular send), `pattern` (pattern/template), `bulk` (bulk send).
- `to` — recipient number; `body` — message text; `parts` — number of SMS parts (message length).
- `totalPrice` — total cost in rial, as a string.
- `status` — message status (see the table below).
- `error` — reason for failure or expiry; `null` in all other cases.
- `sandbox` — `true` means it was sent with a test key and had no cost.
- `createdAt` message recorded, `sentAt` handed to the operator, `deliveredAt` delivered to the recipient (ISO 8601, UTC); `null` until that stage is reached.

**`status` values:**
- `scheduled` — scheduled; its send time has not yet arrived (the cost is reserved).
- `queued` — in the send queue.
- `sent` — handed to the operator; awaiting the delivery report for the recipient.
- `delivered` — reached the recipient's phone (final status).
- `failed` — sending or delivery failed; the reason is in `error` and the cost (per the line's setting) is returned to the wallet (final status).
- `blocked` — the firewall blocked the message or its content and it was not sent (final status).
- `expired` — no final report arrived from the operator within the deadline; delivery is unknown (final status).
- `cancelled` — cancelled before sending and the reserved cost was refunded (final status).

Normal path: `queued` → `sent` → `delivered` or `failed`. In test (sandbox) mode the message becomes `delivered` immediately.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `take` | query | `integer` | No | Count (default 50, maximum 200). |
| `before` | query | `string` | No | Only messages with a smaller ID. |

**Query parameters**

```json
{
  "take": "2"
}
```

**Example response**

```json
[
  {
    "id": "5521",
    "kind": "normal",
    "to": "09121234567",
    "body": "سلام",
    "parts": 1,
    "totalPrice": "980",
    "status": "delivered",
    "error": null,
    "sandbox": false,
    "createdAt": "2026-10-07T10:20:00.000Z",
    "sentAt": "2026-10-07T10:20:01.000Z",
    "deliveredAt": "2026-10-07T10:20:03.000Z"
  }
]
```

</div>
</details>


<a id="get-message"></a>
<details>
<summary><code>GET</code> <b>Message details</b> — <code>/sms/messages/{id}</code></summary>

<div>

`GET /sms/messages/{id}`

Key scope: `sms.read` · Sandbox: Yes

Status and details of a message by ID.

The ID is given in the message list response. The structure and status values are the same as in the message list.

**Fields of each message:**
- `id` — message ID (string).
- `kind` — type: `normal` (regular send), `pattern` (pattern/template), `bulk` (bulk send).
- `to` — recipient number; `body` — message text; `parts` — number of SMS parts (message length).
- `totalPrice` — total cost in rial, as a string.
- `status` — message status (see the table below).
- `error` — reason for failure or expiry; `null` in all other cases.
- `sandbox` — `true` means it was sent with a test key and had no cost.
- `createdAt` message recorded, `sentAt` handed to the operator, `deliveredAt` delivered to the recipient (ISO 8601, UTC); `null` until that stage is reached.

**`status` values:**
- `scheduled` — scheduled; its send time has not yet arrived (the cost is reserved).
- `queued` — in the send queue.
- `sent` — handed to the operator; awaiting the delivery report for the recipient.
- `delivered` — reached the recipient's phone (final status).
- `failed` — sending or delivery failed; the reason is in `error` and the cost (per the line's setting) is returned to the wallet (final status).
- `blocked` — the firewall blocked the message or its content and it was not sent (final status).
- `expired` — no final report arrived from the operator within the deadline; delivery is unknown (final status).
- `cancelled` — cancelled before sending and the reserved cost was refunded (final status).

Normal path: `queued` → `sent` → `delivered` or `failed`. In test (sandbox) mode the message becomes `delivered` immediately.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Message ID. |

**Path parameters**

```json
{
  "id": "5521"
}
```

**Example response**

```json
{
  "id": "5521",
  "kind": "normal",
  "to": "09121234567",
  "body": "سلام",
  "parts": 1,
  "totalPrice": "980",
  "status": "delivered",
  "error": null,
  "sandbox": false,
  "createdAt": "2026-10-07T10:20:00.000Z",
  "sentAt": "2026-10-07T10:20:01.000Z",
  "deliveredAt": "2026-10-07T10:20:03.000Z"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 404 | `` | Message not found. |

</div>
</details>


<a id="list-lines"></a>
<details>
<summary><code>GET</code> <b>My lines</b> — <code>/sms/lines</code></summary>

<div>

`GET /sms/lines`

Key scope: `sms.read` · Sandbox: No

The lines you can send from.

Includes your dedicated lines and the shared lines available to your account.

**Fields of each line:**
- `id` — line ID (for `lineId` when sending).
- `number` — line number.
- `kind` — line type: `shared` (shared), `dedicated` (dedicated to you), `service` (service), `promo` (promotional); the test line with `lineId: "sandbox"` is separate and does not appear in this list.
- `enforceSuffix` / `requiredSuffix` — if `enforceSuffix` is `true`, `requiredSuffix` (for example "لغو۱۱") is automatically appended to the end of each message text when missing; the number of parts and the cost are calculated on the final text.

Only active lines are returned.

**Example response**

```json
[
  {
    "id": "1",
    "number": "30001234",
    "kind": "shared",
    "enforceSuffix": false,
    "requiredSuffix": null
  },
  {
    "id": "7",
    "number": "50009876",
    "kind": "dedicated",
    "enforceSuffix": true,
    "requiredSuffix": "لغو۱۱"
  }
]
```

</div>
</details>


<a id="sms-scheduled"></a>
<details>
<summary><code>GET</code> <b>Scheduled and gradual sends</b> — <code>/sms/scheduled</code></summary>

<div>

`GET /sms/scheduled`

Key scope: `sms.read` · Sandbox: No

Scheduled or gradual batches that have not finished yet.

For each batch: ID, total count, reserved cost (rial, string), status, send time (`scheduledAt`), and for gradual sending `chunkSize`, `intervalMinutes` and the next release time (`nextReleaseAt`). With `batchId` you can cancel, pause or resume the batch.

**Example response**

```json
[
  {
    "id": "918",
    "total": 500,
    "totalPrice": "490000",
    "status": "scheduled",
    "scheduledAt": "2026-11-01T08:00:00.000Z",
    "chunkSize": null,
    "intervalMinutes": null,
    "nextReleaseAt": null,
    "createdAt": "2026-10-30T10:00:00.000Z"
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


<a id="sms-batch-cancel"></a>
<details>
<summary><code>POST</code> <b>Cancel a scheduled batch</b> — <code>/sms/batches/{id}/cancel</code></summary>

<div>

`POST /sms/batches/{id}/cancel`

Key scope: `sms.send` · Sandbox: No

Cancels the unsent messages of a batch and refunds their cost.

Only messages that have not yet entered the send queue are cancelled (a scheduled batch or the remainder of a gradual send). The refunded amount returns to the wallet.

**Response fields:** `cancelled` number of cancelled messages, `refunded` refunded amount in rial.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Batch ID (`batchId` from the send response). |

**Path parameters**

```json
{
  "id": "918"
}
```

**Example response**

```json
{
  "batchId": "918",
  "cancelled": 500,
  "refunded": "490000"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The batch was not found or does not belong to you. |

</div>
</details>


<a id="sms-batch-pause"></a>
<details>
<summary><code>POST</code> <b>Pause gradual sending</b> — <code>/sms/batches/{id}/pause</code></summary>

<div>

`POST /sms/batches/{id}/pause`

Key scope: `sms.send` · Sandbox: No

Stops the release of the next rounds of a gradual batch.

A successful response has no body (204). Messages already queued are sent; the rest wait until `resume` and their cost stays reserved.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Gradual batch ID. |

**Path parameters**

```json
{
  "id": "918"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The batch was not found or does not belong to you. |
| 409 | `conflict` | It is not a gradual batch or has already finished. |

</div>
</details>


<a id="sms-batch-resume"></a>
<details>
<summary><code>POST</code> <b>Resume gradual sending</b> — <code>/sms/batches/{id}/resume</code></summary>

<div>

`POST /sms/batches/{id}/resume`

Key scope: `sms.send` · Sandbox: No

Resumes a paused gradual send.

A successful response has no body (204). The next round is released at the same defined interval.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Gradual batch ID. |

**Path parameters**

```json
{
  "id": "918"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The batch was not found or does not belong to you. |
| 409 | `conflict` | It is not a gradual batch or has already finished. |

</div>
</details>


<a id="sms-check"></a>
<details>
<summary><code>POST</code> <b>Instant delivery status inquiry</b> — <code>/sms/messages/{id}/check</code></summary>

<div>

`POST /sms/messages/{id}/check`

Key scope: `sms.read` · Sandbox: No

Asks the operator for the message's final status right now.

The platform also checks delivery status automatically in the background; this endpoint is for when you want the result immediately. Limit: 30 requests per minute. The response has the same structure as `GET /sms/messages/{id}`.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Message ID. |

**Path parameters**

```json
{
  "id": "5521"
}
```

**Example response**

```json
{
  "id": "5521",
  "status": "delivered",
  "deliveredAt": "2026-10-30T10:20:03.000Z"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The message was not found or does not belong to you. |
| 429 | `rate_limited` | The number of requests exceeded the allowed limit; try again after the `Retry-After` time. |

</div>
</details>
