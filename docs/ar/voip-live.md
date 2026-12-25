# VoIP: المكالمات المباشرة والمؤتمرات

[← جميع الفئات](README.md) · [فارسی](../fa/voip-live.md) · [English](../en/voip-live.md) · **العربية** · [Türkçe](../tr/voip-live.md) · [Русский](../ru/voip-live.md)

<div dir="rtl">

انقر على أي عنصر لفتحه.

</div>

<a id="voip-hangup"></a>
<details>
<summary><code>POST</code> <b>إنهاء المكالمة</b> — <code>/voip/calls/{id}/hangup</code></summary>

<div dir="rtl">

`POST /voip/calls/{id}/hangup`

صلاحية المفتاح: `sms.send` · البيئة التجريبية: لا

ينهي المكالمة الجارية.

استجابة بلا متن (۲۰۴). احصل على المعرّف من `GET /voip/live`.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف المكالمة. |

**معاملات المسار**

```json
{
  "id": "120"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على المكالمة أو أنها لا تخصك. |

</div>
</details>


<a id="voip-hold"></a>
<details>
<summary><code>POST</code> <b>تعليق المكالمة</b> — <code>/voip/calls/{id}/hold</code></summary>

<div dir="rtl">

`POST /voip/calls/{id}/hold`

صلاحية المفتاح: `sms.send` · البيئة التجريبية: لا

يضع المكالمة على الانتظار أو يستأنفها.

استجابة بلا متن (۲۰۴).

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف المكالمة. |
| `on` | body | `boolean` | لا | `true` (الافتراضي) للتعليق، و`false` للاستئناف. |

**معاملات المسار**

```json
{
  "id": "120"
}
```

**مثال الطلب**

```json
{
  "on": true
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على المكالمة أو أنها لا تخصك. |

</div>
</details>


<a id="voip-transfer"></a>
<details>
<summary><code>POST</code> <b>تحويل المكالمة</b> — <code>/voip/calls/{id}/transfer</code></summary>

<div dir="rtl">

`POST /voip/calls/{id}/transfer`

صلاحية المفتاح: `sms.send` · البيئة التجريبية: لا

يحوّل المكالمة إلى رقم أو تحويلة أخرى.

استجابة بلا متن (۲۰۴).

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف المكالمة. |
| `to` | body | `string` | نعم | الوجهة (رقم أو تحويلة). |

**معاملات المسار**

```json
{
  "id": "120"
}
```

**مثال الطلب**

```json
{
  "to": "102"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على المكالمة أو أنها لا تخصك. |

</div>
</details>


<a id="voip-spy"></a>
<details>
<summary><code>POST</code> <b>تنصّت المشرف</b> — <code>/voip/calls/{id}/spy</code></summary>

<div dir="rtl">

`POST /voip/calls/{id}/spy`

صلاحية المفتاح: `sms.send` · البيئة التجريبية: لا

يصل مشرفًا بالمكالمة.

`mode`: `listen` استماع فقط، `whisper` تحدث مع الموظف فقط، `barge` الدخول في المحادثة. يُسجَّل ذلك. الحد ۱۰ في الدقيقة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف المكالمة. |
| `supervisor` | body | `string` | نعم | رقم المشرف. |
| `mode` | body | `string` | لا | `listen` (الافتراضي) أو `whisper` أو `barge`. |

**معاملات المسار**

```json
{
  "id": "120"
}
```

**مثال الطلب**

```json
{
  "supervisor": "09121234567",
  "mode": "listen"
}
```

**مثال الاستجابة**

```json
{
  "ok": true
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على المكالمة أو أنها لا تخصك. |
| 429 | `rate_limited` | عدد الطلبات تجاوز الحد المسموح؛ أعد المحاولة بعد المدة `Retry-After`. |

</div>
</details>


<a id="voip-conf-list"></a>
<details>
<summary><code>GET</code> <b>المؤتمرات</b> — <code>/voip/conferences</code></summary>

<div dir="rtl">

`GET /voip/conferences`

صلاحية المفتاح: `sms.read` · البيئة التجريبية: لا

المؤتمرات النشطة والحديثة.

يعود لكل منها المشاركون الحاليون.

**مثال الاستجابة**

```json
[
  {
    "id": "3",
    "name": "جلسه هفتگی",
    "status": "active",
    "participants": 3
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


<a id="voip-conf-create"></a>
<details>
<summary><code>POST</code> <b>إنشاء مؤتمر</b> — <code>/voip/conferences</code></summary>

<div dir="rtl">

`POST /voip/conferences`

صلاحية المفتاح: `sms.send` · البيئة التجريبية: لا

ينشئ غرفة مؤتمر ويتصل بالمشاركين.

حتى ۲۰ مشاركًا. التكلفة وفق تعرفة المكالمة لكل مشارك. الحد ۱۰ في الدقيقة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `name` | body | `string` | نعم | الاسم. |
| `participants` | body | `string[]` | لا | الأرقام (بحد أقصى ۲۰). |
| `callerId` | body | `string` | لا | الرقم المعروض. |

**مثال الطلب**

```json
{
  "name": "جلسه هفتگی",
  "participants": [
    "09121234567",
    "09351234567"
  ]
}
```

**مثال الاستجابة**

```json
{
  "id": "3",
  "name": "جلسه هفتگی",
  "status": "active"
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


<a id="voip-conf-add"></a>
<details>
<summary><code>POST</code> <b>إضافة مشارك</b> — <code>/voip/conferences/{id}/participants</code></summary>

<div dir="rtl">

`POST /voip/conferences/{id}/participants`

صلاحية المفتاح: `sms.send` · البيئة التجريبية: لا

يدعو شخصًا آخر إلى المؤتمر.

الحد ۳۰ في الدقيقة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف المؤتمر. |
| `number` | body | `string` | نعم | الرقم. |
| `callerId` | body | `string` | لا | الرقم المعروض. |

**معاملات المسار**

```json
{
  "id": "3"
}
```

**مثال الطلب**

```json
{
  "number": "09351234567"
}
```

**مثال الاستجابة**

```json
{
  "ok": true
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على المؤتمر أو أنه لا يخصك. |
| 402 | `insufficient_balance` | الرصيد غير كافٍ. |
| 429 | `rate_limited` | عدد الطلبات تجاوز الحد المسموح؛ أعد المحاولة بعد المدة `Retry-After`. |

</div>
</details>


<a id="voip-conf-end"></a>
<details>
<summary><code>POST</code> <b>إنهاء المؤتمر</b> — <code>/voip/conferences/{id}/end</code></summary>

<div dir="rtl">

`POST /voip/conferences/{id}/end`

صلاحية المفتاح: `sms.send` · البيئة التجريبية: لا

يغلق المؤتمر ويفصل الجميع.

تتضمن الاستجابة ملخص المدة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف المؤتمر. |

**معاملات المسار**

```json
{
  "id": "3"
}
```

**مثال الاستجابة**

```json
{
  "id": "3",
  "status": "ended"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على المؤتمر أو أنه لا يخصك. |

</div>
</details>
