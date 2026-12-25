# VoIP: تماس زنده و کنفرانس

[← همهٔ دسته‌ها](README.md) · **فارسی** · [English](../en/voip-live.md) · [العربية](../ar/voip-live.md) · [Türkçe](../tr/voip-live.md) · [Русский](../ru/voip-live.md)

<div dir="rtl">

روی هر مورد بزنید تا باز شود.

</div>

<a id="voip-hangup"></a>
<details>
<summary><code>POST</code> <b>قطع تماس</b> — <code>/voip/calls/{id}/hangup</code></summary>

<div dir="rtl">

`POST /voip/calls/{id}/hangup`

دامنهٔ کلید: `sms.send` · سندباکس: خیر

تماس در جریان را قطع می‌کند.

پاسخ بدون بدنه (۲۰۴). شناسه را از `GET /voip/live` بگیرید.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه تماس. |

**پارامترهای مسیر**

```json
{
  "id": "120"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | تماس پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="voip-hold"></a>
<details>
<summary><code>POST</code> <b>نگه‌داشتن تماس</b> — <code>/voip/calls/{id}/hold</code></summary>

<div dir="rtl">

`POST /voip/calls/{id}/hold`

دامنهٔ کلید: `sms.send` · سندباکس: خیر

تماس را روی انتظار می‌گذارد یا برمی‌دارد.

پاسخ بدون بدنه (۲۰۴).

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه تماس. |
| `on` | body | `boolean` | خیر | `true` (پیش‌فرض) نگه‌داشتن، `false` ادامه. |

**پارامترهای مسیر**

```json
{
  "id": "120"
}
```

**نمونهٔ درخواست**

```json
{
  "on": true
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | تماس پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="voip-transfer"></a>
<details>
<summary><code>POST</code> <b>انتقال تماس</b> — <code>/voip/calls/{id}/transfer</code></summary>

<div dir="rtl">

`POST /voip/calls/{id}/transfer`

دامنهٔ کلید: `sms.send` · سندباکس: خیر

تماس را به شماره یا داخلی دیگری منتقل می‌کند.

پاسخ بدون بدنه (۲۰۴).

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه تماس. |
| `to` | body | `string` | بله | مقصد (شماره یا داخلی). |

**پارامترهای مسیر**

```json
{
  "id": "120"
}
```

**نمونهٔ درخواست**

```json
{
  "to": "102"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | تماس پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="voip-spy"></a>
<details>
<summary><code>POST</code> <b>شنود سرپرست</b> — <code>/voip/calls/{id}/spy</code></summary>

<div dir="rtl">

`POST /voip/calls/{id}/spy`

دامنهٔ کلید: `sms.send` · سندباکس: خیر

یک سرپرست را به تماس وصل می‌کند.

`mode`: `listen` فقط گوش دادن، `whisper` صحبت فقط با کارمند، `barge` ورود به مکالمه. ثبت می‌شود. سقف ۱۰ در دقیقه.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه تماس. |
| `supervisor` | body | `string` | بله | شماره سرپرست. |
| `mode` | body | `string` | خیر | `listen` (پیش‌فرض)، `whisper` یا `barge`. |

**پارامترهای مسیر**

```json
{
  "id": "120"
}
```

**نمونهٔ درخواست**

```json
{
  "supervisor": "09121234567",
  "mode": "listen"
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
| 404 | `not_found` | تماس پیدا نشد یا متعلق به شما نیست. |
| 429 | `rate_limited` | تعداد درخواست از سقف مجاز بیشتر شد؛ پس از زمان `Retry-After` دوباره تلاش کنید. |

</div>
</details>


<a id="voip-conf-list"></a>
<details>
<summary><code>GET</code> <b>کنفرانس‌ها</b> — <code>/voip/conferences</code></summary>

<div dir="rtl">

`GET /voip/conferences`

دامنهٔ کلید: `sms.read` · سندباکس: خیر

کنفرانس‌های فعال و اخیر.

برای هر کدام شرکت‌کنندگان فعلی برمی‌گردد.

**نمونهٔ پاسخ**

```json
[
  {
    "id": "3",
    "name": "جلسه هفتگی",
    "status": "active",
    "participants": 3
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


<a id="voip-conf-create"></a>
<details>
<summary><code>POST</code> <b>ساخت کنفرانس</b> — <code>/voip/conferences</code></summary>

<div dir="rtl">

`POST /voip/conferences`

دامنهٔ کلید: `sms.send` · سندباکس: خیر

اتاق کنفرانس می‌سازد و به شرکت‌کنندگان زنگ می‌زند.

تا ۲۰ شرکت‌کننده. هزینه طبق تعرفه تماس هر شرکت‌کننده. سقف ۱۰ در دقیقه.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `name` | body | `string` | بله | نام. |
| `participants` | body | `string[]` | خیر | شماره‌ها (حداکثر ۲۰). |
| `callerId` | body | `string` | خیر | شماره نمایشی. |

**نمونهٔ درخواست**

```json
{
  "name": "جلسه هفتگی",
  "participants": [
    "09121234567",
    "09351234567"
  ]
}
```

**نمونهٔ پاسخ**

```json
{
  "id": "3",
  "name": "جلسه هفتگی",
  "status": "active"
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


<a id="voip-conf-add"></a>
<details>
<summary><code>POST</code> <b>افزودن شرکت‌کننده</b> — <code>/voip/conferences/{id}/participants</code></summary>

<div dir="rtl">

`POST /voip/conferences/{id}/participants`

دامنهٔ کلید: `sms.send` · سندباکس: خیر

به کنفرانس شخص دیگری را دعوت می‌کند.

سقف ۳۰ در دقیقه.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه کنفرانس. |
| `number` | body | `string` | بله | شماره. |
| `callerId` | body | `string` | خیر | شماره نمایشی. |

**پارامترهای مسیر**

```json
{
  "id": "3"
}
```

**نمونهٔ درخواست**

```json
{
  "number": "09351234567"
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
| 404 | `not_found` | کنفرانس پیدا نشد یا متعلق به شما نیست. |
| 402 | `insufficient_balance` | اعتبار کافی نیست. |
| 429 | `rate_limited` | تعداد درخواست از سقف مجاز بیشتر شد؛ پس از زمان `Retry-After` دوباره تلاش کنید. |

</div>
</details>


<a id="voip-conf-end"></a>
<details>
<summary><code>POST</code> <b>پایان کنفرانس</b> — <code>/voip/conferences/{id}/end</code></summary>

<div dir="rtl">

`POST /voip/conferences/{id}/end`

دامنهٔ کلید: `sms.send` · سندباکس: خیر

کنفرانس را می‌بندد و همه را قطع می‌کند.

پاسخ شامل خلاصه مدت.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه کنفرانس. |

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
  "status": "ended"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | کنفرانس پیدا نشد یا متعلق به شما نیست. |

</div>
</details>
