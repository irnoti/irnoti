# VoIP: مسار الوارد ومجموعة الرنين وIVR والشرط الزمني والتحويل الداخلي

[← جميع الفئات](README.md) · [فارسی](../fa/voip-routing.md) · [English](../en/voip-routing.md) · **العربية** · [Türkçe](../tr/voip-routing.md) · [Русский](../ru/voip-routing.md)

<div dir="rtl">

انقر على أي عنصر لفتحه.

</div>

<a id="voip-routing-guide"></a>
<details>
<summary>📘 <b>دليل مسار المكالمات الواردة ومركز الاتصال</b></summary>

<div dir="rtl">

يتكون مسار المكالمة الواردة لكل رقم من أرقامك من العناصر التالية:

1. **مسار الرقم** (`/voip/routes`): الوجهة النهائية للمكالمة.
2. **مجموعة الرنين** (`/voip/groups`): توزيع المكالمة على عدة أشخاص أو هواتف برمجية.
3. **IVR** (`/voip/ivrs`): قائمة «للمبيعات اضغط واحدًا».
4. **شرط التوقيت** (`/voip/time-conditions`): ساعات العمل والعطلات.
5. **التحويلة الداخلية** (`/voip/extensions`) و**حساب SIP** (`/voip/sip-accounts`) للهواتف البرمجية الخاصة بالموظفين.

للتصميم المرئي والاختبار دون مكالمة حقيقية استخدم اللوحة (`/voip/flows`): احفظ المسودة، ثم `check`، ثم `simulate`، ثم `publish`. وكل مسار يتضمن تسجيلًا يجب أن يُمرَّر له `recordConsent: true`.

**الترتيب المقترح:** حساب SIP ← التحويلة الداخلية ← مجموعة الرنين ← IVR ← شرط التوقيت ← مسار الرقم (أو أنشئها كلها في اللوحة وانشرها).

</div>
</details>


<a id="voip-routes"></a>
<details>
<summary><code>GET</code> <b>مسار مكالمات الأرقام</b> — <code>/voip/routes</code></summary>

<div dir="rtl">

`GET /voip/routes`

صلاحية المفتاح: `sms.read` · البيئة التجريبية: لا

مسار المكالمات الواردة لأرقامك.

لكل رقم مشترى، إعداد المسار (رنين الهاتف، IVR، شرط زمني …) وحالة تفعيله. تعمل كل مسارات VoIP بنطاقَي الصلاحية `sms.read` (القراءة) و`sms.send` (التغيير) وتتطلب ميزة VoIP في مجموعة المستخدمين. مفتاح المشروع لا يصل إلى هذه المسارات.

**مثال الاستجابة**

```json
[
  {
    "numberId": "9",
    "number": "02112345678",
    "enabled": true,
    "config": {
      "type": "forward",
      "to": [
        "09121234567"
      ]
    }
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


<a id="voip-route-put"></a>
<details>
<summary><code>PUT</code> <b>ضبط مسار رقم</b> — <code>/voip/routes/{numberId}</code></summary>

<div dir="rtl">

`PUT /voip/routes/{numberId}`

صلاحية المفتاح: `sms.send` · البيئة التجريبية: لا

يحفظ مسار المكالمات الواردة لرقم.

`config` وصف المسار (وجهة مباشرة، مجموعة رنين، IVR أو شرط زمني). إذا تضمن المسار تسجيل المكالمة يجب تقديم `recordConsent: true`؛ أي أن الطرفين يُعلمان بالتسجيل.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `numberId` | path | `string` | نعم | معرّف الرقم المشترى. |
| `config` | body | `object` | نعم | إعداد المسار. |
| `recordConsent` | body | `boolean` | لا | تأكيد إعلام الطرفين بالتسجيل. |
| `enabled` | body | `boolean` | لا | مفعَّل/معطَّل. |

**معاملات المسار**

```json
{
  "numberId": "9"
}
```

**مثال الطلب**

```json
{
  "config": {
    "type": "forward",
    "to": [
      "09121234567"
    ]
  },
  "enabled": true
}
```

**مثال الاستجابة**

```json
{
  "numberId": "9",
  "enabled": true
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 400 | `validation_error` | المدخلات غير صالحة (التفاصيل في الاستجابة). |
| 404 | `not_found` | لم يُعثر على الرقم أو أنه لا يخصك. |

</div>
</details>


<a id="voip-route-delete"></a>
<details>
<summary><code>DELETE</code> <b>حذف مسار الرقم</b> — <code>/voip/routes/{numberId}</code></summary>

<div dir="rtl">

`DELETE /voip/routes/{numberId}`

صلاحية المفتاح: `sms.send` · البيئة التجريبية: لا

يزيل مسار الرقم.

استجابة بلا متن (۲۰۴). يبقى الرقم ملكك لكن لا يُرد على المكالمات الواردة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `numberId` | path | `string` | نعم | معرّف الرقم. |

**معاملات المسار**

```json
{
  "numberId": "9"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على الرقم أو أنه لا يخصك. |

</div>
</details>


<a id="voip-route-preview"></a>
<details>
<summary><code>GET</code> <b>معاينة المسار في وقت معين</b> — <code>/voip/routes/{numberId}/preview</code></summary>

<div dir="rtl">

`GET /voip/routes/{numberId}/preview`

صلاحية المفتاح: `sms.read` · البيئة التجريبية: لا

يوضح إلى أين تذهب المكالمة في الوقت المحدد.

لفحص الشروط الزمنية والعطلات. قدّم `at` بصيغة ISO 8601؛ الافتراضي الآن.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `numberId` | path | `string` | نعم | معرّف الرقم. |
| `at` | query | `string (ISO 8601)` | لا | الوقت المفترض. |

**معاملات المسار**

```json
{
  "numberId": "9"
}
```

**معاملات الاستعلام**

```json
{
  "at": "2026-11-01T20:00:00Z"
}
```

**مثال الاستجابة**

```json
{
  "destination": {
    "type": "voicemail"
  },
  "reason": "خارج از ساعت کاری"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على الرقم أو أنه لا يخصك. |

</div>
</details>


<a id="voip-groups"></a>
<details>
<summary><code>GET</code> <b>مجموعات الرنين</b> — <code>/voip/groups</code></summary>

<div dir="rtl">

`GET /voip/groups`

صلاحية المفتاح: `sms.read` · البيئة التجريبية: لا

مجموعات توزع المكالمة بين عدة أشخاص.

الأعضاء أرقام هاتف أو أحد هواتفك البرمجية.

**مثال الاستجابة**

```json
[
  {
    "id": "4",
    "name": "پشتیبانی",
    "strategy": "ring_all",
    "members": [
      "09121234567",
      "sip:2"
    ],
    "ringTimeoutSec": 25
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


<a id="voip-group-create"></a>
<details>
<summary><code>POST</code> <b>إنشاء مجموعة رنين</b> — <code>/voip/groups</code></summary>

<div dir="rtl">

`POST /voip/groups`

صلاحية المفتاح: `sms.send` · البيئة التجريبية: لا

مجموعة رنين جديدة.

ثم أشر إليها في مسار الرقم أو IVR.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `name` | body | `string` | نعم | اسم المجموعة (≤۸۰). |
| `strategy` | body | `string` | لا | طريقة الرنين؛ الافتراضي `ring_all` (الجميع معًا). |
| `members` | body | `string[]` | نعم | أرقام أو `sip:<شناسه حساب>` (من ۱ إلى ۲۰ عضوًا). |
| `ringTimeoutSec` | body | `integer` | لا | مهلة الرنين (من ۵ إلى ۱۲۰ ثانية، الافتراضي ۲۵). |

**مثال الطلب**

```json
{
  "name": "پشتیبانی",
  "members": [
    "09121234567",
    "sip:2"
  ],
  "ringTimeoutSec": 25
}
```

**مثال الاستجابة**

```json
{
  "id": "4",
  "name": "پشتیبانی"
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


<a id="voip-group-update"></a>
<details>
<summary><code>PUT</code> <b>تعديل مجموعة رنين</b> — <code>/voip/groups/{id}</code></summary>

<div dir="rtl">

`PUT /voip/groups/{id}`

صلاحية المفتاح: `sms.send` · البيئة التجريبية: لا

يعيد كتابة المجموعة بالكامل.

استجابة بلا متن (۲۰۴).

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف المجموعة. |
| `name` | body | `string` | نعم | اسم المجموعة (≤۸۰). |
| `strategy` | body | `string` | لا | طريقة الرنين؛ الافتراضي `ring_all` (الجميع معًا). |
| `members` | body | `string[]` | نعم | أرقام أو `sip:<شناسه حساب>` (من ۱ إلى ۲۰ عضوًا). |
| `ringTimeoutSec` | body | `integer` | لا | مهلة الرنين (من ۵ إلى ۱۲۰ ثانية، الافتراضي ۲۵). |

**معاملات المسار**

```json
{
  "id": "4"
}
```

**مثال الطلب**

```json
{
  "name": "پشتیبانی",
  "members": [
    "09121234567"
  ],
  "ringTimeoutSec": 30
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 400 | `validation_error` | المدخلات غير صالحة (التفاصيل في الاستجابة). |
| 404 | `not_found` | لم يُعثر على المجموعة أو أنها لا تخصك. |

</div>
</details>


<a id="voip-group-delete"></a>
<details>
<summary><code>DELETE</code> <b>حذف مجموعة رنين</b> — <code>/voip/groups/{id}</code></summary>

<div dir="rtl">

`DELETE /voip/groups/{id}`

صلاحية المفتاح: `sms.send` · البيئة التجريبية: لا

يحذف المجموعة.

استجابة بلا متن (۲۰۴). إذا كان هناك مسار يشير إليها يجب تعديله أولًا.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف المجموعة. |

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
| 404 | `not_found` | لم يُعثر على المجموعة أو أنها لا تخصك. |
| 409 | `conflict` | المجموعة مستخدمة في مسار أو IVR. |

</div>
</details>


<a id="voip-ivrs"></a>
<details>
<summary><code>GET</code> <b>القوائم الصوتية (IVR)</b> — <code>/voip/ivrs</code></summary>

<div dir="rtl">

`GET /voip/ivrs`

صلاحية المفتاح: `sms.read` · البيئة التجريبية: لا

القوائم التفاعلية المنشأة.

كل IVR شجرة من الرسائل والخيارات.

**مثال الاستجابة**

```json
[
  {
    "id": "6",
    "name": "منوی اصلی"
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


<a id="voip-ivr-create"></a>
<details>
<summary><code>POST</code> <b>إنشاء IVR</b> — <code>/voip/ivrs</code></summary>

<div dir="rtl">

`POST /voip/ivrs`

صلاحية المفتاح: `sms.send` · البيئة التجريبية: لا

قائمة صوتية جديدة.

للتصميم المرئي يمكنك أيضًا استخدام اللوحة (`/voip/flows`).

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `name` | body | `string` | نعم | الاسم (≤۸۰). |
| `tree` | body | `object` | نعم | شجرة القائمة: رسالة الترحيب والخيارات (المفاتيح من ۰ إلى ۹) ووجهة كل منها. |

**مثال الطلب**

```json
{
  "name": "منوی اصلی",
  "tree": {
    "prompt": {
      "type": "tts",
      "text": "برای فروش یک و برای پشتیبانی دو را بزنید"
    },
    "options": {
      "1": {
        "type": "forward",
        "to": [
          "09121234567"
        ]
      },
      "2": {
        "type": "group",
        "id": "4"
      }
    }
  }
}
```

**مثال الاستجابة**

```json
{
  "id": "6",
  "name": "منوی اصلی"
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


<a id="voip-ivr-update"></a>
<details>
<summary><code>PUT</code> <b>تعديل IVR</b> — <code>/voip/ivrs/{id}</code></summary>

<div dir="rtl">

`PUT /voip/ivrs/{id}`

صلاحية المفتاح: `sms.send` · البيئة التجريبية: لا

يعيد كتابة IVR.

استجابة بلا متن (۲۰۴).

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف IVR. |
| `name` | body | `string` | نعم | الاسم (≤۸۰). |
| `tree` | body | `object` | نعم | شجرة القائمة: رسالة الترحيب والخيارات (المفاتيح من ۰ إلى ۹) ووجهة كل منها. |

**معاملات المسار**

```json
{
  "id": "6"
}
```

**مثال الطلب**

```json
{
  "name": "منوی اصلی",
  "tree": {
    "prompt": {
      "type": "tts",
      "text": "برای فروش یک و برای پشتیبانی دو را بزنید"
    },
    "options": {
      "1": {
        "type": "forward",
        "to": [
          "09121234567"
        ]
      },
      "2": {
        "type": "group",
        "id": "4"
      }
    }
  }
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 400 | `validation_error` | المدخلات غير صالحة (التفاصيل في الاستجابة). |
| 404 | `not_found` | لم يُعثر على IVR أو أنه لا يخصك. |

</div>
</details>


<a id="voip-ivr-delete"></a>
<details>
<summary><code>DELETE</code> <b>حذف IVR</b> — <code>/voip/ivrs/{id}</code></summary>

<div dir="rtl">

`DELETE /voip/ivrs/{id}`

صلاحية المفتاح: `sms.send` · البيئة التجريبية: لا

يحذف IVR.

استجابة بلا متن (۲۰۴).

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف IVR. |

**معاملات المسار**

```json
{
  "id": "6"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على IVR أو أنه لا يخصك. |
| 409 | `conflict` | IVR مستخدم في مسار. |

</div>
</details>


<a id="voip-tc-list"></a>
<details>
<summary><code>GET</code> <b>الشروط الزمنية</b> — <code>/voip/time-conditions</code></summary>

<div dir="rtl">

`GET /voip/time-conditions`

صلاحية المفتاح: `sms.read` · البيئة التجريبية: لا

قواعد تغيّر وجهة المكالمة بحسب الساعة والعطلات.

حتى ۵۰ شرطًا.

**مثال الاستجابة**

```json
[
  {
    "id": "2",
    "name": "ساعت اداری"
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


<a id="voip-tc-create"></a>
<details>
<summary><code>POST</code> <b>إنشاء شرط زمني</b> — <code>/voip/time-conditions</code></summary>

<div dir="rtl">

`POST /voip/time-conditions`

صلاحية المفتاح: `sms.send` · البيئة التجريبية: لا

شرط زمني جديد.

داخل ساعات العمل يُنفَّذ `matchDest` وخارجها (أو في العطلات) `elseDest`.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `name` | body | `string` | نعم | الاسم (≤۸۰). |
| `hours` | body | `object` | نعم | ساعات العمل الأسبوعية لكل يوم. |
| `holidays` | body | `object[]` | لا | العطلات (تواريخ). |
| `matchDest` | body | `object` | نعم | الوجهة في ساعات العمل. |
| `elseDest` | body | `object` | نعم | الوجهة خارج ساعات العمل أو في العطلات. |

**مثال الطلب**

```json
{
  "name": "ساعت اداری",
  "hours": {
    "sat": [
      [
        "08:00",
        "17:00"
      ]
    ]
  },
  "holidays": [],
  "matchDest": {
    "type": "group",
    "id": "4"
  },
  "elseDest": {
    "type": "voicemail"
  }
}
```

**مثال الاستجابة**

```json
{
  "id": "2",
  "name": "ساعت اداری"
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


<a id="voip-tc-update"></a>
<details>
<summary><code>PUT</code> <b>تعديل شرط زمني</b> — <code>/voip/time-conditions/{id}</code></summary>

<div dir="rtl">

`PUT /voip/time-conditions/{id}`

صلاحية المفتاح: `sms.send` · البيئة التجريبية: لا

يعيد كتابة الشرط.

استجابة بلا متن (۲۰۴).

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف الشرط. |
| `name` | body | `string` | نعم | الاسم (≤۸۰). |
| `hours` | body | `object` | نعم | ساعات العمل الأسبوعية لكل يوم. |
| `holidays` | body | `object[]` | لا | العطلات (تواريخ). |
| `matchDest` | body | `object` | نعم | الوجهة في ساعات العمل. |
| `elseDest` | body | `object` | نعم | الوجهة خارج ساعات العمل أو في العطلات. |

**معاملات المسار**

```json
{
  "id": "2"
}
```

**مثال الطلب**

```json
{
  "name": "ساعت اداری",
  "hours": {
    "sat": [
      [
        "08:00",
        "17:00"
      ]
    ]
  },
  "holidays": [],
  "matchDest": {
    "type": "group",
    "id": "4"
  },
  "elseDest": {
    "type": "voicemail"
  }
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 400 | `validation_error` | المدخلات غير صالحة (التفاصيل في الاستجابة). |
| 404 | `not_found` | لم يُعثر على الشرط أو أنه لا يخصك. |

</div>
</details>


<a id="voip-tc-delete"></a>
<details>
<summary><code>DELETE</code> <b>حذف شرط زمني</b> — <code>/voip/time-conditions/{id}</code></summary>

<div dir="rtl">

`DELETE /voip/time-conditions/{id}`

صلاحية المفتاح: `sms.send` · البيئة التجريبية: لا

يحذف الشرط.

استجابة بلا متن (۲۰۴).

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف الشرط. |

**معاملات المسار**

```json
{
  "id": "2"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على الشرط أو أنه لا يخصك. |

</div>
</details>


<a id="voip-ext-list"></a>
<details>
<summary><code>GET</code> <b>الأرقام الداخلية</b> — <code>/voip/extensions</code></summary>

<div dir="rtl">

`GET /voip/extensions`

صلاحية المفتاح: `sms.read` · البيئة التجريبية: لا

تحويلات مقسم الهاتف (حتى ۱۰۰).

يمكن للمتصل اختيار التحويلة في IVR أو في التحقق الصوتي.

**مثال الاستجابة**

```json
[
  {
    "id": "4",
    "number": "101",
    "name": "فروش"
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


<a id="voip-ext-create"></a>
<details>
<summary><code>POST</code> <b>إنشاء تحويلة</b> — <code>/voip/extensions</code></summary>

<div dir="rtl">

`POST /voip/extensions`

صلاحية المفتاح: `sms.send` · البيئة التجريبية: لا

تحويلة جديدة.

رقم التحويلة فريد في حسابك.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `number` | body | `string` | نعم | رقم التحويلة (من ۲ إلى ۸ أرقام). |
| `name` | body | `string` | نعم | الاسم (≤۸۰). |
| `sipAccountId` | body | `string` | لا | الهاتف البرمجي الذي يرن. |
| `forwardTo` | body | `string[]` | لا | أرقام ترن في الوقت نفسه (بحد أقصى ۵). |
| `ringTimeoutSec` | body | `integer` | لا | مهلة الرنين (من ۵ إلى ۱۲۰). |

**مثال الطلب**

```json
{
  "number": "101",
  "name": "فروش",
  "sipAccountId": "2",
  "forwardTo": [
    "09121234567"
  ],
  "ringTimeoutSec": 25
}
```

**مثال الاستجابة**

```json
{
  "id": "4",
  "number": "101"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 400 | `validation_error` | المدخلات غير صالحة (التفاصيل في الاستجابة). |
| 409 | `conflict` | رقم التحويلة هذا موجود سابقًا. |

</div>
</details>


<a id="voip-ext-update"></a>
<details>
<summary><code>PUT</code> <b>تعديل تحويلة</b> — <code>/voip/extensions/{id}</code></summary>

<div dir="rtl">

`PUT /voip/extensions/{id}`

صلاحية المفتاح: `sms.send` · البيئة التجريبية: لا

يعيد كتابة التحويلة.

استجابة بلا متن (۲۰۴).

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف التحويلة. |
| `number` | body | `string` | نعم | رقم التحويلة (من ۲ إلى ۸ أرقام). |
| `name` | body | `string` | نعم | الاسم (≤۸۰). |
| `sipAccountId` | body | `string` | لا | الهاتف البرمجي الذي يرن. |
| `forwardTo` | body | `string[]` | لا | أرقام ترن في الوقت نفسه (بحد أقصى ۵). |
| `ringTimeoutSec` | body | `integer` | لا | مهلة الرنين (من ۵ إلى ۱۲۰). |

**معاملات المسار**

```json
{
  "id": "4"
}
```

**مثال الطلب**

```json
{
  "number": "101",
  "name": "فروش",
  "sipAccountId": "2",
  "forwardTo": [
    "09121234567"
  ],
  "ringTimeoutSec": 25
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 400 | `validation_error` | المدخلات غير صالحة (التفاصيل في الاستجابة). |
| 404 | `not_found` | لم يُعثر على التحويلة أو أنها لا تخصك. |

</div>
</details>


<a id="voip-ext-delete"></a>
<details>
<summary><code>DELETE</code> <b>حذف تحويلة</b> — <code>/voip/extensions/{id}</code></summary>

<div dir="rtl">

`DELETE /voip/extensions/{id}`

صلاحية المفتاح: `sms.send` · البيئة التجريبية: لا

يحذف التحويلة.

استجابة بلا متن (۲۰۴).

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف التحويلة. |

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
| 404 | `not_found` | لم يُعثر على التحويلة أو أنها لا تخصك. |

</div>
</details>
