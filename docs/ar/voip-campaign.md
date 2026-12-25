# VoIP: حملة المكالمات والتحقق الصوتي

[← جميع الفئات](README.md) · [فارسی](../fa/voip-campaign.md) · [English](../en/voip-campaign.md) · **العربية** · [Türkçe](../tr/voip-campaign.md) · [Русский](../ru/voip-campaign.md)

<div dir="rtl">

انقر على أي عنصر لفتحه.

</div>

<a id="voip-camp-list"></a>
<details>
<summary><code>GET</code> <b>حملات المكالمات</b> — <code>/voip/campaigns</code></summary>

<div dir="rtl">

`GET /voip/campaigns`

صلاحية المفتاح: `sms.read` · البيئة التجريبية: لا

حملات بث الرسائل والاستبيان الهاتفي.

الحالة: مسودة، قيد التنفيذ، متوقفة، منتهية، ملغاة.

**مثال الاستجابة**

```json
[
  {
    "id": "5",
    "name": "یادآوری قسط",
    "kind": "broadcast",
    "status": "running"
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


<a id="voip-camp-create"></a>
<details>
<summary><code>POST</code> <b>إنشاء حملة مكالمات</b> — <code>/voip/campaigns</code></summary>

<div dir="rtl">

`POST /voip/campaigns`

صلاحية المفتاح: `sms.send` · البيئة التجريبية: لا

ينشئ حملة؛ تبدأ بـ `start`.

للاستبيان يجب تعريف خيار واحد على الأقل. الحد ۱۰ في الدقيقة. تُحجز التكلفة عند البدء.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `name` | body | `string` | نعم | الاسم (≤۱۲۰). |
| `kind` | body | `string` | نعم | `broadcast` (بث رسالة) أو `survey` (استبيان بالمفاتيح). |
| `script` | body | `object` | نعم | نص منطوق أو ملف صوتي؛ وللاستبيان الخيارات (`options`: مفتاح ← تسمية). |
| `numbers` | body | `string[]` | لا | الأرقام. |
| `contactGroupId` | body | `string` | لا | مجموعة من الدليل. يلزم `numbers` أو `contactGroupId`. |
| `callerId` | body | `string` | لا | الرقم المعروض. |
| `window` | body | `object` | لا | الفترة المسموح فيها بالاتصال (ساعات اليوم). |
| `concurrency` | body | `integer` | لا | المكالمات المتزامنة (الافتراضي ۳). |
| `cps` | body | `integer` | لا | مكالمات في الثانية (الافتراضي ۱). |
| `maxAttempts` | body | `integer` | لا | عدد المحاولات (الافتراضي ۲). |
| `retryDelayMin` | body | `integer` | لا | الفاصل بين إعادة المحاولات (بالدقائق، الافتراضي ۳۰). |

**مثال الطلب**

```json
{
  "name": "نظرسنجی رضایت",
  "kind": "survey",
  "script": {
    "text": "برای رضایت یک و برای نارضایتی دو را بزنید",
    "options": {
      "1": "راضی",
      "2": "ناراضی"
    }
  },
  "numbers": [
    "09121234567"
  ]
}
```

**مثال الاستجابة**

```json
{
  "id": "5",
  "status": "draft"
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


<a id="voip-camp-get"></a>
<details>
<summary><code>GET</code> <b>تفاصيل الحملة</b> — <code>/voip/campaigns/{id}</code></summary>

<div dir="rtl">

`GET /voip/campaigns/{id}`

صلاحية المفتاح: `sms.read` · البيئة التجريبية: لا

تقدم الحملة وعداداتها.

تتضمن الاستجابة أيضًا عدد الأهداف حسب الحالة (`pending`، `dialing`، `answered`، `noanswer`، `failed`، `skipped`).

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف الحملة. |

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
  "name": "نظرسنجی رضایت",
  "status": "running",
  "counts": {
    "pending": 10,
    "answered": 32,
    "noanswer": 5
  }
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


<a id="voip-camp-targets"></a>
<details>
<summary><code>GET</code> <b>مخاطبو الحملة</b> — <code>/voip/campaigns/{id}/targets</code></summary>

<div dir="rtl">

`GET /voip/campaigns/{id}/targets`

صلاحية المفتاح: `sms.read` · البيئة التجريبية: لا

حالة الاتصال بكل رقم.

تُصفَّى بـ `status` وتُقسَّم إلى صفحات بـ `before`.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف الحملة. |
| `status` | query | `string` | لا | حالة الهدف. |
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
    "id": "801",
    "number": "09121234567",
    "status": "answered",
    "dtmf": "1",
    "attempts": 1
  }
]
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على الحملة أو أنها لا تخصك. |

</div>
</details>


<a id="voip-camp-results"></a>
<details>
<summary><code>GET</code> <b>نتائج الحملة</b> — <code>/voip/campaigns/{id}/results</code></summary>

<div dir="rtl">

`GET /voip/campaigns/{id}/results`

صلاحية المفتاح: `sms.read` · البيئة التجريبية: لا

ملخص النتائج وتوزيع إجابات الاستبيان.

يعود لكل خيار عدد مرات اختياره.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف الحملة. |

**معاملات المسار**

```json
{
  "id": "5"
}
```

**مثال الاستجابة**

```json
{
  "answered": 32,
  "options": {
    "1": 20,
    "2": 12
  },
  "cost": "640000"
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


<a id="voip-camp-start"></a>
<details>
<summary><code>POST</code> <b>بدء الحملة</b> — <code>/voip/campaigns/{id}/start</code></summary>

<div dir="rtl">

`POST /voip/campaigns/{id}/start`

صلاحية المفتاح: `sms.send` · البيئة التجريبية: لا

يبدأ الحملة ويحجز التكلفة.

تعود الحالة الجديدة للحملة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف الحملة. |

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
  "status": "running"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على الحملة أو أنها لا تخصك. |
| 409 | `conflict` | حالة الحملة لا تسمح بهذا الإجراء. |
| 402 | `insufficient_balance` | الرصيد غير كافٍ. |

</div>
</details>


<a id="voip-camp-pause"></a>
<details>
<summary><code>POST</code> <b>إيقاف الحملة</b> — <code>/voip/campaigns/{id}/pause</code></summary>

<div dir="rtl">

`POST /voip/campaigns/{id}/pause`

صلاحية المفتاح: `sms.send` · البيئة التجريبية: لا

يوقف المكالمات الجديدة.

تعود الحالة الجديدة للحملة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف الحملة. |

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
  "status": "paused"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على الحملة أو أنها لا تخصك. |
| 409 | `conflict` | حالة الحملة لا تسمح بهذا الإجراء. |

</div>
</details>


<a id="voip-camp-cancel"></a>
<details>
<summary><code>POST</code> <b>إلغاء الحملة</b> — <code>/voip/campaigns/{id}/cancel</code></summary>

<div dir="rtl">

`POST /voip/campaigns/{id}/cancel`

صلاحية المفتاح: `sms.send` · البيئة التجريبية: لا

ينهي الحملة ويعيد التكلفة المتبقية.

تعود الحالة الجديدة للحملة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف الحملة. |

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
  "status": "cancelled"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على الحملة أو أنها لا تخصك. |
| 409 | `conflict` | حالة الحملة لا تسمح بهذا الإجراء. |

</div>
</details>


<a id="voice-confirm-create"></a>
<details>
<summary><code>POST</code> <b>التحقق الهاتفي</b> — <code>/voice-confirm</code></summary>

<div dir="rtl">

`POST /voice-confirm`

صلاحية المفتاح: `sms.send` · البيئة التجريبية: لا

يتصل بالمخاطب ليكتب رمزًا أو يختار خيارًا.

مناسب لتأكيد الدفع أو الطلب أو الهوية. احصل على النتيجة عبر `GET /voice-confirm/{id}`. الحد ۲۰ في الدقيقة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `to` | body | `string` | نعم | رقم المخاطب. |
| `mode` | body | `string` | نعم | `code` (يكتب المستخدم الرمز) أو `choice` (الاختيار بالمفاتيح). |
| `prompt` | body | `object` | نعم | رسالة البداية: نص منطوق أو ملف صوتي. |
| `code` | body | `string` | لا | وضع `code`: الأرقام (من ۳ إلى ۸) التي يجب على المستخدم إدخالها. |
| `options` | body | `object` | لا | وضع `choice`: مفتاح ← تسمية (من ۲ إلى ۹ خيارات). |
| `transfers` | body | `object` | لا | وضع `choice`: مفتاح ← تحويلة للوصل بها. |

**مثال الطلب**

```json
{
  "to": "09121234567",
  "mode": "choice",
  "prompt": {
    "text": "سفارش شما را تأیید می‌کنید؟ یک برای بله و دو برای خیر"
  },
  "options": {
    "1": "بله",
    "2": "خیر"
  }
}
```

**مثال الاستجابة**

```json
{
  "id": "17",
  "status": "calling"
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


<a id="voice-confirm-list"></a>
<details>
<summary><code>GET</code> <b>قائمة عمليات التحقق الهاتفي</b> — <code>/voice-confirm</code></summary>

<div dir="rtl">

`GET /voice-confirm`

صلاحية المفتاح: `sms.read` · البيئة التجريبية: لا

عمليات التحقق الحديثة وحالتها.

الحالة: `calling`، `confirmed`، `rejected`، `no_answer`، `failed`.

**مثال الاستجابة**

```json
[
  {
    "id": "17",
    "to": "09121234567",
    "status": "confirmed",
    "answer": "1"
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


<a id="voice-confirm-get"></a>
<details>
<summary><code>GET</code> <b>نتيجة التحقق الهاتفي</b> — <code>/voice-confirm/{id}</code></summary>

<div dir="rtl">

`GET /voice-confirm/{id}`

صلاحية المفتاح: `sms.read` · البيئة التجريبية: لا

الحالة وإجابة المخاطب.

في وضع `code` تكون النتيجة تأكيدًا أو رفضًا فقط، لا الرمز المُدخَل.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف التحقق. |

**معاملات المسار**

```json
{
  "id": "17"
}
```

**مثال الاستجابة**

```json
{
  "id": "17",
  "status": "confirmed",
  "answer": "1"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على التحقق أو أنه لا يخصك. |

</div>
</details>


<a id="voip-otp-voices"></a>
<details>
<summary><code>GET</code> <b>أصوات رمز التحقق الصوتي</b> — <code>/voip/otp-voices</code></summary>

<div dir="rtl">

`GET /voip/otp-voices`

صلاحية المفتاح: `sms.read` · البيئة التجريبية: لا

قائمة الأصوات الجاهزة لخدمة OTP الصوتي.

مرّر قيمة `code` في الحقل `voice` للمسار `POST /voip/otp`؛ وبدونها يُستخدم الصوت الافتراضي.

**مثال الاستجابة**

```json
[
  {
    "code": "fa-female",
    "nameFa": "فارسی - خانم",
    "description": null,
    "isDefault": true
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
