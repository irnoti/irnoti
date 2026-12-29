<div align="center">

<a href="https://irnoti.com"><img src="assets/hero-ar.png" alt="IRNoti: واجهة API واحدة للرسائل ورموز التحقق والمكالمات والبريد والإشعارات والروبوتات والذكاء الاصطناعي" width="100%"></a>

<a href="README.md">English</a> · <a href="README.fa.md">پارسی</a> · <b>العربية</b> · <a href="README.tr.md">Türkçe</a> · <a href="README.ru.md">Русский</a>

</div>

<div align="center" dir="rtl">

<a href="https://irnoti.com">الموقع</a>&nbsp; | &nbsp;<a href="https://irnoti.com/docs">التوثيق</a>&nbsp; | &nbsp;<a href="https://irnoti.com/panel/api-keys">احصل على مفتاح API</a>&nbsp; | &nbsp;<a href="https://irnoti.com/mcp-server">خادم MCP</a>&nbsp; | &nbsp;<a href="mailto:support@irnoti.com">الدعم</a>

</div>

<div align="center">

<b><a href="docs/ar/README.md">📚 المستندات الكاملة في هذا المستودع حسب الفئة</a></b> &nbsp;|&nbsp; <b><a href="docs/ar/trust.md">🔒 الثقة وأمن البيانات</a></b>

</div>

<div dir="rtl">

**IRNoti** (Iran Notification) منصة اتصالات للشركات والمطورين في إيران. أرسل رمز تحقق، أو شغّل مركز اتصال، أو استضف بريد شركتك، أو أرسل إشعارات لمستخدمي تطبيقك، أو استخدم نماذج الذكاء الاصطناعي، وكل ذلك عبر واجهة API واحدة ولوحة تحكم واحدة.

## ما الذي يمكنك بناؤه

| الخدمة | ما تحصل عليه |
|---|---|
| **رسائل SMS** | إرسال فردي وجماعي ومجدول، وقوالب معتمدة، وتقارير تسليم، وروابط قصيرة قابلة للتتبع، ودفتر هاتف |
| **التحقق برمز OTP** | جلسات تحقق جاهزة مع إعادة الإرسال والحالة والإحصاءات، إضافة إلى قراءة الرمز بمكالمة صوتية |
| **المكالمات وVoIP** | الاتصال بنقرة، وقوائم IVR، ومجموعات الرنين، والتحكم المباشر بالمكالمات، والتسجيل والتفريغ النصي، وحملات الاتصال، وحسابات SIP، ومصمم مرئي لمسار المكالمة |
| **البريد الإلكتروني** | بريد المعاملات، وصناديق بريد للشركة على نطاقك، وقوالب، وفحص للبريد المزعج قبل الإرسال، وأحداث التسليم |
| **الإشعارات الفورية** | إشعارات أندرويد وiOS والويب مع المواضيع والوسوم والأتمتة وإحصاءات النقر |
| **الروبوتات** | روبوتات متاجر على Telegram وBale مع المنتجات والطلبات والرسائل الجماعية ورموز التحقق |
| **الذكاء الاصطناعي** | المحادثة، وتوليد الصور والفيديو، وتحويل الكلام إلى نص والنص إلى كلام، والتضمينات، وإعادة الترتيب، والإشراف على المحتوى |

## البدء السريع

أنشئ مفتاحًا من [لوحة التحكم](https://irnoti.com/panel/api-keys). ابدأ بمفتاح تجريبي (<code dir="ltr">irn_test_…</code>)، فهو مجاني ولا يرسل رسائل حقيقية.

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

للإرسال الفعلي، استخدم مفتاح <code dir="ltr">irn_live_…</code> واحذف خط `sandbox` واشحن محفظتك. المرجع الكامل على [irnoti.com/docs](https://irnoti.com/docs).

## كيف تترابط الأجزاء

<img src="assets/flow-ar.png" alt="يتصل منتجك عبر SDK أو REST أو MCP أو ووردبريس بمفتاح API واحد في IRNoti يصل إلى الرسائل والمكالمات والبريد والإشعارات والروبوتات والذكاء الاصطناعي، وتعيد webhooks الموقّعة النتائج." width="100%">

## حزم SDK

تغطي كل حزمة SDK كاملة الواجهة بأكملها: **318 عملية في 25 موردًا**. وكلها مفتوحة المصدر برخصة MIT.

| المنصة | التثبيت | الحزمة |
|---|---|---|
| [Node.js / TypeScript](https://github.com/irnoti/node-sdk) | `npm install irnoti` | <a href="https://www.npmjs.com/package/irnoti"><img src="https://img.shields.io/npm/v/irnoti?style=flat-square&color=FF3300&label=npm" alt="npm"></a> |
| [Python](https://github.com/irnoti/python-sdk) | `pip install irnoti-sdk` | <a href="https://pypi.org/project/irnoti-sdk/"><img src="https://img.shields.io/pypi/v/irnoti-sdk?style=flat-square&color=FF3300&label=PyPI" alt="PyPI"></a> |
| [PHP](https://github.com/irnoti/php-sdk) | `composer require irnoti/sdk` | <a href="https://packagist.org/packages/irnoti/sdk"><img src="https://img.shields.io/packagist/v/irnoti/sdk?style=flat-square&color=FF3300&label=Packagist" alt="Packagist"></a> |
| [Laravel](https://github.com/irnoti/laravel-sdk) | `composer require irnoti/laravel` | <a href="https://packagist.org/packages/irnoti/laravel"><img src="https://img.shields.io/packagist/v/irnoti/laravel?style=flat-square&color=FF3300&label=Packagist" alt="Packagist"></a> |
| [Go](https://github.com/irnoti/go-sdk) | `go get github.com/irnoti/go-sdk` | <a href="https://pkg.go.dev/github.com/irnoti/go-sdk"><img src="https://img.shields.io/github/v/tag/irnoti/go-sdk?style=flat-square&color=FF3300&label=Go" alt="Go"></a> |
| [&lrm;.NET](https://github.com/irnoti/dotnet-sdk) | `dotnet add package Irnoti.Sdk` | <a href="https://www.nuget.org/packages/Irnoti.Sdk"><img src="https://img.shields.io/nuget/v/Irnoti.Sdk?style=flat-square&color=FF3300&label=NuGet" alt="NuGet"></a> |
| [Rust](https://github.com/irnoti/rust-sdk) | `cargo add irnoti` | <a href="https://crates.io/crates/irnoti"><img src="https://img.shields.io/crates/v/irnoti?style=flat-square&color=FF3300&label=crates.io" alt="crates.io"></a> |

**حزم إشعارات الجوال:** [أندرويد](https://github.com/irnoti/andriod-sdk) (Kotlin وJava، أندرويد 6.0 فأحدث) و[iOS](https://github.com/irnoti/ios-sdk) (عبر Swift Package Manager، الإصدار 15 فأحدث).

تحتاج إلى SMS فقط؟ توجد حزم أصغر للوحة الرسائل: [Node.js](https://github.com/irnoti/node-sms-panel-api) · [Python](https://github.com/irnoti/python-sms-panel-api) · [PHP](https://github.com/irnoti/php-sms-panel-api) · [Laravel](https://github.com/irnoti/laravel-sms-panel-api) · [Go](https://github.com/irnoti/go-sms-panel-api) · [&lrm;.NET](https://github.com/irnoti/dotnet-sms-panel-api) · [Rust](https://github.com/irnoti/rust-sms-panel-api)

## استخدم IRNoti من مساعدك الذكي

يتيح [خادم MCP](https://github.com/irnoti/mcp) المستضاف لدينا لأدوات Claude وCursor وVS Code وغيرها من عملاء MCP معرفة رصيدك وتقدير تكلفة الرسالة وإرسال SMS والبحث في التوثيق. لا يلزم تثبيت أي شيء. مثال في Claude Code:

</div>

```bash
claude mcp add --transport http irnoti https://irnoti.com/mcp --header "Authorization: Bearer YOUR_API_KEY"
```

<div dir="rtl">

تُحتسب الرسائل الفعلية بأسعار حسابك المعتادة. لتصفح التوثيق فقط دون تسجيل الدخول، استخدم `https://irnoti.com/mcp/public`.

## الإضافات والأدوات على خادمك

| المشروع | وظيفته |
|---|---|
| [**ووردبريس وووكومرس**](https://github.com/irnoti/wordpress-irnoti-service) | رسائل SMS للطلبات، وتسجيل الدخول برسالة، ومزامنة روبوت المتجر، والبريد، وأداة الدردشة، وأدوات SEO بالذكاء الاصطناعي، وهاتف في المتصفح |
| [**وكيل Asterisk**](https://github.com/irnoti/asterisk-agent) | يربط خادم Asterisk أو FreePBX أو Issabel الخاص بك بمنصة IRNoti دون فتح منفذ وارد |
| [**خادم البريد**](https://github.com/irnoti/mail-server) | إعداد Postfix وDovecot وRspamd على Ubuntu بأمر واحد وربطه بلوحة IRNoti |

## جاهز لبيئة الإنتاج

- **اعرف السعر أولًا:** يعيد `quote` التكلفة الدقيقة قبل إرسال أي شيء.
- **أعد المحاولة بأمان:** تكرار الإرسال بمفتاح idempotency نفسه لا يرسل الرسالة مرتين.
- **ثق بأحداث webhook:** كل حدث موقّع بخوارزمية HMAC-SHA256، وتتحقق حزم SDK من التوقيع نيابةً عنك.
- **قيّد كل مفتاح:** امنح كل مفتاح الصلاحيات التي يحتاجها فقط، واحصره في عناوين IP مسموح بها.
- **اخدم عملاء متعددين:** أنشئ عميلًا مستقلًا لمفتاح كل زبون من نسخة SDK واحدة.

## المساعدة والأمان

- الأسئلة والدعم: [support@irnoti.com](mailto:support@irnoti.com)
- الإبلاغ عن ثغرة بشكل خاص: [security@irnoti.com](mailto:security@irnoti.com)
- خلل في حزمة SDK: افتح issue في مستودع تلك الحزمة

</div>

<div align="center" dir="rtl">
<br>
<a href="https://irnoti.com"><img src="assets/logo.png" alt="IRNoti" width="40"></a>
<br>
<sub>صُنع للمطورين في إيران. <a href="https://irnoti.com">irnoti.com</a></sub>
</div>
