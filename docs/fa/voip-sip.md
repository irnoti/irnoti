# VoIP: حساب‌های SIP (سافت‌فون)

[← همهٔ دسته‌ها](README.md) · **فارسی** · [English](../en/voip-sip.md) · [العربية](../ar/voip-sip.md) · [Türkçe](../tr/voip-sip.md) · [Русский](../ru/voip-sip.md)

<div dir="rtl">

روی هر مورد بزنید تا باز شود.

</div>

<a id="voip-sip-list"></a>
<details>
<summary><code>GET</code> <b>حساب‌های SIP</b> — <code>/voip/sip-accounts</code></summary>

<div dir="rtl">

`GET /voip/sip-accounts`

دامنهٔ کلید: `sms.read` · سندباکس: خیر

سافت‌فون‌های شما (موبایل، دسکتاپ، وب‌رتی‌سی).

هر حساب با نام‌کاربری و (اختیاری) شماره داخلی. رمز هرگز برنمی‌گردد.

**نمونهٔ پاسخ**

```json
[
  {
    "id": "2",
    "label": "میز فروش",
    "extension": "101",
    "username": "u1234",
    "registered": true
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


<a id="voip-sip-create"></a>
<details>
<summary><code>POST</code> <b>ساخت حساب SIP</b> — <code>/voip/sip-accounts</code></summary>

<div dir="rtl">

`POST /voip/sip-accounts`

دامنهٔ کلید: `sms.send` · سندباکس: خیر

حساب سافت‌فون جدید و رمز آن را (فقط همین یک بار) می‌دهد.

رمز را ذخیره کنید؛ بعداً فقط با `credentials` یا `rotate` می‌توان رمز تازه گرفت. سقف ۱۰ در دقیقه.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `label` | body | `string` | بله | برچسب (≤۸۰). |
| `extension` | body | `string` | خیر | داخلی (۲ تا ۸ رقم). |

**نمونهٔ درخواست**

```json
{
  "label": "میز فروش",
  "extension": "101"
}
```

**نمونهٔ پاسخ**

```json
{
  "id": "2",
  "username": "u1234",
  "password": "S3cr3t…",
  "domain": "sip.irnoti.com"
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


<a id="voip-sip-update"></a>
<details>
<summary><code>PATCH</code> <b>تغییر داخلیِ حساب</b> — <code>/voip/sip-accounts/{id}</code></summary>

<div dir="rtl">

`PATCH /voip/sip-accounts/{id}`

دامنهٔ کلید: `sms.send` · سندباکس: خیر

شماره داخلی حساب را عوض یا پاک (`null`) می‌کند.

سقف ۳۰ در دقیقه.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه حساب. |
| `extension` | body | `string` | بله | داخلی جدید یا `null`. |

**پارامترهای مسیر**

```json
{
  "id": "4"
}
```

**نمونهٔ درخواست**

```json
{
  "extension": "102"
}
```

**نمونهٔ پاسخ**

```json
{
  "id": "4",
  "extension": "102"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | حساب پیدا نشد یا متعلق به شما نیست. |
| 409 | `conflict` | داخلی تکراری است. |

</div>
</details>


<a id="voip-sip-config"></a>
<details>
<summary><code>GET</code> <b>تنظیمات اتصال سافت‌فون</b> — <code>/voip/sip-accounts/{id}/config</code></summary>

<div dir="rtl">

`GET /voip/sip-accounts/{id}/config`

دامنهٔ کلید: `sms.read` · سندباکس: خیر

سرور، پورت، پروتکل و نشانی WebRTC برای وارد کردن در سافت‌فون.

بدون رمز؛ برای رمز از `credentials` استفاده کنید.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه حساب. |

**پارامترهای مسیر**

```json
{
  "id": "4"
}
```

**نمونهٔ پاسخ**

```json
{
  "server": "sip.irnoti.com",
  "port": 5061,
  "transport": "tls",
  "wss": "wss://sip.irnoti.com/ws",
  "username": "u1234"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | حساب پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="voip-sip-credentials"></a>
<details>
<summary><code>POST</code> <b>دریافت اطلاعات ورود</b> — <code>/voip/sip-accounts/{id}/credentials</code></summary>

<div dir="rtl">

`POST /voip/sip-accounts/{id}/credentials`

دامنهٔ کلید: `sms.send` · سندباکس: خیر

اعتبارنامه ورود حساب را نشان می‌دهد.

هر فراخوانی ثبت می‌شود. سقف ۳۰ در دقیقه.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه حساب. |

**پارامترهای مسیر**

```json
{
  "id": "4"
}
```

**نمونهٔ پاسخ**

```json
{
  "username": "u1234",
  "password": "S3cr3t…"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | حساب پیدا نشد یا متعلق به شما نیست. |
| 429 | `rate_limited` | تعداد درخواست از سقف مجاز بیشتر شد؛ پس از زمان `Retry-After` دوباره تلاش کنید. |

</div>
</details>


<a id="voip-sip-sync"></a>
<details>
<summary><code>POST</code> <b>همگام‌سازی با مرکز تلفن</b> — <code>/voip/sip-accounts/{id}/sync</code></summary>

<div dir="rtl">

`POST /voip/sip-accounts/{id}/sync`

دامنهٔ کلید: `sms.send` · سندباکس: خیر

حساب را دوباره روی سرور تلفن اعمال می‌کند.

اگر سافت‌فون ثبت‌نام نمی‌شود بعد از تغییرات امتحان کنید. سقف ۲۰ در دقیقه.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه حساب. |

**پارامترهای مسیر**

```json
{
  "id": "4"
}
```

**نمونهٔ پاسخ**

```json
{
  "synced": true
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | حساب پیدا نشد یا متعلق به شما نیست. |
| 429 | `rate_limited` | تعداد درخواست از سقف مجاز بیشتر شد؛ پس از زمان `Retry-After` دوباره تلاش کنید. |

</div>
</details>


<a id="voip-sip-rotate"></a>
<details>
<summary><code>POST</code> <b>چرخش رمز</b> — <code>/voip/sip-accounts/{id}/rotate</code></summary>

<div dir="rtl">

`POST /voip/sip-accounts/{id}/rotate`

دامنهٔ کلید: `sms.send` · سندباکس: خیر

رمز تازه می‌سازد؛ رمز قبلی بی‌اعتبار می‌شود.

سافت‌فون‌های متصل باید دوباره وارد شوند.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه حساب. |

**پارامترهای مسیر**

```json
{
  "id": "4"
}
```

**نمونهٔ پاسخ**

```json
{
  "username": "u1234",
  "password": "N3wS3cr3t…"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | حساب پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="voip-sip-delete"></a>
<details>
<summary><code>DELETE</code> <b>حذف حساب SIP</b> — <code>/voip/sip-accounts/{id}</code></summary>

<div dir="rtl">

`DELETE /voip/sip-accounts/{id}`

دامنهٔ کلید: `sms.send` · سندباکس: خیر

حساب را حذف می‌کند.

پاسخ بدون بدنه (۲۰۴).

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه حساب. |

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
| 404 | `not_found` | حساب پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="voip-sip-settings"></a>
<details>
<summary><code>PUT</code> <b>تنظیم حساب SIP</b> — <code>/voip/sip-accounts/{id}/settings</code></summary>

<div dir="rtl">

`PUT /voip/sip-accounts/{id}/settings`

دامنهٔ کلید: `sms.send` · سندباکس: خیر

تنظیم ثبت‌نام تلفن IP، مدیریت تماس (مزاحم نشوید، انتقال) و فعال بودن حساب را عوض می‌کند.

پروژه VoIP چهار حالت دارد (`hosted`، `own_pbx_number`، `managed_pbx`، `shared`) و مشخص می‌کند شماره از ما خریده می‌شود یا نه و سرور از ماست یا سانترال خودتان. پروژه همیشه شخصی است؛ کلید پروژه (project key) به این مسیرها دسترسی ندارد و امکان VoIP در گروه کاربری لازم است. دامنه `sms.read` برای خواندن و `sms.send` برای تغییر. فقط فیلدهای فرستاده‌شده تغییر می‌کنند. سقف ۳۰ درخواست در دقیقه.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه حساب SIP. |
| `ipPhone` | body | `object` | خیر | `transport`، `allowedIps`، `codecs`، `maxContacts`، `registerExpiry`، `qualifySec`. |
| `handling` | body | `object` | خیر | مدیریت تماس: مزاحم نشوید و انتقال در اشغال/بی‌پاسخ/در دسترس نبودن. |
| `active` | body | `boolean` | خیر | فعال/غیرفعال. |

**پارامترهای مسیر**

```json
{
  "id": "5"
}
```

**نمونهٔ درخواست**

```json
{
  "ipPhone": {
    "maxContacts": 2
  },
  "active": true
}
```

**نمونهٔ پاسخ**

```json
{
  "id": "5",
  "active": true
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 400 | `validation_error` | ورودی نامعتبر است (جزئیات در پاسخ). |
| 404 | `not_found` | پروژه یا مورد پیدا نشد یا متعلق به شما نیست. |
| 429 | `rate_limited` | تعداد درخواست از سقف مجاز بیشتر شد؛ پس از زمان `Retry-After` دوباره تلاش کنید. |

</div>
</details>
