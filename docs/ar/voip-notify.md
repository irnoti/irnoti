# VoIP: إشعار المكالمة ورموز الاتصال

[← جميع الفئات](README.md) · [فارسی](../fa/voip-notify.md) · [English](../en/voip-notify.md) · **العربية** · [Türkçe](../tr/voip-notify.md) · [Русский](../ru/voip-notify.md)

<div dir="rtl">

انقر على أي عنصر لفتحه.

</div>

<a id="voip-secret-list"></a>
<details>
<summary><code>GET</code> <b>مفاتيح توقيع الـ Webhook</b> — <code>/voip/notify/secrets</code></summary>

<div dir="rtl">

`GET /voip/notify/secrets`

صلاحية المفتاح: `sms.read` · البيئة التجريبية: لا

المفاتيح السرية التي تُوقَّع بها إشعارات Webhook الخاصة بالمكالمات.

لا تُعاد قيمة المفتاح السري.

**مثال الاستجابة**

```json
[
  {
    "id": "3",
    "name": "CRM",
    "createdAt": "2026-10-01T08:00:00.000Z"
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


<a id="voip-secret-create"></a>
<details>
<summary><code>POST</code> <b>إنشاء مفتاح توقيع</b> — <code>/voip/notify/secrets</code></summary>

<div dir="rtl">

`POST /voip/notify/secrets`

صلاحية المفتاح: `sms.send` · البيئة التجريبية: لا

ينشئ مفتاحًا سريًا جديدًا ويعرضه هذه المرة فقط.

إذا لم ترسل `value` فسيُنشأ تلقائيًا (من ۱۶ إلى ۲۰۰ محرف). الحد الأقصى ۲۰ في الدقيقة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `name` | body | `string` | نعم | الاسم (≤۶۰). |
| `value` | body | `string` | لا | قيمة من اختيارك. |

**مثال الطلب**

```json
{
  "name": "CRM"
}
```

**مثال الاستجابة**

```json
{
  "id": "3",
  "name": "CRM",
  "value": "whsec_…"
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


<a id="voip-secret-delete"></a>
<details>
<summary><code>DELETE</code> <b>حذف مفتاح التوقيع</b> — <code>/voip/notify/secrets/{id}</code></summary>

<div dir="rtl">

`DELETE /voip/notify/secrets/{id}`

صلاحية المفتاح: `sms.send` · البيئة التجريبية: لا

يحذف المفتاح السري.

استجابة بلا متن (۲۰۴). الإشعارات التي كانت تستخدمه لن تُوقَّع بعد الآن.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف المفتاح السري. |

**معاملات المسار**

```json
{
  "id": "3"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | المفتاح السري غير موجود أو لا يخصك. |

</div>
</details>


<a id="voip-notify-jobs"></a>
<details>
<summary><code>GET</code> <b>الإشعارات الأخيرة</b> — <code>/voip/notify/jobs</code></summary>

<div dir="rtl">

`GET /voip/notify/jobs`

صلاحية المفتاح: `sms.read` · البيئة التجريبية: لا

آخر الإشعارات المُرسَلة (Webhook، رسالة قصيرة، بريد إلكتروني) الخاصة بالمكالمات.

كل إشعار هو مهمة محفوظة (مرة واحدة لكل مكالمة ولكل مرحلة) تُعاد محاولتها عدة مرات. ولا تنتظرها المكالمة أبدًا.

**مثال الاستجابة**

```json
[
  {
    "id": "41",
    "channel": "webhook",
    "status": "sent",
    "attempts": 1,
    "createdAt": "2026-10-30T09:00:00.000Z"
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


<a id="voip-da-list"></a>
<details>
<summary><code>GET</code> <b>أكواد الاتصال</b> — <code>/voip/dial-actions</code></summary>

<div dir="rtl">

`GET /voip/dial-actions`

صلاحية المفتاح: `sms.read` · البيئة التجريبية: لا

أكواد يؤدي طلبها على الهاتف البرمجي (Softphone) إلى تفعيل إشعار.

مثلًا طلب `*77` أثناء المكالمة يرسل الحالة إلى نظام CRM.

**مثال الاستجابة**

```json
[
  {
    "id": "5",
    "code": "*77",
    "name": "اعلان به CRM",
    "enabled": true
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


<a id="voip-da-create"></a>
<details>
<summary><code>POST</code> <b>إنشاء كود اتصال</b> — <code>/voip/dial-actions</code></summary>

<div dir="rtl">

`POST /voip/dial-actions`

صلاحية المفتاح: `sms.send` · البيئة التجريبية: لا

كود وإشعار جديدان.

الحد الأقصى ۲۰ في الدقيقة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `code` | body | `string` | نعم | كود الاتصال (مثلًا `*77`). |
| `name` | body | `string` | نعم | الاسم (≤۸۰). |
| `notify` | body | `object` | نعم | تعريف الإشعار: القناة (`webhook` أو `sms` أو `email`) والوجهة. |
| `enabled` | body | `boolean` | لا | مفعّل (القيمة الافتراضية true). |

**مثال الطلب**

```json
{
  "code": "*77",
  "name": "اعلان به CRM",
  "notify": {
    "channel": "webhook",
    "url": "https://crm.example.com/hook",
    "secretId": "3"
  },
  "enabled": true
}
```

**مثال الاستجابة**

```json
{
  "id": "5",
  "code": "*77"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 400 | `validation_error` | المدخلات غير صالحة (التفاصيل في الاستجابة). |
| 409 | `conflict` | هذا الكود معرَّف مسبقًا. |
| 429 | `rate_limited` | عدد الطلبات تجاوز الحد المسموح؛ أعد المحاولة بعد المدة `Retry-After`. |

</div>
</details>


<a id="voip-da-update"></a>
<details>
<summary><code>PUT</code> <b>تعديل كود الاتصال</b> — <code>/voip/dial-actions/{id}</code></summary>

<div dir="rtl">

`PUT /voip/dial-actions/{id}`

صلاحية المفتاح: `sms.send` · البيئة التجريبية: لا

يعيد كتابة التعريف.

استجابة بلا متن (۲۰۴).

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف الكود. |
| `code` | body | `string` | نعم | كود الاتصال (مثلًا `*77`). |
| `name` | body | `string` | نعم | الاسم (≤۸۰). |
| `notify` | body | `object` | نعم | تعريف الإشعار: القناة (`webhook` أو `sms` أو `email`) والوجهة. |
| `enabled` | body | `boolean` | لا | مفعّل (القيمة الافتراضية true). |

**معاملات المسار**

```json
{
  "id": "5"
}
```

**مثال الطلب**

```json
{
  "code": "*77",
  "name": "اعلان به CRM",
  "notify": {
    "channel": "webhook",
    "url": "https://crm.example.com/hook",
    "secretId": "3"
  },
  "enabled": true
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 400 | `validation_error` | المدخلات غير صالحة (التفاصيل في الاستجابة). |
| 404 | `not_found` | الكود غير موجود أو لا يخصك. |

</div>
</details>


<a id="voip-da-delete"></a>
<details>
<summary><code>DELETE</code> <b>حذف كود الاتصال</b> — <code>/voip/dial-actions/{id}</code></summary>

<div dir="rtl">

`DELETE /voip/dial-actions/{id}`

صلاحية المفتاح: `sms.send` · البيئة التجريبية: لا

يحذف الكود.

استجابة بلا متن (۲۰۴).

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف الكود. |

**معاملات المسار**

```json
{
  "id": "5"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | الكود غير موجود أو لا يخصك. |

</div>
</details>
