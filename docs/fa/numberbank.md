# بانک شماره (ارسال هدفمند)

[← همهٔ دسته‌ها](README.md) · **فارسی** · [English](../en/numberbank.md) · [العربية](../ar/numberbank.md) · [Türkçe](../tr/numberbank.md) · [Русский](../ru/numberbank.md)

<div dir="rtl">

روی هر مورد بزنید تا باز شود.

</div>

<a id="nb-list"></a>
<details>
<summary><code>GET</code> <b>فهرست بانک‌های شماره</b> — <code>/number-banks</code></summary>

<div dir="rtl">

`GET /number-banks`

دامنهٔ کلید: `sms.read` · سندباکس: خیر

بانک‌های شماره در دسترس برای ارسال هدفمند به مخاطبان خارج از دفترچه شما.

هر بانک: نام، دسته، توضیح، برچسب‌ها، تعداد شماره فعال و کارمزد هر شماره (ریال). شماره‌ها به شما نمایش داده نمی‌شود؛ فقط می‌توانید با فیلتر برای تعداد مشخصی از آن‌ها ارسال کنید.

**نمونهٔ پاسخ**

```json
[
  {
    "id": "3",
    "name": "مشتریان تهران",
    "category": "فروشگاه",
    "description": null,
    "tags": [
      "تهران"
    ],
    "available": 48210,
    "feePerNumber": "20"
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


<a id="nb-facets"></a>
<details>
<summary><code>GET</code> <b>فیلترهای بانک</b> — <code>/number-banks/{id}/facets</code></summary>

<div dir="rtl">

`GET /number-banks/{id}/facets`

دامنهٔ کلید: `sms.read` · سندباکس: خیر

مقادیر قابل‌انتخاب (اپراتور، استان، شهر، برچسب) و شمارش هر کدام.

برای ساخت فیلتر `POST /number-banks/quote|send` استفاده می‌شود.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه بانک. |

**پارامترهای مسیر**

```json
{
  "id": "3"
}
```

**نمونهٔ پاسخ**

```json
{
  "operators": [
    {
      "key": "mci",
      "count": 21000
    }
  ],
  "provinces": [
    {
      "key": "تهران",
      "count": 30100
    }
  ],
  "cities": [],
  "tags": []
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | بانک پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="nb-quote"></a>
<details>
<summary><code>POST</code> <b>برآورد هزینه ارسال از بانک</b> — <code>/number-banks/quote</code></summary>

<div dir="rtl">

`POST /number-banks/quote`

دامنهٔ کلید: `sms.read` · سندباکس: خیر

هزینه ارسال به `count` شماره فیلترشده را بدون ارسال محاسبه می‌کند.

**فیلدهای پاسخ:** `available` تعداد شماره منطبق با فیلتر، `parts` تعداد بخش پیامک، `smsPriceEach` قیمت هر پیامک، `estimatedSms` جمع پیامک‌ها، `fee` کارمزد بانک و `estimatedTotal` مجموع (همه ریال و رشته).

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `bankId` | body | `string` | بله | شناسه بانک. |
| `count` | body | `integer` | بله | تعداد شماره هدف. |
| `filters` | body | `object` | خیر | `{ operator?: mci\|irancell\|rightel\|other, province?, city?, tag? }`؛ همه شروط با هم اعمال می‌شود. |
| `lineId` | body | `string` | بله | خط فرستنده. |
| `text` | body | `string` | بله | متن پیام (حداکثر ۱۰۰۰ نویسه). |

**نمونهٔ درخواست**

```json
{
  "bankId": "3",
  "count": 1000,
  "filters": {
    "operator": "mci",
    "province": "تهران"
  },
  "lineId": "1",
  "text": "سلام، تخفیف ویژه!"
}
```

**نمونهٔ پاسخ**

```json
{
  "available": 21000,
  "parts": 1,
  "smsPriceEach": "980",
  "estimatedSms": "980000",
  "fee": "20000",
  "estimatedTotal": "1000000"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 400 | `validation_error` | ورودی نامعتبر است (جزئیات در پاسخ). |
| 404 | `not_found` | بانک پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="nb-send"></a>
<details>
<summary><code>POST</code> <b>ارسال به شماره‌های بانک</b> — <code>/number-banks/send</code></summary>

<div dir="rtl">

`POST /number-banks/send`

دامنهٔ کلید: `sms.send` · سندباکس: خیر

پیام را برای `count` شماره فیلترشده از بانک می‌فرستد؛ کارمزد بانک و هزینه پیامک با هم کسر می‌شود.

اگر ارسال پس از کسر کارمزد ردّ شود، کارمزد بازگردانده می‌شود. گیرندگان فهرست مسدودی/لغو عضویت حذف می‌شوند. نیاز به احراز هویت کامل.

**فیلدهای پاسخ:** `batchId`، `count`، `smsPrice` و `fee` (ریال، رشته) و `replayed`.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `bankId` | body | `string` | بله | شناسه بانک. |
| `count` | body | `integer` | بله | تعداد شماره هدف. |
| `filters` | body | `object` | خیر | `{ operator?: mci\|irancell\|rightel\|other, province?, city?, tag? }`؛ همه شروط با هم اعمال می‌شود. |
| `lineId` | body | `string` | بله | خط فرستنده. |
| `text` | body | `string` | بله | متن پیام. |
| `Idempotency-Key` | header | `string` | خیر | کلید یکتا (حداکثر ۱۰۰ نویسه). ارسال دوباره با همان کلید، کار تکراری نمی‌سازد و نتیجه قبلی را برمی‌گرداند. |

**سرآیندها**

```json
{
  "Idempotency-Key": "nb-77"
}
```

**نمونهٔ درخواست**

```json
{
  "bankId": "3",
  "count": 1000,
  "filters": {
    "operator": "mci"
  },
  "lineId": "1",
  "text": "سلام، تخفیف ویژه!"
}
```

**نمونهٔ پاسخ**

```json
{
  "batchId": "940",
  "count": 1000,
  "smsPrice": "980000",
  "fee": "20000",
  "replayed": false
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 400 | `validation_error` | ورودی نامعتبر است (جزئیات در پاسخ). |
| 402 | `insufficient_balance` | اعتبار کافی نیست. |
| 404 | `not_found` | بانک پیدا نشد یا متعلق به شما نیست. |

</div>
</details>
