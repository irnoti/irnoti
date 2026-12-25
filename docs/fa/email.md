# ایمیل

[← همهٔ دسته‌ها](README.md) · **فارسی** · [English](../en/email.md) · [العربية](../ar/email.md) · [Türkçe](../tr/email.md) · [Русский](../ru/email.md)

<div dir="rtl">

روی هر مورد بزنید تا باز شود.

</div>

<a id="email-quickstart"></a>
<details>
<summary>📘 <b>شروع سریع ایمیل</b></summary>

<div dir="rtl">

با این سرویس می‌توانید ایمیل سازمانی با دامنه خودتان داشته باشید، حساب‌های شخصی (Gmail و …) را در یک پنل ببینید و ایمیل تراکنشی را با API یا SMTP بفرستید. این صفحه کوتاه‌ترین مسیر تا اولین ایمیل است.

## ۱. بسته و دسترسی
در پنل از «ایمیل ← بسته، افزونه و اعتبار ارسال» یک اشتراک بگیرید (یا فقط بسته ارسال بخرید). بدون بسته می‌توانید حساب شخصی وصل کنید و بخوانید، ولی ارسال از API نیاز به بسته دارای `API` دارد. بسته‌ها و قیمت‌ها در صفحه عمومی `/email-plans` است.

## ۲. کلید API
در «کلیدهای API» کلیدی با دامنه‌های `email.send` و `email.read` بسازید. جزئیات در راهنمای «کلید API و دامنه‌های دسترسی».

## ۳. دامنه فرستنده
`from` باید صندوق خودتان یا نشانی‌ای از یک دامنه **تأییدشده** باشد. دامنه را با `POST /email/domains` اضافه کنید، رکوردهای DNS را بگذارید و با `POST /email/domains/{id}/check` تأیید بگیرید. راهنما: «راه‌اندازی دامنه و رکوردهای DNS».

## ۴. اولین ارسال
```bash
curl -X POST https://api.irnoti.com/v1/email/send \
  -H "Authorization: Bearer $API_KEY" -H "Content-Type: application/json" \
  -H "Idempotency-Key: order-1042" \
  -d '{"from":"noreply@example.ir","to":["customer@gmail.com"],"subject":"سفارش شما ثبت شد","html":"<p>سلام!</p>"}'
```
پاسخ `202` است: نامه در صف قرار گرفته. وضعیت نهایی را با `GET /email/outbound/{id}` یا وب‌هوک بگیرید.

## ۵. بعد از ارسال
- وب‌هوک تحویل و بازگشت: «وب‌هوک‌های ایمیل».
- فهرست ممنوعه: نشانی‌های بازگشتی خودکار حذف می‌شوند.
- ارسال با SMTP به‌جای REST: «درگاه SMTP و IMAP/POP3».

</div>
</details>


<a id="email-auth"></a>
<details>
<summary>📘 <b>کلید API و دامنه‌های دسترسی</b></summary>

<div dir="rtl">

درخواست‌های ایمیل مثل بقیه API با هدر `Authorization: Bearer irn_...` احراز می‌شوند. کلید فقط یک‌بار هنگام ساخت نمایش داده می‌شود.

## دامنه‌های دسترسی (scope)
| دامنه | اجازه می‌دهد |
|---|---|
| `email.send` | ارسال (`POST /email/send`) و لغو ارسال زمان‌بندی‌شده |
| `email.read` | خواندن نامه‌ها، فهرست صندوق‌ها و دامنه‌ها، گزارش‌ها، خواندن OTP، مخاطبین، قوانین |
| `email.manage` | ساخت و تغییر صندوق، دامنه، نام مستعار، قالب، فهرست ممنوعه، برچسب، قانون، مخاطب و بازارسال OTP |

برای سرویسی که فقط ایمیل می‌فرستد `email.send` کافی است؛ دامنه بیشتر از نیاز ندهید. کلید را می‌توان به IP مشخص محدود کرد.

## همان مسیرها در پنل
مسیرهای `/email/*` هم با نشست پنل و هم با کلید API کار می‌کنند. برای اینکه رمز به API نیفتد، این کارها **فقط در پنل** انجام می‌شود و کلید API آن‌ها را نمی‌پذیرد:
- اتصال حساب شخصی (`/email/external`) چون رمز حساب را می‌گیرد؛
- ساخت نام‌کاربری و رمز SMTP (`/email/smtp-credentials`)؛
- بارگذاری و دانلود پیوست در وب‌میل (`/email/attachments`)؛
- خرید، تمدید و تغییر بسته (`/email/billing/*`).

## ویژگی‌های وابسته به بسته
مسیرهای دامنه، صندوق سازمانی و نام مستعار به قابلیت «ایمیل سازمانی» نیاز دارند و ارسال با API یا SMTP به اینکه بسته شما آن‌ها را شامل شود. اگر نبود، خطای `403` با کد `feature_disabled`، `api_not_in_plan` یا `smtp_not_in_plan` می‌گیرید.

</div>
</details>


<a id="email-domain-setup"></a>
<details>
<summary>📘 <b>راه‌اندازی دامنه و رکوردهای DNS</b></summary>

<div dir="rtl">

برای ایمیل با دامنه خودتان باید مالکیت دامنه را ثابت کنید و رکوردهایی بگذارید که تحویل‌پذیری را تضمین می‌کند.

## مراحل
1. `POST /email/domains` با `name` و `mode`. حالت `hosted` یعنی هم ارسال و هم دریافت (صندوق سازمانی)؛ حالت `sending` فقط ارسال (ایمیل تراکنشی) و رکورد MX نمی‌خواهد.
2. `GET /email/domains/{id}` رکوردها را می‌دهد. هر رکورد `type`، `host`، `value` و `purpose` دارد.
3. رکوردها را در DNS دامنه بسازید.
4. `POST /email/domains/{id}/check` DNS را می‌پرسد و وضعیت هر رکورد را برمی‌گرداند. وقتی همه درست باشند `status` برابر `verified` می‌شود.

## رکوردها
| purpose | کار |
|---|---|
| `verify` | رکورد TXT اثبات مالکیت |
| `mx` | مسیر نامه ورودی (فقط `hosted`) |
| `spf` | اعلام اینکه کدام سرورها حق ارسال به نام دامنه را دارند |
| `dkim` | امضای رمزنگاری‌شده نامه‌ها؛ کلید عمومی از سرور می‌آید |
| `dmarc` | سیاست رفتار با نامه‌ای که در SPF یا DKIM رد می‌شود، و نشانی گزارش |

رکورد `dmarc` با سیاست `p=none` شروع می‌شود تا نامه قانونی شما قطع نشود. بعد از اینکه گزارش‌ها را دیدید و مطمئن شدید، آن را به `quarantine` یا `reject` سخت‌تر کنید.

## نکته‌ها
- انتشار DNS گاهی تا چند ساعت طول می‌کشد؛ خطا نیست. چند دقیقه بعد دوباره `check` بزنید.
- رکورد SPF دامنه باید **یکی** باشد. اگر از قبل SPF دارید، مکانیزم‌های ما را به همان رکورد اضافه کنید، نه رکورد دوم.
- تا دامنه `verified` نشده، ارسال با آن `from` خطای `domain_not_verified` می‌دهد.
- بعد از تأیید، صندوق با `POST /email/mailboxes` و نام مستعار با `POST /email/domains/{id}/aliases` بسازید. `PUT /email/domains/{id}/catch-all` همه نشانی‌های ناموجود را به یک صندوق می‌رساند.

</div>
</details>


<a id="email-smtp"></a>
<details>
<summary>📘 <b>درگاه SMTP و IMAP/POP3</b></summary>

<div dir="rtl">

اگر برنامه‌تان ایمیل را با SMTP می‌فرستد (وردپرس، Laravel، نرم‌افزارهای حسابداری)، نیازی به تغییر کد نیست.

## درگاه ارسال برنامه‌ها
`GET /email/info` میزبان و پورت را می‌دهد (`smtp.host`، `smtp.port`، `smtp.security`). نام کاربری و رمز SMTP را در پنل «ایمیل ← API و SMTP» با دکمه «ساخت اعتبار» بسازید؛ رمز فقط یک‌بار نمایش داده می‌شود و هر اعتبار را می‌توان جدا باطل کرد.

- نام کاربری به شکل `smtp_...` است و با کلید API فرق دارد.
- ارتباط باید با TLS (STARTTLS) باشد.
- نشانی `From` همان قواعد API را دارد: صندوق خودتان یا دامنه تأییدشده.
- نامه از همان صف، هزینه و محدودیت‌های API عبور می‌کند و وب‌هوک‌های یکسان می‌فرستد.
- بسته شما باید «درگاه SMTP» داشته باشد، وگرنه `smtp_not_in_plan`.

## خواندن صندوق در Outlook و موبایل
برای هر صندوق سازمانی `GET /email/mailboxes/{id}/settings` میزبان، پورت و نوع امنیت IMAP، POP3 و SMTP را می‌دهد. معمول است:

| پروتکل | پورت | امنیت |
|---|---|---|
| IMAP | ۹۹۳ | SSL/TLS |
| POP3 | ۹۹۵ | SSL/TLS |
| SMTP ارسال | ۵۸۷ | STARTTLS |

نام کاربری همان نشانی کامل صندوق است. رمز را اگر گم کردید با `POST /email/mailboxes/{id}/password` رمز تازه بگیرید.

</div>
</details>


<a id="email-webhooks"></a>
<details>
<summary>📘 <b>وب‌هوک‌های ایمیل</b></summary>

<div dir="rtl">

به‌جای پرسیدن مداوم وضعیت، رویدادها را به نشانی خودتان بگیرید. وب‌هوک را در پنل «کلیدهای API ← وب‌هوک‌ها» بسازید و رویدادهای `email.*` را انتخاب کنید. ساختار درخواست، هدرها و راه راستی‌آزمایی امضا در صفحه «وب‌هوک‌ها» آمده است؛ برای ایمیل هم عیناً همان است (`X-Irnoti-Event`، `X-Irnoti-Delivery` و `X-Irnoti-Signature`).

## رویدادها
| رویداد | زمان | فیلدهای `data` |
|---|---|---|
| `email.sent` | نامه به سرور مقصد تحویل داده شد | `id`، `messageId`، `from`، `to`، `subject` |
| `email.delivered` | تحویل به صندوق گیرنده تأیید شد | `id`، `from`، `recipient`، `subject`، `detail` |
| `email.bounced` | بازگشت (نشانی نامعتبر، صندوق پر، رد شدن) | همان بالا؛ دلیل در `detail` |
| `email.complained` | گیرنده آن را هرزنامه زد | همان بالا |
| `email.failed` | ارسال شکست خورد؛ هزینه برمی‌گردد | `id`، `from`، `to`، `subject`، `error` |
| `email.received` | نامه به یکی از صندوق‌های شما رسید | `id`، `mailbox`، `from`، `subject`، `category`، `snippet` |
| `email.otp` | در نامه دریافتی کد تأیید شناسایی شد | `id`، `mailbox`، `from`، `sender`، `code` |

`id` شناسه ارسال برای رویدادهای خروجی و شناسه نامه برای `email.received` و `email.otp` است.

## توصیه‌ها
- هر پاسخ `2xx` یعنی دریافت موفق؛ کار سنگین را بعد از پاسخ در صف خودتان انجام دهید.
- رویداد ممکن است دوبار برسد و ترتیبش تضمین نیست؛ با `X-Irnoti-Delivery` تکراری‌ها را حذف کنید.
- `email.bounced` و `email.complained` را حتماً پردازش کنید و آن کاربر را از فهرست خودتان بردارید. نشانی در فهرست ممنوعه ما هم ثبت می‌شود، ولی فهرست شما هم باید به‌روز باشد.

</div>
</details>


<a id="email-errors"></a>
<details>
<summary>📘 <b>خطاها و کدهای ایمیل</b></summary>

<div dir="rtl">

خطاها JSON هستند و فیلد `code` برای برنامه‌نویسی و `message` برای انسان است. خطای اعتبارسنجی `400` با `code: validation_error` است و خطای هر فیلد در `details` می‌آید.

## ارسال (`POST /email/send`)
| وضعیت | code | معنی |
|---|---|---|
| ۴۰۰ | `bad_from` | نشانی فرستنده معتبر نیست |
| ۴۰۰ | `bad_recipient` | نشانی یک گیرنده معتبر نیست |
| ۴۰۰ | `too_many_recipients` | از سقف گیرنده هر نامه (در بسته) بیشتر است |
| ۴۰۰ | `empty_mail` | موضوع و متن هر دو خالی است |
| ۴۰۰ | `bad_subject` | موضوع بیش از ۵۰۰ نویسه است یا خط‌شکن دارد |
| ۴۰۰ | `body_too_large` | متن نامه از سقف بزرگ‌تر است |
| ۴۰۰ | `bad_attachment` / `attachments_too_large` | پیوست نامعتبر یا بزرگ‌تر از سقف بسته |
| ۴۰۰ | `template_not_found` | قالب با آن نام وجود ندارد |
| ۴۰۳ | `sender_not_allowed` | `from` صندوق شما یا دامنه شما نیست |
| ۴۰۳ | `domain_not_verified` / `domain_suspended` | دامنه تأیید نشده یا تعلیق است |
| ۴۰۳ | `mailbox_inactive` | صندوق فعال نیست (مثلاً اشتراک منقضی شده) |
| ۴۰۳ | `api_not_in_plan` / `smtp_not_in_plan` | بسته شما این روش ارسال را ندارد |
| ۴۰۳ | `email_sending_blocked` | ارسال شما به‌دلیل نرخ بالای بازگشت/شکایت مسدود شده است؛ علت در پیام است |
| ۴۰۹ | `cannot_cancel` | فقط ارسال زمان‌بندی‌شده هنوز نرفته لغو می‌شود |
| ۴۲۲ | `all_suppressed` | همه گیرندگان در فهرست ممنوعه‌اند |
| ۴۲۹ | `rate_limited` | سقف درخواست؛ ارسال تا ۶۰۰ درخواست در دقیقه |

## عمومی
| وضعیت | code | معنی |
|---|---|---|
| ۴۰۱ | `unauthorized` | کلید نامعتبر یا منقضی |
| ۴۰۳ | `insufficient_scope` | کلید دامنه لازم را ندارد |
| ۴۰۳ | `feature_disabled` | قابلیت برای حساب شما فعال نیست |
| ۴۰۴ | `not_found` | منبع پیدا نشد یا مال شما نیست |

## ارسال امن در برابر خطا
از هدر `Idempotency-Key` استفاده کنید: اگر پاسخ را به‌دلیل قطعی شبکه ندیدید، همان درخواست را با همان کلید تکرار کنید. نه دوباره می‌فرستد و نه دوباره هزینه می‌گیرد؛ پاسخ با `duplicate: true` برمی‌گردد.

</div>
</details>


<a id="email-otp-guide"></a>
<details>
<summary>📘 <b>خواندن و بازارسال کد تأیید</b></summary>

<div dir="rtl">

سرویس کدهای تأیید (فارسی و انگلیسی) را در نامه‌های دریافتی شناسایی می‌کند، درشت نشان می‌دهد و از API هم در اختیار شما می‌گذارد.

## تست خودکار ورود
وقتی سرویس شما برای کاربر ایمیل کد می‌فرستد، تست E2E می‌تواند کد را بخواند:
```bash
# منتظر کد جدید می‌ماند (حداکثر timeout ثانیه) و همان را برمی‌گرداند
curl "https://api.irnoti.com/v1/email/otp/wait?mailboxId=12&timeout=30&sender=github" \
  -H "Authorization: Bearer $API_KEY"
```
- `since` را نگذارید تا کدهای یک دقیقه اخیر هم دیده شوند؛ برای تست مکرر، زمان شروع تست را بدهید تا کد قدیمی برنگردد.
- `sender` فقط کد نامه‌هایی را برمی‌گرداند که فرستنده‌شان با آن متن جور باشد.
- `timeout` از ۱ تا ۶۰ ثانیه؛ سقف ۳۰ درخواست در دقیقه.
- `GET /email/otp` آخرین کدها را بدون انتظار می‌دهد.
- بلافاصله پس از ارسال می‌توانید `POST /email/sync` بزنید تا نامه زودتر برسد.

پاسخ‌های OTP کش نمی‌شوند (`Cache-Control: private, no-store`).

## بازارسال به پیامک، بله و تلگرام
با `POST /email/otp-relays` می‌توانید هر کد تأییدی که به صندوق می‌رسد را خودکار به یک شماره موبایل یا گفتگوی بله/تلگرام بفرستید؛ مثلاً کد ورود حساب مشترک تیم را به موبایل مدیر. مقصد باید با کد ۶ رقمی تأیید شود (`verify`) تا کسی نتواند کد را به شماره دیگری سرازیر کند. با `senderContains` و `mailbox` دامنه را محدود کنید و با `test` مسیر را امتحان کنید.

</div>
</details>


<a id="email-external"></a>
<details>
<summary>📘 <b>اتصال Gmail و حساب شخصی</b></summary>

<div dir="rtl">

حساب‌های شخصی (Gmail، Yahoo، Outlook، iCloud و هر سرور IMAP/SMTP) را می‌توان در همان پنل خواند و از آن‌ها فرستاد.

## نحوه
در پنل «ایمیل ← صندوق‌ها و حساب‌های شخصی ← افزودن حساب». سرویس‌های معروف پیش‌تنظیم دارند (`GET /email/presets` فهرست و راهنمای هر کدام را می‌دهد)؛ برای سرور شخصی میزبان و پورت IMAP و SMTP را خودتان بدهید.

## رمز برنامه (App Password)
Gmail و بیشتر سرویس‌ها رمز اصلی حساب را برای برنامه‌های دیگر نمی‌پذیرند. در تنظیمات امنیت حساب، تأیید دومرحله‌ای را روشن کنید و یک «رمز برنامه» بسازید و همان را وارد کنید. اگر رمز برنامه باطل شود، صندوق `lastError` می‌گیرد و با `POST /email/external/{id}/password` از پنل رمز تازه می‌دهید.

## نکته‌ها
- رمز رمزنگاری‌شده ذخیره می‌شود و فقط برای اتصال به سرور خود شما استفاده می‌شود. اتصال حساب فقط از پنل ممکن است، نه با کلید API.
- تعداد حساب شخصی رایگان در بسته مشخص است (`freeExternal`)؛ بیشتر از آن افزونه می‌خواهد.
- حذف حساب فقط اتصال و نسخه ذخیره‌شده در IRNoti را پاک می‌کند، نه صندوق اصلی شما.

</div>
</details>


<a id="email-limits"></a>
<details>
<summary>📘 <b>محدودیت‌ها، هزینه و کیفیت ارسال</b></summary>

<div dir="rtl">

## هزینه
هر ایمیل به‌ازای هر گیرنده حساب می‌شود و به‌ترتیب از این منابع کم می‌شود:
1. سهمیه ماهانه اشتراک؛
2. بسته ارسال تعدادی (تا انقضا)؛
3. کیف پول، اگر «پرداخت به‌ازای ارسال» فعال باشد (قیمت هر ۱۰۰۰ ایمیل).

اگر نامه هرگز ارسال نشود (`failed` یا لغو شود) هزینه برمی‌گردد. `GET /email/me` سهمیه و مصرف را نشان می‌دهد و `billedVia` در پاسخ ارسال می‌گوید از کدام منبع کم شد.

## سقف‌ها
- حداکثر ۲۰ پیوست در هر نامه؛ مجموع پیوست‌ها طبق بسته (`attachmentMaxMb`).
- موضوع حداکثر ۵۰۰ نویسه؛ متن و HTML روی هم حداکثر ۵ میلیون نویسه.
- گیرندگان `to` و `cc` و `bcc` روی هم طبق بسته (پیش‌فرض ۵۰).
- ارسال روزانه طبق بسته (`dailySends`).
- `scheduledAt` تا یک سال آینده.
- ارسال تا ۶۰۰ درخواست در دقیقه.

## کیفیت ارسال
برای اینکه دامنه‌تان اعتبار خوبی داشته باشد:
- SPF، DKIM و DMARC را درست نگه دارید؛
- فقط به مخاطبانی بفرستید که موافق‌اند و در ایمیل تبلیغاتی لینک لغو عضویت (`List-Unsubscribe` در `headers`) بگذارید؛
- نشانی‌های بازگشتی را از فهرست خودتان حذف کنید؛
- از ارسال ناگهانی حجم بالا از دامنه تازه بپرهیزید.

نرخ بالای بازگشت یا شکایت ارسال را به‌صورت خودکار مسدود می‌کند (`email_sending_blocked`). `GET /email/report` نرخ‌های شما را نشان می‌دهد.

</div>
</details>


<a id="send-email"></a>
<details>
<summary><code>POST</code> <b>ارسال ایمیل</b> — <code>/email/send</code></summary>

<div dir="rtl">

`POST /email/send`

دامنهٔ کلید: `email.send` · سندباکس: خیر

ارسال ایمیل تراکنشی با متن/HTML، پیوست، قالب و زمان‌بندی.

نامه از صف عبور می‌کند و پاسخ `202` فوراً برمی‌گردد؛ وضعیت نهایی (ارسال، تحویل، بازگشت) را با `GET /email/outbound/{id}` یا وب‌هوک‌های `email.sent`، `email.delivered`، `email.bounced`، `email.complained` و `email.failed` دریافت کنید.

**فرستنده (`from`)** باید یکی از صندوق‌های شما یا نشانی‌ای از یکی از دامنه‌های **تأییدشده** شما باشد. **هزینه** به‌ترتیب از سهمیه ماهانه بسته، بسته ارسال و در پایان کیف پول (در صورت فعال بودن پرداخت به‌ازای ارسال) کم می‌شود و اگر نامه هرگز ارسال نشود برمی‌گردد. گیرندگانی که در فهرست ممنوعه (بازگشتی، شکایت، لغو اشتراک) باشند حذف می‌شوند؛ اگر همه حذف شوند خطای `422 all_suppressed` می‌گیرید.

با فیلد `template` می‌توانید به‌جای `subject/html/text` نام قالب و مقدار متغیرها را بدهید (`{{name}}` در قالب).

**فیلدهای پاسخ:** `id`، `status` (`queued|sent|failed`)، `recipients`، `billedVia` (`plan|pack|wallet|mixed`)، `cost` و `duplicate` (اگر همان `Idempotency-Key` قبلاً دیده شده باشد).

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `from` | body | `string` | بله | نشانی فرستنده (صندوق شما یا دامنه تأییدشده). |
| `fromName` | body | `string` | خیر | نام نمایشی فرستنده. |
| `to` | body | `string \| string[]` | بله | گیرنده(ها)؛ حداکثر به تعداد مجاز بسته (پیش‌فرض ۵۰ در کل to/cc/bcc). |
| `cc` | body | `string[]` | خیر | رونوشت. |
| `bcc` | body | `string[]` | خیر | رونوشت مخفی. |
| `replyTo` | body | `string` | خیر | نشانی پاسخ. |
| `subject` | body | `string` | خیر | موضوع (حداکثر ۵۰۰ نویسه). |
| `text` | body | `string` | خیر | متن ساده. |
| `html` | body | `string` | خیر | متن HTML؛ اگر `text` نباشد از روی آن ساخته می‌شود. |
| `attachments` | body | `object[]` | خیر | پیوست‌ها: `{filename, contentBase64, contentType?, cid?}` (حداکثر ۲۰ پیوست؛ مجموع طبق سقف بسته). با `cid` تصویر درون‌متنی می‌شود. |
| `headers` | body | `object` | خیر | سرایند دلخواه (حداکثر ۱۰)، مثل `List-Unsubscribe`. |
| `tags` | body | `string[]` | خیر | برچسب‌های آماری (حداکثر ۱۰). |
| `scheduledAt` | body | `string (ISO 8601)` | خیر | ارسال در آینده (تا یک سال). |
| `template` | body | `object` | خیر | `{name, variables}` برای استفاده از قالب ذخیره‌شده. |
| `Idempotency-Key` | header | `string` | خیر | کلید یکتا؛ تکرار درخواست نه دوباره می‌فرستد و نه دوباره هزینه می‌گیرد. |

**سرآیندها**

```json
{
  "Idempotency-Key": "order-1042"
}
```

**نمونهٔ درخواست**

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

**نمونهٔ پاسخ**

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

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 400 | `bad_recipient` | نشانی گیرنده معتبر نیست. |
| 402 | `email_no_credit` | سهمیه بسته، بسته ارسال و موجودی کیف پول برای این ارسال کافی نیست. |
| 403 | `sender_not_allowed` | فرستنده متعلق به شما نیست. |
| 403 | `domain_not_verified` | دامنه فرستنده هنوز تأیید نشده است. |
| 403 | `email_sending_blocked` | ارسال حساب به‌علت نرخ بازگشت/شکایت بالا مسدود شده است. |
| 422 | `all_suppressed` | همه گیرندگان در فهرست ممنوعه‌اند. |
| 429 | `daily_limit` | سقف ارسال روزانه بسته پر شده است. |
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `feature_disabled` | قابلیت ایمیل (یا دامنه دسترسی لازم) برای کلید/حساب شما فعال نیست. |

</div>
</details>


<a id="get-email-status"></a>
<details>
<summary><code>GET</code> <b>وضعیت و رویدادهای یک ایمیل</b> — <code>/email/outbound/{id}</code></summary>

<div dir="rtl">

`GET /email/outbound/{id}`

دامنهٔ کلید: `email.read` · سندباکس: خیر

وضعیت ارسال و خط زمانی رویدادها (ارسال، تحویل، بازگشت، شکایت).

فیلد `events` شامل `sent`، `delivered`، `bounced`، `complained` یا `failed` همراه با گیرنده و توضیح سرور مقصد است. وضعیت‌ها: `queued`، `sending`، `sent`، `delivered`، `bounced`، `failed`، `complained`، `canceled`.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه برگشتی از `POST /email/send`. |

**پارامترهای مسیر**

```json
{
  "id": "5012"
}
```

**نمونهٔ پاسخ**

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

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 404 | `not_found` | ایمیل پیدا نشد. |
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `feature_disabled` | قابلیت ایمیل (یا دامنه دسترسی لازم) برای کلید/حساب شما فعال نیست. |

</div>
</details>


<a id="list-email-outbound"></a>
<details>
<summary><code>GET</code> <b>فهرست ایمیل‌های ارسالی</b> — <code>/email/outbound</code></summary>

<div dir="rtl">

`GET /email/outbound`

دامنهٔ کلید: `email.read` · سندباکس: خیر

ارسال‌های شما با فیلتر وضعیت و جستجو؛ صفحه‌بندی با `before`.

پاسخ `{items, next}` است؛ `next` را به‌عنوان `before` بفرستید. خروجی CSV: `GET /email/outbound.csv`.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `status` | query | `string` | خیر | `queued\|sending\|sent\|delivered\|bounced\|failed\|complained\|canceled` |
| `source` | query | `string` | خیر | `panel\|api\|smtp\|system` |
| `q` | query | `string` | خیر | جستجو در موضوع و فرستنده. |
| `before` | query | `string` | خیر | شناسه برای صفحه بعد. |
| `limit` | query | `number` | خیر | تا ۲۰۰ (پیش‌فرض ۵۰). |

**پارامترهای پرس‌وجو**

```json
{
  "status": "bounced",
  "limit": "20"
}
```

**نمونهٔ پاسخ**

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

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `feature_disabled` | قابلیت ایمیل (یا دامنه دسترسی لازم) برای کلید/حساب شما فعال نیست. |

</div>
</details>


<a id="cancel-email"></a>
<details>
<summary><code>POST</code> <b>لغو ایمیل زمان‌بندی‌شده</b> — <code>/email/outbound/{id}/cancel</code></summary>

<div dir="rtl">

`POST /email/outbound/{id}/cancel`

دامنهٔ کلید: `email.send` · سندباکس: خیر

نامه زمان‌بندی‌شده هنوز ارسال‌نشده را لغو و هزینه را برمی‌گرداند.

فقط برای نامه‌های `queued` با `scheduledAt` در آینده؛ در غیر این صورت `409 cannot_cancel`.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه ایمیل. |

**پارامترهای مسیر**

```json
{
  "id": "5012"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 409 | `cannot_cancel` | نامه دیگر قابل لغو نیست. |
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `feature_disabled` | قابلیت ایمیل (یا دامنه دسترسی لازم) برای کلید/حساب شما فعال نیست. |

</div>
</details>


<a id="email-otp"></a>
<details>
<summary><code>GET</code> <b>آخرین کدهای تأیید در صندوق</b> — <code>/email/otp</code></summary>

<div dir="rtl">

`GET /email/otp`

دامنهٔ کلید: `email.read` · سندباکس: خیر

کدهای OTP که در نامه‌های رسیده شناسایی شده‌اند (جدیدترین اول).

کدها فارسی و انگلیسی شناسایی می‌شوند و فقط برای نامه‌های ۶ ساعت اخیر. با `since` فقط کدهای رسیده پس از آن زمان (زمان رسیدن به سامانه) را بگیرید.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `mailboxId` | query | `string` | خیر | فقط یک صندوق. |
| `since` | query | `string (ISO 8601)` | خیر | کدهای رسیده پس از این زمان. |
| `sender` | query | `string` | خیر | بخشی از نام یا نشانی فرستنده (مثلاً `github`). |
| `limit` | query | `number` | خیر | تا ۱۰۰. |

**پارامترهای پرس‌وجو**

```json
{
  "mailboxId": "12",
  "limit": "3"
}
```

**نمونهٔ پاسخ**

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

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `feature_disabled` | قابلیت ایمیل (یا دامنه دسترسی لازم) برای کلید/حساب شما فعال نیست. |

</div>
</details>


<a id="email-otp-wait"></a>
<details>
<summary><code>GET</code> <b>انتظار برای کد تأیید جدید</b> — <code>/email/otp/wait</code></summary>

<div dir="rtl">

`GET /email/otp/wait`

دامنهٔ کلید: `email.read` · سندباکس: خیر

تا رسیدن کد جدید (حداکثر ۶۰ ثانیه) صندوق را بررسی می‌کند؛ مناسب تست خودکار ورود.

هر ۱–۲ ثانیه صندوق همگام و جست‌وجو می‌شود تا کدی پس از `since` برسد. اگر در مهلت `timeout` نرسد `409 otp_timeout` برمی‌گردد.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `mailboxId` | query | `string` | بله | صندوقی که کد به آن می‌رسد. |
| `since` | query | `string (ISO 8601)` | خیر | پیش‌فرض: یک دقیقه پیش. |
| `sender` | query | `string` | خیر | فیلتر فرستنده. |
| `timeout` | query | `number` | خیر | ثانیه، ۱ تا ۶۰ (پیش‌فرض ۳۰). |

**پارامترهای پرس‌وجو**

```json
{
  "mailboxId": "12",
  "sender": "github",
  "timeout": "30"
}
```

**نمونهٔ پاسخ**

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

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 409 | `otp_timeout` | در مهلت تعیین‌شده کدی نرسید. |
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `feature_disabled` | قابلیت ایمیل (یا دامنه دسترسی لازم) برای کلید/حساب شما فعال نیست. |

</div>
</details>


<a id="list-email-messages"></a>
<details>
<summary><code>GET</code> <b>فهرست نامه‌های دریافتی</b> — <code>/email/messages</code></summary>

<div dir="rtl">

`GET /email/messages`

دامنهٔ کلید: `email.read` · سندباکس: خیر

نامه‌های صندوق با پوشه، دسته، جستجو و صفحه‌بندی.

`folder`: `inbox|sent|drafts|spam|trash|archive|all`. `category`: `primary|otp|updates|promotions|social`. پاسخ `{items, next}`.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `mailboxId` | query | `string` | خیر | یک صندوق (پیش‌فرض: همه صندوق‌ها). |
| `folder` | query | `string` | خیر | پیش‌فرض `inbox`. |
| `category` | query | `string` | خیر | دسته صندوق ورودی. |
| `q` | query | `string` | خیر | جستجو در همه پوشه‌ها. |
| `unread` | query | `boolean` | خیر | فقط خوانده‌نشده. |
| `starred` | query | `boolean` | خیر | فقط ستاره‌دار. |
| `hasAttachment` | query | `boolean` | خیر | فقط با پیوست. |
| `before` | query | `string` | خیر | صفحه بعد. |
| `limit` | query | `number` | خیر | تا ۱۰۰. |

**پارامترهای پرس‌وجو**

```json
{
  "mailboxId": "12",
  "category": "otp"
}
```

**نمونهٔ پاسخ**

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

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `feature_disabled` | قابلیت ایمیل (یا دامنه دسترسی لازم) برای کلید/حساب شما فعال نیست. |

</div>
</details>


<a id="get-email-message"></a>
<details>
<summary><code>GET</code> <b>خواندن یک نامه</b> — <code>/email/messages/{id}</code></summary>

<div dir="rtl">

`GET /email/messages/{id}`

دامنهٔ کلید: `email.read` · سندباکس: خیر

متن کامل نامه با HTML امن‌شده و فهرست پیوست‌ها.

HTML نامه از اسکریپت و فرم پاک و تصاویر خارجی مسدود می‌شود (`blockedImages` تعداد را می‌گوید؛ با `images=1` نمایش داده می‌شود). خواندن، نامه را «خوانده» می‌کند.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه نامه. |
| `images` | query | `string` | خیر | `1` برای نمایش تصاویر خارجی. |

**پارامترهای مسیر**

```json
{
  "id": "9001"
}
```

**نمونهٔ پاسخ**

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

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 404 | `not_found` | نامه پیدا نشد. |
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `feature_disabled` | قابلیت ایمیل (یا دامنه دسترسی لازم) برای کلید/حساب شما فعال نیست. |

</div>
</details>


<a id="email-message-actions"></a>
<details>
<summary><code>POST</code> <b>عملیات روی نامه‌ها</b> — <code>/email/messages/actions</code></summary>

<div dir="rtl">

`POST /email/messages/actions`

دامنهٔ کلید: `email.manage` · سندباکس: خیر

خوانده/ستاره/انتقال/حذف/هرزنامه/برچسب برای چند نامه.

`action`: `read unread star unstar trash delete spam notspam archive inbox move label unlabel`. `delete` در سطل زباله برای همیشه حذف می‌کند و در غیر آن به سطل می‌برد. تغییر روی سرور ایمیل هم اعمال می‌شود تا سایر برنامه‌ها هماهنگ بمانند.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `ids` | body | `string[]` | بله | تا ۵۰۰ شناسه. |
| `action` | body | `string` | بله | یکی از عملیات بالا. |
| `folder` | body | `string` | خیر | برای `move`. |
| `labelId` | body | `string` | خیر | برای `label` و `unlabel`. |

**نمونهٔ درخواست**

```json
{
  "ids": [
    "9001",
    "9002"
  ],
  "action": "archive"
}
```

**نمونهٔ پاسخ**

```json
{
  "affected": 2
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `feature_disabled` | قابلیت ایمیل (یا دامنه دسترسی لازم) برای کلید/حساب شما فعال نیست. |

</div>
</details>


<a id="list-email-domains"></a>
<details>
<summary><code>GET</code> <b>فهرست دامنه‌ها</b> — <code>/email/domains</code></summary>

<div dir="rtl">

`GET /email/domains`

دامنهٔ کلید: `email.read` · سندباکس: خیر

دامنه‌های شما با وضعیت تأیید و شمار صندوق.

**نمونهٔ پاسخ**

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

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `feature_disabled` | قابلیت ایمیل (یا دامنه دسترسی لازم) برای کلید/حساب شما فعال نیست. |

</div>
</details>


<a id="add-email-domain"></a>
<details>
<summary><code>POST</code> <b>افزودن دامنه</b> — <code>/email/domains</code></summary>

<div dir="rtl">

`POST /email/domains`

دامنهٔ کلید: `email.manage` · سندباکس: خیر

دامنه را ثبت و رکوردهای DNS لازم را برمی‌گرداند.

`mode`: `hosted` (ایمیل سازمانی؛ دریافت و ارسال) یا `sending` (فقط ارسال). رکوردها را در DNS دامنه ثبت و سپس `POST /email/domains/{id}/check` را صدا بزنید.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `name` | body | `string` | بله | نام دامنه. |
| `mode` | body | `string` | خیر | `hosted` (پیش‌فرض) یا `sending`. |

**نمونهٔ درخواست**

```json
{
  "name": "example.ir",
  "mode": "hosted"
}
```

**نمونهٔ پاسخ**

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

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 402 | `plan_limit` | سقف دامنه بسته پر است. |
| 409 | `domain_taken` | دامنه قبلاً ثبت شده است. |
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `feature_disabled` | قابلیت ایمیل (یا دامنه دسترسی لازم) برای کلید/حساب شما فعال نیست. |

</div>
</details>


<a id="check-email-domain"></a>
<details>
<summary><code>POST</code> <b>بررسی رکوردهای DNS</b> — <code>/email/domains/{id}/check</code></summary>

<div dir="rtl">

`POST /email/domains/{id}/check`

دامنهٔ کلید: `email.manage` · سندباکس: خیر

DNS را بررسی و در صورت کامل بودن دامنه را تأیید می‌کند.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه دامنه. |

**پارامترهای مسیر**

```json
{
  "id": "3"
}
```

**نمونهٔ پاسخ**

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

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `feature_disabled` | قابلیت ایمیل (یا دامنه دسترسی لازم) برای کلید/حساب شما فعال نیست. |

</div>
</details>


<a id="create-email-mailbox"></a>
<details>
<summary><code>POST</code> <b>ساخت صندوق سازمانی</b> — <code>/email/mailboxes</code></summary>

<div dir="rtl">

`POST /email/mailboxes`

دامنهٔ کلید: `email.manage` · سندباکس: خیر

برای دامنه خود صندوق (و زیرمجموعه) بسازید.

اگر `password` ندهید رمز خودکار ساخته و **فقط همین یک‌بار** در پاسخ برگردانده می‌شود (روی سرور فقط هش آن می‌ماند). `parentId` صندوق را زیرمجموعه صندوق دیگر می‌کند. نیازمند احراز هویت تأییدشده.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `domainId` | body | `string` | بله | شناسه دامنه. |
| `local` | body | `string` | بله | بخش قبل از @. |
| `displayName` | body | `string` | خیر | نام نمایشی. |
| `password` | body | `string` | خیر | حداقل ۱۰ نویسه. |
| `quotaMb` | body | `number` | خیر | حجم؛ حداکثر سقف بسته. |
| `parentId` | body | `string` | خیر | صندوق والد. |

**نمونهٔ درخواست**

```json
{
  "domainId": "3",
  "local": "support",
  "displayName": "پشتیبانی"
}
```

**نمونهٔ پاسخ**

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

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 402 | `plan_limit` | سقف صندوق‌های بسته پر است. |
| 409 | `address_taken` | این نشانی قبلاً استفاده شده است. |
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `feature_disabled` | قابلیت ایمیل (یا دامنه دسترسی لازم) برای کلید/حساب شما فعال نیست. |

</div>
</details>


<a id="put-email-template"></a>
<details>
<summary><code>PUT</code> <b>ساخت یا بروزرسانی قالب</b> — <code>/email/templates</code></summary>

<div dir="rtl">

`PUT /email/templates`

دامنهٔ کلید: `email.manage` · سندباکس: خیر

قالب ایمیل تراکنشی با متغیر `{{name}}`.

مقدار متغیرها در HTML امن‌سازی می‌شود. در ارسال: `"template": {"name":"welcome","variables":{"name":"علی"}}`.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `name` | body | `string` | بله | نام انگلیسی یکتا. |
| `subject` | body | `string` | بله | موضوع (می‌تواند متغیر داشته باشد). |
| `html` | body | `string` | خیر | HTML. |
| `text` | body | `string` | خیر | متن ساده. |

**نمونهٔ درخواست**

```json
{
  "name": "welcome",
  "subject": "خوش آمدید {{name}}",
  "html": "<p>سلام {{name}}!</p>"
}
```

**نمونهٔ پاسخ**

```json
{
  "id": "7",
  "name": "welcome"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `feature_disabled` | قابلیت ایمیل (یا دامنه دسترسی لازم) برای کلید/حساب شما فعال نیست. |

</div>
</details>


<a id="add-email-suppression"></a>
<details>
<summary><code>POST</code> <b>افزودن به فهرست ممنوعه</b> — <code>/email/suppressions</code></summary>

<div dir="rtl">

`POST /email/suppressions`

دامنهٔ کلید: `email.manage` · سندباکس: خیر

به نشانی اضافه‌شده دیگر ایمیل ارسال نمی‌شود.

بازگشتی‌های دائمی و شکایت‌ها خودکار ثبت می‌شوند. حذف: `DELETE /email/suppressions?address=…`؛ فهرست: `GET /email/suppressions`.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `address` | body | `string` | بله | نشانی ایمیل. |

**نمونهٔ درخواست**

```json
{
  "address": "unsubscribed@example.com"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `feature_disabled` | قابلیت ایمیل (یا دامنه دسترسی لازم) برای کلید/حساب شما فعال نیست. |

</div>
</details>


<a id="email-me"></a>
<details>
<summary><code>GET</code> <b>وضعیت اشتراک و مصرف ایمیل</b> — <code>/email/me</code></summary>

<div dir="rtl">

`GET /email/me`

دامنهٔ کلید: `email.read` · سندباکس: خیر

اشتراک فعال، سقف‌ها، سهمیه ماهانه، بسته ارسال و موجودی کیف پول برای ایمیل.

پیش از ارسال انبوه یا در داشبورد خودتان از این مسیر مصرف و باقی‌مانده سهمیه را بخوانید. `sends.planLeft` سهمیه باقی‌مانده اشتراک، `sends.packLeft` مجموع بسته ارسال و `sends.todaySent` ارسال امروز (UTC) است. اگر حساب به‌دلیل سوءاستفاده خودکار مسدود شده باشد، علت در `blocked` می‌آید.

**نمونهٔ پاسخ**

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

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |

</div>
</details>


<a id="email-info"></a>
<details>
<summary><code>GET</code> <b>نشانی SMTP و رویدادهای وب‌هوک</b> — <code>/email/info</code></summary>

<div dir="rtl">

`GET /email/info`

دامنهٔ کلید: `email.read` · سندباکس: خیر

میزبان و پورت درگاه SMTP و فهرست رویدادهایی که می‌توان به آن‌ها مشترک شد.

اگر درگاه SMTP روشن باشد `smtp` شامل `host`، `port` و `security` است، وگرنه `null`. نام کاربری و رمز SMTP را از پنل («ایمیل ← API و SMTP») بسازید؛ آن‌ها با کلید API فرق دارند و از طریق API ساخته نمی‌شوند.

**نمونهٔ پاسخ**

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

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |

</div>
</details>


<a id="email-report"></a>
<details>
<summary><code>GET</code> <b>گزارش مصرف و کیفیت ارسال</b> — <code>/email/report</code></summary>

<div dir="rtl">

`GET /email/report`

دامنهٔ کلید: `email.read` · سندباکس: خیر

جمع ارسال، تحویل، بازگشت، شکایت و دریافت به‌همراه روند روزانه.

گزارش `days` روز گذشته (پیش‌فرض ۳۰). نرخ‌های `rates` درصدی از کل ارسال است و نرخ بالای بازگشت یا شکایت ارسال را به‌صورت خودکار محدود می‌کند؛ پس این گزارش را دوره‌ای بررسی کنید. `problems` ده نامه ناموفق آخر را نشان می‌دهد.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `days` | query | `number` | خیر | تعداد روز گذشته؛ پیش‌فرض ۳۰. |

**پارامترهای پرس‌وجو**

```json
{
  "days": "7"
}
```

**نمونهٔ پاسخ**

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

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |

</div>
</details>


<a id="email-outbound-csv"></a>
<details>
<summary><code>GET</code> <b>خروجی CSV ارسال‌ها</b> — <code>/email/outbound.csv</code></summary>

<div dir="rtl">

`GET /email/outbound.csv`

دامنهٔ کلید: `email.read` · سندباکس: خیر

همان فهرست ارسال‌ها با فیلترهای یکسان، به‌صورت فایل CSV.

پارامترها مانند `GET /email/outbound` است. پاسخ `text/csv` با نام فایل `email-outbound.csv` است.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `status` | query | `string` | خیر | وضعیت: queued، sent، delivered، bounced، complained یا failed. |
| `from` | query | `string (ISO 8601)` | خیر | از تاریخ. |
| `to` | query | `string (ISO 8601)` | خیر | تا تاریخ. |

**پارامترهای پرس‌وجو**

```json
{
  "status": "bounced",
  "from": "2026-10-01T00:00:00Z"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |

</div>
</details>


<a id="email-counts"></a>
<details>
<summary><code>GET</code> <b>تعداد خوانده‌نشده‌ها</b> — <code>/email/counts</code></summary>

<div dir="rtl">

`GET /email/counts`

دامنهٔ کلید: `email.read` · سندباکس: خیر

تعداد نامه خوانده‌نشده به تفکیک پوشه و دسته، به‌همراه ستاره‌دارها و پیش‌نویس‌ها.

برای نمایش نشان عددی صندوق ورودی. اگر `mailboxId` ندهید جمع همه صندوق‌های شما محاسبه می‌شود.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `mailboxId` | query | `string` | خیر | فقط یک صندوق. |

**پارامترهای پرس‌وجو**

```json
{
  "mailboxId": "12"
}
```

**نمونهٔ پاسخ**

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

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |

</div>
</details>


<a id="email-thread"></a>
<details>
<summary><code>GET</code> <b>رشته گفتگو</b> — <code>/email/threads/{threadId}</code></summary>

<div dir="rtl">

`GET /email/threads/{threadId}`

دامنهٔ کلید: `email.read` · سندباکس: خیر

همه نامه‌های یک گفتگو به ترتیب زمان.

`threadId` در فهرست و جزئیات هر نامه (`threadId`) آمده است. نامه‌ها بر پایه سرایندهای `In-Reply-To` و `References` گروه می‌شوند.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `threadId` | path | `string` | بله | شناسه گفتگو. |

**پارامترهای مسیر**

```json
{
  "threadId": "a1b2c3d4e5"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | گفتگو پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="email-check"></a>
<details>
<summary><code>POST</code> <b>اسپم‌سنج پیش از ارسال</b> — <code>/email/check</code></summary>

<div dir="rtl">

`POST /email/check`

دامنهٔ کلید: `email.send` · سندباکس: خیر

امتیاز هرزنامه‌ای بودن نامه را پیش از ارسال می‌دهد.

فقط مشاوره‌ای است و چیزی ارسال نمی‌کند. `from` الزامی است و باید نشانی فرستنده شما باشد. `level` یکی از `clean`، `suspicious` یا `spam` است و `checks` فهرست بررسی‌ها (DNS دامنه فرستنده، متن، لینک‌ها، پیوست‌ها و گیرندگان) را می‌دهد. سقف: ۱۲۰ درخواست در دقیقه.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `from` | body | `string` | بله | نشانی فرستنده. |
| `to` | body | `array` | خیر | گیرندگان (تا ۵۰۰). |
| `subject` | body | `string` | خیر | موضوع. |
| `text` | body | `string` | خیر | متن ساده. |
| `html` | body | `string` | خیر | متن HTML. |
| `attachmentNames` | body | `array` | خیر | نام فایل‌های پیوست. |
| `listUnsubscribe` | body | `boolean` | خیر | آیا سرایند لغو عضویت دارد. |

**نمونهٔ درخواست**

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

**نمونهٔ پاسخ**

```json
{
  "score": 1,
  "level": "clean",
  "checks": [],
  "domain": "example.com"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 400 | `bad_from` | نشانی فرستنده داده نشده است. |
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 429 | `rate_limited` | سقف تعداد درخواست رد شده است؛ بعد از چند ثانیه دوباره تلاش کنید. |

</div>
</details>


<a id="email-check-sender"></a>
<details>
<summary><code>POST</code> <b>بررسی اصالت فرستنده</b> — <code>/email/messages/{id}/check-sender</code></summary>

<div dir="rtl">

`POST /email/messages/{id}/check-sender`

دامنهٔ کلید: `email.read` · سندباکس: خیر

سرایند احراز هویت همان نامه را از سرور دوباره می‌خواند و می‌گوید چرا «تیک آبی» ندارد یا دارد.

تیک آبی «ایمیل رسمی سازمان» فقط برای فرستندگان تأییدشده سکو و وقتی نشان داده می‌شود که SPF، DKIM و DMARC نامه معتبر باشد. `state` یکی از `ok`، `failed`، `no_header` یا `unreachable` است. سقف: ۳۰ درخواست در دقیقه.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه نامه. |

**پارامترهای مسیر**

```json
{
  "id": "9812"
}
```

**نمونهٔ پاسخ**

```json
{
  "state": "ok",
  "evidence": "dmarc=pass; spf=pass; dkim=pass"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | نامه پیدا نشد یا متعلق به شما نیست. |
| 429 | `rate_limited` | سقف تعداد درخواست رد شده است؛ بعد از چند ثانیه دوباره تلاش کنید. |

</div>
</details>


<a id="email-save-draft"></a>
<details>
<summary><code>POST</code> <b>ذخیره پیش‌نویس</b> — <code>/email/drafts</code></summary>

<div dir="rtl">

`POST /email/drafts`

دامنهٔ کلید: `email.manage` · سندباکس: خیر

پیش‌نویس جدید می‌سازد یا با `id` پیش‌نویس موجود را ویرایش می‌کند.

پیش‌نویس در پوشه `drafts` همان صندوق ذخیره می‌شود. برای ارسال آن، `draftId` را در `POST /email/send` بدهید.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | body | `string` | خیر | شناسه پیش‌نویس برای ویرایش. |
| `mailboxId` | body | `string` | بله | صندوق مبدا. |
| `to` | body | `string[]` | خیر | گیرندگان. |
| `cc` | body | `string[]` | خیر | رونوشت. |
| `bcc` | body | `string[]` | خیر | رونوشت مخفی. |
| `subject` | body | `string` | خیر | موضوع. |
| `text` | body | `string` | خیر | متن ساده. |
| `html` | body | `string` | خیر | متن HTML. |

**نمونهٔ درخواست**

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

**نمونهٔ پاسخ**

```json
{
  "id": "9930"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | صندوق پیدا نشد یا متعلق به شما نیست. |
| 400 | `validation_error` | ورودی نامعتبر است؛ خطای هر فیلد در `details` آمده است. |

</div>
</details>


<a id="email-empty-folder"></a>
<details>
<summary><code>POST</code> <b>خالی‌کردن سطل زباله یا هرزنامه</b> — <code>/email/messages/empty</code></summary>

<div dir="rtl">

`POST /email/messages/empty`

دامنهٔ کلید: `email.manage` · سندباکس: خیر

همه نامه‌های پوشه `trash` یا `spam` را برای همیشه حذف می‌کند.

این کار بازگشت‌پذیر نیست. بدون `mailboxId` روی همه صندوق‌های شما اعمال می‌شود.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `folder` | body | `string` | بله | `trash` یا `spam`. |
| `mailboxId` | body | `string` | خیر | فقط یک صندوق. |

**نمونهٔ درخواست**

```json
{
  "folder": "spam"
}
```

**نمونهٔ پاسخ**

```json
{
  "removed": 14
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |

</div>
</details>


<a id="email-sync"></a>
<details>
<summary><code>POST</code> <b>همگام‌سازی فوری صندوق</b> — <code>/email/sync</code></summary>

<div dir="rtl">

`POST /email/sync`

دامنهٔ کلید: `email.read` · سندباکس: خیر

نامه‌های جدید را همین الان از سرور می‌گیرد، به‌جای انتظار برای همگام‌سازی دوره‌ای.

بدون `mailboxId` همه صندوق‌ها همگام می‌شوند. اگر همین صندوق کمتر از ۳ ثانیه پیش همگام شده باشد درخواست نادیده گرفته می‌شود. بعد از همگام‌سازی از `GET /email/otp/wait` یا `GET /email/messages` بخوانید. سقف: ۶۰ درخواست در دقیقه.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `mailboxId` | body | `string` | خیر | فقط یک صندوق. |

**نمونهٔ درخواست**

```json
{
  "mailboxId": "12"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | صندوق پیدا نشد یا متعلق به شما نیست. |
| 429 | `rate_limited` | سقف تعداد درخواست رد شده است؛ بعد از چند ثانیه دوباره تلاش کنید. |

</div>
</details>


<a id="email-list-mailboxes"></a>
<details>
<summary><code>GET</code> <b>فهرست صندوق‌ها</b> — <code>/email/mailboxes</code></summary>

<div dir="rtl">

`GET /email/mailboxes`

دامنهٔ کلید: `email.read` · سندباکس: خیر

صندوق‌های سازمانی و حساب‌های شخصی متصل‌شده شما، و صندوق‌هایی که به شما تخصیص داده شده است.

`kind` برابر `hosted` (صندوق روی دامنه شما) یا `external` (Gmail، Yahoo، Outlook و سرور شخصی) است. `lastError` آخرین خطای همگام‌سازی را نشان می‌دهد؛ مثلاً رمز برنامه منقضی‌شده.

**نمونهٔ پاسخ**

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

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |

</div>
</details>


<a id="email-mailbox-settings"></a>
<details>
<summary><code>GET</code> <b>تنظیمات اتصال نرم‌افزار ایمیل</b> — <code>/email/mailboxes/{id}/settings</code></summary>

<div dir="rtl">

`GET /email/mailboxes/{id}/settings`

دامنهٔ کلید: `email.read` · سندباکس: خیر

میزبان، پورت و امنیت IMAP، POP3 و SMTP برای وصل‌کردن Outlook، Thunderbird یا موبایل.

نام کاربری همان نشانی صندوق است. رمز عبور هنگام ساخت صندوق فقط یک‌بار نمایش داده می‌شود و بعداً قابل‌خواندن نیست؛ اگر گم شد با `POST /email/mailboxes/{id}/password` رمز جدید بگیرید.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه صندوق. |

**پارامترهای مسیر**

```json
{
  "id": "12"
}
```

**نمونهٔ پاسخ**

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

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | صندوق پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="email-update-mailbox"></a>
<details>
<summary><code>PATCH</code> <b>ویرایش صندوق</b> — <code>/email/mailboxes/{id}</code></summary>

<div dir="rtl">

`PATCH /email/mailboxes/{id}`

دامنهٔ کلید: `email.manage` · سندباکس: خیر

نام نمایشی، امضا، پاسخ خودکار، تخصیص به همکار و سهمیه فضا را تغییر می‌دهد.

فقط فیلدهای ارسال‌شده تغییر می‌کنند. با `null` می‌توان امضا یا پاسخ خودکار را پاک کرد. پاسخ خودکار به خبرنامه‌ها و ربات‌ها فرستاده نمی‌شود. `quotaMb` از سقف بسته بیشتر نمی‌شود؛ برای فضای بیشتر افزونه فضا بخرید.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه صندوق. |
| `displayName` | body | `string \| null` | خیر | نام نمایشی. |
| `signature` | body | `string \| null` | خیر | امضای خودکار (حداکثر ۵۰۰۰ نویسه). |
| `autoReply` | body | `object \| null` | خیر | `{enabled, subject, body, until?}`. |
| `assigneeUserId` | body | `string \| null` | خیر | شناسه همکاری که صندوق به او تخصیص می‌یابد. |
| `quotaMb` | body | `number` | خیر | سهمیه فضا (۵۰ تا ۱٬۰۰۰٬۰۰۰ مگابایت). |
| `portalEnabled` | body | `boolean` | خیر | دسترسی به وب‌میل. |

**پارامترهای مسیر**

```json
{
  "id": "12"
}
```

**نمونهٔ درخواست**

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

**نمونهٔ پاسخ**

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

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | صندوق پیدا نشد یا متعلق به شما نیست. |
| 400 | `validation_error` | ورودی نامعتبر است؛ خطای هر فیلد در `details` آمده است. |

</div>
</details>


<a id="email-reset-mailbox-password"></a>
<details>
<summary><code>POST</code> <b>رمز جدید صندوق</b> — <code>/email/mailboxes/{id}/password</code></summary>

<div dir="rtl">

`POST /email/mailboxes/{id}/password`

دامنهٔ کلید: `email.manage` · سندباکس: خیر

برای صندوق سازمانی رمز تازه می‌سازد (یا رمز دلخواه شما را می‌گذارد) و همان‌جا یک‌بار برمی‌گرداند.

رمز فقط روی سرور ایمیل به‌صورت هش ذخیره می‌شود و دوباره قابل‌نمایش نیست. نرم‌افزارهای ایمیل کارمند باید با رمز جدید دوباره وارد شوند. رمز دلخواه حداقل ۱۰ نویسه است.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه صندوق. |
| `password` | body | `string` | خیر | رمز دلخواه؛ اگر نباشد رمز تصادفی ساخته می‌شود. |

**پارامترهای مسیر**

```json
{
  "id": "12"
}
```

**نمونهٔ پاسخ**

```json
{
  "password": "Qx7-mT2pVn9aLc4e"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 403 | `feature_disabled` | قابلیت ایمیل (یا ایمیل سازمانی `email.hosted`) برای حساب شما فعال نیست. |
| 404 | `not_found` | صندوق پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="email-delete-mailbox"></a>
<details>
<summary><code>DELETE</code> <b>حذف صندوق</b> — <code>/email/mailboxes/{id}</code></summary>

<div dir="rtl">

`DELETE /email/mailboxes/{id}`

دامنهٔ کلید: `email.manage` · سندباکس: خیر

صندوق و همه نامه‌های آن را حذف می‌کند.

برگشت‌پذیر نیست. برای صندوق سازمانی، صندوق از سرور ایمیل هم پاک می‌شود؛ برای حساب شخصی فقط اتصال و نسخه ذخیره‌شده در IRNoti حذف می‌شود و صندوق اصلی شما (Gmail و …) دست‌نخورده می‌ماند. پاسخ موفق `204` بدون بدنه است.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه صندوق. |

**پارامترهای مسیر**

```json
{
  "id": "12"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | صندوق پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="email-get-domain"></a>
<details>
<summary><code>GET</code> <b>جزئیات دامنه و رکوردهای DNS</b> — <code>/email/domains/{id}</code></summary>

<div dir="rtl">

`GET /email/domains/{id}`

دامنهٔ کلید: `email.read` · سندباکس: خیر

وضعیت دامنه و رکوردهای DNS که باید بسازید (تأیید مالکیت، MX، SPF، DKIM، DMARC).

رکوردها را عیناً در DNS دامنه بگذارید و سپس `POST /email/domains/{id}/check` را بزنید. تا وقتی `status` برابر `verified` نشده، ارسال و دریافت فعال نیست. انتشار DNS گاهی تا چند ساعت طول می‌کشد.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه دامنه. |

**پارامترهای مسیر**

```json
{
  "id": "3"
}
```

**نمونهٔ پاسخ**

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

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 403 | `feature_disabled` | قابلیت ایمیل (یا ایمیل سازمانی `email.hosted`) برای حساب شما فعال نیست. |
| 404 | `not_found` | دامنه پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="email-set-catch-all"></a>
<details>
<summary><code>PUT</code> <b>تنظیم Catch-all</b> — <code>/email/domains/{id}/catch-all</code></summary>

<div dir="rtl">

`PUT /email/domains/{id}/catch-all`

دامنهٔ کلید: `email.manage` · سندباکس: خیر

نامه ارسال‌شده به هر نشانی ناموجود دامنه را به یک صندوق می‌رساند.

`address` باید یکی از صندوق‌ها یا نام‌های مستعار همین دامنه باشد. با `null` Catch-all خاموش می‌شود و نامه نشانی ناموجود رد می‌شود. Catch-all هرزنامه بیشتری می‌گیرد؛ فیلتر هرزنامه روی آن هم اعمال می‌شود.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه دامنه. |
| `address` | body | `string \| null` | بله | نشانی مقصد یا null. |

**پارامترهای مسیر**

```json
{
  "id": "3"
}
```

**نمونهٔ درخواست**

```json
{
  "address": "info@example.ir"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 403 | `feature_disabled` | قابلیت ایمیل (یا ایمیل سازمانی `email.hosted`) برای حساب شما فعال نیست. |
| 404 | `not_found` | دامنه پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="email-delete-domain"></a>
<details>
<summary><code>DELETE</code> <b>حذف دامنه</b> — <code>/email/domains/{id}</code></summary>

<div dir="rtl">

`DELETE /email/domains/{id}`

دامنهٔ کلید: `email.manage` · سندباکس: خیر

دامنه با همه صندوق‌ها، نام‌های مستعار و نامه‌هایش حذف می‌شود.

برگشت‌پذیر نیست. بعد از حذف، رکوردهای DNS دامنه را هم از سمت خودتان پاک کنید.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه دامنه. |

**پارامترهای مسیر**

```json
{
  "id": "3"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 403 | `feature_disabled` | قابلیت ایمیل (یا ایمیل سازمانی `email.hosted`) برای حساب شما فعال نیست. |
| 404 | `not_found` | دامنه پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="email-list-aliases"></a>
<details>
<summary><code>GET</code> <b>فهرست نام‌های مستعار</b> — <code>/email/domains/{id}/aliases</code></summary>

<div dir="rtl">

`GET /email/domains/{id}/aliases`

دامنهٔ کلید: `email.read` · سندباکس: خیر

نام‌های مستعار (فوروارد) یک دامنه.

هر نام مستعار نامه را به یک یا چند صندوق می‌رساند؛ مثلاً `info@` به همه اعضای تیم.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه دامنه. |

**پارامترهای مسیر**

```json
{
  "id": "3"
}
```

**نمونهٔ پاسخ**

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

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 403 | `feature_disabled` | قابلیت ایمیل (یا ایمیل سازمانی `email.hosted`) برای حساب شما فعال نیست. |
| 404 | `not_found` | دامنه پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="email-add-alias"></a>
<details>
<summary><code>POST</code> <b>افزودن نام مستعار</b> — <code>/email/domains/{id}/aliases</code></summary>

<div dir="rtl">

`POST /email/domains/{id}/aliases`

دامنهٔ کلید: `email.manage` · سندباکس: خیر

نشانی تازه می‌سازد که نامه‌هایش به صندوق‌های مقصد می‌رسد.

`local` بخش پیش از `@` است. تعداد نام‌های مستعار از سقف بسته می‌آید. هر نام مستعار حداکثر ۲۰ مقصد دارد.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه دامنه. |
| `local` | body | `string` | بله | بخش محلی نشانی (حداکثر ۶۴ نویسه). |
| `targets` | body | `string[]` | بله | نشانی‌های مقصد. |

**پارامترهای مسیر**

```json
{
  "id": "3"
}
```

**نمونهٔ درخواست**

```json
{
  "local": "info",
  "targets": [
    "sales@example.ir"
  ]
}
```

**نمونهٔ پاسخ**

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

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 403 | `feature_disabled` | قابلیت ایمیل (یا ایمیل سازمانی `email.hosted`) برای حساب شما فعال نیست. |
| 404 | `not_found` | دامنه پیدا نشد یا متعلق به شما نیست. |
| 400 | `validation_error` | ورودی نامعتبر است؛ خطای هر فیلد در `details` آمده است. |

</div>
</details>


<a id="email-update-alias"></a>
<details>
<summary><code>PATCH</code> <b>ویرایش مقصدهای نام مستعار</b> — <code>/email/aliases/{id}</code></summary>

<div dir="rtl">

`PATCH /email/aliases/{id}`

دامنهٔ کلید: `email.manage` · سندباکس: خیر

فهرست مقصدهای یک نام مستعار را جایگزین می‌کند.

فهرست جدید به‌طور کامل جای قبلی را می‌گیرد.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه نام مستعار. |
| `targets` | body | `string[]` | بله | نشانی‌های مقصد. |

**پارامترهای مسیر**

```json
{
  "id": "7"
}
```

**نمونهٔ درخواست**

```json
{
  "targets": [
    "support@example.ir"
  ]
}
```

**نمونهٔ پاسخ**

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

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 403 | `feature_disabled` | قابلیت ایمیل (یا ایمیل سازمانی `email.hosted`) برای حساب شما فعال نیست. |
| 404 | `not_found` | نام مستعار پیدا نشد یا متعلق به شما نیست. |
| 400 | `validation_error` | ورودی نامعتبر است؛ خطای هر فیلد در `details` آمده است. |

</div>
</details>


<a id="email-delete-alias"></a>
<details>
<summary><code>DELETE</code> <b>حذف نام مستعار</b> — <code>/email/aliases/{id}</code></summary>

<div dir="rtl">

`DELETE /email/aliases/{id}`

دامنهٔ کلید: `email.manage` · سندباکس: خیر

نام مستعار را حذف می‌کند.

نامه‌های بعدی به آن نشانی رد می‌شود (مگر Catch-all روشن باشد).

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه نام مستعار. |

**پارامترهای مسیر**

```json
{
  "id": "7"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 403 | `feature_disabled` | قابلیت ایمیل (یا ایمیل سازمانی `email.hosted`) برای حساب شما فعال نیست. |
| 404 | `not_found` | نام مستعار پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="email-list-contacts"></a>
<details>
<summary><code>GET</code> <b>فهرست مخاطبین</b> — <code>/email/contacts</code></summary>

<div dir="rtl">

`GET /email/contacts`

دامنهٔ کلید: `email.read` · سندباکس: خیر

مخاطبین ایمیل با جستجو و فیلتر گروه.

مخاطبین هنگام نوشتن نامه تکمیل خودکار می‌شوند و فرستندگان ناشناس هم پس از اولین نامه اضافه می‌شوند.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `q` | query | `string` | خیر | جستجو در نام و نشانی. |
| `group` | query | `string` | خیر | نام گروه. |
| `blocked` | query | `boolean` | خیر | فقط مسدودشده‌ها. |

**پارامترهای پرس‌وجو**

```json
{
  "q": "علی"
}
```

**نمونهٔ پاسخ**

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

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |

</div>
</details>


<a id="email-add-contact"></a>
<details>
<summary><code>POST</code> <b>افزودن مخاطب</b> — <code>/email/contacts</code></summary>

<div dir="rtl">

`POST /email/contacts`

دامنهٔ کلید: `email.manage` · سندباکس: خیر

مخاطب جدید می‌سازد.

نشانی تکراری خطا می‌دهد.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `email` | body | `string` | بله | نشانی ایمیل. |
| `name` | body | `string` | خیر | نام. |
| `company` | body | `string` | خیر | شرکت. |
| `phone` | body | `string` | خیر | تلفن. |
| `note` | body | `string` | خیر | یادداشت (حداکثر ۵۰۰ نویسه). |
| `groups` | body | `string[]` | خیر | گروه‌ها (حداکثر ۱۰). |
| `isBlocked` | body | `boolean` | خیر | مسدود؛ نامه این فرستنده به هرزنامه می‌رود. |

**نمونهٔ درخواست**

```json
{
  "email": "ali@example.com",
  "name": "علی رضایی",
  "groups": [
    "مشتری"
  ]
}
```

**نمونهٔ پاسخ**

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

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 400 | `validation_error` | ورودی نامعتبر است؛ خطای هر فیلد در `details` آمده است. |

</div>
</details>


<a id="email-update-contact"></a>
<details>
<summary><code>PATCH</code> <b>ویرایش مخاطب</b> — <code>/email/contacts/{id}</code></summary>

<div dir="rtl">

`PATCH /email/contacts/{id}`

دامنهٔ کلید: `email.manage` · سندباکس: خیر

فقط فیلدهای ارسال‌شده تغییر می‌کنند.

مسدودکردن مخاطب با `isBlocked: true` انجام می‌شود.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه مخاطب. |
| `email` | body | `string` | خیر | نشانی ایمیل. |
| `name` | body | `string` | خیر | نام. |
| `company` | body | `string` | خیر | شرکت. |
| `phone` | body | `string` | خیر | تلفن. |
| `note` | body | `string` | خیر | یادداشت (حداکثر ۵۰۰ نویسه). |
| `groups` | body | `string[]` | خیر | گروه‌ها (حداکثر ۱۰). |
| `isBlocked` | body | `boolean` | خیر | مسدود؛ نامه این فرستنده به هرزنامه می‌رود. |

**پارامترهای مسیر**

```json
{
  "id": "31"
}
```

**نمونهٔ درخواست**

```json
{
  "isBlocked": true
}
```

**نمونهٔ پاسخ**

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

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | مخاطب پیدا نشد یا متعلق به شما نیست. |
| 400 | `validation_error` | ورودی نامعتبر است؛ خطای هر فیلد در `details` آمده است. |

</div>
</details>


<a id="email-delete-contact"></a>
<details>
<summary><code>DELETE</code> <b>حذف مخاطب</b> — <code>/email/contacts/{id}</code></summary>

<div dir="rtl">

`DELETE /email/contacts/{id}`

دامنهٔ کلید: `email.manage` · سندباکس: خیر

مخاطب را حذف می‌کند.

نامه‌های قبلی دست‌نخورده می‌مانند.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه مخاطب. |

**پارامترهای مسیر**

```json
{
  "id": "31"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | مخاطب پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="email-contacts-csv"></a>
<details>
<summary><code>GET</code> <b>خروجی CSV مخاطبین</b> — <code>/email/contacts.csv</code></summary>

<div dir="rtl">

`GET /email/contacts.csv`

دامنهٔ کلید: `email.read` · سندباکس: خیر

همه مخاطبین به‌صورت فایل CSV.

پاسخ `text/csv` با نام `contacts.csv` است و در اکسل فارسی (UTF-8) درست باز می‌شود.

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |

</div>
</details>


<a id="email-import-contacts-csv"></a>
<details>
<summary><code>POST</code> <b>ورود مخاطبین از CSV</b> — <code>/email/contacts/import/csv</code></summary>

<div dir="rtl">

`POST /email/contacts/import/csv`

دامنهٔ کلید: `email.manage` · سندباکس: خیر

متن CSV را می‌خواند و مخاطبین تازه را اضافه می‌کند.

ستون‌های `email`، `name`، `company`، `phone` و `groups` پشتیبانی می‌شود و ستون اول نشانی است. ردیف‌های نامعتبر یا تکراری رد می‌شوند و در پاسخ شمرده می‌شوند. سقف: ۱۰ درخواست در دقیقه.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `text` | body | `string` | بله | محتوای فایل CSV. |

**نمونهٔ درخواست**

```json
{
  "text": "email,name\nali@example.com,علی\n"
}
```

**نمونهٔ پاسخ**

```json
{
  "added": 1,
  "skipped": 0
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 400 | `validation_error` | ورودی نامعتبر است؛ خطای هر فیلد در `details` آمده است. |
| 429 | `rate_limited` | سقف تعداد درخواست رد شده است؛ بعد از چند ثانیه دوباره تلاش کنید. |

</div>
</details>


<a id="email-import-contacts-vcard"></a>
<details>
<summary><code>POST</code> <b>ورود مخاطبین از vCard</b> — <code>/email/contacts/import/vcard</code></summary>

<div dir="rtl">

`POST /email/contacts/import/vcard`

دامنهٔ کلید: `email.manage` · سندباکس: خیر

فایل vCard (‎.vcf) را می‌خواند و مخاطبین را اضافه می‌کند.

خروجی مخاطبین گوشی و Gmail را می‌توان مستقیم داد. سقف: ۱۰ درخواست در دقیقه.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `text` | body | `string` | بله | محتوای فایل vCard. |

**نمونهٔ درخواست**

```json
{
  "text": "BEGIN:VCARD\nVERSION:3.0\nFN:علی رضایی\nEMAIL:ali@example.com\nEND:VCARD"
}
```

**نمونهٔ پاسخ**

```json
{
  "added": 1,
  "skipped": 0
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 400 | `validation_error` | ورودی نامعتبر است؛ خطای هر فیلد در `details` آمده است. |
| 429 | `rate_limited` | سقف تعداد درخواست رد شده است؛ بعد از چند ثانیه دوباره تلاش کنید. |

</div>
</details>


<a id="email-list-labels"></a>
<details>
<summary><code>GET</code> <b>فهرست برچسب‌ها</b> — <code>/email/labels</code></summary>

<div dir="rtl">

`GET /email/labels`

دامنهٔ کلید: `email.read` · سندباکس: خیر

برچسب‌های شما.

با `POST /email/messages/actions` و `action: label` به نامه‌ها زده می‌شود.

**نمونهٔ پاسخ**

```json
[
  {
    "id": "5",
    "name": "مالی",
    "color": "#FF3300"
  }
]
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |

</div>
</details>


<a id="email-add-label"></a>
<details>
<summary><code>POST</code> <b>ساخت برچسب</b> — <code>/email/labels</code></summary>

<div dir="rtl">

`POST /email/labels`

دامنهٔ کلید: `email.manage` · سندباکس: خیر

برچسب جدید.

`color` به‌صورت `#RRGGBB` است.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `name` | body | `string` | بله | نام (حداکثر ۶۰ نویسه). |
| `color` | body | `string` | خیر | رنگ مانند `#FF3300`. |

**نمونهٔ درخواست**

```json
{
  "name": "مالی",
  "color": "#FF3300"
}
```

**نمونهٔ پاسخ**

```json
{
  "id": "5",
  "name": "مالی",
  "color": "#FF3300"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 400 | `validation_error` | ورودی نامعتبر است؛ خطای هر فیلد در `details` آمده است. |

</div>
</details>


<a id="email-update-label"></a>
<details>
<summary><code>PATCH</code> <b>ویرایش برچسب</b> — <code>/email/labels/{id}</code></summary>

<div dir="rtl">

`PATCH /email/labels/{id}`

دامنهٔ کلید: `email.manage` · سندباکس: خیر

نام یا رنگ برچسب.

پاسخ موفق `204` است.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه برچسب. |
| `name` | body | `string` | خیر | نام. |
| `color` | body | `string` | خیر | رنگ. |

**پارامترهای مسیر**

```json
{
  "id": "5"
}
```

**نمونهٔ درخواست**

```json
{
  "name": "حسابداری"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | برچسب پیدا نشد یا متعلق به شما نیست. |
| 400 | `validation_error` | ورودی نامعتبر است؛ خطای هر فیلد در `details` آمده است. |

</div>
</details>


<a id="email-delete-label"></a>
<details>
<summary><code>DELETE</code> <b>حذف برچسب</b> — <code>/email/labels/{id}</code></summary>

<div dir="rtl">

`DELETE /email/labels/{id}`

دامنهٔ کلید: `email.manage` · سندباکس: خیر

برچسب را از همه نامه‌ها برمی‌دارد.

خود نامه‌ها حذف نمی‌شوند.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه برچسب. |

**پارامترهای مسیر**

```json
{
  "id": "5"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | برچسب پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="email-list-rules"></a>
<details>
<summary><code>GET</code> <b>فهرست قوانین</b> — <code>/email/rules</code></summary>

<div dir="rtl">

`GET /email/rules`

دامنهٔ کلید: `email.read` · سندباکس: خیر

قوانین خودکار پردازش نامه ورودی.

قوانین به ترتیب `sort` روی نامه ورودی اجرا می‌شوند تا به عمل `stop` برسند.

**نمونهٔ پاسخ**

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

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |

</div>
</details>


<a id="email-add-rule"></a>
<details>
<summary><code>POST</code> <b>ساخت قانون</b> — <code>/email/rules</code></summary>

<div dir="rtl">

`POST /email/rules`

دامنهٔ کلید: `email.manage` · سندباکس: خیر

قانون جدید برای نامه‌های ورودی.

نمونه: هر نامه‌ای که فرستنده‌اش شامل `billing@` است برچسب «مالی» بخورد و خوانده شود. فوروارد خودکار فقط به نشانی‌های معتبر انجام می‌شود.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `name` | body | `string` | بله | نام قانون. |
| `mailboxId` | body | `string \| null` | خیر | فقط یک صندوق؛ null یعنی همه. |
| `matchAll` | body | `boolean` | خیر | true یعنی همه شرط‌ها (و)، false یعنی هرکدام (یا). پیش‌فرض true. |
| `conditions` | body | `object[]` | بله | `{field, op, value?}`؛ field: from، to، subject، body، hasAttachment، category؛ op: contains، equals، startsWith، endsWith، not_contains، is_true (حداکثر ۱۰). |
| `actions` | body | `object[]` | بله | یکی از: `{type:"move",folder}`، `{type:"label",labelId}`، `markRead`، `star`، `{type:"forward",to}`، `{type:"category",category}`، `stop` (حداکثر ۱۰). |
| `sort` | body | `number` | خیر | ترتیب اجرا؛ کوچک‌تر زودتر. |
| `enabled` | body | `boolean` | خیر | فعال یا غیرفعال. |

**نمونهٔ درخواست**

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

**نمونهٔ پاسخ**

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

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 400 | `validation_error` | ورودی نامعتبر است؛ خطای هر فیلد در `details` آمده است. |

</div>
</details>


<a id="email-update-rule"></a>
<details>
<summary><code>PATCH</code> <b>ویرایش قانون</b> — <code>/email/rules/{id}</code></summary>

<div dir="rtl">

`PATCH /email/rules/{id}`

دامنهٔ کلید: `email.manage` · سندباکس: خیر

فقط فیلدهای ارسال‌شده تغییر می‌کنند.

پاسخ موفق `204` است.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه قانون. |
| `name` | body | `string` | خیر | نام قانون. |
| `mailboxId` | body | `string \| null` | خیر | فقط یک صندوق؛ null یعنی همه. |
| `matchAll` | body | `boolean` | خیر | true یعنی همه شرط‌ها (و)، false یعنی هرکدام (یا). پیش‌فرض true. |
| `conditions` | body | `object[]` | خیر | `{field, op, value?}`؛ field: from، to، subject، body، hasAttachment، category؛ op: contains، equals، startsWith، endsWith، not_contains، is_true (حداکثر ۱۰). |
| `actions` | body | `object[]` | خیر | یکی از: `{type:"move",folder}`، `{type:"label",labelId}`، `markRead`، `star`، `{type:"forward",to}`، `{type:"category",category}`، `stop` (حداکثر ۱۰). |
| `sort` | body | `number` | خیر | ترتیب اجرا؛ کوچک‌تر زودتر. |
| `enabled` | body | `boolean` | خیر | فعال یا غیرفعال. |

**پارامترهای مسیر**

```json
{
  "id": "2"
}
```

**نمونهٔ درخواست**

```json
{
  "enabled": false
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | قانون پیدا نشد یا متعلق به شما نیست. |
| 400 | `validation_error` | ورودی نامعتبر است؛ خطای هر فیلد در `details` آمده است. |

</div>
</details>


<a id="email-delete-rule"></a>
<details>
<summary><code>DELETE</code> <b>حذف قانون</b> — <code>/email/rules/{id}</code></summary>

<div dir="rtl">

`DELETE /email/rules/{id}`

دامنهٔ کلید: `email.manage` · سندباکس: خیر

قانون را حذف می‌کند.

نامه‌های پردازش‌شده قبلی تغییر نمی‌کنند.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه قانون. |

**پارامترهای مسیر**

```json
{
  "id": "2"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | قانون پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="email-list-templates"></a>
<details>
<summary><code>GET</code> <b>فهرست قالب‌ها</b> — <code>/email/templates</code></summary>

<div dir="rtl">

`GET /email/templates`

دامنهٔ کلید: `email.read` · سندباکس: خیر

قالب‌های ذخیره‌شده ارسال.

با `template: {name, variables}` در `POST /email/send` استفاده می‌شوند.

**نمونهٔ پاسخ**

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

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |

</div>
</details>


<a id="email-delete-template"></a>
<details>
<summary><code>DELETE</code> <b>حذف قالب</b> — <code>/email/templates/{id}</code></summary>

<div dir="rtl">

`DELETE /email/templates/{id}`

دامنهٔ کلید: `email.manage` · سندباکس: خیر

قالب را حذف می‌کند.

ارسال‌هایی که بعد از حذف به این نام ارجاع دهند خطای `template_not_found` می‌گیرند.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه قالب. |

**پارامترهای مسیر**

```json
{
  "id": "8"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | قالب پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="email-list-suppressions"></a>
<details>
<summary><code>GET</code> <b>فهرست ممنوعه</b> — <code>/email/suppressions</code></summary>

<div dir="rtl">

`GET /email/suppressions`

دامنهٔ کلید: `email.read` · سندباکس: خیر

نشانی‌هایی که ارسال به آن‌ها انجام نمی‌شود.

نشانی‌ها پس از بازگشت سخت (bounce)، شکایت یا لغو عضویت خودکار اضافه می‌شوند (`reason`) و با `POST /email/suppressions` دستی هم اضافه می‌شوند (`manual`). حداکثر ۵۰۰ مورد آخر برمی‌گردد. ارسال به این نشانی‌ها از گیرندگان حذف می‌شود.

**نمونهٔ پاسخ**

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

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |

</div>
</details>


<a id="email-remove-suppression"></a>
<details>
<summary><code>DELETE</code> <b>خارج‌کردن از فهرست ممنوعه</b> — <code>/email/suppressions</code></summary>

<div dir="rtl">

`DELETE /email/suppressions`

دامنهٔ کلید: `email.manage` · سندباکس: خیر

یک نشانی را دوباره مجاز می‌کند.

فقط وقتی مطمئنید مشکل نشانی رفع شده این کار را بکنید؛ ارسال مکرر به نشانی بازگشتی اعتبار دامنه شما را پایین می‌آورد.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `address` | query | `string` | بله | نشانی ایمیل. |

**پارامترهای پرس‌وجو**

```json
{
  "address": "old@example.com"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |

</div>
</details>


<a id="email-list-otp-relays"></a>
<details>
<summary><code>GET</code> <b>فهرست بازارسال کد تأیید</b> — <code>/email/otp-relays</code></summary>

<div dir="rtl">

`GET /email/otp-relays`

دامنهٔ کلید: `email.read` · سندباکس: خیر

قوانینی که کد تأیید رسیده به ایمیل را به پیامک، بله یا تلگرام می‌فرستند.

مقصد باید با کد تأیید شود (`verified`) تا کد کسی به شماره دیگران نرود.

**نمونهٔ پاسخ**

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

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |

</div>
</details>


<a id="email-add-otp-relay"></a>
<details>
<summary><code>POST</code> <b>ساخت بازارسال کد تأیید</b> — <code>/email/otp-relays</code></summary>

<div dir="rtl">

`POST /email/otp-relays`

دامنهٔ کلید: `email.manage` · سندباکس: خیر

کد OTP تشخیص‌داده‌شده در صندوق را خودکار به مقصد دلخواه می‌فرستد.

پس از ساخت، یک کد ۶ رقمی به مقصد فرستاده می‌شود؛ با `POST /email/otp-relays/{id}/verify` تأیید کنید. `mailbox` و `senderContains` دامنه بازارسال را محدود می‌کنند. `channel` یکی از `sms`، `bale` یا `telegram` است.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `channel` | body | `string` | بله | کانال مقصد. |
| `target` | body | `string` | بله | شماره موبایل یا شناسه گفتگو. |
| `mailbox` | body | `string` | خیر | فقط این صندوق. |
| `senderContains` | body | `string` | خیر | فقط فرستنده‌ای که نشانی‌اش شامل این متن است. |
| `label` | body | `string` | خیر | برچسب نمایشی. |

**نمونهٔ درخواست**

```json
{
  "channel": "sms",
  "target": "09120000000",
  "senderContains": "github"
}
```

**نمونهٔ پاسخ**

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

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 400 | `validation_error` | ورودی نامعتبر است؛ خطای هر فیلد در `details` آمده است. |

</div>
</details>


<a id="email-verify-otp-relay"></a>
<details>
<summary><code>POST</code> <b>تأیید مقصد بازارسال</b> — <code>/email/otp-relays/{id}/verify</code></summary>

<div dir="rtl">

`POST /email/otp-relays/{id}/verify`

دامنهٔ کلید: `email.manage` · سندباکس: خیر

کد ۶ رقمی رسیده به مقصد را تأیید می‌کند.

سقف: ۱۰ درخواست در دقیقه. پاسخ موفق `204` است.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه بازارسال. |
| `code` | body | `string` | بله | کد ۶ رقمی. |

**پارامترهای مسیر**

```json
{
  "id": "3"
}
```

**نمونهٔ درخواست**

```json
{
  "code": "482913"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | بازارسال پیدا نشد یا متعلق به شما نیست. |
| 400 | `validation_error` | ورودی نامعتبر است؛ خطای هر فیلد در `details` آمده است. |
| 429 | `rate_limited` | سقف تعداد درخواست رد شده است؛ بعد از چند ثانیه دوباره تلاش کنید. |

</div>
</details>


<a id="email-resend-otp-relay"></a>
<details>
<summary><code>POST</code> <b>ارسال دوباره کد تأیید مقصد</b> — <code>/email/otp-relays/{id}/resend</code></summary>

<div dir="rtl">

`POST /email/otp-relays/{id}/resend`

دامنهٔ کلید: `email.manage` · سندباکس: خیر

کد تأیید مقصد را دوباره می‌فرستد.

سقف: ۵ درخواست در دقیقه. پاسخ موفق `204` است.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه بازارسال. |

**پارامترهای مسیر**

```json
{
  "id": "3"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | بازارسال پیدا نشد یا متعلق به شما نیست. |
| 429 | `rate_limited` | سقف تعداد درخواست رد شده است؛ بعد از چند ثانیه دوباره تلاش کنید. |

</div>
</details>


<a id="email-test-otp-relay"></a>
<details>
<summary><code>POST</code> <b>ارسال آزمایشی</b> — <code>/email/otp-relays/{id}/test</code></summary>

<div dir="rtl">

`POST /email/otp-relays/{id}/test`

دامنهٔ کلید: `email.manage` · سندباکس: خیر

یک کد نمونه به مقصد می‌فرستد تا مسیر را امتحان کنید.

فقط برای مقصد تأییدشده. اگر ارسال به مقصد شکست بخورد `ok: false` و متن خطا در `error` برمی‌گردد. سقف: ۵ درخواست در دقیقه.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه بازارسال. |

**پارامترهای مسیر**

```json
{
  "id": "3"
}
```

**نمونهٔ پاسخ**

```json
{
  "ok": true
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | بازارسال پیدا نشد یا متعلق به شما نیست. |
| 429 | `rate_limited` | سقف تعداد درخواست رد شده است؛ بعد از چند ثانیه دوباره تلاش کنید. |

</div>
</details>


<a id="email-toggle-otp-relay"></a>
<details>
<summary><code>PATCH</code> <b>روشن یا خاموش کردن بازارسال</b> — <code>/email/otp-relays/{id}</code></summary>

<div dir="rtl">

`PATCH /email/otp-relays/{id}`

دامنهٔ کلید: `email.manage` · سندباکس: خیر

بازارسال را بدون حذف فعال یا غیرفعال می‌کند.

پاسخ موفق `204` است.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه بازارسال. |
| `enabled` | body | `boolean` | بله | فعال یا غیرفعال. |

**پارامترهای مسیر**

```json
{
  "id": "3"
}
```

**نمونهٔ درخواست**

```json
{
  "enabled": false
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | بازارسال پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="email-delete-otp-relay"></a>
<details>
<summary><code>DELETE</code> <b>حذف بازارسال</b> — <code>/email/otp-relays/{id}</code></summary>

<div dir="rtl">

`DELETE /email/otp-relays/{id}`

دامنهٔ کلید: `email.manage` · سندباکس: خیر

بازارسال را حذف می‌کند.

پاسخ موفق `204` است.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه بازارسال. |

**پارامترهای مسیر**

```json
{
  "id": "3"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | بازارسال پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="email-sender-icon"></a>
<details>
<summary><code>GET</code> <b>آیکن فرستنده</b> — <code>/email/sender-icon/{domain}</code></summary>

<div dir="rtl">

`GET /email/sender-icon/{domain}`

دامنهٔ کلید: `email.read` · سندباکس: خیر

تصویر نمادِ دامنه فرستنده برای نمایش در صندوق.

پاسخ تصویر باینری است (نه JSON) و برای دامنه‌هایی که آیکن ندارند یک نمادِ پیش‌فرض برمی‌گردد. سقف ۳۰۰ درخواست در دقیقه.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `domain` | path | `string` | بله | دامنه، مثلاً `example.com`. |

**پارامترهای مسیر**

```json
{
  "domain": "example.com"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |

</div>
</details>
