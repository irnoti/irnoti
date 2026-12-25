# التحقق من الهوية ورمز المرة الواحدة

[← جميع الفئات](README.md) · [فارسی](../fa/verify.md) · [English](../en/verify.md) · **العربية** · [Türkçe](../tr/verify.md) · [Русский](../ru/verify.md)

<div dir="rtl">

انقر على أي عنصر لفتحه.

</div>

<a id="verify-quickstart"></a>
<details>
<summary>📘 <b>بداية سريعة للتحقق من الرقم ورمز المرة الواحدة</b></summary>

<div dir="rtl">

تنشئ خدمة التحقق الرمز وترسله وتتحقق منه وتطبّق حد المحاولات؛ وأنت تحصل على النتيجة فقط.

## التدفق
1. `POST /verify/sessions` مع `to` (الجوال) و`callbackUrl` عند الحاجة.
2. يُدخل المستخدم الرمز في صفحة التحقق الخاصة بعلامتك التجارية (`link` في الاستجابة)، أو يكتفي بفتح الرابط مع `mode: "link"`.
3. تصل النتيجة عبر ويب هوك إلى `callbackUrl`، أو تُقرأ عبر `GET /verify/sessions/{id}`.

```bash
curl -X POST https://api.irnoti.com/v1/verify/sessions -H "Authorization: Bearer $API_KEY" -H "Content-Type: application/json" \
  -d '{"to":"09121234567","mode":"code","length":6,"ttlSec":300,"clientRef":"login-8841"}'
```

## الاختبار دون هاتف
مع مفتاح sandbox لا تُرسل رسالة قصيرة ويرد `code` في استجابة إنشاء الجلسة.

## الأمان
بعد تجاوز العدد المسموح من المحاولات الخاطئة تصبح الجلسة `locked`؛ ويكون رقم الوجهة مقنَّعًا في الاستجابات. نطاقات الصلاحية: `verify.send` (الإنشاء/الإلغاء) و`verify.read` (القراءة).

</div>
</details>


<a id="verify-info"></a>
<details>
<summary><code>GET</code> <b>سعر كل عملية تحقق</b> — <code>/verify/info</code></summary>

<div dir="rtl">

`GET /verify/info`

صلاحية المفتاح: `verify.read` · البيئة التجريبية: لا

تكلفة كل جلسة تحقق بالريال.

السعر (بالريال، سلسلة نصية) الذي يُخصم من رصيدك عن كل جلسة ناجحة.

**مثال الاستجابة**

```json
{
  "price": "1500"
}
```

</div>
</details>


<a id="verify-create"></a>
<details>
<summary><code>POST</code> <b>بدء جلسة تحقق</b> — <code>/verify/sessions</code></summary>

<div dir="rtl">

`POST /verify/sessions`

صلاحية المفتاح: `verify.send` · البيئة التجريبية: نعم

يرسل رمز المرة الواحدة أو رابط التحقق إلى الجوال أو البوت أو الإشعار الفوري (push).

قدّم واحدًا فقط من `to` (الجوال) أو `bot`. مفتاح sandbox لا يرسل رسالة قصيرة ويعيد `code` نفسه في الاستجابة لتختبر دون هاتف. `mode`: `code` (رمز) أو `link` (رابط) أو `both`. الحد ۳۰۰ طلب في الدقيقة. احصل على النتيجة من `callbackUrl` (ويب هوك) أو `GET /verify/sessions/{id}`.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `to` | body | `string` | لا | جوال الوجهة. |
| `bot` | body | `{id, ref}` | لا | الوجهة عبر بوت تطبيق المراسلة. |
| `lineId` | body | `string` | لا | معرّف خط الإرسال، أو `sandbox`. |
| `push` | body | `{appId, fallbackSms?}` | لا | الإرسال كإشعار فوري مع الرجوع إلى الرسالة القصيرة؛ يتطلب `to`. |
| `mode` | body | `'code' \| 'link' \| 'both'` | لا | طريقة التحقق. |
| `length` | body | `integer` | لا | طول الرمز، من ۴ إلى ۸. |
| `ttlSec` | body | `integer` | لا | صلاحية الجلسة بالثواني، من ۶۰ إلى ۱۸۰۰. |
| `maxAttempts` | body | `integer` | لا | أقصى عدد للمحاولات، من ۳ إلى ۱۰. |
| `redirectUrl` | body | `string` | لا | عنوان عودة المستخدم بعد التحقق. |
| `callbackUrl` | body | `string` | لا | عنوان ويب هوك النتيجة. |
| `clientRef` | body | `string` | لا | معرّف من اختيارك (بحد أقصى ۱۰۰ محرف). |
| `brandName` | body | `string` | لا | اسم العلامة التجارية في الصفحة والرسالة. |
| `brandColor` | body | `string` | لا | لون العلامة التجارية، مثل `#FF3300`. |

**مثال الطلب**

```json
{
  "to": "09121234567",
  "mode": "code",
  "length": 6,
  "ttlSec": 300,
  "clientRef": "login-8841"
}
```

**مثال الاستجابة**

```json
{
  "id": "312",
  "token": "vt_x9…",
  "link": "https://irnoti.com/v/vt_x9…",
  "status": "pending",
  "channel": "sms",
  "to": "0912***4567",
  "mode": "code",
  "expiresAt": "2026-10-27T10:05:00.000Z"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 400 | `validation_error` | لم يُقدَّم أي من `to`/`bot` أو قُدِّم كلاهما. |
| 402 | `insufficient_balance` | الرصيد غير كافٍ. |
| 429 | `rate_limited` | عدد الطلبات أو الإرسالات إلى هذه الوجهة كبير. |

</div>
</details>


<a id="verify-list"></a>
<details>
<summary><code>GET</code> <b>قائمة جلسات التحقق</b> — <code>/verify/sessions</code></summary>

<div dir="rtl">

`GET /verify/sessions`

صلاحية المفتاح: `verify.read` · البيئة التجريبية: لا

الجلسات الأخيرة مع تقسيم إلى صفحات يعتمد على المعرّف.

للصفحة التالية اضبط `before` على `id` آخر عنصر.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `take` | query | `integer` | لا | العدد. |
| `before` | query | `string` | لا | الجلسات الأقدم من هذا المعرّف فقط. |

**معاملات الاستعلام**

```json
{
  "take": 20
}
```

**مثال الاستجابة**

```json
{
  "items": [
    {
      "id": "312",
      "status": "verified",
      "channel": "sms",
      "to": "0912***4567",
      "attempts": 1,
      "clientRef": "login-8841",
      "price": "1500"
    }
  ]
}
```

</div>
</details>


<a id="verify-get"></a>
<details>
<summary><code>GET</code> <b>حالة جلسة</b> — <code>/verify/sessions/{id}</code></summary>

<div dir="rtl">

`GET /verify/sessions/{id}`

صلاحية المفتاح: `verify.read` · البيئة التجريبية: لا

الحالة: `pending` أو `verified` أو `expired` أو `locked` أو `canceled`.

تشمل عدد المحاولات وإعادة الإرسال ووقت انتهاء الصلاحية ووقت التحقق.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف الجلسة. |

**معاملات المسار**

```json
{
  "id": "312"
}
```

**مثال الاستجابة**

```json
{
  "id": "312",
  "status": "verified",
  "verifiedAt": "2026-10-27T10:01:12.000Z"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 404 | `not_found` | لم يُعثر على الجلسة. |

</div>
</details>


<a id="verify-cancel"></a>
<details>
<summary><code>POST</code> <b>إلغاء جلسة</b> — <code>/verify/sessions/{id}/cancel</code></summary>

<div dir="rtl">

`POST /verify/sessions/{id}/cancel`

صلاحية المفتاح: `verify.send` · البيئة التجريبية: لا

يلغي الجلسة المنتظرة (`204`).

لا يمكن إلغاء إلا الجلسة `pending`، وإلا ۴۰۴.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف الجلسة. |

**معاملات المسار**

```json
{
  "id": "312"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 404 | `not_found` | لم يُعثر على الجلسة أو لم تعد قيد الانتظار. |

</div>
</details>


<a id="verify-stats"></a>
<details>
<summary><code>GET</code> <b>إحصاءات التحقق</b> — <code>/verify/stats</code></summary>

<div dir="rtl">

`GET /verify/stats`

صلاحية المفتاح: `verify.read` · البيئة التجريبية: لا

العدد الإجمالي والناجح والملغى والمقفل ونسبة النجاح.

`rate` النسبة المئوية للجلسات الناجحة.

**مثال الاستجابة**

```json
{
  "total": 200,
  "verified": 170,
  "canceled": 10,
  "locked": 5,
  "rate": 85
}
```

</div>
</details>


<a id="verify-public-info"></a>
<details>
<summary><code>GET</code> <b>معلومات صفحة التحقق</b> — <code>/verify/{token}</code></summary>

<div dir="rtl">

`GET /verify/{token}`

البيئة التجريبية: لا

معلومات العرض لجلسة تحقق للصفحة العامة (دون مفتاح).

الرمز المميز موجود في الرابط الذي تعطيه للمستخدم. تعود البيانات العامة فقط (العلامة التجارية، اللون، طريقة التحقق، وقت انتهاء الصلاحية).

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `token` | path | `string` | نعم | رمز الجلسة (token). |

**معاملات المسار**

```json
{
  "token": "vt_abc123"
}
```

**مثال الاستجابة**

```json
{
  "status": "pending",
  "mode": "code",
  "brandName": "فروشگاه نمونه",
  "brandColor": "#FF3300",
  "expiresAt": "2026-10-30T10:25:00.000Z"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 404 | `not_found` | لم يُعثر على الجلسة أو أنها لا تخصك. |

</div>
</details>


<a id="verify-public-confirm"></a>
<details>
<summary><code>POST</code> <b>تأكيد الجلسة مع المستخدم</b> — <code>/verify/{token}/confirm</code></summary>

<div dir="rtl">

`POST /verify/{token}/confirm`

البيئة التجريبية: لا

يسجّل الرمز (في وضع الرمز) أو التأكيد بالرابط.

دون مفتاح ويُستدعى من صفحة التحقق. بعد تجاوز المحاولات المسموحة تُقفل الجلسة. تعود في الاستجابة `status` و`redirect` إن كان مضبوطًا.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `token` | path | `string` | نعم | رمز الجلسة (token). |
| `code` | body | `string` | لا | رمز من ۴ إلى ۸ أرقام (في وضع الرمز). |

**معاملات المسار**

```json
{
  "token": "vt_abc123"
}
```

**مثال الطلب**

```json
{
  "code": "123456"
}
```

**مثال الاستجابة**

```json
{
  "status": "verified",
  "redirect": "https://shop.example.com/verified"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 400 | `invalid_code` | الرمز خاطئ. |
| 404 | `not_found` | لم يُعثر على الجلسة أو أنها لا تخصك. |
| 429 | `rate_limited` | عدد الطلبات تجاوز الحد المسموح؛ أعد المحاولة بعد المدة `Retry-After`. |

</div>
</details>


<a id="verify-public-resend"></a>
<details>
<summary><code>POST</code> <b>إعادة إرسال الرمز</b> — <code>/verify/{token}/resend</code></summary>

<div dir="rtl">

`POST /verify/{token}/resend`

البيئة التجريبية: لا

يرسل الرمز مرة أخرى.

عدد إعادة الإرسال والفاصل بينها محدودان؛ وعند التجاوز تحصل على الخطأ ۴۲۹.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `token` | path | `string` | نعم | رمز الجلسة (token). |

**معاملات المسار**

```json
{
  "token": "vt_abc123"
}
```

**مثال الاستجابة**

```json
{
  "status": "pending",
  "resentAt": "2026-10-30T10:21:00.000Z"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 404 | `not_found` | لم يُعثر على الجلسة أو أنها لا تخصك. |
| 429 | `rate_limited` | عدد الطلبات تجاوز الحد المسموح؛ أعد المحاولة بعد المدة `Retry-After`. |

</div>
</details>
