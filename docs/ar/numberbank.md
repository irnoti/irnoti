# بنك الأرقام (الإرسال الموجَّه)

[← جميع الفئات](README.md) · [فارسی](../fa/numberbank.md) · [English](../en/numberbank.md) · **العربية** · [Türkçe](../tr/numberbank.md) · [Русский](../ru/numberbank.md)

<div dir="rtl">

انقر على أي عنصر لفتحه.

</div>

<a id="nb-list"></a>
<details>
<summary><code>GET</code> <b>قائمة بنوك الأرقام</b> — <code>/number-banks</code></summary>

<div dir="rtl">

`GET /number-banks`

صلاحية المفتاح: `sms.read` · البيئة التجريبية: لا

بنوك الأرقام المتاحة للإرسال الموجَّه إلى مخاطبين خارج دليلك.

لكل بنك: الاسم والفئة والوصف والوسوم وعدد الأرقام النشطة ورسوم كل رقم (بالريال). لا تُعرض لك الأرقام؛ يمكنك فقط الإرسال إلى عدد محدد منها باستخدام عوامل التصفية.

**مثال الاستجابة**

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

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |

</div>
</details>


<a id="nb-facets"></a>
<details>
<summary><code>GET</code> <b>عوامل تصفية البنك</b> — <code>/number-banks/{id}/facets</code></summary>

<div dir="rtl">

`GET /number-banks/{id}/facets`

صلاحية المفتاح: `sms.read` · البيئة التجريبية: لا

القيم القابلة للاختيار (المشغّل، المحافظة، المدينة، الوسم) وعدد كل منها.

تُستخدم لبناء عامل التصفية في `POST /number-banks/quote|send`.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف البنك. |

**معاملات المسار**

```json
{
  "id": "3"
}
```

**مثال الاستجابة**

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

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على البنك أو أنه لا يخصك. |

</div>
</details>


<a id="nb-quote"></a>
<details>
<summary><code>POST</code> <b>تقدير تكلفة الإرسال من البنك</b> — <code>/number-banks/quote</code></summary>

<div dir="rtl">

`POST /number-banks/quote`

صلاحية المفتاح: `sms.read` · البيئة التجريبية: لا

يحسب تكلفة الإرسال إلى `count` من الأرقام المصفّاة دون إرسال.

**حقول الاستجابة:** `available` عدد الأرقام المطابقة لعامل التصفية، `parts` عدد أجزاء الرسالة القصيرة، `smsPriceEach` سعر كل رسالة، `estimatedSms` مجموع الرسائل، `fee` رسوم البنك و`estimatedTotal` الإجمالي (الكل بالريال وكسلسلة نصية).

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `bankId` | body | `string` | نعم | معرّف البنك. |
| `count` | body | `integer` | نعم | عدد الأرقام المستهدفة. |
| `filters` | body | `object` | لا | `{ operator?: mci\|irancell\|rightel\|other, province?, city?, tag? }`؛ تُطبَّق كل الشروط معًا. |
| `lineId` | body | `string` | نعم | خط المرسل. |
| `text` | body | `string` | نعم | نص الرسالة (بحد أقصى ۱۰۰۰ محرف). |

**مثال الطلب**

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

**مثال الاستجابة**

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

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 400 | `validation_error` | المدخلات غير صالحة (التفاصيل في الاستجابة). |
| 404 | `not_found` | لم يُعثر على البنك أو أنه لا يخصك. |

</div>
</details>


<a id="nb-send"></a>
<details>
<summary><code>POST</code> <b>الإرسال إلى أرقام البنك</b> — <code>/number-banks/send</code></summary>

<div dir="rtl">

`POST /number-banks/send`

صلاحية المفتاح: `sms.send` · البيئة التجريبية: لا

يرسل الرسالة إلى `count` من الأرقام المصفّاة من البنك؛ تُخصم رسوم البنك وتكلفة الرسائل معًا.

إذا رُفض الإرسال بعد خصم الرسوم تُعاد الرسوم. يُحذف المستلمون الموجودون في قائمة الحظر/إلغاء الاشتراك. يتطلب تحققًا كاملًا من الهوية.

**حقول الاستجابة:** `batchId`، `count`، `smsPrice` و`fee` (بالريال، سلسلة نصية) و`replayed`.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `bankId` | body | `string` | نعم | معرّف البنك. |
| `count` | body | `integer` | نعم | عدد الأرقام المستهدفة. |
| `filters` | body | `object` | لا | `{ operator?: mci\|irancell\|rightel\|other, province?, city?, tag? }`؛ تُطبَّق كل الشروط معًا. |
| `lineId` | body | `string` | نعم | خط المرسل. |
| `text` | body | `string` | نعم | نص الرسالة. |
| `Idempotency-Key` | header | `string` | لا | مفتاح فريد (بحد أقصى ۱۰۰ محرف). إعادة الإرسال بالمفتاح نفسه لا تنشئ مهمة مكررة، بل تعيد النتيجة السابقة. |

**الترويسات**

```json
{
  "Idempotency-Key": "nb-77"
}
```

**مثال الطلب**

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

**مثال الاستجابة**

```json
{
  "batchId": "940",
  "count": 1000,
  "smsPrice": "980000",
  "fee": "20000",
  "replayed": false
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 400 | `validation_error` | المدخلات غير صالحة (التفاصيل في الاستجابة). |
| 402 | `insufficient_balance` | الرصيد غير كافٍ. |
| 404 | `not_found` | لم يُعثر على البنك أو أنه لا يخصك. |

</div>
</details>
