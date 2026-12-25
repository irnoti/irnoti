# VoIP: inbound route, ring group, IVR, time condition and extension

[← All categories](README.md) · [فارسی](../fa/voip-routing.md) · **English** · [العربية](../ar/voip-routing.md) · [Türkçe](../tr/voip-routing.md) · [Русский](../ru/voip-routing.md)

<div>

Click an item to open it.

</div>

<a id="voip-routing-guide"></a>
<details>
<summary>📘 <b>Inbound routing and phone system guide</b></summary>

<div>

The inbound call path of each of your numbers is built from the following components:

1. **Number route** (`/voip/routes`): the final destination of the call.
2. **Ring group** (`/voip/groups`): distributing among several people or softphones.
3. **IVR** (`/voip/ivrs`): a "press one for sales" menu.
4. **Time condition** (`/voip/time-conditions`): office hours and holidays.
5. **Extension** (`/voip/extensions`) and **SIP account** (`/voip/sip-accounts`) for employee softphones.

For visual design and testing without real calls, use the canvas (`/voip/flows`): save a draft, `check`, `simulate`, then `publish`. Any route that records must be given `recordConsent: true`.

**Suggested order:** SIP account → extension → ring group → IVR → time condition → number route (or build everything on the canvas and publish it).

</div>
</details>


<a id="voip-routes"></a>
<details>
<summary><code>GET</code> <b>Number call routes</b> — <code>/voip/routes</code></summary>

<div>

`GET /voip/routes`

Key scope: `sms.read` · Sandbox: No

Inbound call routes of your numbers.

For each purchased number, the route configuration (ringing a phone, IVR, time condition, …) and whether it is active. All VoIP paths work with the `sms.read` (read) and `sms.send` (change) scopes and require the VoIP feature in the user group. A project key does not have access to these paths.

**Example response**

```json
[
  {
    "numberId": "9",
    "number": "02112345678",
    "enabled": true,
    "config": {
      "type": "forward",
      "to": [
        "09121234567"
      ]
    }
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


<a id="voip-route-put"></a>
<details>
<summary><code>PUT</code> <b>Configure a number's route</b> — <code>/voip/routes/{numberId}</code></summary>

<div>

`PUT /voip/routes/{numberId}`

Key scope: `sms.send` · Sandbox: No

Saves the inbound call route of a number.

`config` describes the route (direct destination, ring group, IVR or time condition). If the route includes call recording you must provide `recordConsent: true`, meaning both parties are informed of the recording.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `numberId` | path | `string` | Yes | Purchased number ID. |
| `config` | body | `object` | Yes | Route configuration. |
| `recordConsent` | body | `boolean` | No | Confirms that the recording is announced to both parties. |
| `enabled` | body | `boolean` | No | Active/inactive. |

**Path parameters**

```json
{
  "numberId": "9"
}
```

**Example request**

```json
{
  "config": {
    "type": "forward",
    "to": [
      "09121234567"
    ]
  },
  "enabled": true
}
```

**Example response**

```json
{
  "numberId": "9",
  "enabled": true
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 400 | `validation_error` | The input is invalid (details in the response). |
| 404 | `not_found` | The number was not found or does not belong to you. |

</div>
</details>


<a id="voip-route-delete"></a>
<details>
<summary><code>DELETE</code> <b>Delete a number's route</b> — <code>/voip/routes/{numberId}</code></summary>

<div>

`DELETE /voip/routes/{numberId}`

Key scope: `sms.send` · Sandbox: No

Removes the number's route.

Response with no body (204). The number is still yours, but inbound calls are not answered.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `numberId` | path | `string` | Yes | Number ID. |

**Path parameters**

```json
{
  "numberId": "9"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The number was not found or does not belong to you. |

</div>
</details>


<a id="voip-route-preview"></a>
<details>
<summary><code>GET</code> <b>Preview a route at a given time</b> — <code>/voip/routes/{numberId}/preview</code></summary>

<div>

`GET /voip/routes/{numberId}/preview`

Key scope: `sms.read` · Sandbox: No

Shows where a call goes at the given time.

For checking time conditions and holidays. Give `at` in ISO 8601; default is now.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `numberId` | path | `string` | Yes | Number ID. |
| `at` | query | `string (ISO 8601)` | No | Hypothetical time. |

**Path parameters**

```json
{
  "numberId": "9"
}
```

**Query parameters**

```json
{
  "at": "2026-11-01T20:00:00Z"
}
```

**Example response**

```json
{
  "destination": {
    "type": "voicemail"
  },
  "reason": "خارج از ساعت کاری"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The number was not found or does not belong to you. |

</div>
</details>


<a id="voip-groups"></a>
<details>
<summary><code>GET</code> <b>Ring groups</b> — <code>/voip/groups</code></summary>

<div>

`GET /voip/groups`

Key scope: `sms.read` · Sandbox: No

Groups that distribute a call among several people.

Members are phone numbers or your own softphones.

**Example response**

```json
[
  {
    "id": "4",
    "name": "پشتیبانی",
    "strategy": "ring_all",
    "members": [
      "09121234567",
      "sip:2"
    ],
    "ringTimeoutSec": 25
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


<a id="voip-group-create"></a>
<details>
<summary><code>POST</code> <b>Create ring group</b> — <code>/voip/groups</code></summary>

<div>

`POST /voip/groups`

Key scope: `sms.send` · Sandbox: No

A new ring group.

Then reference it in a number's route or in an IVR.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `name` | body | `string` | Yes | Group name (≤80). |
| `strategy` | body | `string` | No | Ring method; default `ring_all` (all at once). |
| `members` | body | `string[]` | Yes | Numbers or `sip:<account ID>` (1 to 20 members). |
| `ringTimeoutSec` | body | `integer` | No | Ring timeout (5 to 120 seconds, default 25). |

**Example request**

```json
{
  "name": "پشتیبانی",
  "members": [
    "09121234567",
    "sip:2"
  ],
  "ringTimeoutSec": 25
}
```

**Example response**

```json
{
  "id": "4",
  "name": "پشتیبانی"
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


<a id="voip-group-update"></a>
<details>
<summary><code>PUT</code> <b>Edit ring group</b> — <code>/voip/groups/{id}</code></summary>

<div>

`PUT /voip/groups/{id}`

Key scope: `sms.send` · Sandbox: No

Rewrites the whole group.

Response with no body (204).

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Group ID. |
| `name` | body | `string` | Yes | Group name (≤80). |
| `strategy` | body | `string` | No | Ring method; default `ring_all` (all at once). |
| `members` | body | `string[]` | Yes | Numbers or `sip:<account ID>` (1 to 20 members). |
| `ringTimeoutSec` | body | `integer` | No | Ring timeout (5 to 120 seconds, default 25). |

**Path parameters**

```json
{
  "id": "4"
}
```

**Example request**

```json
{
  "name": "پشتیبانی",
  "members": [
    "09121234567"
  ],
  "ringTimeoutSec": 30
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 400 | `validation_error` | The input is invalid (details in the response). |
| 404 | `not_found` | The group was not found or does not belong to you. |

</div>
</details>


<a id="voip-group-delete"></a>
<details>
<summary><code>DELETE</code> <b>Delete ring group</b> — <code>/voip/groups/{id}</code></summary>

<div>

`DELETE /voip/groups/{id}`

Key scope: `sms.send` · Sandbox: No

Deletes the group.

Response with no body (204). If a route references it, that route must be fixed first.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Group ID. |

**Path parameters**

```json
{
  "id": "4"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The group was not found or does not belong to you. |
| 409 | `conflict` | The group is used in a route or IVR. |

</div>
</details>


<a id="voip-ivrs"></a>
<details>
<summary><code>GET</code> <b>Voice menus (IVR)</b> — <code>/voip/ivrs</code></summary>

<div>

`GET /voip/ivrs`

Key scope: `sms.read` · Sandbox: No

The interactive menus that have been created.

Each IVR is a tree of prompts and options.

**Example response**

```json
[
  {
    "id": "6",
    "name": "منوی اصلی"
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


<a id="voip-ivr-create"></a>
<details>
<summary><code>POST</code> <b>Create IVR</b> — <code>/voip/ivrs</code></summary>

<div>

`POST /voip/ivrs`

Key scope: `sms.send` · Sandbox: No

A new voice menu.

You can also use the canvas (`/voip/flows`) for visual design.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `name` | body | `string` | Yes | Name (≤80). |
| `tree` | body | `object` | Yes | Menu tree: welcome prompt, options (keys 0 to 9) and the destination of each. |

**Example request**

```json
{
  "name": "منوی اصلی",
  "tree": {
    "prompt": {
      "type": "tts",
      "text": "برای فروش یک و برای پشتیبانی دو را بزنید"
    },
    "options": {
      "1": {
        "type": "forward",
        "to": [
          "09121234567"
        ]
      },
      "2": {
        "type": "group",
        "id": "4"
      }
    }
  }
}
```

**Example response**

```json
{
  "id": "6",
  "name": "منوی اصلی"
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


<a id="voip-ivr-update"></a>
<details>
<summary><code>PUT</code> <b>Edit IVR</b> — <code>/voip/ivrs/{id}</code></summary>

<div>

`PUT /voip/ivrs/{id}`

Key scope: `sms.send` · Sandbox: No

Rewrites the IVR.

Response with no body (204).

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | IVR ID. |
| `name` | body | `string` | Yes | Name (≤80). |
| `tree` | body | `object` | Yes | Menu tree: welcome prompt, options (keys 0 to 9) and the destination of each. |

**Path parameters**

```json
{
  "id": "6"
}
```

**Example request**

```json
{
  "name": "منوی اصلی",
  "tree": {
    "prompt": {
      "type": "tts",
      "text": "برای فروش یک و برای پشتیبانی دو را بزنید"
    },
    "options": {
      "1": {
        "type": "forward",
        "to": [
          "09121234567"
        ]
      },
      "2": {
        "type": "group",
        "id": "4"
      }
    }
  }
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 400 | `validation_error` | The input is invalid (details in the response). |
| 404 | `not_found` | The IVR was not found or does not belong to you. |

</div>
</details>


<a id="voip-ivr-delete"></a>
<details>
<summary><code>DELETE</code> <b>Delete IVR</b> — <code>/voip/ivrs/{id}</code></summary>

<div>

`DELETE /voip/ivrs/{id}`

Key scope: `sms.send` · Sandbox: No

Deletes the IVR.

Response with no body (204).

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | IVR ID. |

**Path parameters**

```json
{
  "id": "6"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The IVR was not found or does not belong to you. |
| 409 | `conflict` | The IVR is used in a route. |

</div>
</details>


<a id="voip-tc-list"></a>
<details>
<summary><code>GET</code> <b>Time conditions</b> — <code>/voip/time-conditions</code></summary>

<div>

`GET /voip/time-conditions`

Key scope: `sms.read` · Sandbox: No

Rules that change the call destination based on time of day and holidays.

Up to 50 conditions.

**Example response**

```json
[
  {
    "id": "2",
    "name": "ساعت اداری"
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


<a id="voip-tc-create"></a>
<details>
<summary><code>POST</code> <b>Create time condition</b> — <code>/voip/time-conditions</code></summary>

<div>

`POST /voip/time-conditions`

Key scope: `sms.send` · Sandbox: No

A new time condition.

Within the hours, `matchDest` runs; outside them (or on holidays), `elseDest`.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `name` | body | `string` | Yes | Name (≤80). |
| `hours` | body | `object` | Yes | Weekly working hours for each day. |
| `holidays` | body | `object[]` | No | Holidays (dates). |
| `matchDest` | body | `object` | Yes | Destination during working hours. |
| `elseDest` | body | `object` | Yes | Destination outside hours or on holidays. |

**Example request**

```json
{
  "name": "ساعت اداری",
  "hours": {
    "sat": [
      [
        "08:00",
        "17:00"
      ]
    ]
  },
  "holidays": [],
  "matchDest": {
    "type": "group",
    "id": "4"
  },
  "elseDest": {
    "type": "voicemail"
  }
}
```

**Example response**

```json
{
  "id": "2",
  "name": "ساعت اداری"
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


<a id="voip-tc-update"></a>
<details>
<summary><code>PUT</code> <b>Edit time condition</b> — <code>/voip/time-conditions/{id}</code></summary>

<div>

`PUT /voip/time-conditions/{id}`

Key scope: `sms.send` · Sandbox: No

Rewrites the condition.

Response with no body (204).

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Condition ID. |
| `name` | body | `string` | Yes | Name (≤80). |
| `hours` | body | `object` | Yes | Weekly working hours for each day. |
| `holidays` | body | `object[]` | No | Holidays (dates). |
| `matchDest` | body | `object` | Yes | Destination during working hours. |
| `elseDest` | body | `object` | Yes | Destination outside hours or on holidays. |

**Path parameters**

```json
{
  "id": "2"
}
```

**Example request**

```json
{
  "name": "ساعت اداری",
  "hours": {
    "sat": [
      [
        "08:00",
        "17:00"
      ]
    ]
  },
  "holidays": [],
  "matchDest": {
    "type": "group",
    "id": "4"
  },
  "elseDest": {
    "type": "voicemail"
  }
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 400 | `validation_error` | The input is invalid (details in the response). |
| 404 | `not_found` | The condition was not found or does not belong to you. |

</div>
</details>


<a id="voip-tc-delete"></a>
<details>
<summary><code>DELETE</code> <b>Delete time condition</b> — <code>/voip/time-conditions/{id}</code></summary>

<div>

`DELETE /voip/time-conditions/{id}`

Key scope: `sms.send` · Sandbox: No

Deletes the condition.

Response with no body (204).

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Condition ID. |

**Path parameters**

```json
{
  "id": "2"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The condition was not found or does not belong to you. |

</div>
</details>


<a id="voip-ext-list"></a>
<details>
<summary><code>GET</code> <b>Extensions</b> — <code>/voip/extensions</code></summary>

<div>

`GET /voip/extensions`

Key scope: `sms.read` · Sandbox: No

PBX extensions (up to 100).

A caller can choose an extension in an IVR or voice confirmation.

**Example response**

```json
[
  {
    "id": "4",
    "number": "101",
    "name": "فروش"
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


<a id="voip-ext-create"></a>
<details>
<summary><code>POST</code> <b>Create extension</b> — <code>/voip/extensions</code></summary>

<div>

`POST /voip/extensions`

Key scope: `sms.send` · Sandbox: No

A new extension.

The extension number is unique within your account.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `number` | body | `string` | Yes | Extension number (2 to 8 digits). |
| `name` | body | `string` | Yes | Name (≤80). |
| `sipAccountId` | body | `string` | No | The softphone that rings. |
| `forwardTo` | body | `string[]` | No | Numbers that ring simultaneously (maximum 5). |
| `ringTimeoutSec` | body | `integer` | No | Ring timeout (5 to 120). |

**Example request**

```json
{
  "number": "101",
  "name": "فروش",
  "sipAccountId": "2",
  "forwardTo": [
    "09121234567"
  ],
  "ringTimeoutSec": 25
}
```

**Example response**

```json
{
  "id": "4",
  "number": "101"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 400 | `validation_error` | The input is invalid (details in the response). |
| 409 | `conflict` | This extension number already exists. |

</div>
</details>


<a id="voip-ext-update"></a>
<details>
<summary><code>PUT</code> <b>Edit extension</b> — <code>/voip/extensions/{id}</code></summary>

<div>

`PUT /voip/extensions/{id}`

Key scope: `sms.send` · Sandbox: No

Rewrites the extension.

Response with no body (204).

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Extension ID. |
| `number` | body | `string` | Yes | Extension number (2 to 8 digits). |
| `name` | body | `string` | Yes | Name (≤80). |
| `sipAccountId` | body | `string` | No | The softphone that rings. |
| `forwardTo` | body | `string[]` | No | Numbers that ring simultaneously (maximum 5). |
| `ringTimeoutSec` | body | `integer` | No | Ring timeout (5 to 120). |

**Path parameters**

```json
{
  "id": "4"
}
```

**Example request**

```json
{
  "number": "101",
  "name": "فروش",
  "sipAccountId": "2",
  "forwardTo": [
    "09121234567"
  ],
  "ringTimeoutSec": 25
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 400 | `validation_error` | The input is invalid (details in the response). |
| 404 | `not_found` | The extension was not found or does not belong to you. |

</div>
</details>


<a id="voip-ext-delete"></a>
<details>
<summary><code>DELETE</code> <b>Delete extension</b> — <code>/voip/extensions/{id}</code></summary>

<div>

`DELETE /voip/extensions/{id}`

Key scope: `sms.send` · Sandbox: No

Deletes the extension.

Response with no body (204).

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Extension ID. |

**Path parameters**

```json
{
  "id": "4"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The extension was not found or does not belong to you. |

</div>
</details>
