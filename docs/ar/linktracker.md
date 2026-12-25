# منشئ الروابط وتتبع النقرات واختبار A/B

[← جميع الفئات](README.md) · [فارسی](../fa/linktracker.md) · [English](../en/linktracker.md) · **العربية** · [Türkçe](../tr/linktracker.md) · [Русский](../ru/linktracker.md)

<div dir="rtl">

انقر على أي عنصر لفتحه.

</div>

<a id="linktracker-quickstart"></a>
<details>
<summary>📘 <b>الرابط القصير واختبار A/B</b></summary>

<div dir="rtl">

يحصل كل مستلم على رابط قصير فريد؛ وتُحتسب النقرات.

```bash
curl -X POST https://api.irnoti.com/v1/link-tracker/send -H "Authorization: Bearer $API_KEY" -H "Content-Type: application/json" \
  -d '{"lineId":"1","text":"تخفيض خاص: {link}","url":"https://shop.example.com/offer","to":["09121234567"]}'
```

**اختبار A/B:** قدّم حتى نسختين إضافيتين في `variants`. يُحتجز جزء من الجمهور، وبعد المدة المحددة تُرسَل النسخة الفائزة إلى الباقين؛ تقرير معدل النقر: `GET /link-tracker/campaigns/{batchId}`. للقرار الفوري: `POST /link-tracker/holdouts/{id}/send-now`.

</div>
</details>


<a id="lt-send"></a>
<details>
<summary><code>POST</code> <b>الإرسال برابط مختصر متتبَّع</b> — <code>/link-tracker/send</code></summary>

<div dir="rtl">

`POST /link-tracker/send`

صلاحية المفتاح: `sms.send` · البيئة التجريبية: لا

رسالة قصيرة تحتوي على رابط مختصر فريد لكل مستلم؛ تُحصى النقرات ويمكنك إجراء اختبار A/B.

يجب أن يحدد النص موضع الرابط بـ `{link}`. يُنشأ لكل مستلم رمز من ۸ محارف، ويوجّه `https://…/l/{code}` إلى `url` بعد تسجيل النقرة.

**اختبار A/B:** قدّم حتى نسختين أخريين في `variants`. يُحتجز جزء من المخاطبين (`holdoutPercent`، من ۱۰ إلى ۷۰)؛ وبعد `decideAfterMinutes` (من ۱۵ إلى ۱۰٬۰۸۰ دقيقة) تُرسل للباقين النسخة التي حصلت على نقرات أكثر. يمكنك اتخاذ القرار أبكر عبر `POST /link-tracker/holdouts/{id}/send-now`.

يتطلب تحققًا كاملًا من هوية الحساب وميزة «منشئ الروابط» في مجموعة المستخدمين لديك. الحد ۶۰ طلبًا في الدقيقة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `lineId` | body | `string` | نعم | معرّف خط المرسل. |
| `text` | body | `string` | نعم | نص الرسالة (بحد أقصى ۹۰۰ محرف) مع `{link}`. |
| `url` | body | `string` | نعم | عنوان الوجهة (http/https، بحد أقصى ۵۰۰ محرف). |
| `variants` | body | `string[]` | لا | حتى نسختين أخريين من النص لاختبار A/B. |
| `holdoutPercent` | body | `integer` | لا | نسبة المخاطبين المحتجزين لإرسال النسخة الفائزة (من ۱۰ إلى ۷۰). |
| `decideAfterMinutes` | body | `integer` | لا | بعد كم دقيقة يُحدَّد الفائز (من ۱۵ إلى ۱۰٬۰۸۰). |
| `to` | body | `string[]` | لا | أرقام المستلمين (بحد أقصى ۱۰٬۰۰۰). |
| `groupIds` | body | `string[]` | لا | مجموعات دليل الهاتف. يلزم تقديم `to` أو `groupIds` على الأقل. |

**مثال الطلب**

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

**مثال الاستجابة**

```json
{
  "batchId": "930",
  "count": 1,
  "totalPrice": "980",
  "holdout": 0
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 400 | `validation_error` | المدخلات غير صالحة (التفاصيل في الاستجابة). |
| 402 | `insufficient_balance` | الرصيد غير كافٍ. |
| 403 | `feature_locked` | ميزة منشئ الروابط غير مفعَّلة لمجموعة المستخدمين لديك أو لم يكتمل التحقق من الهوية. |
| 429 | `rate_limited` | عدد الطلبات تجاوز الحد المسموح؛ أعد المحاولة بعد المدة `Retry-After`. |

</div>
</details>


<a id="lt-holdouts"></a>
<details>
<summary><code>GET</code> <b>الاختبارات المنتظرة للقرار</b> — <code>/link-tracker/holdouts</code></summary>

<div dir="rtl">

`GET /link-tracker/holdouts`

صلاحية المفتاح: `sms.read` · البيئة التجريبية: لا

اختبارات A/B التي لم يُحدَّد فائزها بعد.

لكل اختبار يعود المعرّف والدفعة المصدر وعدد المحتجزين ووقت القرار التلقائي.

**مثال الاستجابة**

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

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |

</div>
</details>


<a id="lt-holdout-now"></a>
<details>
<summary><code>POST</code> <b>تحديد فائز الاختبار فورًا</b> — <code>/link-tracker/holdouts/{id}/send-now</code></summary>

<div dir="rtl">

`POST /link-tracker/holdouts/{id}/send-now`

صلاحية المفتاح: `sms.send` · البيئة التجريبية: لا

يختار الفائز الآن ويرسل للمخاطبين المحتجزين.

الفائز هو النسخة ذات معدل النقر الأعلى حتى هذه اللحظة.

**حقول الاستجابة:** `winner` النسخة الفائزة (`A`، `B`، …)، `followBatchId` معرّف دفعة الإرسال الثاني.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف الاختبار (من `GET /link-tracker/holdouts`). |

**معاملات المسار**

```json
{
  "id": "12"
}
```

**مثال الاستجابة**

```json
{
  "winner": "B",
  "followBatchId": "931"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على الاختبار أو أنه لا يخصك. |
| 402 | `insufficient_balance` | الرصيد غير كافٍ. |

</div>
</details>


<a id="lt-campaigns"></a>
<details>
<summary><code>GET</code> <b>الحملات ذات الروابط</b> — <code>/link-tracker/campaigns</code></summary>

<div dir="rtl">

`GET /link-tracker/campaigns`

صلاحية المفتاح: `sms.read` · البيئة التجريبية: لا

قائمة الإرسالات المتتبَّعة مع عدد الروابط والنقرات.

كل صف دفعة (`batchId`)؛ اطّلع على تفاصيل كل منها عبر `GET /link-tracker/campaigns/{batchId}`.

**مثال الاستجابة**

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

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |

</div>
</details>


<a id="lt-campaign"></a>
<details>
<summary><code>GET</code> <b>تقرير حملة ذات رابط</b> — <code>/link-tracker/campaigns/{batchId}</code></summary>

<div dir="rtl">

`GET /link-tracker/campaigns/{batchId}`

صلاحية المفتاح: `sms.read` · البيئة التجريبية: لا

معدل النقر لكل نسخة مع التوزيع حسب البلد والجهاز والساعة.

تُحتسب النقرات الفريدة لكل مستلم مرة واحدة (تُستبعد الروبوتات والمعاينات). `ctr` نسبة مئوية بمنزلة عشرية واحدة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `batchId` | path | `string` | نعم | معرّف الدفعة. |

**معاملات المسار**

```json
{
  "batchId": "930"
}
```

**مثال الاستجابة**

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

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على الحملة أو أنها لا تخصك. |

</div>
</details>
