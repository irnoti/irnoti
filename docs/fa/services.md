# سفارش سرویس‌ها (منطقه‌ای، هدفمند، پیام‌رسان، صوتی، بین‌المللی)

[← همهٔ دسته‌ها](README.md) · **فارسی** · [English](../en/services.md) · [العربية](../ar/services.md) · [Türkçe](../tr/services.md) · [Русский](../ru/services.md)

<div dir="rtl">

روی هر مورد بزنید تا باز شود.

</div>

<a id="services-quickstart"></a>
<details>
<summary>📘 <b>راهنمای سفارش سرویس‌ها</b></summary>

<div dir="rtl">

مسیرهای `/services/{product}` یک جریان واحد برای ارسال‌های ویژه‌اند: **regional** (منطقه‌ای)، **targeted** (هدفمند)، **peyamap** (پیامپ)، **lbs** (مکان‌محور)، **smart** (هوشمند)، **messenger** (پیام‌رسان)، **voice** (صوتی) و **international** (بین‌المللی).

1. `GET /services/availability` و `GET /services/prices` را بخوانید.
2. با `POST /services/{product}/quote` قیمت را بگیرید (کسر اعتبار ندارد).
3. با `POST /services/{product}` سفارش را ثبت کنید.
4. با `GET /services/{product}/{id}` پیگیری یا با `/refresh` وضعیت را از پرووایدر تازه کنید.

برخی محصولات نیاز به فعال‌بودن ویژگی برای حساب و احراز هویت دارند.

</div>
</details>


<a id="services-availability"></a>
<details>
<summary><code>GET</code> <b>سرویس‌های فعال</b> — <code>/services/availability</code></summary>

<div dir="rtl">

`GET /services/availability`

دامنهٔ کلید: `sms.read` · سندباکس: خیر

کدام سرویس‌های سفارشی در دسترس است.

محصولات: `regional`، `targeted`، `peyamap`، `lbs`، `keywords`، `p2p`، `voicefile`، `voiceupload`، `smart`، `messenger`، `voice`، `international`.

**نمونهٔ پاسخ**

```json
{
  "regional": true,
  "voice": true
}
```

</div>
</details>


<a id="services-prices"></a>
<details>
<summary><code>GET</code> <b>تعرفه سرویس‌ها</b> — <code>/services/prices</code></summary>

<div dir="rtl">

`GET /services/prices`

دامنهٔ کلید: `sms.read` · سندباکس: خیر

قیمت واحد هر محصول برای گروه کاربری شما.

مبالغ به ریال و رشته‌اند. نرخ مقصدهای بین‌المللی در `GET /services/international/rates` است.

**نمونهٔ پاسخ**

```json
{
  "regional": "260",
  "targeted": "300"
}
```

</div>
</details>


<a id="services-intl-rates"></a>
<details>
<summary><code>GET</code> <b>نرخ پیامک بین‌المللی</b> — <code>/services/international/rates</code></summary>

<div dir="rtl">

`GET /services/international/rates`

دامنهٔ کلید: `sms.read` · سندباکس: خیر

مقصدها و قیمت هر بخش پیامک.

قبل از `POST /services/international` نرخ مقصد را از این فهرست ببینید.

**نمونهٔ پاسخ**

```json
{
  "items": [
    {
      "code": "TR",
      "name": "ترکیه",
      "pricePerPart": "900"
    }
  ]
}
```

</div>
</details>


<a id="services-voicefiles"></a>
<details>
<summary><code>GET</code> <b>پیام‌های صوتی آماده</b> — <code>/services/voicefile/files</code></summary>

<div dir="rtl">

`GET /services/voicefile/files`

دامنهٔ کلید: `sms.read` · سندباکس: خیر

فهرست پیام‌های صوتی آماده قابل پخش با `fileId` و عنوان.

`fileId` را در `POST /services/voicefile` بفرستید تا با تماس برای هر شماره پخش شود.

**نمونهٔ پاسخ**

```json
[
  {
    "fileId": 12,
    "title": "یادآوری قسط"
  }
]
```

</div>
</details>


<a id="services-smart-apps"></a>
<details>
<summary><code>GET</code> <b>اپ‌های اعلان برای ارسال هوشمند</b> — <code>/services/smart/apps</code></summary>

<div dir="rtl">

`GET /services/smart/apps`

دامنهٔ کلید: `sms.read` · سندباکس: خیر

اپ‌های شخصی SDK شما که ارسال هوشمند از آن‌ها اعلان می‌فرستد.

`id` را در `appId` سفارش `smart` بفرستید.

**نمونهٔ پاسخ**

```json
[
  {
    "id": "3",
    "name": "اپ فروشگاه"
  }
]
```

</div>
</details>


<a id="services-route"></a>
<details>
<summary><code>GET</code> <b>خط ارسال سرویس</b> — <code>/services/{product}/route</code></summary>

<div dir="rtl">

`GET /services/{product}/route`

دامنهٔ کلید: `sms.read` · سندباکس: خیر

آیا برای این سرویس خط ارسال را خودتان انتخاب می‌کنید و از بین کدام خطوط.

فقط برای `regional`، `targeted`، `peyamap`، `keywords` و `p2p`. اگر `pickLine` درست باشد یکی از `lines` را در فیلد `lineNumber` سفارش بفرستید؛ وگرنه خط را مدیریت تعیین کرده است.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `product` | path | `string` | بله |  |

**نمونهٔ پاسخ**

```json
{
  "routed": true,
  "pickLine": true,
  "lines": [
    "30001234"
  ],
  "defaultLine": null
}
```

</div>
</details>


<a id="services-audience"></a>
<details>
<summary><code>GET</code> <b>تعداد مخاطب موجود</b> — <code>/services/{product}/audience</code></summary>

<div dir="rtl">

`GET /services/{product}/audience`

دامنهٔ کلید: `sms.read` · سندباکس: خیر

برای منطقه‌ای و هدفمند، تعداد افراد موجود در بانک ارائه‌دهنده را برای فیلتر می‌دهد.

پارامترهای کوئری: `province`، `city`، `gender` (male|female)، `operator` (mci|irancell|rightel)، `ageFrom`، `ageTo`، `postalCode` (۳ تا ۵ رقم، برای `peyamap`). اگر ارائه‌دهنده نتواند بگوید `total` برابر null است.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `product` | path | `string` | بله |  |

**نمونهٔ پاسخ**

```json
{
  "total": 832572
}
```

</div>
</details>


<a id="services-quote"></a>
<details>
<summary><code>POST</code> <b>برآورد قیمت سفارش</b> — <code>/services/{product}/quote</code></summary>

<div dir="rtl">

`POST /services/{product}/quote`

دامنهٔ کلید: `sms.read` · سندباکس: خیر

بدون ثبت و کسر اعتبار، قیمت سفارش را می‌دهد.

بدنه مثل ثبت سفارش همان محصول است. محصول: `regional`، `targeted`، `peyamap`، `lbs`، `keywords`، `p2p`، `voicefile`، `voiceupload`، `smart`، `messenger`، `voice` یا `international`. اگر سرویس برای کاربر فعال نباشد خطای دسترسی می‌گیرید.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `product` | path | `string` | بله | نام محصول. |
| `text` | body | `string` | بله | متن پیام (تا ۹۰۰ نویسه؛ صوتی تا ۳۰۰). |

**پارامترهای مسیر**

```json
{
  "product": "regional"
}
```

**نمونهٔ درخواست**

```json
{
  "province": "تهران",
  "count": 1000,
  "text": "تخفیف ویژه"
}
```

**نمونهٔ پاسخ**

```json
{
  "quantity": 1000,
  "unitPrice": "260",
  "total": "260000"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 400 | `validation_error` | پارامترهای محصول نامعتبر است. |

</div>
</details>


<a id="services-create"></a>
<details>
<summary><code>POST</code> <b>ثبت سفارش سرویس</b> — <code>/services/{product}</code></summary>

<div dir="rtl">

`POST /services/{product}`

دامنهٔ کلید: `sms.send` · سندباکس: خیر

سفارش را ثبت و هزینه را از کیف پول کسر می‌کند.

فیلدهای بدنه به محصول بستگی دارد: `regional` (`province`، `city?`، `count`، `text`، `scheduledAt?`، `lineNumber?` فقط وقتی مدیر انتخاب خط را به کاربر داده)، `targeted` (فیلترهای مخاطب مثل `gender`، `ageFrom`، `ageTo`، `province`، `operator`، `job` + `count`، `text`)، `peyamap` (`operator`، `areas[]`، `text`)، `voiceupload` (`mediaId` فایل صوتی بارگذاری‌شده با `POST /media?purpose=voice_message`، `recipients[]`، `note?`؛ اپراتور دستی ارسال می‌کند و سفارش تا پایان `processing` می‌ماند)، `voicefile` (`fileId` از `GET /services/voicefile/files`، `recipients[]`؛ هزینه هر تماس، ویژگی `voice`)، `keywords` (`text` با %نام‌متغیر%، `rows[]` شامل `mobile` و `vars`، `lineNumber?`)، `p2p` (`peers[]` هرکدام `text` و `recipients[]`؛ هر peer یک سفارش جدا می‌سازد و پاسخ `{orders}` است)، `lbs` (`text`، `count`، `latitude`، `longitude`، `radius` ۲۰۰ تا ۵۰۰۰۰ متر، `startsAt`، `endsAt` به‌صورت ISO، `address?`، `moment?` با `enter|present|exit`، `gender?` با `all|male|female`، `device?` با `all|android|ios`، `ageFrom?`، `ageTo?`)، `smart` (`recipients[]`، `text` پیامک، `appId`، `pushTitle?`، `pushBody?`، `waitMinutes` ۵ تا ۱۴۴۰، `seenBy` با `delivered|clicked`؛ اول اعلان اپ و بعد از مهلت پیامک فقط برای ندیده‌ها، بدون کسر پیشاپیش) و `voice` / `international` (`recipients[]` تا ۱۰٬۰۰۰ شماره + `text`) و `messenger` (`channel`، `recipients[]`، `text`). تعداد منطقه‌ای/هدفمند ۱۰۰ تا ۱٬۰۰۰٬۰۰۰. سقف ۳۰ سفارش در دقیقه.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `product` | path | `string` | بله | نام محصول. |
| `text` | body | `string` | بله | متن پیام. |
| `count` | body | `integer` | خیر | تعداد مخاطب (منطقه‌ای/هدفمند). |
| `recipients` | body | `string[]` | خیر | شماره‌ها (smart، voice، messenger، international). |
| `scheduledAt` | body | `string` | خیر | زمان ارسال به‌صورت ISO 8601 (UTC). |

**پارامترهای مسیر**

```json
{
  "product": "smart"
}
```

**نمونهٔ درخواست**

```json
{
  "recipients": [
    "09121234567"
  ],
  "text": "سلام"
}
```

**نمونهٔ پاسخ**

```json
{
  "id": "61",
  "status": "pending"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 402 | `insufficient_balance` | اعتبار کافی نیست. |
| 403 | `kyc_required` | احراز هویت لازم است. |

</div>
</details>


<a id="services-list"></a>
<details>
<summary><code>GET</code> <b>سفارش‌های یک سرویس</b> — <code>/services/{product}</code></summary>

<div dir="rtl">

`GET /services/{product}`

دامنهٔ کلید: `sms.read` · سندباکس: خیر

سفارش‌های شما برای یک محصول.

محصول ناشناخته ۴۰۴ می‌دهد.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `product` | path | `string` | بله | نام محصول. |

**پارامترهای مسیر**

```json
{
  "product": "smart"
}
```

**نمونهٔ پاسخ**

```json
{
  "items": [
    {
      "id": "61",
      "status": "delivered"
    }
  ]
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 404 | `not_found` | محصول ناشناخته. |

</div>
</details>


<a id="services-get"></a>
<details>
<summary><code>GET</code> <b>جزئیات سفارش</b> — <code>/services/{product}/{id}</code></summary>

<div dir="rtl">

`GET /services/{product}/{id}`

دامنهٔ کلید: `sms.read` · سندباکس: خیر

وضعیت یک سفارش.

برای به‌روزرسانی وضعیت از پرووایدر، `POST /services/{product}/{id}/refresh` را بزنید و برای لغو `POST /services/{product}/{id}/cancel` (دامنه `sms.send`).

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `product` | path | `string` | بله | نام محصول. |
| `id` | path | `string` | بله | شناسه سفارش. |

**پارامترهای مسیر**

```json
{
  "product": "smart",
  "id": "61"
}
```

**نمونهٔ پاسخ**

```json
{
  "id": "61",
  "status": "delivered"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 404 | `not_found` | سفارش پیدا نشد. |

</div>
</details>


<a id="services-refresh"></a>
<details>
<summary><code>POST</code> <b>به‌روزرسانی وضعیت سفارش</b> — <code>/services/{product}/{id}/refresh</code></summary>

<div dir="rtl">

`POST /services/{product}/{id}/refresh`

دامنهٔ کلید: `sms.read` · سندباکس: خیر

وضعیت یک سفارش را از تأمین‌کننده دوباره می‌پرسد.

برای وقتی که منتظر نتیجه سفارش هستید. محصول‌ها همان مقادیر `GET /services/availability` هستند.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `product` | path | `string` | بله | نوع محصول. |
| `id` | path | `string` | بله | شناسه سفارش. |

**پارامترهای مسیر**

```json
{
  "product": "targeted",
  "id": "15"
}
```

**نمونهٔ پاسخ**

```json
{
  "id": "15",
  "status": "processing"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | سفارش پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="services-cancel"></a>
<details>
<summary><code>POST</code> <b>لغو سفارش</b> — <code>/services/{product}/{id}/cancel</code></summary>

<div dir="rtl">

`POST /services/{product}/{id}/cancel`

دامنهٔ کلید: `sms.send` · سندباکس: خیر

سفارشی را که هنوز اجرا نشده لغو و هزینه را برمی‌گرداند.

فقط سفارش‌های در انتظار قابل لغو هستند.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `product` | path | `string` | بله | نوع محصول. |
| `id` | path | `string` | بله | شناسه سفارش. |

**پارامترهای مسیر**

```json
{
  "product": "targeted",
  "id": "15"
}
```

**نمونهٔ پاسخ**

```json
{
  "id": "15",
  "status": "cancelled",
  "refunded": "250000"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | سفارش پیدا نشد یا متعلق به شما نیست. |
| 409 | `conflict` | سفارش دیگر قابل لغو نیست. |

</div>
</details>
