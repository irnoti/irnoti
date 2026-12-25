# تأیید هویت و کد یک‌بارمصرف

[← همهٔ دسته‌ها](README.md) · **فارسی** · [English](../en/verify.md) · [العربية](../ar/verify.md) · [Türkçe](../tr/verify.md) · [Русский](../ru/verify.md)

<div dir="rtl">

روی هر مورد بزنید تا باز شود.

</div>

<a id="verify-quickstart"></a>
<details>
<summary>📘 <b>شروع سریع تأیید شماره و کد یک‌بارمصرف</b></summary>

<div dir="rtl">

سرویس تأیید کد را می‌سازد، می‌فرستد، می‌سنجد و محدودیت تلاش را اعمال می‌کند؛ شما فقط نتیجه را می‌گیرید.

## جریان
1. `POST /verify/sessions` با `to` (موبایل) و در صورت نیاز `callbackUrl`.
2. کاربر کد را در صفحه تأیید برند شما (`link` در پاسخ) وارد می‌کند، یا با `mode: "link"` فقط پیوند را باز می‌کند.
3. نتیجه با وب‌هوک به `callbackUrl` می‌رسد، یا با `GET /verify/sessions/{id}` خوانده می‌شود.

```bash
curl -X POST https://api.irnoti.com/v1/verify/sessions -H "Authorization: Bearer $API_KEY" -H "Content-Type: application/json" \
  -d '{"to":"09121234567","mode":"code","length":6,"ttlSec":300,"clientRef":"login-8841"}'
```

## تست بدون گوشی
با کلید سندباکس پیامکی ارسال نمی‌شود و `code` در پاسخ ساخت نشست آمده است.

## امنیت
پس از تعداد مجاز تلاش نادرست نشست `locked` می‌شود؛ شماره مقصد در پاسخ‌ها ماسک‌شده است. دامنه‌ها: `verify.send` (ساخت/لغو) و `verify.read` (خواندن).

</div>
</details>


<a id="verify-info"></a>
<details>
<summary><code>GET</code> <b>قیمت هر تأیید</b> — <code>/verify/info</code></summary>

<div dir="rtl">

`GET /verify/info`

دامنهٔ کلید: `verify.read` · سندباکس: خیر

بهای هر نشست تأیید به ریال.

قیمت (ریال، رشته) که برای هر نشست موفق از اعتبار شما کسر می‌شود.

**نمونهٔ پاسخ**

```json
{
  "price": "1500"
}
```

</div>
</details>


<a id="verify-create"></a>
<details>
<summary><code>POST</code> <b>شروع نشست تأیید</b> — <code>/verify/sessions</code></summary>

<div dir="rtl">

`POST /verify/sessions`

دامنهٔ کلید: `verify.send` · سندباکس: بله

کد یک‌بارمصرف یا پیوند تأیید را به موبایل، بات یا پوش می‌فرستد.

دقیقاً یکی از `to` (موبایل) یا `bot` را بدهید. کلید سندباکس پیامک نمی‌فرستد و خود `code` را در پاسخ برمی‌گرداند تا بدون گوشی تست کنید. `mode`: `code` (کد)، `link` (پیوند) یا `both`. سقف ۳۰۰ درخواست در دقیقه. نتیجه را از `callbackUrl` (وب‌هوک) یا `GET /verify/sessions/{id}` بگیرید.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `to` | body | `string` | خیر | موبایل مقصد. |
| `bot` | body | `{id, ref}` | خیر | مقصد از طریق بات پیام‌رسان. |
| `lineId` | body | `string` | خیر | شناسه خط ارسال، یا `sandbox`. |
| `push` | body | `{appId, fallbackSms?}` | خیر | ارسال به‌صورت پوش با بازگشت به پیامک؛ نیازمند `to`. |
| `mode` | body | `'code' \| 'link' \| 'both'` | خیر | شیوه تأیید. |
| `length` | body | `integer` | خیر | طول کد، ۴ تا ۸. |
| `ttlSec` | body | `integer` | خیر | اعتبار نشست به ثانیه، ۶۰ تا ۱۸۰۰. |
| `maxAttempts` | body | `integer` | خیر | حداکثر تلاش، ۳ تا ۱۰. |
| `redirectUrl` | body | `string` | خیر | آدرس بازگشت کاربر پس از تأیید. |
| `callbackUrl` | body | `string` | خیر | آدرس وب‌هوک نتیجه. |
| `clientRef` | body | `string` | خیر | شناسه دلخواه شما (حداکثر ۱۰۰ نویسه). |
| `brandName` | body | `string` | خیر | نام برند در صفحه و پیام. |
| `brandColor` | body | `string` | خیر | رنگ برند، مثل `#FF3300`. |

**نمونهٔ درخواست**

```json
{
  "to": "09121234567",
  "mode": "code",
  "length": 6,
  "ttlSec": 300,
  "clientRef": "login-8841"
}
```

**نمونهٔ پاسخ**

```json
{
  "id": "312",
  "token": "vt_x9…",
  "link": "https://irnoti.com/v/vt_x9…",
  "status": "pending",
  "channel": "sms",
  "to": "0912***4567",
  "mode": "code",
  "expiresAt": "2026-10-27T10:05:00.000Z"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 400 | `validation_error` | هیچ‌کدام یا هر دو از `to`/`bot` داده شده‌اند. |
| 402 | `insufficient_balance` | اعتبار کافی نیست. |
| 429 | `rate_limited` | تعداد درخواست یا ارسال به این مقصد زیاد است. |

</div>
</details>


<a id="verify-list"></a>
<details>
<summary><code>GET</code> <b>فهرست نشست‌های تأیید</b> — <code>/verify/sessions</code></summary>

<div dir="rtl">

`GET /verify/sessions`

دامنهٔ کلید: `verify.read` · سندباکس: خیر

نشست‌های اخیر با صفحه‌بندی مبتنی بر شناسه.

برای صفحه بعد `before` را برابر `id` آخرین مورد بگذارید.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `take` | query | `integer` | خیر | تعداد. |
| `before` | query | `string` | خیر | فقط نشست‌های قدیمی‌تر از این شناسه. |

**پارامترهای پرس‌وجو**

```json
{
  "take": 20
}
```

**نمونهٔ پاسخ**

```json
{
  "items": [
    {
      "id": "312",
      "status": "verified",
      "channel": "sms",
      "to": "0912***4567",
      "attempts": 1,
      "clientRef": "login-8841",
      "price": "1500"
    }
  ]
}
```

</div>
</details>


<a id="verify-get"></a>
<details>
<summary><code>GET</code> <b>وضعیت یک نشست</b> — <code>/verify/sessions/{id}</code></summary>

<div dir="rtl">

`GET /verify/sessions/{id}`

دامنهٔ کلید: `verify.read` · سندباکس: خیر

وضعیت: `pending`، `verified`، `expired`، `locked` یا `canceled`.

شامل تعداد تلاش و ارسال مجدد، زمان انقضا و زمان تأیید.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه نشست. |

**پارامترهای مسیر**

```json
{
  "id": "312"
}
```

**نمونهٔ پاسخ**

```json
{
  "id": "312",
  "status": "verified",
  "verifiedAt": "2026-10-27T10:01:12.000Z"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 404 | `not_found` | نشست پیدا نشد. |

</div>
</details>


<a id="verify-cancel"></a>
<details>
<summary><code>POST</code> <b>لغو نشست</b> — <code>/verify/sessions/{id}/cancel</code></summary>

<div dir="rtl">

`POST /verify/sessions/{id}/cancel`

دامنهٔ کلید: `verify.send` · سندباکس: خیر

نشست در انتظار را لغو می‌کند (`204`).

فقط نشست `pending` قابل لغو است، وگرنه ۴۰۴.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه نشست. |

**پارامترهای مسیر**

```json
{
  "id": "312"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 404 | `not_found` | نشست پیدا نشد یا دیگر در انتظار نیست. |

</div>
</details>


<a id="verify-stats"></a>
<details>
<summary><code>GET</code> <b>آمار تأیید</b> — <code>/verify/stats</code></summary>

<div dir="rtl">

`GET /verify/stats`

دامنهٔ کلید: `verify.read` · سندباکس: خیر

شمار کل، موفق، لغو و قفل‌شده و نرخ موفقیت.

`rate` درصد نشست‌های موفق است.

**نمونهٔ پاسخ**

```json
{
  "total": 200,
  "verified": 170,
  "canceled": 10,
  "locked": 5,
  "rate": 85
}
```

</div>
</details>


<a id="verify-public-info"></a>
<details>
<summary><code>GET</code> <b>اطلاعات صفحه تأیید</b> — <code>/verify/{token}</code></summary>

<div dir="rtl">

`GET /verify/{token}`

سندباکس: خیر

اطلاعات نمایشی یک نشست تأیید برای صفحه عمومی (بدون کلید).

توکن در لینکی است که به کاربر می‌دهید. فقط داده‌های عمومی (برند، رنگ، حالت تأیید، زمان انقضا) برمی‌گردد.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `token` | path | `string` | بله | توکن نشست. |

**پارامترهای مسیر**

```json
{
  "token": "vt_abc123"
}
```

**نمونهٔ پاسخ**

```json
{
  "status": "pending",
  "mode": "code",
  "brandName": "فروشگاه نمونه",
  "brandColor": "#FF3300",
  "expiresAt": "2026-10-30T10:25:00.000Z"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 404 | `not_found` | نشست پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="verify-public-confirm"></a>
<details>
<summary><code>POST</code> <b>تأیید نشست با کاربر</b> — <code>/verify/{token}/confirm</code></summary>

<div dir="rtl">

`POST /verify/{token}/confirm`

سندباکس: خیر

کد را (در حالت کدی) یا تأیید لینکی را ثبت می‌کند.

بدون کلید و از صفحه تأیید فراخوانی می‌شود. پس از تعداد تلاش مجاز، نشست قفل می‌شود. در پاسخ `status` و در صورت تنظیم `redirect` برمی‌گردد.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `token` | path | `string` | بله | توکن نشست. |
| `code` | body | `string` | خیر | کد ۴ تا ۸ رقمی (در حالت کدی). |

**پارامترهای مسیر**

```json
{
  "token": "vt_abc123"
}
```

**نمونهٔ درخواست**

```json
{
  "code": "123456"
}
```

**نمونهٔ پاسخ**

```json
{
  "status": "verified",
  "redirect": "https://shop.example.com/verified"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 400 | `invalid_code` | کد اشتباه است. |
| 404 | `not_found` | نشست پیدا نشد یا متعلق به شما نیست. |
| 429 | `rate_limited` | تعداد درخواست از سقف مجاز بیشتر شد؛ پس از زمان `Retry-After` دوباره تلاش کنید. |

</div>
</details>


<a id="verify-public-resend"></a>
<details>
<summary><code>POST</code> <b>ارسال دوباره کد</b> — <code>/verify/{token}/resend</code></summary>

<div dir="rtl">

`POST /verify/{token}/resend`

سندباکس: خیر

کد را دوباره می‌فرستد.

تعداد و فاصله ارسال مجدد محدود است؛ در صورت تجاوز خطای ۴۲۹ می‌گیرید.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `token` | path | `string` | بله | توکن نشست. |

**پارامترهای مسیر**

```json
{
  "token": "vt_abc123"
}
```

**نمونهٔ پاسخ**

```json
{
  "status": "pending",
  "resentAt": "2026-10-30T10:21:00.000Z"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 404 | `not_found` | نشست پیدا نشد یا متعلق به شما نیست. |
| 429 | `rate_limited` | تعداد درخواست از سقف مجاز بیشتر شد؛ پس از زمان `Retry-After` دوباره تلاش کنید. |

</div>
</details>
