<div align="center">

<a href="https://irnoti.com"><img src="assets/hero-en.png" alt="IRNoti: one API for SMS, OTP, voice, email, push, bots and AI" width="100%"></a>

<b>English</b> · <a href="README.fa.md">پارسی</a> · <a href="README.ar.md">العربية</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.ru.md">Русский</a>

</div>

<div align="center">

<a href="https://irnoti.com">Website</a>&nbsp; | &nbsp;<a href="https://irnoti.com/docs">Documentation</a>&nbsp; | &nbsp;<a href="https://irnoti.com/panel/api-keys">Get an API key</a>&nbsp; | &nbsp;<a href="https://irnoti.com/mcp-server">MCP server</a>&nbsp; | &nbsp;<a href="mailto:support@irnoti.com">Support</a>

</div>

<div align="center">

<b><a href="docs/en/README.md">📚 Full documentation in this repository, by category</a></b> &nbsp;|&nbsp; <b><a href="docs/en/trust.md">🔒 Trust and data security</a></b>

</div>

**IRNoti** (Iran Notification) is a communication platform for businesses and developers in Iran. Send a verification code, run a call center, host company email, notify app users or call an AI model, all through one API and one panel.

## What you can build

| Service | What you get |
|---|---|
| **SMS** | Single, bulk and scheduled sending, approved templates (patterns), delivery reports, tracked short links and a phonebook |
| **OTP verification** | Ready-made verification sessions with resend, status and statistics, plus codes read out by voice call |
| **Voice and VoIP** | Click-to-call, IVR menus, ring groups, live call control, recording and transcription, call campaigns, SIP accounts and a visual call-flow builder |
| **Email** | Transactional email, company mailboxes on your own domain, templates, a pre-send spam check and delivery events |
| **Push notifications** | Android, iOS and web push with topics, tags, automations and click analytics |
| **Bots** | Telegram and Bale shop bots with products, orders, broadcasts and verification codes |
| **AI** | Chat, images, video, speech to text, text to speech, embeddings, reranking and moderation |

## Quick start

Create a key in the [panel](https://irnoti.com/panel/api-keys). Start with a sandbox key (`irn_test_…`): it is free and sends no real messages.

<details open>
<summary><b>cURL</b></summary>

```bash
curl -X POST https://api.irnoti.com/v1/sms/send \
  -H "Authorization: Bearer $IRNOTI_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: order-42" \
  -d '{"lineId":"sandbox","to":"09121234567","text":"Hello from IRNoti"}'
```

</details>

<details>
<summary><b>Node.js / TypeScript</b></summary>

```ts
// npm install irnoti
import { Irnoti } from 'irnoti';

const irnoti = new Irnoti({ apiKey: process.env.IRNOTI_API_KEY! });

await irnoti.sms.send({
  lineId: 'sandbox',
  to: '09121234567',
  text: 'Hello from IRNoti',
  idempotencyKey: 'order-42',
});
```

</details>

<details>
<summary><b>Python</b></summary>

```python
# pip install irnoti-sdk
import os
from irnoti import Irnoti

irnoti = Irnoti(api_key=os.environ["IRNOTI_API_KEY"])

irnoti.sms.send(
    line_id="sandbox",
    to="09121234567",
    text="Hello from IRNoti",
    idempotency_key="order-42",
)
```

</details>

<details>
<summary><b>PHP</b></summary>

```php
// composer require irnoti/sdk
$irnoti = new Irnoti\Client(getenv('IRNOTI_API_KEY'));

$irnoti->sms()->send([
    'lineId' => 'sandbox',
    'to' => '09121234567',
    'text' => 'Hello from IRNoti',
    'idempotencyKey' => 'order-42',
]);
```

</details>

<details>
<summary><b>Go</b></summary>

```go
// go get github.com/irnoti/go-sdk
c := irnoti.New(os.Getenv("IRNOTI_API_KEY"))

res, err := c.SMS.Send(ctx, &irnoti.SMSSendParams{
	LineID:         "sandbox",
	To:             "09121234567",
	Text:           "Hello from IRNoti",
	IdempotencyKey: "order-42",
})
```

</details>

Ready to go live? Switch to an `irn_live_…` key, remove the `sandbox` line and top up your wallet. The full reference is at [irnoti.com/docs](https://irnoti.com/docs).

## How it fits together

<img src="assets/flow-en.png" alt="Your product connects through SDKs, REST, MCP or WordPress to one IRNoti API key, which reaches SMS, voice, email, push, bots and AI. Signed webhooks report back." width="100%">

## SDKs

Each full SDK covers the whole API: **318 operations in 25 resources**. All are open source under the MIT license.

| Platform | Install | Package |
|---|---|---|
| [Node.js / TypeScript](https://github.com/irnoti/node-sdk) | `npm install irnoti` | <a href="https://www.npmjs.com/package/irnoti"><img src="https://img.shields.io/npm/v/irnoti?style=flat-square&color=FF3300&label=npm" alt="npm"></a> |
| [Python](https://github.com/irnoti/python-sdk) | `pip install irnoti-sdk` | <a href="https://pypi.org/project/irnoti-sdk/"><img src="https://img.shields.io/pypi/v/irnoti-sdk?style=flat-square&color=FF3300&label=PyPI" alt="PyPI"></a> |
| [PHP](https://github.com/irnoti/php-sdk) | `composer require irnoti/sdk` | <a href="https://packagist.org/packages/irnoti/sdk"><img src="https://img.shields.io/packagist/v/irnoti/sdk?style=flat-square&color=FF3300&label=Packagist" alt="Packagist"></a> |
| [Laravel](https://github.com/irnoti/laravel-sdk) | `composer require irnoti/laravel` | <a href="https://packagist.org/packages/irnoti/laravel"><img src="https://img.shields.io/packagist/v/irnoti/laravel?style=flat-square&color=FF3300&label=Packagist" alt="Packagist"></a> |
| [Go](https://github.com/irnoti/go-sdk) | `go get github.com/irnoti/go-sdk` | <a href="https://pkg.go.dev/github.com/irnoti/go-sdk"><img src="https://img.shields.io/github/v/tag/irnoti/go-sdk?style=flat-square&color=FF3300&label=Go" alt="Go"></a> |
| [.NET](https://github.com/irnoti/dotnet-sdk) | `dotnet add package Irnoti.Sdk` | <a href="https://www.nuget.org/packages/Irnoti.Sdk"><img src="https://img.shields.io/nuget/v/Irnoti.Sdk?style=flat-square&color=FF3300&label=NuGet" alt="NuGet"></a> |
| [Rust](https://github.com/irnoti/rust-sdk) | `cargo add irnoti` | <a href="https://crates.io/crates/irnoti"><img src="https://img.shields.io/crates/v/irnoti?style=flat-square&color=FF3300&label=crates.io" alt="crates.io"></a> |

**Mobile push SDKs:** [Android](https://github.com/irnoti/andriod-sdk) (Kotlin and Java, Android 6.0+) and [iOS](https://github.com/irnoti/ios-sdk) (Swift Package Manager, iOS 15+).

Only need SMS? There are smaller packages for the SMS panel: [Node.js](https://github.com/irnoti/node-sms-panel-api) · [Python](https://github.com/irnoti/python-sms-panel-api) · [PHP](https://github.com/irnoti/php-sms-panel-api) · [Laravel](https://github.com/irnoti/laravel-sms-panel-api) · [Go](https://github.com/irnoti/go-sms-panel-api) · [.NET](https://github.com/irnoti/dotnet-sms-panel-api) · [Rust](https://github.com/irnoti/rust-sms-panel-api)

## Use IRNoti from your AI assistant

Our hosted [MCP server](https://github.com/irnoti/mcp) lets Claude, Cursor, VS Code and other MCP clients check your balance, price a message, send SMS and look up the docs. There is nothing to install. In Claude Code, for example:

```bash
claude mcp add --transport http irnoti https://irnoti.com/mcp --header "Authorization: Bearer YOUR_API_KEY"
```

Real sends are charged at your usual rates. To browse only the documentation without signing in, use `https://irnoti.com/mcp/public`.

## Plugins and self-hosted tools

| Project | What it does |
|---|---|
| [**WordPress and WooCommerce**](https://github.com/irnoti/wordpress-irnoti-service) | Order SMS rules, SMS login, shop bot sync, email, chat widget, AI SEO tools and a browser softphone |
| [**Asterisk agent**](https://github.com/irnoti/asterisk-agent) | Connects your own Asterisk, FreePBX or Issabel server to IRNoti without opening an inbound port |
| [**Mail server**](https://github.com/irnoti/mail-server) | One-command Postfix, Dovecot and Rspamd setup on Ubuntu, connected to the IRNoti panel |

## Made for production

- **Know the price first:** `quote` returns the exact cost before anything is sent.
- **Retry safely:** Repeating a send with the same idempotency key never sends it twice.
- **Trust your webhooks:** Every event is signed with HMAC-SHA256, and the SDKs verify it for you.
- **Limit each key:** Give every key only the scopes it needs, and restrict it to an IP allow-list.
- **Serve many customers:** Create an independent client per customer key from a single SDK instance.

## Help and security

- Questions and support: [support@irnoti.com](mailto:support@irnoti.com)
- Report a vulnerability privately: [security@irnoti.com](mailto:security@irnoti.com)
- Bugs in an SDK: open an issue in that SDK's repository

<div align="center">
<br>
<a href="https://irnoti.com"><img src="assets/logo.png" alt="IRNoti" width="40"></a>
<br>
<sub>Made for developers in Iran. <a href="https://irnoti.com">irnoti.com</a></sub>
</div>
