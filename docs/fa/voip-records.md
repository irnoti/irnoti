# VoIP: ضبط مکالمه و پیام صوتی

[← همهٔ دسته‌ها](README.md) · **فارسی** · [English](../en/voip-records.md) · [العربية](../ar/voip-records.md) · [Türkçe](../tr/voip-records.md) · [Русский](../ru/voip-records.md)

<div dir="rtl">

روی هر مورد بزنید تا باز شود.

</div>

<a id="voip-rec-list"></a>
<details>
<summary><code>GET</code> <b>ضبط‌ها و پیام‌های صوتی</b> — <code>/voip/recordings</code></summary>

<div dir="rtl">

`GET /voip/recordings`

دامنهٔ کلید: `sms.read` · سندباکس: خیر

ضبط مکالمه‌ها و صندوق پیام صوتی.

`kind=call|voicemail`، `unheard=1` فقط نشنیده‌ها، `search` در شماره و متن رونویسی.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `kind` | query | `string` | خیر | `call` یا `voicemail`. |
| `search` | query | `string` | خیر | عبارت (۲ تا ۱۰۰ نویسه). |
| `before` | query | `string` | خیر | فقط شناسه‌های کوچک‌تر. |
| `unheard` | query | `string` | خیر | `1` یا `true`. |

**پارامترهای پرس‌وجو**

```json
{
  "kind": "voicemail",
  "unheard": "1"
}
```

**نمونهٔ پاسخ**

```json
[
  {
    "id": "33",
    "kind": "voicemail",
    "from": "09121234567",
    "durationSec": 24,
    "heard": false,
    "transcript": null,
    "createdAt": "2026-10-30T09:12:00.000Z"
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


<a id="voip-rec-get"></a>
<details>
<summary><code>GET</code> <b>جزئیات ضبط</b> — <code>/voip/recordings/{id}</code></summary>

<div dir="rtl">

`GET /voip/recordings/{id}`

دامنهٔ کلید: `sms.read` · سندباکس: خیر

مشخصات یک ضبط یا پیام صوتی.

فایل صوتی با لینک موقت (`link`) دریافت می‌شود.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه ضبط. |

**پارامترهای مسیر**

```json
{
  "id": "33"
}
```

**نمونهٔ پاسخ**

```json
{
  "id": "33",
  "kind": "voicemail",
  "durationSec": 24,
  "transcript": null
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | ضبط پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="voip-rec-link"></a>
<details>
<summary><code>POST</code> <b>لینک موقت شنیدن</b> — <code>/voip/recordings/{id}/link</code></summary>

<div dir="rtl">

`POST /voip/recordings/{id}/link`

دامنهٔ کلید: `sms.read` · سندباکس: خیر

نشانی کوتاه‌مدت و بدون کلید برای پخش فایل.

لینک پس از `expiresAt` منقضی می‌شود؛ آن را برای کاربر نهایی بسازید، نه ذخیره دائمی.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه ضبط. |

**پارامترهای مسیر**

```json
{
  "id": "33"
}
```

**نمونهٔ پاسخ**

```json
{
  "url": "/api/v1/public/voip-recordings/tok_abc",
  "expiresAt": "2026-10-30T10:30:00.000Z"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | ضبط پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="voip-rec-transcribe"></a>
<details>
<summary><code>POST</code> <b>رونویسی ضبط</b> — <code>/voip/recordings/{id}/transcribe</code></summary>

<div dir="rtl">

`POST /voip/recordings/{id}/transcribe`

دامنهٔ کلید: `sms.send` · سندباکس: خیر

ضبط را به متن تبدیل می‌کند.

هزینه از اعتبار هوش مصنوعی کسر می‌شود. سقف ۲۰ در دقیقه.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه ضبط. |

**پارامترهای مسیر**

```json
{
  "id": "33"
}
```

**نمونهٔ پاسخ**

```json
{
  "id": "33",
  "transcript": "سلام، لطفاً با من تماس بگیرید."
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | ضبط پیدا نشد یا متعلق به شما نیست. |
| 402 | `insufficient_balance` | اعتبار کافی نیست. |
| 429 | `rate_limited` | تعداد درخواست از سقف مجاز بیشتر شد؛ پس از زمان `Retry-After` دوباره تلاش کنید. |

</div>
</details>


<a id="voip-rec-delete"></a>
<details>
<summary><code>DELETE</code> <b>حذف ضبط</b> — <code>/voip/recordings/{id}</code></summary>

<div dir="rtl">

`DELETE /voip/recordings/{id}`

دامنهٔ کلید: `sms.send` · سندباکس: خیر

ضبط را برای همیشه حذف می‌کند.

پاسخ بدون بدنه (۲۰۴).

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه ضبط. |

**پارامترهای مسیر**

```json
{
  "id": "33"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | ضبط پیدا نشد یا متعلق به شما نیست. |

</div>
</details>
