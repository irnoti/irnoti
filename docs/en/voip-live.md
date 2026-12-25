# VoIP: live calls and conferences

[← All categories](README.md) · [فارسی](../fa/voip-live.md) · **English** · [العربية](../ar/voip-live.md) · [Türkçe](../tr/voip-live.md) · [Русский](../ru/voip-live.md)

<div>

Click an item to open it.

</div>

<a id="voip-hangup"></a>
<details>
<summary><code>POST</code> <b>Hang up a call</b> — <code>/voip/calls/{id}/hangup</code></summary>

<div>

`POST /voip/calls/{id}/hangup`

Key scope: `sms.send` · Sandbox: No

Ends an ongoing call.

Response with no body (204). Get the ID from `GET /voip/live`.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Call ID. |

**Path parameters**

```json
{
  "id": "120"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The call was not found or does not belong to you. |

</div>
</details>


<a id="voip-hold"></a>
<details>
<summary><code>POST</code> <b>Hold a call</b> — <code>/voip/calls/{id}/hold</code></summary>

<div>

`POST /voip/calls/{id}/hold`

Key scope: `sms.send` · Sandbox: No

Puts the call on hold or takes it off hold.

Response with no body (204).

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Call ID. |
| `on` | body | `boolean` | No | `true` (default) hold, `false` resume. |

**Path parameters**

```json
{
  "id": "120"
}
```

**Example request**

```json
{
  "on": true
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The call was not found or does not belong to you. |

</div>
</details>


<a id="voip-transfer"></a>
<details>
<summary><code>POST</code> <b>Transfer a call</b> — <code>/voip/calls/{id}/transfer</code></summary>

<div>

`POST /voip/calls/{id}/transfer`

Key scope: `sms.send` · Sandbox: No

Transfers the call to another number or extension.

Response with no body (204).

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Call ID. |
| `to` | body | `string` | Yes | Destination (number or extension). |

**Path parameters**

```json
{
  "id": "120"
}
```

**Example request**

```json
{
  "to": "102"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The call was not found or does not belong to you. |

</div>
</details>


<a id="voip-spy"></a>
<details>
<summary><code>POST</code> <b>Supervisor monitoring</b> — <code>/voip/calls/{id}/spy</code></summary>

<div>

`POST /voip/calls/{id}/spy`

Key scope: `sms.send` · Sandbox: No

Connects a supervisor to the call.

`mode`: `listen` listen only, `whisper` speak to the agent only, `barge` join the conversation. It is logged. Limit: 10 per minute.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Call ID. |
| `supervisor` | body | `string` | Yes | Supervisor's number. |
| `mode` | body | `string` | No | `listen` (default), `whisper` or `barge`. |

**Path parameters**

```json
{
  "id": "120"
}
```

**Example request**

```json
{
  "supervisor": "09121234567",
  "mode": "listen"
}
```

**Example response**

```json
{
  "ok": true
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The call was not found or does not belong to you. |
| 429 | `rate_limited` | The number of requests exceeded the allowed limit; try again after the `Retry-After` time. |

</div>
</details>


<a id="voip-conf-list"></a>
<details>
<summary><code>GET</code> <b>Conferences</b> — <code>/voip/conferences</code></summary>

<div>

`GET /voip/conferences`

Key scope: `sms.read` · Sandbox: No

Active and recent conferences.

The current participants of each are returned.

**Example response**

```json
[
  {
    "id": "3",
    "name": "جلسه هفتگی",
    "status": "active",
    "participants": 3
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


<a id="voip-conf-create"></a>
<details>
<summary><code>POST</code> <b>Create conference</b> — <code>/voip/conferences</code></summary>

<div>

`POST /voip/conferences`

Key scope: `sms.send` · Sandbox: No

Creates a conference room and calls the participants.

Up to 20 participants. Cost per each participant's call tariff. Limit: 10 per minute.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `name` | body | `string` | Yes | Name. |
| `participants` | body | `string[]` | No | Numbers (maximum 20). |
| `callerId` | body | `string` | No | Caller ID number. |

**Example request**

```json
{
  "name": "جلسه هفتگی",
  "participants": [
    "09121234567",
    "09351234567"
  ]
}
```

**Example response**

```json
{
  "id": "3",
  "name": "جلسه هفتگی",
  "status": "active"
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


<a id="voip-conf-add"></a>
<details>
<summary><code>POST</code> <b>Add participant</b> — <code>/voip/conferences/{id}/participants</code></summary>

<div>

`POST /voip/conferences/{id}/participants`

Key scope: `sms.send` · Sandbox: No

Invites another person to the conference.

Limit: 30 per minute.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Conference ID. |
| `number` | body | `string` | Yes | Number. |
| `callerId` | body | `string` | No | Caller ID number. |

**Path parameters**

```json
{
  "id": "3"
}
```

**Example request**

```json
{
  "number": "09351234567"
}
```

**Example response**

```json
{
  "ok": true
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The conference was not found or does not belong to you. |
| 402 | `insufficient_balance` | Insufficient credit. |
| 429 | `rate_limited` | The number of requests exceeded the allowed limit; try again after the `Retry-After` time. |

</div>
</details>


<a id="voip-conf-end"></a>
<details>
<summary><code>POST</code> <b>End conference</b> — <code>/voip/conferences/{id}/end</code></summary>

<div>

`POST /voip/conferences/{id}/end`

Key scope: `sms.send` · Sandbox: No

Closes the conference and disconnects everyone.

The response includes a duration summary.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Conference ID. |

**Path parameters**

```json
{
  "id": "3"
}
```

**Example response**

```json
{
  "id": "3",
  "status": "ended"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The conference was not found or does not belong to you. |

</div>
</details>
