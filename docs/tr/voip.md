# Arama ve VoIP

[← Tüm kategoriler](README.md) · [فارسی](../fa/voip.md) · [English](../en/voip.md) · [العربية](../ar/voip.md) · **Türkçe** · [Русский](../ru/voip.md)

<div>

Açmak için bir öğeye tıklayın.

</div>

<a id="voip-quickstart"></a>
<details>
<summary>📘 <b>API ile aramaya hızlı başlangıç</b></summary>

<div>

`sms.send` kapsamıyla arama başlatın, `sms.read` ile rapor alın.

```bash
curl -X POST https://api.irnoti.com/v1/voip/calls -H "Authorization: Bearer $API_KEY" -H "Content-Type: application/json" \
  -d '{"from":"09121234567","to":"02112345678"}'
```

Aynı önek altındaki diğer özellikler: gelen arama rotaları (`/voip/routes`), sesli menü (`/voip/ivrs`), zaman koşulu (`/voip/time-conditions`), dahililer (`/voip/extensions`), arama kampanyası (`/voip/campaigns`), konferans (`/voip/conferences`), SIP hesabı (`/voip/sip-accounts`), kayıtlar (`/voip/recordings`), arama akışı tuvali (`/voip/flows`) ve engel listesi (`/voip/blocklist`). Konuşma kaydı yalnızca taraflara bildirim onayıyla mümkündür.

</div>
</details>


<a id="voip-price"></a>
<details>
<summary><code>GET</code> <b>Arama tarifesi</b> — <code>/voip/price</code></summary>

<div>

`GET /voip/price`

Anahtar yetkisi: `sms.read` · Sandbox: Hayır

Sizin için dakika başına arama fiyatı.

Tutar riyal cinsinden ve dizedir.

**Örnek yanıt**

```json
{
  "price": "1200"
}
```

</div>
</details>


<a id="voip-call"></a>
<details>
<summary><code>POST</code> <b>Arama başlatma (Click-to-Call)</b> — <code>/voip/calls</code></summary>

<div>

`POST /voip/calls`

Anahtar yetkisi: `sms.send` · Sandbox: Hayır

Önce `from` numarasını arar ve yanıtlandıktan sonra `to` numarasına bağlar.

Arama kaydı yalnızca `recordConsent: true` ile mümkündür (sistem iki tarafa da bildirir). Sınır: dakikada 20 istek.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `from` | body | `string` | Evet | İlk numara (10 ile 15 hane). |
| `to` | body | `string` | Evet | Hedef numara. |
| `callerId` | body | `string` | Hayır | Kendi hatlarınızdan gösterilecek numara. |
| `projectId` | body | `string` | Hayır | Proje. |
| `record` | body | `boolean` | Hayır | Arama kaydı. |
| `recordConsent` | body | `boolean` | Hayır | Kaydın taraflara bildirildiğinin onayı; `record` ile zorunludur. |

**Örnek istek**

```json
{
  "from": "09121234567",
  "to": "02112345678"
}
```

**Örnek yanıt**

```json
{
  "id": "501",
  "status": "ringing"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 400 | `validation_error` | `recordConsent` olmadan `record`. |
| 402 | `insufficient_balance` | Bakiye yetersiz. |

</div>
</details>


<a id="voip-calls"></a>
<details>
<summary><code>GET</code> <b>Arama geçmişi</b> — <code>/voip/calls</code></summary>

<div>

`GET /voip/calls`

Anahtar yetkisi: `sms.read` · Sandbox: Hayır

Proje filtresiyle kaydedilmiş aramalar.

Toplu raporlar `/voip/reports/summary` ve `/voip/reports/calls` yollarında, CSV çıktısı `/voip/reports/calls.csv` yolundadır.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `projectId` | query | `string` | Hayır | Yalnızca tek bir proje. |

**Örnek yanıt**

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
<summary><code>POST</code> <b>Sesli doğrulama kodu</b> — <code>/voip/otp</code></summary>

<div>

`POST /voip/otp`

Anahtar yetkisi: `sms.send` · Sandbox: Hayır

Doğrulama kodunu telefon aramasıyla okur (`201`).

SMS alamayan kullanıcılar için uygundur. Sınır: dakikada 10 istek.

**Örnek istek**

```json
{
  "to": "09121234567"
}
```

**Örnek yanıt**

```json
{
  "id": "510",
  "status": "queued"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 402 | `insufficient_balance` | Bakiye yetersiz. |

</div>
</details>


<a id="voip-live"></a>
<details>
<summary><code>GET</code> <b>Canlı aramalar</b> — <code>/voip/live</code></summary>

<div>

`GET /voip/live`

Anahtar yetkisi: `sms.read` · Sandbox: Hayır

Devam eden aramalar.

Her canlı arama için `POST /voip/calls/{id}/hangup`, `/hold`, `/transfer` veya `/spy` çağrısı yapabilirsiniz (`sms.send` kapsamı).

**Örnek yanıt**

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
