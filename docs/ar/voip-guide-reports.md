# دليل VoIP: التقارير والتكامل

[← جميع الفئات](README.md) · [فارسی](../fa/voip-guide-reports.md) · [English](../en/voip-guide-reports.md) · **العربية** · [Türkçe](../tr/voip-guide-reports.md) · [Русский](../ru/voip-guide-reports.md)

<div dir="rtl">

انقر على أي عنصر لفتحه.

</div>

<a id="voip-guide-reports"></a>
<details>
<summary>📘 <b>تقرير المكالمات</b></summary>

<div dir="rtl">

مكالماتك المنتهية مع الإحصاءات الإجمالية، ورسم بياني بالساعة/باليوم، وقائمة التفاصيل (حتى ۹۲ يومًا، بتوقيت طهران).

**المسار في لوحة التحكم:** «تقرير المكالمات» (`/panel/voip/reports`)

## الخطوات

1. اختر الفترة الزمنية.
2. اطّلع على إجمالي المكالمات، والمُجاب عليها، وغير المُجاب عليها، والمدة، والتكلفة.
3. لتفاصيل كل مكالمة (الاتجاه، المسار، السعر المسجَّل) افتح الصف.

## ملاحظات

- يُسجَّل سعر كل مكالمة لحظة إجرائها؛ وتغيير التعرفة لاحقًا لا يغيّر ما مضى.

</div>
</details>


<a id="voip-guide-webhooks"></a>
<details>
<summary>📘 <b>Webhook وAPI</b></summary>

<div dir="rtl">

استقبل تغيّرات المكالمات لحظيًا على خادمك. أنشئ لكل برنامج مفتاح API بصلاحيات محدودة.

**المسار في لوحة التحكم:** «خدمة الويب» (`/panel/webhooks`)

## الخطوات

1. في «خدمة الويب» أنشئ Webhook بعنوان HTTPS وفعّل أحداث VoIP.
2. تحقق من توقيع HMAC لكل طلب بمفتاح whsec.
3. تجاهل الطلبات المكررة باستخدام X-Irnoti-Delivery.

## ملاحظات

- الأحداث: call.started، call.ended، call.inbound، call.voicemail، campaign.finished.
- يوجد مثال لشيفرة التحقق من التوقيع في وثائق Webhook.

## مثال على حدث

```
{
  "event": "call.ended",
  "data": { "callId": "812", "status": "answered", "durationSec": 94, "price": "18800" }
}
```

</div>
</details>
