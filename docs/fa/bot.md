# ربات‌ساز (تلگرام و بله)

[← همهٔ دسته‌ها](README.md) · **فارسی** · [English](../en/bot.md) · [العربية](../ar/bot.md) · [Türkçe](../tr/bot.md) · [Русский](../ru/bot.md)

<div dir="rtl">

روی هر مورد بزنید تا باز شود.

</div>

<a id="bot-quickstart"></a>
<details>
<summary>📘 <b>شروع سریع ربات‌ساز</b></summary>

<div dir="rtl">

ربات‌ساز یک ربات تلگرام یا بله با توکن خودتان می‌سازد و آماده ارسال پیام و کد تأیید می‌کند.

## ۱. کلید
کلید با دامنه `bot.read` (خواندن) و `bot.send` (ارسال) بسازید.

## ۲. ربات‌ها
```bash
curl https://api.irnoti.com/v1/botbuilder/bots -H "Authorization: Bearer $API_KEY"
```
ساخت و تمدید ربات (قیمت و نوع) از پنل انجام می‌شود؛ `joinUrl` همان لینک عضویت است و می‌توانید برای هر کمپین برچسب `ref` بگذارید (`…/b/ab12cd/ig-campaign`).

## ۳. ارسال پیام
```bash
curl -X POST https://api.irnoti.com/v1/botbuilder/bots/5/send \
  -H "Authorization: Bearer $API_KEY" -H "Content-Type: application/json" -H "Idempotency-Key: order-18" \
  -d '{"to":{"phone":"09121234567"},"message":{"text":"سفارش شما ارسال شد ✅"}}'
```
`to` دقیقاً یکی از `chatId`، `ref`، `phone` یا `all` را دارد. مشترک باید قبلاً ربات را شروع کرده باشد.

## ۴. کد تأیید
`POST …/otp` کدی ۴ تا ۸ رقمی می‌فرستد و خود کد را در پاسخ برمی‌گرداند تا با ورودی کاربر مقایسه کنید؛ جایگزین ارزان پیامک برای کاربران ربات.


</div>
</details>


<a id="bot-info"></a>
<details>
<summary><code>GET</code> <b>اطلاعات ربات‌ساز</b> — <code>/botbuilder/info</code></summary>

<div dir="rtl">

`GET /botbuilder/info`

دامنهٔ کلید: `bot.read` · سندباکس: خیر

انواع ربات، تعرفه و محدودیت‌های حساب شما.

برای نمایش گزینه‌های ساخت ربات (معرفی، فروشگاهی، …)، قیمت ماهانه هر نوع و مدت‌های تمدید (۱، ۳، ۶ یا ۱۲ ماه).

**نمونهٔ پاسخ**

```json
{
  "kinds": [
    {
      "kind": "shop",
      "label": "فروشگاهی",
      "monthlyFee": "300000"
    }
  ],
  "termMonths": [
    1,
    3,
    6,
    12
  ]
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |

</div>
</details>


<a id="bot-list"></a>
<details>
<summary><code>GET</code> <b>فهرست ربات‌ها</b> — <code>/botbuilder/bots</code></summary>

<div dir="rtl">

`GET /botbuilder/bots`

دامنهٔ کلید: `bot.read` · سندباکس: خیر

ربات‌های ساخته‌شده با ربات‌ساز.

هر ربات: شناسه، کانال (`telegram`/`bale`)، نام و نام‌کاربری، وضعیت (`active`/`paused`)، نوع، تاریخ پایان اشتراک (`paidUntil`)، لینک عضویت (`joinUrl`)، لینک مستقیم و تعداد مشترکین. ربات جفت‌شده (تلگرام+بله) زیر `pair` می‌آید.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `projectId` | query | `string` | خیر | فقط رباتِ یک پروژه. |

**نمونهٔ پاسخ**

```json
[
  {
    "id": "5",
    "projectId": null,
    "channel": "telegram",
    "name": "فروشگاه من",
    "username": "my_shop_bot",
    "status": "active",
    "kind": "shop",
    "kindLabel": "فروشگاهی",
    "paidUntil": "2026-12-01T00:00:00.000Z",
    "expired": false,
    "joinUrl": "https://irnoti.com/b/ab12cd",
    "directUrl": "https://t.me/my_shop_bot",
    "subscribers": 124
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


<a id="bot-get"></a>
<details>
<summary><code>GET</code> <b>جزئیات ربات</b> — <code>/botbuilder/bots/{id}</code></summary>

<div dir="rtl">

`GET /botbuilder/bots/{id}`

دامنهٔ کلید: `bot.read` · سندباکس: خیر

مشخصات یک ربات.

همان ساختار آیتم فهرست، به‌همراه متن خوش‌آمد و راهنما.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه ربات. |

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
  "channel": "telegram",
  "name": "فروشگاه من",
  "status": "active",
  "welcomeText": "خوش آمدید!",
  "helpText": null,
  "subscribers": 124
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | ربات پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="bot-customers"></a>
<details>
<summary><code>GET</code> <b>مشتریان ربات</b> — <code>/botbuilder/bots/{id}/customers</code></summary>

<div dir="rtl">

`GET /botbuilder/bots/{id}/customers`

دامنهٔ کلید: `bot.read` · سندباکس: خیر

مشتریان ثبت‌نام‌کرده (نام، تلفن، نشانی).

با `q` جست‌وجو و با `take`/`before` صفحه‌بندی می‌شود.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه ربات. |
| `q` | query | `string` | خیر | عبارت جست‌وجو. |
| `take` | query | `integer` | خیر | تعداد. |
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
    "id": "71",
    "fullName": "علی رضایی",
    "phone": "09121234567",
    "address": "تهران"
  }
]
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | ربات پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="bot-subscribers"></a>
<details>
<summary><code>GET</code> <b>مشترکین ربات</b> — <code>/botbuilder/bots/{id}/subscribers</code></summary>

<div dir="rtl">

`GET /botbuilder/bots/{id}/subscribers`

دامنهٔ کلید: `bot.read` · سندباکس: خیر

کاربرانی که ربات را شروع کرده‌اند.

جدیدترین اول؛ صفحه‌بندی با `take`/`before`.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه ربات. |
| `take` | query | `integer` | خیر | تعداد. |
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
    "id": "901",
    "chatId": "123456",
    "username": "ali",
    "firstName": "علی",
    "ref": "ig-campaign",
    "status": "active",
    "joinedAt": "2026-10-01T09:00:00.000Z",
    "phone": null,
    "fullName": null,
    "address": null
  }
]
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | ربات پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="bot-messages"></a>
<details>
<summary><code>GET</code> <b>پیام‌های ارسالی ربات</b> — <code>/botbuilder/bots/{id}/messages</code></summary>

<div dir="rtl">

`GET /botbuilder/bots/{id}/messages`

دامنهٔ کلید: `bot.read` · سندباکس: خیر

تاریخچه پیام‌هایی که ربات فرستاده.

هر ردیف: وضعیت (`queued`/`sent`/`failed`)، خطا و هزینه (ریال، رشته).

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه ربات. |
| `take` | query | `integer` | خیر | تعداد (حداکثر ۲۰۰). |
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
    "id": "3301",
    "chatId": "123456",
    "kind": "text",
    "status": "sent",
    "error": null,
    "price": "0",
    "createdAt": "2026-10-30T10:00:00.000Z"
  }
]
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | ربات پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="bot-stats"></a>
<details>
<summary><code>GET</code> <b>آمار ارسال ربات</b> — <code>/botbuilder/bots/{id}/stats</code></summary>

<div dir="rtl">

`GET /botbuilder/bots/{id}/stats`

دامنهٔ کلید: `bot.read` · سندباکس: خیر

شمار پیام‌های ارسال‌شده، ناموفق و در صف.

عددهای صحیح.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه ربات. |

**پارامترهای مسیر**

```json
{
  "id": "5"
}
```

**نمونهٔ پاسخ**

```json
{
  "sent": 1200,
  "failed": 14,
  "queued": 0
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | ربات پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="bot-shop-orders"></a>
<details>
<summary><code>GET</code> <b>سفارش‌های فروشگاه ربات</b> — <code>/botbuilder/bots/{id}/shop/orders</code></summary>

<div dir="rtl">

`GET /botbuilder/bots/{id}/shop/orders`

دامنهٔ کلید: `bot.read` · سندباکس: خیر

سفارش‌های ثبت‌شده در ربات فروشگاهی.

وضعیت: `new`، `confirmed`، `shipped`، `done`، `canceled`. `payment` روش پرداخت را فیلتر می‌کند.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه ربات. |
| `status` | query | `string` | خیر | فیلتر وضعیت سفارش. |
| `payment` | query | `string` | خیر | فیلتر روش پرداخت. |

**پارامترهای مسیر**

```json
{
  "id": "5"
}
```

**پارامترهای پرس‌وجو**

```json
{
  "status": "new"
}
```

**نمونهٔ پاسخ**

```json
[
  {
    "id": "18",
    "status": "new",
    "total": "1250000",
    "items": [
      {
        "title": "کفش ورزشی",
        "qty": 1
      }
    ],
    "createdAt": "2026-10-30T09:30:00.000Z"
  }
]
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | ربات پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="bot-shop-stats"></a>
<details>
<summary><code>GET</code> <b>آمار فروشگاه ربات</b> — <code>/botbuilder/bots/{id}/shop/stats</code></summary>

<div dir="rtl">

`GET /botbuilder/bots/{id}/shop/stats`

دامنهٔ کلید: `bot.read` · سندباکس: خیر

مجموع سفارش و فروش.

مبالغ ریال و رشته‌اند.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه ربات. |

**پارامترهای مسیر**

```json
{
  "id": "5"
}
```

**نمونهٔ پاسخ**

```json
{
  "orders": 42,
  "revenue": "52000000",
  "pending": 3
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | ربات پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="bot-send"></a>
<details>
<summary><code>POST</code> <b>ارسال پیام از ربات</b> — <code>/botbuilder/bots/{id}/send</code></summary>

<div dir="rtl">

`POST /botbuilder/bots/{id}/send`

دامنهٔ کلید: `bot.send` · سندباکس: خیر

به یک مشترک (یا همه) پیام یا رسانه می‌فرستد.

ارسال همیشه ناهم‌زمان و در صف است. برای یک مخاطب، `recipient` در پاسخ می‌آید. ارسال به `all` فقط برای ربات‌هایی مجاز است که اشتراک فعال دارند.

**نکته:** مشترک باید قبلاً ربات را شروع کرده باشد.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه ربات. |
| `to` | body | `object` | بله | مخاطب؛ دقیقاً یکی از `chatId`، `ref` (برچسب لینک عضویت)، `phone` (شماره ثبت‌شده در ربات) یا `all: true` (همه مشترکین). |
| `message` | body | `object` | بله | `{ text?, parseMode?: HTML\|Markdown, buttons?, media?: {type, url}, silent? }`؛ متن یا رسانه الزامی است (متن ≤۴۰۰۰ نویسه، کپشن ≤۱۰۰۰). دکمه‌ها آرایه‌ای از ردیف‌ها (هر ردیف ۱ تا ۴ دکمه با `url` یا `callback`)، و نشانی رسانه باید https باشد. |
| `Idempotency-Key` | header | `string` | خیر | کلید یکتا (حداکثر ۱۰۰ نویسه). ارسال دوباره با همان کلید، کار تکراری نمی‌سازد و نتیجه قبلی را برمی‌گرداند. |

**پارامترهای مسیر**

```json
{
  "id": "5"
}
```

**سرآیندها**

```json
{
  "Idempotency-Key": "order-18-shipped"
}
```

**نمونهٔ درخواست**

```json
{
  "to": {
    "phone": "09121234567"
  },
  "message": {
    "text": "سفارش شما ارسال شد ✅",
    "buttons": [
      [
        {
          "text": "پیگیری",
          "url": "https://shop.example.com/track/18"
        }
      ]
    ]
  }
}
```

**نمونهٔ پاسخ**

```json
{
  "queued": 1,
  "recipient": {
    "ref": "ig-campaign",
    "chatId": "123456"
  }
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 400 | `validation_error` | ورودی نامعتبر است (جزئیات در پاسخ). |
| 404 | `not_found` | ربات یا مشترک پیدا نشد یا متعلق به شما نیست. |
| 409 | `conflict` | اشتراک ربات منقضی شده است. |

</div>
</details>


<a id="bot-otp"></a>
<details>
<summary><code>POST</code> <b>ارسال کد تأیید از ربات</b> — <code>/botbuilder/bots/{id}/otp</code></summary>

<div dir="rtl">

`POST /botbuilder/bots/{id}/otp`

دامنهٔ کلید: `bot.send` · سندباکس: خیر

کدی عددی می‌سازد، برای مشترک می‌فرستد و خودِ کد را برمی‌گرداند.

برای تأیید ورود از طریق ربات به‌جای پیامک. `length` بین ۴ تا ۸ و `template` متنی با `{code}`. کد را شما باید با ورودی کاربر مقایسه کنید؛ اعتبار پیش‌فرض چند دقیقه است (`expiresInSec`).

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه ربات. |
| `to` | body | `object` | بله | مخاطب؛ دقیقاً یکی از `chatId`، `ref` (برچسب لینک عضویت)، `phone` (شماره ثبت‌شده در ربات) یا `all: true` (همه مشترکین). |
| `length` | body | `integer` | خیر | تعداد ارقام (۴ تا ۸). |
| `template` | body | `string` | خیر | متن پیام شامل `{code}`. |
| `Idempotency-Key` | header | `string` | خیر | کلید یکتا (حداکثر ۱۰۰ نویسه). ارسال دوباره با همان کلید، کار تکراری نمی‌سازد و نتیجه قبلی را برمی‌گرداند. |

**پارامترهای مسیر**

```json
{
  "id": "5"
}
```

**نمونهٔ درخواست**

```json
{
  "to": {
    "phone": "09121234567"
  },
  "length": 6
}
```

**نمونهٔ پاسخ**

```json
{
  "queued": 1,
  "code": "482910",
  "expiresInSec": 300,
  "recipient": {
    "ref": null,
    "chatId": "123456"
  }
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 400 | `validation_error` | ورودی نامعتبر است (جزئیات در پاسخ). |
| 404 | `not_found` | ربات یا مشترک پیدا نشد یا متعلق به شما نیست. |

</div>
</details>
