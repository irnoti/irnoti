# VoIP: arama kampanyası ve sesli doğrulama

[← Tüm kategoriler](README.md) · [فارسی](../fa/voip-campaign.md) · [English](../en/voip-campaign.md) · [العربية](../ar/voip-campaign.md) · **Türkçe** · [Русский](../ru/voip-campaign.md)

<div>

Açmak için bir öğeye tıklayın.

</div>

<a id="voip-camp-list"></a>
<details>
<summary><code>GET</code> <b>Arama kampanyaları</b> — <code>/voip/campaigns</code></summary>

<div>

`GET /voip/campaigns`

Anahtar yetkisi: `sms.read` · Sandbox: Hayır

Mesaj yayını ve telefon anketi kampanyaları.

Durum: taslak, çalışıyor, duraklatıldı, tamamlandı, iptal edildi.

**Örnek yanıt**

```json
[
  {
    "id": "5",
    "name": "یادآوری قسط",
    "kind": "broadcast",
    "status": "running"
  }
]
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |

</div>
</details>


<a id="voip-camp-create"></a>
<details>
<summary><code>POST</code> <b>Arama kampanyası oluşturma</b> — <code>/voip/campaigns</code></summary>

<div>

`POST /voip/campaigns`

Anahtar yetkisi: `sms.send` · Sandbox: Hayır

Kampanyayı oluşturur; `start` ile başlar.

Anket için en az bir seçenek tanımlanmalıdır. Sınır: dakikada 10. Ücret başlatılırken bloke edilir.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `name` | body | `string` | Evet | Ad (≤120). |
| `kind` | body | `string` | Evet | `broadcast` (mesaj yayını) veya `survey` (tuşla anket). |
| `script` | body | `object` | Evet | Konuşma metni veya ses dosyası; anket için seçenekler (`options`: tuş → etiket). |
| `numbers` | body | `string[]` | Hayır | Numaralar. |
| `contactGroupId` | body | `string` | Hayır | Rehber grubu. `numbers` veya `contactGroupId` alanlarından biri zorunludur. |
| `callerId` | body | `string` | Hayır | Gösterilecek numara. |
| `window` | body | `object` | Hayır | İzin verilen arama aralığı (günün saati). |
| `concurrency` | body | `integer` | Hayır | Eşzamanlı arama (varsayılan 3). |
| `cps` | body | `integer` | Hayır | Saniyedeki arama (varsayılan 1). |
| `maxAttempts` | body | `integer` | Hayır | Deneme sayısı (varsayılan 2). |
| `retryDelayMin` | body | `integer` | Hayır | Yeniden deneme aralığı (dakika, varsayılan 30). |

**Örnek istek**

```json
{
  "name": "نظرسنجی رضایت",
  "kind": "survey",
  "script": {
    "text": "برای رضایت یک و برای نارضایتی دو را بزنید",
    "options": {
      "1": "راضی",
      "2": "ناراضی"
    }
  },
  "numbers": [
    "09121234567"
  ]
}
```

**Örnek yanıt**

```json
{
  "id": "5",
  "status": "draft"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 400 | `validation_error` | Girdi geçersiz (ayrıntılar yanıtta). |
| 429 | `rate_limited` | İstek sayısı izin verilen sınırı aştı; `Retry-After` süresinden sonra tekrar deneyin. |

</div>
</details>


<a id="voip-camp-get"></a>
<details>
<summary><code>GET</code> <b>Kampanya ayrıntıları</b> — <code>/voip/campaigns/{id}</code></summary>

<div>

`GET /voip/campaigns/{id}`

Anahtar yetkisi: `sms.read` · Sandbox: Hayır

Kampanyanın ilerlemesi ve sayaçları.

Yanıtta duruma göre hedef sayıları da bulunur (`pending`, `dialing`, `answered`, `noanswer`, `failed`, `skipped`).

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Kampanya kimliği. |

**Yol parametreleri**

```json
{
  "id": "5"
}
```

**Örnek yanıt**

```json
{
  "id": "5",
  "name": "نظرسنجی رضایت",
  "status": "running",
  "counts": {
    "pending": 10,
    "answered": 32,
    "noanswer": 5
  }
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Kampanya bulunamadı veya size ait değil. |

</div>
</details>


<a id="voip-camp-targets"></a>
<details>
<summary><code>GET</code> <b>Kampanya hedef kitlesi</b> — <code>/voip/campaigns/{id}/targets</code></summary>

<div>

`GET /voip/campaigns/{id}/targets`

Anahtar yetkisi: `sms.read` · Sandbox: Hayır

Her numarayla aramanın durumu.

`status` ile filtrelenir ve `before` ile sayfalanır.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Kampanya kimliği. |
| `status` | query | `string` | Hayır | Hedefin durumu. |
| `before` | query | `string` | Hayır | Yalnızca daha küçük kimlikler. |

**Yol parametreleri**

```json
{
  "id": "5"
}
```

**Örnek yanıt**

```json
[
  {
    "id": "801",
    "number": "09121234567",
    "status": "answered",
    "dtmf": "1",
    "attempts": 1
  }
]
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Kampanya bulunamadı veya size ait değil. |

</div>
</details>


<a id="voip-camp-results"></a>
<details>
<summary><code>GET</code> <b>Kampanya sonuçları</b> — <code>/voip/campaigns/{id}/results</code></summary>

<div>

`GET /voip/campaigns/{id}/results`

Anahtar yetkisi: `sms.read` · Sandbox: Hayır

Sonuç özeti ve anket yanıtlarının dağılımı.

Her seçenek için seçilme sayısı döner.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Kampanya kimliği. |

**Yol parametreleri**

```json
{
  "id": "5"
}
```

**Örnek yanıt**

```json
{
  "answered": 32,
  "options": {
    "1": 20,
    "2": 12
  },
  "cost": "640000"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Kampanya bulunamadı veya size ait değil. |

</div>
</details>


<a id="voip-camp-start"></a>
<details>
<summary><code>POST</code> <b>Kampanyayı başlatma</b> — <code>/voip/campaigns/{id}/start</code></summary>

<div>

`POST /voip/campaigns/{id}/start`

Anahtar yetkisi: `sms.send` · Sandbox: Hayır

Kampanyayı başlatır ve ücreti bloke eder.

Kampanyanın yeni durumu döner.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Kampanya kimliği. |

**Yol parametreleri**

```json
{
  "id": "5"
}
```

**Örnek yanıt**

```json
{
  "id": "5",
  "status": "running"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Kampanya bulunamadı veya size ait değil. |
| 409 | `conflict` | Kampanyanın durumu bu işleme izin vermiyor. |
| 402 | `insufficient_balance` | Bakiye yetersiz. |

</div>
</details>


<a id="voip-camp-pause"></a>
<details>
<summary><code>POST</code> <b>Kampanyayı duraklatma</b> — <code>/voip/campaigns/{id}/pause</code></summary>

<div>

`POST /voip/campaigns/{id}/pause`

Anahtar yetkisi: `sms.send` · Sandbox: Hayır

Yeni aramaları durdurur.

Kampanyanın yeni durumu döner.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Kampanya kimliği. |

**Yol parametreleri**

```json
{
  "id": "5"
}
```

**Örnek yanıt**

```json
{
  "id": "5",
  "status": "paused"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Kampanya bulunamadı veya size ait değil. |
| 409 | `conflict` | Kampanyanın durumu bu işleme izin vermiyor. |

</div>
</details>


<a id="voip-camp-cancel"></a>
<details>
<summary><code>POST</code> <b>Kampanyayı iptal etme</b> — <code>/voip/campaigns/{id}/cancel</code></summary>

<div>

`POST /voip/campaigns/{id}/cancel`

Anahtar yetkisi: `sms.send` · Sandbox: Hayır

Kampanyayı sonlandırır ve kalan ücreti iade eder.

Kampanyanın yeni durumu döner.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Kampanya kimliği. |

**Yol parametreleri**

```json
{
  "id": "5"
}
```

**Örnek yanıt**

```json
{
  "id": "5",
  "status": "cancelled"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Kampanya bulunamadı veya size ait değil. |
| 409 | `conflict` | Kampanyanın durumu bu işleme izin vermiyor. |

</div>
</details>


<a id="voice-confirm-create"></a>
<details>
<summary><code>POST</code> <b>Telefonla onay</b> — <code>/voice-confirm</code></summary>

<div>

`POST /voice-confirm`

Anahtar yetkisi: `sms.send` · Sandbox: Hayır

Kullanıcıyı arayıp bir kod tuşlamasını veya bir seçenek seçmesini ister.

Ödeme, sipariş veya kimlik onayı için uygundur. Sonucu `GET /voice-confirm/{id}` ile alın. Sınır: dakikada 20.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `to` | body | `string` | Evet | Aranacak numara. |
| `mode` | body | `string` | Evet | `code` (kullanıcı kodu tuşlar) veya `choice` (tuşla seçim). |
| `prompt` | body | `object` | Evet | Açılış mesajı: konuşma metni veya ses dosyası. |
| `code` | body | `string` | Hayır | `code` modu: kullanıcının girmesi gereken rakamlar (3 ile 8). |
| `options` | body | `object` | Hayır | `choice` modu: tuş → etiket (2 ile 9 seçenek). |
| `transfers` | body | `object` | Hayır | `choice` modu: bağlanılacak dahili için tuş → dahili. |

**Örnek istek**

```json
{
  "to": "09121234567",
  "mode": "choice",
  "prompt": {
    "text": "سفارش شما را تأیید می‌کنید؟ یک برای بله و دو برای خیر"
  },
  "options": {
    "1": "بله",
    "2": "خیر"
  }
}
```

**Örnek yanıt**

```json
{
  "id": "17",
  "status": "calling"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 400 | `validation_error` | Girdi geçersiz (ayrıntılar yanıtta). |
| 402 | `insufficient_balance` | Bakiye yetersiz. |
| 429 | `rate_limited` | İstek sayısı izin verilen sınırı aştı; `Retry-After` süresinden sonra tekrar deneyin. |

</div>
</details>


<a id="voice-confirm-list"></a>
<details>
<summary><code>GET</code> <b>Telefon onaylarının listesi</b> — <code>/voice-confirm</code></summary>

<div>

`GET /voice-confirm`

Anahtar yetkisi: `sms.read` · Sandbox: Hayır

Son onaylar ve durumları.

Durum: `calling`, `confirmed`, `rejected`, `no_answer`, `failed`.

**Örnek yanıt**

```json
[
  {
    "id": "17",
    "to": "09121234567",
    "status": "confirmed",
    "answer": "1"
  }
]
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |

</div>
</details>


<a id="voice-confirm-get"></a>
<details>
<summary><code>GET</code> <b>Telefon onayının sonucu</b> — <code>/voice-confirm/{id}</code></summary>

<div>

`GET /voice-confirm/{id}`

Anahtar yetkisi: `sms.read` · Sandbox: Hayır

Durum ve kullanıcının yanıtı.

`code` modunda sonuç, girilen kod değil yalnızca onay veya rettir.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Onay kimliği. |

**Yol parametreleri**

```json
{
  "id": "17"
}
```

**Örnek yanıt**

```json
{
  "id": "17",
  "status": "confirmed",
  "answer": "1"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Onay bulunamadı veya size ait değil. |

</div>
</details>


<a id="voip-otp-voices"></a>
<details>
<summary><code>GET</code> <b>Sesli doğrulama kodu sesleri</b> — <code>/voip/otp-voices</code></summary>

<div>

`GET /voip/otp-voices`

Anahtar yetkisi: `sms.read` · Sandbox: Hayır

Sesli OTP için hazır seslerin listesi.

`code` değerini `POST /voip/otp` yolunun `voice` alanında gönderin; verilmezse varsayılan ses kullanılır.

**Örnek yanıt**

```json
[
  {
    "code": "fa-female",
    "nameFa": "فارسی - خانم",
    "description": null,
    "isDefault": true
  }
]
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |

</div>
</details>
