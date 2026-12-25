# VoIP: arama akışı tasarım tuvali

[← Tüm kategoriler](README.md) · [فارسی](../fa/voip-flow.md) · [English](../en/voip-flow.md) · [العربية](../ar/voip-flow.md) · **Türkçe** · [Русский](../ru/voip-flow.md)

<div>

Açmak için bir öğeye tıklayın.

</div>

<a id="voip-flow-list"></a>
<details>
<summary><code>GET</code> <b>Arama akışı tuvalleri</b> — <code>/voip/flows</code></summary>

<div>

`GET /voip/flows`

Anahtar yetkisi: `sms.read` · Sandbox: Hayır

Her numaranın kayıtlı tuvali ve yayın durumu.

Her numaranın en fazla bir tuvali vardır; taslak ve yayımlanmış sürüm ayrıdır.

**Örnek yanıt**

```json
[
  {
    "numberId": "9",
    "name": "مسیر فروش",
    "published": true,
    "updatedAt": "2026-10-28T08:00:00.000Z"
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


<a id="voip-flow-get"></a>
<details>
<summary><code>GET</code> <b>Bir numaranın tuvali</b> — <code>/voip/flows/{numberId}</code></summary>

<div>

`GET /voip/flows/{numberId}`

Anahtar yetkisi: `sms.read` · Sandbox: Hayır

Kayıtlı diyagram ve durumu.

Taslak `graph` değerini içerir.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `numberId` | path | `string` | Evet | Numara kimliği. |

**Yol parametreleri**

```json
{
  "numberId": "9"
}
```

**Örnek yanıt**

```json
{
  "numberId": "9",
  "name": "مسیر فروش",
  "graph": {
    "nodes": [],
    "edges": []
  },
  "published": true
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Tuval bulunamadı veya size ait değil. |

</div>
</details>


<a id="voip-flow-save"></a>
<details>
<summary><code>PUT</code> <b>Tuval taslağını kaydetme</b> — <code>/voip/flows/{numberId}</code></summary>

<div>

`PUT /voip/flows/{numberId}`

Anahtar yetkisi: `sms.send` · Sandbox: Hayır

Diyagramı kaydeder (yayımlamaz).

Yapısal doğrulama yapılır ve hatalar düğüm kimliğiyle döner. Sınır: dakikada 120.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `numberId` | path | `string` | Evet | Numara kimliği. |
| `graph` | body | `object` | Evet | Tuval diyagramı: `nodes` ve `edges` (yapısı «Arama tuvali» rehberinde). |
| `name` | body | `string` | Hayır | Ad (≤80). |
| `recordConsent` | body | `boolean` | Hayır | Kayıt bildirimi onayı (kayıt düğümü varsa). |

**Yol parametreleri**

```json
{
  "numberId": "9"
}
```

**Örnek istek**

```json
{
  "graph": {
    "nodes": [],
    "edges": []
  },
  "name": "مسیر فروش"
}
```

**Örnek yanıt**

```json
{
  "numberId": "9",
  "saved": true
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


<a id="voip-flow-delete"></a>
<details>
<summary><code>DELETE</code> <b>Tuvali silme</b> — <code>/voip/flows/{numberId}</code></summary>

<div>

`DELETE /voip/flows/{numberId}`

Anahtar yetkisi: `sms.send` · Sandbox: Hayır

Tuvali ve yayımlanmış sürümü siler.

Yanıtın gövdesi yoktur (204).

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `numberId` | path | `string` | Evet | Numara kimliği. |

**Yol parametreleri**

```json
{
  "numberId": "9"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Tuval bulunamadı veya size ait değil. |

</div>
</details>


<a id="voip-flow-publish"></a>
<details>
<summary><code>POST</code> <b>Tuvali yayımlama</b> — <code>/voip/flows/{numberId}/publish</code></summary>

<div>

`POST /voip/flows/{numberId}/publish`

Anahtar yetkisi: `sms.send` · Sandbox: Hayır

Diyagramı numaranın canlı rotasına derler.

Doğrulama hatası varsa yayımlanmaz. Sınır: dakikada 20.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `numberId` | path | `string` | Evet | Numara kimliği. |
| `recordConsent` | body | `boolean` | Hayır | Kayıt bildirimi onayı. |

**Yol parametreleri**

```json
{
  "numberId": "9"
}
```

**Örnek istek**

```json
{
  "recordConsent": true
}
```

**Örnek yanıt**

```json
{
  "numberId": "9",
  "published": true
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 400 | `validation_error` | Girdi geçersiz (ayrıntılar yanıtta). |
| 404 | `not_found` | Tuval bulunamadı veya size ait değil. |
| 429 | `rate_limited` | İstek sayısı izin verilen sınırı aştı; `Retry-After` süresinden sonra tekrar deneyin. |

</div>
</details>


<a id="voip-flow-unpublish"></a>
<details>
<summary><code>POST</code> <b>Yayından kaldırma</b> — <code>/voip/flows/{numberId}/unpublish</code></summary>

<div>

`POST /voip/flows/{numberId}/unpublish`

Anahtar yetkisi: `sms.send` · Sandbox: Hayır

Canlı rotayı kaldırır, taslak kalır.

Gelen aramalar numaranın önceki ayarına göre yanıtlanır.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `numberId` | path | `string` | Evet | Numara kimliği. |

**Yol parametreleri**

```json
{
  "numberId": "9"
}
```

**Örnek yanıt**

```json
{
  "numberId": "9",
  "published": false
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Tuval bulunamadı veya size ait değil. |

</div>
</details>


<a id="voip-flow-import"></a>
<details>
<summary><code>POST</code> <b>Mevcut rotayı tuvale aktarma</b> — <code>/voip/flows/{numberId}/import</code></summary>

<div>

`POST /voip/flows/{numberId}/import`

Anahtar yetkisi: `sms.send` · Sandbox: Hayır

Numaranın geçerli rotasını diyagrama dönüştürür.

Eski ayarlardan görsel düzenlemeye başlamak içindir. Sınır: dakikada 20.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `numberId` | path | `string` | Evet | Numara kimliği. |

**Yol parametreleri**

```json
{
  "numberId": "9"
}
```

**Örnek yanıt**

```json
{
  "numberId": "9",
  "graph": {
    "nodes": [],
    "edges": []
  }
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Numara bulunamadı veya size ait değil. |
| 429 | `rate_limited` | İstek sayısı izin verilen sınırı aştı; `Retry-After` süresinden sonra tekrar deneyin. |

</div>
</details>


<a id="voip-flow-simulate"></a>
<details>
<summary><code>POST</code> <b>Tuvalde arama simülasyonu</b> — <code>/voip/flows/{numberId}/simulate</code></summary>

<div>

`POST /voip/flows/{numberId}/simulate`

Anahtar yetkisi: `sms.read` · Sandbox: Hayır

Varsayımsal bir aramanın yolunu diyagram üzerinde izler.

Gerçek bir arama oluşturulmaz. `keys` basılan tuşları, `unanswered` yanıt vermeyen düğümleri, `at` ise varsayımsal zamanı (zaman koşulu için) belirtir. Sınır: dakikada 120.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `numberId` | path | `string` | Evet | Numara kimliği. |
| `graph` | body | `object` | Hayır | Test diyagramı; verilmezse kaydedilmiş taslak kullanılır. |
| `at` | body | `string (ISO 8601)` | Hayır | Varsayılan zaman. |
| `keys` | body | `string[]` | Hayır | Basılan tuşlar, sırasıyla. |
| `unanswered` | body | `string[]` | Hayır | Yanıt vermeyen düğümlerin kimlikleri. |

**Yol parametreleri**

```json
{
  "numberId": "9"
}
```

**Örnek istek**

```json
{
  "keys": [
    "1"
  ],
  "at": "2026-11-01T09:00:00Z"
}
```

**Örnek yanıt**

```json
{
  "steps": [
    {
      "node": "start"
    },
    {
      "node": "menu",
      "key": "1"
    },
    {
      "node": "ring-group"
    }
  ],
  "outcome": "answered"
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


<a id="voip-flow-check"></a>
<details>
<summary><code>POST</code> <b>Diyagramı doğrulama</b> — <code>/voip/flows/check</code></summary>

<div>

`POST /voip/flows/check`

Anahtar yetkisi: `sms.read` · Sandbox: Hayır

Diyagramı kaydetmeden denetler.

Hatalar ve uyarılar, düğüm kimliğiyle birlikte. Sınır: dakikada 120.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `graph` | body | `object` | Evet | Tuval diyagramı: `nodes` ve `edges` (yapısı «Arama tuvali» rehberinde). |
| `numberId` | body | `string` | Hayır | Numara (kaynaklarını denetlemek için). |

**Örnek istek**

```json
{
  "graph": {
    "nodes": [],
    "edges": []
  }
}
```

**Örnek yanıt**

```json
{
  "ok": true,
  "errors": [],
  "warnings": []
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 429 | `rate_limited` | İstek sayısı izin verilen sınırı aştı; `Retry-After` süresinden sonra tekrar deneyin. |

</div>
</details>


<a id="voip-flow-layout"></a>
<details>
<summary><code>POST</code> <b>Diyagramın otomatik yerleşimi</b> — <code>/voip/flows/layout</code></summary>

<div>

`POST /voip/flows/layout`

Anahtar yetkisi: `sms.read` · Sandbox: Hayır

Düğüm koordinatlarını düzenler.

Yalnızca düğümlerin konumu değişir. Sınır: dakikada 60.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `graph` | body | `object` | Evet | Tuval diyagramı: `nodes` ve `edges` (yapısı «Arama tuvali» rehberinde). |

**Örnek istek**

```json
{
  "graph": {
    "nodes": [],
    "edges": []
  }
}
```

**Örnek yanıt**

```json
{
  "graph": {
    "nodes": [],
    "edges": []
  }
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 429 | `rate_limited` | İstek sayısı izin verilen sınırı aştı; `Retry-After` süresinden sonra tekrar deneyin. |

</div>
</details>


<a id="voip-flow-ai"></a>
<details>
<summary><code>POST</code> <b>Akıllı tuval taslağı</b> — <code>/voip/flows/ai/draft</code></summary>

<div>

`POST /voip/flows/ai/draft`

Anahtar yetkisi: `sms.send` · Sandbox: Hayır

Farsça bir açıklamadan diyagram önerir.

Örneğin “mesai saatlerinde desteğe bağlansın, sonrasında sesli mesaj”. Ücreti yapay zekâ kredisinden düşülür; saatlik bir sınırı vardır.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `prompt` | body | `string` | Evet | Akışın açıklaması (5 ile birkaç bin karakter arası). |
| `graph` | body | `object` | Hayır | Düzeltilecek mevcut diyagram. |

**Örnek istek**

```json
{
  "prompt": "ساعت ۸ تا ۱۷ به پشتیبانی وصل شود، در غیر این صورت پیام صوتی"
}
```

**Örnek yanıt**

```json
{
  "graph": {
    "nodes": [],
    "edges": []
  },
  "notes": []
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
