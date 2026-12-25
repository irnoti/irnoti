# VoIP: projects (four modes), trunk and server

[← All categories](README.md) · [فارسی](../fa/voip-workspaces.md) · **English** · [العربية](../ar/voip-workspaces.md) · [Türkçe](../tr/voip-workspaces.md) · [Русский](../ru/voip-workspaces.md)

<div>

Click an item to open it.

</div>

<a id="voip-ws-list"></a>
<details>
<summary><code>GET</code> <b>List VoIP projects</b> — <code>/voip/workspaces</code></summary>

<div>

`GET /voip/workspaces`

Key scope: `sms.read` · Sandbox: No

Your VoIP projects.

A VoIP project has four modes (`hosted`, `own_pbx_number`, `managed_pbx`, `shared`), which determine whether the number is bought from us and whether the server is ours or your own PBX. A project is always personal; a project key has no access to these routes, and VoIP must be enabled for your user group. Scope `sms.read` for reading and `sms.send` for changes.

**Example response**

```json
[
  {
    "id": "3",
    "name": "دفتر مرکزی",
    "mode": "hosted"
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


<a id="voip-ws-create"></a>
<details>
<summary><code>POST</code> <b>Create a VoIP project</b> — <code>/voip/workspaces</code></summary>

<div>

`POST /voip/workspaces`

Key scope: `sms.send` · Sandbox: No

Creates a new project in one of the four modes.

A VoIP project has four modes (`hosted`, `own_pbx_number`, `managed_pbx`, `shared`), which determine whether the number is bought from us and whether the server is ours or your own PBX. A project is always personal; a project key has no access to these routes, and VoIP must be enabled for your user group. Scope `sms.read` for reading and `sms.send` for changes. Limit 10 requests per minute.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `name` | body | `string` | Yes | Project name (at most 80 characters). |
| `mode` | body | `string` | Yes | One of `hosted`, `own_pbx_number`, `managed_pbx`, `shared`. |

**Example request**

```json
{
  "name": "دفتر مرکزی",
  "mode": "hosted"
}
```

**Example response**

```json
{
  "id": "3",
  "name": "دفتر مرکزی",
  "mode": "hosted"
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


<a id="voip-ws-get"></a>
<details>
<summary><code>GET</code> <b>VoIP project details</b> — <code>/voip/workspaces/{id}</code></summary>

<div>

`GET /voip/workspaces/{id}`

Key scope: `sms.read` · Sandbox: No

The project's numbers, trunks, server and readiness status.

A VoIP project has four modes (`hosted`, `own_pbx_number`, `managed_pbx`, `shared`), which determine whether the number is bought from us and whether the server is ours or your own PBX. A project is always personal; a project key has no access to these routes, and VoIP must be enabled for your user group. Scope `sms.read` for reading and `sms.send` for changes.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | VoIP project ID. |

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
  "name": "دفتر مرکزی",
  "mode": "hosted",
  "numbers": [],
  "trunks": []
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The project or item was not found or does not belong to you. |

</div>
</details>


<a id="voip-ws-rename"></a>
<details>
<summary><code>PATCH</code> <b>Rename a VoIP project</b> — <code>/voip/workspaces/{id}</code></summary>

<div>

`PATCH /voip/workspaces/{id}`

Key scope: `sms.send` · Sandbox: No

Changes the project name.

A VoIP project has four modes (`hosted`, `own_pbx_number`, `managed_pbx`, `shared`), which determine whether the number is bought from us and whether the server is ours or your own PBX. A project is always personal; a project key has no access to these routes, and VoIP must be enabled for your user group. Scope `sms.read` for reading and `sms.send` for changes.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | VoIP project ID. |
| `name` | body | `string` | Yes | New name (at most 80 characters). |

**Path parameters**

```json
{
  "id": "3"
}
```

**Example request**

```json
{
  "name": "شعبه شرق"
}
```

**Example response**

```json
{
  "id": "3",
  "name": "شعبه شرق"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 400 | `validation_error` | The input is invalid (details in the response). |
| 404 | `not_found` | The project or item was not found or does not belong to you. |

</div>
</details>


<a id="voip-ws-delete"></a>
<details>
<summary><code>DELETE</code> <b>Delete a VoIP project</b> — <code>/voip/workspaces/{id}</code></summary>

<div>

`DELETE /voip/workspaces/{id}`

Key scope: `sms.send` · Sandbox: No

Deletes the project (204 response, no body).

A VoIP project has four modes (`hosted`, `own_pbx_number`, `managed_pbx`, `shared`), which determine whether the number is bought from us and whether the server is ours or your own PBX. A project is always personal; a project key has no access to these routes, and VoIP must be enabled for your user group. Scope `sms.read` for reading and `sms.send` for changes.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | VoIP project ID. |

**Path parameters**

```json
{
  "id": "3"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The project or item was not found or does not belong to you. |

</div>
</details>


<a id="voip-ws-agent-rotate"></a>
<details>
<summary><code>POST</code> <b>Rotate the PBX agent token</b> — <code>/voip/workspaces/{id}/agent/rotate</code></summary>

<div>

`POST /voip/workspaces/{id}/agent/rotate`

Key scope: `sms.send` · Sandbox: No

Replaces the token of the agent installed on your own PBX.

A VoIP project has four modes (`hosted`, `own_pbx_number`, `managed_pbx`, `shared`), which determine whether the number is bought from us and whether the server is ours or your own PBX. A project is always personal; a project key has no access to these routes, and VoIP must be enabled for your user group. Scope `sms.read` for reading and `sms.send` for changes. The previous token stops working immediately and the new token is shown only once. Limit 5 requests per minute.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | VoIP project ID. |

**Path parameters**

```json
{
  "id": "3"
}
```

**Example response**

```json
{
  "token": "irn_agent_…"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The project or item was not found or does not belong to you. |
| 429 | `rate_limited` | The number of requests exceeded the allowed limit; try again after the `Retry-After` time. |

</div>
</details>


<a id="voip-ws-server-get"></a>
<details>
<summary><code>GET</code> <b>Read the server configuration</b> — <code>/voip/workspaces/{id}/server</code></summary>

<div>

`GET /voip/workspaces/{id}/server`

Key scope: `sms.read` · Sandbox: No

The project's addresses, ports and PBX settings.

A VoIP project has four modes (`hosted`, `own_pbx_number`, `managed_pbx`, `shared`), which determine whether the number is bought from us and whether the server is ours or your own PBX. A project is always personal; a project key has no access to these routes, and VoIP must be enabled for your user group. Scope `sms.read` for reading and `sms.send` for changes.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | VoIP project ID. |

**Path parameters**

```json
{
  "id": "3"
}
```

**Example response**

```json
{
  "sipDomain": "pbx.example.com",
  "sipUdpPort": 5060
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The project or item was not found or does not belong to you. |

</div>
</details>


<a id="voip-ws-server-put"></a>
<details>
<summary><code>PUT</code> <b>Save the server configuration</b> — <code>/voip/workspaces/{id}/server</code></summary>

<div>

`PUT /voip/workspaces/{id}/server`

Key scope: `sms.send` · Sandbox: No

Saves the PBX domain, SIP address and ports, backup addresses and channel limit.

A VoIP project has four modes (`hosted`, `own_pbx_number`, `managed_pbx`, `shared`), which determine whether the number is bought from us and whether the server is ours or your own PBX. A project is always personal; a project key has no access to these routes, and VoIP must be enabled for your user group. Scope `sms.read` for reading and `sms.send` for changes. Limit 20 requests per minute.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | VoIP project ID. |
| `sipDomain` | body | `string` | No | SIP domain. |
| `sipHost` | body | `string` | No | Primary server address. |
| `sipBackupHosts` | body | `string[]` | No | Backup addresses. |
| `sipUdpPort` | body | `integer` | No | UDP port. |
| `sipTcpPort` | body | `integer` | No | TCP port. |
| `sipTlsPort` | body | `integer` | No | TLS port. |
| `sipWsUrl` | body | `string` | No | WebSocket address for the softphone. |
| `maxChannels` | body | `integer` | No | Concurrent call limit. |

**Path parameters**

```json
{
  "id": "3"
}
```

**Example request**

```json
{
  "sipDomain": "pbx.example.com",
  "sipUdpPort": 5060
}
```

**Example response**

```json
{
  "sipDomain": "pbx.example.com",
  "sipUdpPort": 5060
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


<a id="voip-ws-number-attach"></a>
<details>
<summary><code>POST</code> <b>Attach a purchased number</b> — <code>/voip/workspaces/{id}/numbers</code></summary>

<div>

`POST /voip/workspaces/{id}/numbers`

Key scope: `sms.send` · Sandbox: No

Attaches a purchased number to the project.

A VoIP project has four modes (`hosted`, `own_pbx_number`, `managed_pbx`, `shared`), which determine whether the number is bought from us and whether the server is ours or your own PBX. A project is always personal; a project key has no access to these routes, and VoIP must be enabled for your user group. Scope `sms.read` for reading and `sms.send` for changes.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | VoIP project ID. |
| `numberId` | body | `string` | Yes | Purchased number ID. |

**Path parameters**

```json
{
  "id": "3"
}
```

**Example request**

```json
{
  "numberId": "9"
}
```

**Example response**

```json
{
  "numberId": "9",
  "workspaceId": "3"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 400 | `validation_error` | The input is invalid (details in the response). |
| 404 | `not_found` | The project or item was not found or does not belong to you. |

</div>
</details>


<a id="voip-ws-number-detach"></a>
<details>
<summary><code>DELETE</code> <b>Detach a number from the project</b> — <code>/voip/workspaces/{id}/numbers/{numberId}</code></summary>

<div>

`DELETE /voip/workspaces/{id}/numbers/{numberId}`

Key scope: `sms.send` · Sandbox: No

Detaches the number from the project (204).

A VoIP project has four modes (`hosted`, `own_pbx_number`, `managed_pbx`, `shared`), which determine whether the number is bought from us and whether the server is ours or your own PBX. A project is always personal; a project key has no access to these routes, and VoIP must be enabled for your user group. Scope `sms.read` for reading and `sms.send` for changes.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | VoIP project ID. |
| `numberId` | path | `string` | Yes | Number ID. |

**Path parameters**

```json
{
  "id": "3",
  "numberId": "9"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The project or item was not found or does not belong to you. |

</div>
</details>


<a id="voip-ws-own-numbers"></a>
<details>
<summary><code>POST</code> <b>Register your own numbers</b> — <code>/voip/workspaces/{id}/own-numbers</code></summary>

<div>

`POST /voip/workspaces/{id}/own-numbers`

Key scope: `sms.send` · Sandbox: No

Registers the numbers of your own line (for modes where the number is not bought from us).

A VoIP project has four modes (`hosted`, `own_pbx_number`, `managed_pbx`, `shared`), which determine whether the number is bought from us and whether the server is ours or your own PBX. A project is always personal; a project key has no access to these routes, and VoIP must be enabled for your user group. Scope `sms.read` for reading and `sms.send` for changes. Up to 100 numbers (5 to 20 digits) per request. Limit 10 requests per minute.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | VoIP project ID. |
| `numbers` | body | `string[]` | Yes | List of numbers, digits only. |

**Path parameters**

```json
{
  "id": "3"
}
```

**Example request**

```json
{
  "numbers": [
    "02112345678"
  ]
}
```

**Example response**

```json
{
  "added": 1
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


<a id="voip-ws-trunk-create"></a>
<details>
<summary><code>POST</code> <b>Create a custom trunk</b> — <code>/voip/workspaces/{id}/trunks</code></summary>

<div>

`POST /voip/workspaces/{id}/trunks`

Key scope: `sms.send` · Sandbox: No

Creates a SIP trunk to your own PBX.

A VoIP project has four modes (`hosted`, `own_pbx_number`, `managed_pbx`, `shared`), which determine whether the number is bought from us and whether the server is ours or your own PBX. A project is always personal; a project key has no access to these routes, and VoIP must be enabled for your user group. Scope `sms.read` for reading and `sms.send` for changes. If `register` is true, a username and password are required. The username and password must be sent together. Limit 10 requests per minute.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | VoIP project ID. |
| `name` | body | `string` | Yes | Trunk name. |
| `host` | body | `string` | Yes | Address or IP. |
| `backupHosts` | body | `string[]` | No | Backup addresses. |
| `port` | body | `integer` | No | Default 5060. |
| `transport` | body | `string` | No | `udp`, `tcp` or `tls`. |
| `username` | body | `string` | No | Username. |
| `secret` | body | `string` | No | Password. |
| `register` | body | `boolean` | No | Register with the destination server. |
| `codecs` | body | `string[]` | No | From `alaw`, `ulaw`, `g722`, `g729`, `opus`. |
| `maxChannels` | body | `integer` | No | Channel limit. |
| `isDefault` | body | `boolean` | No | Default trunk. |

**Path parameters**

```json
{
  "id": "3"
}
```

**Example request**

```json
{
  "name": "سانترال مرکزی",
  "host": "203.0.113.9",
  "transport": "udp"
}
```

**Example response**

```json
{
  "id": "12",
  "name": "سانترال مرکزی"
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


<a id="voip-ws-trunk-platform"></a>
<details>
<summary><code>POST</code> <b>Create a trunk on our number</b> — <code>/voip/workspaces/{id}/trunks/platform</code></summary>

<div>

`POST /voip/workspaces/{id}/trunks/platform`

Key scope: `sms.send` · Sandbox: No

For a purchased number, creates a platform trunk so your PBX can connect to it.

A VoIP project has four modes (`hosted`, `own_pbx_number`, `managed_pbx`, `shared`), which determine whether the number is bought from us and whether the server is ours or your own PBX. A project is always personal; a project key has no access to these routes, and VoIP must be enabled for your user group. Scope `sms.read` for reading and `sms.send` for changes. Limit 10 requests per minute.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | VoIP project ID. |
| `numberId` | body | `string` | Yes | Number ID. |
| `name` | body | `string` | No | Trunk name. |
| `allowedIps` | body | `string[]` | No | Allowed IPs or CIDRs (up to 10). |
| `transport` | body | `string` | No | `udp`, `tcp` or `tls`. |

**Path parameters**

```json
{
  "id": "3"
}
```

**Example request**

```json
{
  "numberId": "9",
  "allowedIps": [
    "203.0.113.9"
  ]
}
```

**Example response**

```json
{
  "id": "13"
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


<a id="voip-ws-trunk-update"></a>
<details>
<summary><code>PUT</code> <b>Edit a trunk</b> — <code>/voip/workspaces/{id}/trunks/{trunkId}</code></summary>

<div>

`PUT /voip/workspaces/{id}/trunks/{trunkId}`

Key scope: `sms.send` · Sandbox: No

Fully replaces the custom trunk configuration (same fields as creation).

A VoIP project has four modes (`hosted`, `own_pbx_number`, `managed_pbx`, `shared`), which determine whether the number is bought from us and whether the server is ours or your own PBX. A project is always personal; a project key has no access to these routes, and VoIP must be enabled for your user group. Scope `sms.read` for reading and `sms.send` for changes. Limit 20 requests per minute.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | VoIP project ID. |
| `trunkId` | path | `string` | Yes | Trunk ID. |
| `name` | body | `string` | Yes | Trunk name. |
| `host` | body | `string` | Yes | Address or IP. |

**Path parameters**

```json
{
  "id": "3",
  "trunkId": "12"
}
```

**Example request**

```json
{
  "name": "سانترال مرکزی",
  "host": "203.0.113.10"
}
```

**Example response**

```json
{
  "id": "12"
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


<a id="voip-ws-trunk-login"></a>
<details>
<summary><code>POST</code> <b>Trunk login</b> — <code>/voip/workspaces/{id}/trunks/{trunkId}/login</code></summary>

<div>

`POST /voip/workspaces/{id}/trunks/{trunkId}/login`

Key scope: `sms.send` · Sandbox: No

Re-runs the trunk registration (Register) with the destination server.

A VoIP project has four modes (`hosted`, `own_pbx_number`, `managed_pbx`, `shared`), which determine whether the number is bought from us and whether the server is ours or your own PBX. A project is always personal; a project key has no access to these routes, and VoIP must be enabled for your user group. Scope `sms.read` for reading and `sms.send` for changes. Limit 20 requests per minute.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | VoIP project ID. |
| `trunkId` | path | `string` | Yes | Trunk ID. |

**Path parameters**

```json
{
  "id": "3",
  "trunkId": "12"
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
| 404 | `not_found` | The project or item was not found or does not belong to you. |
| 429 | `rate_limited` | The number of requests exceeded the allowed limit; try again after the `Retry-After` time. |

</div>
</details>


<a id="voip-ws-trunk-sync"></a>
<details>
<summary><code>POST</code> <b>Sync a trunk</b> — <code>/voip/workspaces/{id}/trunks/{trunkId}/sync</code></summary>

<div>

`POST /voip/workspaces/{id}/trunks/{trunkId}/sync`

Key scope: `sms.send` · Sandbox: No

Applies the trunk configuration to the PBX again.

A VoIP project has four modes (`hosted`, `own_pbx_number`, `managed_pbx`, `shared`), which determine whether the number is bought from us and whether the server is ours or your own PBX. A project is always personal; a project key has no access to these routes, and VoIP must be enabled for your user group. Scope `sms.read` for reading and `sms.send` for changes. Limit 20 requests per minute.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | VoIP project ID. |
| `trunkId` | path | `string` | Yes | Trunk ID. |

**Path parameters**

```json
{
  "id": "3",
  "trunkId": "12"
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
| 404 | `not_found` | The project or item was not found or does not belong to you. |
| 429 | `rate_limited` | The number of requests exceeded the allowed limit; try again after the `Retry-After` time. |

</div>
</details>


<a id="voip-ws-trunk-check"></a>
<details>
<summary><code>POST</code> <b>Check trunk status</b> — <code>/voip/workspaces/{id}/trunks/check</code></summary>

<div>

`POST /voip/workspaces/{id}/trunks/check`

Key scope: `sms.read` · Sandbox: No

Measures the connection status of the project's trunks.

A VoIP project has four modes (`hosted`, `own_pbx_number`, `managed_pbx`, `shared`), which determine whether the number is bought from us and whether the server is ours or your own PBX. A project is always personal; a project key has no access to these routes, and VoIP must be enabled for your user group. Scope `sms.read` for reading and `sms.send` for changes. Limit 30 requests per minute.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | VoIP project ID. |

**Path parameters**

```json
{
  "id": "3"
}
```

**Example response**

```json
{
  "trunks": [
    {
      "id": "12",
      "online": true
    }
  ]
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The project or item was not found or does not belong to you. |
| 429 | `rate_limited` | The number of requests exceeded the allowed limit; try again after the `Retry-After` time. |

</div>
</details>


<a id="voip-ws-trunk-delete"></a>
<details>
<summary><code>DELETE</code> <b>Delete a trunk</b> — <code>/voip/workspaces/{id}/trunks/{trunkId}</code></summary>

<div>

`DELETE /voip/workspaces/{id}/trunks/{trunkId}`

Key scope: `sms.send` · Sandbox: No

Deletes the trunk (204).

A VoIP project has four modes (`hosted`, `own_pbx_number`, `managed_pbx`, `shared`), which determine whether the number is bought from us and whether the server is ours or your own PBX. A project is always personal; a project key has no access to these routes, and VoIP must be enabled for your user group. Scope `sms.read` for reading and `sms.send` for changes.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | VoIP project ID. |
| `trunkId` | path | `string` | Yes | Trunk ID. |

**Path parameters**

```json
{
  "id": "3",
  "trunkId": "12"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The project or item was not found or does not belong to you. |

</div>
</details>
