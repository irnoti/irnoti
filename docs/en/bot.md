# Bot builder (Telegram and Bale)

[← All categories](README.md) · [فارسی](../fa/bot.md) · **English** · [العربية](../ar/bot.md) · [Türkçe](../tr/bot.md) · [Русский](../ru/bot.md)

<div>

Click an item to open it.

</div>

<a id="bot-quickstart"></a>
<details>
<summary>📘 <b>Bot builder quickstart</b></summary>

<div>

The bot builder creates a Telegram or Bale bot with your own token and makes it ready to send messages and verification codes.

## 1. Key
Create a key with the `bot.read` (read) and `bot.send` (send) scopes.

## 2. Bots
```bash
curl https://api.irnoti.com/v1/botbuilder/bots -H "Authorization: Bearer $API_KEY"
```
Creating and renewing bots (price and type) is done from the panel; `joinUrl` is the join link, and you can add a `ref` tag for each campaign (`…/b/ab12cd/ig-campaign`).

## 3. Send a message
```bash
curl -X POST https://api.irnoti.com/v1/botbuilder/bots/5/send \
  -H "Authorization: Bearer $API_KEY" -H "Content-Type: application/json" -H "Idempotency-Key: order-18" \
  -d '{"to":{"phone":"09121234567"},"message":{"text":"Your order has been shipped ✅"}}'
```
`to` contains exactly one of `chatId`, `ref`, `phone` or `all`. The subscriber must have started the bot beforehand.

## 4. Verification code
`POST …/otp` sends a 4 to 8 digit code and returns the code itself in the response so you can compare it with the user's input; a cheap replacement for SMS for bot users.

</div>
</details>


<a id="bot-info"></a>
<details>
<summary><code>GET</code> <b>Bot builder information</b> — <code>/botbuilder/info</code></summary>

<div>

`GET /botbuilder/info`

Key scope: `bot.read` · Sandbox: No

Bot types, tariffs and your account limits.

For showing bot-creation options (introduction, store, …), the monthly price of each type and renewal periods (1, 3, 6 or 12 months).

**Example response**

```json
{
  "kinds": [
    {
      "kind": "shop",
      "label": "فروشگاهی",
      "monthlyFee": "300000"
    }
  ],
  "termMonths": [
    1,
    3,
    6,
    12
  ]
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |

</div>
</details>


<a id="bot-list"></a>
<details>
<summary><code>GET</code> <b>List bots</b> — <code>/botbuilder/bots</code></summary>

<div>

`GET /botbuilder/bots`

Key scope: `bot.read` · Sandbox: No

Bots created with the bot builder.

Each bot: ID, channel (`telegram`/`bale`), name and username, status (`active`/`paused`), type, subscription end date (`paidUntil`), join link (`joinUrl`), direct link and subscriber count. A paired bot (Telegram+Bale) appears under `pair`.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `projectId` | query | `string` | No | Only the bots of one project. |

**Example response**

```json
[
  {
    "id": "5",
    "projectId": null,
    "channel": "telegram",
    "name": "فروشگاه من",
    "username": "my_shop_bot",
    "status": "active",
    "kind": "shop",
    "kindLabel": "فروشگاهی",
    "paidUntil": "2026-12-01T00:00:00.000Z",
    "expired": false,
    "joinUrl": "https://irnoti.com/b/ab12cd",
    "directUrl": "https://t.me/my_shop_bot",
    "subscribers": 124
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


<a id="bot-get"></a>
<details>
<summary><code>GET</code> <b>Bot details</b> — <code>/botbuilder/bots/{id}</code></summary>

<div>

`GET /botbuilder/bots/{id}`

Key scope: `bot.read` · Sandbox: No

Properties of one bot.

The same structure as a list item, plus the welcome and help texts.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Bot ID. |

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
  "channel": "telegram",
  "name": "فروشگاه من",
  "status": "active",
  "welcomeText": "خوش آمدید!",
  "helpText": null,
  "subscribers": 124
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The bot was not found or does not belong to you. |

</div>
</details>


<a id="bot-customers"></a>
<details>
<summary><code>GET</code> <b>Bot customers</b> — <code>/botbuilder/bots/{id}/customers</code></summary>

<div>

`GET /botbuilder/bots/{id}/customers`

Key scope: `bot.read` · Sandbox: No

Registered customers (name, phone, address).

Searched with `q` and paginated with `take`/`before`.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Bot ID. |
| `q` | query | `string` | No | Search term. |
| `take` | query | `integer` | No | Count. |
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
    "id": "71",
    "fullName": "علی رضایی",
    "phone": "09121234567",
    "address": "تهران"
  }
]
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The bot was not found or does not belong to you. |

</div>
</details>


<a id="bot-subscribers"></a>
<details>
<summary><code>GET</code> <b>Bot subscribers</b> — <code>/botbuilder/bots/{id}/subscribers</code></summary>

<div>

`GET /botbuilder/bots/{id}/subscribers`

Key scope: `bot.read` · Sandbox: No

Users who have started the bot.

Newest first; pagination with `take`/`before`.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Bot ID. |
| `take` | query | `integer` | No | Count. |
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
    "id": "901",
    "chatId": "123456",
    "username": "ali",
    "firstName": "علی",
    "ref": "ig-campaign",
    "status": "active",
    "joinedAt": "2026-10-01T09:00:00.000Z",
    "phone": null,
    "fullName": null,
    "address": null
  }
]
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The bot was not found or does not belong to you. |

</div>
</details>


<a id="bot-messages"></a>
<details>
<summary><code>GET</code> <b>Messages sent by the bot</b> — <code>/botbuilder/bots/{id}/messages</code></summary>

<div>

`GET /botbuilder/bots/{id}/messages`

Key scope: `bot.read` · Sandbox: No

History of the messages the bot has sent.

Each row: status (`queued`/`sent`/`failed`), error and cost (rial, string).

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Bot ID. |
| `take` | query | `integer` | No | Count (maximum 200). |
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
    "id": "3301",
    "chatId": "123456",
    "kind": "text",
    "status": "sent",
    "error": null,
    "price": "0",
    "createdAt": "2026-10-30T10:00:00.000Z"
  }
]
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The bot was not found or does not belong to you. |

</div>
</details>


<a id="bot-stats"></a>
<details>
<summary><code>GET</code> <b>Bot sending statistics</b> — <code>/botbuilder/bots/{id}/stats</code></summary>

<div>

`GET /botbuilder/bots/{id}/stats`

Key scope: `bot.read` · Sandbox: No

Number of messages sent, failed and queued.

Integers.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Bot ID. |

**Path parameters**

```json
{
  "id": "5"
}
```

**Example response**

```json
{
  "sent": 1200,
  "failed": 14,
  "queued": 0
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The bot was not found or does not belong to you. |

</div>
</details>


<a id="bot-shop-orders"></a>
<details>
<summary><code>GET</code> <b>Bot store orders</b> — <code>/botbuilder/bots/{id}/shop/orders</code></summary>

<div>

`GET /botbuilder/bots/{id}/shop/orders`

Key scope: `bot.read` · Sandbox: No

Orders placed in a store bot.

Status: `new`, `confirmed`, `shipped`, `done`, `canceled`. `payment` filters by payment method.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Bot ID. |
| `status` | query | `string` | No | Order status filter. |
| `payment` | query | `string` | No | Payment method filter. |

**Path parameters**

```json
{
  "id": "5"
}
```

**Query parameters**

```json
{
  "status": "new"
}
```

**Example response**

```json
[
  {
    "id": "18",
    "status": "new",
    "total": "1250000",
    "items": [
      {
        "title": "کفش ورزشی",
        "qty": 1
      }
    ],
    "createdAt": "2026-10-30T09:30:00.000Z"
  }
]
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The bot was not found or does not belong to you. |

</div>
</details>


<a id="bot-shop-stats"></a>
<details>
<summary><code>GET</code> <b>Bot store statistics</b> — <code>/botbuilder/bots/{id}/shop/stats</code></summary>

<div>

`GET /botbuilder/bots/{id}/shop/stats`

Key scope: `bot.read` · Sandbox: No

Total orders and sales.

Amounts are in rial, as strings.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Bot ID. |

**Path parameters**

```json
{
  "id": "5"
}
```

**Example response**

```json
{
  "orders": 42,
  "revenue": "52000000",
  "pending": 3
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The bot was not found or does not belong to you. |

</div>
</details>


<a id="bot-send"></a>
<details>
<summary><code>POST</code> <b>Send a message from the bot</b> — <code>/botbuilder/bots/{id}/send</code></summary>

<div>

`POST /botbuilder/bots/{id}/send`

Key scope: `bot.send` · Sandbox: No

Sends a message or media to one subscriber (or all).

Sending is always asynchronous and queued. For a single recipient, `recipient` is returned in the response. Sending to `all` is allowed only for bots with an active subscription.

**Note:** the subscriber must have started the bot beforehand.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Bot ID. |
| `to` | body | `object` | Yes | Recipient; exactly one of `chatId`, `ref` (join link tag), `phone` (number registered in the bot) or `all: true` (all subscribers). |
| `message` | body | `object` | Yes | `{ text?, parseMode?: HTML\|Markdown, buttons?, media?: {type, url}, silent? }`; text or media is required (text ≤4000 characters, caption ≤1000). Buttons are an array of rows (each row 1 to 4 buttons with `url` or `callback`), and the media URL must be https. |
| `Idempotency-Key` | header | `string` | No | Unique key (maximum 100 characters). Sending again with the same key does not create a duplicate job and returns the previous result. |

**Path parameters**

```json
{
  "id": "5"
}
```

**Headers**

```json
{
  "Idempotency-Key": "order-18-shipped"
}
```

**Example request**

```json
{
  "to": {
    "phone": "09121234567"
  },
  "message": {
    "text": "سفارش شما ارسال شد ✅",
    "buttons": [
      [
        {
          "text": "پیگیری",
          "url": "https://shop.example.com/track/18"
        }
      ]
    ]
  }
}
```

**Example response**

```json
{
  "queued": 1,
  "recipient": {
    "ref": "ig-campaign",
    "chatId": "123456"
  }
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 400 | `validation_error` | The input is invalid (details in the response). |
| 404 | `not_found` | The bot or subscriber was not found or does not belong to you. |
| 409 | `conflict` | The bot subscription has expired. |

</div>
</details>


<a id="bot-otp"></a>
<details>
<summary><code>POST</code> <b>Send a verification code from the bot</b> — <code>/botbuilder/bots/{id}/otp</code></summary>

<div>

`POST /botbuilder/bots/{id}/otp`

Key scope: `bot.send` · Sandbox: No

Generates a numeric code, sends it to the subscriber and returns the code itself.

For confirming login via the bot instead of SMS. `length` between 4 and 8, and `template` a text containing `{code}`. You must compare the code with the user's input yourself; the default validity is a few minutes (`expiresInSec`).

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Bot ID. |
| `to` | body | `object` | Yes | Recipient; exactly one of `chatId`, `ref` (join link tag), `phone` (number registered in the bot) or `all: true` (all subscribers). |
| `length` | body | `integer` | No | Number of digits (4 to 8). |
| `template` | body | `string` | No | Message text containing `{code}`. |
| `Idempotency-Key` | header | `string` | No | Unique key (maximum 100 characters). Sending again with the same key does not create a duplicate job and returns the previous result. |

**Path parameters**

```json
{
  "id": "5"
}
```

**Example request**

```json
{
  "to": {
    "phone": "09121234567"
  },
  "length": 6
}
```

**Example response**

```json
{
  "queued": 1,
  "code": "482910",
  "expiresInSec": 300,
  "recipient": {
    "ref": null,
    "chatId": "123456"
  }
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 400 | `validation_error` | The input is invalid (details in the response). |
| 404 | `not_found` | The bot or subscriber was not found or does not belong to you. |

</div>
</details>
