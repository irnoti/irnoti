# Phonebook

[← All categories](README.md) · [فارسی](../fa/phonebook.md) · **English** · [العربية](../ar/phonebook.md) · [Türkçe](../tr/phonebook.md) · [Русский](../ru/phonebook.md)

<div>

Click an item to open it.

</div>

<a id="list-groups"></a>
<details>
<summary><code>GET</code> <b>Phonebook groups</b> — <code>/phonebook/groups</code></summary>

<div>

`GET /phonebook/groups`

Key scope: `phonebook.read` · Sandbox: No

List of groups with their contact counts.

Use the group ID in `groupIds` for bulk sends.

**Fields of each group:** `id` ID, `name` name, `contacts` number of contacts, `createdAt` creation time (ISO 8601, UTC).

**Example response**

```json
[
  {
    "id": "12",
    "name": "مشتریان",
    "contacts": 1840,
    "createdAt": "2026-09-20T08:00:00.000Z"
  }
]
```

</div>
</details>


<a id="create-group"></a>
<details>
<summary><code>POST</code> <b>Create group</b> — <code>/phonebook/groups</code></summary>

<div>

`POST /phonebook/groups`

Key scope: `phonebook.write` · Sandbox: No

Create a new group in the phonebook.

The group name must be unique.

**Response fields:** `id` ID of the new group and `name` the recorded name.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `name` | body | `string` | Yes | Group name (maximum 120 characters). |

**Example request**

```json
{
  "name": "مشتریان وفادار"
}
```

**Example response**

```json
{
  "id": "13",
  "name": "مشتریان وفادار"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 409 | `` | A group with this name already exists. |

</div>
</details>


<a id="add-contacts"></a>
<details>
<summary><code>POST</code> <b>Add contacts</b> — <code>/phonebook/groups/{id}/contacts</code></summary>

<div>

`POST /phonebook/groups/{id}/contacts`

Key scope: `phonebook.write` · Sandbox: No

Add several contacts to a group.

Invalid and duplicate numbers are rejected and counted in the response; the rest are saved. Maximum 10,000 contacts per request.

**Response fields:**
- `added` — number of new contacts saved.
- `duplicates` — number of duplicate numbers (within this request or already in the group) that were ignored.
- `invalid` — number of invalid numbers that were rejected.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Group ID. |
| `contacts` | body | `object[]` | Yes | An array of `{ mobile, name? }`. |

**Path parameters**

```json
{
  "id": "12"
}
```

**Example request**

```json
{
  "contacts": [
    {
      "mobile": "09121234567",
      "name": "علی"
    },
    {
      "mobile": "09351234567"
    }
  ]
}
```

**Example response**

```json
{
  "added": 2,
  "duplicates": 0,
  "invalid": 0
}
```

</div>
</details>


<a id="pb-group-get"></a>
<details>
<summary><code>GET</code> <b>Group details</b> — <code>/phonebook/groups/{id}</code></summary>

<div>

`GET /phonebook/groups/{id}`

Key scope: `phonebook.read` · Sandbox: No

Properties of a group and its member count.

Includes name, description, contact count and unsubscribed count.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Group ID. |

**Path parameters**

```json
{
  "id": "12"
}
```

**Example response**

```json
{
  "id": "12",
  "name": "مشتریان ویژه",
  "description": null,
  "contactCount": 340,
  "optedOut": 4
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The group was not found or does not belong to you. |

</div>
</details>


<a id="pb-group-update"></a>
<details>
<summary><code>PATCH</code> <b>Edit group</b> — <code>/phonebook/groups/{id}</code></summary>

<div>

`PATCH /phonebook/groups/{id}`

Key scope: `phonebook.write` · Sandbox: No

Changes the group's name or description.

Only the fields you send are changed.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Group ID. |
| `name` | body | `string` | No | New name (maximum 120 characters). |
| `description` | body | `string` | No | Description (maximum 300 characters). |

**Path parameters**

```json
{
  "id": "12"
}
```

**Example request**

```json
{
  "name": "مشتریان طلایی"
}
```

**Example response**

```json
{
  "id": "12",
  "name": "مشتریان طلایی"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The group was not found or does not belong to you. |

</div>
</details>


<a id="pb-group-delete"></a>
<details>
<summary><code>DELETE</code> <b>Delete group</b> — <code>/phonebook/groups/{id}</code></summary>

<div>

`DELETE /phonebook/groups/{id}`

Key scope: `phonebook.write` · Sandbox: No

Deletes the group.

Response with no body (204). The contacts themselves are not deleted and remain in "All contacts".

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Group ID. |

**Path parameters**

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
| 404 | `not_found` | The group was not found or does not belong to you. |

</div>
</details>


<a id="pb-group-contacts"></a>
<details>
<summary><code>GET</code> <b>Contacts of a group</b> — <code>/phonebook/groups/{id}/contacts</code></summary>

<div>

`GET /phonebook/groups/{id}/contacts`

Key scope: `phonebook.read` · Sandbox: No

List of group members with search and pagination.

Either numeric pagination (`page`/`pageSize`) or cursor pagination (`take`/`after`). `q` searches name, number and email.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Group ID. |
| `q` | query | `string` | No | Search term. |
| `page` | query | `integer` | No | Page number. |
| `pageSize` | query | `integer` | No | Page size. |
| `take` | query | `integer` | No | Count (cursor mode). |
| `after` | query | `string` | No | ID of the last row of the previous page. |

**Path parameters**

```json
{
  "id": "12"
}
```

**Query parameters**

```json
{
  "take": "2"
}
```

**Example response**

```json
[
  {
    "id": "801",
    "mobile": "09121234567",
    "name": "علی",
    "optedOut": false
  }
]
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The group was not found or does not belong to you. |

</div>
</details>


<a id="pb-group-import"></a>
<details>
<summary><code>POST</code> <b>Import contacts from a file</b> — <code>/phonebook/groups/{id}/import</code></summary>

<div>

`POST /phonebook/groups/{id}/import`

Key scope: `phonebook.write` · Sandbox: No

Adds a CSV/TXT file to a group.

A `multipart/form-data` request with a `file` field (maximum 5 MB). Each line: `number[,name]`. The response, as with adding contacts, includes `added`, `duplicates` and `invalid`.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Group ID. |
| `file` | body | `file` | Yes | CSV or TXT file. |

**Path parameters**

```json
{
  "id": "12"
}
```

**Example response**

```json
{
  "added": 120,
  "duplicates": 3,
  "invalid": 1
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


<a id="pb-group-members-add"></a>
<details>
<summary><code>POST</code> <b>Add an existing contact to a group</b> — <code>/phonebook/groups/{id}/members</code></summary>

<div>

`POST /phonebook/groups/{id}/members`

Key scope: `phonebook.write` · Sandbox: No

Also adds existing contacts to the group (membership in several groups is possible).

Up to 5000 IDs per request.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Group ID. |
| `contactIds` | body | `string[]` | Yes | Contact IDs. |

**Path parameters**

```json
{
  "id": "12"
}
```

**Example request**

```json
{
  "contactIds": [
    "801",
    "802"
  ]
}
```

**Example response**

```json
{
  "added": 2
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The group was not found or does not belong to you. |

</div>
</details>


<a id="pb-group-member-remove"></a>
<details>
<summary><code>DELETE</code> <b>Remove a contact from a group</b> — <code>/phonebook/groups/{id}/contacts/{contactId}</code></summary>

<div>

`DELETE /phonebook/groups/{id}/contacts/{contactId}`

Key scope: `phonebook.write` · Sandbox: No

Removes the contact from this group only.

Response with no body (204). The contact itself is not deleted.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Group ID. |
| `contactId` | path | `string` | Yes | Contact ID. |

**Path parameters**

```json
{
  "id": "12",
  "contactId": "801"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The group or contact was not found or does not belong to you. |

</div>
</details>


<a id="pb-group-members-remove"></a>
<details>
<summary><code>POST</code> <b>Remove several contacts from a group</b> — <code>/phonebook/groups/{id}/members/remove</code></summary>

<div>

`POST /phonebook/groups/{id}/members/remove`

Key scope: `phonebook.write` · Sandbox: No

Removes several contacts from the group at once.

Up to 500 IDs. The response gives the number removed.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Group ID. |
| `contactIds` | body | `string[]` | Yes | Contact IDs. |

**Path parameters**

```json
{
  "id": "12"
}
```

**Example request**

```json
{
  "contactIds": [
    "801",
    "802"
  ]
}
```

**Example response**

```json
{
  "removed": 2
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The group was not found or does not belong to you. |

</div>
</details>


<a id="pb-contacts"></a>
<details>
<summary><code>GET</code> <b>All contacts</b> — <code>/phonebook/contacts</code></summary>

<div>

`GET /phonebook/contacts`

Key scope: `phonebook.read` · Sandbox: No

Everyone in the phonebook (SMS, email, app devices, forms).

`groupless=1` returns only contacts that are not in any group.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `q` | query | `string` | No | Search term. |
| `groupless` | query | `string` | No | `1` or `true` for contacts without a group. |
| `page` | query | `integer` | No | Page number. |
| `pageSize` | query | `integer` | No | Page size. |
| `take` | query | `integer` | No | Count (cursor mode). |
| `after` | query | `string` | No | ID of the last row. |

**Query parameters**

```json
{
  "groupless": "1",
  "take": "20"
}
```

**Example response**

```json
[
  {
    "id": "801",
    "mobile": "09121234567",
    "name": "علی",
    "email": null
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


<a id="pb-contact-create"></a>
<details>
<summary><code>POST</code> <b>Create contact</b> — <code>/phonebook/contacts</code></summary>

<div>

`POST /phonebook/contacts`

Key scope: `phonebook.write` · Sandbox: No

Creates a contact with full details and can add it to groups at the same time.

At least one of `mobile` or `email` is required. Give `birth` in the Solar Hijri (Jalali) calendar (`YYYY/MM/DD` or `MM/DD`); it is stored in the database as Gregorian. `fields` up to 12 custom fields (key ≤40, value ≤200 characters).

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `mobile` | body | `string` | No | Mobile number. |
| `email` | body | `string` | No | Email. |
| `name` | body | `string` | No | Name. |
| `lastName` | body | `string` | No | Last name. |
| `company` | body | `string` | No | Company. |
| `city` | body | `string` | No | City. |
| `note` | body | `string` | No | Note. |
| `birth` | body | `string` | No | Solar Hijri birth date. |
| `fields` | body | `object` | No | Custom fields. |
| `groupIds` | body | `string[]` | No | Groups the contact should be added to (maximum 50). |
| `optedOut` | body | `boolean` | No | Unsubscribed from sends. |

**Example request**

```json
{
  "mobile": "09121234567",
  "name": "علی",
  "lastName": "رضایی",
  "birth": "1370/05/12",
  "groupIds": [
    "12"
  ]
}
```

**Example response**

```json
{
  "id": "801",
  "mobile": "09121234567",
  "name": "علی"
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


<a id="pb-contacts-delete"></a>
<details>
<summary><code>POST</code> <b>Bulk delete contacts</b> — <code>/phonebook/contacts/delete</code></summary>

<div>

`POST /phonebook/contacts/delete`

Key scope: `phonebook.write` · Sandbox: No

Deletes several contacts from all groups, email and devices.

Up to 500 IDs per request; cannot be undone.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `contactIds` | body | `string[]` | Yes | Contact IDs. |

**Example request**

```json
{
  "contactIds": [
    "801",
    "802"
  ]
}
```

**Example response**

```json
{
  "deleted": 2
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |

</div>
</details>


<a id="pb-contact-update"></a>
<details>
<summary><code>PATCH</code> <b>Edit contact</b> — <code>/phonebook/contacts/{id}</code></summary>

<div>

`PATCH /phonebook/contacts/{id}`

Key scope: `phonebook.write` · Sandbox: No

Updates a contact's fields.

Only the fields you send are changed. `optedOut: true` excludes the contact from all sends.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Contact ID. |
| `mobile` | body | `string` | No | Mobile. |
| `name` | body | `string` | No | Name. |
| `email` | body | `string` | No | Email. |
| `optedOut` | body | `boolean` | No | Unsubscribe. |
| `fields` | body | `object` | No | Custom fields. |

**Path parameters**

```json
{
  "id": "801"
}
```

**Example request**

```json
{
  "name": "علی‌اکبر"
}
```

**Example response**

```json
{
  "id": "801",
  "name": "علی‌اکبر"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The contact was not found or does not belong to you. |

</div>
</details>


<a id="pb-contact-delete"></a>
<details>
<summary><code>DELETE</code> <b>Delete contact</b> — <code>/phonebook/contacts/{id}</code></summary>

<div>

`DELETE /phonebook/contacts/{id}`

Key scope: `phonebook.write` · Sandbox: No

Deletes the contact everywhere.

Response with no body (204).

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Contact ID. |

**Path parameters**

```json
{
  "id": "801"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The contact was not found or does not belong to you. |

</div>
</details>
