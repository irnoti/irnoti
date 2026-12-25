# VoIP: konuşma kaydı ve sesli mesaj

[← Tüm kategoriler](README.md) · [فارسی](../fa/voip-records.md) · [English](../en/voip-records.md) · [العربية](../ar/voip-records.md) · **Türkçe** · [Русский](../ru/voip-records.md)

<div>

Açmak için bir öğeye tıklayın.

</div>

<a id="voip-rec-list"></a>
<details>
<summary><code>GET</code> <b>Kayıtlar ve sesli mesajlar</b> — <code>/voip/recordings</code></summary>

<div>

`GET /voip/recordings`

Anahtar yetkisi: `sms.read` · Sandbox: Hayır

Görüşme kayıtları ve sesli mesaj kutusu.

`kind=call|voicemail`, `unheard=1` yalnızca dinlenmemişler, `search` numarada ve yazıya dökülmüş metinde arar.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `kind` | query | `string` | Hayır | `call` veya `voicemail`. |
| `search` | query | `string` | Hayır | İfade (2 ile 100 karakter). |
| `before` | query | `string` | Hayır | Yalnızca daha küçük kimlikler. |
| `unheard` | query | `string` | Hayır | `1` veya `true`. |

**Sorgu parametreleri**

```json
{
  "kind": "voicemail",
  "unheard": "1"
}
```

**Örnek yanıt**

```json
[
  {
    "id": "33",
    "kind": "voicemail",
    "from": "09121234567",
    "durationSec": 24,
    "heard": false,
    "transcript": null,
    "createdAt": "2026-10-30T09:12:00.000Z"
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


<a id="voip-rec-get"></a>
<details>
<summary><code>GET</code> <b>Kayıt ayrıntıları</b> — <code>/voip/recordings/{id}</code></summary>

<div>

`GET /voip/recordings/{id}`

Anahtar yetkisi: `sms.read` · Sandbox: Hayır

Bir kaydın veya sesli mesajın bilgileri.

Ses dosyası geçici bağlantıyla (`link`) alınır.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Kayıt kimliği. |

**Yol parametreleri**

```json
{
  "id": "33"
}
```

**Örnek yanıt**

```json
{
  "id": "33",
  "kind": "voicemail",
  "durationSec": 24,
  "transcript": null
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Kayıt bulunamadı veya size ait değil. |

</div>
</details>


<a id="voip-rec-link"></a>
<details>
<summary><code>POST</code> <b>Geçici dinleme bağlantısı</b> — <code>/voip/recordings/{id}/link</code></summary>

<div>

`POST /voip/recordings/{id}/link`

Anahtar yetkisi: `sms.read` · Sandbox: Hayır

Dosyayı oynatmak için kısa ömürlü, anahtarsız adres.

Bağlantının süresi `expiresAt` sonrasında dolar; kalıcı olarak saklamayın, son kullanıcı için oluşturun.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Kayıt kimliği. |

**Yol parametreleri**

```json
{
  "id": "33"
}
```

**Örnek yanıt**

```json
{
  "url": "/api/v1/public/voip-recordings/tok_abc",
  "expiresAt": "2026-10-30T10:30:00.000Z"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Kayıt bulunamadı veya size ait değil. |

</div>
</details>


<a id="voip-rec-transcribe"></a>
<details>
<summary><code>POST</code> <b>Kaydı yazıya dökme</b> — <code>/voip/recordings/{id}/transcribe</code></summary>

<div>

`POST /voip/recordings/{id}/transcribe`

Anahtar yetkisi: `sms.send` · Sandbox: Hayır

Kaydı metne dönüştürür.

Ücret yapay zekâ kredisinden kesilir. Sınır: dakikada 20.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Kayıt kimliği. |

**Yol parametreleri**

```json
{
  "id": "33"
}
```

**Örnek yanıt**

```json
{
  "id": "33",
  "transcript": "سلام، لطفاً با من تماس بگیرید."
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Kayıt bulunamadı veya size ait değil. |
| 402 | `insufficient_balance` | Bakiye yetersiz. |
| 429 | `rate_limited` | İstek sayısı izin verilen sınırı aştı; `Retry-After` süresinden sonra tekrar deneyin. |

</div>
</details>


<a id="voip-rec-delete"></a>
<details>
<summary><code>DELETE</code> <b>Kaydı silme</b> — <code>/voip/recordings/{id}</code></summary>

<div>

`DELETE /voip/recordings/{id}`

Anahtar yetkisi: `sms.send` · Sandbox: Hayır

Kaydı kalıcı olarak siler.

Yanıtın gövdesi yoktur (204).

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Kayıt kimliği. |

**Yol parametreleri**

```json
{
  "id": "33"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Kayıt bulunamadı veya size ait değil. |

</div>
</details>
