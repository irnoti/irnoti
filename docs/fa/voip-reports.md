# VoIP: گزارش و فهرست مسدودی

[← همهٔ دسته‌ها](README.md) · **فارسی** · [English](../en/voip-reports.md) · [العربية](../ar/voip-reports.md) · [Türkçe](../tr/voip-reports.md) · [Русский](../ru/voip-reports.md)

<div dir="rtl">

روی هر مورد بزنید تا باز شود.

</div>

<a id="voip-rep-summary"></a>
<details>
<summary><code>GET</code> <b>خلاصه تماس‌ها</b> — <code>/voip/reports/summary</code></summary>

<div dir="rtl">

`GET /voip/reports/summary`

دامنهٔ کلید: `sms.read` · سندباکس: خیر

شمار و مدت تماس‌ها در بازه.

تفکیک بر اساس جهت و وضعیت و جمع هزینه.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `from` | query | `string (ISO 8601)` | بله | آغاز بازه. |
| `to` | query | `string (ISO 8601)` | بله | پایان بازه. |

**پارامترهای پرس‌وجو**

```json
{
  "from": "2026-10-01T00:00:00Z",
  "to": "2026-10-30T00:00:00Z"
}
```

**نمونهٔ پاسخ**

```json
{
  "total": 540,
  "answered": 410,
  "missed": 90,
  "failed": 40,
  "totalSeconds": 61200,
  "cost": "4200000"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 400 | `validation_error` | ورودی نامعتبر است (جزئیات در پاسخ). |

</div>
</details>


<a id="voip-rep-calls"></a>
<details>
<summary><code>GET</code> <b>گزارش تماس‌ها</b> — <code>/voip/reports/calls</code></summary>

<div dir="rtl">

`GET /voip/reports/calls`

دامنهٔ کلید: `sms.read` · سندباکس: خیر

جزئیات هر تماس (CDR) با فیلتر.

برای صفحه‌بندی از `before` استفاده کنید.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `from` | query | `string (ISO 8601)` | بله | آغاز بازه. |
| `to` | query | `string (ISO 8601)` | بله | پایان بازه. |
| `direction` | query | `string` | خیر | `in`، `out` یا `int`. |
| `status` | query | `string` | خیر | `ringing`، `answered`، `missed` یا `failed`. |
| `cause` | query | `string` | خیر | علت قطع. |
| `region` | query | `string` | خیر | منطقه. |
| `q` | query | `string` | خیر | بخشی از شماره. |
| `before` | query | `string` | خیر | فقط شناسه‌های کوچک‌تر. |

**پارامترهای پرس‌وجو**

```json
{
  "from": "2026-10-01T00:00:00Z",
  "to": "2026-10-30T00:00:00Z"
}
```

**نمونهٔ پاسخ**

```json
[
  {
    "id": "120",
    "direction": "out",
    "from": "02112345678",
    "to": "09121234567",
    "status": "answered",
    "durationSec": 62,
    "price": "1240",
    "startedAt": "2026-10-29T10:00:00.000Z"
  }
]
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 400 | `validation_error` | ورودی نامعتبر است (جزئیات در پاسخ). |

</div>
</details>


<a id="voip-rep-csv"></a>
<details>
<summary><code>GET</code> <b>خروجی CSV تماس‌ها</b> — <code>/voip/reports/calls.csv</code></summary>

<div dir="rtl">

`GET /voip/reports/calls.csv`

دامنهٔ کلید: `sms.read` · سندباکس: خیر

همان گزارش تماس‌ها به‌صورت فایل CSV.

پاسخ `text/csv` و ضمیمه با نام `calls.csv` است. سقف ۱۰ درخواست در دقیقه.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `from` | query | `string (ISO 8601)` | بله | آغاز بازه. |
| `to` | query | `string (ISO 8601)` | بله | پایان بازه. |
| `direction` | query | `string` | خیر | `in`، `out` یا `int`. |
| `status` | query | `string` | خیر | `ringing`، `answered`، `missed` یا `failed`. |
| `cause` | query | `string` | خیر | علت قطع. |
| `region` | query | `string` | خیر | منطقه. |
| `q` | query | `string` | خیر | بخشی از شماره. |

**پارامترهای پرس‌وجو**

```json
{
  "from": "2026-10-01T00:00:00Z",
  "to": "2026-10-30T00:00:00Z"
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


<a id="voip-block-list"></a>
<details>
<summary><code>GET</code> <b>فهرست مسدودی</b> — <code>/voip/blocklist</code></summary>

<div dir="rtl">

`GET /voip/blocklist`

دامنهٔ کلید: `sms.read` · سندباکس: خیر

شماره‌هایی که تماسشان رد می‌شود.

شامل مسدودی‌های حساب شما و مسدودی سراسری.

**نمونهٔ پاسخ**

```json
[
  {
    "id": "9",
    "number": "09120000000",
    "reason": "مزاحم"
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


<a id="voip-block-add"></a>
<details>
<summary><code>POST</code> <b>مسدود کردن شماره</b> — <code>/voip/blocklist</code></summary>

<div dir="rtl">

`POST /voip/blocklist`

دامنهٔ کلید: `sms.send` · سندباکس: خیر

شماره را به فهرست مسدودی اضافه می‌کند.

تماس ورودی از آن شماره رد می‌شود و از تماس خروجی به آن جلوگیری می‌شود.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `number` | body | `string` | بله | شماره (۵ تا ۲۰ رقم). |
| `reason` | body | `string` | خیر | دلیل (≤۱۲۰). |

**نمونهٔ درخواست**

```json
{
  "number": "09120000000",
  "reason": "مزاحم"
}
```

**نمونهٔ پاسخ**

```json
{
  "id": "9",
  "number": "09120000000"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 400 | `validation_error` | ورودی نامعتبر است (جزئیات در پاسخ). |

</div>
</details>


<a id="voip-block-remove"></a>
<details>
<summary><code>DELETE</code> <b>رفع مسدودی</b> — <code>/voip/blocklist/{id}</code></summary>

<div dir="rtl">

`DELETE /voip/blocklist/{id}`

دامنهٔ کلید: `sms.send` · سندباکس: خیر

شماره را از فهرست مسدودی بیرون می‌آورد.

پاسخ بدون بدنه (۲۰۴).

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه مسدودی. |

**پارامترهای مسیر**

```json
{
  "id": "9"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | مورد پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="voip-pricing-mine"></a>
<details>
<summary><code>GET</code> <b>تعرفه VoIP حساب من</b> — <code>/voip/pricing</code></summary>

<div dir="rtl">

`GET /voip/pricing`

دامنهٔ کلید: `sms.read` · سندباکس: خیر

طرح، قیمت ماهانه سرور و وضعیت پرداخت VoIP شما.

مبالغ ریال و رشته‌اند. برای نرخ هر دقیقه تماس از `GET /voip/price` استفاده کنید.

**نمونهٔ پاسخ**

```json
{
  "plan": "standard",
  "monthlyFee": "1500000",
  "paidUntil": "2026-11-30T00:00:00.000Z",
  "status": "active"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |

</div>
</details>
