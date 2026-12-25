# Email

[← All categories](README.md) · [فارسی](../fa/email.md) · **English** · [العربية](../ar/email.md) · [Türkçe](../tr/email.md) · [Русский](../ru/email.md)

<div>

Click an item to open it.

</div>

<a id="email-quickstart"></a>
<details>
<summary>📘 <b>Email quickstart</b></summary>

<div>

With this service you can have organizational email on your own domain, view personal accounts (Gmail etc.) in one panel, and send transactional email via API or SMTP. This page is the shortest path to your first email.

## 1. Plan and access
In the panel, under "Email → Plan, add-ons and sending credit", get a subscription (or buy only a sending package). Without a plan you can connect a personal account and read it, but sending through the API requires a plan that includes `API`. Plans and prices are on the public page `/email-plans`.

## 2. API key
In "API keys" create a key with the `email.send` and `email.read` scopes. Details are in the guide "API keys and access scopes".

## 3. Sender domain
`from` must be your own mailbox or an address on a **verified** domain. Add the domain with `POST /email/domains`, set the DNS records and get it verified with `POST /email/domains/{id}/check`. Guide: "Setting up a domain and DNS records".

## 4. First send
```bash
curl -X POST https://api.irnoti.com/v1/email/send \
  -H "Authorization: Bearer $API_KEY" -H "Content-Type: application/json" \
  -H "Idempotency-Key: order-1042" \
  -d '{"from":"noreply@example.ir","to":["customer@gmail.com"],"subject":"Your order has been placed","html":"<p>Hello!</p>"}'
```
The response is `202`: the message has been queued. Get the final status with `GET /email/outbound/{id}` or a webhook.

## 5. After sending
- Delivery and bounce webhooks: "Email webhooks".
- Suppression list: bounced addresses are removed automatically.
- Sending with SMTP instead of REST: "SMTP and IMAP/POP3 gateway".

</div>
</details>


<a id="email-auth"></a>
<details>
<summary>📘 <b>API keys and access scopes</b></summary>

<div>

Email requests are authenticated like the rest of the API with the `Authorization: Bearer irn_...` header. The key is shown only once, at creation.

## Access scopes
| Scope | Allows |
|---|---|
| `email.send` | Sending (`POST /email/send`) and cancelling scheduled sends |
| `email.read` | Reading messages, listing mailboxes and domains, reports, reading OTPs, contacts, rules |
| `email.manage` | Creating and changing mailboxes, domains, aliases, templates, suppression list, labels, rules, contacts and OTP resend |

For a service that only sends email, `email.send` is enough; do not grant more scopes than needed. A key can be restricted to a specific IP.

## The same routes in the panel
The `/email/*` routes work with both a panel session and an API key. So that passwords never pass through the API, these actions are done **only in the panel** and an API key is not accepted for them:
- connecting a personal account (`/email/external`), because it takes the account password;
- creating SMTP usernames and passwords (`/email/smtp-credentials`);
- uploading and downloading attachments in webmail (`/email/attachments`);
- buying, renewing and changing plans (`/email/billing/*`).

## Plan-dependent features
Domain, organizational mailbox and alias routes require the "organizational email" feature, and sending via API or SMTP requires your plan to include them. Otherwise you get a `403` error with the code `feature_disabled`, `api_not_in_plan` or `smtp_not_in_plan`.

</div>
</details>


<a id="email-domain-setup"></a>
<details>
<summary>📘 <b>Setting up a domain and DNS records</b></summary>

<div>

For email on your own domain you must prove ownership of the domain and set records that ensure deliverability.

## Steps
1. `POST /email/domains` with `name` and `mode`. `hosted` mode means both sending and receiving (organizational mailbox); `sending` mode is send-only (transactional email) and does not need an MX record.
2. `GET /email/domains/{id}` returns the records. Each record has `type`, `host`, `value` and `purpose`.
3. Create the records in the domain's DNS.
4. `POST /email/domains/{id}/check` queries DNS and returns the status of each record. When all are correct, `status` becomes `verified`.

## Records
| purpose | Function |
|---|---|
| `verify` | TXT record proving ownership |
| `mx` | Inbound mail route (`hosted` only) |
| `spf` | Declares which servers are allowed to send on behalf of the domain |
| `dkim` | Cryptographic signature of messages; the public key comes from the server |
| `dmarc` | Policy for handling mail that fails SPF or DKIM, and the report address |

The `dmarc` record starts with the `p=none` policy so your legitimate mail is not cut off. After you have reviewed the reports and are confident, tighten it to `quarantine` or `reject`.

## Notes
- DNS propagation sometimes takes several hours; it is not an error. Run `check` again a few minutes later.
- The domain must have **one** SPF record. If you already have SPF, add our mechanisms to that same record, not a second record.
- Until the domain is `verified`, sending with that `from` returns a `domain_not_verified` error.
- After verification, create mailboxes with `POST /email/mailboxes` and aliases with `POST /email/domains/{id}/aliases`. `PUT /email/domains/{id}/catch-all` delivers all non-existent addresses to one mailbox.

</div>
</details>


<a id="email-smtp"></a>
<details>
<summary>📘 <b>SMTP and IMAP/POP3 gateway</b></summary>

<div>

If your application sends email over SMTP (WordPress, Laravel, accounting software), no code changes are needed.

## Sending gateway for applications
`GET /email/info` returns the host and port (`smtp.host`, `smtp.port`, `smtp.security`). Create the SMTP username and password in the panel under "Email → API and SMTP" with the "Create credential" button; the password is shown only once, and each credential can be revoked separately.

- The username has the form `smtp_...` and is different from the API key.
- The connection must use TLS (STARTTLS).
- The `From` address follows the same rules as the API: your own mailbox or a verified domain.
- Messages go through the same queue, costs and limits as the API and send the same webhooks.
- Your plan must include the "SMTP gateway", otherwise `smtp_not_in_plan`.

## Reading a mailbox in Outlook and on mobile
For each organizational mailbox, `GET /email/mailboxes/{id}/settings` returns the host, port and security type for IMAP, POP3 and SMTP. Typical values:

| Protocol | Port | Security |
|---|---|---|
| IMAP | 993 | SSL/TLS |
| POP3 | 995 | SSL/TLS |
| SMTP sending | 587 | STARTTLS |

The username is the full mailbox address. If you lose the password, get a new one with `POST /email/mailboxes/{id}/password`.

</div>
</details>


<a id="email-webhooks"></a>
<details>
<summary>📘 <b>Email webhooks</b></summary>

<div>

Instead of polling for status, receive events at your own address. Create the webhook in the panel under "API keys → Webhooks" and select the `email.*` events. The request structure, headers and signature verification method are described on the "Webhooks" page; they are exactly the same for email (`X-Irnoti-Event`, `X-Irnoti-Delivery` and `X-Irnoti-Signature`).

## Events
| Event | When | `data` fields |
|---|---|---|
| `email.sent` | The message was handed to the destination server | `id`, `messageId`, `from`, `to`, `subject` |
| `email.delivered` | Delivery to the recipient's mailbox was confirmed | `id`, `from`, `recipient`, `subject`, `detail` |
| `email.bounced` | Bounce (invalid address, full mailbox, rejection) | Same as above; the reason is in `detail` |
| `email.complained` | The recipient marked it as spam | Same as above |
| `email.failed` | Sending failed; the cost is refunded | `id`, `from`, `to`, `subject`, `error` |
| `email.received` | A message arrived in one of your mailboxes | `id`, `mailbox`, `from`, `subject`, `category`, `snippet` |
| `email.otp` | A verification code was detected in a received message | `id`, `mailbox`, `from`, `sender`, `code` |

`id` is the send ID for outbound events and the message ID for `email.received` and `email.otp`.

## Recommendations
- Any `2xx` response means successful receipt; do heavy work in your own queue after responding.
- An event may arrive twice and order is not guaranteed; deduplicate using `X-Irnoti-Delivery`.
- Be sure to process `email.bounced` and `email.complained` and remove that user from your list. The address is also added to our suppression list, but your list must be kept up to date too.

</div>
</details>


<a id="email-errors"></a>
<details>
<summary>📘 <b>Email errors and codes</b></summary>

<div>

Errors are JSON; the `code` field is for programmatic use and `message` is for humans. A validation error is `400` with `code: validation_error`, and per-field errors are given in `details`.

## Sending (`POST /email/send`)
| Status | code | Meaning |
|---|---|---|
| 400 | `bad_from` | The sender address is not valid |
| 400 | `bad_recipient` | A recipient address is not valid |
| 400 | `too_many_recipients` | Exceeds the per-message recipient limit (of the plan) |
| 400 | `empty_mail` | Both subject and body are empty |
| 400 | `bad_subject` | The subject is longer than 500 characters or contains a line break |
| 400 | `body_too_large` | The message body exceeds the limit |
| 400 | `bad_attachment` / `attachments_too_large` | Invalid attachment, or larger than the plan limit |
| 400 | `template_not_found` | No template with that name exists |
| 403 | `sender_not_allowed` | `from` is not your mailbox or your domain |
| 403 | `domain_not_verified` / `domain_suspended` | The domain is unverified or suspended |
| 403 | `mailbox_inactive` | The mailbox is not active (e.g. subscription expired) |
| 403 | `api_not_in_plan` / `smtp_not_in_plan` | Your plan does not include this sending method |
| 403 | `email_sending_blocked` | Your sending is blocked due to a high bounce/complaint rate; the reason is in the message |
| 409 | `cannot_cancel` | Only a scheduled send that has not gone out yet can be cancelled |
| 422 | `all_suppressed` | All recipients are on the suppression list |
| 429 | `rate_limited` | Request limit; sending is up to 600 requests per minute |

## General
| Status | code | Meaning |
|---|---|---|
| 401 | `unauthorized` | Invalid or expired key |
| 403 | `insufficient_scope` | The key lacks the required scope |
| 403 | `feature_disabled` | The feature is not enabled for your account |
| 404 | `not_found` | The resource was not found or is not yours |

## Safe sending in the face of failures
Use the `Idempotency-Key` header: if you did not see the response because of a network failure, repeat the same request with the same key. It will neither send again nor charge again; the response comes back with `duplicate: true`.

</div>
</details>


<a id="email-otp-guide"></a>
<details>
<summary>📘 <b>Reading and forwarding verification codes</b></summary>

<div>

The service detects verification codes (Persian and English) in received messages, shows them prominently and also makes them available through the API.

## Automated login testing
When your service emails a code to a user, an E2E test can read the code:
```bash
# waits for a new code (at most timeout seconds) and returns it
curl "https://api.irnoti.com/v1/email/otp/wait?mailboxId=12&timeout=30&sender=github" \
  -H "Authorization: Bearer $API_KEY"
```
- If you omit `since`, codes from the last minute are also seen; for repeated tests, pass the test start time so an old code is not returned.
- `sender` returns only codes from messages whose sender matches that text.
- `timeout` from 1 to 60 seconds; limit 30 requests per minute.
- `GET /email/otp` returns the latest codes without waiting.
- Right after sending you can call `POST /email/sync` so the message arrives sooner.

OTP responses are not cached (`Cache-Control: private, no-store`).

## Forwarding to SMS, Bale and Telegram
With `POST /email/otp-relays` you can automatically forward every verification code that reaches a mailbox to a mobile number or a Bale/Telegram chat; for example, send a team's shared account login code to the manager's phone. The destination must be confirmed with a 6-digit code (`verify`) so that no one can divert codes to another number. Narrow the scope with `senderContains` and `mailbox`, and try the path with `test`.

</div>
</details>


<a id="email-external"></a>
<details>
<summary>📘 <b>Connecting Gmail and personal accounts</b></summary>

<div>

Personal accounts (Gmail, Yahoo, Outlook, iCloud and any IMAP/SMTP server) can be read and used for sending in the same panel.

## How
In the panel: "Email → Mailboxes and personal accounts → Add account". Well-known services have presets (`GET /email/presets` returns the list and each one's instructions); for your own server, provide the IMAP and SMTP host and port yourself.

## App Password
Gmail and most services do not accept the main account password from other applications. In the account's security settings, turn on two-step verification, create an "app password" and enter that. If the app password is revoked, the mailbox gets a `lastError`, and you provide a new password from the panel with `POST /email/external/{id}/password`.

## Notes
- The password is stored encrypted and is used only to connect to your own server. Connecting an account is possible only from the panel, not with an API key.
- The number of free personal accounts is defined by the plan (`freeExternal`); more requires an add-on.
- Deleting an account only removes the connection and the copy stored in IRNoti, not your original mailbox.

</div>
</details>


<a id="email-limits"></a>
<details>
<summary>📘 <b>Limits, costs and deliverability</b></summary>

<div>

## Cost
Each email is counted per recipient and deducted from these sources in order:
1. the subscription's monthly quota;
2. a quantity-based sending package (until it expires);
3. the wallet, if "pay per send" is enabled (price per 1000 emails).

If a message is never sent (`failed` or cancelled), the cost is refunded. `GET /email/me` shows the quota and usage, and `billedVia` in the send response says which source was charged.

## Limits
- At most 20 attachments per message; total attachment size per plan (`attachmentMaxMb`).
- Subject at most 500 characters; text and HTML together at most 5 million characters.
- `to`, `cc` and `bcc` recipients combined per plan (default 50).
- Daily sends per plan (`dailySends`).
- `scheduledAt` up to one year ahead.
- Sending up to 600 requests per minute.

## Deliverability
To give your domain a good reputation:
- keep SPF, DKIM and DMARC correct;
- send only to recipients who have consented, and include an unsubscribe link (`List-Unsubscribe` in `headers`) in promotional email;
- remove bounced addresses from your list;
- avoid sudden high-volume sending from a new domain.

A high bounce or complaint rate automatically blocks sending (`email_sending_blocked`). `GET /email/report` shows your rates.

</div>
</details>


<a id="send-email"></a>
<details>
<summary><code>POST</code> <b>Send email</b> — <code>/email/send</code></summary>

<div>

`POST /email/send`

Key scope: `email.send` · Sandbox: No

Send transactional email with text/HTML, attachments, templates and scheduling.

The message goes through a queue and a `202` response is returned immediately; get the final status (sent, delivered, bounced) with `GET /email/outbound/{id}` or through the `email.sent`, `email.delivered`, `email.bounced`, `email.complained` and `email.failed` webhooks.

**The sender (`from`)** must be one of your mailboxes or an address on one of your **verified** domains. The **cost** is deducted, in this order, from the plan's monthly quota, the send pack and finally the wallet (if pay-per-send is enabled), and is refunded if the message is never sent. Recipients on the suppression list (bounced, complained, unsubscribed) are removed; if all of them are removed you receive a `422 all_suppressed` error.

With the `template` field you can provide a template name and variable values (`{{name}}` in the template) instead of `subject/html/text`.

**Response fields:** `id`, `status` (`queued|sent|failed`), `recipients`, `billedVia` (`plan|pack|wallet|mixed`), `cost` and `duplicate` (if the same `Idempotency-Key` has been seen before).

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `from` | body | `string` | Yes | Sender address (your mailbox or a verified domain). |
| `fromName` | body | `string` | No | Sender display name. |
| `to` | body | `string \| string[]` | Yes | Recipient(s); at most the number allowed by the plan (default 50 in total across to/cc/bcc). |
| `cc` | body | `string[]` | No | Cc. |
| `bcc` | body | `string[]` | No | Bcc. |
| `replyTo` | body | `string` | No | Reply-to address. |
| `subject` | body | `string` | No | Subject (maximum 500 characters). |
| `text` | body | `string` | No | Plain text. |
| `html` | body | `string` | No | HTML body; if there is no `text`, it is generated from this. |
| `attachments` | body | `object[]` | No | Attachments: `{filename, contentBase64, contentType?, cid?}` (maximum 20 attachments; total size per the plan limit). With `cid` an image is embedded inline. |
| `headers` | body | `object` | No | Custom headers (maximum 10), such as `List-Unsubscribe`. |
| `tags` | body | `string[]` | No | Analytics tags (maximum 10). |
| `scheduledAt` | body | `string (ISO 8601)` | No | Send in the future (up to one year). |
| `template` | body | `object` | No | `{name, variables}` to use a saved template. |
| `Idempotency-Key` | header | `string` | No | Unique key; repeating the request neither sends again nor charges again. |

**Headers**

```json
{
  "Idempotency-Key": "order-1042"
}
```

**Example request**

```json
{
  "from": "noreply@example.ir",
  "fromName": "فروشگاه نمونه",
  "to": [
    "customer@gmail.com"
  ],
  "subject": "سفارش شما ثبت شد",
  "html": "<p>سلام! سفارش <b>۱۰۴۲</b> ثبت شد.</p>",
  "tags": [
    "order"
  ]
}
```

**Example response**

```json
{
  "id": "5012",
  "status": "sent",
  "from": "noreply@example.ir",
  "to": [
    "customer@gmail.com"
  ],
  "subject": "سفارش شما ثبت شد",
  "recipients": 1,
  "billedVia": "plan",
  "cost": "0",
  "error": null,
  "createdAt": "2026-10-21T10:00:00.000Z",
  "sentAt": "2026-10-21T10:00:01.000Z",
  "scheduledAt": null,
  "duplicate": false
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 400 | `bad_recipient` | The recipient address is not valid. |
| 402 | `email_no_credit` | The plan quota, send pack and wallet balance are not sufficient for this send. |
| 403 | `sender_not_allowed` | The sender does not belong to you. |
| 403 | `domain_not_verified` | The sender domain has not been verified yet. |
| 403 | `email_sending_blocked` | Sending is blocked for the account due to a high bounce/complaint rate. |
| 422 | `all_suppressed` | All recipients are on the suppression list. |
| 429 | `daily_limit` | The plan's daily sending limit has been reached. |
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `feature_disabled` | The email feature (or the required scope) is not enabled for your key/account. |

</div>
</details>


<a id="get-email-status"></a>
<details>
<summary><code>GET</code> <b>Status and events of an email</b> — <code>/email/outbound/{id}</code></summary>

<div>

`GET /email/outbound/{id}`

Key scope: `email.read` · Sandbox: No

Delivery status and event timeline (sent, delivered, bounced, complained).

The `events` field contains `sent`, `delivered`, `bounced`, `complained` or `failed`, along with the recipient and the destination server's explanation. Statuses: `queued`, `sending`, `sent`, `delivered`, `bounced`, `failed`, `complained`, `canceled`.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | ID returned by `POST /email/send`. |

**Path parameters**

```json
{
  "id": "5012"
}
```

**Example response**

```json
{
  "id": "5012",
  "status": "delivered",
  "source": "api",
  "fromAddr": "noreply@example.ir",
  "toAddrs": [
    "customer@gmail.com"
  ],
  "subject": "سفارش شما ثبت شد",
  "recipients": 1,
  "billedVia": "plan",
  "events": [
    {
      "id": "1",
      "type": "sent",
      "recipient": null,
      "detail": null,
      "createdAt": "2026-10-21T10:00:01.000Z"
    },
    {
      "id": "2",
      "type": "delivered",
      "recipient": "customer@gmail.com",
      "detail": null,
      "createdAt": "2026-10-21T10:00:04.000Z"
    }
  ]
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 404 | `not_found` | Email not found. |
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `feature_disabled` | The email feature (or the required scope) is not enabled for your key/account. |

</div>
</details>


<a id="list-email-outbound"></a>
<details>
<summary><code>GET</code> <b>List sent emails</b> — <code>/email/outbound</code></summary>

<div>

`GET /email/outbound`

Key scope: `email.read` · Sandbox: No

Your sends with status filter and search; paginate with `before`.

The response is `{items, next}`; send `next` as `before`. CSV export: `GET /email/outbound.csv`.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `status` | query | `string` | No | `queued\|sending\|sent\|delivered\|bounced\|failed\|complained\|canceled` |
| `source` | query | `string` | No | `panel\|api\|smtp\|system` |
| `q` | query | `string` | No | Search in subject and sender. |
| `before` | query | `string` | No | ID for the next page. |
| `limit` | query | `number` | No | Up to 200 (default 50). |

**Query parameters**

```json
{
  "status": "bounced",
  "limit": "20"
}
```

**Example response**

```json
{
  "items": [
    {
      "id": "5012",
      "source": "api",
      "fromAddr": "noreply@example.ir",
      "toAddrs": [
        "customer@gmail.com"
      ],
      "subject": "سفارش شما ثبت شد",
      "status": "delivered",
      "recipients": 1,
      "billedVia": "plan",
      "cost": "0"
    }
  ],
  "next": null
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `feature_disabled` | The email feature (or the required scope) is not enabled for your key/account. |

</div>
</details>


<a id="cancel-email"></a>
<details>
<summary><code>POST</code> <b>Cancel a scheduled email</b> — <code>/email/outbound/{id}/cancel</code></summary>

<div>

`POST /email/outbound/{id}/cancel`

Key scope: `email.send` · Sandbox: No

Cancels a scheduled message that has not been sent yet and refunds the cost.

Only for `queued` messages with a `scheduledAt` in the future; otherwise `409 cannot_cancel`.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Email ID. |

**Path parameters**

```json
{
  "id": "5012"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 409 | `cannot_cancel` | The message can no longer be cancelled. |
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `feature_disabled` | The email feature (or the required scope) is not enabled for your key/account. |

</div>
</details>


<a id="email-otp"></a>
<details>
<summary><code>GET</code> <b>Latest verification codes in the mailbox</b> — <code>/email/otp</code></summary>

<div>

`GET /email/otp`

Key scope: `email.read` · Sandbox: No

OTP codes detected in received messages (newest first).

Persian and English codes are detected, only for messages from the last 6 hours. Use `since` to get only codes that arrived after that time (the time they reached the system).

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `mailboxId` | query | `string` | No | Only one mailbox. |
| `since` | query | `string (ISO 8601)` | No | Codes received after this time. |
| `sender` | query | `string` | No | Part of the sender's name or address (for example `github`). |
| `limit` | query | `number` | No | Up to 100. |

**Query parameters**

```json
{
  "mailboxId": "12",
  "limit": "3"
}
```

**Example response**

```json
[
  {
    "id": "9001",
    "mailboxId": "12",
    "code": "905566",
    "otpSender": "GitHub",
    "fromAddr": "noreply@github.com",
    "subject": "GitHub launch code",
    "receivedAt": "2026-10-21T10:00:00.000Z",
    "isRead": false,
    "ageSec": 4
  }
]
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `feature_disabled` | The email feature (or the required scope) is not enabled for your key/account. |

</div>
</details>


<a id="email-otp-wait"></a>
<details>
<summary><code>GET</code> <b>Wait for a new verification code</b> — <code>/email/otp/wait</code></summary>

<div>

`GET /email/otp/wait`

Key scope: `email.read` · Sandbox: No

Checks the mailbox until a new code arrives (maximum 60 seconds); suited to automated login testing.

The mailbox is synced and searched every 1–2 seconds until a code newer than `since` arrives. If none arrives within `timeout`, `409 otp_timeout` is returned.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `mailboxId` | query | `string` | Yes | The mailbox the code is sent to. |
| `since` | query | `string (ISO 8601)` | No | Default: one minute ago. |
| `sender` | query | `string` | No | Sender filter. |
| `timeout` | query | `number` | No | Seconds, 1 to 60 (default 30). |

**Query parameters**

```json
{
  "mailboxId": "12",
  "sender": "github",
  "timeout": "30"
}
```

**Example response**

```json
{
  "id": "9001",
  "mailboxId": "12",
  "code": "905566",
  "otpSender": "GitHub",
  "fromAddr": "noreply@github.com",
  "subject": "GitHub launch code",
  "receivedAt": "2026-10-21T10:00:00.000Z",
  "ageSec": 2
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 409 | `otp_timeout` | No code arrived within the given time. |
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `feature_disabled` | The email feature (or the required scope) is not enabled for your key/account. |

</div>
</details>


<a id="list-email-messages"></a>
<details>
<summary><code>GET</code> <b>List received messages</b> — <code>/email/messages</code></summary>

<div>

`GET /email/messages`

Key scope: `email.read` · Sandbox: No

Mailbox messages with folder, category, search and pagination.

`folder`: `inbox|sent|drafts|spam|trash|archive|all`. `category`: `primary|otp|updates|promotions|social`. Response `{items, next}`.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `mailboxId` | query | `string` | No | A single mailbox (default: all mailboxes). |
| `folder` | query | `string` | No | Default `inbox`. |
| `category` | query | `string` | No | Inbox category. |
| `q` | query | `string` | No | Search all folders. |
| `unread` | query | `boolean` | No | Unread only. |
| `starred` | query | `boolean` | No | Starred only. |
| `hasAttachment` | query | `boolean` | No | With attachments only. |
| `before` | query | `string` | No | Next page. |
| `limit` | query | `number` | No | Up to 100. |

**Query parameters**

```json
{
  "mailboxId": "12",
  "category": "otp"
}
```

**Example response**

```json
{
  "items": [
    {
      "id": "9001",
      "mailboxId": "12",
      "folder": "inbox",
      "fromName": "GitHub",
      "fromAddr": "noreply@github.com",
      "subject": "GitHub launch code",
      "snippet": "Your GitHub code: 905566",
      "isRead": false,
      "isStarred": false,
      "category": "otp",
      "otpCode": "905566",
      "receivedAt": "2026-10-21T10:00:00.000Z",
      "hasAttachments": false
    }
  ],
  "next": null
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `feature_disabled` | The email feature (or the required scope) is not enabled for your key/account. |

</div>
</details>


<a id="get-email-message"></a>
<details>
<summary><code>GET</code> <b>Read a message</b> — <code>/email/messages/{id}</code></summary>

<div>

`GET /email/messages/{id}`

Key scope: `email.read` · Sandbox: No

Full message text with sanitized HTML and the list of attachments.

The message HTML is stripped of scripts and forms, and external images are blocked (`blockedImages` gives the count; show them with `images=1`). Reading marks the message as "read".

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Message ID. |
| `images` | query | `string` | No | `1` to show external images. |

**Path parameters**

```json
{
  "id": "9001"
}
```

**Example response**

```json
{
  "id": "9001",
  "subject": "GitHub launch code",
  "fromAddr": "noreply@github.com",
  "bodyText": "Your GitHub code: 905566",
  "html": null,
  "blockedImages": 0,
  "attachments": [],
  "otpCode": "905566"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 404 | `not_found` | Message not found. |
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `feature_disabled` | The email feature (or the required scope) is not enabled for your key/account. |

</div>
</details>


<a id="email-message-actions"></a>
<details>
<summary><code>POST</code> <b>Message actions</b> — <code>/email/messages/actions</code></summary>

<div>

`POST /email/messages/actions`

Key scope: `email.manage` · Sandbox: No

Read/star/move/delete/spam/label for multiple messages.

`action`: `read unread star unstar trash delete spam notspam archive inbox move label unlabel`. `delete` permanently deletes messages in the trash and otherwise moves them to the trash. The change is also applied on the mail server so that other clients stay in sync.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `ids` | body | `string[]` | Yes | Up to 500 IDs. |
| `action` | body | `string` | Yes | One of the actions above. |
| `folder` | body | `string` | No | For `move`. |
| `labelId` | body | `string` | No | For `label` and `unlabel`. |

**Example request**

```json
{
  "ids": [
    "9001",
    "9002"
  ],
  "action": "archive"
}
```

**Example response**

```json
{
  "affected": 2
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `feature_disabled` | The email feature (or the required scope) is not enabled for your key/account. |

</div>
</details>


<a id="list-email-domains"></a>
<details>
<summary><code>GET</code> <b>List domains</b> — <code>/email/domains</code></summary>

<div>

`GET /email/domains`

Key scope: `email.read` · Sandbox: No

Your domains with verification status and mailbox count.

**Example response**

```json
[
  {
    "id": "3",
    "name": "example.ir",
    "status": "verified",
    "dnsState": {
      "txt": true,
      "mx": true,
      "spf": true,
      "dkim": true,
      "dmarc": false
    },
    "_count": {
      "mailboxes": 4,
      "aliases": 1
    }
  }
]
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `feature_disabled` | The email feature (or the required scope) is not enabled for your key/account. |

</div>
</details>


<a id="add-email-domain"></a>
<details>
<summary><code>POST</code> <b>Add domain</b> — <code>/email/domains</code></summary>

<div>

`POST /email/domains`

Key scope: `email.manage` · Sandbox: No

Registers the domain and returns the required DNS records.

`mode`: `hosted` (business email; receiving and sending) or `sending` (sending only). Add the records to the domain's DNS and then call `POST /email/domains/{id}/check`.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `name` | body | `string` | Yes | Domain name. |
| `mode` | body | `string` | No | `hosted` (default) or `sending`. |

**Example request**

```json
{
  "name": "example.ir",
  "mode": "hosted"
}
```

**Example response**

```json
{
  "id": "3",
  "name": "example.ir",
  "status": "pending",
  "records": [
    {
      "type": "TXT",
      "host": "example.ir",
      "value": "irnoti-verify=…",
      "purpose": "verify"
    },
    {
      "type": "MX",
      "host": "example.ir",
      "value": "mail.irnoti.com",
      "priority": 10,
      "purpose": "mx"
    }
  ]
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 402 | `plan_limit` | The plan's domain limit is full. |
| 409 | `domain_taken` | The domain has already been registered. |
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `feature_disabled` | The email feature (or the required scope) is not enabled for your key/account. |

</div>
</details>


<a id="check-email-domain"></a>
<details>
<summary><code>POST</code> <b>Check DNS records</b> — <code>/email/domains/{id}/check</code></summary>

<div>

`POST /email/domains/{id}/check`

Key scope: `email.manage` · Sandbox: No

Checks DNS and verifies the domain if everything is complete.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Domain ID. |

**Path parameters**

```json
{
  "id": "3"
}
```

**Example response**

```json
{
  "status": "verified",
  "ready": true,
  "state": {
    "txt": true,
    "mx": true,
    "spf": true,
    "dkim": true,
    "dmarc": true
  }
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `feature_disabled` | The email feature (or the required scope) is not enabled for your key/account. |

</div>
</details>


<a id="create-email-mailbox"></a>
<details>
<summary><code>POST</code> <b>Create a business mailbox</b> — <code>/email/mailboxes</code></summary>

<div>

`POST /email/mailboxes`

Key scope: `email.manage` · Sandbox: No

Create a mailbox (and sub-mailboxes) on your own domain.

If you do not provide `password`, one is generated automatically and returned in the response **only this once** (only its hash is kept on the server). `parentId` makes the mailbox a sub-mailbox of another mailbox. Requires verified identity.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `domainId` | body | `string` | Yes | Domain ID. |
| `local` | body | `string` | Yes | The part before the @. |
| `displayName` | body | `string` | No | Display name. |
| `password` | body | `string` | No | At least 10 characters. |
| `quotaMb` | body | `number` | No | Size; up to the plan limit. |
| `parentId` | body | `string` | No | Parent mailbox. |

**Example request**

```json
{
  "domainId": "3",
  "local": "support",
  "displayName": "پشتیبانی"
}
```

**Example response**

```json
{
  "mailbox": {
    "id": "15",
    "address": "support@example.ir",
    "kind": "hosted",
    "status": "active"
  },
  "password": "p9Kx…"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 402 | `plan_limit` | The plan's mailbox limit is full. |
| 409 | `address_taken` | This address is already in use. |
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `feature_disabled` | The email feature (or the required scope) is not enabled for your key/account. |

</div>
</details>


<a id="put-email-template"></a>
<details>
<summary><code>PUT</code> <b>Create or update template</b> — <code>/email/templates</code></summary>

<div>

`PUT /email/templates`

Key scope: `email.manage` · Sandbox: No

Transactional email template with a `{{name}}` variable.

Variable values are escaped in HTML. When sending: `"template": {"name":"welcome","variables":{"name":"Ali"}}`.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `name` | body | `string` | Yes | Unique English name. |
| `subject` | body | `string` | Yes | Subject (may contain variables). |
| `html` | body | `string` | No | HTML. |
| `text` | body | `string` | No | Plain text. |

**Example request**

```json
{
  "name": "welcome",
  "subject": "خوش آمدید {{name}}",
  "html": "<p>سلام {{name}}!</p>"
}
```

**Example response**

```json
{
  "id": "7",
  "name": "welcome"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `feature_disabled` | The email feature (or the required scope) is not enabled for your key/account. |

</div>
</details>


<a id="add-email-suppression"></a>
<details>
<summary><code>POST</code> <b>Add to the suppression list</b> — <code>/email/suppressions</code></summary>

<div>

`POST /email/suppressions`

Key scope: `email.manage` · Sandbox: No

No more emails are sent to an added address.

Permanent bounces and complaints are recorded automatically. Remove: `DELETE /email/suppressions?address=…`; list: `GET /email/suppressions`.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `address` | body | `string` | Yes | Email address. |

**Example request**

```json
{
  "address": "unsubscribed@example.com"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `feature_disabled` | The email feature (or the required scope) is not enabled for your key/account. |

</div>
</details>


<a id="email-me"></a>
<details>
<summary><code>GET</code> <b>Email subscription and usage status</b> — <code>/email/me</code></summary>

<div>

`GET /email/me`

Key scope: `email.read` · Sandbox: No

Active subscription, limits, monthly quota, send pack and wallet balance for email.

Before bulk sending, or in your own dashboard, read usage and remaining quota from this endpoint. `sends.planLeft` is the remaining subscription quota, `sends.packLeft` the total send packs and `sends.todaySent` today's sends (UTC). If the account has been blocked automatically for abuse, the reason appears in `blocked`.

**Example response**

```json
{
  "subscription": {
    "id": "4",
    "planName": "حرفه‌ای",
    "period": "monthly",
    "expiresAt": "2026-11-23T10:00:00.000Z",
    "autoRenew": true
  },
  "sends": {
    "planQuota": 20000,
    "planUsed": 1200,
    "planLeft": 18800,
    "packLeft": 0,
    "todaySent": 35,
    "dailyLimit": 2000
  },
  "blocked": null
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |

</div>
</details>


<a id="email-info"></a>
<details>
<summary><code>GET</code> <b>SMTP address and webhook events</b> — <code>/email/info</code></summary>

<div>

`GET /email/info`

Key scope: `email.read` · Sandbox: No

SMTP gateway host and port, and the list of events you can subscribe to.

If the SMTP gateway is on, `smtp` contains `host`, `port` and `security`; otherwise it is `null`. Create the SMTP username and password in the panel ("Email → API and SMTP"); they are different from the API key and cannot be created through the API.

**Example response**

```json
{
  "smtp": {
    "host": "smtp.irnoti.ir",
    "port": 587,
    "security": "STARTTLS"
  },
  "webhookEvents": [
    "email.sent",
    "email.delivered",
    "email.bounced",
    "email.complained",
    "email.failed",
    "email.received",
    "email.otp"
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


<a id="email-report"></a>
<details>
<summary><code>GET</code> <b>Sending usage and quality report</b> — <code>/email/report</code></summary>

<div>

`GET /email/report`

Key scope: `email.read` · Sandbox: No

Totals for sent, delivered, bounced, complained and received, with a daily trend.

Report for the past `days` days (default 30). The `rates` are percentages of total sends, and a high bounce or complaint rate automatically restricts sending, so review this report periodically. `problems` shows the last ten failed messages.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `days` | query | `number` | No | Number of past days; default 30. |

**Query parameters**

```json
{
  "days": "7"
}
```

**Example response**

```json
{
  "days": 7,
  "totals": {
    "sent": 410,
    "delivered": 402,
    "bounced": 6,
    "complained": 0,
    "received": 88,
    "spam": 12,
    "otp": 9
  },
  "rates": {
    "delivered": 98.0,
    "bounced": 1.5,
    "complained": 0
  },
  "daily": [
    {
      "day": "2026-10-23",
      "sent": 60,
      "delivered": 59,
      "bounced": 1,
      "received": 14,
      "spam": 2,
      "otp": 1
    }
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


<a id="email-outbound-csv"></a>
<details>
<summary><code>GET</code> <b>CSV export of sends</b> — <code>/email/outbound.csv</code></summary>

<div>

`GET /email/outbound.csv`

Key scope: `email.read` · Sandbox: No

The same list of sends with the same filters, as a CSV file.

Parameters are the same as `GET /email/outbound`. The response is `text/csv` with the file name `email-outbound.csv`.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `status` | query | `string` | No | Status: queued, sent, delivered, bounced, complained or failed. |
| `from` | query | `string (ISO 8601)` | No | From date. |
| `to` | query | `string (ISO 8601)` | No | To date. |

**Query parameters**

```json
{
  "status": "bounced",
  "from": "2026-10-01T00:00:00Z"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |

</div>
</details>


<a id="email-counts"></a>
<details>
<summary><code>GET</code> <b>Unread counts</b> — <code>/email/counts</code></summary>

<div>

`GET /email/counts`

Key scope: `email.read` · Sandbox: No

Number of unread messages by folder and category, plus starred and drafts.

For showing the inbox badge count. If you do not provide `mailboxId`, the total for all your mailboxes is calculated.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `mailboxId` | query | `string` | No | Only one mailbox. |

**Query parameters**

```json
{
  "mailboxId": "12"
}
```

**Example response**

```json
{
  "folders": {
    "inbox": 5,
    "spam": 2
  },
  "categories": {
    "primary": 3,
    "updates": 2
  },
  "starred": 4,
  "drafts": 1
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |

</div>
</details>


<a id="email-thread"></a>
<details>
<summary><code>GET</code> <b>Conversation thread</b> — <code>/email/threads/{threadId}</code></summary>

<div>

`GET /email/threads/{threadId}`

Key scope: `email.read` · Sandbox: No

All messages of a conversation in chronological order.

`threadId` is given in the list and details of each message (`threadId`). Messages are grouped based on the `In-Reply-To` and `References` headers.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `threadId` | path | `string` | Yes | Conversation ID. |

**Path parameters**

```json
{
  "threadId": "a1b2c3d4e5"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The conversation was not found or does not belong to you. |

</div>
</details>


<a id="email-check"></a>
<details>
<summary><code>POST</code> <b>Pre-send spam checker</b> — <code>/email/check</code></summary>

<div>

`POST /email/check`

Key scope: `email.send` · Sandbox: No

Gives the message's spam score before sending.

It is advisory only and sends nothing. `from` is required and must be your sender address. `level` is one of `clean`, `suspicious` or `spam`, and `checks` lists the checks (sender domain DNS, text, links, attachments and recipients). Limit: 120 requests per minute.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `from` | body | `string` | Yes | Sender address. |
| `to` | body | `array` | No | Recipients (up to 500). |
| `subject` | body | `string` | No | Subject. |
| `text` | body | `string` | No | Plain text. |
| `html` | body | `string` | No | HTML body. |
| `attachmentNames` | body | `array` | No | Attachment file names. |
| `listUnsubscribe` | body | `boolean` | No | Whether it has an unsubscribe header. |

**Example request**

```json
{
  "from": "info@example.com",
  "to": [
    "ali@example.net"
  ],
  "subject": "سلام",
  "text": "متن نامه"
}
```

**Example response**

```json
{
  "score": 1,
  "level": "clean",
  "checks": [],
  "domain": "example.com"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 400 | `bad_from` | The sender address was not provided. |
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 429 | `rate_limited` | The request limit has been exceeded; try again after a few seconds. |

</div>
</details>


<a id="email-check-sender"></a>
<details>
<summary><code>POST</code> <b>Verify sender authenticity</b> — <code>/email/messages/{id}/check-sender</code></summary>

<div>

`POST /email/messages/{id}/check-sender`

Key scope: `email.read` · Sandbox: No

Reads the authentication header of the message from the server again and explains why it does or does not have the "blue tick".

The "official organization email" blue tick is shown only for senders verified by the platform, and only when the message's SPF, DKIM and DMARC are valid. `state` is one of `ok`, `failed`, `no_header` or `unreachable`. Limit: 30 requests per minute.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Message ID. |

**Path parameters**

```json
{
  "id": "9812"
}
```

**Example response**

```json
{
  "state": "ok",
  "evidence": "dmarc=pass; spf=pass; dkim=pass"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The message was not found or does not belong to you. |
| 429 | `rate_limited` | The request limit has been exceeded; try again after a few seconds. |

</div>
</details>


<a id="email-save-draft"></a>
<details>
<summary><code>POST</code> <b>Save draft</b> — <code>/email/drafts</code></summary>

<div>

`POST /email/drafts`

Key scope: `email.manage` · Sandbox: No

Creates a new draft, or edits an existing draft given its `id`.

The draft is saved in the `drafts` folder of the same mailbox. To send it, pass `draftId` to `POST /email/send`.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | body | `string` | No | ID of the draft to edit. |
| `mailboxId` | body | `string` | Yes | Source mailbox. |
| `to` | body | `string[]` | No | Recipients. |
| `cc` | body | `string[]` | No | Cc. |
| `bcc` | body | `string[]` | No | Bcc. |
| `subject` | body | `string` | No | Subject. |
| `text` | body | `string` | No | Plain text. |
| `html` | body | `string` | No | HTML body. |

**Example request**

```json
{
  "mailboxId": "12",
  "to": [
    "customer@gmail.com"
  ],
  "subject": "پیشنهاد همکاری",
  "html": "<p>سلام</p>"
}
```

**Example response**

```json
{
  "id": "9930"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The mailbox was not found or does not belong to you. |
| 400 | `validation_error` | The input is invalid; each field's error is listed in `details`. |

</div>
</details>


<a id="email-empty-folder"></a>
<details>
<summary><code>POST</code> <b>Empty trash or spam</b> — <code>/email/messages/empty</code></summary>

<div>

`POST /email/messages/empty`

Key scope: `email.manage` · Sandbox: No

Permanently deletes all messages in the `trash` or `spam` folder.

This cannot be undone. Without `mailboxId` it applies to all your mailboxes.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `folder` | body | `string` | Yes | `trash` or `spam`. |
| `mailboxId` | body | `string` | No | Only one mailbox. |

**Example request**

```json
{
  "folder": "spam"
}
```

**Example response**

```json
{
  "removed": 14
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |

</div>
</details>


<a id="email-sync"></a>
<details>
<summary><code>POST</code> <b>Sync mailbox now</b> — <code>/email/sync</code></summary>

<div>

`POST /email/sync`

Key scope: `email.read` · Sandbox: No

Fetches new messages from the server right now instead of waiting for the periodic sync.

Without `mailboxId` all mailboxes are synced. If the same mailbox was synced less than 3 seconds ago, the request is ignored. After syncing, read from `GET /email/otp/wait` or `GET /email/messages`. Limit: 60 requests per minute.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `mailboxId` | body | `string` | No | Only one mailbox. |

**Example request**

```json
{
  "mailboxId": "12"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The mailbox was not found or does not belong to you. |
| 429 | `rate_limited` | The request limit has been exceeded; try again after a few seconds. |

</div>
</details>


<a id="email-list-mailboxes"></a>
<details>
<summary><code>GET</code> <b>List mailboxes</b> — <code>/email/mailboxes</code></summary>

<div>

`GET /email/mailboxes`

Key scope: `email.read` · Sandbox: No

Your business mailboxes and connected personal accounts, and the mailboxes assigned to you.

`kind` is `hosted` (a mailbox on your domain) or `external` (Gmail, Yahoo, Outlook and a personal server). `lastError` shows the last sync error, for example an expired app password.

**Example response**

```json
[
  {
    "id": "12",
    "address": "sales@example.ir",
    "kind": "hosted",
    "displayName": "فروش",
    "status": "active",
    "quotaMb": 2048,
    "usedBytes": 5242880,
    "lastSyncAt": "2026-10-24T08:30:00.000Z",
    "lastError": null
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


<a id="email-mailbox-settings"></a>
<details>
<summary><code>GET</code> <b>Mail client connection settings</b> — <code>/email/mailboxes/{id}/settings</code></summary>

<div>

`GET /email/mailboxes/{id}/settings`

Key scope: `email.read` · Sandbox: No

IMAP, POP3 and SMTP host, port and security for connecting Outlook, Thunderbird or a phone.

The username is the mailbox address. The password is shown only once when the mailbox is created and cannot be read later; if lost, get a new one with `POST /email/mailboxes/{id}/password`.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Mailbox ID. |

**Path parameters**

```json
{
  "id": "12"
}
```

**Example response**

```json
{
  "username": "sales@example.ir",
  "imap": {
    "host": "mail.example.com",
    "port": 993,
    "security": "SSL/TLS"
  },
  "pop3": {
    "host": "mail.example.com",
    "port": 995,
    "security": "SSL/TLS"
  },
  "smtp": {
    "host": "mail.example.com",
    "port": 587,
    "security": "STARTTLS"
  }
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The mailbox was not found or does not belong to you. |

</div>
</details>


<a id="email-update-mailbox"></a>
<details>
<summary><code>PATCH</code> <b>Edit mailbox</b> — <code>/email/mailboxes/{id}</code></summary>

<div>

`PATCH /email/mailboxes/{id}`

Key scope: `email.manage` · Sandbox: No

Changes the display name, signature, auto-reply, assignment to a colleague and storage quota.

Only the fields you send are changed. You can clear the signature or auto-reply with `null`. Auto-reply is not sent to newsletters or bots. `quotaMb` cannot exceed the plan limit; buy the storage add-on for more space.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Mailbox ID. |
| `displayName` | body | `string \| null` | No | Display name. |
| `signature` | body | `string \| null` | No | Automatic signature (maximum 5000 characters). |
| `autoReply` | body | `object \| null` | No | `{enabled, subject, body, until?}`. |
| `assigneeUserId` | body | `string \| null` | No | ID of the colleague the mailbox is assigned to. |
| `quotaMb` | body | `number` | No | Storage quota (50 to 1,000,000 MB). |
| `portalEnabled` | body | `boolean` | No | Webmail access. |

**Path parameters**

```json
{
  "id": "12"
}
```

**Example request**

```json
{
  "displayName": "تیم فروش",
  "autoReply": {
    "enabled": true,
    "subject": "خارج از دفتر",
    "body": "تا شنبه پاسخ می‌دهیم.",
    "until": "2026-10-31"
  }
}
```

**Example response**

```json
{
  "id": "12",
  "address": "sales@example.ir",
  "kind": "hosted",
  "displayName": "فروش",
  "status": "active",
  "quotaMb": 2048,
  "usedBytes": 5242880,
  "lastSyncAt": "2026-10-24T08:30:00.000Z",
  "lastError": null
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The mailbox was not found or does not belong to you. |
| 400 | `validation_error` | The input is invalid; each field's error is listed in `details`. |

</div>
</details>


<a id="email-reset-mailbox-password"></a>
<details>
<summary><code>POST</code> <b>New mailbox password</b> — <code>/email/mailboxes/{id}/password</code></summary>

<div>

`POST /email/mailboxes/{id}/password`

Key scope: `email.manage` · Sandbox: No

Generates a new password for a business mailbox (or sets your chosen password) and returns it once, right there.

The password is stored only on the mail server, as a hash, and cannot be shown again. The employee's mail clients must sign in again with the new password. A custom password must be at least 10 characters.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Mailbox ID. |
| `password` | body | `string` | No | Custom password; if omitted, a random one is generated. |

**Path parameters**

```json
{
  "id": "12"
}
```

**Example response**

```json
{
  "password": "Qx7-mT2pVn9aLc4e"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 403 | `feature_disabled` | The email feature (or business email `email.hosted`) is not enabled for your account. |
| 404 | `not_found` | The mailbox was not found or does not belong to you. |

</div>
</details>


<a id="email-delete-mailbox"></a>
<details>
<summary><code>DELETE</code> <b>Delete mailbox</b> — <code>/email/mailboxes/{id}</code></summary>

<div>

`DELETE /email/mailboxes/{id}`

Key scope: `email.manage` · Sandbox: No

Deletes the mailbox and all its messages.

This cannot be undone. For a business mailbox, the mailbox is also removed from the mail server; for a personal account only the connection and the copy stored in IRNoti are removed, and your original mailbox (Gmail, etc.) remains untouched. A successful response is `204` with no body.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Mailbox ID. |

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
| 404 | `not_found` | The mailbox was not found or does not belong to you. |

</div>
</details>


<a id="email-get-domain"></a>
<details>
<summary><code>GET</code> <b>Domain details and DNS records</b> — <code>/email/domains/{id}</code></summary>

<div>

`GET /email/domains/{id}`

Key scope: `email.read` · Sandbox: No

Domain status and the DNS records you need to create (ownership verification, MX, SPF, DKIM, DMARC).

Add the records exactly as given to the domain's DNS and then call `POST /email/domains/{id}/check`. Sending and receiving are not active until `status` is `verified`. DNS propagation can take up to several hours.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Domain ID. |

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
  "name": "example.ir",
  "status": "pending",
  "mode": "hosted",
  "hosted": true,
  "records": [
    {
      "type": "TXT",
      "host": "example.ir",
      "value": "irnoti-verify=abc123",
      "purpose": "verify"
    },
    {
      "type": "MX",
      "host": "example.ir",
      "value": "mail.example.com",
      "priority": 10,
      "purpose": "mx"
    },
    {
      "type": "TXT",
      "host": "example.ir",
      "value": "v=spf1 mx ~all",
      "purpose": "spf"
    },
    {
      "type": "TXT",
      "host": "irnoti._domainkey.example.ir",
      "value": "v=DKIM1; k=rsa; p=MIIB…",
      "purpose": "dkim"
    },
    {
      "type": "TXT",
      "host": "_dmarc.example.ir",
      "value": "v=DMARC1; p=quarantine; rua=mailto:dmarc@example.ir; adkim=r; aspf=r",
      "purpose": "dmarc"
    }
  ]
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 403 | `feature_disabled` | The email feature (or business email `email.hosted`) is not enabled for your account. |
| 404 | `not_found` | The domain was not found or does not belong to you. |

</div>
</details>


<a id="email-set-catch-all"></a>
<details>
<summary><code>PUT</code> <b>Configure catch-all</b> — <code>/email/domains/{id}/catch-all</code></summary>

<div>

`PUT /email/domains/{id}/catch-all`

Key scope: `email.manage` · Sandbox: No

Delivers mail sent to any non-existent address on the domain to a mailbox.

`address` must be one of this domain's mailboxes or aliases. With `null`, catch-all is turned off and mail to non-existent addresses is rejected. Catch-all receives more spam; the spam filter applies to it too.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Domain ID. |
| `address` | body | `string \| null` | Yes | Destination address or null. |

**Path parameters**

```json
{
  "id": "3"
}
```

**Example request**

```json
{
  "address": "info@example.ir"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 403 | `feature_disabled` | The email feature (or business email `email.hosted`) is not enabled for your account. |
| 404 | `not_found` | The domain was not found or does not belong to you. |

</div>
</details>


<a id="email-delete-domain"></a>
<details>
<summary><code>DELETE</code> <b>Delete domain</b> — <code>/email/domains/{id}</code></summary>

<div>

`DELETE /email/domains/{id}`

Key scope: `email.manage` · Sandbox: No

The domain is deleted along with all its mailboxes, aliases and messages.

This cannot be undone. After deletion, remove the domain's DNS records on your side as well.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Domain ID. |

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
| 403 | `feature_disabled` | The email feature (or business email `email.hosted`) is not enabled for your account. |
| 404 | `not_found` | The domain was not found or does not belong to you. |

</div>
</details>


<a id="email-list-aliases"></a>
<details>
<summary><code>GET</code> <b>List aliases</b> — <code>/email/domains/{id}/aliases</code></summary>

<div>

`GET /email/domains/{id}/aliases`

Key scope: `email.read` · Sandbox: No

A domain's aliases (forwards).

Each alias delivers mail to one or more mailboxes; for example `info@` to all team members.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Domain ID. |

**Path parameters**

```json
{
  "id": "3"
}
```

**Example response**

```json
[
  {
    "id": "7",
    "local": "info",
    "address": "info@example.ir",
    "targets": [
      "sales@example.ir",
      "support@example.ir"
    ]
  }
]
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 403 | `feature_disabled` | The email feature (or business email `email.hosted`) is not enabled for your account. |
| 404 | `not_found` | The domain was not found or does not belong to you. |

</div>
</details>


<a id="email-add-alias"></a>
<details>
<summary><code>POST</code> <b>Add alias</b> — <code>/email/domains/{id}/aliases</code></summary>

<div>

`POST /email/domains/{id}/aliases`

Key scope: `email.manage` · Sandbox: No

Creates a new address whose mail is delivered to the destination mailboxes.

`local` is the part before `@`. The number of aliases is set by the plan limit. Each alias has at most 20 destinations.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Domain ID. |
| `local` | body | `string` | Yes | Local part of the address (maximum 64 characters). |
| `targets` | body | `string[]` | Yes | Destination addresses. |

**Path parameters**

```json
{
  "id": "3"
}
```

**Example request**

```json
{
  "local": "info",
  "targets": [
    "sales@example.ir"
  ]
}
```

**Example response**

```json
{
  "id": "7",
  "local": "info",
  "address": "info@example.ir",
  "targets": [
    "sales@example.ir",
    "support@example.ir"
  ]
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 403 | `feature_disabled` | The email feature (or business email `email.hosted`) is not enabled for your account. |
| 404 | `not_found` | The domain was not found or does not belong to you. |
| 400 | `validation_error` | The input is invalid; each field's error is listed in `details`. |

</div>
</details>


<a id="email-update-alias"></a>
<details>
<summary><code>PATCH</code> <b>Edit alias destinations</b> — <code>/email/aliases/{id}</code></summary>

<div>

`PATCH /email/aliases/{id}`

Key scope: `email.manage` · Sandbox: No

Replaces the list of destinations of an alias.

The new list completely replaces the previous one.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Alias ID. |
| `targets` | body | `string[]` | Yes | Destination addresses. |

**Path parameters**

```json
{
  "id": "7"
}
```

**Example request**

```json
{
  "targets": [
    "support@example.ir"
  ]
}
```

**Example response**

```json
{
  "id": "7",
  "local": "info",
  "address": "info@example.ir",
  "targets": [
    "sales@example.ir",
    "support@example.ir"
  ]
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 403 | `feature_disabled` | The email feature (or business email `email.hosted`) is not enabled for your account. |
| 404 | `not_found` | The alias was not found or does not belong to you. |
| 400 | `validation_error` | The input is invalid; each field's error is listed in `details`. |

</div>
</details>


<a id="email-delete-alias"></a>
<details>
<summary><code>DELETE</code> <b>Delete alias</b> — <code>/email/aliases/{id}</code></summary>

<div>

`DELETE /email/aliases/{id}`

Key scope: `email.manage` · Sandbox: No

Deletes the alias.

Subsequent mail to that address is rejected (unless catch-all is on).

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Alias ID. |

**Path parameters**

```json
{
  "id": "7"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 403 | `feature_disabled` | The email feature (or business email `email.hosted`) is not enabled for your account. |
| 404 | `not_found` | The alias was not found or does not belong to you. |

</div>
</details>


<a id="email-list-contacts"></a>
<details>
<summary><code>GET</code> <b>List contacts</b> — <code>/email/contacts</code></summary>

<div>

`GET /email/contacts`

Key scope: `email.read` · Sandbox: No

Email contacts with search and group filter.

Contacts are autocompleted while composing a message, and unknown senders are also added after their first message.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `q` | query | `string` | No | Search in name and address. |
| `group` | query | `string` | No | Group name. |
| `blocked` | query | `boolean` | No | Blocked only. |

**Query parameters**

```json
{
  "q": "علی"
}
```

**Example response**

```json
[
  {
    "id": "31",
    "email": "ali@example.com",
    "name": "علی رضایی",
    "company": "نمونه",
    "phone": "09120000000",
    "note": null,
    "groups": [
      "مشتری"
    ],
    "isBlocked": false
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


<a id="email-add-contact"></a>
<details>
<summary><code>POST</code> <b>Add contacts</b> — <code>/email/contacts</code></summary>

<div>

`POST /email/contacts`

Key scope: `email.manage` · Sandbox: No

Creates a new contact.

A duplicate address returns an error.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `email` | body | `string` | Yes | Email address. |
| `name` | body | `string` | No | Name. |
| `company` | body | `string` | No | Company. |
| `phone` | body | `string` | No | Phone. |
| `note` | body | `string` | No | Note (maximum 500 characters). |
| `groups` | body | `string[]` | No | Groups (maximum 10). |
| `isBlocked` | body | `boolean` | No | Blocked; mail from this sender goes to spam. |

**Example request**

```json
{
  "email": "ali@example.com",
  "name": "علی رضایی",
  "groups": [
    "مشتری"
  ]
}
```

**Example response**

```json
{
  "id": "31",
  "email": "ali@example.com",
  "name": "علی رضایی",
  "company": "نمونه",
  "phone": "09120000000",
  "note": null,
  "groups": [
    "مشتری"
  ],
  "isBlocked": false
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 400 | `validation_error` | The input is invalid; each field's error is listed in `details`. |

</div>
</details>


<a id="email-update-contact"></a>
<details>
<summary><code>PATCH</code> <b>Edit contact</b> — <code>/email/contacts/{id}</code></summary>

<div>

`PATCH /email/contacts/{id}`

Key scope: `email.manage` · Sandbox: No

Only the fields you send are changed.

Blocking a contact is done with `isBlocked: true`.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Contact ID. |
| `email` | body | `string` | No | Email address. |
| `name` | body | `string` | No | Name. |
| `company` | body | `string` | No | Company. |
| `phone` | body | `string` | No | Phone. |
| `note` | body | `string` | No | Note (maximum 500 characters). |
| `groups` | body | `string[]` | No | Groups (maximum 10). |
| `isBlocked` | body | `boolean` | No | Blocked; mail from this sender goes to spam. |

**Path parameters**

```json
{
  "id": "31"
}
```

**Example request**

```json
{
  "isBlocked": true
}
```

**Example response**

```json
{
  "id": "31",
  "email": "ali@example.com",
  "name": "علی رضایی",
  "company": "نمونه",
  "phone": "09120000000",
  "note": null,
  "groups": [
    "مشتری"
  ],
  "isBlocked": true
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The contact was not found or does not belong to you. |
| 400 | `validation_error` | The input is invalid; each field's error is listed in `details`. |

</div>
</details>


<a id="email-delete-contact"></a>
<details>
<summary><code>DELETE</code> <b>Delete contact</b> — <code>/email/contacts/{id}</code></summary>

<div>

`DELETE /email/contacts/{id}`

Key scope: `email.manage` · Sandbox: No

Deletes the contact.

Previous messages remain untouched.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Contact ID. |

**Path parameters**

```json
{
  "id": "31"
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


<a id="email-contacts-csv"></a>
<details>
<summary><code>GET</code> <b>Contacts CSV export</b> — <code>/email/contacts.csv</code></summary>

<div>

`GET /email/contacts.csv`

Key scope: `email.read` · Sandbox: No

All contacts as a CSV file.

The response is `text/csv` named `contacts.csv` and opens correctly in Persian Excel (UTF-8).

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |

</div>
</details>


<a id="email-import-contacts-csv"></a>
<details>
<summary><code>POST</code> <b>Import contacts from CSV</b> — <code>/email/contacts/import/csv</code></summary>

<div>

`POST /email/contacts/import/csv`

Key scope: `email.manage` · Sandbox: No

Reads CSV text and adds new contacts.

The `email`, `name`, `company`, `phone` and `groups` columns are supported, and the first column is the address. Invalid or duplicate rows are rejected and counted in the response. Limit: 10 requests per minute.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `text` | body | `string` | Yes | CSV file content. |

**Example request**

```json
{
  "text": "email,name\nali@example.com,علی\n"
}
```

**Example response**

```json
{
  "added": 1,
  "skipped": 0
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 400 | `validation_error` | The input is invalid; each field's error is listed in `details`. |
| 429 | `rate_limited` | The request limit has been exceeded; try again after a few seconds. |

</div>
</details>


<a id="email-import-contacts-vcard"></a>
<details>
<summary><code>POST</code> <b>Import contacts from vCard</b> — <code>/email/contacts/import/vcard</code></summary>

<div>

`POST /email/contacts/import/vcard`

Key scope: `email.manage` · Sandbox: No

Reads a vCard (‎.vcf) file and adds the contacts.

Contact exports from phones and Gmail can be passed directly. Limit: 10 requests per minute.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `text` | body | `string` | Yes | vCard file content. |

**Example request**

```json
{
  "text": "BEGIN:VCARD\nVERSION:3.0\nFN:علی رضایی\nEMAIL:ali@example.com\nEND:VCARD"
}
```

**Example response**

```json
{
  "added": 1,
  "skipped": 0
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 400 | `validation_error` | The input is invalid; each field's error is listed in `details`. |
| 429 | `rate_limited` | The request limit has been exceeded; try again after a few seconds. |

</div>
</details>


<a id="email-list-labels"></a>
<details>
<summary><code>GET</code> <b>List labels</b> — <code>/email/labels</code></summary>

<div>

`GET /email/labels`

Key scope: `email.read` · Sandbox: No

Your labels.

Applied to messages with `POST /email/messages/actions` and `action: label`.

**Example response**

```json
[
  {
    "id": "5",
    "name": "مالی",
    "color": "#FF3300"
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


<a id="email-add-label"></a>
<details>
<summary><code>POST</code> <b>Create label</b> — <code>/email/labels</code></summary>

<div>

`POST /email/labels`

Key scope: `email.manage` · Sandbox: No

A new label.

`color` is in `#RRGGBB` form.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `name` | body | `string` | Yes | Name (maximum 60 characters). |
| `color` | body | `string` | No | Color such as `#FF3300`. |

**Example request**

```json
{
  "name": "مالی",
  "color": "#FF3300"
}
```

**Example response**

```json
{
  "id": "5",
  "name": "مالی",
  "color": "#FF3300"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 400 | `validation_error` | The input is invalid; each field's error is listed in `details`. |

</div>
</details>


<a id="email-update-label"></a>
<details>
<summary><code>PATCH</code> <b>Edit label</b> — <code>/email/labels/{id}</code></summary>

<div>

`PATCH /email/labels/{id}`

Key scope: `email.manage` · Sandbox: No

Label name or color.

A successful response is `204`.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Label ID. |
| `name` | body | `string` | No | Name. |
| `color` | body | `string` | No | Color. |

**Path parameters**

```json
{
  "id": "5"
}
```

**Example request**

```json
{
  "name": "حسابداری"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The label was not found or does not belong to you. |
| 400 | `validation_error` | The input is invalid; each field's error is listed in `details`. |

</div>
</details>


<a id="email-delete-label"></a>
<details>
<summary><code>DELETE</code> <b>Delete label</b> — <code>/email/labels/{id}</code></summary>

<div>

`DELETE /email/labels/{id}`

Key scope: `email.manage` · Sandbox: No

Removes the label from all messages.

The messages themselves are not deleted.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Label ID. |

**Path parameters**

```json
{
  "id": "5"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The label was not found or does not belong to you. |

</div>
</details>


<a id="email-list-rules"></a>
<details>
<summary><code>GET</code> <b>List rules</b> — <code>/email/rules</code></summary>

<div>

`GET /email/rules`

Key scope: `email.read` · Sandbox: No

Automatic processing rules for incoming mail.

Rules run on incoming mail in `sort` order until a `stop` action is reached.

**Example response**

```json
[
  {
    "id": "2",
    "name": "صورت‌حساب‌ها",
    "mailboxId": null,
    "matchAll": true,
    "conditions": [
      {
        "field": "from",
        "op": "contains",
        "value": "billing@"
      }
    ],
    "actions": [
      {
        "type": "label",
        "labelId": "5"
      },
      {
        "type": "markRead"
      }
    ],
    "sort": 0,
    "enabled": true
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


<a id="email-add-rule"></a>
<details>
<summary><code>POST</code> <b>Create rule</b> — <code>/email/rules</code></summary>

<div>

`POST /email/rules`

Key scope: `email.manage` · Sandbox: No

A new rule for incoming messages.

Example: any message whose sender contains `billing@` gets the label "Finance" and is marked as read. Automatic forwarding is done only to verified addresses.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `name` | body | `string` | Yes | Rule name. |
| `mailboxId` | body | `string \| null` | No | A single mailbox; null means all. |
| `matchAll` | body | `boolean` | No | true means all conditions (AND), false means any (OR). Default true. |
| `conditions` | body | `object[]` | Yes | `{field, op, value?}`; field: from, to, subject, body, hasAttachment, category; op: contains, equals, startsWith, endsWith, not_contains, is_true (maximum 10). |
| `actions` | body | `object[]` | Yes | One of: `{type:"move",folder}`, `{type:"label",labelId}`, `markRead`, `star`, `{type:"forward",to}`, `{type:"category",category}`, `stop` (maximum 10). |
| `sort` | body | `number` | No | Execution order; lower runs first. |
| `enabled` | body | `boolean` | No | Active or inactive. |

**Example request**

```json
{
  "name": "صورت‌حساب‌ها",
  "matchAll": true,
  "conditions": [
    {
      "field": "from",
      "op": "contains",
      "value": "billing@"
    }
  ],
  "actions": [
    {
      "type": "label",
      "labelId": "5"
    },
    {
      "type": "markRead"
    }
  ]
}
```

**Example response**

```json
{
  "id": "2",
  "name": "صورت‌حساب‌ها",
  "mailboxId": null,
  "matchAll": true,
  "conditions": [
    {
      "field": "from",
      "op": "contains",
      "value": "billing@"
    }
  ],
  "actions": [
    {
      "type": "label",
      "labelId": "5"
    },
    {
      "type": "markRead"
    }
  ],
  "sort": 0,
  "enabled": true
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 400 | `validation_error` | The input is invalid; each field's error is listed in `details`. |

</div>
</details>


<a id="email-update-rule"></a>
<details>
<summary><code>PATCH</code> <b>Edit rule</b> — <code>/email/rules/{id}</code></summary>

<div>

`PATCH /email/rules/{id}`

Key scope: `email.manage` · Sandbox: No

Only the fields you send are changed.

A successful response is `204`.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Rule ID. |
| `name` | body | `string` | No | Rule name. |
| `mailboxId` | body | `string \| null` | No | A single mailbox; null means all. |
| `matchAll` | body | `boolean` | No | true means all conditions (AND), false means any (OR). Default true. |
| `conditions` | body | `object[]` | No | `{field, op, value?}`; field: from, to, subject, body, hasAttachment, category; op: contains, equals, startsWith, endsWith, not_contains, is_true (maximum 10). |
| `actions` | body | `object[]` | No | One of: `{type:"move",folder}`, `{type:"label",labelId}`, `markRead`, `star`, `{type:"forward",to}`, `{type:"category",category}`, `stop` (maximum 10). |
| `sort` | body | `number` | No | Execution order; lower runs first. |
| `enabled` | body | `boolean` | No | Active or inactive. |

**Path parameters**

```json
{
  "id": "2"
}
```

**Example request**

```json
{
  "enabled": false
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The rule was not found or does not belong to you. |
| 400 | `validation_error` | The input is invalid; each field's error is listed in `details`. |

</div>
</details>


<a id="email-delete-rule"></a>
<details>
<summary><code>DELETE</code> <b>Delete rule</b> — <code>/email/rules/{id}</code></summary>

<div>

`DELETE /email/rules/{id}`

Key scope: `email.manage` · Sandbox: No

Deletes the rule.

Previously processed messages are not changed.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Rule ID. |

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
| 404 | `not_found` | The rule was not found or does not belong to you. |

</div>
</details>


<a id="email-list-templates"></a>
<details>
<summary><code>GET</code> <b>List templates</b> — <code>/email/templates</code></summary>

<div>

`GET /email/templates`

Key scope: `email.read` · Sandbox: No

Saved sending templates.

Used with `template: {name, variables}` in `POST /email/send`.

**Example response**

```json
[
  {
    "id": "8",
    "name": "welcome",
    "subject": "خوش آمدید {{name}}",
    "html": "<p>سلام {{name}}</p>",
    "text": null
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


<a id="email-delete-template"></a>
<details>
<summary><code>DELETE</code> <b>Delete template</b> — <code>/email/templates/{id}</code></summary>

<div>

`DELETE /email/templates/{id}`

Key scope: `email.manage` · Sandbox: No

Deletes the template.

Sends that reference this name after deletion receive a `template_not_found` error.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Template ID. |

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
| 404 | `not_found` | The template was not found or does not belong to you. |

</div>
</details>


<a id="email-list-suppressions"></a>
<details>
<summary><code>GET</code> <b>Suppression list</b> — <code>/email/suppressions</code></summary>

<div>

`GET /email/suppressions`

Key scope: `email.read` · Sandbox: No

Addresses that are not sent to.

Addresses are added automatically after a hard bounce, complaint or unsubscribe (`reason`), and can also be added manually with `POST /email/suppressions` (`manual`). The latest 500 entries are returned. Sends to these addresses are removed from the recipients.

**Example response**

```json
[
  {
    "id": "40",
    "address": "old@example.com",
    "reason": "bounce",
    "createdAt": "2026-10-02T09:00:00.000Z"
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


<a id="email-remove-suppression"></a>
<details>
<summary><code>DELETE</code> <b>Remove from the suppression list</b> — <code>/email/suppressions</code></summary>

<div>

`DELETE /email/suppressions`

Key scope: `email.manage` · Sandbox: No

Allows an address again.

Do this only when you are sure the address problem has been resolved; repeatedly sending to a bouncing address lowers your domain's reputation.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `address` | query | `string` | Yes | Email address. |

**Query parameters**

```json
{
  "address": "old@example.com"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |

</div>
</details>


<a id="email-list-otp-relays"></a>
<details>
<summary><code>GET</code> <b>List verification code relays</b> — <code>/email/otp-relays</code></summary>

<div>

`GET /email/otp-relays`

Key scope: `email.read` · Sandbox: No

Rules that forward a verification code received by email to SMS, Bale or Telegram.

The destination must be confirmed with a verification code (`verified`) so that nobody's code goes to someone else's number.

**Example response**

```json
[
  {
    "id": "3",
    "channel": "sms",
    "target": "09120000000",
    "mailbox": "login@example.ir",
    "senderContains": "github",
    "label": "کد گیت‌هاب",
    "enabled": true,
    "verified": true,
    "sentTotal": 12,
    "lastSentAt": "2026-10-23T18:00:00.000Z",
    "lastError": null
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


<a id="email-add-otp-relay"></a>
<details>
<summary><code>POST</code> <b>Create verification code relay</b> — <code>/email/otp-relays</code></summary>

<div>

`POST /email/otp-relays`

Key scope: `email.manage` · Sandbox: No

Automatically sends an OTP code detected in the mailbox to the destination of your choice.

After creation, a 6-digit code is sent to the destination; confirm it with `POST /email/otp-relays/{id}/verify`. `mailbox` and `senderContains` limit the scope of the relay. `channel` is one of `sms`, `bale` or `telegram`.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `channel` | body | `string` | Yes | Destination channel. |
| `target` | body | `string` | Yes | Mobile number or chat ID. |
| `mailbox` | body | `string` | No | This mailbox only. |
| `senderContains` | body | `string` | No | Only a sender whose address contains this text. |
| `label` | body | `string` | No | Display label. |

**Example request**

```json
{
  "channel": "sms",
  "target": "09120000000",
  "senderContains": "github"
}
```

**Example response**

```json
{
  "id": "3",
  "channel": "sms",
  "target": "09120000000",
  "mailbox": "login@example.ir",
  "senderContains": "github",
  "label": "کد گیت‌هاب",
  "enabled": false,
  "verified": false,
  "sentTotal": 12,
  "lastSentAt": "2026-10-23T18:00:00.000Z",
  "lastError": null
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 400 | `validation_error` | The input is invalid; each field's error is listed in `details`. |

</div>
</details>


<a id="email-verify-otp-relay"></a>
<details>
<summary><code>POST</code> <b>Verify relay destination</b> — <code>/email/otp-relays/{id}/verify</code></summary>

<div>

`POST /email/otp-relays/{id}/verify`

Key scope: `email.manage` · Sandbox: No

Confirms the 6-digit code received at the destination.

Limit: 10 requests per minute. A successful response is `204`.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Relay ID. |
| `code` | body | `string` | Yes | 6-digit code. |

**Path parameters**

```json
{
  "id": "3"
}
```

**Example request**

```json
{
  "code": "482913"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The relay was not found or does not belong to you. |
| 400 | `validation_error` | The input is invalid; each field's error is listed in `details`. |
| 429 | `rate_limited` | The request limit has been exceeded; try again after a few seconds. |

</div>
</details>


<a id="email-resend-otp-relay"></a>
<details>
<summary><code>POST</code> <b>Resend destination verification code</b> — <code>/email/otp-relays/{id}/resend</code></summary>

<div>

`POST /email/otp-relays/{id}/resend`

Key scope: `email.manage` · Sandbox: No

Sends the destination verification code again.

Limit: 5 requests per minute. A successful response is `204`.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Relay ID. |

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
| 404 | `not_found` | The relay was not found or does not belong to you. |
| 429 | `rate_limited` | The request limit has been exceeded; try again after a few seconds. |

</div>
</details>


<a id="email-test-otp-relay"></a>
<details>
<summary><code>POST</code> <b>Test send</b> — <code>/email/otp-relays/{id}/test</code></summary>

<div>

`POST /email/otp-relays/{id}/test`

Key scope: `email.manage` · Sandbox: No

Sends a sample code to the destination so you can try the route.

Only for a verified destination. If sending to the destination fails, `ok: false` is returned with the error text in `error`. Limit: 5 requests per minute.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Relay ID. |

**Path parameters**

```json
{
  "id": "3"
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
| 404 | `not_found` | The relay was not found or does not belong to you. |
| 429 | `rate_limited` | The request limit has been exceeded; try again after a few seconds. |

</div>
</details>


<a id="email-toggle-otp-relay"></a>
<details>
<summary><code>PATCH</code> <b>Turn a relay on or off</b> — <code>/email/otp-relays/{id}</code></summary>

<div>

`PATCH /email/otp-relays/{id}`

Key scope: `email.manage` · Sandbox: No

Enables or disables the relay without deleting it.

A successful response is `204`.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Relay ID. |
| `enabled` | body | `boolean` | Yes | Active or inactive. |

**Path parameters**

```json
{
  "id": "3"
}
```

**Example request**

```json
{
  "enabled": false
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 404 | `not_found` | The relay was not found or does not belong to you. |

</div>
</details>


<a id="email-delete-otp-relay"></a>
<details>
<summary><code>DELETE</code> <b>Delete relay</b> — <code>/email/otp-relays/{id}</code></summary>

<div>

`DELETE /email/otp-relays/{id}`

Key scope: `email.manage` · Sandbox: No

Deletes the relay.

A successful response is `204`.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Relay ID. |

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
| 404 | `not_found` | The relay was not found or does not belong to you. |

</div>
</details>


<a id="email-sender-icon"></a>
<details>
<summary><code>GET</code> <b>Sender icon</b> — <code>/email/sender-icon/{domain}</code></summary>

<div>

`GET /email/sender-icon/{domain}`

Key scope: `email.read` · Sandbox: No

Symbol image of the sender's domain for display in the mailbox.

The response is a binary image (not JSON), and for domains without an icon a default symbol is returned. Limit: 300 requests per minute.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `domain` | path | `string` | Yes | Domain, for example `example.com`. |

**Path parameters**

```json
{
  "domain": "example.com"
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |

</div>
</details>
