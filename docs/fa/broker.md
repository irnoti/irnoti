# بروکر رویداد

[← همهٔ دسته‌ها](README.md) · **فارسی** · [English](../en/broker.md) · [العربية](../ar/broker.md) · [Türkçe](../tr/broker.md) · [Русский](../ru/broker.md)

<div dir="rtl">

روی هر مورد بزنید تا باز شود.

</div>

<a id="broker-list"></a>
<details>
<summary><code>GET</code> <b>فهرست سرویس‌ها</b> — <code>/broker/bots</code></summary>

<div dir="rtl">

`GET /broker/bots`

دامنهٔ کلید: `broker.read` · سندباکس: خیر

فهرست لینک‌های ثبت‌شده در بروکر با سرویس، لینک اختصاصی و وضعیت.

`entitled` نشان می‌دهد الان به بروکر دسترسی دارید یا نه. وقتی اشتراک/افزونه فعال نباشد، لینک‌ها `suspended` می‌شوند و با فعال‌شدن دوباره، خودکار برمی‌گردند.

**فیلدهای پاسخ:** `entitled` دسترسی فعلی به بروکر، `needsSubscription` نیاز به اشتراک، `maxBots` سقف تعداد بات و `bots` فهرست بات‌ها.

**فیلدهای هر بات:**
- `id` — شناسه بات در بروکر؛ `service` — نوع سرویس؛ `label` — نام نمایشی؛ `username` — نام کاربری ربات تلگرام (برای بقیه سرویس‌ها `null`).
- `link` — آدرس بروکر که باید به‌جای آدرس اصلی سرویس استفاده کنید.
- `suspended` — `true` یعنی لینک الان معلق است (اشتراک/افزونه فعال نیست) و درخواست‌ها رد می‌شوند.
- `syncing` — `true` یعنی وضعیت لینک هنوز با دسترسی فعلی شما هم‌گام نشده و به‌زودی خودکار اصلاح می‌شود.
- `syncError` — آخرین خطای هم‌گام‌سازی؛ در حالت عادی `null`.
- `webhookUrl` / `webhookSetAt` — آدرس وب‌هوک و زمان تنظیم آن؛ تنظیم‌نشده `null`.
- `createdAt` — زمان ساخت (ISO 8601، UTC).

**نمونهٔ پاسخ**

```json
{
  "entitled": true,
  "needsSubscription": false,
  "maxBots": 3,
  "bots": [
    {
      "id": "31",
      "service": "telegram",
      "label": "ربات فروشگاه",
      "username": "my_shop_bot",
      "link": "https://broker.irnoti.com/b3f9a1c2/9e1f0c…",
      "suspended": false,
      "syncing": false,
      "syncError": null,
      "webhookUrl": null,
      "webhookSetAt": null,
      "createdAt": "2026-10-12T08:00:00.000Z"
    }
  ]
}
```

</div>
</details>


<a id="broker-get"></a>
<details>
<summary><code>GET</code> <b>مشاهده یک ربات</b> — <code>/broker/bots/{id}</code></summary>

<div dir="rtl">

`GET /broker/bots/{id}`

دامنهٔ کلید: `broker.read` · سندباکس: خیر

جزئیات یک ربات شامل لینک و آدرس وب‌هوک ثبت‌شده.

**فیلدهای هر بات:**
- `id` — شناسه بات در بروکر؛ `service` — نوع سرویس؛ `label` — نام نمایشی؛ `username` — نام کاربری ربات تلگرام (برای بقیه سرویس‌ها `null`).
- `link` — آدرس بروکر که باید به‌جای آدرس اصلی سرویس استفاده کنید.
- `suspended` — `true` یعنی لینک الان معلق است (اشتراک/افزونه فعال نیست) و درخواست‌ها رد می‌شوند.
- `syncing` — `true` یعنی وضعیت لینک هنوز با دسترسی فعلی شما هم‌گام نشده و به‌زودی خودکار اصلاح می‌شود.
- `syncError` — آخرین خطای هم‌گام‌سازی؛ در حالت عادی `null`.
- `webhookUrl` / `webhookSetAt` — آدرس وب‌هوک و زمان تنظیم آن؛ تنظیم‌نشده `null`.
- `createdAt` — زمان ساخت (ISO 8601، UTC).

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه ربات در بروکر. |

**پارامترهای مسیر**

```json
{
  "id": "31"
}
```

**نمونهٔ پاسخ**

```json
{
  "id": "31",
  "label": "ربات فروشگاه",
  "username": "my_shop_bot",
  "link": "https://broker.irnoti.com/b3f9a1c2/9e1f0c…",
  "suspended": false,
  "syncing": false,
  "syncError": null,
  "webhookUrl": null,
  "webhookSetAt": null,
  "createdAt": "2026-10-12T08:00:00.000Z"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 404 | `` | ربات پیدا نشد. |

</div>
</details>


<a id="broker-create"></a>
<details>
<summary><code>POST</code> <b>ثبت سرویس</b> — <code>/broker/bots</code></summary>

<div dir="rtl">

`POST /broker/bots`

دامنهٔ کلید: `broker.write` · سندباکس: خیر

سرویس را انتخاب و توکن یا کلید آن را ثبت کنید؛ لینک اختصاصی بگیرید.

`service` یکی از `telegram` (پیش‌فرض)، `gemini`، `openai`، `anthropic`، `groq`، `openrouter`، `mistral`، `deepseek`، `elevenlabs`، `github`، `stripe`، `sendgrid` است. اعتبارنامه از طریق بروکر سنجیده می‌شود (تلگرام با `getMe`، بقیه با یک درخواست سبک به همان سرویس) و رمزنگاری‌شده ذخیره می‌شود؛ هرگز در پاسخ‌ها برنمی‌گردد. لینک را به‌جای آدرس اصلی سرویس بگذارید و هدر احراز هویت نفرستید. متدهای `request`، `updates` و `webhook` فقط برای `telegram` هستند. کلید API فقط وقتی کار می‌کند که اشتراک شما قابلیت «کلید وب‌سرویس» و بروکر را داشته باشد.

**فیلدهای پاسخ:** `id`، `service`، `label`، `username`، `link`، `webhookUrl` و `suspended` مثل فهرست بات‌ها. توکن هرگز برنمی‌گردد.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `service` | body | `string` | خیر | نوع سرویس؛ پیش‌فرض telegram. |
| `label` | body | `string` | بله | نام دلخواه (حداکثر ۸۰ نویسه). |
| `token` | body | `string` | بله | توکن ربات (از BotFather) یا کلید API سرویس. |

**نمونهٔ درخواست**

```json
{
  "service": "openai",
  "label": "دستیار فروشگاه",
  "token": "sk-xxxxxxxxxxxxxxxxxxxxxxxxxxxx"
}
```

**نمونهٔ پاسخ**

```json
{
  "id": "31",
  "service": "openai",
  "label": "دستیار فروشگاه",
  "username": null,
  "link": "https://broker.irnoti.com/ok3f9a1c2/9e1f0c…",
  "webhookUrl": null,
  "suspended": false
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 400 | `invalid_token` | سرویس مقصد اعتبارنامه را نپذیرفت. |
| 409 | `bot_limit` | به سقف تعداد لینک رسیده‌اید. |
| 409 | `bot_exists` | این ربات قبلاً ثبت شده است. |
| 403 | `subscription_required` | برای استفاده اشتراک فعال لازم است. |

</div>
</details>


<a id="broker-rename"></a>
<details>
<summary><code>PATCH</code> <b>ویرایش نام</b> — <code>/broker/bots/{id}</code></summary>

<div dir="rtl">

`PATCH /broker/bots/{id}`

دامنهٔ کلید: `broker.write` · سندباکس: خیر

نام نمایشی ربات را عوض کنید.

پاسخ موفق بدون بدنه (۲۰۴) است.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه ربات در بروکر. |
| `label` | body | `string` | بله | نام جدید. |

**پارامترهای مسیر**

```json
{
  "id": "31"
}
```

**نمونهٔ درخواست**

```json
{
  "label": "ربات پشتیبانی"
}
```

</div>
</details>


<a id="broker-token"></a>
<details>
<summary><code>PUT</code> <b>تعویض توکن</b> — <code>/broker/bots/{id}/token</code></summary>

<div dir="rtl">

`PUT /broker/bots/{id}/token`

دامنهٔ کلید: `broker.write` · سندباکس: خیر

بعد از ساخت توکن جدید در BotFather، آن را برای همین ربات جایگزین کنید.

لینک جدید ساخته می‌شود، ثبت قبلی حذف می‌شود و وب‌هوک قبلی پاک می‌شود (دوباره تنظیمش کنید).

**پاسخ:** `link` — آدرس جدید بروکر؛ آدرس قبلی دیگر کار نمی‌کند.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه ربات در بروکر. |
| `token` | body | `string` | بله | توکن جدید. |

**پارامترهای مسیر**

```json
{
  "id": "31"
}
```

**نمونهٔ درخواست**

```json
{
  "token": "987654321:BBxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
}
```

**نمونهٔ پاسخ**

```json
{
  "link": "https://broker.irnoti.com/c7d2e4aa/1a2b3c…"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 409 | `same_token` | همان توکن فعلی است. |

</div>
</details>


<a id="broker-rotate"></a>
<details>
<summary><code>POST</code> <b>لینک جدید</b> — <code>/broker/bots/{id}/rotate</code></summary>

<div dir="rtl">

`POST /broker/bots/{id}/rotate`

دامنهٔ کلید: `broker.write` · سندباکس: خیر

اگر لینک لو رفت، لینک تازه بسازید؛ لینک قبلی از کار می‌افتد.

**پاسخ:** `link` — آدرس جدید بروکر برای همان توکن؛ آدرس قبلی دیگر کار نمی‌کند.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه ربات در بروکر. |

**پارامترهای مسیر**

```json
{
  "id": "31"
}
```

**نمونهٔ پاسخ**

```json
{
  "link": "https://broker.irnoti.com/b3f9a1c2/77aa00…"
}
```

</div>
</details>


<a id="broker-delete"></a>
<details>
<summary><code>DELETE</code> <b>حذف ربات</b> — <code>/broker/bots/{id}</code></summary>

<div dir="rtl">

`DELETE /broker/bots/{id}`

دامنهٔ کلید: `broker.write` · سندباکس: خیر

ربات را از بروکر حذف کنید؛ لینک و ثبت بروکر پاک می‌شود.

پاسخ موفق بدون بدنه (۲۰۴) است. ربات خود در تلگرام دست‌نخورده می‌ماند.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه ربات در بروکر. |

**پارامترهای مسیر**

```json
{
  "id": "31"
}
```

</div>
</details>


<a id="broker-request"></a>
<details>
<summary><code>POST</code> <b>ارسال درخواست به تلگرام</b> — <code>/broker/bots/{id}/request</code></summary>

<div dir="rtl">

`POST /broker/bots/{id}/request`

دامنهٔ کلید: `broker.request` · سندباکس: خیر

هر متد Bot API (sendMessage، sendPhoto، getChat، …) را از طریق بروکر اجرا کنید (فقط سرویس telegram).

`method` نام متد تلگرام و `params` پارامترهای آن (JSON) است. جواب خودِ تلگرام در `response` و کد HTTP آن در `status` برمی‌گردد؛ خطای تلگرام هم همین‌جا می‌آید. آپلود فایل مستقیم (multipart) پشتیبانی نمی‌شود؛ `file_id` یا URL بدهید، یا مستقیم با لینک ربات کار کنید. متدهای `logOut` و `close` مجاز نیستند و `setWebhook` / `deleteWebhook` مثل نقطه‌های وب‌هوک ثبت می‌شوند.

**پاسخ:** `status` کد HTTP برگشتی از سرویس مقصد و `response` بدنه همان پاسخ (بدون تغییر) است.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه ربات در بروکر. |
| `method` | body | `string` | بله | نام متد Bot API. |
| `params` | body | `object` | خیر | پارامترهای متد. |

**پارامترهای مسیر**

```json
{
  "id": "31"
}
```

**نمونهٔ درخواست**

```json
{
  "method": "sendMessage",
  "params": {
    "chat_id": 123456789,
    "text": "سلام از ایران 👋"
  }
}
```

**نمونهٔ پاسخ**

```json
{
  "status": 200,
  "response": {
    "ok": true,
    "result": {
      "message_id": 55,
      "chat": {
        "id": 123456789
      },
      "text": "سلام از ایران 👋"
    }
  }
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 400 | `invalid_method` | نام متد معتبر یا مجاز نیست. |
| 403 | `subscription_required` | اشتراک یا افزونه بروکر فعال نیست. |
| 503 | `broker_unavailable` | اتصال به بروکر برقرار نشد؛ کمی بعد دوباره تلاش کنید. |

</div>
</details>


<a id="broker-updates"></a>
<details>
<summary><code>POST</code> <b>دریافت درخواست‌ها (Polling)</b> — <code>/broker/bots/{id}/updates</code></summary>

<div dir="rtl">

`POST /broker/bots/{id}/updates`

دامنهٔ کلید: `broker.request` · سندباکس: خیر

پیام‌های رسیده به ربات را بخوانید (getUpdates)، بدون نیاز به سرور وب‌هوک.

فقط وقتی وب‌هوک تنظیم نیست کار می‌کند (قانون تلگرام). برای تأیید دریافت، `offset` را برابر `update_id` آخر + ۱ بگذارید. `timeout` تا ۲۵ ثانیه برای long polling.

**پاسخ:** `status` کد HTTP برگشتی از سرویس مقصد و `response` بدنه همان پاسخ (بدون تغییر) است.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه ربات در بروکر. |
| `offset` | body | `number` | خیر | شناسه اولین آپدیت موردنظر. |
| `limit` | body | `number` | خیر | ۱ تا ۱۰۰ (پیش‌فرض ۱۰۰). |
| `timeout` | body | `number` | خیر | ثانیه، حداکثر ۲۵. |
| `allowedUpdates` | body | `string[]` | خیر | نوع آپدیت‌های موردنظر. |

**پارامترهای مسیر**

```json
{
  "id": "31"
}
```

**نمونهٔ درخواست**

```json
{
  "limit": 10,
  "timeout": 10
}
```

**نمونهٔ پاسخ**

```json
{
  "status": 200,
  "response": {
    "ok": true,
    "result": [
      {
        "update_id": 801,
        "message": {
          "message_id": 5,
          "text": "سلام",
          "chat": {
            "id": 123456789
          }
        }
      }
    ]
  }
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 200 | `` | اگر وب‌هوک فعال باشد، تلگرام در response خطای 409 می‌دهد؛ اول وب‌هوک را حذف کنید. |

</div>
</details>


<a id="broker-webhook-get"></a>
<details>
<summary><code>GET</code> <b>وضعیت وب‌هوک</b> — <code>/broker/bots/{id}/webhook</code></summary>

<div dir="rtl">

`GET /broker/bots/{id}/webhook`

دامنهٔ کلید: `broker.read` · سندباکس: خیر

آدرس بازگشتی (وب‌هوک) تنظیم‌شده و وضعیت تحویل آن.

`url` همان آدرس سرور شماست (نه آدرس داخلی بروکر). `info` پاسخ getWebhookInfo تلگرام است (آپدیت‌های در صف، آخرین خطا).

**فیلدهای پاسخ:** `url` آدرس وب‌هوک شما، `setAt` زمان تنظیم، `status` کد HTTP تلگرام و `info` بدنه `getWebhookInfo`.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه ربات در بروکر. |

**پارامترهای مسیر**

```json
{
  "id": "31"
}
```

**نمونهٔ پاسخ**

```json
{
  "url": "https://shop.example.ir/telegram",
  "setAt": "2026-10-12T08:30:00.000Z",
  "status": 200,
  "info": {
    "ok": true,
    "result": {
      "url": "https://shop.example.ir/telegram",
      "pending_update_count": 0
    }
  }
}
```

</div>
</details>


<a id="broker-webhook-set"></a>
<details>
<summary><code>PUT</code> <b>تنظیم آدرس بازگشتی (وب‌هوک)</b> — <code>/broker/bots/{id}/webhook</code></summary>

<div dir="rtl">

`PUT /broker/bots/{id}/webhook`

دامنهٔ کلید: `broker.write` · سندباکس: خیر

آدرس سرور خودتان را بدهید؛ آپدیت‌های تلگرام از طریق بروکر به همان آدرس POST می‌شوند.

آدرس باید http/https عمومی باشد (آدرس شبکه داخلی رد می‌شود). اگر `secretToken` بدهید، بروکر آن را در هدر `X-Telegram-Bot-Api-Secret-Token` هر درخواست می‌فرستد تا اصالت را بسنجید. آدرس در پنل هم نمایش داده می‌شود. پاسخ سرور شما (مثلاً reply درون‌خطی) به تلگرام برمی‌گردد.

**پاسخ:** `status` کد HTTP برگشتی از سرویس مقصد و `response` بدنه همان پاسخ (بدون تغییر) است.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه ربات در بروکر. |
| `url` | body | `string` | بله | آدرس وب‌هوک سرور شما. |
| `secretToken` | body | `string` | خیر | حداکثر ۲۵۶ نویسه: حروف لاتین، عدد، _ و -. |
| `allowedUpdates` | body | `string[]` | خیر | مثلاً ["message", "callback_query"]. |
| `dropPendingUpdates` | body | `boolean` | خیر | پاک‌کردن آپدیت‌های معلق. |

**پارامترهای مسیر**

```json
{
  "id": "31"
}
```

**نمونهٔ درخواست**

```json
{
  "url": "https://shop.example.ir/telegram",
  "secretToken": "my_secret_123"
}
```

**نمونهٔ پاسخ**

```json
{
  "status": 200,
  "response": {
    "ok": true,
    "result": true,
    "description": "Webhook was set"
  }
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 400 | `invalid_webhook_url` | آدرس نامعتبر یا داخلی است. |

</div>
</details>


<a id="broker-webhook-delete"></a>
<details>
<summary><code>DELETE</code> <b>حذف وب‌هوک</b> — <code>/broker/bots/{id}/webhook</code></summary>

<div dir="rtl">

`DELETE /broker/bots/{id}/webhook`

دامنهٔ کلید: `broker.write` · سندباکس: خیر

وب‌هوک را بردارید (برای استفاده از getUpdates).

بدنه اختیاری: `{ "dropPendingUpdates": true }`.

**پاسخ:** `status` کد HTTP برگشتی از سرویس مقصد و `response` بدنه همان پاسخ (بدون تغییر) است.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه ربات در بروکر. |

**پارامترهای مسیر**

```json
{
  "id": "31"
}
```

**نمونهٔ پاسخ**

```json
{
  "status": 200,
  "response": {
    "ok": true,
    "result": true
  }
}
```

</div>
</details>


<a id="broker-move"></a>
<details>
<summary><code>POST</code> <b>انتقال ربات به پروژه</b> — <code>/broker/bots/{id}/move</code></summary>

<div dir="rtl">

`POST /broker/bots/{id}/move`

دامنهٔ کلید: `broker.write` · سندباکس: خیر

ربات را به یک پروژه سازمانی منتقل می‌کند.

فقط مالک حساب می‌تواند. پس از انتقال، اعضای پروژه طبق نقش خود به ربات دسترسی دارند.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه ربات. |
| `projectId` | body | `string` | بله | شناسه پروژه مقصد. |

**پارامترهای مسیر**

```json
{
  "id": "31"
}
```

**نمونهٔ درخواست**

```json
{
  "projectId": "4"
}
```

**نمونهٔ پاسخ**

```json
{
  "id": "31",
  "projectId": "4"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | ربات یا پروژه پیدا نشد یا متعلق به شما نیست. |

</div>
</details>
