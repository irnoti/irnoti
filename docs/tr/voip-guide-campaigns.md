# VoIP eğitimi: Kampanya ve sesli doğrulama kodu

[← Tüm kategoriler](README.md) · [فارسی](../fa/voip-guide-campaigns.md) · [English](../en/voip-guide-campaigns.md) · [العربية](../ar/voip-guide-campaigns.md) · **Türkçe** · [Русский](../ru/voip-guide-campaigns.md)

<div>

Açmak için bir öğeye tıklayın.

</div>

<a id="voip-guide-campaigns"></a>
<details>
<summary>📘 <b>Otomatik arama kampanyası</b></summary>

<div>

Bir numara listesine sesli mesaj veya telefon anketi çalınır. Aramalar yalnızca izin verilen zaman aralığında (varsayılan Tahran saatiyle 9 – 21) ve eşzamanlılık sınırına uyularak yapılır.

**Paneldeki yol:** “Kampanya ve sesli OTP” (`/panel/voip/campaigns`)

## Adımlar

1. Kampanya adını ve mesaj metnini (veya ses dosyasını) yazın.
2. Anket ise her rakamın anlamını belirtin (örneğin 1 = onay).
3. Numaraları yapıştırın veya telefon rehberinden alın.
4. Kampanyayı başlatın; istediğiniz zaman duraklatabilir veya iptal edebilirsiniz.
5. Her numaranın sonucunu (yanıtlandı/yanıtlanmadı, basılan rakam) sonuçlarda görün.

## İpuçları

- Yanıt vermeyen numara bir süre sonra yeniden denenir.
- Kampanyanın bitişi campaign.finished webhook'u ile bildirilir.
- Ücret yalnızca yanıtlanan aramalar için düşülür.

## API

```
curl -X POST https://api.irnoti.com/api/v1/voip/campaigns \
  -H "Authorization: Bearer $API_KEY" -H "Content-Type: application/json" \
  -d '{"name":"Taksit hatırlatması","kind":"broadcast","script":{"message":{"text":"Merhaba, taksitinizin vadesi geldi."}},"numbers":["09121234567"]}'
```

</div>
</details>


<a id="voip-guide-otp"></a>
<details>
<summary>📘 <b>Sesli doğrulama kodu (OTP)</b></summary>

<div>

SMS ulaşmadığında veya kişi SMS okumadığında kod telefon aramasıyla okunur.

**Paneldeki yol:** “Kampanya ve sesli OTP” (`/panel/voip/campaigns`)

## Adımlar

1. Panelde: kişinin numarasını yazın ve “kodla ara”ya basın.
2. API'de: kodu kendiniz verin veya sistemin üretmesine izin verin (bu durumda yanıtta döner).

## İpuçları

- Dakikada en fazla 10 isteğe izin verilir.
- Kod 4 ile 8 hanelidir ve iki kez tekrarlanır.

## API

```
curl -X POST https://api.irnoti.com/api/v1/voip/otp \
  -H "Authorization: Bearer $API_KEY" -H "Content-Type: application/json" \
  -d '{"to":"09121234567","code":"482913"}'
```

</div>
</details>
