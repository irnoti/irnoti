# فهرست کامل خدمات و امکانات

[← همهٔ دسته‌ها](README.md) · **پارسی** · [English](../en/catalog.md) · [العربية](../ar/catalog.md) · [Türkçe](../tr/catalog.md) · [Русский](../ru/catalog.md)

<div dir="rtl">

روی هر مورد بزنید تا باز شود.

</div>

<a id="platform-catalog"></a>
<details>
<summary>📘 <b>فهرست کامل خدمات آی‌آر‌نوتی و دسترسی API هر کدام</b></summary>

<div dir="rtl">

این صفحه نقشه کامل پلتفرم است: هر خدمت، کار شما با آن از طریق API و دامنه (scope) کلید لازم. جزئیات هر مسیر در گروه مربوطه همین مرجع است.

## ۱. پیامک
| امکان | مسیرها | scope |
|---|---|---|
| ارسال عادی، زمان‌بندی، تدریجی | `POST /sms/send` | `sms.send` |
| ارسال تضمین‌شده (SOS) | `POST /sms/sos` | `sms.send` |
| ارسال پترن (OTP و قالب) | `POST /sms/pattern` | `sms.send` |
| برآورد هزینه | `POST /sms/quote` | `sms.read` |
| لغو/توقف/ادامه دسته، فهرست زمان‌بندی‌ها | `/sms/batches/{id}/…`، `GET /sms/scheduled` | `sms.send` / `sms.read` |
| پیگیری پیام‌ها و استعلام فوری | `GET /sms/messages`، `POST /sms/messages/{id}/check` | `sms.read` |
| خطوط | `GET /sms/lines` | `sms.read` |
| لینک کوتاه ردیابی‌شده + آزمون A/B | `/link-tracker/*` | `sms.send` / `sms.read` |
| ارسال هدفمند از بانک شماره | `/number-banks/*` | `sms.send` / `sms.read` |
| پیامک سازمانی (بسته پروژه) | `/project-sms/*` | `project.sms.send` / `project.sms.read` |
| دفترچه تلفن (گروه، مخاطب، درون‌ریزی) | `/phonebook/*` | `phonebook.read` / `phonebook.write` |

## ۲. پیام‌رسان‌ها و ربات
- **بروکر تلگرام/بله:** `/broker/bots/*` (scope `broker.read|write|request`) — توکن ربات خود را ثبت کنید و هر متد Bot API را از طریق آی‌آر‌نوتی صدا بزنید؛ مرجع کامل در سرویس‌های «API ربات تلگرام» و «API بازوی بله».
- **ربات‌ساز:** `/botbuilder/*` (scope `bot.read|send`) — ربات‌های آماده معرفی/فروشگاهی؛ ارسال پیام و کد تأیید از ربات، مشترکین، مشتریان و سفارش‌ها.
- **SDK پوش (اپ و وب):** `/sdk-apps/*` (scope `broker.read|write`) — ساخت اپ، دستگاه‌ها، ارسال پوش با بخش‌بندی/زمان‌بندی/A/B، اتوماسیون رویدادمحور، فرم و فید.

## ۳. ایمیل
دامنه، صندوق، ارسال و دریافت، قالب، قانون، برچسب، مخاطبین، فهرست ممنوعه و بازارسال OTP — `/email/*` (scope `email.send|read|manage`).

## ۴. صدا و تماس
- **تبدیل متن به گفتار:** `GET|POST /tts/say` (scope `tts.say`).
- **تماس و VoIP:** تماس خروجی، OTP صوتی، مسیر ورودی، گروه زنگ، IVR، شرط زمانی، داخلی، سافت‌فون SIP، تماس زنده/کنفرانس، کمپین تماس، تأیید تلفنی، ضبط و پیام صوتی، گزارش، مسدودی، بوم طراحی مسیر، اعلان تماس — `/voip/*` و `/voice-confirm` (scope `sms.send|read`).

## ۵. هوش مصنوعی و ویدئو
- **سازگار با OpenAI:** `/ai/models`، `/ai/balance`، `/ai/chat/completions`، `/ai/images/generations`، `/ai/embeddings`، `/ai/moderations`، `/ai/audio/transcriptions` (scope `ai.read|chat|image|embed|moderate|stt`).
- **ویدئو:** `/video/*` (scope `video.read|create`).

## ۶. هویت و تأیید
تأیید شماره/کد یک‌بارمصرف با پیامک، ربات یا پوش: `/verify/*` (scope `verify.read|send`).

## ۷. سفارش سرویس‌ها و مالی
- سفارش پیامک منطقه‌ای، هدفمند، پیام‌رسان، صوتی و بین‌المللی: `/services/*`.
- کیف پول: `GET /wallet`، `GET /wallet/transactions` (scope `wallet.read`).

## ۸. فقط از طریق پنل (بدون کلید API)
کارت ویزیت الکترونیکی، فروشگاه و بازارگاه، استودیوی هوش مصنوعی (تصویر/صدا/دوبلاژ/تدوین)، اتوماسیون و گردش‌کار، USSD، خریدِ خط و شماره، احراز هویت (KYC)، تیکت، نمایندگی و تنظیمات برند. این بخش‌ها تا زمانی که در این مرجع مسیر نداشته باشند فقط از پنل در دسترس‌اند.

## نکات مشترک
- احراز هویت: `Authorization: Bearer irn_…`؛ کلید آزمایشی (sandbox) هزینه‌ای ندارد.
- پول همه‌جا ریال و رشته عددی است؛ تاریخ‌ها UTC با قالب ISO 8601.
- ارسال‌ها ناهم‌زمان‌اند و با `Idempotency-Key` تکرارپذیر.
- کلید پروژه فقط به سرویس‌های پروژه‌ای (`broker.*`، `bot.*`، `project.sms.*`) دسترسی دارد.


</div>
</details>


<a id="site-uptime-monitoring"></a>
<details>
<summary>📘 <b>مانیتورینگ قطعی سایت</b></summary>

<div dir="rtl">

مسیر: استودیو ایجنت → مانیتورینگ قطعی، برای سایت با مالکیت تأییدشده.

انواع پایش: سایت، عبارت، API، پورت، کار زمان‌بندی‌شده (Cron).

| پلن | تعداد پایش | کوتاه‌ترین بازه | تاریخچه | هشدار ایمیل | پیامک در ماه |
|---|---|---|---|---|---|
| مالک رایگان | ۱ (صفحه اصلی) | ۳۰ دقیقه | ۷ روز | دارد | — |
| پلن حرفه‌ای رتبه | ۱۰ | ۵ دقیقه | ۹۰ روز | دارد | ۳۰ |
| VIP | ۵۰ | ۱ دقیقه | ۳۶۵ روز | دارد | ۱۵۰ |

کانال‌های حرفه‌ای و VIP: ایمیل، تلگرام، بله، پیامک، وب‌هوک امضاشده؛ و صفحه وضعیت عمومی `/rank/status/<نشانی>`.

**گزارش ماهانه SLA** (پلن حرفه‌ای و VIP): برای هر پایش در ماه شمسی، درصد در دسترس بودن، شمار و مدت قطعی‌ها و میانگین پاسخ؛ با خروجی CSV و ایمیل ماهانه اختیاری (پیش‌فرض خاموش).

مدیر می‌تواند این عددها را تغییر دهد.

</div>
</details>


<a id="services-compare"></a>
<details>
<summary>📘 <b>معرفی همه خدمات و مقایسه با نمونه‌های خارجی</b></summary>

<div dir="rtl">

صفحه معرفی همه خدمات و مقایسه با نمونه‌های خارجی: [irnoti.com/compare](https://irnoti.com/compare)

برای هر محصول: `/compare/<نام>`، مثلاً [/compare/gtmetrix](https://irnoti.com/compare/gtmetrix) و [/compare/uptimerobot](https://irnoti.com/compare/uptimerobot).

</div>
</details>


<a id="ssl-check"></a>
<details>
<summary>📘 <b>آزمون رایگان SSL/TLS</b></summary>

<div dir="rtl">

نشانی: [irnoti.com/tools/ssl-check](https://irnoti.com/tools/ssl-check)

- نسخه‌های TLS 1.0 تا 1.3
- رمزنگاری‌های پذیرفته‌شده TLS 1.2
- گواهی و HSTS
- نمره A+ تا F با راه‌حل

آسیب‌پذیری‌های خاص TLS و شبیه‌سازی مرورگرها را ندارد.

</div>
</details>


<a id="booking-calendar"></a>
<details>
<summary>📘 <b>تقویم نوبت‌دهی (ICS)</b></summary>

<div dir="rtl">

مالک از «تنظیمات صفحه» یک نشانی خصوصی تقویم (ICS) می‌سازد و آن را در تقویم گوگل، Outlook یا گوشی با گزینه «با نشانی» اضافه می‌کند. نوبت‌ها خودکار در تقویم می‌آیند و زمان به‌روزشدن با برنامه تقویم است.

- این نشانی نام و موبایل مشتری‌ها را دارد و فقط یک بار نمایش داده می‌شود.
- مشتری در صفحه نوبت خود گزینه «افزودن به تقویم گوشی» دارد.
- ارتباط یک‌طرفه است: ساعت‌های پر تقویم مالک خوانده نمی‌شود.

</div>
</details>


<a id="studio-cloudflare"></a>
<details>
<summary>📘 <b>اتصال Cloudflare در استودیو ایجنت</b></summary>

<div dir="rtl">

مسیر: استودیو ایجنت → Cloudflare (پلن حرفه‌ای رتبه).

مالک سایتِ تأییدشده توکن API خودش را وارد می‌کند. دسترسی‌های توکن:

- فقط خواندن: Zone، Zone Settings، DNS و Analytics
- اختیاری: Cache Purge

امکانات: تنظیمات مهم همراه راه‌حل، رکوردهای DNS، آمار ۷ روزه و پاک‌کردن کش. توکن به‌صورت رمزنگاری‌شده نگه داشته می‌شود.

</div>
</details>


<a id="site-crawl-extraction"></a>
<details>
<summary>📘 <b>استخراج دلخواه در خزش کل سایت</b></summary>

<div dir="rtl">

در خزش کل سایت، با «استخراج دلخواه» (پلن حرفه‌ای) تا ۵ ستون از هر صفحه برداشت می‌شود:

- متن بین دو نشانه
- مقدار تگ متا
- شمار تکرار یک عبارت

نتیجه در خزش بعدی به‌صورت جدول و خروجی CSV در دسترس است. XPath و regex ندارد.

</div>
</details>
