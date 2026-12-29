# Trust and data security

[← All categories](README.md) · [پارسی](../fa/trust.md) · **English** · [العربية](../ar/trust.md) · [Türkçe](../tr/trust.md) · [Русский](../ru/trust.md)

<div>

Click an item to open it.

</div>

<a id="trust-data-retention"></a>
<details>
<summary>📘 <b>Data retention</b></summary>

<div>

A summary of how IRNoti keeps and protects data. The full, authoritative text is in the [Trust Center](https://irnoti.com/trust-center) (Persian).

These are the system defaults. Some can be changed by the system administrator, a reseller or the user.

- VoIP call recordings and voicemail: 90 days
- Site assistant chats (signed-in user): 30 days, configurable up to 365
- AI operator chat transcripts: 30 days; the owner sets 0 to 365 days
- Widget visitor statistics: 90 days; the owner sets 30 days to one year
- Studio video and editing files, AI images, text-to-speech audio: 30 days
- Dubbing and market studio analyses: 90 days
- IVR audio: until you delete it
- Site uptime monitoring: check details 35 days, alerts 90 days, daily summaries and closed incidents 730 days
- App notification list: 14 days
- Technical error reports: 14 days if not reviewed, 7 days after closing

Studio files can be kept longer with purchased extra storage.

Message and recipient history, contacts, wallet and ledger transactions, invoices, identity documents and the audit log are not deleted automatically. They are kept while the account is active and afterwards as long as tax and communications law requires.

[Full text](https://irnoti.com/trust-center#data-retention)

</div>
</details>

<a id="trust-data-processing"></a>
<details>
<summary>📘 <b>Data processing</b></summary>

<div>

Data about the user's recipients and customers is processed to provide the requested service; obtaining recipient consent and informing visitors is the user's responsibility. Data is not sold and is sent only as far as needed to:

- Operators and communication providers: to send messages, calls and email
- Telegram and Bale: when their bot or notifications are turned on
- Payment gateway: when paying
- AI model provider (may be outside Iran): when AI features are used
- Google, Bing, Yandex, Cloudflare and social networks: only when you connect your own account
- Reseller: if you signed up through their domain
- Judicial and legal authorities: when legally required

Requests to some foreign services may pass through an intermediate server.

[Full text](https://irnoti.com/trust-center#data-processing)

</div>
</details>

<a id="trust-encryption"></a>
<details>
<summary>📘 <b>Encryption</b></summary>

<div>

- Website, panel and API: HTTPS. Not all telephony paths are encrypted.
- Identity documents, uploaded files, call recordings, email attachments, national ID number, TOTP and service secrets: AES-256-GCM
- API keys: only a hash is stored
- Message text, contacts and records have no field-level encryption
- End-to-end encryption is not claimed

[Full text](https://irnoti.com/trust-center#encryption)

</div>
</details>

<a id="trust-data-location"></a>
<details>
<summary>📘 <b>Data location</b></summary>

<div>

Main data is on the platform's own servers. Backups may be in S3-compatible cloud storage. Data goes only to the external recipients listed under "Data processing", and some of them are outside Iran.

[Full text](https://irnoti.com/trust-center#data-location)

</div>
</details>

<a id="trust-deletion"></a>
<details>
<summary>📘 <b>Deleting data</b></summary>

<div>

Users delete contacts, recordings and studio files themselves. There is no automatic button for full account deletion; request it from support using the account's mobile number or email. Data the law requires to be kept (such as financial records) is not deleted, and deleted data remains in backups until they expire.

[Full text](https://irnoti.com/trust-center#deletion)

</div>
</details>

<a id="trust-staff-access"></a>
<details>
<summary>📘 <b>Staff access</b></summary>

<div>

- Administrative access is role-based
- Staff with the required access can view customer account data, including message records, for support, abuse handling and legal requirements
- Server administrators have technical access to the infrastructure and database
- "View as user" is for senior administrators only, read-only, lasts 30 minutes and is logged
- Viewing identity documents and sensitive administrative actions are written to the audit log

[Full text](https://irnoti.com/trust-center#staff-access)

</div>
</details>

<a id="trust-backup"></a>
<details>
<summary>📘 <b>Backups</b></summary>

<div>

- Local: daily, kept for 14 days
- Off-server (S3): configurable schedule, 30 days by default and at least the last 3 copies
- Backup locking is possible (S3 Object Lock)

[Full text](https://irnoti.com/trust-center#backup)

</div>
</details>

<a id="trust-incident-response"></a>
<details>
<summary>📘 <b>Incident response</b></summary>

<div>

1. Detection
2. Assessment
3. Containment
4. Remediation and recovery
5. Notification: if customer data is involved, the customer is told without unnecessary delay
6. Lessons learned

[Full text](https://irnoti.com/trust-center#incident-response)

</div>
</details>

<a id="trust-legal"></a>
<details>
<summary>📘 <b>Privacy, terms and contact</b></summary>

<div>

- [Privacy policy](https://irnoti.com/privacy)
- [Terms of service](https://irnoti.com/terms)
- [Contact us](https://irnoti.com/contact)

</div>
</details>
