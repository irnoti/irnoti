# VoIP: التقارير وقائمة الحظر

[← جميع الفئات](README.md) · [فارسی](../fa/voip-reports.md) · [English](../en/voip-reports.md) · **العربية** · [Türkçe](../tr/voip-reports.md) · [Русский](../ru/voip-reports.md)

<div dir="rtl">

انقر على أي عنصر لفتحه.

</div>

<a id="voip-rep-summary"></a>
<details>
<summary><code>GET</code> <b>ملخص المكالمات</b> — <code>/voip/reports/summary</code></summary>

<div dir="rtl">

`GET /voip/reports/summary`

صلاحية المفتاح: `sms.read` · البيئة التجريبية: لا

عدد المكالمات ومدتها خلال فترة.

تفصيل حسب الاتجاه والحالة ومجموع التكلفة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `from` | query | `string (ISO 8601)` | نعم | بداية الفترة. |
| `to` | query | `string (ISO 8601)` | نعم | نهاية الفترة. |

**معاملات الاستعلام**

```json
{
  "from": "2026-10-01T00:00:00Z",
  "to": "2026-10-30T00:00:00Z"
}
```

**مثال الاستجابة**

```json
{
  "total": 540,
  "answered": 410,
  "missed": 90,
  "failed": 40,
  "totalSeconds": 61200,
  "cost": "4200000"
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


<a id="voip-rep-calls"></a>
<details>
<summary><code>GET</code> <b>تقرير المكالمات</b> — <code>/voip/reports/calls</code></summary>

<div dir="rtl">

`GET /voip/reports/calls`

صلاحية المفتاح: `sms.read` · البيئة التجريبية: لا

تفاصيل كل مكالمة (CDR) مع التصفية.

للتقسيم إلى صفحات استخدم `before`.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `from` | query | `string (ISO 8601)` | نعم | بداية الفترة. |
| `to` | query | `string (ISO 8601)` | نعم | نهاية الفترة. |
| `direction` | query | `string` | لا | `in` أو `out` أو `int`. |
| `status` | query | `string` | لا | `ringing` أو `answered` أو `missed` أو `failed`. |
| `cause` | query | `string` | لا | سبب الإنهاء. |
| `region` | query | `string` | لا | المنطقة. |
| `q` | query | `string` | لا | جزء من الرقم. |
| `before` | query | `string` | لا | المعرّفات الأصغر فقط. |

**معاملات الاستعلام**

```json
{
  "from": "2026-10-01T00:00:00Z",
  "to": "2026-10-30T00:00:00Z"
}
```

**مثال الاستجابة**

```json
[
  {
    "id": "120",
    "direction": "out",
    "from": "02112345678",
    "to": "09121234567",
    "status": "answered",
    "durationSec": 62,
    "price": "1240",
    "startedAt": "2026-10-29T10:00:00.000Z"
  }
]
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 400 | `validation_error` | المدخلات غير صالحة (التفاصيل في الاستجابة). |

</div>
</details>


<a id="voip-rep-csv"></a>
<details>
<summary><code>GET</code> <b>تصدير المكالمات بصيغة CSV</b> — <code>/voip/reports/calls.csv</code></summary>

<div dir="rtl">

`GET /voip/reports/calls.csv`

صلاحية المفتاح: `sms.read` · البيئة التجريبية: لا

تقرير المكالمات نفسه على شكل ملف CSV.

الاستجابة `text/csv` ومرفق باسم `calls.csv`. الحد ۱۰ طلبات في الدقيقة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `from` | query | `string (ISO 8601)` | نعم | بداية الفترة. |
| `to` | query | `string (ISO 8601)` | نعم | نهاية الفترة. |
| `direction` | query | `string` | لا | `in` أو `out` أو `int`. |
| `status` | query | `string` | لا | `ringing` أو `answered` أو `missed` أو `failed`. |
| `cause` | query | `string` | لا | سبب الإنهاء. |
| `region` | query | `string` | لا | المنطقة. |
| `q` | query | `string` | لا | جزء من الرقم. |

**معاملات الاستعلام**

```json
{
  "from": "2026-10-01T00:00:00Z",
  "to": "2026-10-30T00:00:00Z"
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


<a id="voip-block-list"></a>
<details>
<summary><code>GET</code> <b>قائمة الحظر</b> — <code>/voip/blocklist</code></summary>

<div dir="rtl">

`GET /voip/blocklist`

صلاحية المفتاح: `sms.read` · البيئة التجريبية: لا

الأرقام التي تُرفض مكالماتها.

تشمل الأرقام المحظورة في حسابك والحظر العام.

**مثال الاستجابة**

```json
[
  {
    "id": "9",
    "number": "09120000000",
    "reason": "مزاحم"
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


<a id="voip-block-add"></a>
<details>
<summary><code>POST</code> <b>حظر رقم</b> — <code>/voip/blocklist</code></summary>

<div dir="rtl">

`POST /voip/blocklist`

صلاحية المفتاح: `sms.send` · البيئة التجريبية: لا

يضيف الرقم إلى قائمة الحظر.

تُرفض المكالمات الواردة من ذلك الرقم ويُمنع الاتصال الصادر إليه.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `number` | body | `string` | نعم | الرقم (من ۵ إلى ۲۰ رقمًا). |
| `reason` | body | `string` | لا | السبب (≤۱۲۰). |

**مثال الطلب**

```json
{
  "number": "09120000000",
  "reason": "مزاحم"
}
```

**مثال الاستجابة**

```json
{
  "id": "9",
  "number": "09120000000"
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


<a id="voip-block-remove"></a>
<details>
<summary><code>DELETE</code> <b>رفع الحظر</b> — <code>/voip/blocklist/{id}</code></summary>

<div dir="rtl">

`DELETE /voip/blocklist/{id}`

صلاحية المفتاح: `sms.send` · البيئة التجريبية: لا

يخرج الرقم من قائمة الحظر.

استجابة بلا متن (۲۰۴).

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف الحظر. |

**معاملات المسار**

```json
{
  "id": "9"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على العنصر أو أنه لا يخصك. |

</div>
</details>


<a id="voip-pricing-mine"></a>
<details>
<summary><code>GET</code> <b>تعرفة VoIP الخاصة بحسابي</b> — <code>/voip/pricing</code></summary>

<div dir="rtl">

`GET /voip/pricing`

صلاحية المفتاح: `sms.read` · البيئة التجريبية: لا

خطتك، والسعر الشهري للخادم، وحالة دفع خدمة VoIP.

المبالغ بالريال وعلى شكل سلاسل نصية. لمعرفة سعر دقيقة المكالمة استخدم `GET /voip/price`.

**مثال الاستجابة**

```json
{
  "plan": "standard",
  "monthlyFee": "1500000",
  "paidUntil": "2026-11-30T00:00:00.000Z",
  "status": "active"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |

</div>
</details>
