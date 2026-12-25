# VoIP eğitimi: Raporlar ve entegrasyon

[← Tüm kategoriler](README.md) · [فارسی](../fa/voip-guide-reports.md) · [English](../en/voip-guide-reports.md) · [العربية](../ar/voip-guide-reports.md) · **Türkçe** · [Русский](../ru/voip-guide-reports.md)

<div>

Açmak için bir öğeye tıklayın.

</div>

<a id="voip-guide-reports"></a>
<details>
<summary>📘 <b>Arama raporu</b></summary>

<div>

Tamamlanan aramalarınız; genel istatistikler, saatlik/günlük grafik ve ayrıntı listesiyle (92 güne kadar, Tahran saati).

**Paneldeki yol:** “Arama raporları” (`/panel/voip/reports`)

## Adımlar

1. Zaman aralığını seçin.
2. Toplam arama, yanıtlanan, yanıtsız, süre ve ücreti görün.
3. Her aramanın ayrıntıları (yön, güzergâh, kaydedilen tarife) için satırı açın.

## İpuçları

- Her aramanın tarifesi arama kurulduğu anda kaydedilir; sonraki tarife değişikliği geçmişi değiştirmez.

</div>
</details>


<a id="voip-guide-webhooks"></a>
<details>
<summary>📘 <b>Webhook ve API</b></summary>

<div>

Arama değişikliklerini kendi sunucunuzda anlık olarak alın. Her yazılım için sınırlı erişimli bir API anahtarı oluşturun.

**Paneldeki yol:** “Web hizmeti” (`/panel/webhooks`)

## Adımlar

1. “Web hizmeti” bölümünde HTTPS adresli bir webhook oluşturun ve VoIP olaylarını etkinleştirin.
2. Her isteğin HMAC imzasını whsec anahtarıyla doğrulayın.
3. X-Irnoti-Delivery ile yinelenen istekleri yok sayın.

## İpuçları

- Olaylar: call.started, call.ended, call.inbound, call.voicemail, campaign.finished.
- İmza doğrulama örnek kodu webhook belgelerindedir.

## Örnek olay

```
{
  "event": "call.ended",
  "data": { "callId": "812", "status": "answered", "durationSec": 94, "price": "18800" }
}
```

</div>
</details>
