# طلب الخدمات (إقليمية، موجَّهة، تطبيقات مراسلة، صوتية، دولية)

[← جميع الفئات](README.md) · [فارسی](../fa/services.md) · [English](../en/services.md) · **العربية** · [Türkçe](../tr/services.md) · [Русский](../ru/services.md)

<div dir="rtl">

انقر على أي عنصر لفتحه.

</div>

<a id="services-quickstart"></a>
<details>
<summary>📘 <b>دليل طلب الخدمات</b></summary>

<div dir="rtl">

مسارات `/services/{product}` تمثل تدفقًا موحدًا للإرسالات الخاصة: **regional** (إقليمية)، **targeted** (موجَّهة)، **peyamap** (بيامب)، **lbs** (معتمدة على الموقع)، **smart** (ذكية)، **messenger** (تطبيقات المراسلة)، **voice** (صوتية) و**international** (دولية).

1. اقرأ `GET /services/availability` و`GET /services/prices`.
2. احصل على السعر عبر `POST /services/{product}/quote` (دون خصم من الرصيد).
3. سجّل الطلب عبر `POST /services/{product}`.
4. تابع عبر `GET /services/{product}/{id}` أو حدّث الحالة من المزود عبر `/refresh`.

تتطلب بعض المنتجات تفعيل الميزة للحساب والتحقق من الهوية.

</div>
</details>


<a id="services-availability"></a>
<details>
<summary><code>GET</code> <b>الخدمات النشطة</b> — <code>/services/availability</code></summary>

<div dir="rtl">

`GET /services/availability`

صلاحية المفتاح: `sms.read` · البيئة التجريبية: لا

أي خدمات الطلبات متاحة.

المنتجات: `regional`، `targeted`، `peyamap`، `lbs`، `keywords`، `p2p`، `voicefile`، `voiceupload`، `smart`، `messenger`، `voice`، `international`.

**مثال الاستجابة**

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
<summary><code>GET</code> <b>تعرفة الخدمات</b> — <code>/services/prices</code></summary>

<div dir="rtl">

`GET /services/prices`

صلاحية المفتاح: `sms.read` · البيئة التجريبية: لا

سعر وحدة كل منتج لمجموعة المستخدمين لديك.

المبالغ بالريال وعلى شكل سلاسل نصية. أسعار الوجهات الدولية في `GET /services/international/rates`.

**مثال الاستجابة**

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
<summary><code>GET</code> <b>سعر الرسالة القصيرة الدولية</b> — <code>/services/international/rates</code></summary>

<div dir="rtl">

`GET /services/international/rates`

صلاحية المفتاح: `sms.read` · البيئة التجريبية: لا

الوجهات وسعر كل جزء من الرسالة.

قبل `POST /services/international` اطّلع على سعر الوجهة في هذه القائمة.

**مثال الاستجابة**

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
<summary><code>GET</code> <b>الرسائل الصوتية الجاهزة</b> — <code>/services/voicefile/files</code></summary>

<div dir="rtl">

`GET /services/voicefile/files`

صلاحية المفتاح: `sms.read` · البيئة التجريبية: لا

قائمة الرسائل الصوتية الجاهزة للتشغيل مع `fileId` والعنوان.

أرسل `fileId` في `POST /services/voicefile` ليُشغَّل بمكالمة لكل رقم.

**مثال الاستجابة**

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
<summary><code>GET</code> <b>تطبيقات الإشعارات للإرسال الذكي</b> — <code>/services/smart/apps</code></summary>

<div dir="rtl">

`GET /services/smart/apps`

صلاحية المفتاح: `sms.read` · البيئة التجريبية: لا

تطبيقات SDK الشخصية الخاصة بك التي يرسل الإرسال الذكي الإشعارات منها.

أرسل `id` في `appId` ضمن طلب `smart`.

**مثال الاستجابة**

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
<summary><code>GET</code> <b>خط إرسال الخدمة</b> — <code>/services/{product}/route</code></summary>

<div dir="rtl">

`GET /services/{product}/route`

صلاحية المفتاح: `sms.read` · البيئة التجريبية: لا

هل تختار بنفسك خط الإرسال لهذه الخدمة، ومن بين أي خطوط.

فقط لـ `regional` و`targeted` و`peyamap` و`keywords` و`p2p`. إذا كانت `pickLine` صحيحة فأرسل أحد `lines` في حقل `lineNumber` ضمن الطلب؛ وإلا فقد حددت الإدارة الخط.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `product` | path | `string` | نعم |  |

**مثال الاستجابة**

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
<summary><code>GET</code> <b>عدد المخاطبين المتاحين</b> — <code>/services/{product}/audience</code></summary>

<div dir="rtl">

`GET /services/{product}/audience`

صلاحية المفتاح: `sms.read` · البيئة التجريبية: لا

للإقليمية والموجَّهة، يعطي عدد الأشخاص المتاحين في قاعدة بيانات المزود وفق عامل التصفية.

معاملات الاستعلام: `province`، `city`، `gender` (male|female)، `operator` (mci|irancell|rightel)، `ageFrom`، `ageTo`، `postalCode` (من ۳ إلى ۵ أرقام، لـ `peyamap`). إذا لم يستطع المزود تحديده يكون `total` مساويًا null.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `product` | path | `string` | نعم |  |

**مثال الاستجابة**

```json
{
  "total": 832572
}
```

</div>
</details>


<a id="services-quote"></a>
<details>
<summary><code>POST</code> <b>تقدير سعر الطلب</b> — <code>/services/{product}/quote</code></summary>

<div dir="rtl">

`POST /services/{product}/quote`

صلاحية المفتاح: `sms.read` · البيئة التجريبية: لا

يعطي سعر الطلب دون تسجيله ودون خصم الرصيد.

المتن مثل تسجيل طلب المنتج نفسه. المنتج: `regional`، `targeted`، `peyamap`، `lbs`، `keywords`، `p2p`، `voicefile`، `voiceupload`، `smart`، `messenger`، `voice` أو `international`. إذا لم تكن الخدمة مفعَّلة للمستخدم تحصل على خطأ صلاحية.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `product` | path | `string` | نعم | اسم المنتج. |
| `text` | body | `string` | نعم | نص الرسالة (حتى ۹۰۰ محرف؛ الصوتية حتى ۳۰۰). |

**معاملات المسار**

```json
{
  "product": "regional"
}
```

**مثال الطلب**

```json
{
  "province": "تهران",
  "count": 1000,
  "text": "تخفیف ویژه"
}
```

**مثال الاستجابة**

```json
{
  "quantity": 1000,
  "unitPrice": "260",
  "total": "260000"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 400 | `validation_error` | معاملات المنتج غير صالحة. |

</div>
</details>


<a id="services-create"></a>
<details>
<summary><code>POST</code> <b>تسجيل طلب خدمة</b> — <code>/services/{product}</code></summary>

<div dir="rtl">

`POST /services/{product}`

صلاحية المفتاح: `sms.send` · البيئة التجريبية: لا

يسجّل الطلب ويخصم التكلفة من المحفظة.

تعتمد حقول المتن على المنتج: `regional` (`province`، `city?`، `count`، `text`، `scheduledAt?`، `lineNumber?` فقط عندما يمنح المدير المستخدم اختيار الخط)، `targeted` (عوامل تصفية المخاطبين مثل `gender`، `ageFrom`، `ageTo`، `province`، `operator`، `job` + `count`، `text`)، `peyamap` (`operator`، `areas[]`، `text`)، `voiceupload` (`mediaId` ملف صوتي مرفوع عبر `POST /media?purpose=voice_message`، `recipients[]`، `note?`؛ يرسله المشغّل يدويًا ويبقى الطلب `processing` حتى الانتهاء)، `voicefile` (`fileId` من `GET /services/voicefile/files`، `recipients[]`؛ تكلفة لكل مكالمة، ميزة `voice`)، `keywords` (`text` مع %نام‌متغیر%، `rows[]` تتضمن `mobile` و`vars`، `lineNumber?`)، `p2p` (`peers[]` لكل منها `text` و`recipients[]`؛ ينشئ كل peer طلبًا منفصلًا والاستجابة `{orders}`)، `lbs` (`text`، `count`، `latitude`، `longitude`، `radius` من ۲۰۰ إلى ۵۰۰۰۰ متر، `startsAt`، `endsAt` بصيغة ISO، `address?`، `moment?` بقيم `enter|present|exit`، `gender?` بقيم `all|male|female`، `device?` بقيم `all|android|ios`، `ageFrom?`، `ageTo?`)، `smart` (`recipients[]`، `text` للرسالة القصيرة، `appId`، `pushTitle?`، `pushBody?`، `waitMinutes` من ۵ إلى ۱۴۴۰، `seenBy` بقيم `delivered|clicked`؛ إشعار التطبيق أولًا ثم الرسالة القصيرة بعد المهلة لمن لم يشاهد فقط، دون خصم مسبق) و`voice` / `international` (`recipients[]` حتى ۱۰٬۰۰۰ رقم + `text`) و`messenger` (`channel`، `recipients[]`، `text`). عدد الإقليمية/الموجَّهة من ۱۰۰ إلى ۱٬۰۰۰٬۰۰۰. الحد ۳۰ طلبًا في الدقيقة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `product` | path | `string` | نعم | اسم المنتج. |
| `text` | body | `string` | نعم | نص الرسالة. |
| `count` | body | `integer` | لا | عدد المخاطبين (إقليمية/موجَّهة). |
| `recipients` | body | `string[]` | لا | الأرقام (smart، voice، messenger، international). |
| `scheduledAt` | body | `string` | لا | وقت الإرسال بصيغة ISO 8601 (UTC). |

**معاملات المسار**

```json
{
  "product": "smart"
}
```

**مثال الطلب**

```json
{
  "recipients": [
    "09121234567"
  ],
  "text": "سلام"
}
```

**مثال الاستجابة**

```json
{
  "id": "61",
  "status": "pending"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 402 | `insufficient_balance` | الرصيد غير كافٍ. |
| 403 | `kyc_required` | يلزم التحقق من الهوية. |

</div>
</details>


<a id="services-list"></a>
<details>
<summary><code>GET</code> <b>طلبات خدمة</b> — <code>/services/{product}</code></summary>

<div dir="rtl">

`GET /services/{product}`

صلاحية المفتاح: `sms.read` · البيئة التجريبية: لا

طلباتك لمنتج واحد.

المنتج غير المعروف يعيد ۴۰۴.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `product` | path | `string` | نعم | اسم المنتج. |

**معاملات المسار**

```json
{
  "product": "smart"
}
```

**مثال الاستجابة**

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

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 404 | `not_found` | منتج غير معروف. |

</div>
</details>


<a id="services-get"></a>
<details>
<summary><code>GET</code> <b>تفاصيل الطلب</b> — <code>/services/{product}/{id}</code></summary>

<div dir="rtl">

`GET /services/{product}/{id}`

صلاحية المفتاح: `sms.read` · البيئة التجريبية: لا

حالة طلب واحد.

لتحديث الحالة من المزود استدعِ `POST /services/{product}/{id}/refresh` وللإلغاء `POST /services/{product}/{id}/cancel` (نطاق الصلاحية `sms.send`).

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `product` | path | `string` | نعم | اسم المنتج. |
| `id` | path | `string` | نعم | معرّف الطلب. |

**معاملات المسار**

```json
{
  "product": "smart",
  "id": "61"
}
```

**مثال الاستجابة**

```json
{
  "id": "61",
  "status": "delivered"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 404 | `not_found` | لم يُعثر على الطلب. |

</div>
</details>


<a id="services-refresh"></a>
<details>
<summary><code>POST</code> <b>تحديث حالة الطلب</b> — <code>/services/{product}/{id}/refresh</code></summary>

<div dir="rtl">

`POST /services/{product}/{id}/refresh`

صلاحية المفتاح: `sms.read` · البيئة التجريبية: لا

يستعلم من المورّد عن حالة طلب من جديد.

لمن ينتظر نتيجة طلب. المنتجات هي قيم `GET /services/availability` نفسها.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `product` | path | `string` | نعم | نوع المنتج. |
| `id` | path | `string` | نعم | معرّف الطلب. |

**معاملات المسار**

```json
{
  "product": "targeted",
  "id": "15"
}
```

**مثال الاستجابة**

```json
{
  "id": "15",
  "status": "processing"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على الطلب أو أنه لا يخصك. |

</div>
</details>


<a id="services-cancel"></a>
<details>
<summary><code>POST</code> <b>إلغاء الطلب</b> — <code>/services/{product}/{id}/cancel</code></summary>

<div dir="rtl">

`POST /services/{product}/{id}/cancel`

صلاحية المفتاح: `sms.send` · البيئة التجريبية: لا

يلغي طلبًا لم يُنفَّذ بعد ويعيد التكلفة.

لا يمكن إلغاء إلا الطلبات المنتظرة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `product` | path | `string` | نعم | نوع المنتج. |
| `id` | path | `string` | نعم | معرّف الطلب. |

**معاملات المسار**

```json
{
  "product": "targeted",
  "id": "15"
}
```

**مثال الاستجابة**

```json
{
  "id": "15",
  "status": "cancelled",
  "refunded": "250000"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على الطلب أو أنه لا يخصك. |
| 409 | `conflict` | لم يعد بالإمكان إلغاء الطلب. |

</div>
</details>
