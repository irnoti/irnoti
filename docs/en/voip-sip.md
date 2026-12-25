# VoIP: SIP accounts (softphone)

[← All categories](README.md) · [فارسی](../fa/voip-sip.md) · **English** · [العربية](../ar/voip-sip.md) · [Türkçe](../tr/voip-sip.md) · [Русский](../ru/voip-sip.md)

<div>

Click an item to open it.

</div>

<a id="voip-sip-list"></a>
<details>
<summary><code>GET</code> <b>SIP accounts</b> — <code>/voip/sip-accounts</code></summary>

<div>

`GET /voip/sip-accounts`

Key scope: `sms.read` · Sandbox: No

Your softphones (mobile, desktop, WebRTC).

Each account has a username and (optionally) an extension number. The password is never returned.

**Example response**

```json
[
  {
    "id": "2",
    "label": "میز فروش",
    "extension": "101",
    "username": "u1234",
    "registered": true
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


<a id="voip-sip-create"></a>
<details>
<summary><code>POST</code> <b>Create SIP account</b> — <code>/voip/sip-accounts</code></summary>

<div>

`POST /voip/sip-accounts`

Key scope: `sms.send` · Sandbox: No

Creates a new softphone account and gives its password (only this once).

Save the password; later you can only get a new one with `credentials` or `rotate`. Limit: 10 per minute.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `label` | body | `string` | Yes | Label (≤80). |
| `extension` | body | `string` | No | Extension (2 to 8 digits). |

**Example request**

```json
{
  "label": "میز فروش",
  "extension": "101"
}
```

**Example response**

```json
{
  "id": "2",
  "username": "u1234",
  "password": "S3cr3t…",
  "domain": "sip.irnoti.com"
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


<a id="voip-sip-update"></a>
<details>
<summary><code>PATCH</code> <b>Change the account's extension</b> — <code>/voip/sip-accounts/{id}</code></summary>

<div>

`PATCH /voip/sip-accounts/{id}`

Key scope: `sms.send` · Sandbox: No

Changes or clears (`null`) the account's extension number.

Limit: 30 per minute.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Account ID. |
| `extension` | body | `string` | Yes | New extension or `null`. |

**Path parameters**

```json
{
  "id": "4"
}
```

**Example request**

```json
{
  "extension": "102"
}
```

**Example response**

```json
{
  "id": "4",
  "extension": "102"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The account was not found or does not belong to you. |
| 409 | `conflict` | The extension is already in use. |

</div>
</details>


<a id="voip-sip-config"></a>
<details>
<summary><code>GET</code> <b>Softphone connection settings</b> — <code>/voip/sip-accounts/{id}/config</code></summary>

<div>

`GET /voip/sip-accounts/{id}/config`

Key scope: `sms.read` · Sandbox: No

Server, port, protocol and WebRTC address to enter in the softphone.

Without the password; use `credentials` for the password.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Account ID. |

**Path parameters**

```json
{
  "id": "4"
}
```

**Example response**

```json
{
  "server": "sip.irnoti.com",
  "port": 5061,
  "transport": "tls",
  "wss": "wss://sip.irnoti.com/ws",
  "username": "u1234"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The account was not found or does not belong to you. |

</div>
</details>


<a id="voip-sip-credentials"></a>
<details>
<summary><code>POST</code> <b>Get login details</b> — <code>/voip/sip-accounts/{id}/credentials</code></summary>

<div>

`POST /voip/sip-accounts/{id}/credentials`

Key scope: `sms.send` · Sandbox: No

Shows the account's login credentials.

Every call is logged. Limit: 30 per minute.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Account ID. |

**Path parameters**

```json
{
  "id": "4"
}
```

**Example response**

```json
{
  "username": "u1234",
  "password": "S3cr3t…"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The account was not found or does not belong to you. |
| 429 | `rate_limited` | The number of requests exceeded the allowed limit; try again after the `Retry-After` time. |

</div>
</details>


<a id="voip-sip-sync"></a>
<details>
<summary><code>POST</code> <b>Sync with the PBX</b> — <code>/voip/sip-accounts/{id}/sync</code></summary>

<div>

`POST /voip/sip-accounts/{id}/sync`

Key scope: `sms.send` · Sandbox: No

Applies the account to the telephony server again.

Try this after changes if the softphone does not register. Limit: 20 per minute.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Account ID. |

**Path parameters**

```json
{
  "id": "4"
}
```

**Example response**

```json
{
  "synced": true
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The account was not found or does not belong to you. |
| 429 | `rate_limited` | The number of requests exceeded the allowed limit; try again after the `Retry-After` time. |

</div>
</details>


<a id="voip-sip-rotate"></a>
<details>
<summary><code>POST</code> <b>Rotate password</b> — <code>/voip/sip-accounts/{id}/rotate</code></summary>

<div>

`POST /voip/sip-accounts/{id}/rotate`

Key scope: `sms.send` · Sandbox: No

Generates a new password; the previous one becomes invalid.

Connected softphones must sign in again.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Account ID. |

**Path parameters**

```json
{
  "id": "4"
}
```

**Example response**

```json
{
  "username": "u1234",
  "password": "N3wS3cr3t…"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The account was not found or does not belong to you. |

</div>
</details>


<a id="voip-sip-delete"></a>
<details>
<summary><code>DELETE</code> <b>Delete SIP account</b> — <code>/voip/sip-accounts/{id}</code></summary>

<div>

`DELETE /voip/sip-accounts/{id}`

Key scope: `sms.send` · Sandbox: No

Deletes the account.

Response with no body (204).

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Account ID. |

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
| 404 | `not_found` | The account was not found or does not belong to you. |

</div>
</details>


<a id="voip-sip-settings"></a>
<details>
<summary><code>PUT</code> <b>Configure a SIP account</b> — <code>/voip/sip-accounts/{id}/settings</code></summary>

<div>

`PUT /voip/sip-accounts/{id}/settings`

Key scope: `sms.send` · Sandbox: No

Changes the IP phone registration settings, call handling (do not disturb, forwarding) and whether the account is enabled.

A VoIP project has four modes (`hosted`, `own_pbx_number`, `managed_pbx`, `shared`), which determine whether the number is bought from us and whether the server is ours or your own PBX. A project is always personal; a project key has no access to these routes, and VoIP must be enabled for your user group. Scope `sms.read` for reading and `sms.send` for changes. Only the fields you send are changed. Limit 30 requests per minute.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | SIP account ID. |
| `ipPhone` | body | `object` | No | `transport`, `allowedIps`, `codecs`, `maxContacts`, `registerExpiry`, `qualifySec`. |
| `handling` | body | `object` | No | Call handling: do not disturb, and forwarding on busy/no answer/unavailable. |
| `active` | body | `boolean` | No | Active/inactive. |

**Path parameters**

```json
{
  "id": "5"
}
```

**Example request**

```json
{
  "ipPhone": {
    "maxContacts": 2
  },
  "active": true
}
```

**Example response**

```json
{
  "id": "5",
  "active": true
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 400 | `validation_error` | The input is invalid (details in the response). |
| 404 | `not_found` | The project or item was not found or does not belong to you. |
| 429 | `rate_limited` | The number of requests exceeded the allowed limit; try again after the `Retry-After` time. |

</div>
</details>
