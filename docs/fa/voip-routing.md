# VoIP: مسیر ورودی، گروه زنگ، IVR، شرط زمانی و داخلی

[← همهٔ دسته‌ها](README.md) · **فارسی** · [English](../en/voip-routing.md) · [العربية](../ar/voip-routing.md) · [Türkçe](../tr/voip-routing.md) · [Русский](../ru/voip-routing.md)

<div dir="rtl">

روی هر مورد بزنید تا باز شود.

</div>

<a id="voip-routing-guide"></a>
<details>
<summary>📘 <b>راهنمای مسیر ورودی و مرکز تلفن</b></summary>

<div dir="rtl">

مسیر تماس ورودی هر شماره شما از اجزای زیر ساخته می‌شود:

1. **مسیر شماره** (`/voip/routes`): مقصد نهایی تماس.
2. **گروه زنگ** (`/voip/groups`): پخش بین چند نفر یا سافت‌فون.
3. **IVR** (`/voip/ivrs`): منوی «برای فروش یک را بزنید».
4. **شرط زمانی** (`/voip/time-conditions`): ساعت اداری و تعطیلات.
5. **داخلی** (`/voip/extensions`) و **حساب SIP** (`/voip/sip-accounts`) برای سافت‌فون کارمندان.

برای طراحی دیداری و آزمایش بدون تماس واقعی از بوم (`/voip/flows`) استفاده کنید: ذخیره پیش‌نویس، `check`، `simulate`، سپس `publish`. هر مسیری که ضبط دارد باید `recordConsent: true` بگیرد.

**ترتیب پیشنهادی:** حساب SIP ← داخلی ← گروه زنگ ← IVR ← شرط زمانی ← مسیر شماره (یا همه را در بوم بسازید و منتشر کنید).


</div>
</details>


<a id="voip-routes"></a>
<details>
<summary><code>GET</code> <b>مسیر تماس شماره‌ها</b> — <code>/voip/routes</code></summary>

<div dir="rtl">

`GET /voip/routes`

دامنهٔ کلید: `sms.read` · سندباکس: خیر

مسیر تماس ورودیِ شماره‌های شما.

برای هر شماره خریداری‌شده، پیکربندی مسیر (زنگ‌خوردن گوشی، IVR، شرط زمانی …) و فعال بودنش. همه مسیرهای VoIP با دامنه `sms.read` (خواندن) و `sms.send` (تغییر) کار می‌کنند و نیاز به امکان VoIP در گروه کاربری دارند. کلید پروژه به این مسیرها دسترسی ندارد.

**نمونهٔ پاسخ**

```json
[
  {
    "numberId": "9",
    "number": "02112345678",
    "enabled": true,
    "config": {
      "type": "forward",
      "to": [
        "09121234567"
      ]
    }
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


<a id="voip-route-put"></a>
<details>
<summary><code>PUT</code> <b>تنظیم مسیر یک شماره</b> — <code>/voip/routes/{numberId}</code></summary>

<div dir="rtl">

`PUT /voip/routes/{numberId}`

دامنهٔ کلید: `sms.send` · سندباکس: خیر

مسیر تماس ورودی یک شماره را ذخیره می‌کند.

`config` توصیف مسیر است (مقصد مستقیم، گروه زنگ، IVR یا شرط زمانی). اگر ضبط تماس در مسیر هست باید `recordConsent: true` بدهید؛ یعنی هر دو طرف از ضبط مطلع می‌شوند.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `numberId` | path | `string` | بله | شناسه شماره خریداری‌شده. |
| `config` | body | `object` | بله | پیکربندی مسیر. |
| `recordConsent` | body | `boolean` | خیر | تأیید اعلام ضبط به طرفین. |
| `enabled` | body | `boolean` | خیر | فعال/غیرفعال. |

**پارامترهای مسیر**

```json
{
  "numberId": "9"
}
```

**نمونهٔ درخواست**

```json
{
  "config": {
    "type": "forward",
    "to": [
      "09121234567"
    ]
  },
  "enabled": true
}
```

**نمونهٔ پاسخ**

```json
{
  "numberId": "9",
  "enabled": true
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 400 | `validation_error` | ورودی نامعتبر است (جزئیات در پاسخ). |
| 404 | `not_found` | شماره پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="voip-route-delete"></a>
<details>
<summary><code>DELETE</code> <b>حذف مسیر شماره</b> — <code>/voip/routes/{numberId}</code></summary>

<div dir="rtl">

`DELETE /voip/routes/{numberId}`

دامنهٔ کلید: `sms.send` · سندباکس: خیر

مسیر شماره را برمی‌دارد.

پاسخ بدون بدنه (۲۰۴). شماره همچنان مال شماست ولی تماس ورودی پاسخ داده نمی‌شود.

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
| 404 | `not_found` | شماره پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="voip-route-preview"></a>
<details>
<summary><code>GET</code> <b>پیش‌نمایش مسیر در یک زمان</b> — <code>/voip/routes/{numberId}/preview</code></summary>

<div dir="rtl">

`GET /voip/routes/{numberId}/preview`

دامنهٔ کلید: `sms.read` · سندباکس: خیر

نشان می‌دهد در زمان داده‌شده تماس به کجا می‌رود.

برای بررسی شرط‌های زمانی و تعطیلات. `at` را به ISO 8601 بدهید؛ پیش‌فرض همین حالا.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `numberId` | path | `string` | بله | شناسه شماره. |
| `at` | query | `string (ISO 8601)` | خیر | زمان فرضی. |

**پارامترهای مسیر**

```json
{
  "numberId": "9"
}
```

**پارامترهای پرس‌وجو**

```json
{
  "at": "2026-11-01T20:00:00Z"
}
```

**نمونهٔ پاسخ**

```json
{
  "destination": {
    "type": "voicemail"
  },
  "reason": "خارج از ساعت کاری"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | شماره پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="voip-groups"></a>
<details>
<summary><code>GET</code> <b>گروه‌های زنگ</b> — <code>/voip/groups</code></summary>

<div dir="rtl">

`GET /voip/groups`

دامنهٔ کلید: `sms.read` · سندباکس: خیر

گروه‌هایی که تماس را بین چند نفر پخش می‌کنند.

اعضا شماره تلفن یا یکی از سافت‌فون‌های خودتان هستند.

**نمونهٔ پاسخ**

```json
[
  {
    "id": "4",
    "name": "پشتیبانی",
    "strategy": "ring_all",
    "members": [
      "09121234567",
      "sip:2"
    ],
    "ringTimeoutSec": 25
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


<a id="voip-group-create"></a>
<details>
<summary><code>POST</code> <b>ساخت گروه زنگ</b> — <code>/voip/groups</code></summary>

<div dir="rtl">

`POST /voip/groups`

دامنهٔ کلید: `sms.send` · سندباکس: خیر

گروه زنگ جدید.

سپس در مسیر شماره یا IVR به آن ارجاع بدهید.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `name` | body | `string` | بله | نام گروه (≤۸۰). |
| `strategy` | body | `string` | خیر | روش زنگ؛ پیش‌فرض `ring_all` (همه هم‌زمان). |
| `members` | body | `string[]` | بله | شماره‌ها یا `sip:<شناسه حساب>` (۱ تا ۲۰ عضو). |
| `ringTimeoutSec` | body | `integer` | خیر | مهلت زنگ (۵ تا ۱۲۰ ثانیه، پیش‌فرض ۲۵). |

**نمونهٔ درخواست**

```json
{
  "name": "پشتیبانی",
  "members": [
    "09121234567",
    "sip:2"
  ],
  "ringTimeoutSec": 25
}
```

**نمونهٔ پاسخ**

```json
{
  "id": "4",
  "name": "پشتیبانی"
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


<a id="voip-group-update"></a>
<details>
<summary><code>PUT</code> <b>ویرایش گروه زنگ</b> — <code>/voip/groups/{id}</code></summary>

<div dir="rtl">

`PUT /voip/groups/{id}`

دامنهٔ کلید: `sms.send` · سندباکس: خیر

گروه را به‌طور کامل بازنویسی می‌کند.

پاسخ بدون بدنه (۲۰۴).

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه گروه. |
| `name` | body | `string` | بله | نام گروه (≤۸۰). |
| `strategy` | body | `string` | خیر | روش زنگ؛ پیش‌فرض `ring_all` (همه هم‌زمان). |
| `members` | body | `string[]` | بله | شماره‌ها یا `sip:<شناسه حساب>` (۱ تا ۲۰ عضو). |
| `ringTimeoutSec` | body | `integer` | خیر | مهلت زنگ (۵ تا ۱۲۰ ثانیه، پیش‌فرض ۲۵). |

**پارامترهای مسیر**

```json
{
  "id": "4"
}
```

**نمونهٔ درخواست**

```json
{
  "name": "پشتیبانی",
  "members": [
    "09121234567"
  ],
  "ringTimeoutSec": 30
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 400 | `validation_error` | ورودی نامعتبر است (جزئیات در پاسخ). |
| 404 | `not_found` | گروه پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="voip-group-delete"></a>
<details>
<summary><code>DELETE</code> <b>حذف گروه زنگ</b> — <code>/voip/groups/{id}</code></summary>

<div dir="rtl">

`DELETE /voip/groups/{id}`

دامنهٔ کلید: `sms.send` · سندباکس: خیر

گروه را حذف می‌کند.

پاسخ بدون بدنه (۲۰۴). اگر مسیری به آن ارجاع دارد باید اول اصلاح شود.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه گروه. |

**پارامترهای مسیر**

```json
{
  "id": "4"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | گروه پیدا نشد یا متعلق به شما نیست. |
| 409 | `conflict` | گروه در مسیر یا IVR استفاده می‌شود. |

</div>
</details>


<a id="voip-ivrs"></a>
<details>
<summary><code>GET</code> <b>منوهای صوتی (IVR)</b> — <code>/voip/ivrs</code></summary>

<div dir="rtl">

`GET /voip/ivrs`

دامنهٔ کلید: `sms.read` · سندباکس: خیر

منوهای تعاملی ساخته‌شده.

هر IVR یک درخت از پیام و گزینه‌هاست.

**نمونهٔ پاسخ**

```json
[
  {
    "id": "6",
    "name": "منوی اصلی"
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


<a id="voip-ivr-create"></a>
<details>
<summary><code>POST</code> <b>ساخت IVR</b> — <code>/voip/ivrs</code></summary>

<div dir="rtl">

`POST /voip/ivrs`

دامنهٔ کلید: `sms.send` · سندباکس: خیر

منوی صوتی جدید.

برای طراحی دیداری از بوم (`/voip/flows`) هم می‌توانید استفاده کنید.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `name` | body | `string` | بله | نام (≤۸۰). |
| `tree` | body | `object` | بله | درخت منو: پیام خوش‌آمد، گزینه‌ها (کلید ۰ تا ۹) و مقصد هر کدام. |

**نمونهٔ درخواست**

```json
{
  "name": "منوی اصلی",
  "tree": {
    "prompt": {
      "type": "tts",
      "text": "برای فروش یک و برای پشتیبانی دو را بزنید"
    },
    "options": {
      "1": {
        "type": "forward",
        "to": [
          "09121234567"
        ]
      },
      "2": {
        "type": "group",
        "id": "4"
      }
    }
  }
}
```

**نمونهٔ پاسخ**

```json
{
  "id": "6",
  "name": "منوی اصلی"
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


<a id="voip-ivr-update"></a>
<details>
<summary><code>PUT</code> <b>ویرایش IVR</b> — <code>/voip/ivrs/{id}</code></summary>

<div dir="rtl">

`PUT /voip/ivrs/{id}`

دامنهٔ کلید: `sms.send` · سندباکس: خیر

IVR را بازنویسی می‌کند.

پاسخ بدون بدنه (۲۰۴).

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه IVR. |
| `name` | body | `string` | بله | نام (≤۸۰). |
| `tree` | body | `object` | بله | درخت منو: پیام خوش‌آمد، گزینه‌ها (کلید ۰ تا ۹) و مقصد هر کدام. |

**پارامترهای مسیر**

```json
{
  "id": "6"
}
```

**نمونهٔ درخواست**

```json
{
  "name": "منوی اصلی",
  "tree": {
    "prompt": {
      "type": "tts",
      "text": "برای فروش یک و برای پشتیبانی دو را بزنید"
    },
    "options": {
      "1": {
        "type": "forward",
        "to": [
          "09121234567"
        ]
      },
      "2": {
        "type": "group",
        "id": "4"
      }
    }
  }
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 400 | `validation_error` | ورودی نامعتبر است (جزئیات در پاسخ). |
| 404 | `not_found` | IVR پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="voip-ivr-delete"></a>
<details>
<summary><code>DELETE</code> <b>حذف IVR</b> — <code>/voip/ivrs/{id}</code></summary>

<div dir="rtl">

`DELETE /voip/ivrs/{id}`

دامنهٔ کلید: `sms.send` · سندباکس: خیر

IVR را حذف می‌کند.

پاسخ بدون بدنه (۲۰۴).

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه IVR. |

**پارامترهای مسیر**

```json
{
  "id": "6"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | IVR پیدا نشد یا متعلق به شما نیست. |
| 409 | `conflict` | IVR در مسیر استفاده می‌شود. |

</div>
</details>


<a id="voip-tc-list"></a>
<details>
<summary><code>GET</code> <b>شرط‌های زمانی</b> — <code>/voip/time-conditions</code></summary>

<div dir="rtl">

`GET /voip/time-conditions`

دامنهٔ کلید: `sms.read` · سندباکس: خیر

قاعده‌هایی که مقصد تماس را بر اساس ساعت و تعطیلات عوض می‌کنند.

تا ۵۰ شرط.

**نمونهٔ پاسخ**

```json
[
  {
    "id": "2",
    "name": "ساعت اداری"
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


<a id="voip-tc-create"></a>
<details>
<summary><code>POST</code> <b>ساخت شرط زمانی</b> — <code>/voip/time-conditions</code></summary>

<div dir="rtl">

`POST /voip/time-conditions`

دامنهٔ کلید: `sms.send` · سندباکس: خیر

شرط زمانی جدید.

داخل ساعات `matchDest` و خارج از آن (یا در تعطیلات) `elseDest` اجرا می‌شود.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `name` | body | `string` | بله | نام (≤۸۰). |
| `hours` | body | `object` | بله | ساعات کاری هفتگی برای هر روز. |
| `holidays` | body | `object[]` | خیر | تعطیلات (تاریخ). |
| `matchDest` | body | `object` | بله | مقصد در ساعات کاری. |
| `elseDest` | body | `object` | بله | مقصد خارج از ساعات یا در تعطیلات. |

**نمونهٔ درخواست**

```json
{
  "name": "ساعت اداری",
  "hours": {
    "sat": [
      [
        "08:00",
        "17:00"
      ]
    ]
  },
  "holidays": [],
  "matchDest": {
    "type": "group",
    "id": "4"
  },
  "elseDest": {
    "type": "voicemail"
  }
}
```

**نمونهٔ پاسخ**

```json
{
  "id": "2",
  "name": "ساعت اداری"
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


<a id="voip-tc-update"></a>
<details>
<summary><code>PUT</code> <b>ویرایش شرط زمانی</b> — <code>/voip/time-conditions/{id}</code></summary>

<div dir="rtl">

`PUT /voip/time-conditions/{id}`

دامنهٔ کلید: `sms.send` · سندباکس: خیر

شرط را بازنویسی می‌کند.

پاسخ بدون بدنه (۲۰۴).

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه شرط. |
| `name` | body | `string` | بله | نام (≤۸۰). |
| `hours` | body | `object` | بله | ساعات کاری هفتگی برای هر روز. |
| `holidays` | body | `object[]` | خیر | تعطیلات (تاریخ). |
| `matchDest` | body | `object` | بله | مقصد در ساعات کاری. |
| `elseDest` | body | `object` | بله | مقصد خارج از ساعات یا در تعطیلات. |

**پارامترهای مسیر**

```json
{
  "id": "2"
}
```

**نمونهٔ درخواست**

```json
{
  "name": "ساعت اداری",
  "hours": {
    "sat": [
      [
        "08:00",
        "17:00"
      ]
    ]
  },
  "holidays": [],
  "matchDest": {
    "type": "group",
    "id": "4"
  },
  "elseDest": {
    "type": "voicemail"
  }
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 400 | `validation_error` | ورودی نامعتبر است (جزئیات در پاسخ). |
| 404 | `not_found` | شرط پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="voip-tc-delete"></a>
<details>
<summary><code>DELETE</code> <b>حذف شرط زمانی</b> — <code>/voip/time-conditions/{id}</code></summary>

<div dir="rtl">

`DELETE /voip/time-conditions/{id}`

دامنهٔ کلید: `sms.send` · سندباکس: خیر

شرط را حذف می‌کند.

پاسخ بدون بدنه (۲۰۴).

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه شرط. |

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
| 404 | `not_found` | شرط پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="voip-ext-list"></a>
<details>
<summary><code>GET</code> <b>شماره‌های داخلی</b> — <code>/voip/extensions</code></summary>

<div dir="rtl">

`GET /voip/extensions`

دامنهٔ کلید: `sms.read` · سندباکس: خیر

داخلی‌های مرکز تلفن (تا ۱۰۰ عدد).

مخاطب می‌تواند داخلی را در IVR یا تأیید صوتی انتخاب کند.

**نمونهٔ پاسخ**

```json
[
  {
    "id": "4",
    "number": "101",
    "name": "فروش"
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


<a id="voip-ext-create"></a>
<details>
<summary><code>POST</code> <b>ساخت داخلی</b> — <code>/voip/extensions</code></summary>

<div dir="rtl">

`POST /voip/extensions`

دامنهٔ کلید: `sms.send` · سندباکس: خیر

داخلی جدید.

شماره داخلی در حساب شما یکتاست.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `number` | body | `string` | بله | شماره داخلی (۲ تا ۸ رقم). |
| `name` | body | `string` | بله | نام (≤۸۰). |
| `sipAccountId` | body | `string` | خیر | سافت‌فونی که زنگ می‌خورد. |
| `forwardTo` | body | `string[]` | خیر | شماره‌هایی که هم‌زمان زنگ می‌خورند (حداکثر ۵). |
| `ringTimeoutSec` | body | `integer` | خیر | مهلت زنگ (۵ تا ۱۲۰). |

**نمونهٔ درخواست**

```json
{
  "number": "101",
  "name": "فروش",
  "sipAccountId": "2",
  "forwardTo": [
    "09121234567"
  ],
  "ringTimeoutSec": 25
}
```

**نمونهٔ پاسخ**

```json
{
  "id": "4",
  "number": "101"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 400 | `validation_error` | ورودی نامعتبر است (جزئیات در پاسخ). |
| 409 | `conflict` | این شماره داخلی قبلاً وجود دارد. |

</div>
</details>


<a id="voip-ext-update"></a>
<details>
<summary><code>PUT</code> <b>ویرایش داخلی</b> — <code>/voip/extensions/{id}</code></summary>

<div dir="rtl">

`PUT /voip/extensions/{id}`

دامنهٔ کلید: `sms.send` · سندباکس: خیر

داخلی را بازنویسی می‌کند.

پاسخ بدون بدنه (۲۰۴).

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه داخلی. |
| `number` | body | `string` | بله | شماره داخلی (۲ تا ۸ رقم). |
| `name` | body | `string` | بله | نام (≤۸۰). |
| `sipAccountId` | body | `string` | خیر | سافت‌فونی که زنگ می‌خورد. |
| `forwardTo` | body | `string[]` | خیر | شماره‌هایی که هم‌زمان زنگ می‌خورند (حداکثر ۵). |
| `ringTimeoutSec` | body | `integer` | خیر | مهلت زنگ (۵ تا ۱۲۰). |

**پارامترهای مسیر**

```json
{
  "id": "4"
}
```

**نمونهٔ درخواست**

```json
{
  "number": "101",
  "name": "فروش",
  "sipAccountId": "2",
  "forwardTo": [
    "09121234567"
  ],
  "ringTimeoutSec": 25
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 400 | `validation_error` | ورودی نامعتبر است (جزئیات در پاسخ). |
| 404 | `not_found` | داخلی پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="voip-ext-delete"></a>
<details>
<summary><code>DELETE</code> <b>حذف داخلی</b> — <code>/voip/extensions/{id}</code></summary>

<div dir="rtl">

`DELETE /voip/extensions/{id}`

دامنهٔ کلید: `sms.send` · سندباکس: خیر

داخلی را حذف می‌کند.

پاسخ بدون بدنه (۲۰۴).

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه داخلی. |

**پارامترهای مسیر**

```json
{
  "id": "4"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | داخلی پیدا نشد یا متعلق به شما نیست. |

</div>
</details>
