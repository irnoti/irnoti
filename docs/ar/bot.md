# منشئ البوتات (تيليجرام و«بله»)

[← جميع الفئات](README.md) · [فارسی](../fa/bot.md) · [English](../en/bot.md) · **العربية** · [Türkçe](../tr/bot.md) · [Русский](../ru/bot.md)

<div dir="rtl">

انقر على أي عنصر لفتحه.

</div>

<a id="bot-quickstart"></a>
<details>
<summary>📘 <b>البدء السريع مع منشئ البوتات</b></summary>

<div dir="rtl">

ينشئ منشئ البوتات بوتًا على Telegram أو Bale برمزك الخاص، ويجهّزه لإرسال الرسائل ورموز التحقق.

## ۱. المفتاح
أنشئ مفتاحًا بنطاقي `bot.read` (للقراءة) و`bot.send` (للإرسال).

## ۲. البوتات
```bash
curl https://api.irnoti.com/v1/botbuilder/bots -H "Authorization: Bearer $API_KEY"
```
إنشاء البوت وتجديده (السعر والنوع) يتم من لوحة التحكم؛ و`joinUrl` هو رابط الانضمام، ويمكنك إضافة وسم `ref` لكل حملة (`…/b/ab12cd/ig-campaign`).

## ۳. إرسال الرسائل
```bash
curl -X POST https://api.irnoti.com/v1/botbuilder/bots/5/send \
  -H "Authorization: Bearer $API_KEY" -H "Content-Type: application/json" -H "Idempotency-Key: order-18" \
  -d '{"to":{"phone":"09121234567"},"message":{"text":"تم إرسال طلبك ✅"}}'
```
يحتوي `to` على واحد بالضبط من `chatId` أو `ref` أو `phone` أو `all`. ويجب أن يكون المشترك قد بدأ البوت مسبقًا.

## ۴. رمز التحقق
يرسل `POST …/otp` رمزًا من ۴ إلى ۸ أرقام ويعيد الرمز نفسه في الاستجابة لتقارنه بما يُدخله المستخدم؛ وهو بديل رخيص للرسائل القصيرة لمستخدمي البوت.

</div>
</details>


<a id="bot-info"></a>
<details>
<summary><code>GET</code> <b>معلومات منشئ البوتات</b> — <code>/botbuilder/info</code></summary>

<div dir="rtl">

`GET /botbuilder/info`

صلاحية المفتاح: `bot.read` · البيئة التجريبية: لا

أنواع البوتات والتعرفة وحدود حسابك.

لعرض خيارات إنشاء البوت (تعريفي، متجري، …) والسعر الشهري لكل نوع ومدد التجديد (۱ أو ۳ أو ۶ أو ۱۲ شهرًا).

**مثال الاستجابة**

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

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |

</div>
</details>


<a id="bot-list"></a>
<details>
<summary><code>GET</code> <b>قائمة البوتات</b> — <code>/botbuilder/bots</code></summary>

<div dir="rtl">

`GET /botbuilder/bots`

صلاحية المفتاح: `bot.read` · البيئة التجريبية: لا

البوتات المنشأة بمنشئ البوتات.

لكل بوت: المعرّف والقناة (`telegram`/`bale`) والاسم واسم المستخدم والحالة (`active`/`paused`) والنوع وتاريخ انتهاء الاشتراك (`paidUntil`) ورابط الانضمام (`joinUrl`) والرابط المباشر وعدد المشتركين. يرد البوت المقترن (تيليجرام+«بله») تحت `pair`.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `projectId` | query | `string` | لا | بوت مشروع واحد فقط. |

**مثال الاستجابة**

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

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |

</div>
</details>


<a id="bot-get"></a>
<details>
<summary><code>GET</code> <b>تفاصيل البوت</b> — <code>/botbuilder/bots/{id}</code></summary>

<div dir="rtl">

`GET /botbuilder/bots/{id}`

صلاحية المفتاح: `bot.read` · البيئة التجريبية: لا

مواصفات بوت.

بنية عنصر القائمة نفسها مع رسالة الترحيب والمساعدة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف البوت. |

**معاملات المسار**

```json
{
  "id": "5"
}
```

**مثال الاستجابة**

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

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على البوت أو أنه لا يخصك. |

</div>
</details>


<a id="bot-customers"></a>
<details>
<summary><code>GET</code> <b>زبائن البوت</b> — <code>/botbuilder/bots/{id}/customers</code></summary>

<div dir="rtl">

`GET /botbuilder/bots/{id}/customers`

صلاحية المفتاح: `bot.read` · البيئة التجريبية: لا

الزبائن المسجَّلون (الاسم، الهاتف، العنوان).

يُبحث بـ `q` ويُقسَّم إلى صفحات بـ `take`/`before`.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف البوت. |
| `q` | query | `string` | لا | عبارة البحث. |
| `take` | query | `integer` | لا | العدد. |
| `before` | query | `string` | لا | المعرّفات الأصغر فقط. |

**معاملات المسار**

```json
{
  "id": "5"
}
```

**مثال الاستجابة**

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

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على البوت أو أنه لا يخصك. |

</div>
</details>


<a id="bot-subscribers"></a>
<details>
<summary><code>GET</code> <b>مشتركو البوت</b> — <code>/botbuilder/bots/{id}/subscribers</code></summary>

<div dir="rtl">

`GET /botbuilder/bots/{id}/subscribers`

صلاحية المفتاح: `bot.read` · البيئة التجريبية: لا

المستخدمون الذين بدأوا البوت.

الأحدث أولًا؛ التقسيم إلى صفحات بـ `take`/`before`.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف البوت. |
| `take` | query | `integer` | لا | العدد. |
| `before` | query | `string` | لا | المعرّفات الأصغر فقط. |

**معاملات المسار**

```json
{
  "id": "5"
}
```

**مثال الاستجابة**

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

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على البوت أو أنه لا يخصك. |

</div>
</details>


<a id="bot-messages"></a>
<details>
<summary><code>GET</code> <b>رسائل البوت المرسلة</b> — <code>/botbuilder/bots/{id}/messages</code></summary>

<div dir="rtl">

`GET /botbuilder/bots/{id}/messages`

صلاحية المفتاح: `bot.read` · البيئة التجريبية: لا

سجل الرسائل التي أرسلها البوت.

لكل صف: الحالة (`queued`/`sent`/`failed`) والخطأ والتكلفة (بالريال، سلسلة نصية).

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف البوت. |
| `take` | query | `integer` | لا | العدد (بحد أقصى ۲۰۰). |
| `before` | query | `string` | لا | المعرّفات الأصغر فقط. |

**معاملات المسار**

```json
{
  "id": "5"
}
```

**مثال الاستجابة**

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

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على البوت أو أنه لا يخصك. |

</div>
</details>


<a id="bot-stats"></a>
<details>
<summary><code>GET</code> <b>إحصاءات إرسال البوت</b> — <code>/botbuilder/bots/{id}/stats</code></summary>

<div dir="rtl">

`GET /botbuilder/bots/{id}/stats`

صلاحية المفتاح: `bot.read` · البيئة التجريبية: لا

عدد الرسائل المرسلة والفاشلة والمنتظرة.

أعداد صحيحة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف البوت. |

**معاملات المسار**

```json
{
  "id": "5"
}
```

**مثال الاستجابة**

```json
{
  "sent": 1200,
  "failed": 14,
  "queued": 0
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على البوت أو أنه لا يخصك. |

</div>
</details>


<a id="bot-shop-orders"></a>
<details>
<summary><code>GET</code> <b>طلبات متجر البوت</b> — <code>/botbuilder/bots/{id}/shop/orders</code></summary>

<div dir="rtl">

`GET /botbuilder/bots/{id}/shop/orders`

صلاحية المفتاح: `bot.read` · البيئة التجريبية: لا

الطلبات المسجَّلة في البوت المتجري.

الحالة: `new`، `confirmed`، `shipped`، `done`، `canceled`. يصفّي `payment` طريقة الدفع.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف البوت. |
| `status` | query | `string` | لا | تصفية حالة الطلب. |
| `payment` | query | `string` | لا | تصفية طريقة الدفع. |

**معاملات المسار**

```json
{
  "id": "5"
}
```

**معاملات الاستعلام**

```json
{
  "status": "new"
}
```

**مثال الاستجابة**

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

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على البوت أو أنه لا يخصك. |

</div>
</details>


<a id="bot-shop-stats"></a>
<details>
<summary><code>GET</code> <b>إحصاءات متجر البوت</b> — <code>/botbuilder/bots/{id}/shop/stats</code></summary>

<div dir="rtl">

`GET /botbuilder/bots/{id}/shop/stats`

صلاحية المفتاح: `bot.read` · البيئة التجريبية: لا

مجموع الطلبات والمبيعات.

المبالغ بالريال وعلى شكل سلاسل نصية.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف البوت. |

**معاملات المسار**

```json
{
  "id": "5"
}
```

**مثال الاستجابة**

```json
{
  "orders": 42,
  "revenue": "52000000",
  "pending": 3
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على البوت أو أنه لا يخصك. |

</div>
</details>


<a id="bot-send"></a>
<details>
<summary><code>POST</code> <b>إرسال رسالة من البوت</b> — <code>/botbuilder/bots/{id}/send</code></summary>

<div dir="rtl">

`POST /botbuilder/bots/{id}/send`

صلاحية المفتاح: `bot.send` · البيئة التجريبية: لا

يرسل رسالة أو وسائط إلى مشترك (أو إلى الجميع).

الإرسال دائمًا غير متزامن وعبر قائمة الانتظار. للمخاطب الواحد يرد `recipient` في الاستجابة. الإرسال إلى `all` مسموح فقط للبوتات ذات الاشتراك الفعّال.

**ملاحظة:** يجب أن يكون المشترك قد بدأ البوت مسبقًا.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف البوت. |
| `to` | body | `object` | نعم | المخاطب؛ واحد بالضبط من `chatId` أو `ref` (وسم رابط الانضمام) أو `phone` (الرقم المسجَّل في البوت) أو `all: true` (كل المشتركين). |
| `message` | body | `object` | نعم | `{ text?, parseMode?: HTML\|Markdown, buttons?, media?: {type, url}, silent? }`؛ النص أو الوسائط إلزامي (النص ≤۴۰۰۰ محرف، والتعليق ≤۱۰۰۰). الأزرار مصفوفة من الصفوف (كل صف من ۱ إلى ۴ أزرار مع `url` أو `callback`)، ويجب أن يكون عنوان الوسائط https. |
| `Idempotency-Key` | header | `string` | لا | مفتاح فريد (بحد أقصى ۱۰۰ محرف). إعادة الإرسال بالمفتاح نفسه لا تنشئ مهمة مكررة، بل تعيد النتيجة السابقة. |

**معاملات المسار**

```json
{
  "id": "5"
}
```

**الترويسات**

```json
{
  "Idempotency-Key": "order-18-shipped"
}
```

**مثال الطلب**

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

**مثال الاستجابة**

```json
{
  "queued": 1,
  "recipient": {
    "ref": "ig-campaign",
    "chatId": "123456"
  }
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 400 | `validation_error` | المدخلات غير صالحة (التفاصيل في الاستجابة). |
| 404 | `not_found` | لم يُعثر على البوت أو المشترك أو أنه لا يخصك. |
| 409 | `conflict` | انتهى اشتراك البوت. |

</div>
</details>


<a id="bot-otp"></a>
<details>
<summary><code>POST</code> <b>إرسال رمز تحقق من البوت</b> — <code>/botbuilder/bots/{id}/otp</code></summary>

<div dir="rtl">

`POST /botbuilder/bots/{id}/otp`

صلاحية المفتاح: `bot.send` · البيئة التجريبية: لا

ينشئ رمزًا رقميًا ويرسله إلى المشترك ويعيد الرمز نفسه.

لتأكيد تسجيل الدخول عبر البوت بدلًا من الرسالة القصيرة. `length` بين ۴ و۸ و`template` نص يتضمن `{code}`. عليك أنت مقارنة الرمز بمدخل المستخدم؛ الصلاحية الافتراضية بضع دقائق (`expiresInSec`).

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف البوت. |
| `to` | body | `object` | نعم | المخاطب؛ واحد بالضبط من `chatId` أو `ref` (وسم رابط الانضمام) أو `phone` (الرقم المسجَّل في البوت) أو `all: true` (كل المشتركين). |
| `length` | body | `integer` | لا | عدد الأرقام (من ۴ إلى ۸). |
| `template` | body | `string` | لا | نص الرسالة متضمنًا `{code}`. |
| `Idempotency-Key` | header | `string` | لا | مفتاح فريد (بحد أقصى ۱۰۰ محرف). إعادة الإرسال بالمفتاح نفسه لا تنشئ مهمة مكررة، بل تعيد النتيجة السابقة. |

**معاملات المسار**

```json
{
  "id": "5"
}
```

**مثال الطلب**

```json
{
  "to": {
    "phone": "09121234567"
  },
  "length": 6
}
```

**مثال الاستجابة**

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

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 400 | `validation_error` | المدخلات غير صالحة (التفاصيل في الاستجابة). |
| 404 | `not_found` | لم يُعثر على البوت أو المشترك أو أنه لا يخصك. |

</div>
</details>
