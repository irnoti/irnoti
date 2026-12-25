# VoIP: بوم طراحی مسیر تماس

[← همهٔ دسته‌ها](README.md) · **فارسی** · [English](../en/voip-flow.md) · [العربية](../ar/voip-flow.md) · [Türkçe](../tr/voip-flow.md) · [Русский](../ru/voip-flow.md)

<div dir="rtl">

روی هر مورد بزنید تا باز شود.

</div>

<a id="voip-flow-list"></a>
<details>
<summary><code>GET</code> <b>بوم‌های مسیر تماس</b> — <code>/voip/flows</code></summary>

<div dir="rtl">

`GET /voip/flows`

دامنهٔ کلید: `sms.read` · سندباکس: خیر

بوم ذخیره‌شده هر شماره و وضعیت انتشارش.

هر شماره حداکثر یک بوم دارد؛ پیش‌نویس و نسخه منتشرشده جدا هستند.

**نمونهٔ پاسخ**

```json
[
  {
    "numberId": "9",
    "name": "مسیر فروش",
    "published": true,
    "updatedAt": "2026-10-28T08:00:00.000Z"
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


<a id="voip-flow-get"></a>
<details>
<summary><code>GET</code> <b>بوم یک شماره</b> — <code>/voip/flows/{numberId}</code></summary>

<div dir="rtl">

`GET /voip/flows/{numberId}`

دامنهٔ کلید: `sms.read` · سندباکس: خیر

نمودار ذخیره‌شده و وضعیت.

شامل `graph` پیش‌نویس.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `numberId` | path | `string` | بله | شناسه شماره. |

**پارامترهای مسیر**

```json
{
  "numberId": "9"
}
```

**نمونهٔ پاسخ**

```json
{
  "numberId": "9",
  "name": "مسیر فروش",
  "graph": {
    "nodes": [],
    "edges": []
  },
  "published": true
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | بوم پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="voip-flow-save"></a>
<details>
<summary><code>PUT</code> <b>ذخیره پیش‌نویس بوم</b> — <code>/voip/flows/{numberId}</code></summary>

<div dir="rtl">

`PUT /voip/flows/{numberId}`

دامنهٔ کلید: `sms.send` · سندباکس: خیر

نمودار را ذخیره می‌کند (منتشر نمی‌کند).

اعتبارسنجی ساختاری انجام می‌شود و خطاها با شناسه گره برمی‌گردند. سقف ۱۲۰ در دقیقه.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `numberId` | path | `string` | بله | شناسه شماره. |
| `graph` | body | `object` | بله | نمودار بوم: `nodes` و `edges` (ساختار در راهنمای «بوم تماس»). |
| `name` | body | `string` | خیر | نام (≤۸۰). |
| `recordConsent` | body | `boolean` | خیر | تأیید اعلام ضبط (اگر گره ضبط دارد). |

**پارامترهای مسیر**

```json
{
  "numberId": "9"
}
```

**نمونهٔ درخواست**

```json
{
  "graph": {
    "nodes": [],
    "edges": []
  },
  "name": "مسیر فروش"
}
```

**نمونهٔ پاسخ**

```json
{
  "numberId": "9",
  "saved": true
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


<a id="voip-flow-delete"></a>
<details>
<summary><code>DELETE</code> <b>حذف بوم</b> — <code>/voip/flows/{numberId}</code></summary>

<div dir="rtl">

`DELETE /voip/flows/{numberId}`

دامنهٔ کلید: `sms.send` · سندباکس: خیر

بوم و نسخه منتشرشده را حذف می‌کند.

پاسخ بدون بدنه (۲۰۴).

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `numberId` | path | `string` | بله | شناسه شماره. |

**پارامترهای مسیر**

```json
{
  "numberId": "9"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | بوم پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="voip-flow-publish"></a>
<details>
<summary><code>POST</code> <b>انتشار بوم</b> — <code>/voip/flows/{numberId}/publish</code></summary>

<div dir="rtl">

`POST /voip/flows/{numberId}/publish`

دامنهٔ کلید: `sms.send` · سندباکس: خیر

نمودار را به مسیر زنده شماره کامپایل می‌کند.

اگر خطای اعتبارسنجی باشد منتشر نمی‌شود. سقف ۲۰ در دقیقه.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `numberId` | path | `string` | بله | شناسه شماره. |
| `recordConsent` | body | `boolean` | خیر | تأیید اعلام ضبط. |

**پارامترهای مسیر**

```json
{
  "numberId": "9"
}
```

**نمونهٔ درخواست**

```json
{
  "recordConsent": true
}
```

**نمونهٔ پاسخ**

```json
{
  "numberId": "9",
  "published": true
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 400 | `validation_error` | ورودی نامعتبر است (جزئیات در پاسخ). |
| 404 | `not_found` | بوم پیدا نشد یا متعلق به شما نیست. |
| 429 | `rate_limited` | تعداد درخواست از سقف مجاز بیشتر شد؛ پس از زمان `Retry-After` دوباره تلاش کنید. |

</div>
</details>


<a id="voip-flow-unpublish"></a>
<details>
<summary><code>POST</code> <b>لغو انتشار</b> — <code>/voip/flows/{numberId}/unpublish</code></summary>

<div dir="rtl">

`POST /voip/flows/{numberId}/unpublish`

دامنهٔ کلید: `sms.send` · سندباکس: خیر

مسیر زنده را برمی‌دارد و پیش‌نویس می‌ماند.

تماس‌های ورودی طبق تنظیم قبلی شماره پاسخ داده می‌شوند.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `numberId` | path | `string` | بله | شناسه شماره. |

**پارامترهای مسیر**

```json
{
  "numberId": "9"
}
```

**نمونهٔ پاسخ**

```json
{
  "numberId": "9",
  "published": false
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | بوم پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="voip-flow-import"></a>
<details>
<summary><code>POST</code> <b>درون‌ریزی مسیر موجود به بوم</b> — <code>/voip/flows/{numberId}/import</code></summary>

<div dir="rtl">

`POST /voip/flows/{numberId}/import`

دامنهٔ کلید: `sms.send` · سندباکس: خیر

مسیر فعلی شماره را به نمودار تبدیل می‌کند.

برای شروع ویرایش دیداری از تنظیمات قدیمی. سقف ۲۰ در دقیقه.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `numberId` | path | `string` | بله | شناسه شماره. |

**پارامترهای مسیر**

```json
{
  "numberId": "9"
}
```

**نمونهٔ پاسخ**

```json
{
  "numberId": "9",
  "graph": {
    "nodes": [],
    "edges": []
  }
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | شماره پیدا نشد یا متعلق به شما نیست. |
| 429 | `rate_limited` | تعداد درخواست از سقف مجاز بیشتر شد؛ پس از زمان `Retry-After` دوباره تلاش کنید. |

</div>
</details>


<a id="voip-flow-simulate"></a>
<details>
<summary><code>POST</code> <b>شبیه‌سازی تماس روی بوم</b> — <code>/voip/flows/{numberId}/simulate</code></summary>

<div dir="rtl">

`POST /voip/flows/{numberId}/simulate`

دامنهٔ کلید: `sms.read` · سندباکس: خیر

مسیر یک تماس فرضی را روی نمودار دنبال می‌کند.

بدون ایجاد تماس واقعی. `keys` کلیدهای فشرده‌شده، `unanswered` گره‌هایی که پاسخ نمی‌دهند و `at` زمان فرضی (برای شرط زمانی). سقف ۱۲۰ در دقیقه.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `numberId` | path | `string` | بله | شناسه شماره. |
| `graph` | body | `object` | خیر | نمودار آزمایشی؛ بدون آن، پیش‌نویس ذخیره‌شده. |
| `at` | body | `string (ISO 8601)` | خیر | زمان فرضی. |
| `keys` | body | `string[]` | خیر | کلیدهای فشرده‌شده به ترتیب. |
| `unanswered` | body | `string[]` | خیر | شناسه گره‌های بی‌پاسخ. |

**پارامترهای مسیر**

```json
{
  "numberId": "9"
}
```

**نمونهٔ درخواست**

```json
{
  "keys": [
    "1"
  ],
  "at": "2026-11-01T09:00:00Z"
}
```

**نمونهٔ پاسخ**

```json
{
  "steps": [
    {
      "node": "start"
    },
    {
      "node": "menu",
      "key": "1"
    },
    {
      "node": "ring-group"
    }
  ],
  "outcome": "answered"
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


<a id="voip-flow-check"></a>
<details>
<summary><code>POST</code> <b>اعتبارسنجی نمودار</b> — <code>/voip/flows/check</code></summary>

<div dir="rtl">

`POST /voip/flows/check`

دامنهٔ کلید: `sms.read` · سندباکس: خیر

نمودار را بدون ذخیره بررسی می‌کند.

خطاها و هشدارها با شناسه گره. سقف ۱۲۰ در دقیقه.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `graph` | body | `object` | بله | نمودار بوم: `nodes` و `edges` (ساختار در راهنمای «بوم تماس»). |
| `numberId` | body | `string` | خیر | شماره (برای بررسی منابع آن). |

**نمونهٔ درخواست**

```json
{
  "graph": {
    "nodes": [],
    "edges": []
  }
}
```

**نمونهٔ پاسخ**

```json
{
  "ok": true,
  "errors": [],
  "warnings": []
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 429 | `rate_limited` | تعداد درخواست از سقف مجاز بیشتر شد؛ پس از زمان `Retry-After` دوباره تلاش کنید. |

</div>
</details>


<a id="voip-flow-layout"></a>
<details>
<summary><code>POST</code> <b>چیدمان خودکار نمودار</b> — <code>/voip/flows/layout</code></summary>

<div dir="rtl">

`POST /voip/flows/layout`

دامنهٔ کلید: `sms.read` · سندباکس: خیر

مختصات گره‌ها را مرتب می‌کند.

فقط موقعیت گره‌ها عوض می‌شود. سقف ۶۰ در دقیقه.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `graph` | body | `object` | بله | نمودار بوم: `nodes` و `edges` (ساختار در راهنمای «بوم تماس»). |

**نمونهٔ درخواست**

```json
{
  "graph": {
    "nodes": [],
    "edges": []
  }
}
```

**نمونهٔ پاسخ**

```json
{
  "graph": {
    "nodes": [],
    "edges": []
  }
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 429 | `rate_limited` | تعداد درخواست از سقف مجاز بیشتر شد؛ پس از زمان `Retry-After` دوباره تلاش کنید. |

</div>
</details>


<a id="voip-flow-ai"></a>
<details>
<summary><code>POST</code> <b>پیش‌نویس هوشمند بوم</b> — <code>/voip/flows/ai/draft</code></summary>

<div dir="rtl">

`POST /voip/flows/ai/draft`

دامنهٔ کلید: `sms.send` · سندباکس: خیر

از روی توضیح فارسی یک نمودار پیشنهاد می‌دهد.

مثلاً «ساعت اداری به پشتیبانی وصل شود، بعد از آن پیام صوتی». هزینه از اعتبار هوش مصنوعی؛ سقف ساعتی دارد.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `prompt` | body | `string` | بله | توضیح مسیر (۵ تا چند هزار نویسه). |
| `graph` | body | `object` | خیر | نمودار فعلی برای اصلاح. |

**نمونهٔ درخواست**

```json
{
  "prompt": "ساعت ۸ تا ۱۷ به پشتیبانی وصل شود، در غیر این صورت پیام صوتی"
}
```

**نمونهٔ پاسخ**

```json
{
  "graph": {
    "nodes": [],
    "edges": []
  },
  "notes": []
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
