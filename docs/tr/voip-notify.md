# VoIP: arama bildirimi ve tuşlama kodları

[← Tüm kategoriler](README.md) · [فارسی](../fa/voip-notify.md) · [English](../en/voip-notify.md) · [العربية](../ar/voip-notify.md) · **Türkçe** · [Русский](../ru/voip-notify.md)

<div>

Açmak için bir öğeye tıklayın.

</div>

<a id="voip-secret-list"></a>
<details>
<summary><code>GET</code> <b>Webhook imza sırları</b> — <code>/voip/notify/secrets</code></summary>

<div>

`GET /voip/notify/secrets`

Anahtar yetkisi: `sms.read` · Sandbox: Hayır

Arama webhook bildirimlerinin imzalandığı sırlar.

Sırrın değeri döndürülmez.

**Örnek yanıt**

```json
[
  {
    "id": "3",
    "name": "CRM",
    "createdAt": "2026-10-01T08:00:00.000Z"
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


<a id="voip-secret-create"></a>
<details>
<summary><code>POST</code> <b>İmza sırrı oluşturma</b> — <code>/voip/notify/secrets</code></summary>

<div>

`POST /voip/notify/secrets`

Anahtar yetkisi: `sms.send` · Sandbox: Hayır

Yeni bir sır oluşturur ve yalnızca bu bir kez gösterir.

`value` vermezseniz otomatik olarak üretilir (16 ile 200 karakter arası). Sınır: dakikada 20.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `name` | body | `string` | Evet | Ad (≤60). |
| `value` | body | `string` | Hayır | İsteğe bağlı özel değer. |

**Örnek istek**

```json
{
  "name": "CRM"
}
```

**Örnek yanıt**

```json
{
  "id": "3",
  "name": "CRM",
  "value": "whsec_…"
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


<a id="voip-secret-delete"></a>
<details>
<summary><code>DELETE</code> <b>İmza sırrını silme</b> — <code>/voip/notify/secrets/{id}</code></summary>

<div>

`DELETE /voip/notify/secrets/{id}`

Anahtar yetkisi: `sms.send` · Sandbox: Hayır

Sırrı siler.

Gövdesiz yanıt (204). Bu sırrı kullanan bildirimler artık imzalanmaz.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Sır kimliği. |

**Yol parametreleri**

```json
{
  "id": "3"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Sır bulunamadı veya size ait değil. |

</div>
</details>


<a id="voip-notify-jobs"></a>
<details>
<summary><code>GET</code> <b>Son bildirimler</b> — <code>/voip/notify/jobs</code></summary>

<div>

`GET /voip/notify/jobs`

Anahtar yetkisi: `sms.read` · Sandbox: Hayır

Aramalar için gönderilen son bildirimler (webhook, SMS, e-posta).

Her bildirim kaydedilmiş bir iştir (her arama ve aşama için bir kez) ve birkaç defaya kadar denenir. Arama hiçbir zaman bunu beklemez.

**Örnek yanıt**

```json
[
  {
    "id": "41",
    "channel": "webhook",
    "status": "sent",
    "attempts": 1,
    "createdAt": "2026-10-30T09:00:00.000Z"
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


<a id="voip-da-list"></a>
<details>
<summary><code>GET</code> <b>Tuşlama kodları</b> — <code>/voip/dial-actions</code></summary>

<div>

`GET /voip/dial-actions`

Anahtar yetkisi: `sms.read` · Sandbox: Hayır

Softphone'da tuşlandığında bir bildirimi tetikleyen kodlar.

Örneğin arama sırasında `*77` tuşlamak durumu CRM'e gönderir.

**Örnek yanıt**

```json
[
  {
    "id": "5",
    "code": "*77",
    "name": "اعلان به CRM",
    "enabled": true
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


<a id="voip-da-create"></a>
<details>
<summary><code>POST</code> <b>Tuşlama kodu oluşturma</b> — <code>/voip/dial-actions</code></summary>

<div>

`POST /voip/dial-actions`

Anahtar yetkisi: `sms.send` · Sandbox: Hayır

Yeni kod ve bildirim.

Sınır: dakikada 20.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `code` | body | `string` | Evet | Tuşlama kodu (örneğin `*77`). |
| `name` | body | `string` | Evet | Ad (≤80). |
| `notify` | body | `object` | Evet | Bildirim tanımı: kanal (`webhook`, `sms` veya `email`) ve hedef. |
| `enabled` | body | `boolean` | Hayır | Etkin (varsayılan true). |

**Örnek istek**

```json
{
  "code": "*77",
  "name": "اعلان به CRM",
  "notify": {
    "channel": "webhook",
    "url": "https://crm.example.com/hook",
    "secretId": "3"
  },
  "enabled": true
}
```

**Örnek yanıt**

```json
{
  "id": "5",
  "code": "*77"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 400 | `validation_error` | Girdi geçersiz (ayrıntılar yanıtta). |
| 409 | `conflict` | Bu kod daha önce tanımlanmış. |
| 429 | `rate_limited` | İstek sayısı izin verilen sınırı aştı; `Retry-After` süresinden sonra tekrar deneyin. |

</div>
</details>


<a id="voip-da-update"></a>
<details>
<summary><code>PUT</code> <b>Tuşlama kodunu düzenleme</b> — <code>/voip/dial-actions/{id}</code></summary>

<div>

`PUT /voip/dial-actions/{id}`

Anahtar yetkisi: `sms.send` · Sandbox: Hayır

Tanımı yeniden yazar.

Yanıtın gövdesi yoktur (204).

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Kod kimliği. |
| `code` | body | `string` | Evet | Tuşlama kodu (örneğin `*77`). |
| `name` | body | `string` | Evet | Ad (≤80). |
| `notify` | body | `object` | Evet | Bildirim tanımı: kanal (`webhook`, `sms` veya `email`) ve hedef. |
| `enabled` | body | `boolean` | Hayır | Etkin (varsayılan true). |

**Yol parametreleri**

```json
{
  "id": "5"
}
```

**Örnek istek**

```json
{
  "code": "*77",
  "name": "اعلان به CRM",
  "notify": {
    "channel": "webhook",
    "url": "https://crm.example.com/hook",
    "secretId": "3"
  },
  "enabled": true
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 400 | `validation_error` | Girdi geçersiz (ayrıntılar yanıtta). |
| 404 | `not_found` | Kod bulunamadı veya size ait değil. |

</div>
</details>


<a id="voip-da-delete"></a>
<details>
<summary><code>DELETE</code> <b>Tuşlama kodunu silme</b> — <code>/voip/dial-actions/{id}</code></summary>

<div>

`DELETE /voip/dial-actions/{id}`

Anahtar yetkisi: `sms.send` · Sandbox: Hayır

Kodu siler.

Yanıtın gövdesi yoktur (204).

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Kod kimliği. |

**Yol parametreleri**

```json
{
  "id": "5"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Kod bulunamadı veya size ait değil. |

</div>
</details>
