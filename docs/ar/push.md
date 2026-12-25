# SDK الإشعارات الفورية: التطبيق والويب والنماذج والأتمتة

[← جميع الفئات](README.md) · [فارسی](../fa/push.md) · [English](../en/push.md) · **العربية** · [Türkçe](../tr/push.md) · [Русский](../ru/push.md)

<div dir="rtl">

انقر على أي عنصر لفتحه.

</div>

<a id="push-quickstart"></a>
<details>
<summary>📘 <b>البدء السريع مع SDK الإشعارات الفورية</b></summary>

<div dir="rtl">

يتيح SDK الإشعارات الفورية لتطبيقك على Android وiOS والويب إرسال الإشعارات دون خادم خاص.

## ۱. إنشاء التطبيق
قدّم ملف حساب الخدمة في Firebase:
```bash
curl -X POST https://api.irnoti.com/v1/sdk-apps -H "Authorization: Bearer $API_KEY" -H "Content-Type: application/json" \
  -d '{"name":"تطبيق المتجر","serviceAccount":{...},"platforms":["android","ios","web"]}'
```
ضع `publicKey` الوارد في الاستجابة داخل الـ SDK. ولنظام iOS المباشر فعّل `PUT …/apns`، وللويب `POST …/webpush`.

## ۲. الإرسال
```bash
curl -X POST https://api.irnoti.com/v1/sdk-apps/8/send -H "Authorization: Bearer $API_KEY" -H "Content-Type: application/json" \
  -d '{"message":{"title":"تخفيض خاص","body":"حتى الغد"},"target":{"segment":{"platform":"android","activeWithinDays":30}}}'
```
الجمهور المستهدف: الجميع، أو موضوع، أو معرّف مستخدم، أو رقم جوال، أو مجموعة من دليل الهاتف، أو شريحة (المنصة، اللغة، الإصدار، الوسم، البلد/المدينة، المسافة من نقطة، السلوك). حدّد الجدولة، والتوقيت المحلي لكل جهاز، وساعات الهدوء، واختبار A/B، والرسالة القصيرة البديلة في الطلب نفسه.

## ۳. الأتمتة والنماذج والموجز
- **الأتمتة:** ترسل إشعارًا عند حدث في التطبيق (مثل سلة متروكة) وتُلغى عند حدث آخر (الشراء).
- **النماذج:** تسجيل أو استبيان داخل التطبيق؛ وتُضاف التسجيلات إلى مجموعة في دليل الهاتف.
- **الموجز:** يُرسَل إشعار تلقائيًا عند نشر كل مادة جديدة في RSS/Atom.

## ۴. التحليلات
تشمل `analytics` و`insights` وإحصاءات كل رسالة: التسليم والفتح والنقر؛ مع إمكانية التصدير بصيغة CSV.

</div>
</details>


<a id="push-apps"></a>
<details>
<summary><code>GET</code> <b>قائمة تطبيقات الإشعارات الفورية</b> — <code>/sdk-apps</code></summary>

<div dir="rtl">

`GET /sdk-apps`

صلاحية المفتاح: `broker.read` · البيئة التجريبية: لا

تطبيقات SDK الإشعارات الفورية للحساب أو المشروع.

التطبيق بيانات اعتماد للوسيط؛ ويعود لكل تطبيق مفتاح عام (`publicKey`) لوضعه في SDK.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `projectId` | query | `string` | لا | تطبيقات مشروع واحد فقط. |

**مثال الاستجابة**

```json
[
  {
    "id": "8",
    "name": "اپ فروشگاه",
    "publicKey": "pk_live_…",
    "platforms": [
      "android",
      "ios",
      "web"
    ],
    "devices": 1840,
    "createdAt": "2026-09-01T08:00:00.000Z"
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


<a id="push-app-get"></a>
<details>
<summary><code>GET</code> <b>تفاصيل تطبيق الإشعارات</b> — <code>/sdk-apps/{id}</code></summary>

<div dir="rtl">

`GET /sdk-apps/{id}`

صلاحية المفتاح: `broker.read` · البيئة التجريبية: لا

مواصفات تطبيق.

تشمل المنصات وحالة بيانات اعتماد FCM وAPNs وإشعارات الويب.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف التطبيق. |

**معاملات المسار**

```json
{
  "id": "8"
}
```

**مثال الاستجابة**

```json
{
  "id": "8",
  "name": "اپ فروشگاه",
  "publicKey": "pk_live_…",
  "platforms": [
    "android",
    "ios",
    "web"
  ]
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على التطبيق أو أنه لا يخصك. |

</div>
</details>


<a id="push-app-create"></a>
<details>
<summary><code>POST</code> <b>إنشاء تطبيق إشعارات</b> — <code>/sdk-apps</code></summary>

<div dir="rtl">

`POST /sdk-apps`

صلاحية المفتاح: `broker.write` · البيئة التجريبية: لا

ينشئ التطبيق ويعيد مفتاح SDK العام.

قدّم ملف حساب خدمة Firebase (`serviceAccount`) ككائن JSON أو نص؛ يُخزَّن مشفَّرًا ولا يُعاد أبدًا. لمالك الحساب فقط. الحد ۲۰ تطبيقًا في الساعة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `name` | body | `string` | نعم | اسم التطبيق (من ۱ إلى ۸۰ محرفًا). |
| `serviceAccount` | body | `object \| string` | نعم | ملف حساب خدمة Firebase. |
| `projectId` | body | `string` | لا | المشروع المؤسسي. |
| `description` | body | `string` | لا | الوصف (≤۲۵۵). |
| `logo` | body | `string` | لا | عنوان الشعار (http/https). |
| `platforms` | body | `string[]` | لا | مجموعة فرعية من `android`، `ios`، `web`. |

**مثال الطلب**

```json
{
  "name": "اپ فروشگاه",
  "serviceAccount": {
    "type": "service_account",
    "project_id": "my-app"
  },
  "platforms": [
    "android",
    "ios"
  ]
}
```

**مثال الاستجابة**

```json
{
  "id": "8",
  "name": "اپ فروشگاه",
  "publicKey": "pk_live_…"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 400 | `validation_error` | المدخلات غير صالحة (التفاصيل في الاستجابة). |
| 429 | `rate_limited` | عدد الطلبات تجاوز الحد المسموح؛ أعد المحاولة بعد المدة `Retry-After`. |

</div>
</details>


<a id="push-app-update"></a>
<details>
<summary><code>PATCH</code> <b>تعديل تطبيق الإشعارات</b> — <code>/sdk-apps/{id}</code></summary>

<div dir="rtl">

`PATCH /sdk-apps/{id}`

صلاحية المفتاح: `broker.write` · البيئة التجريبية: لا

يغيّر الاسم أو الوصف أو الشعار أو المنصات.

للمالك فقط؛ حقل واحد على الأقل.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف التطبيق. |
| `name` | body | `string` | لا | الاسم. |
| `description` | body | `string` | لا | الوصف أو `null`. |
| `logo` | body | `string` | لا | الشعار أو `null`. |
| `platforms` | body | `string[]` | لا | المنصات. |

**معاملات المسار**

```json
{
  "id": "8"
}
```

**مثال الطلب**

```json
{
  "name": "اپ فروشگاه نسخه ۲"
}
```

**مثال الاستجابة**

```json
{
  "id": "8",
  "name": "اپ فروشگاه نسخه ۲"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على التطبيق أو أنه لا يخصك. |

</div>
</details>


<a id="push-app-credential"></a>
<details>
<summary><code>PUT</code> <b>استبدال بيانات اعتماد Firebase</b> — <code>/sdk-apps/{id}/credential</code></summary>

<div dir="rtl">

`PUT /sdk-apps/{id}/credential`

صلاحية المفتاح: `broker.write` · البيئة التجريبية: لا

يغيّر حساب خدمة Firebase.

للمالك فقط؛ الحد ۱۰ مرات في الساعة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف التطبيق. |
| `serviceAccount` | body | `object \| string` | نعم | ملف حساب الخدمة. |

**معاملات المسار**

```json
{
  "id": "8"
}
```

**مثال الطلب**

```json
{
  "serviceAccount": {
    "type": "service_account",
    "project_id": "my-app"
  }
}
```

**مثال الاستجابة**

```json
{
  "id": "8",
  "credential": "updated"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 400 | `validation_error` | المدخلات غير صالحة (التفاصيل في الاستجابة). |
| 404 | `not_found` | لم يُعثر على التطبيق أو أنه لا يخصك. |
| 429 | `rate_limited` | عدد الطلبات تجاوز الحد المسموح؛ أعد المحاولة بعد المدة `Retry-After`. |

</div>
</details>


<a id="push-app-rotate"></a>
<details>
<summary><code>POST</code> <b>تدوير المفتاح العام</b> — <code>/sdk-apps/{id}/rotate-key</code></summary>

<div dir="rtl">

`POST /sdk-apps/{id}/rotate-key`

صلاحية المفتاح: `broker.write` · البيئة التجريبية: لا

ينشئ مفتاحًا عامًا جديدًا.

يتوقف المفتاح السابق عن العمل فورًا؛ ويجب نشر SDK التطبيق بالمفتاح الجديد. للمالك فقط؛ الحد ۱۰ مرات في الساعة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف التطبيق. |

**معاملات المسار**

```json
{
  "id": "8"
}
```

**مثال الاستجابة**

```json
{
  "id": "8",
  "publicKey": "pk_live_new…"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على التطبيق أو أنه لا يخصك. |
| 429 | `rate_limited` | عدد الطلبات تجاوز الحد المسموح؛ أعد المحاولة بعد المدة `Retry-After`. |

</div>
</details>


<a id="push-app-move"></a>
<details>
<summary><code>POST</code> <b>نقل التطبيق إلى مشروع</b> — <code>/sdk-apps/{id}/move</code></summary>

<div dir="rtl">

`POST /sdk-apps/{id}/move`

صلاحية المفتاح: `broker.write` · البيئة التجريبية: لا

ينقل التطبيق إلى مشروع مؤسسي.

للمالك فقط.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف التطبيق. |
| `projectId` | body | `string` | نعم | المشروع الوجهة. |

**معاملات المسار**

```json
{
  "id": "8"
}
```

**مثال الطلب**

```json
{
  "projectId": "4"
}
```

**مثال الاستجابة**

```json
{
  "id": "8",
  "projectId": "4"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على التطبيق أو المشروع أو أنه لا يخصك. |

</div>
</details>


<a id="push-app-delete"></a>
<details>
<summary><code>DELETE</code> <b>حذف تطبيق الإشعارات</b> — <code>/sdk-apps/{id}</code></summary>

<div dir="rtl">

`DELETE /sdk-apps/{id}`

صلاحية المفتاح: `broker.write` · البيئة التجريبية: لا

يحذف التطبيق وأجهزته.

استجابة بلا متن (۲۰۴)؛ لا يمكن التراجع. للمالك فقط.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف التطبيق. |

**معاملات المسار**

```json
{
  "id": "8"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على التطبيق أو أنه لا يخصك. |

</div>
</details>


<a id="push-devices"></a>
<details>
<summary><code>GET</code> <b>أجهزة التطبيق</b> — <code>/sdk-apps/{id}/devices</code></summary>

<div dir="rtl">

`GET /sdk-apps/{id}/devices`

صلاحية المفتاح: `broker.read` · البيئة التجريبية: لا

الأجهزة المسجَّلة مع التصفية والتقسيم إلى صفحات.

`status`: `active` أو `inactive` أو `unregistered`. `linked=true` للأجهزة المرتبطة بجهة اتصال في الدليل فقط. يبحث `q` في المعرّف الخارجي وجوال/اسم جهة الاتصال.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف التطبيق. |
| `page` | query | `integer` | لا | الصفحة (الافتراضي ۱). |
| `pageSize` | query | `integer` | لا | الحجم (من ۱ إلى ۱۰۰، الافتراضي ۲۵). |
| `externalId` | query | `string` | لا | معرّف المستخدم في نظامك. |
| `status` | query | `string` | لا | حالة الجهاز. |
| `linked` | query | `string` | لا | `true` أو `false`. |
| `q` | query | `string` | لا | البحث. |

**معاملات المسار**

```json
{
  "id": "8"
}
```

**معاملات الاستعلام**

```json
{
  "status": "active",
  "pageSize": "2"
}
```

**مثال الاستجابة**

```json
{
  "items": [
    {
      "id": "dev_301",
      "platform": "android",
      "externalId": "user-77",
      "status": "active",
      "lastSeenAt": "2026-10-30T09:00:00.000Z"
    }
  ],
  "total": 1840
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على التطبيق أو أنه لا يخصك. |

</div>
</details>


<a id="push-device"></a>
<details>
<summary><code>GET</code> <b>تفاصيل الجهاز</b> — <code>/sdk-apps/{id}/devices/{deviceId}</code></summary>

<div dir="rtl">

`GET /sdk-apps/{id}/devices/{deviceId}`

صلاحية المفتاح: `broker.read` · البيئة التجريبية: لا

المواصفات والوسوم وجهة الاتصال المرتبطة وآخر أحداث جهاز.

يرد الموقع التقريبي (نحو ۱ كيلومتر) والأحداث التي أبلغ عنها التطبيق إن وُجدت.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف التطبيق. |
| `deviceId` | path | `string` | نعم | معرّف الجهاز (`dev_…` أو عدد). |

**معاملات المسار**

```json
{
  "id": "8",
  "deviceId": "dev_301"
}
```

**مثال الاستجابة**

```json
{
  "id": "dev_301",
  "platform": "android",
  "externalId": "user-77",
  "tags": {
    "plan": "pro"
  },
  "contact": null
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على الجهاز أو أنه لا يخصك. |

</div>
</details>


<a id="push-device-delete"></a>
<details>
<summary><code>DELETE</code> <b>حذف الجهاز</b> — <code>/sdk-apps/{id}/devices/{deviceId}</code></summary>

<div dir="rtl">

`DELETE /sdk-apps/{id}/devices/{deviceId}`

صلاحية المفتاح: `broker.write` · البيئة التجريبية: لا

يحذف الجهاز من التطبيق.

استجابة بلا متن (۲۰۴). للمالك فقط.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف التطبيق. |
| `deviceId` | path | `string` | نعم | معرّف الجهاز (`dev_…` أو عدد). |

**معاملات المسار**

```json
{
  "id": "8",
  "deviceId": "dev_301"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على الجهاز أو أنه لا يخصك. |

</div>
</details>


<a id="push-contact-lookup"></a>
<details>
<summary><code>GET</code> <b>البحث عن جهة اتصال للربط</b> — <code>/sdk-apps/{id}/contacts</code></summary>

<div dir="rtl">

`GET /sdk-apps/{id}/contacts`

صلاحية المفتاح: `broker.write` · البيئة التجريبية: لا

يعثر على جهات اتصال دليل المالك بحسب الجوال/البريد/الاسم.

لربط الجهاز بجهة اتصال موجودة. الحد ۱۲۰ في الدقيقة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف التطبيق. |
| `q` | query | `string` | لا | عبارة البحث (≤۱۰۰). |

**معاملات المسار**

```json
{
  "id": "8"
}
```

**معاملات الاستعلام**

```json
{
  "q": "0912"
}
```

**مثال الاستجابة**

```json
[
  {
    "id": "801",
    "mobile": "09121234567",
    "name": "علی"
  }
]
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على التطبيق أو أنه لا يخصك. |
| 429 | `rate_limited` | عدد الطلبات تجاوز الحد المسموح؛ أعد المحاولة بعد المدة `Retry-After`. |

</div>
</details>


<a id="push-device-link"></a>
<details>
<summary><code>PUT</code> <b>ربط الجهاز بجهة اتصال</b> — <code>/sdk-apps/{id}/devices/{deviceId}/contact</code></summary>

<div dir="rtl">

`PUT /sdk-apps/{id}/devices/{deviceId}/contact`

صلاحية المفتاح: `broker.write` · البيئة التجريبية: لا

يربط الجهاز بجهة اتصال موجودة أو جديدة.

بذلك يصبح الشخص نفسه قابلًا للوصول بالرسائل القصيرة والبوت أيضًا. قدّم `contactId` أو `contact` (الجوال، الاسم، اسم العائلة، الشركة، البريد، المدينة، الملاحظة، تاريخ الميلاد الهجري الشمسي).

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف التطبيق. |
| `deviceId` | path | `string` | نعم | معرّف الجهاز (`dev_…` أو عدد). |
| `contactId` | body | `string` | لا | معرّف جهة اتصال موجودة. |
| `contact` | body | `object` | لا | مواصفات جهة الاتصال الجديدة/المحدَّثة. |

**معاملات المسار**

```json
{
  "id": "8",
  "deviceId": "dev_301"
}
```

**مثال الطلب**

```json
{
  "contact": {
    "mobile": "09121234567",
    "name": "علی"
  }
}
```

**مثال الاستجابة**

```json
{
  "deviceId": "dev_301",
  "contactId": "801"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 400 | `validation_error` | المدخلات غير صالحة (التفاصيل في الاستجابة). |
| 404 | `not_found` | لم يُعثر على الجهاز أو أنه لا يخصك. |
| 429 | `rate_limited` | عدد الطلبات تجاوز الحد المسموح؛ أعد المحاولة بعد المدة `Retry-After`. |

</div>
</details>


<a id="push-device-unlink"></a>
<details>
<summary><code>DELETE</code> <b>فصل الجهاز عن جهة الاتصال</b> — <code>/sdk-apps/{id}/devices/{deviceId}/contact</code></summary>

<div dir="rtl">

`DELETE /sdk-apps/{id}/devices/{deviceId}/contact`

صلاحية المفتاح: `broker.write` · البيئة التجريبية: لا

يزيل ارتباط الجهاز بجهة الاتصال.

استجابة بلا متن (۲۰۴). لا تُحذف جهة الاتصال.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف التطبيق. |
| `deviceId` | path | `string` | نعم | معرّف الجهاز (`dev_…` أو عدد). |

**معاملات المسار**

```json
{
  "id": "8",
  "deviceId": "dev_301"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على الجهاز أو أنه لا يخصك. |

</div>
</details>


<a id="push-send"></a>
<details>
<summary><code>POST</code> <b>إرسال إشعار فوري</b> — <code>/sdk-apps/{id}/send</code></summary>

<div dir="rtl">

`POST /sdk-apps/{id}/send`

صلاحية المفتاح: `broker.write` · البيئة التجريبية: لا

يرسل الإشعار إلى كل الأجهزة أو موضوع أو معرّفات أو أرقام جوال أو مجموعة من الدليل أو شريحة.

حدّد المخاطب بواحد بالضبط من أوضاع `target`:
- `all: true` كل الأجهزة
- `topic`
- `externalIds` أو `deviceIds` (حتى ۱۰۰۰)
- `phones` (أرقام الجوال التي عرّف بها المستخدم في التطبيق)
- `groupId` مجموعة من الدليل
- `segment` تركيب من الشروط: `platform`، `locale`، `appVersion`، `tags`، `activeWithinDays`، `identified`، `country`، `city`، `near {lat, lon, radiusKm}`، `performed` (حدث مُبلَّغ عنه)

**الإمكانيات:** الجدولة (`sendAt`، بحد أقصى ۳۰ يومًا)، والتوقيت المحلي لكل جهاز (`sendLocal.time`)، وساعات الهدوء (`quietHours`)، واختبار A/B (`variants` بحصص مئوية)، ورسالة قصيرة بديلة للأجهزة التي فشلت (`smsFallback.text`).

**الرسالة:** `title`، `body`، `image`، `url`/`deepLink`، `data` وغيرها وفق بنية رسالة SDK. الحد ۶۰ طلبًا في الدقيقة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف التطبيق. |
| `message` | body | `object` | نعم | محتوى الإشعار (العنوان، النص، الصورة، الرابط، البيانات). |
| `target` | body | `object` | نعم | المخاطب (أعلاه). |
| `sendAt` | body | `string (ISO 8601)` | لا | الإرسال لاحقًا (بحد أقصى ۳۰ يومًا). |
| `sendLocal` | body | `object` | لا | `{ time: "HH:MM" }` الإرسال بالتوقيت المحلي لكل جهاز؛ لا يأتي مع `sendAt`. |
| `quietHours` | body | `object` | لا | `{ from, to }` (HH:MM) فترة الهدوء؛ قد تتجاوز منتصف الليل. |
| `variants` | body | `object[]` | لا | حتى ۳ نسخ: `{ message, percent }`؛ مجموع النسب ≤۹۹. |
| `smsFallback` | body | `object` | لا | `{ text }` رسالة قصيرة بديلة (للتطبيق الشخصي فقط). |

**معاملات المسار**

```json
{
  "id": "8"
}
```

**مثال الطلب**

```json
{
  "message": {
    "title": "تخفیف ویژه",
    "body": "تا فردا ۳۰٪ تخفیف",
    "url": "https://shop.example.com/offer"
  },
  "target": {
    "segment": {
      "platform": "android",
      "activeWithinDays": 30
    }
  }
}
```

**مثال الاستجابة**

```json
{
  "messageId": "msg_901",
  "messageIds": [
    "msg_901"
  ],
  "status": "queued",
  "targeted": 1320
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 400 | `validation_error` | المدخلات غير صالحة (التفاصيل في الاستجابة). |
| 404 | `not_found` | لم يُعثر على التطبيق أو أنه لا يخصك. |
| 429 | `rate_limited` | عدد الطلبات تجاوز الحد المسموح؛ أعد المحاولة بعد المدة `Retry-After`. |

</div>
</details>


<a id="push-message-cancel"></a>
<details>
<summary><code>POST</code> <b>إلغاء إشعار مجدول</b> — <code>/sdk-apps/{id}/messages/{messageId}/cancel</code></summary>

<div dir="rtl">

`POST /sdk-apps/{id}/messages/{messageId}/cancel`

صلاحية المفتاح: `broker.write` · البيئة التجريبية: لا

يلغي إشعارًا لم يُرسل بعد.

لا يمكن إلغاء الإشعارات قيد الإرسال أو المنتهية.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف التطبيق. |
| `messageId` | path | `string` | نعم | معرّف الرسالة. |

**معاملات المسار**

```json
{
  "id": "8",
  "messageId": "msg_901"
}
```

**مثال الاستجابة**

```json
{
  "messageId": "msg_901",
  "status": "cancelled"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على الرسالة أو أنها لا تخصك. |
| 409 | `conflict` | لم يعد بالإمكان إلغاء الرسالة. |

</div>
</details>


<a id="push-messages"></a>
<details>
<summary><code>GET</code> <b>الإشعارات المرسلة</b> — <code>/sdk-apps/{id}/messages</code></summary>

<div dir="rtl">

`GET /sdk-apps/{id}/messages`

صلاحية المفتاح: `broker.read` · البيئة التجريبية: لا

سجل الإشعارات مع الحالة والعدادات.

التقسيم إلى صفحات بـ `page`/`pageSize`.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف التطبيق. |
| `page` | query | `integer` | لا | الصفحة. |
| `pageSize` | query | `integer` | لا | الحجم (من ۱ إلى ۱۰۰). |

**معاملات المسار**

```json
{
  "id": "8"
}
```

**مثال الاستجابة**

```json
{
  "items": [
    {
      "id": "msg_901",
      "status": "sent",
      "targeted": 1320,
      "delivered": 1280,
      "opened": 210,
      "createdAt": "2026-10-30T10:00:00.000Z"
    }
  ],
  "total": 1
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على التطبيق أو أنه لا يخصك. |

</div>
</details>


<a id="push-message-stats"></a>
<details>
<summary><code>GET</code> <b>إحصاءات إشعار</b> — <code>/sdk-apps/{id}/messages/{messageId}/stats</code></summary>

<div dir="rtl">

`GET /sdk-apps/{id}/messages/{messageId}/stats`

صلاحية المفتاح: `broker.read` · البيئة التجريبية: لا

التسليم والفتح والنقر وتفصيل كل نسخة A/B.

أعداد مجمَّعة؛ ولاختبار A/B لكل نسخة على حدة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف التطبيق. |
| `messageId` | path | `string` | نعم | معرّف الرسالة. |

**معاملات المسار**

```json
{
  "id": "8",
  "messageId": "msg_901"
}
```

**مثال الاستجابة**

```json
{
  "sent": 1320,
  "delivered": 1280,
  "opened": 210,
  "clicked": 95,
  "variants": []
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على الرسالة أو أنها لا تخصك. |

</div>
</details>


<a id="push-messages-csv"></a>
<details>
<summary><code>GET</code> <b>تصدير الإشعارات بصيغة CSV</b> — <code>/sdk-apps/{id}/messages/export.csv</code></summary>

<div dir="rtl">

`GET /sdk-apps/{id}/messages/export.csv`

صلاحية المفتاح: `broker.read` · البيئة التجريبية: لا

يعطي كل إشعارات التطبيق على شكل ملف CSV.

الاستجابة `text/csv` ومرفق باسم `push-messages.csv`. الحد ۱۰ طلبات في الدقيقة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف التطبيق. |

**معاملات المسار**

```json
{
  "id": "8"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على التطبيق أو أنه لا يخصك. |
| 429 | `rate_limited` | عدد الطلبات تجاوز الحد المسموح؛ أعد المحاولة بعد المدة `Retry-After`. |

</div>
</details>


<a id="push-analytics"></a>
<details>
<summary><code>GET</code> <b>تحليلات التطبيق</b> — <code>/sdk-apps/{id}/analytics</code></summary>

<div dir="rtl">

`GET /sdk-apps/{id}/analytics`

صلاحية المفتاح: `broker.read` · البيئة التجريبية: لا

عدد الأجهزة النشطة والإرسال والتسليم والفتح خلال الأيام الأخيرة.

`days` من ۱ إلى ۳۶۶ (الافتراضي ۳۰).

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف التطبيق. |
| `days` | query | `integer` | لا | عدد الأيام. |

**معاملات المسار**

```json
{
  "id": "8"
}
```

**معاملات الاستعلام**

```json
{
  "days": "30"
}
```

**مثال الاستجابة**

```json
{
  "devices": 1840,
  "activeDevices": 1250,
  "sent": 15000,
  "delivered": 14600,
  "opened": 2100
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على التطبيق أو أنه لا يخصك. |

</div>
</details>


<a id="push-insights"></a>
<details>
<summary><code>GET</code> <b>رؤى سلوك المستخدمين</b> — <code>/sdk-apps/{id}/insights</code></summary>

<div dir="rtl">

`GET /sdk-apps/{id}/insights`

صلاحية المفتاح: `broker.read` · البيئة التجريبية: لا

توزيع المنصات والبلدان والإصدارات والأحداث المتكررة في التطبيق.

`days` من ۱ إلى ۳۶۶.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف التطبيق. |
| `days` | query | `integer` | لا | عدد الأيام. |

**معاملات المسار**

```json
{
  "id": "8"
}
```

**معاملات الاستعلام**

```json
{
  "days": "30"
}
```

**مثال الاستجابة**

```json
{
  "platforms": [
    {
      "key": "android",
      "count": 1100
    }
  ],
  "countries": [
    {
      "key": "IR",
      "count": 1700
    }
  ],
  "topEvents": []
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على التطبيق أو أنه لا يخصك. |

</div>
</details>


<a id="push-transports"></a>
<details>
<summary><code>GET</code> <b>حالة قنوات الإرسال</b> — <code>/sdk-apps/{id}/transports</code></summary>

<div dir="rtl">

`GET /sdk-apps/{id}/transports`

صلاحية المفتاح: `broker.read` · البيئة التجريبية: لا

أي القنوات (FCM، APNs المباشر، إشعارات الويب) مضبوطة.

لا تُعاد الأسرار أبدًا؛ الجزء العام فقط (معرّف المفتاح، مفتاح VAPID العام).

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف التطبيق. |

**معاملات المسار**

```json
{
  "id": "8"
}
```

**مثال الاستجابة**

```json
{
  "fcm": {
    "configured": true
  },
  "apns": {
    "configured": false
  },
  "webpush": {
    "configured": true,
    "publicKey": "BN…"
  }
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على التطبيق أو أنه لا يخصك. |

</div>
</details>


<a id="push-apns-set"></a>
<details>
<summary><code>PUT</code> <b>ضبط APNs المباشر</b> — <code>/sdk-apps/{id}/apns</code></summary>

<div dir="rtl">

`PUT /sdk-apps/{id}/apns`

صلاحية المفتاح: `broker.write` · البيئة التجريبية: لا

يسجّل مفتاح APNs من Apple للإرسال المباشر إلى iOS.

يُخزَّن ملف `.p8` مشفَّرًا. للمالك فقط؛ الحد ۱۰ مرات في الساعة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف التطبيق. |
| `keyId` | body | `string` | نعم | معرّف المفتاح (۱۰ محارف كبيرة/أرقام). |
| `teamId` | body | `string` | نعم | معرّف الفريق (۱۰ محارف). |
| `bundleId` | body | `string` | نعم | معرّف الحزمة. |
| `key` | body | `string` | نعم | محتوى ملف `.p8`. |
| `sandbox` | body | `boolean` | لا | بيئة Apple التجريبية. |

**معاملات المسار**

```json
{
  "id": "8"
}
```

**مثال الطلب**

```json
{
  "keyId": "ABCDE12345",
  "teamId": "TEAM123456",
  "bundleId": "com.example.shop",
  "key": "-----BEGIN PRIVATE KEY-----…"
}
```

**مثال الاستجابة**

```json
{
  "configured": true,
  "keyId": "ABCDE12345"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 400 | `validation_error` | المدخلات غير صالحة (التفاصيل في الاستجابة). |
| 429 | `rate_limited` | عدد الطلبات تجاوز الحد المسموح؛ أعد المحاولة بعد المدة `Retry-After`. |

</div>
</details>


<a id="push-apns-delete"></a>
<details>
<summary><code>DELETE</code> <b>حذف APNs</b> — <code>/sdk-apps/{id}/apns</code></summary>

<div dir="rtl">

`DELETE /sdk-apps/{id}/apns`

صلاحية المفتاح: `broker.write` · البيئة التجريبية: لا

يمسح إعدادات APNs.

استجابة بلا متن (۲۰۴). للمالك فقط.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف التطبيق. |

**معاملات المسار**

```json
{
  "id": "8"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على التطبيق أو أنه لا يخصك. |

</div>
</details>


<a id="push-webpush-set"></a>
<details>
<summary><code>POST</code> <b>تفعيل إشعارات الويب</b> — <code>/sdk-apps/{id}/webpush</code></summary>

<div dir="rtl">

`POST /sdk-apps/{id}/webpush`

صلاحية المفتاح: `broker.write` · البيئة التجريبية: لا

ينشئ مفتاح VAPID (أو يدوّره) ويعيد المفتاح العام.

يجب أن يكون `subject` بصيغة `mailto:` أو `https://`. مع `rotate: true` يحل مفتاح جديد محل القديم ويجب على المشتركين الاشتراك من جديد. للمالك فقط؛ الحد ۱۰ مرات في الساعة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف التطبيق. |
| `subject` | body | `string` | نعم | مثل `mailto:admin@example.com`. |
| `rotate` | body | `boolean` | لا | إنشاء مفتاح جديد. |

**معاملات المسار**

```json
{
  "id": "8"
}
```

**مثال الطلب**

```json
{
  "subject": "mailto:admin@example.com"
}
```

**مثال الاستجابة**

```json
{
  "configured": true,
  "publicKey": "BN…"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 400 | `validation_error` | المدخلات غير صالحة (التفاصيل في الاستجابة). |
| 429 | `rate_limited` | عدد الطلبات تجاوز الحد المسموح؛ أعد المحاولة بعد المدة `Retry-After`. |

</div>
</details>


<a id="push-webpush-delete"></a>
<details>
<summary><code>DELETE</code> <b>حذف إشعارات الويب</b> — <code>/sdk-apps/{id}/webpush</code></summary>

<div dir="rtl">

`DELETE /sdk-apps/{id}/webpush`

صلاحية المفتاح: `broker.write` · البيئة التجريبية: لا

يحذف مفاتيح VAPID.

استجابة بلا متن (۲۰۴). للمالك فقط.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف التطبيق. |

**معاملات المسار**

```json
{
  "id": "8"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على التطبيق أو أنه لا يخصك. |

</div>
</details>


<a id="push-auto-list"></a>
<details>
<summary><code>GET</code> <b>أتمتة الإشعارات</b> — <code>/sdk-apps/{id}/automations</code></summary>

<div dir="rtl">

`GET /sdk-apps/{id}/automations`

صلاحية المفتاح: `broker.read` · البيئة التجريبية: لا

إشعارات التطبيق المعتمدة على الأحداث.

ترسل كل أتمتة إشعارًا بعد تأخير عند رصد الحدث (مثل «سلة مهجورة»).

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف التطبيق. |

**معاملات المسار**

```json
{
  "id": "8"
}
```

**مثال الاستجابة**

```json
[
  {
    "id": "3",
    "name": "سبد رهاشده",
    "triggerEvent": "cart_abandoned",
    "delaySeconds": 3600,
    "status": "active"
  }
]
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على التطبيق أو أنه لا يخصك. |

</div>
</details>


<a id="push-auto-create"></a>
<details>
<summary><code>POST</code> <b>إنشاء أتمتة إشعارات</b> — <code>/sdk-apps/{id}/automations</code></summary>

<div dir="rtl">

`POST /sdk-apps/{id}/automations`

صلاحية المفتاح: `broker.write` · البيئة التجريبية: لا

يعرّف إشعارًا معتمدًا على حدث.

تمر عمليات التنفيذ بمسار الإرسال العادي نفسه (فحص الخطة، الإيصال، التحليل).

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف التطبيق. |
| `name` | body | `string` | نعم | الاسم (≤۸۰). |
| `triggerEvent` | body | `string` | نعم | الحدث الذي يبلّغ عنه التطبيق ويبدأ التنفيذ. |
| `cancelOnEvent` | body | `string` | لا | الحدث الذي يلغي التنفيذ المنتظر (مثل الشراء). |
| `delaySeconds` | body | `integer` | لا | التأخير حتى الإرسال. |
| `capHours` | body | `integer` | لا | أقل فاصل بين إرسالين لجهاز واحد (بالساعات، بحد أقصى ۲۱۶۰). |
| `message` | body | `object` | نعم | محتوى الإشعار. |

**معاملات المسار**

```json
{
  "id": "8"
}
```

**مثال الطلب**

```json
{
  "name": "سبد رهاشده",
  "triggerEvent": "cart_abandoned",
  "cancelOnEvent": "purchase",
  "delaySeconds": 3600,
  "capHours": 24,
  "message": {
    "title": "سبدتان منتظر است",
    "body": "خرید را کامل کنید"
  }
}
```

**مثال الاستجابة**

```json
{
  "id": "3",
  "status": "active"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 400 | `validation_error` | المدخلات غير صالحة (التفاصيل في الاستجابة). |

</div>
</details>


<a id="push-auto-update"></a>
<details>
<summary><code>PATCH</code> <b>تعديل أتمتة</b> — <code>/sdk-apps/{id}/automations/{aid}</code></summary>

<div dir="rtl">

`PATCH /sdk-apps/{id}/automations/{aid}`

صلاحية المفتاح: `broker.write` · البيئة التجريبية: لا

يغيّر حقول الأتمتة أو حالتها (`active`/`paused`).

حقل واحد على الأقل.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف التطبيق. |
| `aid` | path | `string` | نعم | معرّف الأتمتة. |
| `status` | body | `string` | لا | `active` أو `paused`. |
| `delaySeconds` | body | `integer` | لا | التأخير. |
| `message` | body | `object` | لا | المحتوى الجديد. |

**معاملات المسار**

```json
{
  "id": "8",
  "aid": "3"
}
```

**مثال الطلب**

```json
{
  "status": "paused"
}
```

**مثال الاستجابة**

```json
{
  "id": "3",
  "status": "paused"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على الأتمتة أو أنها لا تخصك. |

</div>
</details>


<a id="push-auto-delete"></a>
<details>
<summary><code>DELETE</code> <b>حذف أتمتة</b> — <code>/sdk-apps/{id}/automations/{aid}</code></summary>

<div dir="rtl">

`DELETE /sdk-apps/{id}/automations/{aid}`

صلاحية المفتاح: `broker.write` · البيئة التجريبية: لا

يحذف الأتمتة.

استجابة بلا متن (۲۰۴).

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف التطبيق. |
| `aid` | path | `string` | نعم | معرّف الأتمتة. |

**معاملات المسار**

```json
{
  "id": "8",
  "aid": "3"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على الأتمتة أو أنها لا تخصك. |

</div>
</details>


<a id="push-auto-runs"></a>
<details>
<summary><code>GET</code> <b>عمليات تنفيذ الأتمتة</b> — <code>/sdk-apps/{id}/automations/{aid}/runs</code></summary>

<div dir="rtl">

`GET /sdk-apps/{id}/automations/{aid}/runs`

صلاحية المفتاح: `broker.read` · البيئة التجريبية: لا

عمليات التنفيذ الأخيرة (منتظرة، مرسلة، ملغاة).

لتشخيص الأعطال.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف التطبيق. |
| `aid` | path | `string` | نعم | معرّف الأتمتة. |

**معاملات المسار**

```json
{
  "id": "8",
  "aid": "3"
}
```

**مثال الاستجابة**

```json
[
  {
    "id": "77",
    "deviceId": "dev_301",
    "status": "sent",
    "dueAt": "2026-10-30T11:00:00.000Z"
  }
]
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على الأتمتة أو أنها لا تخصك. |

</div>
</details>


<a id="push-forms"></a>
<details>
<summary><code>GET</code> <b>نماذج التطبيق</b> — <code>/sdk-apps/{id}/forms</code></summary>

<div dir="rtl">

`GET /sdk-apps/{id}/forms`

صلاحية المفتاح: `broker.read` · البيئة التجريبية: لا

نماذج التسجيل/الاستبيان التي تظهر في التطبيق أو الويب.

تسجيل النموذج يضع جهة الاتصال في مجموعة من الدليل.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف التطبيق. |

**معاملات المسار**

```json
{
  "id": "8"
}
```

**مثال الاستجابة**

```json
[
  {
    "id": "4",
    "name": "ثبت‌نام خبرنامه",
    "title": "عضو شوید",
    "status": "active"
  }
]
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على التطبيق أو أنه لا يخصك. |

</div>
</details>


<a id="push-form-create"></a>
<details>
<summary><code>POST</code> <b>إنشاء نموذج</b> — <code>/sdk-apps/{id}/forms</code></summary>

<div dir="rtl">

`POST /sdk-apps/{id}/forms`

صلاحية المفتاح: `broker.write` · البيئة التجريبية: لا

ينشئ نموذجًا بحقول مخصصة.

`fields` قائمة الحقول (النوع، التسمية، الإلزامية). يضيف `consentText` خانة موافقة إلزامية. إذا كان تأكيد رقم الجوال برسالة قصيرة مطلوبًا فقدّم `verifyLineId`، وهو الخط الذي يرسل الرموز ويدفع تكلفتها.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف التطبيق. |
| `name` | body | `string` | نعم | الاسم الداخلي (≤۸۰). |
| `title` | body | `string` | نعم | عنوان العرض (≤۱۲۰). |
| `description` | body | `string` | لا | الوصف (≤۵۰۰). |
| `fields` | body | `object[]` | لا | حقول النموذج. |
| `groupName` | body | `string` | لا | مجموعة الدليل للتسجيلات. |
| `consentText` | body | `string` | لا | نص الموافقة (≤۳۰۰). |
| `submitText` | body | `string` | لا | نص الزر. |
| `successMessage` | body | `string` | لا | رسالة النجاح. |
| `verifyLineId` | body | `string` | لا | خط إرسال رمز تأكيد الجوال. |

**معاملات المسار**

```json
{
  "id": "8"
}
```

**مثال الطلب**

```json
{
  "name": "ثبت‌نام خبرنامه",
  "title": "عضو خبرنامه شوید",
  "fields": [
    {
      "key": "mobile",
      "type": "mobile",
      "label": "موبایل",
      "required": true
    }
  ],
  "consentText": "با دریافت پیام موافقم"
}
```

**مثال الاستجابة**

```json
{
  "id": "4",
  "name": "ثبت‌نام خبرنامه",
  "status": "active"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 400 | `validation_error` | المدخلات غير صالحة (التفاصيل في الاستجابة). |

</div>
</details>


<a id="push-form-update"></a>
<details>
<summary><code>PATCH</code> <b>تعديل نموذج</b> — <code>/sdk-apps/{id}/forms/{fid}</code></summary>

<div dir="rtl">

`PATCH /sdk-apps/{id}/forms/{fid}`

صلاحية المفتاح: `broker.write` · البيئة التجريبية: لا

يغيّر حقول النموذج.

كل حقل متاح عند الإنشاء قابل للتعديل.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف التطبيق. |
| `fid` | path | `string` | نعم | معرّف النموذج. |
| `title` | body | `string` | لا | العنوان. |
| `fields` | body | `object[]` | لا | الحقول. |
| `status` | body | `string` | لا | الحالة. |

**معاملات المسار**

```json
{
  "id": "8",
  "fid": "4"
}
```

**مثال الطلب**

```json
{
  "title": "عضو شوید"
}
```

**مثال الاستجابة**

```json
{
  "id": "4",
  "title": "عضو شوید"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على النموذج أو أنه لا يخصك. |

</div>
</details>


<a id="push-form-delete"></a>
<details>
<summary><code>DELETE</code> <b>حذف نموذج</b> — <code>/sdk-apps/{id}/forms/{fid}</code></summary>

<div dir="rtl">

`DELETE /sdk-apps/{id}/forms/{fid}`

صلاحية المفتاح: `broker.write` · البيئة التجريبية: لا

يحذف النموذج.

استجابة بلا متن (۲۰۴). تبقى جهات الاتصال المسجَّلة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف التطبيق. |
| `fid` | path | `string` | نعم | معرّف النموذج. |

**معاملات المسار**

```json
{
  "id": "8",
  "fid": "4"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على النموذج أو أنه لا يخصك. |

</div>
</details>


<a id="push-form-stats"></a>
<details>
<summary><code>GET</code> <b>إحصاءات النموذج</b> — <code>/sdk-apps/{id}/forms/{fid}/stats</code></summary>

<div dir="rtl">

`GET /sdk-apps/{id}/forms/{fid}/stats`

صلاحية المفتاح: `broker.read` · البيئة التجريبية: لا

مشاهدات النموذج وتسجيلاته ومعدل التحويل.

`days` من ۱ إلى ۳۶۶.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف التطبيق. |
| `fid` | path | `string` | نعم | معرّف النموذج. |
| `days` | query | `integer` | لا | عدد الأيام. |

**معاملات المسار**

```json
{
  "id": "8",
  "fid": "4"
}
```

**معاملات الاستعلام**

```json
{
  "days": "30"
}
```

**مثال الاستجابة**

```json
{
  "views": 900,
  "submissions": 140,
  "conversion": 15.6
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على النموذج أو أنه لا يخصك. |

</div>
</details>


<a id="push-feeds"></a>
<details>
<summary><code>GET</code> <b>الخلاصات التلقائية</b> — <code>/sdk-apps/{id}/feeds</code></summary>

<div dir="rtl">

`GET /sdk-apps/{id}/feeds`

صلاحية المفتاح: `broker.read` · البيئة التجريبية: لا

خلاصات RSS/Atom ترسل إشعارًا عند نشر محتوى جديد.

فترة الفحص من ۱۵ إلى ۱۴۴۰ دقيقة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف التطبيق. |

**معاملات المسار**

```json
{
  "id": "8"
}
```

**مثال الاستجابة**

```json
[
  {
    "id": "2",
    "name": "وبلاگ",
    "url": "https://blog.example.com/feed",
    "intervalMinutes": 60,
    "status": "active"
  }
]
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على التطبيق أو أنه لا يخصك. |

</div>
</details>


<a id="push-feed-create"></a>
<details>
<summary><code>POST</code> <b>إنشاء خلاصة</b> — <code>/sdk-apps/{id}/feeds</code></summary>

<div dir="rtl">

`POST /sdk-apps/{id}/feeds`

صلاحية المفتاح: `broker.write` · البيئة التجريبية: لا

يربط خلاصة بالتطبيق.

في كل فحص يُرسل إشعار بحد أقصى `maxPerRun` (من ۱ إلى ۵) من المحتوى الجديد. الحد ۲۰ خلاصة في الساعة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف التطبيق. |
| `name` | body | `string` | نعم | الاسم. |
| `url` | body | `string` | نعم | عنوان الخلاصة (من ۸ إلى ۵۰۰ محرف). |
| `intervalMinutes` | body | `integer` | لا | فترة الفحص (من ۱۵ إلى ۱۴۴۰، الافتراضي ۶۰). |
| `maxPerRun` | body | `integer` | لا | حد المحتوى في كل فحص (من ۱ إلى ۵، الافتراضي ۳). |
| `target` | body | `object` | لا | مخاطب الإشعار؛ الافتراضي `{ all: true }`. |

**معاملات المسار**

```json
{
  "id": "8"
}
```

**مثال الطلب**

```json
{
  "name": "وبلاگ",
  "url": "https://blog.example.com/feed",
  "intervalMinutes": 60
}
```

**مثال الاستجابة**

```json
{
  "id": "2",
  "status": "active"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 400 | `validation_error` | المدخلات غير صالحة (التفاصيل في الاستجابة). |
| 429 | `rate_limited` | عدد الطلبات تجاوز الحد المسموح؛ أعد المحاولة بعد المدة `Retry-After`. |

</div>
</details>


<a id="push-feed-update"></a>
<details>
<summary><code>PATCH</code> <b>تعديل خلاصة</b> — <code>/sdk-apps/{id}/feeds/{fid}</code></summary>

<div dir="rtl">

`PATCH /sdk-apps/{id}/feeds/{fid}`

صلاحية المفتاح: `broker.write` · البيئة التجريبية: لا

يغيّر إعدادات الخلاصة أو حالتها.

الحد ۳۰ مرة في الساعة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف التطبيق. |
| `fid` | path | `string` | نعم | معرّف الخلاصة. |
| `intervalMinutes` | body | `integer` | لا | فترة الفحص. |
| `status` | body | `string` | لا | `active` أو `paused`. |

**معاملات المسار**

```json
{
  "id": "8",
  "fid": "2"
}
```

**مثال الطلب**

```json
{
  "status": "paused"
}
```

**مثال الاستجابة**

```json
{
  "id": "2",
  "status": "paused"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على الخلاصة أو أنها لا تخصك. |
| 429 | `rate_limited` | عدد الطلبات تجاوز الحد المسموح؛ أعد المحاولة بعد المدة `Retry-After`. |

</div>
</details>


<a id="push-feed-delete"></a>
<details>
<summary><code>DELETE</code> <b>حذف خلاصة</b> — <code>/sdk-apps/{id}/feeds/{fid}</code></summary>

<div dir="rtl">

`DELETE /sdk-apps/{id}/feeds/{fid}`

صلاحية المفتاح: `broker.write` · البيئة التجريبية: لا

يحذف الخلاصة.

استجابة بلا متن (۲۰۴).

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف التطبيق. |
| `fid` | path | `string` | نعم | معرّف الخلاصة. |

**معاملات المسار**

```json
{
  "id": "8",
  "fid": "2"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على الخلاصة أو أنها لا تخصك. |

</div>
</details>


<a id="push-feed-check"></a>
<details>
<summary><code>POST</code> <b>فحص فوري للخلاصة</b> — <code>/sdk-apps/{id}/feeds/{fid}/check</code></summary>

<div dir="rtl">

`POST /sdk-apps/{id}/feeds/{fid}/check`

صلاحية المفتاح: `broker.write` · البيئة التجريبية: لا

يقرأ الخلاصة الآن ويرسل إشعارًا بالمحتوى الجديد.

الحد ۱۰ مرات في الدقيقة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف التطبيق. |
| `fid` | path | `string` | نعم | معرّف الخلاصة. |

**معاملات المسار**

```json
{
  "id": "8",
  "fid": "2"
}
```

**مثال الاستجابة**

```json
{
  "found": 2,
  "sent": 2
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على الخلاصة أو أنها لا تخصك. |
| 429 | `rate_limited` | عدد الطلبات تجاوز الحد المسموح؛ أعد المحاولة بعد المدة `Retry-After`. |

</div>
</details>
