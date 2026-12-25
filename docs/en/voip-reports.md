# VoIP: reports and blocklist

[← All categories](README.md) · [فارسی](../fa/voip-reports.md) · **English** · [العربية](../ar/voip-reports.md) · [Türkçe](../tr/voip-reports.md) · [Русский](../ru/voip-reports.md)

<div>

Click an item to open it.

</div>

<a id="voip-rep-summary"></a>
<details>
<summary><code>GET</code> <b>Call summary</b> — <code>/voip/reports/summary</code></summary>

<div>

`GET /voip/reports/summary`

Key scope: `sms.read` · Sandbox: No

Number and duration of calls in a period.

Breakdown by direction and status, plus total cost.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `from` | query | `string (ISO 8601)` | Yes | Start of the period. |
| `to` | query | `string (ISO 8601)` | Yes | End of the period. |

**Query parameters**

```json
{
  "from": "2026-10-01T00:00:00Z",
  "to": "2026-10-30T00:00:00Z"
}
```

**Example response**

```json
{
  "total": 540,
  "answered": 410,
  "missed": 90,
  "failed": 40,
  "totalSeconds": 61200,
  "cost": "4200000"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 400 | `validation_error` | The input is invalid (details in the response). |

</div>
</details>


<a id="voip-rep-calls"></a>
<details>
<summary><code>GET</code> <b>Call report</b> — <code>/voip/reports/calls</code></summary>

<div>

`GET /voip/reports/calls`

Key scope: `sms.read` · Sandbox: No

Details of each call (CDR) with filters.

Use `before` for pagination.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `from` | query | `string (ISO 8601)` | Yes | Start of the period. |
| `to` | query | `string (ISO 8601)` | Yes | End of the period. |
| `direction` | query | `string` | No | `in`, `out` or `int`. |
| `status` | query | `string` | No | `ringing`, `answered`, `missed` or `failed`. |
| `cause` | query | `string` | No | Hangup cause. |
| `region` | query | `string` | No | Region. |
| `q` | query | `string` | No | Part of the number. |
| `before` | query | `string` | No | Only smaller IDs. |

**Query parameters**

```json
{
  "from": "2026-10-01T00:00:00Z",
  "to": "2026-10-30T00:00:00Z"
}
```

**Example response**

```json
[
  {
    "id": "120",
    "direction": "out",
    "from": "02112345678",
    "to": "09121234567",
    "status": "answered",
    "durationSec": 62,
    "price": "1240",
    "startedAt": "2026-10-29T10:00:00.000Z"
  }
]
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 400 | `validation_error` | The input is invalid (details in the response). |

</div>
</details>


<a id="voip-rep-csv"></a>
<details>
<summary><code>GET</code> <b>Calls CSV export</b> — <code>/voip/reports/calls.csv</code></summary>

<div>

`GET /voip/reports/calls.csv`

Key scope: `sms.read` · Sandbox: No

The same call report as a CSV file.

The response is `text/csv` as an attachment named `calls.csv`. Limit: 10 requests per minute.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `from` | query | `string (ISO 8601)` | Yes | Start of the period. |
| `to` | query | `string (ISO 8601)` | Yes | End of the period. |
| `direction` | query | `string` | No | `in`, `out` or `int`. |
| `status` | query | `string` | No | `ringing`, `answered`, `missed` or `failed`. |
| `cause` | query | `string` | No | Hangup cause. |
| `region` | query | `string` | No | Region. |
| `q` | query | `string` | No | Part of the number. |

**Query parameters**

```json
{
  "from": "2026-10-01T00:00:00Z",
  "to": "2026-10-30T00:00:00Z"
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


<a id="voip-block-list"></a>
<details>
<summary><code>GET</code> <b>Blocklist</b> — <code>/voip/blocklist</code></summary>

<div>

`GET /voip/blocklist`

Key scope: `sms.read` · Sandbox: No

Numbers whose calls are rejected.

Includes your account's blocks and global blocks.

**Example response**

```json
[
  {
    "id": "9",
    "number": "09120000000",
    "reason": "مزاحم"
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


<a id="voip-block-add"></a>
<details>
<summary><code>POST</code> <b>Block a number</b> — <code>/voip/blocklist</code></summary>

<div>

`POST /voip/blocklist`

Key scope: `sms.send` · Sandbox: No

Adds a number to the blocklist.

Inbound calls from that number are rejected and outbound calls to it are prevented.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `number` | body | `string` | Yes | Number (5 to 20 digits). |
| `reason` | body | `string` | No | Reason (≤120). |

**Example request**

```json
{
  "number": "09120000000",
  "reason": "مزاحم"
}
```

**Example response**

```json
{
  "id": "9",
  "number": "09120000000"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 400 | `validation_error` | The input is invalid (details in the response). |

</div>
</details>


<a id="voip-block-remove"></a>
<details>
<summary><code>DELETE</code> <b>Unblock</b> — <code>/voip/blocklist/{id}</code></summary>

<div>

`DELETE /voip/blocklist/{id}`

Key scope: `sms.send` · Sandbox: No

Removes a number from the blocklist.

Response with no body (204).

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Block ID. |

**Path parameters**

```json
{
  "id": "9"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The item was not found or does not belong to you. |

</div>
</details>


<a id="voip-pricing-mine"></a>
<details>
<summary><code>GET</code> <b>My account's VoIP pricing</b> — <code>/voip/pricing</code></summary>

<div>

`GET /voip/pricing`

Key scope: `sms.read` · Sandbox: No

Your VoIP plan, monthly server price and payment status.

Amounts are in rial and returned as strings. For the per-minute call rate use `GET /voip/price`.

**Example response**

```json
{
  "plan": "standard",
  "monthlyFee": "1500000",
  "paidUntil": "2026-11-30T00:00:00.000Z",
  "status": "active"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |

</div>
</details>
