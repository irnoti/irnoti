# آموزش VoIP: کمپین و کد تأیید صوتی

[← همهٔ دسته‌ها](README.md) · **فارسی** · [English](../en/voip-guide-campaigns.md) · [العربية](../ar/voip-guide-campaigns.md) · [Türkçe](../tr/voip-guide-campaigns.md) · [Русский](../ru/voip-guide-campaigns.md)

<div dir="rtl">

روی هر مورد بزنید تا باز شود.

</div>

<a id="voip-guide-campaigns"></a>
<details>
<summary>📘 <b>کمپین تماس خودکار</b></summary>

<div dir="rtl">

یک پیام صوتی یا نظرسنجی تلفنی برای فهرستی از شماره‌ها پخش می‌شود. تماس‌ها فقط در بازه مجاز (پیش‌فرض ۹ تا ۲۱ تهران) و با رعایت هم‌زمانی گرفته می‌شود.

**مسیر در پنل:** «کمپین و OTP صوتی» (`/panel/voip/campaigns`)

## مراحل

1. نام کمپین و متن پیام (یا فایل صوتی) را بنویسید.
2. در صورت نظرسنجی، معنای هر عدد را مشخص کنید (مثلا ۱ = تأیید).
3. شماره‌ها را الصاق کنید یا از دفتر تلفن بخوانید.
4. کمپین را شروع کنید؛ هر زمان می‌توانید مکث یا لغو کنید.
5. نتیجه هر شماره (پاسخ داده/نشد، عدد فشرده‌شده) را در نتایج ببینید.

## نکته‌ها

- شماره بی‌پاسخ با فاصله دوباره امتحان می‌شود.
- پایان کمپین با وب‌هوک campaign.finished اعلام می‌شود.
- هزینه فقط برای تماس‌های پاسخ‌داده‌شده کم می‌شود.

## API

```
curl -X POST https://api.irnoti.com/api/v1/voip/campaigns \
  -H "Authorization: Bearer $API_KEY" -H "Content-Type: application/json" \
  -d '{"name":"یادآوری قسط","kind":"broadcast","script":{"message":{"text":"سلام، قسط شما سررسید شده است."}},"numbers":["09121234567"]}'
```

</div>
</details>


<a id="voip-guide-otp"></a>
<details>
<summary>📘 <b>کد تأیید صوتی (OTP)</b></summary>

<div dir="rtl">

وقتی پیامک نمی‌رسد یا مخاطب پیامک نمی‌خواند، کد با تماس تلفنی خوانده می‌شود.

**مسیر در پنل:** «کمپین و OTP صوتی» (`/panel/voip/campaigns`)

## مراحل

1. در پنل: شماره مخاطب را بنویسید و «تماس با کد» را بزنید.
2. در API: کد را خودتان بدهید یا بگذارید سامانه تولید کند (در این حالت در پاسخ برمی‌گردد).

## نکته‌ها

- حداکثر ۱۰ درخواست در دقیقه مجاز است.
- کد ۴ تا ۸ رقمی است و دوبار تکرار می‌شود.

## API

```
curl -X POST https://api.irnoti.com/api/v1/voip/otp \
  -H "Authorization: Bearer $API_KEY" -H "Content-Type: application/json" \
  -d '{"to":"09121234567","code":"482913"}'
```

</div>
</details>
