# Order services (regional, targeted, messenger, voice, international)

[← All categories](README.md) · [فارسی](../fa/services.md) · **English** · [العربية](../ar/services.md) · [Türkçe](../tr/services.md) · [Русский](../ru/services.md)

<div>

Click an item to open it.

</div>

<a id="services-quickstart"></a>
<details>
<summary>📘 <b>Service ordering guide</b></summary>

<div>

The `/services/{product}` paths are a single flow for special sends: **regional**, **targeted**, **peyamap**, **lbs** (location-based), **smart**, **messenger**, **voice** and **international**.

1. Read `GET /services/availability` and `GET /services/prices`.
2. Get the price with `POST /services/{product}/quote` (no credit is deducted).
3. Submit the order with `POST /services/{product}`.
4. Track it with `GET /services/{product}/{id}`, or refresh the status from the provider with `/refresh`.

Some products require the feature to be enabled for the account and identity verification.

</div>
</details>


<a id="services-availability"></a>
<details>
<summary><code>GET</code> <b>Active services</b> — <code>/services/availability</code></summary>

<div>

`GET /services/availability`

Key scope: `sms.read` · Sandbox: No

Which custom services are available.

Products: `regional`, `targeted`, `peyamap`, `lbs`, `keywords`, `p2p`, `voicefile`, `voiceupload`, `smart`, `messenger`, `voice`, `international`.

**Example response**

```json
{
  "regional": true,
  "voice": true
}
```

</div>
</details>


<a id="services-prices"></a>
<details>
<summary><code>GET</code> <b>Service tariffs</b> — <code>/services/prices</code></summary>

<div>

`GET /services/prices`

Key scope: `sms.read` · Sandbox: No

Unit price of each product for your user group.

Amounts are in rial, as strings. International destination rates are at `GET /services/international/rates`.

**Example response**

```json
{
  "regional": "260",
  "targeted": "300"
}
```

</div>
</details>


<a id="services-intl-rates"></a>
<details>
<summary><code>GET</code> <b>International SMS rates</b> — <code>/services/international/rates</code></summary>

<div>

`GET /services/international/rates`

Key scope: `sms.read` · Sandbox: No

Destinations and price per SMS part.

Check the destination rate in this list before `POST /services/international`.

**Example response**

```json
{
  "items": [
    {
      "code": "TR",
      "name": "ترکیه",
      "pricePerPart": "900"
    }
  ]
}
```

</div>
</details>


<a id="services-voicefiles"></a>
<details>
<summary><code>GET</code> <b>Prerecorded voice messages</b> — <code>/services/voicefile/files</code></summary>

<div>

`GET /services/voicefile/files`

Key scope: `sms.read` · Sandbox: No

List of ready-made voice messages that can be played, with `fileId` and title.

Send `fileId` in `POST /services/voicefile` to have it played to each number by phone call.

**Example response**

```json
[
  {
    "fileId": 12,
    "title": "یادآوری قسط"
  }
]
```

</div>
</details>


<a id="services-smart-apps"></a>
<details>
<summary><code>GET</code> <b>Notification apps for smart sending</b> — <code>/services/smart/apps</code></summary>

<div>

`GET /services/smart/apps`

Key scope: `sms.read` · Sandbox: No

Your own SDK apps through which smart sending delivers notifications.

Send `id` as `appId` in a `smart` order.

**Example response**

```json
[
  {
    "id": "3",
    "name": "اپ فروشگاه"
  }
]
```

</div>
</details>


<a id="services-route"></a>
<details>
<summary><code>GET</code> <b>Service sending line</b> — <code>/services/{product}/route</code></summary>

<div>

`GET /services/{product}/route`

Key scope: `sms.read` · Sandbox: No

Whether you choose the sending line yourself for this service, and from which lines.

Only for `regional`, `targeted`, `peyamap`, `keywords` and `p2p`. If `pickLine` is true, send one of the `lines` in the order's `lineNumber` field; otherwise the line has been set by the administrator.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `product` | path | `string` | Yes |  |

**Example response**

```json
{
  "routed": true,
  "pickLine": true,
  "lines": [
    "30001234"
  ],
  "defaultLine": null
}
```

</div>
</details>


<a id="services-audience"></a>
<details>
<summary><code>GET</code> <b>Available audience count</b> — <code>/services/{product}/audience</code></summary>

<div>

`GET /services/{product}/audience`

Key scope: `sms.read` · Sandbox: No

For regional and targeted, gives the number of people in the provider's database matching the filter.

Query parameters: `province`, `city`, `gender` (male|female), `operator` (mci|irancell|rightel), `ageFrom`, `ageTo`, `postalCode` (3 to 5 digits, for `peyamap`). If the provider cannot tell, `total` is null.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `product` | path | `string` | Yes |  |

**Example response**

```json
{
  "total": 832572
}
```

</div>
</details>


<a id="services-quote"></a>
<details>
<summary><code>POST</code> <b>Order price estimate</b> — <code>/services/{product}/quote</code></summary>

<div>

`POST /services/{product}/quote`

Key scope: `sms.read` · Sandbox: No

Gives the order price without submitting it or deducting credit.

The body is the same as when submitting an order for that product. Product: `regional`, `targeted`, `peyamap`, `lbs`, `keywords`, `p2p`, `voicefile`, `voiceupload`, `smart`, `messenger`, `voice` or `international`. If the service is not enabled for the user you get an access error.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `product` | path | `string` | Yes | Product name. |
| `text` | body | `string` | Yes | Message text (up to 900 characters; voice up to 300). |

**Path parameters**

```json
{
  "product": "regional"
}
```

**Example request**

```json
{
  "province": "تهران",
  "count": 1000,
  "text": "تخفیف ویژه"
}
```

**Example response**

```json
{
  "quantity": 1000,
  "unitPrice": "260",
  "total": "260000"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 400 | `validation_error` | Invalid product parameters. |

</div>
</details>


<a id="services-create"></a>
<details>
<summary><code>POST</code> <b>Submit a service order</b> — <code>/services/{product}</code></summary>

<div>

`POST /services/{product}`

Key scope: `sms.send` · Sandbox: No

Submits the order and deducts the cost from the wallet.

Body fields depend on the product: `regional` (`province`, `city?`, `count`, `text`, `scheduledAt?`, `lineNumber?` only when the administrator has let the user choose the line), `targeted` (audience filters such as `gender`, `ageFrom`, `ageTo`, `province`, `operator`, `job` + `count`, `text`), `peyamap` (`operator`, `areas[]`, `text`), `voiceupload` (`mediaId` of an audio file uploaded with `POST /media?purpose=voice_message`, `recipients[]`, `note?`; an operator sends it manually and the order stays `processing` until finished), `voicefile` (`fileId` from `GET /services/voicefile/files`, `recipients[]`; cost per call, `voice` feature), `keywords` (`text` with %variable_name%, `rows[]` containing `mobile` and `vars`, `lineNumber?`), `p2p` (`peers[]`, each with `text` and `recipients[]`; each peer creates a separate order and the response is `{orders}`), `lbs` (`text`, `count`, `latitude`, `longitude`, `radius` 200 to 50000 meters, `startsAt`, `endsAt` as ISO, `address?`, `moment?` with `enter|present|exit`, `gender?` with `all|male|female`, `device?` with `all|android|ios`, `ageFrom?`, `ageTo?`), `smart` (`recipients[]`, SMS `text`, `appId`, `pushTitle?`, `pushBody?`, `waitMinutes` 5 to 1440, `seenBy` with `delivered|clicked`; first an app notification, then after the waiting period an SMS only to those who have not seen it, with no upfront deduction), and `voice` / `international` (`recipients[]` up to 10,000 numbers + `text`) and `messenger` (`channel`, `recipients[]`, `text`). Regional/targeted count is 100 to 1,000,000. Limit: 30 orders per minute.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `product` | path | `string` | Yes | Product name. |
| `text` | body | `string` | Yes | Message text. |
| `count` | body | `integer` | No | Audience count (regional/targeted). |
| `recipients` | body | `string[]` | No | Numbers (smart, voice, messenger, international). |
| `scheduledAt` | body | `string` | No | Send time as ISO 8601 (UTC). |

**Path parameters**

```json
{
  "product": "smart"
}
```

**Example request**

```json
{
  "recipients": [
    "09121234567"
  ],
  "text": "سلام"
}
```

**Example response**

```json
{
  "id": "61",
  "status": "pending"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 402 | `insufficient_balance` | Insufficient credit. |
| 403 | `kyc_required` | Identity verification is required. |

</div>
</details>


<a id="services-list"></a>
<details>
<summary><code>GET</code> <b>Orders of a service</b> — <code>/services/{product}</code></summary>

<div>

`GET /services/{product}`

Key scope: `sms.read` · Sandbox: No

Your orders for one product.

An unknown product returns 404.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `product` | path | `string` | Yes | Product name. |

**Path parameters**

```json
{
  "product": "smart"
}
```

**Example response**

```json
{
  "items": [
    {
      "id": "61",
      "status": "delivered"
    }
  ]
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 404 | `not_found` | Unknown product. |

</div>
</details>


<a id="services-get"></a>
<details>
<summary><code>GET</code> <b>Order details</b> — <code>/services/{product}/{id}</code></summary>

<div>

`GET /services/{product}/{id}`

Key scope: `sms.read` · Sandbox: No

Status of an order.

To refresh the status from the provider, call `POST /services/{product}/{id}/refresh`, and to cancel, `POST /services/{product}/{id}/cancel` (scope `sms.send`).

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `product` | path | `string` | Yes | Product name. |
| `id` | path | `string` | Yes | Order ID. |

**Path parameters**

```json
{
  "product": "smart",
  "id": "61"
}
```

**Example response**

```json
{
  "id": "61",
  "status": "delivered"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 404 | `not_found` | Order not found. |

</div>
</details>


<a id="services-refresh"></a>
<details>
<summary><code>POST</code> <b>Refresh order status</b> — <code>/services/{product}/{id}/refresh</code></summary>

<div>

`POST /services/{product}/{id}/refresh`

Key scope: `sms.read` · Sandbox: No

Queries the status of an order from the supplier again.

For when you are waiting for an order's result. The products are the same values as in `GET /services/availability`.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `product` | path | `string` | Yes | Product type. |
| `id` | path | `string` | Yes | Order ID. |

**Path parameters**

```json
{
  "product": "targeted",
  "id": "15"
}
```

**Example response**

```json
{
  "id": "15",
  "status": "processing"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The order was not found or does not belong to you. |

</div>
</details>


<a id="services-cancel"></a>
<details>
<summary><code>POST</code> <b>Cancel order</b> — <code>/services/{product}/{id}/cancel</code></summary>

<div>

`POST /services/{product}/{id}/cancel`

Key scope: `sms.send` · Sandbox: No

Cancels an order that has not yet been executed and refunds the cost.

Only pending orders can be cancelled.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `product` | path | `string` | Yes | Product type. |
| `id` | path | `string` | Yes | Order ID. |

**Path parameters**

```json
{
  "product": "targeted",
  "id": "15"
}
```

**Example response**

```json
{
  "id": "15",
  "status": "cancelled",
  "refunded": "250000"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The order was not found or does not belong to you. |
| 409 | `conflict` | The order can no longer be cancelled. |

</div>
</details>
