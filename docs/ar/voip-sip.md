# VoIP: حسابات SIP (الهاتف البرمجي)

[← جميع الفئات](README.md) · [فارسی](../fa/voip-sip.md) · [English](../en/voip-sip.md) · **العربية** · [Türkçe](../tr/voip-sip.md) · [Русский](../ru/voip-sip.md)

<div dir="rtl">

انقر على أي عنصر لفتحه.

</div>

<a id="voip-sip-list"></a>
<details>
<summary><code>GET</code> <b>حسابات SIP</b> — <code>/voip/sip-accounts</code></summary>

<div dir="rtl">

`GET /voip/sip-accounts`

صلاحية المفتاح: `sms.read` · البيئة التجريبية: لا

هواتفك البرمجية (الجوال، سطح المكتب، WebRTC).

لكل حساب اسم مستخدم ورقم تحويلة (اختياري). لا تُعاد كلمة المرور أبدًا.

**مثال الاستجابة**

```json
[
  {
    "id": "2",
    "label": "میز فروش",
    "extension": "101",
    "username": "u1234",
    "registered": true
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


<a id="voip-sip-create"></a>
<details>
<summary><code>POST</code> <b>إنشاء حساب SIP</b> — <code>/voip/sip-accounts</code></summary>

<div dir="rtl">

`POST /voip/sip-accounts`

صلاحية المفتاح: `sms.send` · البيئة التجريبية: لا

ينشئ حساب هاتف برمجي جديدًا ويعطي كلمة مروره (هذه المرة فقط).

احفظ كلمة المرور؛ لاحقًا لا يمكن الحصول على كلمة جديدة إلا عبر `credentials` أو `rotate`. الحد ۱۰ في الدقيقة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `label` | body | `string` | نعم | التسمية (≤۸۰). |
| `extension` | body | `string` | لا | التحويلة (من ۲ إلى ۸ أرقام). |

**مثال الطلب**

```json
{
  "label": "میز فروش",
  "extension": "101"
}
```

**مثال الاستجابة**

```json
{
  "id": "2",
  "username": "u1234",
  "password": "S3cr3t…",
  "domain": "sip.irnoti.com"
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


<a id="voip-sip-update"></a>
<details>
<summary><code>PATCH</code> <b>تغيير تحويلة الحساب</b> — <code>/voip/sip-accounts/{id}</code></summary>

<div dir="rtl">

`PATCH /voip/sip-accounts/{id}`

صلاحية المفتاح: `sms.send` · البيئة التجريبية: لا

يغيّر رقم تحويلة الحساب أو يمسحه (`null`).

الحد ۳۰ في الدقيقة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف الحساب. |
| `extension` | body | `string` | نعم | التحويلة الجديدة أو `null`. |

**معاملات المسار**

```json
{
  "id": "4"
}
```

**مثال الطلب**

```json
{
  "extension": "102"
}
```

**مثال الاستجابة**

```json
{
  "id": "4",
  "extension": "102"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على الحساب أو أنه لا يخصك. |
| 409 | `conflict` | رقم التحويلة مكرر. |

</div>
</details>


<a id="voip-sip-config"></a>
<details>
<summary><code>GET</code> <b>إعدادات ربط الهاتف البرمجي</b> — <code>/voip/sip-accounts/{id}/config</code></summary>

<div dir="rtl">

`GET /voip/sip-accounts/{id}/config`

صلاحية المفتاح: `sms.read` · البيئة التجريبية: لا

الخادم والمنفذ والبروتوكول وعنوان WebRTC لإدخالها في الهاتف البرمجي.

دون كلمة مرور؛ للحصول عليها استخدم `credentials`.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف الحساب. |

**معاملات المسار**

```json
{
  "id": "4"
}
```

**مثال الاستجابة**

```json
{
  "server": "sip.irnoti.com",
  "port": 5061,
  "transport": "tls",
  "wss": "wss://sip.irnoti.com/ws",
  "username": "u1234"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على الحساب أو أنه لا يخصك. |

</div>
</details>


<a id="voip-sip-credentials"></a>
<details>
<summary><code>POST</code> <b>الحصول على بيانات الدخول</b> — <code>/voip/sip-accounts/{id}/credentials</code></summary>

<div dir="rtl">

`POST /voip/sip-accounts/{id}/credentials`

صلاحية المفتاح: `sms.send` · البيئة التجريبية: لا

يعرض بيانات اعتماد دخول الحساب.

يُسجَّل كل استدعاء. الحد ۳۰ في الدقيقة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف الحساب. |

**معاملات المسار**

```json
{
  "id": "4"
}
```

**مثال الاستجابة**

```json
{
  "username": "u1234",
  "password": "S3cr3t…"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على الحساب أو أنه لا يخصك. |
| 429 | `rate_limited` | عدد الطلبات تجاوز الحد المسموح؛ أعد المحاولة بعد المدة `Retry-After`. |

</div>
</details>


<a id="voip-sip-sync"></a>
<details>
<summary><code>POST</code> <b>المزامنة مع مقسم الهاتف</b> — <code>/voip/sip-accounts/{id}/sync</code></summary>

<div dir="rtl">

`POST /voip/sip-accounts/{id}/sync`

صلاحية المفتاح: `sms.send` · البيئة التجريبية: لا

يعيد تطبيق الحساب على خادم الهاتف.

جرّبه إذا لم يسجّل الهاتف البرمجي بعد التغييرات. الحد ۲۰ في الدقيقة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف الحساب. |

**معاملات المسار**

```json
{
  "id": "4"
}
```

**مثال الاستجابة**

```json
{
  "synced": true
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على الحساب أو أنه لا يخصك. |
| 429 | `rate_limited` | عدد الطلبات تجاوز الحد المسموح؛ أعد المحاولة بعد المدة `Retry-After`. |

</div>
</details>


<a id="voip-sip-rotate"></a>
<details>
<summary><code>POST</code> <b>تدوير كلمة المرور</b> — <code>/voip/sip-accounts/{id}/rotate</code></summary>

<div dir="rtl">

`POST /voip/sip-accounts/{id}/rotate`

صلاحية المفتاح: `sms.send` · البيئة التجريبية: لا

ينشئ كلمة مرور جديدة؛ وتبطل السابقة.

يجب على الهواتف البرمجية المتصلة تسجيل الدخول من جديد.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف الحساب. |

**معاملات المسار**

```json
{
  "id": "4"
}
```

**مثال الاستجابة**

```json
{
  "username": "u1234",
  "password": "N3wS3cr3t…"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على الحساب أو أنه لا يخصك. |

</div>
</details>


<a id="voip-sip-delete"></a>
<details>
<summary><code>DELETE</code> <b>حذف حساب SIP</b> — <code>/voip/sip-accounts/{id}</code></summary>

<div dir="rtl">

`DELETE /voip/sip-accounts/{id}`

صلاحية المفتاح: `sms.send` · البيئة التجريبية: لا

يحذف الحساب.

استجابة بلا متن (۲۰۴).

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف الحساب. |

**معاملات المسار**

```json
{
  "id": "4"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على الحساب أو أنه لا يخصك. |

</div>
</details>


<a id="voip-sip-settings"></a>
<details>
<summary><code>PUT</code> <b>إعدادات حساب SIP</b> — <code>/voip/sip-accounts/{id}/settings</code></summary>

<div dir="rtl">

`PUT /voip/sip-accounts/{id}/settings`

صلاحية المفتاح: `sms.send` · البيئة التجريبية: لا

يغيّر إعدادات تسجيل هاتف IP، وإدارة المكالمات (عدم الإزعاج، التحويل)، وحالة تفعيل الحساب.

لمشروع VoIP أربعة أوضاع (`hosted` و`own_pbx_number` و`managed_pbx` و`shared`)، وهي تحدد هل يُشترى الرقم منا أم لا، وهل الخادم لدينا أم هو مقسمك الخاص (PBX). المشروع شخصي دائمًا؛ ولا يملك مفتاح المشروع (project key) صلاحية الوصول إلى هذه المسارات، ويلزم تفعيل ميزة VoIP في مجموعة المستخدم. نطاق `sms.read` للقراءة و`sms.send` للتعديل. لا تتغير إلا الحقول المُرسَلة. الحد الأقصى ۳۰ طلبًا في الدقيقة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف حساب SIP. |
| `ipPhone` | body | `object` | لا | `transport` و`allowedIps` و`codecs` و`maxContacts` و`registerExpiry` و`qualifySec`. |
| `handling` | body | `object` | لا | إدارة المكالمات: عدم الإزعاج، والتحويل عند الانشغال/عدم الرد/تعذّر الوصول. |
| `active` | body | `boolean` | لا | مفعَّل/معطَّل. |

**معاملات المسار**

```json
{
  "id": "5"
}
```

**مثال الطلب**

```json
{
  "ipPhone": {
    "maxContacts": 2
  },
  "active": true
}
```

**مثال الاستجابة**

```json
{
  "id": "5",
  "active": true
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 400 | `validation_error` | المدخلات غير صالحة (التفاصيل في الاستجابة). |
| 404 | `not_found` | المشروع أو العنصر غير موجود أو لا يخصك. |
| 429 | `rate_limited` | عدد الطلبات تجاوز الحد المسموح؛ أعد المحاولة بعد المدة `Retry-After`. |

</div>
</details>
