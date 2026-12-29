<div align="center">

<a href="https://irnoti.com"><img src="assets/hero-fa.png" alt="IRNoti: یک API برای پیامک، کد تأیید، تماس، ایمیل، پوش، ربات و هوش مصنوعی" width="100%"></a>

<a href="README.md">English</a> · <b>پارسی</b> · <a href="README.ar.md">العربية</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.ru.md">Русский</a>

</div>

<div align="center" dir="rtl">

<a href="https://irnoti.com">وب‌سایت</a>&nbsp; | &nbsp;<a href="https://irnoti.com/docs">مستندات</a>&nbsp; | &nbsp;<a href="https://irnoti.com/panel/api-keys">دریافت کلید API</a>&nbsp; | &nbsp;<a href="https://irnoti.com/mcp-server">سرور MCP</a>&nbsp; | &nbsp;<a href="mailto:support@irnoti.com">پشتیبانی</a>

</div>

<div align="center">

<b><a href="docs/fa/README.md">📚 مستندات کامل در همین مخزن، دسته‌بندی‌شده</a></b> &nbsp;|&nbsp; <b><a href="docs/fa/trust.md">🔒 اعتماد و امنیت داده</a></b>

</div>

<div dir="rtl">

**IRNoti** (ایران ناتیفیکیشن) پلتفرم ارتباطی کسب‌وکارها و توسعه‌دهندگان ایرانی است. کد تأیید بفرستید، مرکز تماس راه بیندازید، ایمیل سازمانی بسازید، به کاربران اپ اعلان بدهید یا از مدل‌های هوش مصنوعی استفاده کنید؛ همه با یک API و یک پنل.

## چه چیزهایی می‌توانید بسازید

| سرویس | امکانات |
|---|---|
| **پیامک** | ارسال تکی، انبوه و زمان‌بندی‌شده، پترن تأییدشده، گزارش تحویل، لینک کوتاه قابل‌ردیابی و دفترچه تلفن |
| **کد تأیید (OTP)** | نشست تأیید آماده با ارسال دوباره، وضعیت و آمار، به‌علاوهٔ خواندن کد با تماس صوتی |
| **تماس و VoIP** | تماس با یک کلیک، منوی صوتی (IVR)، گروه زنگ، کنترل تماس زنده، ضبط و رونویسی، کمپین تماس، حساب SIP و طراحی دیداری مسیر تماس |
| **ایمیل** | ایمیل تراکنشی، صندوق سازمانی روی دامنهٔ خودتان، قالب، اسپم‌سنج پیش از ارسال و رویدادهای تحویل |
| **پوش نوتیفیکیشن** | پوش اندروید، iOS و وب با تاپیک، تگ، اتوماسیون و آمار کلیک |
| **ربات** | ربات فروشگاهی تلگرام و بله با محصول، سفارش، پیام همگانی و کد تأیید |
| **هوش مصنوعی** | گفتگو، ساخت تصویر و ویدئو، تبدیل گفتار به متن و متن به گفتار، Embedding، Rerank و پایش محتوا |

## شروع سریع

در [پنل](https://irnoti.com/panel/api-keys) یک کلید بسازید. با کلید سندباکس (<code dir="ltr">irn_test_…</code>) شروع کنید؛ رایگان است و پیام واقعی نمی‌فرستد.

</div>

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

<div dir="rtl">

برای ارسال واقعی، کلید <code dir="ltr">irn_live_…</code> بگذارید، خط `sandbox` را بردارید و کیف پول را شارژ کنید. مرجع کامل در [irnoti.com/docs](https://irnoti.com/docs) است.

## اجزا چطور به هم وصل می‌شوند

<img src="assets/flow-fa.png" alt="محصول شما از راه SDK، REST، MCP یا وردپرس به یک کلید API در IRNoti وصل می‌شود و به پیامک، تماس، ایمیل، پوش، ربات و هوش مصنوعی می‌رسد. وب‌هوک امضاشده نتیجه را برمی‌گرداند." width="100%">

## SDKها

هر SDK کامل، همهٔ API را پوشش می‌دهد: **۳۱۸ عملیات در ۲۵ بخش**. همه متن‌باز و با مجوز MIT هستند.

| پلتفرم | نصب | بسته |
|---|---|---|
| [Node.js / TypeScript](https://github.com/irnoti/node-sdk) | `npm install irnoti` | <a href="https://www.npmjs.com/package/irnoti"><img src="https://img.shields.io/npm/v/irnoti?style=flat-square&color=FF3300&label=npm" alt="npm"></a> |
| [Python](https://github.com/irnoti/python-sdk) | `pip install irnoti-sdk` | <a href="https://pypi.org/project/irnoti-sdk/"><img src="https://img.shields.io/pypi/v/irnoti-sdk?style=flat-square&color=FF3300&label=PyPI" alt="PyPI"></a> |
| [PHP](https://github.com/irnoti/php-sdk) | `composer require irnoti/sdk` | <a href="https://packagist.org/packages/irnoti/sdk"><img src="https://img.shields.io/packagist/v/irnoti/sdk?style=flat-square&color=FF3300&label=Packagist" alt="Packagist"></a> |
| [Laravel](https://github.com/irnoti/laravel-sdk) | `composer require irnoti/laravel` | <a href="https://packagist.org/packages/irnoti/laravel"><img src="https://img.shields.io/packagist/v/irnoti/laravel?style=flat-square&color=FF3300&label=Packagist" alt="Packagist"></a> |
| [Go](https://github.com/irnoti/go-sdk) | `go get github.com/irnoti/go-sdk` | <a href="https://pkg.go.dev/github.com/irnoti/go-sdk"><img src="https://img.shields.io/github/v/tag/irnoti/go-sdk?style=flat-square&color=FF3300&label=Go" alt="Go"></a> |
| [&lrm;.NET](https://github.com/irnoti/dotnet-sdk) | `dotnet add package Irnoti.Sdk` | <a href="https://www.nuget.org/packages/Irnoti.Sdk"><img src="https://img.shields.io/nuget/v/Irnoti.Sdk?style=flat-square&color=FF3300&label=NuGet" alt="NuGet"></a> |
| [Rust](https://github.com/irnoti/rust-sdk) | `cargo add irnoti` | <a href="https://crates.io/crates/irnoti"><img src="https://img.shields.io/crates/v/irnoti?style=flat-square&color=FF3300&label=crates.io" alt="crates.io"></a> |

**SDK پوش موبایل:** [اندروید](https://github.com/irnoti/andriod-sdk) (Kotlin و Java، اندروید ۶ به بالا) و [iOS](https://github.com/irnoti/ios-sdk) (با Swift Package Manager، نسخهٔ ۱۵ به بالا).

فقط پیامک لازم دارید؟ بسته‌های کوچک‌تری برای پنل پیامک هست: [Node.js](https://github.com/irnoti/node-sms-panel-api) · [Python](https://github.com/irnoti/python-sms-panel-api) · [PHP](https://github.com/irnoti/php-sms-panel-api) · [Laravel](https://github.com/irnoti/laravel-sms-panel-api) · [Go](https://github.com/irnoti/go-sms-panel-api) · [&lrm;.NET](https://github.com/irnoti/dotnet-sms-panel-api) · [Rust](https://github.com/irnoti/rust-sms-panel-api)

## استفاده از IRNoti در دستیار هوش مصنوعی

با [سرور MCP](https://github.com/irnoti/mcp) ما، Claude، Cursor، VS Code و هر ابزار سازگار با MCP می‌تواند موجودی را ببیند، هزینهٔ پیام را برآورد کند، پیامک بفرستد و در مستندات بگردد. چیزی نصب نمی‌کنید. برای نمونه در Claude Code:

</div>

```bash
claude mcp add --transport http irnoti https://irnoti.com/mcp --header "Authorization: Bearer YOUR_API_KEY"
```

<div dir="rtl">

هزینهٔ ارسال واقعی با تعرفهٔ معمول حساب شما حساب می‌شود. اگر فقط مستندات را می‌خواهید، بدون ورود از `https://irnoti.com/mcp/public` استفاده کنید.

## افزونه‌ها و ابزارهای روی سرور شما

| پروژه | کاربرد |
|---|---|
| [**وردپرس و ووکامرس**](https://github.com/irnoti/wordpress-irnoti-service) | پیامک خودکار سفارش، ورود پیامکی، همگام‌سازی ربات فروشگاهی، ایمیل، ویجت چت، ابزار سئو با هوش مصنوعی و تلفن مرورگری |
| [**ایجنت Asterisk**](https://github.com/irnoti/asterisk-agent) | سرور Asterisk، FreePBX یا Issabel شما را بدون باز کردن پورت ورودی به IRNoti وصل می‌کند |
| [**سرور ایمیل**](https://github.com/irnoti/mail-server) | نصب Postfix، Dovecot و Rspamd روی اوبونتو با یک دستور و اتصال به پنل IRNoti |

## آمادهٔ محیط واقعی

- **هزینه را از قبل بدانید:** `quote` پیش از ارسال، قیمت دقیق را برمی‌گرداند.
- **با خیال راحت دوباره تلاش کنید:** ارسال دوباره با همان کلید idempotency هرگز پیام تکراری نمی‌فرستد.
- **به وب‌هوک اعتماد کنید:** هر رویداد با HMAC-SHA256 امضا می‌شود و SDK امضا را برایتان بررسی می‌کند.
- **دسترسی هر کلید را محدود کنید:** به هر کلید فقط دسترسی‌های لازم را بدهید و آن را به IPهای مجاز محدود کنید.
- **به چند مشتری سرویس بدهید:** از یک نمونهٔ SDK برای کلید هر مشتری یک کلاینت مستقل بسازید.

## پشتیبانی و امنیت

- پرسش و پشتیبانی: [support@irnoti.com](mailto:support@irnoti.com)
- گزارش خصوصی آسیب‌پذیری: [security@irnoti.com](mailto:security@irnoti.com)
- خطای SDK: در مخزن همان SDK یک issue باز کنید

</div>

<div align="center" dir="rtl">
<br>
<a href="https://irnoti.com"><img src="assets/logo.png" alt="IRNoti" width="40"></a>
<br>
<sub>ساخته‌شده برای توسعه‌دهندگان ایران. <a href="https://irnoti.com">irnoti.com</a></sub>
</div>
