# تماس و VoIP

[← همهٔ دسته‌ها](README.md) · **فارسی** · [English](../en/voip.md) · [العربية](../ar/voip.md) · [Türkçe](../tr/voip.md) · [Русский](../ru/voip.md)

<div dir="rtl">

روی هر مورد بزنید تا باز شود.

</div>

<a id="voip-quickstart"></a>
<details>
<summary>📘 <b>شروع سریع تماس با API</b></summary>

<div dir="rtl">

با دامنه `sms.send` تماس برقرار و با `sms.read` گزارش بگیرید.

```bash
curl -X POST https://api.irnoti.com/v1/voip/calls -H "Authorization: Bearer $API_KEY" -H "Content-Type: application/json" \
  -d '{"from":"09121234567","to":"02112345678"}'
```

امکانات دیگر در همین پیشوند: مسیرهای ورودی (`/voip/routes`)، منوی صوتی (`/voip/ivrs`)، شرط زمانی (`/voip/time-conditions`)، داخلی‌ها (`/voip/extensions`)، کمپین تماس (`/voip/campaigns`)، کنفرانس (`/voip/conferences`)، حساب SIP (`/voip/sip-accounts`)، ضبط‌ها (`/voip/recordings`)، بوم تماس (`/voip/flows`) و فهرست مسدود (`/voip/blocklist`). ضبط مکالمه فقط با تأیید اطلاع‌رسانی به طرفین مجاز است.

</div>
</details>


<a id="voip-price"></a>
<details>
<summary><code>GET</code> <b>تعرفه تماس</b> — <code>/voip/price</code></summary>

<div dir="rtl">

`GET /voip/price`

دامنهٔ کلید: `sms.read` · سندباکس: خیر

قیمت هر دقیقه تماس برای شما.

مبلغ به ریال و رشته است.

**نمونهٔ پاسخ**

```json
{
  "price": "1200"
}
```

</div>
</details>


<a id="voip-call"></a>
<details>
<summary><code>POST</code> <b>برقراری تماس (Click-to-Call)</b> — <code>/voip/calls</code></summary>

<div dir="rtl">

`POST /voip/calls`

دامنهٔ کلید: `sms.send` · سندباکس: خیر

ابتدا با `from` تماس می‌گیرد و پس از پاسخ، به `to` وصل می‌کند.

ضبط تماس فقط با `recordConsent: true` مجاز است (سامانه به دو طرف اعلام می‌کند). سقف ۲۰ درخواست در دقیقه.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `from` | body | `string` | بله | شماره اول (۱۰ تا ۱۵ رقم). |
| `to` | body | `string` | بله | شماره مقصد. |
| `callerId` | body | `string` | خیر | شماره نمایشی از خطوط خودتان. |
| `projectId` | body | `string` | خیر | پروژه. |
| `record` | body | `boolean` | خیر | ضبط تماس. |
| `recordConsent` | body | `boolean` | خیر | تأیید اطلاع‌رسانی ضبط به طرفین؛ با `record` الزامی است. |

**نمونهٔ درخواست**

```json
{
  "from": "09121234567",
  "to": "02112345678"
}
```

**نمونهٔ پاسخ**

```json
{
  "id": "501",
  "status": "ringing"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 400 | `validation_error` | `record` بدون `recordConsent`. |
| 402 | `insufficient_balance` | اعتبار کافی نیست. |

</div>
</details>


<a id="voip-calls"></a>
<details>
<summary><code>GET</code> <b>تاریخچه تماس‌ها</b> — <code>/voip/calls</code></summary>

<div dir="rtl">

`GET /voip/calls`

دامنهٔ کلید: `sms.read` · سندباکس: خیر

تماس‌های ثبت‌شده، با فیلتر پروژه.

گزارش‌های تجمیعی در `/voip/reports/summary` و `/voip/reports/calls` و خروجی CSV در `/voip/reports/calls.csv` است.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `projectId` | query | `string` | خیر | فقط یک پروژه. |

**نمونهٔ پاسخ**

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
<summary><code>POST</code> <b>کد تأیید صوتی</b> — <code>/voip/otp</code></summary>

<div dir="rtl">

`POST /voip/otp`

دامنهٔ کلید: `sms.send` · سندباکس: خیر

کد تأیید را با تماس تلفنی می‌خواند (`201`).

مناسب کاربرانی که پیامک دریافت نمی‌کنند. سقف ۱۰ درخواست در دقیقه.

**نمونهٔ درخواست**

```json
{
  "to": "09121234567"
}
```

**نمونهٔ پاسخ**

```json
{
  "id": "510",
  "status": "queued"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 402 | `insufficient_balance` | اعتبار کافی نیست. |

</div>
</details>


<a id="voip-live"></a>
<details>
<summary><code>GET</code> <b>تماس‌های زنده</b> — <code>/voip/live</code></summary>

<div dir="rtl">

`GET /voip/live`

دامنهٔ کلید: `sms.read` · سندباکس: خیر

تماس‌های در جریان.

برای هر تماس زنده می‌توانید `POST /voip/calls/{id}/hangup`، `/hold`، `/transfer` یا `/spy` (دامنه `sms.send`) را بزنید.

**نمونهٔ پاسخ**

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
