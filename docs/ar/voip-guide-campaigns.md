# دليل VoIP: الحملات ورمز التحقق الصوتي

[← جميع الفئات](README.md) · [فارسی](../fa/voip-guide-campaigns.md) · [English](../en/voip-guide-campaigns.md) · **العربية** · [Türkçe](../tr/voip-guide-campaigns.md) · [Русский](../ru/voip-guide-campaigns.md)

<div dir="rtl">

انقر على أي عنصر لفتحه.

</div>

<a id="voip-guide-campaigns"></a>
<details>
<summary>📘 <b>حملة الاتصال الآلي</b></summary>

<div dir="rtl">

تُشغَّل رسالة صوتية أو استبيان هاتفي لقائمة من الأرقام. لا تُجرى المكالمات إلا ضمن الفترة المسموحة (الافتراضي من ۹ إلى ۲۱ بتوقيت طهران) ومع مراعاة حد التزامن.

**المسار في لوحة التحكم:** «الحملات وOTP الصوتي» (`/panel/voip/campaigns`)

## الخطوات

1. اكتب اسم الحملة ونص الرسالة (أو ملفًا صوتيًا).
2. في حالة الاستبيان، حدّد معنى كل رقم (مثلًا ۱ = تأكيد).
3. الصق الأرقام أو اقرأها من دليل الهاتف.
4. ابدأ الحملة؛ ويمكنك إيقافها مؤقتًا أو إلغاؤها في أي وقت.
5. شاهد نتيجة كل رقم (أجاب/لم يجب، الرقم المضغوط) في النتائج.

## ملاحظات

- يُعاد الاتصال بالرقم الذي لم يجب بعد فاصل زمني.
- يُعلَن انتهاء الحملة عبر Webhook campaign.finished.
- لا تُخصم التكلفة إلا للمكالمات المُجاب عليها.

## API

```
curl -X POST https://api.irnoti.com/api/v1/voip/campaigns \
  -H "Authorization: Bearer $API_KEY" -H "Content-Type: application/json" \
  -d '{"name":"تذكير بالقسط","kind":"broadcast","script":{"message":{"text":"مرحبًا، حان موعد استحقاق قسطك."}},"numbers":["09121234567"]}'
```

</div>
</details>


<a id="voip-guide-otp"></a>
<details>
<summary>📘 <b>رمز التحقق الصوتي (OTP)</b></summary>

<div dir="rtl">

عندما لا تصل الرسالة القصيرة أو لا يقرؤها المستخدم، يُقرأ الرمز له بمكالمة هاتفية.

**المسار في لوحة التحكم:** «الحملات وOTP الصوتي» (`/panel/voip/campaigns`)

## الخطوات

1. في لوحة التحكم: اكتب رقم المستخدم واضغط «اتصال بالرمز».
2. في API: قدّم الرمز بنفسك أو دع النظام يولّده (وفي هذه الحالة يعود في الاستجابة).

## ملاحظات

- يُسمح بـ ۱۰ طلبات كحد أقصى في الدقيقة.
- الرمز من ۴ إلى ۸ أرقام ويُكرَّر مرتين.

## API

```
curl -X POST https://api.irnoti.com/api/v1/voip/otp \
  -H "Authorization: Bearer $API_KEY" -H "Content-Type: application/json" \
  -d '{"to":"09121234567","code":"482913"}'
```

</div>
</details>
