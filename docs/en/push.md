# Push SDK: app, web, forms and automation

[← All categories](README.md) · [فارسی](../fa/push.md) · **English** · [العربية](../ar/push.md) · [Türkçe](../tr/push.md) · [Русский](../ru/push.md)

<div>

Click an item to open it.

</div>

<a id="push-quickstart"></a>
<details>
<summary>📘 <b>Push SDK quickstart</b></summary>

<div>

The Push SDK lets your Android, iOS and web apps send notifications without a dedicated server.

## 1. Create an app
Provide the Firebase service account file:
```bash
curl -X POST https://api.irnoti.com/v1/sdk-apps -H "Authorization: Bearer $API_KEY" -H "Content-Type: application/json" \
  -d '{"name":"Shop app","serviceAccount":{...},"platforms":["android","ios","web"]}'
```
Put the `publicKey` from the response into the SDK. For direct iOS enable `PUT …/apns`, and for web enable `POST …/webpush`.

## 2. Send
```bash
curl -X POST https://api.irnoti.com/v1/sdk-apps/8/send -H "Authorization: Bearer $API_KEY" -H "Content-Type: application/json" \
  -d '{"message":{"title":"Special discount","body":"Until tomorrow"},"target":{"segment":{"platform":"android","activeWithinDays":30}}}'
```
Audience: everyone, topic, user ID, mobile number, phonebook group or segmentation (platform, language, version, tag, country/city, distance from a point, behaviour). Specify scheduling, each device's local time, quiet hours, A/B testing and SMS fallback in the same request.

## 3. Automation, forms, feeds
- **Automation:** sends a push on an app event (such as an abandoned cart) and is cancelled by another event (purchase).
- **Forms:** in-app sign-up or survey; submissions go to a phonebook group.
- **Feeds:** each item published in an RSS/Atom feed is automatically sent as a push.

## 4. Analytics
`analytics`, `insights` and per-message statistics include delivery, opens and clicks; CSV export is also available.

</div>
</details>


<a id="push-apps"></a>
<details>
<summary><code>GET</code> <b>List push apps</b> — <code>/sdk-apps</code></summary>

<div>

`GET /sdk-apps`

Key scope: `broker.read` · Sandbox: No

Push SDK apps of the account or project.

An app is a broker credential; for each app a public key (`publicKey`) is returned to place in the SDK.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `projectId` | query | `string` | No | Only the apps of one project. |

**Example response**

```json
[
  {
    "id": "8",
    "name": "اپ فروشگاه",
    "publicKey": "pk_live_…",
    "platforms": [
      "android",
      "ios",
      "web"
    ],
    "devices": 1840,
    "createdAt": "2026-09-01T08:00:00.000Z"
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


<a id="push-app-get"></a>
<details>
<summary><code>GET</code> <b>Push app details</b> — <code>/sdk-apps/{id}</code></summary>

<div>

`GET /sdk-apps/{id}`

Key scope: `broker.read` · Sandbox: No

Properties of one app.

Includes platforms and the status of the FCM, APNs and web push credentials.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | App ID. |

**Path parameters**

```json
{
  "id": "8"
}
```

**Example response**

```json
{
  "id": "8",
  "name": "اپ فروشگاه",
  "publicKey": "pk_live_…",
  "platforms": [
    "android",
    "ios",
    "web"
  ]
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The app was not found or does not belong to you. |

</div>
</details>


<a id="push-app-create"></a>
<details>
<summary><code>POST</code> <b>Create push app</b> — <code>/sdk-apps</code></summary>

<div>

`POST /sdk-apps`

Key scope: `broker.write` · Sandbox: No

Creates an app and returns the SDK public key.

Provide the Firebase service account file (`serviceAccount`) as a JSON object or text; it is stored encrypted and never returned. Account owner only. Limit: 20 apps per hour.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `name` | body | `string` | Yes | App name (1 to 80 characters). |
| `serviceAccount` | body | `object \| string` | Yes | Firebase service account file. |
| `projectId` | body | `string` | No | Organizational project. |
| `description` | body | `string` | No | Description (≤255). |
| `logo` | body | `string` | No | Logo URL (http/https). |
| `platforms` | body | `string[]` | No | A subset of `android`, `ios`, `web`. |

**Example request**

```json
{
  "name": "اپ فروشگاه",
  "serviceAccount": {
    "type": "service_account",
    "project_id": "my-app"
  },
  "platforms": [
    "android",
    "ios"
  ]
}
```

**Example response**

```json
{
  "id": "8",
  "name": "اپ فروشگاه",
  "publicKey": "pk_live_…"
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


<a id="push-app-update"></a>
<details>
<summary><code>PATCH</code> <b>Edit push app</b> — <code>/sdk-apps/{id}</code></summary>

<div>

`PATCH /sdk-apps/{id}`

Key scope: `broker.write` · Sandbox: No

Changes the name, description, logo or platforms.

Owner only; at least one field.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | App ID. |
| `name` | body | `string` | No | Name. |
| `description` | body | `string` | No | Description or `null`. |
| `logo` | body | `string` | No | Logo or `null`. |
| `platforms` | body | `string[]` | No | Platforms. |

**Path parameters**

```json
{
  "id": "8"
}
```

**Example request**

```json
{
  "name": "اپ فروشگاه نسخه ۲"
}
```

**Example response**

```json
{
  "id": "8",
  "name": "اپ فروشگاه نسخه ۲"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The app was not found or does not belong to you. |

</div>
</details>


<a id="push-app-credential"></a>
<details>
<summary><code>PUT</code> <b>Replace Firebase credential</b> — <code>/sdk-apps/{id}/credential</code></summary>

<div>

`PUT /sdk-apps/{id}/credential`

Key scope: `broker.write` · Sandbox: No

Replaces the Firebase service account.

Owner only; limit 10 times per hour.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | App ID. |
| `serviceAccount` | body | `object \| string` | Yes | Service account file. |

**Path parameters**

```json
{
  "id": "8"
}
```

**Example request**

```json
{
  "serviceAccount": {
    "type": "service_account",
    "project_id": "my-app"
  }
}
```

**Example response**

```json
{
  "id": "8",
  "credential": "updated"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 400 | `validation_error` | The input is invalid (details in the response). |
| 404 | `not_found` | The app was not found or does not belong to you. |
| 429 | `rate_limited` | The number of requests exceeded the allowed limit; try again after the `Retry-After` time. |

</div>
</details>


<a id="push-app-rotate"></a>
<details>
<summary><code>POST</code> <b>Rotate public key</b> — <code>/sdk-apps/{id}/rotate-key</code></summary>

<div>

`POST /sdk-apps/{id}/rotate-key`

Key scope: `broker.write` · Sandbox: No

Generates a new public key.

The previous key stops working immediately; the app's SDK must be released with the new key. Owner only; limit 10 times per hour.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | App ID. |

**Path parameters**

```json
{
  "id": "8"
}
```

**Example response**

```json
{
  "id": "8",
  "publicKey": "pk_live_new…"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The app was not found or does not belong to you. |
| 429 | `rate_limited` | The number of requests exceeded the allowed limit; try again after the `Retry-After` time. |

</div>
</details>


<a id="push-app-move"></a>
<details>
<summary><code>POST</code> <b>Transfer app to a project</b> — <code>/sdk-apps/{id}/move</code></summary>

<div>

`POST /sdk-apps/{id}/move`

Key scope: `broker.write` · Sandbox: No

Moves the app to an organizational project.

Owner only.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | App ID. |
| `projectId` | body | `string` | Yes | Destination project. |

**Path parameters**

```json
{
  "id": "8"
}
```

**Example request**

```json
{
  "projectId": "4"
}
```

**Example response**

```json
{
  "id": "8",
  "projectId": "4"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The app or project was not found or does not belong to you. |

</div>
</details>


<a id="push-app-delete"></a>
<details>
<summary><code>DELETE</code> <b>Delete push app</b> — <code>/sdk-apps/{id}</code></summary>

<div>

`DELETE /sdk-apps/{id}`

Key scope: `broker.write` · Sandbox: No

Deletes the app and its devices.

Response with no body (204); cannot be undone. Owner only.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | App ID. |

**Path parameters**

```json
{
  "id": "8"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The app was not found or does not belong to you. |

</div>
</details>


<a id="push-devices"></a>
<details>
<summary><code>GET</code> <b>App devices</b> — <code>/sdk-apps/{id}/devices</code></summary>

<div>

`GET /sdk-apps/{id}/devices`

Key scope: `broker.read` · Sandbox: No

Registered devices with filtering and pagination.

`status`: `active`, `inactive` or `unregistered`. `linked=true` returns only devices linked to a phonebook contact. `q` searches the external ID and the contact's mobile/name.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | App ID. |
| `page` | query | `integer` | No | Page (default 1). |
| `pageSize` | query | `integer` | No | Size (1 to 100, default 25). |
| `externalId` | query | `string` | No | User ID in your system. |
| `status` | query | `string` | No | Device status. |
| `linked` | query | `string` | No | `true` or `false`. |
| `q` | query | `string` | No | Search. |

**Path parameters**

```json
{
  "id": "8"
}
```

**Query parameters**

```json
{
  "status": "active",
  "pageSize": "2"
}
```

**Example response**

```json
{
  "items": [
    {
      "id": "dev_301",
      "platform": "android",
      "externalId": "user-77",
      "status": "active",
      "lastSeenAt": "2026-10-30T09:00:00.000Z"
    }
  ],
  "total": 1840
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The app was not found or does not belong to you. |

</div>
</details>


<a id="push-device"></a>
<details>
<summary><code>GET</code> <b>Device details</b> — <code>/sdk-apps/{id}/devices/{deviceId}</code></summary>

<div>

`GET /sdk-apps/{id}/devices/{deviceId}`

Key scope: `broker.read` · Sandbox: No

Properties, tags, linked contact and latest events of a device.

Approximate location (about 1 km) and app-reported events are included if available.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | App ID. |
| `deviceId` | path | `string` | Yes | Device ID (`dev_…` or a number). |

**Path parameters**

```json
{
  "id": "8",
  "deviceId": "dev_301"
}
```

**Example response**

```json
{
  "id": "dev_301",
  "platform": "android",
  "externalId": "user-77",
  "tags": {
    "plan": "pro"
  },
  "contact": null
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The device was not found or does not belong to you. |

</div>
</details>


<a id="push-device-delete"></a>
<details>
<summary><code>DELETE</code> <b>Delete device</b> — <code>/sdk-apps/{id}/devices/{deviceId}</code></summary>

<div>

`DELETE /sdk-apps/{id}/devices/{deviceId}`

Key scope: `broker.write` · Sandbox: No

Removes the device from the app.

Response with no body (204). Owner only.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | App ID. |
| `deviceId` | path | `string` | Yes | Device ID (`dev_…` or a number). |

**Path parameters**

```json
{
  "id": "8",
  "deviceId": "dev_301"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The device was not found or does not belong to you. |

</div>
</details>


<a id="push-contact-lookup"></a>
<details>
<summary><code>GET</code> <b>Search contacts to link</b> — <code>/sdk-apps/{id}/contacts</code></summary>

<div>

`GET /sdk-apps/{id}/contacts`

Key scope: `broker.write` · Sandbox: No

Finds contacts in the owner's phonebook by mobile/email/name.

For linking a device to an existing contact. Limit: 120 per minute.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | App ID. |
| `q` | query | `string` | No | Search term (≤100). |

**Path parameters**

```json
{
  "id": "8"
}
```

**Query parameters**

```json
{
  "q": "0912"
}
```

**Example response**

```json
[
  {
    "id": "801",
    "mobile": "09121234567",
    "name": "علی"
  }
]
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The app was not found or does not belong to you. |
| 429 | `rate_limited` | The number of requests exceeded the allowed limit; try again after the `Retry-After` time. |

</div>
</details>


<a id="push-device-link"></a>
<details>
<summary><code>PUT</code> <b>Link device to a contact</b> — <code>/sdk-apps/{id}/devices/{deviceId}/contact</code></summary>

<div>

`PUT /sdk-apps/{id}/devices/{deviceId}/contact`

Key scope: `broker.write` · Sandbox: No

Links the device to an existing or new contact.

This also makes the same person reachable by SMS and bot. Provide either `contactId` or `contact` (mobile, first name, last name, company, email, city, note, Solar Hijri birth date).

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | App ID. |
| `deviceId` | path | `string` | Yes | Device ID (`dev_…` or a number). |
| `contactId` | body | `string` | No | Existing contact ID. |
| `contact` | body | `object` | No | Details of the new/updated contact. |

**Path parameters**

```json
{
  "id": "8",
  "deviceId": "dev_301"
}
```

**Example request**

```json
{
  "contact": {
    "mobile": "09121234567",
    "name": "علی"
  }
}
```

**Example response**

```json
{
  "deviceId": "dev_301",
  "contactId": "801"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 400 | `validation_error` | The input is invalid (details in the response). |
| 404 | `not_found` | The device was not found or does not belong to you. |
| 429 | `rate_limited` | The number of requests exceeded the allowed limit; try again after the `Retry-After` time. |

</div>
</details>


<a id="push-device-unlink"></a>
<details>
<summary><code>DELETE</code> <b>Unlink device from contact</b> — <code>/sdk-apps/{id}/devices/{deviceId}/contact</code></summary>

<div>

`DELETE /sdk-apps/{id}/devices/{deviceId}/contact`

Key scope: `broker.write` · Sandbox: No

Removes the link between the device and the contact.

Response with no body (204). The contact is not deleted.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | App ID. |
| `deviceId` | path | `string` | Yes | Device ID (`dev_…` or a number). |

**Path parameters**

```json
{
  "id": "8",
  "deviceId": "dev_301"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The device was not found or does not belong to you. |

</div>
</details>


<a id="push-send"></a>
<details>
<summary><code>POST</code> <b>Send push</b> — <code>/sdk-apps/{id}/send</code></summary>

<div>

`POST /sdk-apps/{id}/send`

Key scope: `broker.write` · Sandbox: No

Sends a push to all devices, a topic, IDs, mobile numbers, a phonebook group or a segment.

Specify the audience with exactly one of the `target` modes:
- `all: true` all devices
- `topic`
- `externalIds` or `deviceIds` (up to 1000)
- `phones` (mobile numbers the user has provided in the app)
- `groupId` phonebook group
- `segment` a combination of conditions: `platform`, `locale`, `appVersion`, `tags`, `activeWithinDays`, `identified`, `country`, `city`, `near {lat, lon, radiusKm}`, `performed` (reported event)

**Features:** scheduling (`sendAt`, at most 30 days), each device's local time (`sendLocal.time`), quiet hours (`quietHours`), A/B testing (`variants` with percentage shares) and fallback SMS for failed devices (`smsFallback.text`).

**Message:** `title`, `body`, `image`, `url`/`deepLink`, `data` and so on, per the SDK message structure. Limit: 60 requests per minute.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | App ID. |
| `message` | body | `object` | Yes | Push content (title, text, image, link, data). |
| `target` | body | `object` | Yes | Audience (see above). |
| `sendAt` | body | `string (ISO 8601)` | No | Send later (at most 30 days). |
| `sendLocal` | body | `object` | No | `{ time: "HH:MM" }` send at each device's local time; cannot be combined with `sendAt`. |
| `quietHours` | body | `object` | No | `{ from, to }` (HH:MM) quiet period; may cross midnight. |
| `variants` | body | `object[]` | No | Up to 3 variants: `{ message, percent }`; percentages sum to ≤99. |
| `smsFallback` | body | `object` | No | `{ text }` fallback SMS (personal app only). |

**Path parameters**

```json
{
  "id": "8"
}
```

**Example request**

```json
{
  "message": {
    "title": "تخفیف ویژه",
    "body": "تا فردا ۳۰٪ تخفیف",
    "url": "https://shop.example.com/offer"
  },
  "target": {
    "segment": {
      "platform": "android",
      "activeWithinDays": 30
    }
  }
}
```

**Example response**

```json
{
  "messageId": "msg_901",
  "messageIds": [
    "msg_901"
  ],
  "status": "queued",
  "targeted": 1320
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 400 | `validation_error` | The input is invalid (details in the response). |
| 404 | `not_found` | The app was not found or does not belong to you. |
| 429 | `rate_limited` | The number of requests exceeded the allowed limit; try again after the `Retry-After` time. |

</div>
</details>


<a id="push-message-cancel"></a>
<details>
<summary><code>POST</code> <b>Cancel a scheduled push</b> — <code>/sdk-apps/{id}/messages/{messageId}/cancel</code></summary>

<div>

`POST /sdk-apps/{id}/messages/{messageId}/cancel`

Key scope: `broker.write` · Sandbox: No

Cancels a push that has not been sent yet.

Pushes that are being sent or are finished cannot be cancelled.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | App ID. |
| `messageId` | path | `string` | Yes | Message ID. |

**Path parameters**

```json
{
  "id": "8",
  "messageId": "msg_901"
}
```

**Example response**

```json
{
  "messageId": "msg_901",
  "status": "cancelled"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The message was not found or does not belong to you. |
| 409 | `conflict` | The message can no longer be cancelled. |

</div>
</details>


<a id="push-messages"></a>
<details>
<summary><code>GET</code> <b>Sent pushes</b> — <code>/sdk-apps/{id}/messages</code></summary>

<div>

`GET /sdk-apps/{id}/messages`

Key scope: `broker.read` · Sandbox: No

Push history with status and counters.

Paginated with `page`/`pageSize`.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | App ID. |
| `page` | query | `integer` | No | Page. |
| `pageSize` | query | `integer` | No | Size (1 to 100). |

**Path parameters**

```json
{
  "id": "8"
}
```

**Example response**

```json
{
  "items": [
    {
      "id": "msg_901",
      "status": "sent",
      "targeted": 1320,
      "delivered": 1280,
      "opened": 210,
      "createdAt": "2026-10-30T10:00:00.000Z"
    }
  ],
  "total": 1
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The app was not found or does not belong to you. |

</div>
</details>


<a id="push-message-stats"></a>
<details>
<summary><code>GET</code> <b>Statistics of a push</b> — <code>/sdk-apps/{id}/messages/{messageId}/stats</code></summary>

<div>

`GET /sdk-apps/{id}/messages/{messageId}/stats`

Key scope: `broker.read` · Sandbox: No

Delivery, opens and clicks, with a breakdown for each A/B variant.

Aggregated numbers; for an A/B test, separately per variant.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | App ID. |
| `messageId` | path | `string` | Yes | Message ID. |

**Path parameters**

```json
{
  "id": "8",
  "messageId": "msg_901"
}
```

**Example response**

```json
{
  "sent": 1320,
  "delivered": 1280,
  "opened": 210,
  "clicked": 95,
  "variants": []
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The message was not found or does not belong to you. |

</div>
</details>


<a id="push-messages-csv"></a>
<details>
<summary><code>GET</code> <b>CSV export of pushes</b> — <code>/sdk-apps/{id}/messages/export.csv</code></summary>

<div>

`GET /sdk-apps/{id}/messages/export.csv`

Key scope: `broker.read` · Sandbox: No

Gives all of the app's pushes as a CSV file.

The response is `text/csv` as an attachment named `push-messages.csv`. Limit: 10 requests per minute.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | App ID. |

**Path parameters**

```json
{
  "id": "8"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The app was not found or does not belong to you. |
| 429 | `rate_limited` | The number of requests exceeded the allowed limit; try again after the `Retry-After` time. |

</div>
</details>


<a id="push-analytics"></a>
<details>
<summary><code>GET</code> <b>App analytics</b> — <code>/sdk-apps/{id}/analytics</code></summary>

<div>

`GET /sdk-apps/{id}/analytics`

Key scope: `broker.read` · Sandbox: No

Number of active devices, sends, deliveries and opens over a range of recent days.

`days` from 1 to 366 (default 30).

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | App ID. |
| `days` | query | `integer` | No | Number of days. |

**Path parameters**

```json
{
  "id": "8"
}
```

**Query parameters**

```json
{
  "days": "30"
}
```

**Example response**

```json
{
  "devices": 1840,
  "activeDevices": 1250,
  "sent": 15000,
  "delivered": 14600,
  "opened": 2100
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The app was not found or does not belong to you. |

</div>
</details>


<a id="push-insights"></a>
<details>
<summary><code>GET</code> <b>User behaviour insights</b> — <code>/sdk-apps/{id}/insights</code></summary>

<div>

`GET /sdk-apps/{id}/insights`

Key scope: `broker.read` · Sandbox: No

Platform, country and version mix and the app's most frequent events.

`days` from 1 to 366.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | App ID. |
| `days` | query | `integer` | No | Number of days. |

**Path parameters**

```json
{
  "id": "8"
}
```

**Query parameters**

```json
{
  "days": "30"
}
```

**Example response**

```json
{
  "platforms": [
    {
      "key": "android",
      "count": 1100
    }
  ],
  "countries": [
    {
      "key": "IR",
      "count": 1700
    }
  ],
  "topEvents": []
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The app was not found or does not belong to you. |

</div>
</details>


<a id="push-transports"></a>
<details>
<summary><code>GET</code> <b>Sending channel status</b> — <code>/sdk-apps/{id}/transports</code></summary>

<div>

`GET /sdk-apps/{id}/transports`

Key scope: `broker.read` · Sandbox: No

Which channels (FCM, direct APNs, web push) are configured.

Secrets are never returned; only the public part (key ID, VAPID public key).

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | App ID. |

**Path parameters**

```json
{
  "id": "8"
}
```

**Example response**

```json
{
  "fcm": {
    "configured": true
  },
  "apns": {
    "configured": false
  },
  "webpush": {
    "configured": true,
    "publicKey": "BN…"
  }
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The app was not found or does not belong to you. |

</div>
</details>


<a id="push-apns-set"></a>
<details>
<summary><code>PUT</code> <b>Configure direct APNs</b> — <code>/sdk-apps/{id}/apns</code></summary>

<div>

`PUT /sdk-apps/{id}/apns`

Key scope: `broker.write` · Sandbox: No

Registers Apple's APNs key for direct sending to iOS.

The `.p8` file is stored encrypted. Owner only; limit 10 times per hour.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | App ID. |
| `keyId` | body | `string` | Yes | Key ID (10 uppercase characters/digits). |
| `teamId` | body | `string` | Yes | Team ID (10 characters). |
| `bundleId` | body | `string` | Yes | Bundle ID. |
| `key` | body | `string` | Yes | Contents of the `.p8` file. |
| `sandbox` | body | `boolean` | No | Apple sandbox environment. |

**Path parameters**

```json
{
  "id": "8"
}
```

**Example request**

```json
{
  "keyId": "ABCDE12345",
  "teamId": "TEAM123456",
  "bundleId": "com.example.shop",
  "key": "-----BEGIN PRIVATE KEY-----…"
}
```

**Example response**

```json
{
  "configured": true,
  "keyId": "ABCDE12345"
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


<a id="push-apns-delete"></a>
<details>
<summary><code>DELETE</code> <b>Delete APNs</b> — <code>/sdk-apps/{id}/apns</code></summary>

<div>

`DELETE /sdk-apps/{id}/apns`

Key scope: `broker.write` · Sandbox: No

Clears the APNs settings.

Response with no body (204). Owner only.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | App ID. |

**Path parameters**

```json
{
  "id": "8"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The app was not found or does not belong to you. |

</div>
</details>


<a id="push-webpush-set"></a>
<details>
<summary><code>POST</code> <b>Enable web push</b> — <code>/sdk-apps/{id}/webpush</code></summary>

<div>

`POST /sdk-apps/{id}/webpush`

Key scope: `broker.write` · Sandbox: No

Generates (or rotates) the VAPID key and returns the public key.

`subject` must be `mailto:` or `https://`. With `rotate: true` a new key replaces the old one and subscribers must subscribe again. Owner only; limit 10 times per hour.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | App ID. |
| `subject` | body | `string` | Yes | Such as `mailto:admin@example.com`. |
| `rotate` | body | `boolean` | No | Generate a new key. |

**Path parameters**

```json
{
  "id": "8"
}
```

**Example request**

```json
{
  "subject": "mailto:admin@example.com"
}
```

**Example response**

```json
{
  "configured": true,
  "publicKey": "BN…"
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


<a id="push-webpush-delete"></a>
<details>
<summary><code>DELETE</code> <b>Delete web push</b> — <code>/sdk-apps/{id}/webpush</code></summary>

<div>

`DELETE /sdk-apps/{id}/webpush`

Key scope: `broker.write` · Sandbox: No

Deletes the VAPID keys.

Response with no body (204). Owner only.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | App ID. |

**Path parameters**

```json
{
  "id": "8"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The app was not found or does not belong to you. |

</div>
</details>


<a id="push-auto-list"></a>
<details>
<summary><code>GET</code> <b>Push automations</b> — <code>/sdk-apps/{id}/automations</code></summary>

<div>

`GET /sdk-apps/{id}/automations`

Key scope: `broker.read` · Sandbox: No

The app's event-driven pushes.

Each automation sends a push after a delay when it sees an event (for example "abandoned cart").

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | App ID. |

**Path parameters**

```json
{
  "id": "8"
}
```

**Example response**

```json
[
  {
    "id": "3",
    "name": "سبد رهاشده",
    "triggerEvent": "cart_abandoned",
    "delaySeconds": 3600,
    "status": "active"
  }
]
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The app was not found or does not belong to you. |

</div>
</details>


<a id="push-auto-create"></a>
<details>
<summary><code>POST</code> <b>Create push automation</b> — <code>/sdk-apps/{id}/automations</code></summary>

<div>

`POST /sdk-apps/{id}/automations`

Key scope: `broker.write` · Sandbox: No

Defines an event-driven push.

Runs go through the same process as regular sends (plan check, receipt, analytics).

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | App ID. |
| `name` | body | `string` | Yes | Name (≤80). |
| `triggerEvent` | body | `string` | Yes | The event reported by the app that starts a run. |
| `cancelOnEvent` | body | `string` | No | The event that cancels a pending run (for example a purchase). |
| `delaySeconds` | body | `integer` | No | Delay before sending. |
| `capHours` | body | `integer` | No | Minimum interval between two sends to one device (hours, maximum 2160). |
| `message` | body | `object` | Yes | Push content. |

**Path parameters**

```json
{
  "id": "8"
}
```

**Example request**

```json
{
  "name": "سبد رهاشده",
  "triggerEvent": "cart_abandoned",
  "cancelOnEvent": "purchase",
  "delaySeconds": 3600,
  "capHours": 24,
  "message": {
    "title": "سبدتان منتظر است",
    "body": "خرید را کامل کنید"
  }
}
```

**Example response**

```json
{
  "id": "3",
  "status": "active"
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


<a id="push-auto-update"></a>
<details>
<summary><code>PATCH</code> <b>Edit automation</b> — <code>/sdk-apps/{id}/automations/{aid}</code></summary>

<div>

`PATCH /sdk-apps/{id}/automations/{aid}`

Key scope: `broker.write` · Sandbox: No

Changes the automation's fields or status (`active`/`paused`).

At least one field.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | App ID. |
| `aid` | path | `string` | Yes | Automation ID. |
| `status` | body | `string` | No | `active` or `paused`. |
| `delaySeconds` | body | `integer` | No | Delay. |
| `message` | body | `object` | No | New content. |

**Path parameters**

```json
{
  "id": "8",
  "aid": "3"
}
```

**Example request**

```json
{
  "status": "paused"
}
```

**Example response**

```json
{
  "id": "3",
  "status": "paused"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The automation was not found or does not belong to you. |

</div>
</details>


<a id="push-auto-delete"></a>
<details>
<summary><code>DELETE</code> <b>Delete automation</b> — <code>/sdk-apps/{id}/automations/{aid}</code></summary>

<div>

`DELETE /sdk-apps/{id}/automations/{aid}`

Key scope: `broker.write` · Sandbox: No

Deletes the automation.

Response with no body (204).

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | App ID. |
| `aid` | path | `string` | Yes | Automation ID. |

**Path parameters**

```json
{
  "id": "8",
  "aid": "3"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The automation was not found or does not belong to you. |

</div>
</details>


<a id="push-auto-runs"></a>
<details>
<summary><code>GET</code> <b>Automation runs</b> — <code>/sdk-apps/{id}/automations/{aid}/runs</code></summary>

<div>

`GET /sdk-apps/{id}/automations/{aid}/runs`

Key scope: `broker.read` · Sandbox: No

Recent runs (pending, sent, cancelled).

For troubleshooting.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | App ID. |
| `aid` | path | `string` | Yes | Automation ID. |

**Path parameters**

```json
{
  "id": "8",
  "aid": "3"
}
```

**Example response**

```json
[
  {
    "id": "77",
    "deviceId": "dev_301",
    "status": "sent",
    "dueAt": "2026-10-30T11:00:00.000Z"
  }
]
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The automation was not found or does not belong to you. |

</div>
</details>


<a id="push-forms"></a>
<details>
<summary><code>GET</code> <b>App forms</b> — <code>/sdk-apps/{id}/forms</code></summary>

<div>

`GET /sdk-apps/{id}/forms`

Key scope: `broker.read` · Sandbox: No

Sign-up/survey forms displayed in the app or on the web.

Submitting a form puts the contact into a phonebook group.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | App ID. |

**Path parameters**

```json
{
  "id": "8"
}
```

**Example response**

```json
[
  {
    "id": "4",
    "name": "ثبت‌نام خبرنامه",
    "title": "عضو شوید",
    "status": "active"
  }
]
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The app was not found or does not belong to you. |

</div>
</details>


<a id="push-form-create"></a>
<details>
<summary><code>POST</code> <b>Create form</b> — <code>/sdk-apps/{id}/forms</code></summary>

<div>

`POST /sdk-apps/{id}/forms`

Key scope: `broker.write` · Sandbox: No

Creates a form with custom fields.

`fields` is a list of fields (type, label, whether required). `consentText` adds a mandatory consent checkbox. If SMS verification of the mobile number is required, provide `verifyLineId`, the line that sends the codes and pays for them.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | App ID. |
| `name` | body | `string` | Yes | Internal name (≤80). |
| `title` | body | `string` | Yes | Display title (≤120). |
| `description` | body | `string` | No | Description (≤500). |
| `fields` | body | `object[]` | No | Form fields. |
| `groupName` | body | `string` | No | Phonebook group for submissions. |
| `consentText` | body | `string` | No | Consent text (≤300). |
| `submitText` | body | `string` | No | Button text. |
| `successMessage` | body | `string` | No | Success message. |
| `verifyLineId` | body | `string` | No | Line for sending the mobile verification code. |

**Path parameters**

```json
{
  "id": "8"
}
```

**Example request**

```json
{
  "name": "ثبت‌نام خبرنامه",
  "title": "عضو خبرنامه شوید",
  "fields": [
    {
      "key": "mobile",
      "type": "mobile",
      "label": "موبایل",
      "required": true
    }
  ],
  "consentText": "با دریافت پیام موافقم"
}
```

**Example response**

```json
{
  "id": "4",
  "name": "ثبت‌نام خبرنامه",
  "status": "active"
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


<a id="push-form-update"></a>
<details>
<summary><code>PATCH</code> <b>Edit form</b> — <code>/sdk-apps/{id}/forms/{fid}</code></summary>

<div>

`PATCH /sdk-apps/{id}/forms/{fid}`

Key scope: `broker.write` · Sandbox: No

Changes the form's fields.

Every creation field can be edited.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | App ID. |
| `fid` | path | `string` | Yes | Form ID. |
| `title` | body | `string` | No | Title. |
| `fields` | body | `object[]` | No | Fields. |
| `status` | body | `string` | No | Status. |

**Path parameters**

```json
{
  "id": "8",
  "fid": "4"
}
```

**Example request**

```json
{
  "title": "عضو شوید"
}
```

**Example response**

```json
{
  "id": "4",
  "title": "عضو شوید"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The form was not found or does not belong to you. |

</div>
</details>


<a id="push-form-delete"></a>
<details>
<summary><code>DELETE</code> <b>Delete form</b> — <code>/sdk-apps/{id}/forms/{fid}</code></summary>

<div>

`DELETE /sdk-apps/{id}/forms/{fid}`

Key scope: `broker.write` · Sandbox: No

Deletes the form.

Response with no body (204). Registered contacts remain.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | App ID. |
| `fid` | path | `string` | Yes | Form ID. |

**Path parameters**

```json
{
  "id": "8",
  "fid": "4"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The form was not found or does not belong to you. |

</div>
</details>


<a id="push-form-stats"></a>
<details>
<summary><code>GET</code> <b>Form statistics</b> — <code>/sdk-apps/{id}/forms/{fid}/stats</code></summary>

<div>

`GET /sdk-apps/{id}/forms/{fid}/stats`

Key scope: `broker.read` · Sandbox: No

Views, submissions and conversion rate of the form.

`days` from 1 to 366.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | App ID. |
| `fid` | path | `string` | Yes | Form ID. |
| `days` | query | `integer` | No | Number of days. |

**Path parameters**

```json
{
  "id": "8",
  "fid": "4"
}
```

**Query parameters**

```json
{
  "days": "30"
}
```

**Example response**

```json
{
  "views": 900,
  "submissions": 140,
  "conversion": 15.6
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The form was not found or does not belong to you. |

</div>
</details>


<a id="push-feeds"></a>
<details>
<summary><code>GET</code> <b>Automatic feeds</b> — <code>/sdk-apps/{id}/feeds</code></summary>

<div>

`GET /sdk-apps/{id}/feeds`

Key scope: `broker.read` · Sandbox: No

RSS/Atom feeds that send a push when new content is published.

Check interval 15 to 1440 minutes.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | App ID. |

**Path parameters**

```json
{
  "id": "8"
}
```

**Example response**

```json
[
  {
    "id": "2",
    "name": "وبلاگ",
    "url": "https://blog.example.com/feed",
    "intervalMinutes": 60,
    "status": "active"
  }
]
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The app was not found or does not belong to you. |

</div>
</details>


<a id="push-feed-create"></a>
<details>
<summary><code>POST</code> <b>Create feed</b> — <code>/sdk-apps/{id}/feeds</code></summary>

<div>

`POST /sdk-apps/{id}/feeds`

Key scope: `broker.write` · Sandbox: No

Connects a feed to the app.

On each check, at most `maxPerRun` (1 to 5) new items are pushed. Limit: 20 feeds per hour.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | App ID. |
| `name` | body | `string` | Yes | Name. |
| `url` | body | `string` | Yes | Feed URL (8 to 500 characters). |
| `intervalMinutes` | body | `integer` | No | Check interval (15 to 1440, default 60). |
| `maxPerRun` | body | `integer` | No | Maximum items per check (1 to 5, default 3). |
| `target` | body | `object` | No | Push audience; default `{ all: true }`. |

**Path parameters**

```json
{
  "id": "8"
}
```

**Example request**

```json
{
  "name": "وبلاگ",
  "url": "https://blog.example.com/feed",
  "intervalMinutes": 60
}
```

**Example response**

```json
{
  "id": "2",
  "status": "active"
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


<a id="push-feed-update"></a>
<details>
<summary><code>PATCH</code> <b>Edit feed</b> — <code>/sdk-apps/{id}/feeds/{fid}</code></summary>

<div>

`PATCH /sdk-apps/{id}/feeds/{fid}`

Key scope: `broker.write` · Sandbox: No

Changes the feed's settings or status.

Limit: 30 times per hour.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | App ID. |
| `fid` | path | `string` | Yes | Feed ID. |
| `intervalMinutes` | body | `integer` | No | Check interval. |
| `status` | body | `string` | No | `active` or `paused`. |

**Path parameters**

```json
{
  "id": "8",
  "fid": "2"
}
```

**Example request**

```json
{
  "status": "paused"
}
```

**Example response**

```json
{
  "id": "2",
  "status": "paused"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The feed was not found or does not belong to you. |
| 429 | `rate_limited` | The number of requests exceeded the allowed limit; try again after the `Retry-After` time. |

</div>
</details>


<a id="push-feed-delete"></a>
<details>
<summary><code>DELETE</code> <b>Delete feed</b> — <code>/sdk-apps/{id}/feeds/{fid}</code></summary>

<div>

`DELETE /sdk-apps/{id}/feeds/{fid}`

Key scope: `broker.write` · Sandbox: No

Deletes the feed.

Response with no body (204).

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | App ID. |
| `fid` | path | `string` | Yes | Feed ID. |

**Path parameters**

```json
{
  "id": "8",
  "fid": "2"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The feed was not found or does not belong to you. |

</div>
</details>


<a id="push-feed-check"></a>
<details>
<summary><code>POST</code> <b>Check feed now</b> — <code>/sdk-apps/{id}/feeds/{fid}/check</code></summary>

<div>

`POST /sdk-apps/{id}/feeds/{fid}/check`

Key scope: `broker.write` · Sandbox: No

Reads the feed right now and pushes new items.

Limit: 10 times per minute.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | App ID. |
| `fid` | path | `string` | Yes | Feed ID. |

**Path parameters**

```json
{
  "id": "8",
  "fid": "2"
}
```

**Example response**

```json
{
  "found": 2,
  "sent": 2
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The feed was not found or does not belong to you. |
| 429 | `rate_limited` | The number of requests exceeded the allowed limit; try again after the `Retry-After` time. |

</div>
</details>
