# Number bank (targeted sending)

[← All categories](README.md) · [فارسی](../fa/numberbank.md) · **English** · [العربية](../ar/numberbank.md) · [Türkçe](../tr/numberbank.md) · [Русский](../ru/numberbank.md)

<div>

Click an item to open it.

</div>

<a id="nb-list"></a>
<details>
<summary><code>GET</code> <b>List number banks</b> — <code>/number-banks</code></summary>

<div>

`GET /number-banks`

Key scope: `sms.read` · Sandbox: No

Number banks available for targeted sending to audiences outside your phonebook.

Each bank: name, category, description, tags, number of active numbers and fee per number (rial). The numbers are not shown to you; you can only send to a specified count of them using filters.

**Example response**

```json
[
  {
    "id": "3",
    "name": "مشتریان تهران",
    "category": "فروشگاه",
    "description": null,
    "tags": [
      "تهران"
    ],
    "available": 48210,
    "feePerNumber": "20"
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


<a id="nb-facets"></a>
<details>
<summary><code>GET</code> <b>Bank filters</b> — <code>/number-banks/{id}/facets</code></summary>

<div>

`GET /number-banks/{id}/facets`

Key scope: `sms.read` · Sandbox: No

Selectable values (operator, province, city, tag) and the count of each.

Used to build the filter for `POST /number-banks/quote|send`.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Bank ID. |

**Path parameters**

```json
{
  "id": "3"
}
```

**Example response**

```json
{
  "operators": [
    {
      "key": "mci",
      "count": 21000
    }
  ],
  "provinces": [
    {
      "key": "تهران",
      "count": 30100
    }
  ],
  "cities": [],
  "tags": []
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The bank was not found or does not belong to you. |

</div>
</details>


<a id="nb-quote"></a>
<details>
<summary><code>POST</code> <b>Estimate the cost of sending from a bank</b> — <code>/number-banks/quote</code></summary>

<div>

`POST /number-banks/quote`

Key scope: `sms.read` · Sandbox: No

Calculates the cost of sending to `count` filtered numbers without sending.

**Response fields:** `available` number of numbers matching the filter, `parts` number of SMS parts, `smsPriceEach` price per SMS, `estimatedSms` SMS total, `fee` bank fee and `estimatedTotal` grand total (all in rial, as strings).

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `bankId` | body | `string` | Yes | Bank ID. |
| `count` | body | `integer` | Yes | Target number count. |
| `filters` | body | `object` | No | `{ operator?: mci\|irancell\|rightel\|other, province?, city?, tag? }`; all conditions are applied together. |
| `lineId` | body | `string` | Yes | Sender line. |
| `text` | body | `string` | Yes | Message text (maximum 1000 characters). |

**Example request**

```json
{
  "bankId": "3",
  "count": 1000,
  "filters": {
    "operator": "mci",
    "province": "تهران"
  },
  "lineId": "1",
  "text": "سلام، تخفیف ویژه!"
}
```

**Example response**

```json
{
  "available": 21000,
  "parts": 1,
  "smsPriceEach": "980",
  "estimatedSms": "980000",
  "fee": "20000",
  "estimatedTotal": "1000000"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 400 | `validation_error` | The input is invalid (details in the response). |
| 404 | `not_found` | The bank was not found or does not belong to you. |

</div>
</details>


<a id="nb-send"></a>
<details>
<summary><code>POST</code> <b>Send to bank numbers</b> — <code>/number-banks/send</code></summary>

<div>

`POST /number-banks/send`

Key scope: `sms.send` · Sandbox: No

Sends the message to `count` filtered numbers from the bank; the bank fee and SMS cost are deducted together.

If the send is rejected after the fee has been deducted, the fee is refunded. Recipients on the blocklist/unsubscribe list are removed. Requires full identity verification.

**Response fields:** `batchId`, `count`, `smsPrice` and `fee` (rial, string) and `replayed`.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `bankId` | body | `string` | Yes | Bank ID. |
| `count` | body | `integer` | Yes | Target number count. |
| `filters` | body | `object` | No | `{ operator?: mci\|irancell\|rightel\|other, province?, city?, tag? }`; all conditions are applied together. |
| `lineId` | body | `string` | Yes | Sender line. |
| `text` | body | `string` | Yes | Message text. |
| `Idempotency-Key` | header | `string` | No | Unique key (maximum 100 characters). Sending again with the same key does not create a duplicate job and returns the previous result. |

**Headers**

```json
{
  "Idempotency-Key": "nb-77"
}
```

**Example request**

```json
{
  "bankId": "3",
  "count": 1000,
  "filters": {
    "operator": "mci"
  },
  "lineId": "1",
  "text": "سلام، تخفیف ویژه!"
}
```

**Example response**

```json
{
  "batchId": "940",
  "count": 1000,
  "smsPrice": "980000",
  "fee": "20000",
  "replayed": false
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 400 | `validation_error` | The input is invalid (details in the response). |
| 402 | `insufficient_balance` | Insufficient credit. |
| 404 | `not_found` | The bank was not found or does not belong to you. |

</div>
</details>
