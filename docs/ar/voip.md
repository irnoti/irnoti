# المكالمات وVoIP

[← جميع الفئات](README.md) · [فارسی](../fa/voip.md) · [English](../en/voip.md) · **العربية** · [Türkçe](../tr/voip.md) · [Русский](../ru/voip.md)

<div dir="rtl">

انقر على أي عنصر لفتحه.

</div>

<a id="voip-quickstart"></a>
<details>
<summary>📘 <b>بداية سريعة للمكالمات عبر API</b></summary>

<div dir="rtl">

أجرِ المكالمات بنطاق الصلاحية `sms.send` واحصل على التقارير بـ `sms.read`.

```bash
curl -X POST https://api.irnoti.com/v1/voip/calls -H "Authorization: Bearer $API_KEY" -H "Content-Type: application/json" \
  -d '{"from":"09121234567","to":"02112345678"}'
```

ميزات أخرى تحت البادئة نفسها: مسارات الوارد (`/voip/routes`)، القائمة الصوتية (`/voip/ivrs`)، الشرط الزمني (`/voip/time-conditions`)، التحويلات الداخلية (`/voip/extensions`)، حملة المكالمات (`/voip/campaigns`)، المؤتمرات (`/voip/conferences`)، حساب SIP (`/voip/sip-accounts`)، التسجيلات (`/voip/recordings`)، لوحة المكالمة (`/voip/flows`) وقائمة الحظر (`/voip/blocklist`). لا يُسمح بتسجيل المحادثة إلا مع تأكيد إعلام الطرفين.

</div>
</details>


<a id="voip-price"></a>
<details>
<summary><code>GET</code> <b>تعرفة المكالمات</b> — <code>/voip/price</code></summary>

<div dir="rtl">

`GET /voip/price`

صلاحية المفتاح: `sms.read` · البيئة التجريبية: لا

سعر دقيقة المكالمة بالنسبة إليك.

المبلغ بالريال وعلى شكل سلسلة نصية.

**مثال الاستجابة**

```json
{
  "price": "1200"
}
```

</div>
</details>


<a id="voip-call"></a>
<details>
<summary><code>POST</code> <b>إجراء مكالمة (Click-to-Call)</b> — <code>/voip/calls</code></summary>

<div dir="rtl">

`POST /voip/calls`

صلاحية المفتاح: `sms.send` · البيئة التجريبية: لا

يتصل أولًا بـ `from`، وبعد الرد يوصله بـ `to`.

لا يُسمح بتسجيل المكالمة إلا مع `recordConsent: true` (يُعلم النظام الطرفين). الحد ۲۰ طلبًا في الدقيقة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `from` | body | `string` | نعم | الرقم الأول (من ۱۰ إلى ۱۵ رقمًا). |
| `to` | body | `string` | نعم | رقم الوجهة. |
| `callerId` | body | `string` | لا | الرقم المعروض من خطوطك. |
| `projectId` | body | `string` | لا | المشروع. |
| `record` | body | `boolean` | لا | تسجيل المكالمة. |
| `recordConsent` | body | `boolean` | لا | تأكيد إعلام الطرفين بالتسجيل؛ إلزامي مع `record`. |

**مثال الطلب**

```json
{
  "from": "09121234567",
  "to": "02112345678"
}
```

**مثال الاستجابة**

```json
{
  "id": "501",
  "status": "ringing"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 400 | `validation_error` | `record` دون `recordConsent`. |
| 402 | `insufficient_balance` | الرصيد غير كافٍ. |

</div>
</details>


<a id="voip-calls"></a>
<details>
<summary><code>GET</code> <b>سجل المكالمات</b> — <code>/voip/calls</code></summary>

<div dir="rtl">

`GET /voip/calls`

صلاحية المفتاح: `sms.read` · البيئة التجريبية: لا

المكالمات المسجَّلة، مع تصفية بالمشروع.

التقارير المجمَّعة في `/voip/reports/summary` و`/voip/reports/calls` وتصدير CSV في `/voip/reports/calls.csv`.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `projectId` | query | `string` | لا | مشروع واحد فقط. |

**مثال الاستجابة**

```json
{
  "items": [
    {
      "id": "501",
      "status": "answered",
      "durationSec": 62
    }
  ]
}
```

</div>
</details>


<a id="voip-otp"></a>
<details>
<summary><code>POST</code> <b>رمز التحقق الصوتي</b> — <code>/voip/otp</code></summary>

<div dir="rtl">

`POST /voip/otp`

صلاحية المفتاح: `sms.send` · البيئة التجريبية: لا

يقرأ رمز التحقق عبر مكالمة هاتفية (`201`).

مناسب للمستخدمين الذين لا يستقبلون الرسائل القصيرة. الحد ۱۰ طلبات في الدقيقة.

**مثال الطلب**

```json
{
  "to": "09121234567"
}
```

**مثال الاستجابة**

```json
{
  "id": "510",
  "status": "queued"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 402 | `insufficient_balance` | الرصيد غير كافٍ. |

</div>
</details>


<a id="voip-live"></a>
<details>
<summary><code>GET</code> <b>المكالمات المباشرة</b> — <code>/voip/live</code></summary>

<div dir="rtl">

`GET /voip/live`

صلاحية المفتاح: `sms.read` · البيئة التجريبية: لا

المكالمات الجارية.

لكل مكالمة مباشرة يمكنك استدعاء `POST /voip/calls/{id}/hangup` أو `/hold` أو `/transfer` أو `/spy` (نطاق الصلاحية `sms.send`).

**مثال الاستجابة**

```json
{
  "items": [
    {
      "id": "501",
      "from": "0912…",
      "to": "021…",
      "startedAt": "2026-10-27T10:00:00.000Z"
    }
  ]
}
```

</div>
</details>
