# آموزش VoIP: گزارش و یکپارچگی

[← همهٔ دسته‌ها](README.md) · **فارسی** · [English](../en/voip-guide-reports.md) · [العربية](../ar/voip-guide-reports.md) · [Türkçe](../tr/voip-guide-reports.md) · [Русский](../ru/voip-guide-reports.md)

<div dir="rtl">

روی هر مورد بزنید تا باز شود.

</div>

<a id="voip-guide-reports"></a>
<details>
<summary>📘 <b>گزارش تماس‌ها</b></summary>

<div dir="rtl">

تماس‌های تمام‌شده شما با آمار کلی، نمودار ساعتی/روزانه و فهرست جزئیات (تا ۹۲ روز، وقت تهران).

**مسیر در پنل:** «گزارش تماس‌ها» (`/panel/voip/reports`)

## مراحل

1. بازه زمانی را انتخاب کنید.
2. کل تماس، پاسخ‌داده، بی‌پاسخ، مدت و هزینه را ببینید.
3. برای جزئیات هر تماس (جهت، مسیر، نرخ ثبت‌شده) ردیف را باز کنید.

## نکته‌ها

- نرخ هر تماس در لحظه برقراری ثبت می‌شود؛ تغییر تعرفه بعدی، گذشته را عوض نمی‌کند.

</div>
</details>


<a id="voip-guide-webhooks"></a>
<details>
<summary>📘 <b>وب‌هوک و API</b></summary>

<div dir="rtl">

تغییرات تماس‌ها را لحظه‌ای در سرور خودتان بگیرید. برای هر نرم‌افزار یک کلید API با دسترسی محدود بسازید.

**مسیر در پنل:** «وب‌سرویس» (`/panel/webhooks`)

## مراحل

1. در «وب‌سرویس» یک وب‌هوک با آدرس HTTPS بسازید و رویدادهای VoIP را فعال کنید.
2. امضای HMAC هر درخواست را با کلید whsec تأیید کنید.
3. با X-Irnoti-Delivery درخواست‌های تکراری را نادیده بگیرید.

## نکته‌ها

- رویدادها: call.started، call.ended، call.inbound، call.voicemail، campaign.finished.
- نمونه کد تأیید امضا در مستندات وب‌هوک آمده است.

## نمونه رویداد

```
{
  "event": "call.ended",
  "data": { "callId": "812", "status": "answered", "durationSec": 94, "price": "18800" }
}
```

</div>
</details>
