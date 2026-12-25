# VoIP: تسجيل المحادثات والرسائل الصوتية

[← جميع الفئات](README.md) · [فارسی](../fa/voip-records.md) · [English](../en/voip-records.md) · **العربية** · [Türkçe](../tr/voip-records.md) · [Русский](../ru/voip-records.md)

<div dir="rtl">

انقر على أي عنصر لفتحه.

</div>

<a id="voip-rec-list"></a>
<details>
<summary><code>GET</code> <b>التسجيلات والرسائل الصوتية</b> — <code>/voip/recordings</code></summary>

<div dir="rtl">

`GET /voip/recordings`

صلاحية المفتاح: `sms.read` · البيئة التجريبية: لا

تسجيلات المحادثات وصندوق البريد الصوتي.

`kind=call|voicemail`، `unheard=1` غير المسموعة فقط، `search` في الرقم ونص التفريغ.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `kind` | query | `string` | لا | `call` أو `voicemail`. |
| `search` | query | `string` | لا | العبارة (من ۲ إلى ۱۰۰ محرف). |
| `before` | query | `string` | لا | المعرّفات الأصغر فقط. |
| `unheard` | query | `string` | لا | `1` أو `true`. |

**معاملات الاستعلام**

```json
{
  "kind": "voicemail",
  "unheard": "1"
}
```

**مثال الاستجابة**

```json
[
  {
    "id": "33",
    "kind": "voicemail",
    "from": "09121234567",
    "durationSec": 24,
    "heard": false,
    "transcript": null,
    "createdAt": "2026-10-30T09:12:00.000Z"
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


<a id="voip-rec-get"></a>
<details>
<summary><code>GET</code> <b>تفاصيل التسجيل</b> — <code>/voip/recordings/{id}</code></summary>

<div dir="rtl">

`GET /voip/recordings/{id}`

صلاحية المفتاح: `sms.read` · البيئة التجريبية: لا

مواصفات تسجيل أو رسالة صوتية.

يُحصل على الملف الصوتي برابط مؤقت (`link`).

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف التسجيل. |

**معاملات المسار**

```json
{
  "id": "33"
}
```

**مثال الاستجابة**

```json
{
  "id": "33",
  "kind": "voicemail",
  "durationSec": 24,
  "transcript": null
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على التسجيل أو أنه لا يخصك. |

</div>
</details>


<a id="voip-rec-link"></a>
<details>
<summary><code>POST</code> <b>رابط استماع مؤقت</b> — <code>/voip/recordings/{id}/link</code></summary>

<div dir="rtl">

`POST /voip/recordings/{id}/link`

صلاحية المفتاح: `sms.read` · البيئة التجريبية: لا

عنوان قصير الأمد دون مفتاح لتشغيل الملف.

ينتهي الرابط بعد `expiresAt`؛ أنشئه للمستخدم النهائي ولا تخزنه دائمًا.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف التسجيل. |

**معاملات المسار**

```json
{
  "id": "33"
}
```

**مثال الاستجابة**

```json
{
  "url": "/api/v1/public/voip-recordings/tok_abc",
  "expiresAt": "2026-10-30T10:30:00.000Z"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على التسجيل أو أنه لا يخصك. |

</div>
</details>


<a id="voip-rec-transcribe"></a>
<details>
<summary><code>POST</code> <b>تفريغ التسجيل</b> — <code>/voip/recordings/{id}/transcribe</code></summary>

<div dir="rtl">

`POST /voip/recordings/{id}/transcribe`

صلاحية المفتاح: `sms.send` · البيئة التجريبية: لا

يحوّل التسجيل إلى نص.

تُخصم التكلفة من رصيد الذكاء الاصطناعي. الحد ۲۰ في الدقيقة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف التسجيل. |

**معاملات المسار**

```json
{
  "id": "33"
}
```

**مثال الاستجابة**

```json
{
  "id": "33",
  "transcript": "سلام، لطفاً با من تماس بگیرید."
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على التسجيل أو أنه لا يخصك. |
| 402 | `insufficient_balance` | الرصيد غير كافٍ. |
| 429 | `rate_limited` | عدد الطلبات تجاوز الحد المسموح؛ أعد المحاولة بعد المدة `Retry-After`. |

</div>
</details>


<a id="voip-rec-delete"></a>
<details>
<summary><code>DELETE</code> <b>حذف التسجيل</b> — <code>/voip/recordings/{id}</code></summary>

<div dir="rtl">

`DELETE /voip/recordings/{id}`

صلاحية المفتاح: `sms.send` · البيئة التجريبية: لا

يحذف التسجيل نهائيًا.

استجابة بلا متن (۲۰۴).

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف التسجيل. |

**معاملات المسار**

```json
{
  "id": "33"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على التسجيل أو أنه لا يخصك. |

</div>
</details>
