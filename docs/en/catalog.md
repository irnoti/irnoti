# Full list of services and features

[← All categories](README.md) · [پارسی](../fa/catalog.md) · **English** · [العربية](../ar/catalog.md) · [Türkçe](../tr/catalog.md) · [Русский](../ru/catalog.md)

<div>

Click an item to open it.

</div>

<a id="platform-catalog"></a>
<details>
<summary>📘 <b>Complete list of IRNoti services and their API access</b></summary>

<div>

This page is the full map of the platform: every service, what you can do with it through the API, and the key scope required. Details of each route are in the corresponding group of this reference.

## 1. SMS
| Feature | Routes | scope |
|---|---|---|
| Regular, scheduled and gradual sending | `POST /sms/send` | `sms.send` |
| Guaranteed delivery (SOS) | `POST /sms/sos` | `sms.send` |
| Template (pattern) sending (OTP and templates) | `POST /sms/pattern` | `sms.send` |
| Cost estimate | `POST /sms/quote` | `sms.read` |
| Cancel/pause/resume a batch, list scheduled sends | `/sms/batches/{id}/…`, `GET /sms/scheduled` | `sms.send` / `sms.read` |
| Message tracking and instant status check | `GET /sms/messages`, `POST /sms/messages/{id}/check` | `sms.read` |
| Lines | `GET /sms/lines` | `sms.read` |
| Tracked short links + A/B testing | `/link-tracker/*` | `sms.send` / `sms.read` |
| Targeted sending from number banks | `/number-banks/*` | `sms.send` / `sms.read` |
| Organizational SMS (project package) | `/project-sms/*` | `project.sms.send` / `project.sms.read` |
| Phonebook (groups, contacts, import) | `/phonebook/*` | `phonebook.read` / `phonebook.write` |

## 2. Messengers and bots
- **Telegram/Bale broker:** `/broker/bots/*` (scope `broker.read|write|request`) — register your bot token and call any Bot API method through IRNoti; the full reference is in the "Telegram Bot API" and "Bale Bot API" services.
- **Bot builder:** `/botbuilder/*` (scope `bot.read|send`) — ready-made showcase/store bots; send messages and verification codes from the bot, manage subscribers, customers and orders.
- **Push SDK (app and web):** `/sdk-apps/*` (scope `broker.read|write`) — create apps, manage devices, send push with segmentation/scheduling/A/B, event-driven automation, forms and feeds.

## 3. Email
Domains, mailboxes, sending and receiving, templates, rules, labels, contacts, suppression list and OTP resend — `/email/*` (scope `email.send|read|manage`).

## 4. Voice and calls
- **Text to speech:** `GET|POST /tts/say` (scope `tts.say`).
- **Calls and VoIP:** outbound calls, voice OTP, inbound routing, ring groups, IVR, time conditions, extensions, SIP softphone, live calls/conferences, call campaigns, phone verification, recordings and voicemail, reports, blocking, call-flow canvas, call notifications — `/voip/*` and `/voice-confirm` (scope `sms.send|read`).

## 5. AI and video
- **OpenAI-compatible:** `/ai/models`, `/ai/balance`, `/ai/chat/completions`, `/ai/images/generations`, `/ai/embeddings`, `/ai/moderations`, `/ai/audio/transcriptions` (scope `ai.read|chat|image|embed|moderate|stt`).
- **Video:** `/video/*` (scope `video.read|create`).

## 6. Identity and verification
Number verification/one-time codes by SMS, bot or push: `/verify/*` (scope `verify.read|send`).

## 7. Service orders and billing
- Orders for regional, targeted, messenger, voice and international SMS: `/services/*`.
- Wallet: `GET /wallet`, `GET /wallet/transactions` (scope `wallet.read`).

## 8. Panel only (no API key)
Electronic business card, shop and marketplace, AI studio (image/audio/dubbing/editing), automation and workflows, USSD, buying lines and numbers, identity verification (KYC), tickets, reseller program and brand settings. Until these areas have routes in this reference, they are available only from the panel.

## Common notes
- Authentication: `Authorization: Bearer irn_…`; a test (sandbox) key incurs no cost.
- On a live API key, the `sms.send`, `project.sms.send` and `verify.send` scopes are only for an active, identity-verified account; otherwise creating or using the key returns a 403 error with code `kyc_required`. Test (sandbox) keys and all other scopes do not require identity verification.
- Money is everywhere in rial as a numeric string; dates are UTC in ISO 8601 format.
- Sends are asynchronous and safely repeatable with `Idempotency-Key`.
- A project key has access only to project services (`broker.*`, `bot.*`, `project.sms.*`).

</div>
</details>
