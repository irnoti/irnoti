# لینک‌ساز، ردیابی کلیک و آزمون A/B

[← همهٔ دسته‌ها](README.md) · **فارسی** · [English](../en/linktracker.md) · [العربية](../ar/linktracker.md) · [Türkçe](../tr/linktracker.md) · [Русский](../ru/linktracker.md)

<div dir="rtl">

روی هر مورد بزنید تا باز شود.

</div>

<a id="linktracker-quickstart"></a>
<details>
<summary>📘 <b>لینک کوتاه و آزمون A/B</b></summary>

<div dir="rtl">

هر گیرنده لینک کوتاه یکتا می‌گیرد؛ کلیک‌ها شمرده می‌شود.

```bash
curl -X POST https://api.irnoti.com/v1/link-tracker/send -H "Authorization: Bearer $API_KEY" -H "Content-Type: application/json" \
  -d '{"lineId":"1","text":"تخفیف ویژه: {link}","url":"https://shop.example.com/offer","to":["09121234567"]}'
```

**آزمون A/B:** تا دو نسخه دیگر در `variants` بدهید. بخشی از مخاطبان نگه داشته می‌شود و پس از زمان تعیین‌شده نسخه برنده برای بقیه می‌رود؛ گزارش نرخ کلیک: `GET /link-tracker/campaigns/{batchId}`. برای تصمیم فوری: `POST /link-tracker/holdouts/{id}/send-now`.


</div>
</details>


<a id="lt-send"></a>
<details>
<summary><code>POST</code> <b>ارسال با لینک کوتاه ردیابی‌شده</b> — <code>/link-tracker/send</code></summary>

<div dir="rtl">

`POST /link-tracker/send`

دامنهٔ کلید: `sms.send` · سندباکس: خیر

پیامک حاوی لینک کوتاه یکتا برای هر گیرنده؛ کلیک‌ها شمارش می‌شود و می‌توانید آزمون A/B بگیرید.

متن باید جای لینک را با `{link}` نشان دهد. برای هر گیرنده یک کد ۸ نویسه‌ای ساخته می‌شود و `https://…/l/{code}` پس از ثبت کلیک به `url` هدایت می‌کند.

**آزمون A/B:** تا دو نسخه دیگر در `variants` بدهید. بخشی از مخاطبان (`holdoutPercent`، ۱۰ تا ۷۰) نگه داشته می‌شود؛ پس از `decideAfterMinutes` (۱۵ تا ۱۰٬۰۸۰ دقیقه) نسخه‌ای که کلیک بیشتری گرفته برای بقیه ارسال می‌شود. با `POST /link-tracker/holdouts/{id}/send-now` می‌توانید زودتر تصمیم بگیرید.

نیاز به احراز هویت کامل حساب و امکان «لینک‌ساز» در گروه کاربری شما دارد. سقف ۶۰ درخواست در دقیقه.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `lineId` | body | `string` | بله | شناسه خط فرستنده. |
| `text` | body | `string` | بله | متن پیام (حداکثر ۹۰۰ نویسه) با `{link}`. |
| `url` | body | `string` | بله | نشانی مقصد (http/https، حداکثر ۵۰۰ نویسه). |
| `variants` | body | `string[]` | خیر | تا ۲ نسخه دیگرِ متن برای آزمون A/B. |
| `holdoutPercent` | body | `integer` | خیر | درصد مخاطبانِ نگه‌داشته برای ارسال برنده آزمون (۱۰ تا ۷۰). |
| `decideAfterMinutes` | body | `integer` | خیر | پس از چند دقیقه برنده تعیین شود (۱۵ تا ۱۰٬۰۸۰). |
| `to` | body | `string[]` | خیر | شماره‌های گیرنده (حداکثر ۱۰٬۰۰۰). |
| `groupIds` | body | `string[]` | خیر | گروه‌های دفترچه تلفن. حداقل یکی از `to` یا `groupIds` الزامی است. |

**نمونهٔ درخواست**

```json
{
  "lineId": "1",
  "text": "تخفیف ویژه: {link}",
  "url": "https://shop.example.com/offer",
  "variants": [
    "فقط امروز! {link}"
  ],
  "holdoutPercent": 30,
  "decideAfterMinutes": 120,
  "to": [
    "09121234567"
  ]
}
```

**نمونهٔ پاسخ**

```json
{
  "batchId": "930",
  "count": 1,
  "totalPrice": "980",
  "holdout": 0
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 400 | `validation_error` | ورودی نامعتبر است (جزئیات در پاسخ). |
| 402 | `insufficient_balance` | اعتبار کافی نیست. |
| 403 | `feature_locked` | امکان لینک‌ساز برای گروه کاربری شما فعال نیست یا احراز هویت کامل نشده است. |
| 429 | `rate_limited` | تعداد درخواست از سقف مجاز بیشتر شد؛ پس از زمان `Retry-After` دوباره تلاش کنید. |

</div>
</details>


<a id="lt-holdouts"></a>
<details>
<summary><code>GET</code> <b>آزمون‌های در انتظار تصمیم</b> — <code>/link-tracker/holdouts</code></summary>

<div dir="rtl">

`GET /link-tracker/holdouts`

دامنهٔ کلید: `sms.read` · سندباکس: خیر

آزمون‌های A/B که هنوز برنده‌شان تعیین نشده.

برای هر آزمون شناسه، دسته مبدأ، تعداد نگه‌داشته‌شده و زمان تصمیم‌گیری خودکار برمی‌گردد.

**نمونهٔ پاسخ**

```json
[
  {
    "id": "12",
    "batchId": "930",
    "held": 150,
    "decideAt": "2026-10-30T12:00:00.000Z"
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


<a id="lt-holdout-now"></a>
<details>
<summary><code>POST</code> <b>تعیین فوری برنده آزمون</b> — <code>/link-tracker/holdouts/{id}/send-now</code></summary>

<div dir="rtl">

`POST /link-tracker/holdouts/{id}/send-now`

دامنهٔ کلید: `sms.send` · سندباکس: خیر

برنده را همین حالا انتخاب و برای مخاطبان نگه‌داشته‌شده ارسال می‌کند.

نسخه‌ای که تا این لحظه نرخ کلیک بیشتری دارد برنده است.

**فیلدهای پاسخ:** `winner` نسخه برنده (`A`، `B`، …)، `followBatchId` شناسه دسته ارسال دوم.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه آزمون (از `GET /link-tracker/holdouts`). |

**پارامترهای مسیر**

```json
{
  "id": "12"
}
```

**نمونهٔ پاسخ**

```json
{
  "winner": "B",
  "followBatchId": "931"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | آزمون پیدا نشد یا متعلق به شما نیست. |
| 402 | `insufficient_balance` | اعتبار کافی نیست. |

</div>
</details>


<a id="lt-campaigns"></a>
<details>
<summary><code>GET</code> <b>کمپین‌های لینک‌دار</b> — <code>/link-tracker/campaigns</code></summary>

<div dir="rtl">

`GET /link-tracker/campaigns`

دامنهٔ کلید: `sms.read` · سندباکس: خیر

فهرست ارسال‌های ردیابی‌شده با تعداد لینک و کلیک.

هر ردیف یک دسته (`batchId`) است؛ جزئیات هر کدام را با `GET /link-tracker/campaigns/{batchId}` ببینید.

**نمونهٔ پاسخ**

```json
[
  {
    "batchId": "930",
    "links": 1000,
    "uniqueClicks": 214,
    "createdAt": "2026-10-30T10:00:00.000Z"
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


<a id="lt-campaign"></a>
<details>
<summary><code>GET</code> <b>گزارش کمپین لینک‌دار</b> — <code>/link-tracker/campaigns/{batchId}</code></summary>

<div dir="rtl">

`GET /link-tracker/campaigns/{batchId}`

دامنهٔ کلید: `sms.read` · سندباکس: خیر

نرخ کلیک هر نسخه به‌همراه توزیع کشور، دستگاه و ساعت.

کلیک‌های یکتا هر گیرنده یک‌بار شمرده می‌شود (ربات‌ها و پیش‌نمایش‌ها حذف می‌شوند). `ctr` درصد با یک رقم اعشار است.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `batchId` | path | `string` | بله | شناسه دسته. |

**پارامترهای مسیر**

```json
{
  "batchId": "930"
}
```

**نمونهٔ پاسخ**

```json
{
  "variants": [
    {
      "variant": "A",
      "links": 350,
      "uniqueClicks": 61,
      "ctr": 17.4
    },
    {
      "variant": "B",
      "links": 350,
      "uniqueClicks": 88,
      "ctr": 25.1
    }
  ],
  "countries": [
    {
      "key": "IR",
      "count": 140
    }
  ]
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | کمپین پیدا نشد یا متعلق به شما نیست. |

</div>
</details>
