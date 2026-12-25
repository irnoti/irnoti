# VoIP: اعلان تماس و کدهای شماره‌گیری

[← همهٔ دسته‌ها](README.md) · **فارسی** · [English](../en/voip-notify.md) · [العربية](../ar/voip-notify.md) · [Türkçe](../tr/voip-notify.md) · [Русский](../ru/voip-notify.md)

<div dir="rtl">

روی هر مورد بزنید تا باز شود.

</div>

<a id="voip-secret-list"></a>
<details>
<summary><code>GET</code> <b>رمزهای امضای وب‌هوک</b> — <code>/voip/notify/secrets</code></summary>

<div dir="rtl">

`GET /voip/notify/secrets`

دامنهٔ کلید: `sms.read` · سندباکس: خیر

رمزهایی که با آن‌ها اعلان‌های وب‌هوک تماس امضا می‌شود.

مقدار رمز برنمی‌گردد.

**نمونهٔ پاسخ**

```json
[
  {
    "id": "3",
    "name": "CRM",
    "createdAt": "2026-10-01T08:00:00.000Z"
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


<a id="voip-secret-create"></a>
<details>
<summary><code>POST</code> <b>ساخت رمز امضا</b> — <code>/voip/notify/secrets</code></summary>

<div dir="rtl">

`POST /voip/notify/secrets`

دامنهٔ کلید: `sms.send` · سندباکس: خیر

رمز جدید می‌سازد و فقط همین یک بار نمایش می‌دهد.

اگر `value` ندهید خودکار ساخته می‌شود (۱۶ تا ۲۰۰ نویسه). سقف ۲۰ در دقیقه.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `name` | body | `string` | بله | نام (≤۶۰). |
| `value` | body | `string` | خیر | مقدار دلخواه. |

**نمونهٔ درخواست**

```json
{
  "name": "CRM"
}
```

**نمونهٔ پاسخ**

```json
{
  "id": "3",
  "name": "CRM",
  "value": "whsec_…"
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


<a id="voip-secret-delete"></a>
<details>
<summary><code>DELETE</code> <b>حذف رمز امضا</b> — <code>/voip/notify/secrets/{id}</code></summary>

<div dir="rtl">

`DELETE /voip/notify/secrets/{id}`

دامنهٔ کلید: `sms.send` · سندباکس: خیر

رمز را حذف می‌کند.

پاسخ بدون بدنه (۲۰۴). اعلان‌هایی که از آن استفاده می‌کردند دیگر امضا نمی‌شوند.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه رمز. |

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
| 404 | `not_found` | رمز پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="voip-notify-jobs"></a>
<details>
<summary><code>GET</code> <b>اعلان‌های اخیر</b> — <code>/voip/notify/jobs</code></summary>

<div dir="rtl">

`GET /voip/notify/jobs`

دامنهٔ کلید: `sms.read` · سندباکس: خیر

آخرین اعلان‌های ارسال‌شده (وب‌هوک، پیامک، ایمیل) برای تماس‌ها.

هر اعلان یک کار ذخیره‌شده است (برای هر تماس و مرحله یک‌بار) که تا چند بار تلاش می‌شود. تماس هرگز منتظر آن نمی‌ماند.

**نمونهٔ پاسخ**

```json
[
  {
    "id": "41",
    "channel": "webhook",
    "status": "sent",
    "attempts": 1,
    "createdAt": "2026-10-30T09:00:00.000Z"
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


<a id="voip-da-list"></a>
<details>
<summary><code>GET</code> <b>کدهای شماره‌گیری</b> — <code>/voip/dial-actions</code></summary>

<div dir="rtl">

`GET /voip/dial-actions`

دامنهٔ کلید: `sms.read` · سندباکس: خیر

کدهایی که با شماره‌گیری روی سافت‌فون یک اعلان را فعال می‌کنند.

مثلاً شماره‌گیری `*77` در حین تماس، وضعیت را به CRM می‌فرستد.

**نمونهٔ پاسخ**

```json
[
  {
    "id": "5",
    "code": "*77",
    "name": "اعلان به CRM",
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


<a id="voip-da-create"></a>
<details>
<summary><code>POST</code> <b>ساخت کد شماره‌گیری</b> — <code>/voip/dial-actions</code></summary>

<div dir="rtl">

`POST /voip/dial-actions`

دامنهٔ کلید: `sms.send` · سندباکس: خیر

کد و اعلان جدید.

سقف ۲۰ در دقیقه.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `code` | body | `string` | بله | کد شماره‌گیری (مثلاً `*77`). |
| `name` | body | `string` | بله | نام (≤۸۰). |
| `notify` | body | `object` | بله | تعریف اعلان: کانال (`webhook`، `sms` یا `email`) و مقصد. |
| `enabled` | body | `boolean` | خیر | فعال (پیش‌فرض true). |

**نمونهٔ درخواست**

```json
{
  "code": "*77",
  "name": "اعلان به CRM",
  "notify": {
    "channel": "webhook",
    "url": "https://crm.example.com/hook",
    "secretId": "3"
  },
  "enabled": true
}
```

**نمونهٔ پاسخ**

```json
{
  "id": "5",
  "code": "*77"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 400 | `validation_error` | ورودی نامعتبر است (جزئیات در پاسخ). |
| 409 | `conflict` | این کد قبلاً تعریف شده است. |
| 429 | `rate_limited` | تعداد درخواست از سقف مجاز بیشتر شد؛ پس از زمان `Retry-After` دوباره تلاش کنید. |

</div>
</details>


<a id="voip-da-update"></a>
<details>
<summary><code>PUT</code> <b>ویرایش کد شماره‌گیری</b> — <code>/voip/dial-actions/{id}</code></summary>

<div dir="rtl">

`PUT /voip/dial-actions/{id}`

دامنهٔ کلید: `sms.send` · سندباکس: خیر

تعریف را بازنویسی می‌کند.

پاسخ بدون بدنه (۲۰۴).

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه کد. |
| `code` | body | `string` | بله | کد شماره‌گیری (مثلاً `*77`). |
| `name` | body | `string` | بله | نام (≤۸۰). |
| `notify` | body | `object` | بله | تعریف اعلان: کانال (`webhook`، `sms` یا `email`) و مقصد. |
| `enabled` | body | `boolean` | خیر | فعال (پیش‌فرض true). |

**پارامترهای مسیر**

```json
{
  "id": "5"
}
```

**نمونهٔ درخواست**

```json
{
  "code": "*77",
  "name": "اعلان به CRM",
  "notify": {
    "channel": "webhook",
    "url": "https://crm.example.com/hook",
    "secretId": "3"
  },
  "enabled": true
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 400 | `validation_error` | ورودی نامعتبر است (جزئیات در پاسخ). |
| 404 | `not_found` | کد پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="voip-da-delete"></a>
<details>
<summary><code>DELETE</code> <b>حذف کد شماره‌گیری</b> — <code>/voip/dial-actions/{id}</code></summary>

<div dir="rtl">

`DELETE /voip/dial-actions/{id}`

دامنهٔ کلید: `sms.send` · سندباکس: خیر

کد را حذف می‌کند.

پاسخ بدون بدنه (۲۰۴).

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه کد. |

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
| 404 | `not_found` | کد پیدا نشد یا متعلق به شما نیست. |

</div>
</details>
