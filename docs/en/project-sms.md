# Business SMS (project)

[← All categories](README.md) · [فارسی](../fa/project-sms.md) · **English** · [العربية](../ar/project-sms.md) · [Türkçe](../tr/project-sms.md) · [Русский](../ru/project-sms.md)

<div>

Click an item to open it.

</div>

<a id="prj-send"></a>
<details>
<summary><code>POST</code> <b>Send project SMS</b> — <code>/project-sms/send</code></summary>

<div>

`POST /project-sms/send`

Key scope: `project.sms.send` · Sandbox: No

Send from the project's SMS pack (not the personal wallet).

The same sending engine as `/sms`, but the cost and history belong to the project. Maximum 1000 recipients per request and 1600 characters of text. Limit: 600 requests per minute. Requires full identity verification.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `projectId` | body | `string` | No | Project ID. A project key is bound to one project and does not need this field; a personal key and a panel token must provide it. |
| `lineId` | body | `string` | No | Sender line; if omitted, the project's default line. |
| `to` | body | `string[]` | Yes | Recipient numbers. |
| `text` | body | `string` | Yes | Message text. |
| `Idempotency-Key` | header | `string` | No | Unique key (maximum 100 characters). Sending again with the same key does not create a duplicate job and returns the previous result. |

**Headers**

```json
{
  "Idempotency-Key": "prj-1"
}
```

**Example request**

```json
{
  "to": [
    "09121234567"
  ],
  "text": "گزارش روزانه آماده است"
}
```

**Example response**

```json
{
  "batchId": "77",
  "count": 1,
  "totalPrice": "980",
  "replayed": false
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 400 | `project_required` | Personal key without `projectId`. |
| 402 | `insufficient_balance` | Insufficient credit. |

</div>
</details>


<a id="prj-pattern"></a>
<details>
<summary><code>POST</code> <b>Send project pattern</b> — <code>/project-sms/pattern</code></summary>

<div>

`POST /project-sms/pattern`

Key scope: `project.sms.send` · Sandbox: No

Send template-based messages (such as OTP) from the project's pack.

Like `POST /sms/pattern`; `params` replaces the template variables (each value at most 500 characters). Limit: 1200 requests per minute.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `projectId` | body | `string` | No | Project ID. A project key is bound to one project and does not need this field; a personal key and a panel token must provide it. |
| `code` | body | `string` | Yes | Pattern code. |
| `to` | body | `string` | Yes | Recipient number. |
| `params` | body | `object` | No | Values of the template variables, for example `{ "code": "123456" }`. |
| `Idempotency-Key` | header | `string` | No | Unique key (maximum 100 characters). Sending again with the same key does not create a duplicate job and returns the previous result. |

**Example request**

```json
{
  "code": "login-otp",
  "to": "09121234567",
  "params": {
    "code": "123456"
  }
}
```

**Example response**

```json
{
  "batchId": "78",
  "count": 1,
  "totalPrice": "980",
  "replayed": false
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The pattern was not found or does not belong to you. |

</div>
</details>


<a id="prj-quote"></a>
<details>
<summary><code>POST</code> <b>Project SMS cost estimate</b> — <code>/project-sms/quote</code></summary>

<div>

`POST /project-sms/quote`

Key scope: `project.sms.read` · Sandbox: No

Calculates the cost and number of parts without sending.

Input is the same as `POST /project-sms/send`.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `projectId` | body | `string` | No | Project ID. A project key is bound to one project and does not need this field; a personal key and a panel token must provide it. |
| `lineId` | body | `string` | No | Sender line. |
| `to` | body | `string[]` | Yes | Numbers. |
| `text` | body | `string` | Yes | Text. |

**Example request**

```json
{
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

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |

</div>
</details>


<a id="prj-messages"></a>
<details>
<summary><code>GET</code> <b>Project messages</b> — <code>/project-sms/messages</code></summary>

<div>

`GET /project-sms/messages`

Key scope: `project.sms.read` · Sandbox: No

History of SMS sent by the project, newest first.

The structure of each message is the same as `GET /sms/messages`.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `projectId` | query | `string` | No | Project ID. A project key is bound to one project and does not need this field; a personal key and a panel token must provide it. |
| `take` | query | `integer` | No | Count (1 to 200). |
| `before` | query | `string` | No | Only messages with a smaller ID. |

**Query parameters**

```json
{
  "take": "20"
}
```

**Example response**

```json
[
  {
    "id": "9001",
    "to": "09121234567",
    "status": "delivered",
    "totalPrice": "980"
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


<a id="prj-usage"></a>
<details>
<summary><code>GET</code> <b>Project pack usage</b> — <code>/project-sms/usage</code></summary>

<div>

`GET /project-sms/usage`

Key scope: `project.sms.read` · Sandbox: No

Remaining pack and project usage.

The values are counts/rial amounts.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `projectId` | query | `string` | No | Project ID. A project key is bound to one project and does not need this field; a personal key and a panel token must provide it. |

**Example response**

```json
{
  "package": 10000,
  "used": 2310,
  "remaining": 7690
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |

</div>
</details>
