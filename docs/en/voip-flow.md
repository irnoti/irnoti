# VoIP: call flow design canvas

[← All categories](README.md) · [فارسی](../fa/voip-flow.md) · **English** · [العربية](../ar/voip-flow.md) · [Türkçe](../tr/voip-flow.md) · [Русский](../ru/voip-flow.md)

<div>

Click an item to open it.

</div>

<a id="voip-flow-list"></a>
<details>
<summary><code>GET</code> <b>Call flow canvases</b> — <code>/voip/flows</code></summary>

<div>

`GET /voip/flows`

Key scope: `sms.read` · Sandbox: No

The saved canvas of each number and its publication status.

Each number has at most one canvas; the draft and the published version are separate.

**Example response**

```json
[
  {
    "numberId": "9",
    "name": "مسیر فروش",
    "published": true,
    "updatedAt": "2026-10-28T08:00:00.000Z"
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


<a id="voip-flow-get"></a>
<details>
<summary><code>GET</code> <b>A number's canvas</b> — <code>/voip/flows/{numberId}</code></summary>

<div>

`GET /voip/flows/{numberId}`

Key scope: `sms.read` · Sandbox: No

The saved graph and status.

Includes the draft `graph`.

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

**Example response**

```json
{
  "numberId": "9",
  "name": "مسیر فروش",
  "graph": {
    "nodes": [],
    "edges": []
  },
  "published": true
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The canvas was not found or does not belong to you. |

</div>
</details>


<a id="voip-flow-save"></a>
<details>
<summary><code>PUT</code> <b>Save canvas draft</b> — <code>/voip/flows/{numberId}</code></summary>

<div>

`PUT /voip/flows/{numberId}`

Key scope: `sms.send` · Sandbox: No

Saves the graph (does not publish it).

Structural validation is performed and errors are returned with the node ID. Limit: 120 per minute.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `numberId` | path | `string` | Yes | Number ID. |
| `graph` | body | `object` | Yes | Canvas graph: `nodes` and `edges` (structure in the "Call flow canvas" guide). |
| `name` | body | `string` | No | Name (≤80). |
| `recordConsent` | body | `boolean` | No | Confirms the recording announcement (if there is a recording node). |

**Path parameters**

```json
{
  "numberId": "9"
}
```

**Example request**

```json
{
  "graph": {
    "nodes": [],
    "edges": []
  },
  "name": "مسیر فروش"
}
```

**Example response**

```json
{
  "numberId": "9",
  "saved": true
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


<a id="voip-flow-delete"></a>
<details>
<summary><code>DELETE</code> <b>Delete canvas</b> — <code>/voip/flows/{numberId}</code></summary>

<div>

`DELETE /voip/flows/{numberId}`

Key scope: `sms.send` · Sandbox: No

Deletes the canvas and the published version.

Response with no body (204).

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
| 404 | `not_found` | The canvas was not found or does not belong to you. |

</div>
</details>


<a id="voip-flow-publish"></a>
<details>
<summary><code>POST</code> <b>Publish canvas</b> — <code>/voip/flows/{numberId}/publish</code></summary>

<div>

`POST /voip/flows/{numberId}/publish`

Key scope: `sms.send` · Sandbox: No

Compiles the graph into the number's live route.

It is not published if there are validation errors. Limit: 20 per minute.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `numberId` | path | `string` | Yes | Number ID. |
| `recordConsent` | body | `boolean` | No | Confirms the recording announcement. |

**Path parameters**

```json
{
  "numberId": "9"
}
```

**Example request**

```json
{
  "recordConsent": true
}
```

**Example response**

```json
{
  "numberId": "9",
  "published": true
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 400 | `validation_error` | The input is invalid (details in the response). |
| 404 | `not_found` | The canvas was not found or does not belong to you. |
| 429 | `rate_limited` | The number of requests exceeded the allowed limit; try again after the `Retry-After` time. |

</div>
</details>


<a id="voip-flow-unpublish"></a>
<details>
<summary><code>POST</code> <b>Unpublish</b> — <code>/voip/flows/{numberId}/unpublish</code></summary>

<div>

`POST /voip/flows/{numberId}/unpublish`

Key scope: `sms.send` · Sandbox: No

Removes the live route; the draft remains.

Inbound calls are answered according to the number's previous settings.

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

**Example response**

```json
{
  "numberId": "9",
  "published": false
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The canvas was not found or does not belong to you. |

</div>
</details>


<a id="voip-flow-import"></a>
<details>
<summary><code>POST</code> <b>Import an existing route into the canvas</b> — <code>/voip/flows/{numberId}/import</code></summary>

<div>

`POST /voip/flows/{numberId}/import`

Key scope: `sms.send` · Sandbox: No

Converts the number's current route into a graph.

For starting visual editing from old settings. Limit: 20 per minute.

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

**Example response**

```json
{
  "numberId": "9",
  "graph": {
    "nodes": [],
    "edges": []
  }
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The number was not found or does not belong to you. |
| 429 | `rate_limited` | The number of requests exceeded the allowed limit; try again after the `Retry-After` time. |

</div>
</details>


<a id="voip-flow-simulate"></a>
<details>
<summary><code>POST</code> <b>Simulate a call on the canvas</b> — <code>/voip/flows/{numberId}/simulate</code></summary>

<div>

`POST /voip/flows/{numberId}/simulate`

Key scope: `sms.read` · Sandbox: No

Traces the path of a hypothetical call on the diagram.

Without creating a real call. `keys` are the keys pressed, `unanswered` the nodes that do not answer, and `at` the hypothetical time (for time conditions). Limit 120 per minute.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `numberId` | path | `string` | Yes | Number ID. |
| `graph` | body | `object` | No | Test diagram; without it, the saved draft is used. |
| `at` | body | `string (ISO 8601)` | No | Hypothetical time. |
| `keys` | body | `string[]` | No | Keys pressed, in order. |
| `unanswered` | body | `string[]` | No | IDs of unanswered nodes. |

**Path parameters**

```json
{
  "numberId": "9"
}
```

**Example request**

```json
{
  "keys": [
    "1"
  ],
  "at": "2026-11-01T09:00:00Z"
}
```

**Example response**

```json
{
  "steps": [
    {
      "node": "start"
    },
    {
      "node": "menu",
      "key": "1"
    },
    {
      "node": "ring-group"
    }
  ],
  "outcome": "answered"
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


<a id="voip-flow-check"></a>
<details>
<summary><code>POST</code> <b>Validate the diagram</b> — <code>/voip/flows/check</code></summary>

<div>

`POST /voip/flows/check`

Key scope: `sms.read` · Sandbox: No

Checks the diagram without saving it.

Errors and warnings with node IDs. Limit 120 per minute.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `graph` | body | `object` | Yes | Canvas graph: `nodes` and `edges` (structure in the "Call flow canvas" guide). |
| `numberId` | body | `string` | No | Number (used to check its resources). |

**Example request**

```json
{
  "graph": {
    "nodes": [],
    "edges": []
  }
}
```

**Example response**

```json
{
  "ok": true,
  "errors": [],
  "warnings": []
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 429 | `rate_limited` | The number of requests exceeded the allowed limit; try again after the `Retry-After` time. |

</div>
</details>


<a id="voip-flow-layout"></a>
<details>
<summary><code>POST</code> <b>Auto-layout the diagram</b> — <code>/voip/flows/layout</code></summary>

<div>

`POST /voip/flows/layout`

Key scope: `sms.read` · Sandbox: No

Arranges the node coordinates.

Only node positions change. Limit 60 per minute.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `graph` | body | `object` | Yes | Canvas graph: `nodes` and `edges` (structure in the "Call flow canvas" guide). |

**Example request**

```json
{
  "graph": {
    "nodes": [],
    "edges": []
  }
}
```

**Example response**

```json
{
  "graph": {
    "nodes": [],
    "edges": []
  }
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 429 | `rate_limited` | The number of requests exceeded the allowed limit; try again after the `Retry-After` time. |

</div>
</details>


<a id="voip-flow-ai"></a>
<details>
<summary><code>POST</code> <b>Smart canvas draft</b> — <code>/voip/flows/ai/draft</code></summary>

<div>

`POST /voip/flows/ai/draft`

Key scope: `sms.send` · Sandbox: No

Suggests a diagram from a Persian description.

For example, "during office hours connect to support, afterwards play a voice message". Charged from AI credit; there is an hourly limit.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `prompt` | body | `string` | Yes | Description of the call flow (5 to several thousand characters). |
| `graph` | body | `object` | No | The current diagram, to be revised. |

**Example request**

```json
{
  "prompt": "ساعت ۸ تا ۱۷ به پشتیبانی وصل شود، در غیر این صورت پیام صوتی"
}
```

**Example response**

```json
{
  "graph": {
    "nodes": [],
    "edges": []
  },
  "notes": []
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
