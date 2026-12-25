# Identity verification and one-time codes

[← All categories](README.md) · [فارسی](../fa/verify.md) · **English** · [العربية](../ar/verify.md) · [Türkçe](../tr/verify.md) · [Русский](../ru/verify.md)

<div>

Click an item to open it.

</div>

<a id="verify-quickstart"></a>
<details>
<summary>📘 <b>Quick start for number verification and one-time codes</b></summary>

<div>

The verification service generates, sends and checks the code and enforces attempt limits; you only receive the result.

## Flow
1. `POST /verify/sessions` with `to` (mobile) and, if needed, `callbackUrl`.
2. The user enters the code on your branded verification page (`link` in the response), or with `mode: "link"` just opens the link.
3. The result arrives at `callbackUrl` via webhook, or is read with `GET /verify/sessions/{id}`.

```bash
curl -X POST https://api.irnoti.com/v1/verify/sessions -H "Authorization: Bearer $API_KEY" -H "Content-Type: application/json" \
  -d '{"to":"09121234567","mode":"code","length":6,"ttlSec":300,"clientRef":"login-8841"}'
```

## Testing without a phone
With a sandbox key no SMS is sent and `code` is included in the session creation response.

## Security
After the allowed number of wrong attempts the session becomes `locked`; the destination number is masked in responses. Scopes: `verify.send` (create/cancel) and `verify.read` (read).

</div>
</details>


<a id="verify-info"></a>
<details>
<summary><code>GET</code> <b>Price per verification</b> — <code>/verify/info</code></summary>

<div>

`GET /verify/info`

Key scope: `verify.read` · Sandbox: No

Cost of each verification session in rial.

The price (rial, string) deducted from your credit for each successful session.

**Example response**

```json
{
  "price": "1500"
}
```

</div>
</details>


<a id="verify-create"></a>
<details>
<summary><code>POST</code> <b>Start a verification session</b> — <code>/verify/sessions</code></summary>

<div>

`POST /verify/sessions`

Key scope: `verify.send` · Sandbox: Yes

Sends a one-time code or verification link to a mobile, bot or push.

Provide exactly one of `to` (mobile) or `bot`. A sandbox key sends no SMS and returns the `code` itself in the response so you can test without a phone. `mode`: `code` (code), `link` (link) or `both`. Limit: 300 requests per minute. Get the result from `callbackUrl` (webhook) or `GET /verify/sessions/{id}`.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `to` | body | `string` | No | Destination mobile. |
| `bot` | body | `{id, ref}` | No | Destination via a messenger bot. |
| `lineId` | body | `string` | No | Sending line ID, or `sandbox`. |
| `push` | body | `{appId, fallbackSms?}` | No | Send as push with fallback to SMS; requires `to`. |
| `mode` | body | `'code' \| 'link' \| 'both'` | No | Verification method. |
| `length` | body | `integer` | No | Code length, 4 to 8. |
| `ttlSec` | body | `integer` | No | Session validity in seconds, 60 to 1800. |
| `maxAttempts` | body | `integer` | No | Maximum attempts, 3 to 10. |
| `redirectUrl` | body | `string` | No | URL the user returns to after verification. |
| `callbackUrl` | body | `string` | No | Result webhook URL. |
| `clientRef` | body | `string` | No | Your own reference ID (maximum 100 characters). |
| `brandName` | body | `string` | No | Brand name on the page and in the message. |
| `brandColor` | body | `string` | No | Brand color, such as `#FF3300`. |

**Example request**

```json
{
  "to": "09121234567",
  "mode": "code",
  "length": 6,
  "ttlSec": 300,
  "clientRef": "login-8841"
}
```

**Example response**

```json
{
  "id": "312",
  "token": "vt_x9…",
  "link": "https://irnoti.com/v/vt_x9…",
  "status": "pending",
  "channel": "sms",
  "to": "0912***4567",
  "mode": "code",
  "expiresAt": "2026-10-27T10:05:00.000Z"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 400 | `validation_error` | Neither or both of `to`/`bot` were given. |
| 402 | `insufficient_balance` | Insufficient credit. |
| 429 | `rate_limited` | Too many requests or sends to this destination. |

</div>
</details>


<a id="verify-list"></a>
<details>
<summary><code>GET</code> <b>List verification sessions</b> — <code>/verify/sessions</code></summary>

<div>

`GET /verify/sessions`

Key scope: `verify.read` · Sandbox: No

Recent sessions with ID-based pagination.

For the next page, set `before` to the `id` of the last item.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `take` | query | `integer` | No | Count. |
| `before` | query | `string` | No | Only sessions older than this ID. |

**Query parameters**

```json
{
  "take": 20
}
```

**Example response**

```json
{
  "items": [
    {
      "id": "312",
      "status": "verified",
      "channel": "sms",
      "to": "0912***4567",
      "attempts": 1,
      "clientRef": "login-8841",
      "price": "1500"
    }
  ]
}
```

</div>
</details>


<a id="verify-get"></a>
<details>
<summary><code>GET</code> <b>Status of a session</b> — <code>/verify/sessions/{id}</code></summary>

<div>

`GET /verify/sessions/{id}`

Key scope: `verify.read` · Sandbox: No

Status: `pending`, `verified`, `expired`, `locked` or `canceled`.

Includes attempt and resend counts, expiry time and verification time.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Session ID. |

**Path parameters**

```json
{
  "id": "312"
}
```

**Example response**

```json
{
  "id": "312",
  "status": "verified",
  "verifiedAt": "2026-10-27T10:01:12.000Z"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 404 | `not_found` | Session not found. |

</div>
</details>


<a id="verify-cancel"></a>
<details>
<summary><code>POST</code> <b>Cancel session</b> — <code>/verify/sessions/{id}/cancel</code></summary>

<div>

`POST /verify/sessions/{id}/cancel`

Key scope: `verify.send` · Sandbox: No

Cancels a pending session (`204`).

Only a `pending` session can be cancelled, otherwise 404.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Session ID. |

**Path parameters**

```json
{
  "id": "312"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 404 | `not_found` | The session was not found or is no longer pending. |

</div>
</details>


<a id="verify-stats"></a>
<details>
<summary><code>GET</code> <b>Verification statistics</b> — <code>/verify/stats</code></summary>

<div>

`GET /verify/stats`

Key scope: `verify.read` · Sandbox: No

Total, successful, cancelled and locked counts, and the success rate.

`rate` is the percentage of successful sessions.

**Example response**

```json
{
  "total": 200,
  "verified": 170,
  "canceled": 10,
  "locked": 5,
  "rate": 85
}
```

</div>
</details>


<a id="verify-public-info"></a>
<details>
<summary><code>GET</code> <b>Verification page information</b> — <code>/verify/{token}</code></summary>

<div>

`GET /verify/{token}`

Sandbox: No

Display information of a verification session for the public page (no key).

The token is in the link you give the user. Only public data (brand, color, verification mode, expiry time) is returned.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `token` | path | `string` | Yes | Session token. |

**Path parameters**

```json
{
  "token": "vt_abc123"
}
```

**Example response**

```json
{
  "status": "pending",
  "mode": "code",
  "brandName": "فروشگاه نمونه",
  "brandColor": "#FF3300",
  "expiresAt": "2026-10-30T10:25:00.000Z"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 404 | `not_found` | The session was not found or does not belong to you. |

</div>
</details>


<a id="verify-public-confirm"></a>
<details>
<summary><code>POST</code> <b>Confirm session by the user</b> — <code>/verify/{token}/confirm</code></summary>

<div>

`POST /verify/{token}/confirm`

Sandbox: No

Submits the code (in code mode) or the link confirmation.

Called without a key, from the verification page. After the allowed number of attempts the session is locked. The response returns `status` and, if configured, `redirect`.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `token` | path | `string` | Yes | Session token. |
| `code` | body | `string` | No | 4 to 8 digit code (in code mode). |

**Path parameters**

```json
{
  "token": "vt_abc123"
}
```

**Example request**

```json
{
  "code": "123456"
}
```

**Example response**

```json
{
  "status": "verified",
  "redirect": "https://shop.example.com/verified"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 400 | `invalid_code` | The code is wrong. |
| 404 | `not_found` | The session was not found or does not belong to you. |
| 429 | `rate_limited` | The number of requests exceeded the allowed limit; try again after the `Retry-After` time. |

</div>
</details>


<a id="verify-public-resend"></a>
<details>
<summary><code>POST</code> <b>Resend code</b> — <code>/verify/{token}/resend</code></summary>

<div>

`POST /verify/{token}/resend`

Sandbox: No

Sends the code again.

The number and interval of resends are limited; if exceeded you get a 429 error.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `token` | path | `string` | Yes | Session token. |

**Path parameters**

```json
{
  "token": "vt_abc123"
}
```

**Example response**

```json
{
  "status": "pending",
  "resentAt": "2026-10-30T10:21:00.000Z"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 404 | `not_found` | The session was not found or does not belong to you. |
| 429 | `rate_limited` | The number of requests exceeded the allowed limit; try again after the `Retry-After` time. |

</div>
</details>
