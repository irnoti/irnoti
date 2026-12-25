# VoIP: کمپین تماس و تأیید صوتی

[← همهٔ دسته‌ها](README.md) · **فارسی** · [English](../en/voip-campaign.md) · [العربية](../ar/voip-campaign.md) · [Türkçe](../tr/voip-campaign.md) · [Русский](../ru/voip-campaign.md)

<div dir="rtl">

روی هر مورد بزنید تا باز شود.

</div>

<a id="voip-camp-list"></a>
<details>
<summary><code>GET</code> <b>کمپین‌های تماس</b> — <code>/voip/campaigns</code></summary>

<div dir="rtl">

`GET /voip/campaigns`

دامنهٔ کلید: `sms.read` · سندباکس: خیر

کمپین‌های پخش پیام و نظرسنجی تلفنی.

وضعیت: پیش‌نویس، در حال اجرا، متوقف، تمام‌شده، لغوشده.

**نمونهٔ پاسخ**

```json
[
  {
    "id": "5",
    "name": "یادآوری قسط",
    "kind": "broadcast",
    "status": "running"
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


<a id="voip-camp-create"></a>
<details>
<summary><code>POST</code> <b>ساخت کمپین تماس</b> — <code>/voip/campaigns</code></summary>

<div dir="rtl">

`POST /voip/campaigns`

دامنهٔ کلید: `sms.send` · سندباکس: خیر

کمپین می‌سازد؛ با `start` شروع می‌شود.

برای نظرسنجی باید حداقل یک گزینه تعریف شود. سقف ۱۰ در دقیقه. هزینه هنگام شروع رزرو می‌شود.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `name` | body | `string` | بله | نام (≤۱۲۰). |
| `kind` | body | `string` | بله | `broadcast` (پخش پیام) یا `survey` (نظرسنجی با کلید). |
| `script` | body | `object` | بله | متن گفتار یا فایل صوتی؛ برای نظرسنجی گزینه‌ها (`options`: کلید ← برچسب). |
| `numbers` | body | `string[]` | خیر | شماره‌ها. |
| `contactGroupId` | body | `string` | خیر | گروه دفترچه. یکی از `numbers` یا `contactGroupId` الزامی است. |
| `callerId` | body | `string` | خیر | شماره نمایشی. |
| `window` | body | `object` | خیر | بازه مجاز تماس (ساعت روز). |
| `concurrency` | body | `integer` | خیر | تماس هم‌زمان (پیش‌فرض ۳). |
| `cps` | body | `integer` | خیر | تماس در ثانیه (پیش‌فرض ۱). |
| `maxAttempts` | body | `integer` | خیر | تعداد تلاش (پیش‌فرض ۲). |
| `retryDelayMin` | body | `integer` | خیر | فاصله تلاش دوباره (دقیقه، پیش‌فرض ۳۰). |

**نمونهٔ درخواست**

```json
{
  "name": "نظرسنجی رضایت",
  "kind": "survey",
  "script": {
    "text": "برای رضایت یک و برای نارضایتی دو را بزنید",
    "options": {
      "1": "راضی",
      "2": "ناراضی"
    }
  },
  "numbers": [
    "09121234567"
  ]
}
```

**نمونهٔ پاسخ**

```json
{
  "id": "5",
  "status": "draft"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 400 | `validation_error` | ورودی نامعتبر است (جزئیات در پاسخ). |
| 429 | `rate_limited` | تعداد درخواست از سقف مجاز بیشتر شد؛ پس از زمان `Retry-After` دوباره تلاش کنید. |

</div>
</details>


<a id="voip-camp-get"></a>
<details>
<summary><code>GET</code> <b>جزئیات کمپین</b> — <code>/voip/campaigns/{id}</code></summary>

<div dir="rtl">

`GET /voip/campaigns/{id}`

دامنهٔ کلید: `sms.read` · سندباکس: خیر

پیشرفت و شمارنده‌های کمپین.

پاسخ، تعداد هدف‌ها بر اساس وضعیت (`pending`، `dialing`، `answered`، `noanswer`، `failed`، `skipped`) را هم دارد.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه کمپین. |

**پارامترهای مسیر**

```json
{
  "id": "5"
}
```

**نمونهٔ پاسخ**

```json
{
  "id": "5",
  "name": "نظرسنجی رضایت",
  "status": "running",
  "counts": {
    "pending": 10,
    "answered": 32,
    "noanswer": 5
  }
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | کمپین پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="voip-camp-targets"></a>
<details>
<summary><code>GET</code> <b>مخاطبان کمپین</b> — <code>/voip/campaigns/{id}/targets</code></summary>

<div dir="rtl">

`GET /voip/campaigns/{id}/targets`

دامنهٔ کلید: `sms.read` · سندباکس: خیر

وضعیت تماس با هر شماره.

با `status` فیلتر و با `before` صفحه‌بندی می‌شود.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه کمپین. |
| `status` | query | `string` | خیر | وضعیت هدف. |
| `before` | query | `string` | خیر | فقط شناسه‌های کوچک‌تر. |

**پارامترهای مسیر**

```json
{
  "id": "5"
}
```

**نمونهٔ پاسخ**

```json
[
  {
    "id": "801",
    "number": "09121234567",
    "status": "answered",
    "dtmf": "1",
    "attempts": 1
  }
]
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | کمپین پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="voip-camp-results"></a>
<details>
<summary><code>GET</code> <b>نتایج کمپین</b> — <code>/voip/campaigns/{id}/results</code></summary>

<div dir="rtl">

`GET /voip/campaigns/{id}/results`

دامنهٔ کلید: `sms.read` · سندباکس: خیر

خلاصه نتایج و توزیع پاسخ‌های نظرسنجی.

برای هر گزینه تعداد انتخاب برمی‌گردد.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه کمپین. |

**پارامترهای مسیر**

```json
{
  "id": "5"
}
```

**نمونهٔ پاسخ**

```json
{
  "answered": 32,
  "options": {
    "1": 20,
    "2": 12
  },
  "cost": "640000"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | کمپین پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="voip-camp-start"></a>
<details>
<summary><code>POST</code> <b>شروع کمپین</b> — <code>/voip/campaigns/{id}/start</code></summary>

<div dir="rtl">

`POST /voip/campaigns/{id}/start`

دامنهٔ کلید: `sms.send` · سندباکس: خیر

کمپین را شروع می‌کند و هزینه را رزرو می‌کند.

وضعیت جدید کمپین برمی‌گردد.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه کمپین. |

**پارامترهای مسیر**

```json
{
  "id": "5"
}
```

**نمونهٔ پاسخ**

```json
{
  "id": "5",
  "status": "running"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | کمپین پیدا نشد یا متعلق به شما نیست. |
| 409 | `conflict` | وضعیت کمپین این کار را اجازه نمی‌دهد. |
| 402 | `insufficient_balance` | اعتبار کافی نیست. |

</div>
</details>


<a id="voip-camp-pause"></a>
<details>
<summary><code>POST</code> <b>توقف کمپین</b> — <code>/voip/campaigns/{id}/pause</code></summary>

<div dir="rtl">

`POST /voip/campaigns/{id}/pause`

دامنهٔ کلید: `sms.send` · سندباکس: خیر

تماس‌های جدید را متوقف می‌کند.

وضعیت جدید کمپین برمی‌گردد.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه کمپین. |

**پارامترهای مسیر**

```json
{
  "id": "5"
}
```

**نمونهٔ پاسخ**

```json
{
  "id": "5",
  "status": "paused"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | کمپین پیدا نشد یا متعلق به شما نیست. |
| 409 | `conflict` | وضعیت کمپین این کار را اجازه نمی‌دهد. |

</div>
</details>


<a id="voip-camp-cancel"></a>
<details>
<summary><code>POST</code> <b>لغو کمپین</b> — <code>/voip/campaigns/{id}/cancel</code></summary>

<div dir="rtl">

`POST /voip/campaigns/{id}/cancel`

دامنهٔ کلید: `sms.send` · سندباکس: خیر

کمپین را پایان می‌دهد و هزینه باقی‌مانده را برمی‌گرداند.

وضعیت جدید کمپین برمی‌گردد.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه کمپین. |

**پارامترهای مسیر**

```json
{
  "id": "5"
}
```

**نمونهٔ پاسخ**

```json
{
  "id": "5",
  "status": "cancelled"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | کمپین پیدا نشد یا متعلق به شما نیست. |
| 409 | `conflict` | وضعیت کمپین این کار را اجازه نمی‌دهد. |

</div>
</details>


<a id="voice-confirm-create"></a>
<details>
<summary><code>POST</code> <b>تأیید تلفنی</b> — <code>/voice-confirm</code></summary>

<div dir="rtl">

`POST /voice-confirm`

دامنهٔ کلید: `sms.send` · سندباکس: خیر

به مخاطب زنگ می‌زند تا کدی را تایپ یا گزینه‌ای را انتخاب کند.

مناسب تأیید پرداخت، سفارش یا هویت. نتیجه را با `GET /voice-confirm/{id}` بگیرید. سقف ۲۰ در دقیقه.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `to` | body | `string` | بله | شماره مخاطب. |
| `mode` | body | `string` | بله | `code` (کاربر کد را تایپ کند) یا `choice` (انتخاب با کلید). |
| `prompt` | body | `object` | بله | پیام ابتدایی: متن گفتار یا فایل صوتی. |
| `code` | body | `string` | خیر | حالت `code`: ارقام (۳ تا ۸) که کاربر باید وارد کند. |
| `options` | body | `object` | خیر | حالت `choice`: کلید ← برچسب (۲ تا ۹ گزینه). |
| `transfers` | body | `object` | خیر | حالت `choice`: کلید ← داخلی برای وصل شدن. |

**نمونهٔ درخواست**

```json
{
  "to": "09121234567",
  "mode": "choice",
  "prompt": {
    "text": "سفارش شما را تأیید می‌کنید؟ یک برای بله و دو برای خیر"
  },
  "options": {
    "1": "بله",
    "2": "خیر"
  }
}
```

**نمونهٔ پاسخ**

```json
{
  "id": "17",
  "status": "calling"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 400 | `validation_error` | ورودی نامعتبر است (جزئیات در پاسخ). |
| 402 | `insufficient_balance` | اعتبار کافی نیست. |
| 429 | `rate_limited` | تعداد درخواست از سقف مجاز بیشتر شد؛ پس از زمان `Retry-After` دوباره تلاش کنید. |

</div>
</details>


<a id="voice-confirm-list"></a>
<details>
<summary><code>GET</code> <b>فهرست تأییدهای تلفنی</b> — <code>/voice-confirm</code></summary>

<div dir="rtl">

`GET /voice-confirm`

دامنهٔ کلید: `sms.read` · سندباکس: خیر

تأییدهای اخیر و وضعیتشان.

وضعیت: `calling`، `confirmed`، `rejected`، `no_answer`، `failed`.

**نمونهٔ پاسخ**

```json
[
  {
    "id": "17",
    "to": "09121234567",
    "status": "confirmed",
    "answer": "1"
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


<a id="voice-confirm-get"></a>
<details>
<summary><code>GET</code> <b>نتیجه تأیید تلفنی</b> — <code>/voice-confirm/{id}</code></summary>

<div dir="rtl">

`GET /voice-confirm/{id}`

دامنهٔ کلید: `sms.read` · سندباکس: خیر

وضعیت و پاسخ مخاطب.

در حالت `code` نتیجه فقط تأیید یا رد است، نه کد وارد‌شده.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه تأیید. |

**پارامترهای مسیر**

```json
{
  "id": "17"
}
```

**نمونهٔ پاسخ**

```json
{
  "id": "17",
  "status": "confirmed",
  "answer": "1"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | تأیید پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="voip-otp-voices"></a>
<details>
<summary><code>GET</code> <b>صداهای کد تأیید صوتی</b> — <code>/voip/otp-voices</code></summary>

<div dir="rtl">

`GET /voip/otp-voices`

دامنهٔ کلید: `sms.read` · سندباکس: خیر

فهرست صداهای آماده OTP صوتی.

مقدار `code` را در فیلد `voice` مسیر `POST /voip/otp` بدهید؛ بدون آن صدای پیش‌فرض استفاده می‌شود.

**نمونهٔ پاسخ**

```json
[
  {
    "code": "fa-female",
    "nameFa": "فارسی - خانم",
    "description": null,
    "isDefault": true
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
