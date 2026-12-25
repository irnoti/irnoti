# Calls and VoIP

[← All categories](README.md) · [فارسی](../fa/voip.md) · **English** · [العربية](../ar/voip.md) · [Türkçe](../tr/voip.md) · [Русский](../ru/voip.md)

<div>

Click an item to open it.

</div>

<a id="voip-quickstart"></a>
<details>
<summary>📘 <b>Calling API quick start</b></summary>

<div>

Make calls with the `sms.send` scope and get reports with `sms.read`.

```bash
curl -X POST https://api.irnoti.com/v1/voip/calls -H "Authorization: Bearer $API_KEY" -H "Content-Type: application/json" \
  -d '{"from":"09121234567","to":"02112345678"}'
```

Other features under the same prefix: inbound routes (`/voip/routes`), IVR menus (`/voip/ivrs`), time conditions (`/voip/time-conditions`), extensions (`/voip/extensions`), call campaigns (`/voip/campaigns`), conferences (`/voip/conferences`), SIP accounts (`/voip/sip-accounts`), recordings (`/voip/recordings`), call flow canvas (`/voip/flows`) and blocklist (`/voip/blocklist`). Call recording is allowed only with confirmation that both parties are informed.

</div>
</details>


<a id="voip-price"></a>
<details>
<summary><code>GET</code> <b>Call tariff</b> — <code>/voip/price</code></summary>

<div>

`GET /voip/price`

Key scope: `sms.read` · Sandbox: No

Price per call minute for you.

The amount is in rial, as a string.

**Example response**

```json
{
  "price": "1200"
}
```

</div>
</details>


<a id="voip-call"></a>
<details>
<summary><code>POST</code> <b>Make a call (Click-to-Call)</b> — <code>/voip/calls</code></summary>

<div>

`POST /voip/calls`

Key scope: `sms.send` · Sandbox: No

Calls `from` first and, after it answers, connects it to `to`.

Call recording is allowed only with `recordConsent: true` (the system announces it to both parties). Limit: 20 requests per minute.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `from` | body | `string` | Yes | First number (10 to 15 digits). |
| `to` | body | `string` | Yes | Destination number. |
| `callerId` | body | `string` | No | Caller ID number from your own lines. |
| `projectId` | body | `string` | No | Project. |
| `record` | body | `boolean` | No | Record the call. |
| `recordConsent` | body | `boolean` | No | Confirms that both parties are informed of the recording; required with `record`. |

**Example request**

```json
{
  "from": "09121234567",
  "to": "02112345678"
}
```

**Example response**

```json
{
  "id": "501",
  "status": "ringing"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 400 | `validation_error` | `record` without `recordConsent`. |
| 402 | `insufficient_balance` | Insufficient credit. |

</div>
</details>


<a id="voip-calls"></a>
<details>
<summary><code>GET</code> <b>Call history</b> — <code>/voip/calls</code></summary>

<div>

`GET /voip/calls`

Key scope: `sms.read` · Sandbox: No

Recorded calls, with project filter.

Aggregated reports are at `/voip/reports/summary` and `/voip/reports/calls`, with CSV export at `/voip/reports/calls.csv`.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `projectId` | query | `string` | No | A single project only. |

**Example response**

```json
{
  "items": [
    {
      "id": "501",
      "status": "answered",
      "durationSec": 62
    }
  ]
}
```

</div>
</details>


<a id="voip-otp"></a>
<details>
<summary><code>POST</code> <b>Voice verification code</b> — <code>/voip/otp</code></summary>

<div>

`POST /voip/otp`

Key scope: `sms.send` · Sandbox: No

Reads the verification code by phone call (`201`).

Suited to users who do not receive SMS. Limit: 10 requests per minute.

**Example request**

```json
{
  "to": "09121234567"
}
```

**Example response**

```json
{
  "id": "510",
  "status": "queued"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 402 | `insufficient_balance` | Insufficient credit. |

</div>
</details>


<a id="voip-live"></a>
<details>
<summary><code>GET</code> <b>Live calls</b> — <code>/voip/live</code></summary>

<div>

`GET /voip/live`

Key scope: `sms.read` · Sandbox: No

Calls in progress.

For each live call you can call `POST /voip/calls/{id}/hangup`, `/hold`, `/transfer` or `/spy` (scope `sms.send`).

**Example response**

```json
{
  "items": [
    {
      "id": "501",
      "from": "0912…",
      "to": "021…",
      "startedAt": "2026-10-27T10:00:00.000Z"
    }
  ]
}
```

</div>
</details>
