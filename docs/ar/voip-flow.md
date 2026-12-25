# VoIP: لوحة تصميم مسار المكالمة

[← جميع الفئات](README.md) · [فارسی](../fa/voip-flow.md) · [English](../en/voip-flow.md) · **العربية** · [Türkçe](../tr/voip-flow.md) · [Русский](../ru/voip-flow.md)

<div dir="rtl">

انقر على أي عنصر لفتحه.

</div>

<a id="voip-flow-list"></a>
<details>
<summary><code>GET</code> <b>لوحات مسار المكالمة</b> — <code>/voip/flows</code></summary>

<div dir="rtl">

`GET /voip/flows`

صلاحية المفتاح: `sms.read` · البيئة التجريبية: لا

اللوحة المحفوظة لكل رقم وحالة نشرها.

لكل رقم لوحة واحدة على الأكثر؛ المسودة والنسخة المنشورة منفصلتان.

**مثال الاستجابة**

```json
[
  {
    "numberId": "9",
    "name": "مسیر فروش",
    "published": true,
    "updatedAt": "2026-10-28T08:00:00.000Z"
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


<a id="voip-flow-get"></a>
<details>
<summary><code>GET</code> <b>لوحة رقم</b> — <code>/voip/flows/{numberId}</code></summary>

<div dir="rtl">

`GET /voip/flows/{numberId}`

صلاحية المفتاح: `sms.read` · البيئة التجريبية: لا

المخطط المحفوظ والحالة.

تتضمن `graph` المسودة.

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

**مثال الاستجابة**

```json
{
  "numberId": "9",
  "name": "مسیر فروش",
  "graph": {
    "nodes": [],
    "edges": []
  },
  "published": true
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على اللوحة أو أنها لا تخصك. |

</div>
</details>


<a id="voip-flow-save"></a>
<details>
<summary><code>PUT</code> <b>حفظ مسودة اللوحة</b> — <code>/voip/flows/{numberId}</code></summary>

<div dir="rtl">

`PUT /voip/flows/{numberId}`

صلاحية المفتاح: `sms.send` · البيئة التجريبية: لا

يحفظ المخطط (دون نشره).

يُجرى تحقق بنيوي وتعود الأخطاء مع معرّف العقدة. الحد ۱۲۰ في الدقيقة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `numberId` | path | `string` | نعم | معرّف الرقم. |
| `graph` | body | `object` | نعم | مخطط اللوحة: `nodes` و`edges` (البنية في دليل «لوحة المكالمة»). |
| `name` | body | `string` | لا | الاسم (≤۸۰). |
| `recordConsent` | body | `boolean` | لا | تأكيد إعلام التسجيل (إذا وُجدت عقدة تسجيل). |

**معاملات المسار**

```json
{
  "numberId": "9"
}
```

**مثال الطلب**

```json
{
  "graph": {
    "nodes": [],
    "edges": []
  },
  "name": "مسیر فروش"
}
```

**مثال الاستجابة**

```json
{
  "numberId": "9",
  "saved": true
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


<a id="voip-flow-delete"></a>
<details>
<summary><code>DELETE</code> <b>حذف اللوحة</b> — <code>/voip/flows/{numberId}</code></summary>

<div dir="rtl">

`DELETE /voip/flows/{numberId}`

صلاحية المفتاح: `sms.send` · البيئة التجريبية: لا

يحذف اللوحة والنسخة المنشورة.

استجابة بلا متن (۲۰۴).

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
| 404 | `not_found` | لم يُعثر على اللوحة أو أنها لا تخصك. |

</div>
</details>


<a id="voip-flow-publish"></a>
<details>
<summary><code>POST</code> <b>نشر اللوحة</b> — <code>/voip/flows/{numberId}/publish</code></summary>

<div dir="rtl">

`POST /voip/flows/{numberId}/publish`

صلاحية المفتاح: `sms.send` · البيئة التجريبية: لا

يصرّف المخطط إلى المسار المباشر للرقم.

لا يُنشر إذا وُجدت أخطاء تحقق. الحد ۲۰ في الدقيقة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `numberId` | path | `string` | نعم | معرّف الرقم. |
| `recordConsent` | body | `boolean` | لا | تأكيد إعلام التسجيل. |

**معاملات المسار**

```json
{
  "numberId": "9"
}
```

**مثال الطلب**

```json
{
  "recordConsent": true
}
```

**مثال الاستجابة**

```json
{
  "numberId": "9",
  "published": true
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 400 | `validation_error` | المدخلات غير صالحة (التفاصيل في الاستجابة). |
| 404 | `not_found` | لم يُعثر على اللوحة أو أنها لا تخصك. |
| 429 | `rate_limited` | عدد الطلبات تجاوز الحد المسموح؛ أعد المحاولة بعد المدة `Retry-After`. |

</div>
</details>


<a id="voip-flow-unpublish"></a>
<details>
<summary><code>POST</code> <b>إلغاء النشر</b> — <code>/voip/flows/{numberId}/unpublish</code></summary>

<div dir="rtl">

`POST /voip/flows/{numberId}/unpublish`

صلاحية المفتاح: `sms.send` · البيئة التجريبية: لا

يزيل المسار المباشر وتبقى المسودة.

يُرد على المكالمات الواردة وفق الإعداد السابق للرقم.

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

**مثال الاستجابة**

```json
{
  "numberId": "9",
  "published": false
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على اللوحة أو أنها لا تخصك. |

</div>
</details>


<a id="voip-flow-import"></a>
<details>
<summary><code>POST</code> <b>استيراد المسار الحالي إلى اللوحة</b> — <code>/voip/flows/{numberId}/import</code></summary>

<div dir="rtl">

`POST /voip/flows/{numberId}/import`

صلاحية المفتاح: `sms.send` · البيئة التجريبية: لا

يحوّل المسار الحالي للرقم إلى مخطط.

لبدء التحرير المرئي انطلاقًا من الإعدادات القديمة. الحد ۲۰ في الدقيقة.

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

**مثال الاستجابة**

```json
{
  "numberId": "9",
  "graph": {
    "nodes": [],
    "edges": []
  }
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على الرقم أو أنه لا يخصك. |
| 429 | `rate_limited` | عدد الطلبات تجاوز الحد المسموح؛ أعد المحاولة بعد المدة `Retry-After`. |

</div>
</details>


<a id="voip-flow-simulate"></a>
<details>
<summary><code>POST</code> <b>محاكاة المكالمة على اللوحة</b> — <code>/voip/flows/{numberId}/simulate</code></summary>

<div dir="rtl">

`POST /voip/flows/{numberId}/simulate`

صلاحية المفتاح: `sms.read` · البيئة التجريبية: لا

تتتبّع مسار مكالمة افتراضية على المخطط.

دون إنشاء مكالمة حقيقية. `keys` هي المفاتيح المضغوطة، و`unanswered` هي العُقد التي لا تجيب، و`at` هو الوقت الافتراضي (لشرط التوقيت). الحد الأقصى ۱۲۰ في الدقيقة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `numberId` | path | `string` | نعم | معرّف الرقم. |
| `graph` | body | `object` | لا | مخطط تجريبي؛ وإذا لم يُرسَل تُستخدم المسودة المحفوظة. |
| `at` | body | `string (ISO 8601)` | لا | الوقت المفترض. |
| `keys` | body | `string[]` | لا | المفاتيح المضغوطة بالترتيب. |
| `unanswered` | body | `string[]` | لا | معرّفات العُقد غير المجيبة. |

**معاملات المسار**

```json
{
  "numberId": "9"
}
```

**مثال الطلب**

```json
{
  "keys": [
    "1"
  ],
  "at": "2026-11-01T09:00:00Z"
}
```

**مثال الاستجابة**

```json
{
  "steps": [
    {
      "node": "start"
    },
    {
      "node": "menu",
      "key": "1"
    },
    {
      "node": "ring-group"
    }
  ],
  "outcome": "answered"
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


<a id="voip-flow-check"></a>
<details>
<summary><code>POST</code> <b>التحقق من صحة المخطط</b> — <code>/voip/flows/check</code></summary>

<div dir="rtl">

`POST /voip/flows/check`

صلاحية المفتاح: `sms.read` · البيئة التجريبية: لا

يفحص المخطط دون حفظه.

الأخطاء والتحذيرات مع معرّف العقدة. الحد الأقصى ۱۲۰ في الدقيقة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `graph` | body | `object` | نعم | مخطط اللوحة: `nodes` و`edges` (البنية في دليل «لوحة المكالمة»). |
| `numberId` | body | `string` | لا | الرقم (لفحص موارده). |

**مثال الطلب**

```json
{
  "graph": {
    "nodes": [],
    "edges": []
  }
}
```

**مثال الاستجابة**

```json
{
  "ok": true,
  "errors": [],
  "warnings": []
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 429 | `rate_limited` | عدد الطلبات تجاوز الحد المسموح؛ أعد المحاولة بعد المدة `Retry-After`. |

</div>
</details>


<a id="voip-flow-layout"></a>
<details>
<summary><code>POST</code> <b>التنسيق التلقائي للمخطط</b> — <code>/voip/flows/layout</code></summary>

<div dir="rtl">

`POST /voip/flows/layout`

صلاحية المفتاح: `sms.read` · البيئة التجريبية: لا

يرتّب إحداثيات العُقد.

تتغير مواضع العُقد فقط. الحد الأقصى ۶۰ في الدقيقة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `graph` | body | `object` | نعم | مخطط اللوحة: `nodes` و`edges` (البنية في دليل «لوحة المكالمة»). |

**مثال الطلب**

```json
{
  "graph": {
    "nodes": [],
    "edges": []
  }
}
```

**مثال الاستجابة**

```json
{
  "graph": {
    "nodes": [],
    "edges": []
  }
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 429 | `rate_limited` | عدد الطلبات تجاوز الحد المسموح؛ أعد المحاولة بعد المدة `Retry-After`. |

</div>
</details>


<a id="voip-flow-ai"></a>
<details>
<summary><code>POST</code> <b>المسودة الذكية للوحة</b> — <code>/voip/flows/ai/draft</code></summary>

<div dir="rtl">

`POST /voip/flows/ai/draft`

صلاحية المفتاح: `sms.send` · البيئة التجريبية: لا

يقترح مخططًا انطلاقًا من وصف بالفارسية.

مثلًا «في ساعات العمل يُحوَّل الاتصال إلى الدعم، وبعدها رسالة صوتية». تُخصم التكلفة من رصيد الذكاء الاصطناعي؛ وله حد أقصى في الساعة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `prompt` | body | `string` | نعم | وصف المسار (من ۵ إلى بضعة آلاف من المحارف). |
| `graph` | body | `object` | لا | المخطط الحالي المراد تعديله. |

**مثال الطلب**

```json
{
  "prompt": "ساعت ۸ تا ۱۷ به پشتیبانی وصل شود، در غیر این صورت پیام صوتی"
}
```

**مثال الاستجابة**

```json
{
  "graph": {
    "nodes": [],
    "edges": []
  },
  "notes": []
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 400 | `validation_error` | المدخلات غير صالحة (التفاصيل في الاستجابة). |
| 402 | `insufficient_balance` | الرصيد غير كافٍ. |
| 429 | `rate_limited` | عدد الطلبات تجاوز الحد المسموح؛ أعد المحاولة بعد المدة `Retry-After`. |

</div>
</details>
