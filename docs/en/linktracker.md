# Link builder, click tracking and A/B testing

[← All categories](README.md) · [فارسی](../fa/linktracker.md) · **English** · [العربية](../ar/linktracker.md) · [Türkçe](../tr/linktracker.md) · [Русский](../ru/linktracker.md)

<div>

Click an item to open it.

</div>

<a id="linktracker-quickstart"></a>
<details>
<summary>📘 <b>Short links and A/B testing</b></summary>

<div>

Each recipient gets a unique short link; clicks are counted.

```bash
curl -X POST https://api.irnoti.com/v1/link-tracker/send -H "Authorization: Bearer $API_KEY" -H "Content-Type: application/json" \
  -d '{"lineId":"1","text":"Special discount: {link}","url":"https://shop.example.com/offer","to":["09121234567"]}'
```

**A/B testing:** provide up to two more versions in `variants`. Part of the audience is held back, and after the specified time the winning version goes to the rest; click-rate report: `GET /link-tracker/campaigns/{batchId}`. For an immediate decision: `POST /link-tracker/holdouts/{id}/send-now`.

</div>
</details>


<a id="lt-send"></a>
<details>
<summary><code>POST</code> <b>Send with a tracked short link</b> — <code>/link-tracker/send</code></summary>

<div>

`POST /link-tracker/send`

Key scope: `sms.send` · Sandbox: No

SMS containing a unique short link for each recipient; clicks are counted and you can run an A/B test.

The text must mark the link's position with `{link}`. An 8-character code is generated for each recipient, and `https://…/l/{code}` redirects to `url` after recording the click.

**A/B test:** provide up to two more versions in `variants`. Part of the audience (`holdoutPercent`, 10 to 70) is held back; after `decideAfterMinutes` (15 to 10,080 minutes) the version with more clicks is sent to the rest. You can decide earlier with `POST /link-tracker/holdouts/{id}/send-now`.

Requires full account identity verification and the "Link builder" feature in your user group. Limit: 60 requests per minute.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `lineId` | body | `string` | Yes | Sender line ID. |
| `text` | body | `string` | Yes | Message text (maximum 900 characters) with `{link}`. |
| `url` | body | `string` | Yes | Destination URL (http/https, maximum 500 characters). |
| `variants` | body | `string[]` | No | Up to 2 other text versions for the A/B test. |
| `holdoutPercent` | body | `integer` | No | Percentage of the audience held back to receive the test winner (10 to 70). |
| `decideAfterMinutes` | body | `integer` | No | Number of minutes after which the winner is determined (15 to 10,080). |
| `to` | body | `string[]` | No | Recipient numbers (maximum 10,000). |
| `groupIds` | body | `string[]` | No | Phonebook groups. At least one of `to` or `groupIds` is required. |

**Example request**

```json
{
  "lineId": "1",
  "text": "تخفیف ویژه: {link}",
  "url": "https://shop.example.com/offer",
  "variants": [
    "فقط امروز! {link}"
  ],
  "holdoutPercent": 30,
  "decideAfterMinutes": 120,
  "to": [
    "09121234567"
  ]
}
```

**Example response**

```json
{
  "batchId": "930",
  "count": 1,
  "totalPrice": "980",
  "holdout": 0
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 400 | `validation_error` | The input is invalid (details in the response). |
| 402 | `insufficient_balance` | Insufficient credit. |
| 403 | `feature_locked` | The link builder feature is not enabled for your user group, or identity verification is not complete. |
| 429 | `rate_limited` | The number of requests exceeded the allowed limit; try again after the `Retry-After` time. |

</div>
</details>


<a id="lt-holdouts"></a>
<details>
<summary><code>GET</code> <b>Tests awaiting a decision</b> — <code>/link-tracker/holdouts</code></summary>

<div>

`GET /link-tracker/holdouts`

Key scope: `sms.read` · Sandbox: No

A/B tests whose winner has not yet been determined.

For each test, the ID, source batch, number held back and automatic decision time are returned.

**Example response**

```json
[
  {
    "id": "12",
    "batchId": "930",
    "held": 150,
    "decideAt": "2026-10-30T12:00:00.000Z"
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


<a id="lt-holdout-now"></a>
<details>
<summary><code>POST</code> <b>Determine the test winner now</b> — <code>/link-tracker/holdouts/{id}/send-now</code></summary>

<div>

`POST /link-tracker/holdouts/{id}/send-now`

Key scope: `sms.send` · Sandbox: No

Picks the winner right now and sends it to the held-back audience.

The version with the higher click rate so far is the winner.

**Response fields:** `winner` the winning version (`A`, `B`, …), `followBatchId` ID of the second send batch.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Test ID (from `GET /link-tracker/holdouts`). |

**Path parameters**

```json
{
  "id": "12"
}
```

**Example response**

```json
{
  "winner": "B",
  "followBatchId": "931"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The test was not found or does not belong to you. |
| 402 | `insufficient_balance` | Insufficient credit. |

</div>
</details>


<a id="lt-campaigns"></a>
<details>
<summary><code>GET</code> <b>Campaigns with links</b> — <code>/link-tracker/campaigns</code></summary>

<div>

`GET /link-tracker/campaigns`

Key scope: `sms.read` · Sandbox: No

List of tracked sends with link and click counts.

Each row is one batch (`batchId`); view the details of each with `GET /link-tracker/campaigns/{batchId}`.

**Example response**

```json
[
  {
    "batchId": "930",
    "links": 1000,
    "uniqueClicks": 214,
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


<a id="lt-campaign"></a>
<details>
<summary><code>GET</code> <b>Link campaign report</b> — <code>/link-tracker/campaigns/{batchId}</code></summary>

<div>

`GET /link-tracker/campaigns/{batchId}`

Key scope: `sms.read` · Sandbox: No

Click rate of each version along with the distribution by country, device and hour.

Unique clicks count each recipient once (bots and previews are excluded). `ctr` is a percentage with one decimal place.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `batchId` | path | `string` | Yes | Batch ID. |

**Path parameters**

```json
{
  "batchId": "930"
}
```

**Example response**

```json
{
  "variants": [
    {
      "variant": "A",
      "links": 350,
      "uniqueClicks": 61,
      "ctr": 17.4
    },
    {
      "variant": "B",
      "links": 350,
      "uniqueClicks": 88,
      "ctr": 25.1
    }
  ],
  "countries": [
    {
      "key": "IR",
      "count": 140
    }
  ]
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
