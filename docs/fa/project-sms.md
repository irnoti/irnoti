# پیامک سازمانی (پروژه)

[← همهٔ دسته‌ها](README.md) · **فارسی** · [English](../en/project-sms.md) · [العربية](../ar/project-sms.md) · [Türkçe](../tr/project-sms.md) · [Русский](../ru/project-sms.md)

<div dir="rtl">

روی هر مورد بزنید تا باز شود.

</div>

<a id="prj-send"></a>
<details>
<summary><code>POST</code> <b>ارسال پیامک پروژه</b> — <code>/project-sms/send</code></summary>

<div dir="rtl">

`POST /project-sms/send`

دامنهٔ کلید: `project.sms.send` · سندباکس: خیر

ارسال از بسته پیامک پروژه (نه کیف پول شخصی).

همان موتور ارسال `/sms` است ولی هزینه و تاریخچه به پروژه تعلق دارد. حداکثر ۱۰۰۰ گیرنده در هر درخواست و ۱۶۰۰ نویسه متن. سقف ۶۰۰ درخواست در دقیقه. نیاز به احراز هویت کامل.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `projectId` | body | `string` | خیر | شناسه پروژه. کلید پروژه به یک پروژه بسته است و نیازی به این فیلد ندارد؛ کلید شخصی و توکن پنل باید آن را بدهند. |
| `lineId` | body | `string` | خیر | خط فرستنده؛ اگر نیاید، خط پیش‌فرض پروژه. |
| `to` | body | `string[]` | بله | شماره‌های گیرنده. |
| `text` | body | `string` | بله | متن پیام. |
| `Idempotency-Key` | header | `string` | خیر | کلید یکتا (حداکثر ۱۰۰ نویسه). ارسال دوباره با همان کلید، کار تکراری نمی‌سازد و نتیجه قبلی را برمی‌گرداند. |

**سرآیندها**

```json
{
  "Idempotency-Key": "prj-1"
}
```

**نمونهٔ درخواست**

```json
{
  "to": [
    "09121234567"
  ],
  "text": "گزارش روزانه آماده است"
}
```

**نمونهٔ پاسخ**

```json
{
  "batchId": "77",
  "count": 1,
  "totalPrice": "980",
  "replayed": false
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 400 | `project_required` | کلید شخصی بدون `projectId`. |
| 402 | `insufficient_balance` | اعتبار کافی نیست. |

</div>
</details>


<a id="prj-pattern"></a>
<details>
<summary><code>POST</code> <b>ارسال پترن پروژه</b> — <code>/project-sms/pattern</code></summary>

<div dir="rtl">

`POST /project-sms/pattern`

دامنهٔ کلید: `project.sms.send` · سندباکس: خیر

ارسال پیام الگو‌محور (مثل OTP) از بسته پروژه.

مانند `POST /sms/pattern`؛ `params` جایگزین متغیرهای قالب می‌شود (هر مقدار حداکثر ۵۰۰ نویسه). سقف ۱۲۰۰ درخواست در دقیقه.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `projectId` | body | `string` | خیر | شناسه پروژه. کلید پروژه به یک پروژه بسته است و نیازی به این فیلد ندارد؛ کلید شخصی و توکن پنل باید آن را بدهند. |
| `code` | body | `string` | بله | کد پترن. |
| `to` | body | `string` | بله | شماره گیرنده. |
| `params` | body | `object` | خیر | مقدار متغیرهای قالب، مثلاً `{ "code": "123456" }`. |
| `Idempotency-Key` | header | `string` | خیر | کلید یکتا (حداکثر ۱۰۰ نویسه). ارسال دوباره با همان کلید، کار تکراری نمی‌سازد و نتیجه قبلی را برمی‌گرداند. |

**نمونهٔ درخواست**

```json
{
  "code": "login-otp",
  "to": "09121234567",
  "params": {
    "code": "123456"
  }
}
```

**نمونهٔ پاسخ**

```json
{
  "batchId": "78",
  "count": 1,
  "totalPrice": "980",
  "replayed": false
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | پترن پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="prj-quote"></a>
<details>
<summary><code>POST</code> <b>برآورد هزینه پیامک پروژه</b> — <code>/project-sms/quote</code></summary>

<div dir="rtl">

`POST /project-sms/quote`

دامنهٔ کلید: `project.sms.read` · سندباکس: خیر

هزینه و تعداد بخش‌ها را بدون ارسال حساب می‌کند.

ورودی مثل `POST /project-sms/send` است.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `projectId` | body | `string` | خیر | شناسه پروژه. کلید پروژه به یک پروژه بسته است و نیازی به این فیلد ندارد؛ کلید شخصی و توکن پنل باید آن را بدهند. |
| `lineId` | body | `string` | خیر | خط فرستنده. |
| `to` | body | `string[]` | بله | شماره‌ها. |
| `text` | body | `string` | بله | متن. |

**نمونهٔ درخواست**

```json
{
  "to": [
    "09121234567"
  ],
  "text": "سلام"
}
```

**نمونهٔ پاسخ**

```json
{
  "count": 1,
  "parts": 1,
  "totalPrice": "980"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |

</div>
</details>


<a id="prj-messages"></a>
<details>
<summary><code>GET</code> <b>پیام‌های پروژه</b> — <code>/project-sms/messages</code></summary>

<div dir="rtl">

`GET /project-sms/messages`

دامنهٔ کلید: `project.sms.read` · سندباکس: خیر

تاریخچه پیامک‌های ارسالی پروژه، جدیدترین اول.

ساختار هر پیام مثل `GET /sms/messages` است.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `projectId` | query | `string` | خیر | شناسه پروژه. کلید پروژه به یک پروژه بسته است و نیازی به این فیلد ندارد؛ کلید شخصی و توکن پنل باید آن را بدهند. |
| `take` | query | `integer` | خیر | تعداد (۱ تا ۲۰۰). |
| `before` | query | `string` | خیر | فقط پیام‌های با شناسه کوچک‌تر. |

**پارامترهای پرس‌وجو**

```json
{
  "take": "20"
}
```

**نمونهٔ پاسخ**

```json
[
  {
    "id": "9001",
    "to": "09121234567",
    "status": "delivered",
    "totalPrice": "980"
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


<a id="prj-usage"></a>
<details>
<summary><code>GET</code> <b>مصرف بسته پروژه</b> — <code>/project-sms/usage</code></summary>

<div dir="rtl">

`GET /project-sms/usage`

دامنهٔ کلید: `project.sms.read` · سندباکس: خیر

باقی‌مانده بسته و مصرف پروژه.

مقادیر شمارشی/ریالی هستند.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `projectId` | query | `string` | خیر | شناسه پروژه. کلید پروژه به یک پروژه بسته است و نیازی به این فیلد ندارد؛ کلید شخصی و توکن پنل باید آن را بدهند. |

**نمونهٔ پاسخ**

```json
{
  "package": 10000,
  "used": 2310,
  "remaining": 7690
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |

</div>
</details>
