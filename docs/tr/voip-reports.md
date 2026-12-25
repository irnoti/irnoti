# VoIP: raporlar ve engel listesi

[← Tüm kategoriler](README.md) · [فارسی](../fa/voip-reports.md) · [English](../en/voip-reports.md) · [العربية](../ar/voip-reports.md) · **Türkçe** · [Русский](../ru/voip-reports.md)

<div>

Açmak için bir öğeye tıklayın.

</div>

<a id="voip-rep-summary"></a>
<details>
<summary><code>GET</code> <b>Arama özeti</b> — <code>/voip/reports/summary</code></summary>

<div>

`GET /voip/reports/summary`

Anahtar yetkisi: `sms.read` · Sandbox: Hayır

Aralıktaki arama sayısı ve süresi.

Yön ve duruma göre döküm ile toplam ücret.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `from` | query | `string (ISO 8601)` | Evet | Aralığın başlangıcı. |
| `to` | query | `string (ISO 8601)` | Evet | Aralığın sonu. |

**Sorgu parametreleri**

```json
{
  "from": "2026-10-01T00:00:00Z",
  "to": "2026-10-30T00:00:00Z"
}
```

**Örnek yanıt**

```json
{
  "total": 540,
  "answered": 410,
  "missed": 90,
  "failed": 40,
  "totalSeconds": 61200,
  "cost": "4200000"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 400 | `validation_error` | Girdi geçersiz (ayrıntılar yanıtta). |

</div>
</details>


<a id="voip-rep-calls"></a>
<details>
<summary><code>GET</code> <b>Arama raporu</b> — <code>/voip/reports/calls</code></summary>

<div>

`GET /voip/reports/calls`

Anahtar yetkisi: `sms.read` · Sandbox: Hayır

Filtrelerle her aramanın ayrıntısı (CDR).

Sayfalama için `before` kullanın.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `from` | query | `string (ISO 8601)` | Evet | Aralığın başlangıcı. |
| `to` | query | `string (ISO 8601)` | Evet | Aralığın sonu. |
| `direction` | query | `string` | Hayır | `in`, `out` veya `int`. |
| `status` | query | `string` | Hayır | `ringing`, `answered`, `missed` veya `failed`. |
| `cause` | query | `string` | Hayır | Kesilme nedeni. |
| `region` | query | `string` | Hayır | Bölge. |
| `q` | query | `string` | Hayır | Numaranın bir parçası. |
| `before` | query | `string` | Hayır | Yalnızca daha küçük kimlikler. |

**Sorgu parametreleri**

```json
{
  "from": "2026-10-01T00:00:00Z",
  "to": "2026-10-30T00:00:00Z"
}
```

**Örnek yanıt**

```json
[
  {
    "id": "120",
    "direction": "out",
    "from": "02112345678",
    "to": "09121234567",
    "status": "answered",
    "durationSec": 62,
    "price": "1240",
    "startedAt": "2026-10-29T10:00:00.000Z"
  }
]
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 400 | `validation_error` | Girdi geçersiz (ayrıntılar yanıtta). |

</div>
</details>


<a id="voip-rep-csv"></a>
<details>
<summary><code>GET</code> <b>Aramaların CSV çıktısı</b> — <code>/voip/reports/calls.csv</code></summary>

<div>

`GET /voip/reports/calls.csv`

Anahtar yetkisi: `sms.read` · Sandbox: Hayır

Aynı arama raporu CSV dosyası olarak.

Yanıt `text/csv` biçimindedir ve `calls.csv` adlı ek olarak gelir. Sınır: dakikada 10 istek.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `from` | query | `string (ISO 8601)` | Evet | Aralığın başlangıcı. |
| `to` | query | `string (ISO 8601)` | Evet | Aralığın sonu. |
| `direction` | query | `string` | Hayır | `in`, `out` veya `int`. |
| `status` | query | `string` | Hayır | `ringing`, `answered`, `missed` veya `failed`. |
| `cause` | query | `string` | Hayır | Kesilme nedeni. |
| `region` | query | `string` | Hayır | Bölge. |
| `q` | query | `string` | Hayır | Numaranın bir parçası. |

**Sorgu parametreleri**

```json
{
  "from": "2026-10-01T00:00:00Z",
  "to": "2026-10-30T00:00:00Z"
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


<a id="voip-block-list"></a>
<details>
<summary><code>GET</code> <b>Engel listesi</b> — <code>/voip/blocklist</code></summary>

<div>

`GET /voip/blocklist`

Anahtar yetkisi: `sms.read` · Sandbox: Hayır

Aramaları reddedilen numaralar.

Hesabınızın engellemelerini ve genel engellemeleri içerir.

**Örnek yanıt**

```json
[
  {
    "id": "9",
    "number": "09120000000",
    "reason": "مزاحم"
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


<a id="voip-block-add"></a>
<details>
<summary><code>POST</code> <b>Numarayı engelleme</b> — <code>/voip/blocklist</code></summary>

<div>

`POST /voip/blocklist`

Anahtar yetkisi: `sms.send` · Sandbox: Hayır

Numarayı engel listesine ekler.

O numaradan gelen arama reddedilir ve o numaraya giden arama önlenir.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `number` | body | `string` | Evet | Numara (5 ile 20 hane). |
| `reason` | body | `string` | Hayır | Neden (≤120). |

**Örnek istek**

```json
{
  "number": "09120000000",
  "reason": "مزاحم"
}
```

**Örnek yanıt**

```json
{
  "id": "9",
  "number": "09120000000"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 400 | `validation_error` | Girdi geçersiz (ayrıntılar yanıtta). |

</div>
</details>


<a id="voip-block-remove"></a>
<details>
<summary><code>DELETE</code> <b>Engeli kaldırma</b> — <code>/voip/blocklist/{id}</code></summary>

<div>

`DELETE /voip/blocklist/{id}`

Anahtar yetkisi: `sms.send` · Sandbox: Hayır

Numarayı engel listesinden çıkarır.

Yanıtın gövdesi yoktur (204).

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Engel kimliği. |

**Yol parametreleri**

```json
{
  "id": "9"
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


<a id="voip-pricing-mine"></a>
<details>
<summary><code>GET</code> <b>Hesabımın VoIP tarifesi</b> — <code>/voip/pricing</code></summary>

<div>

`GET /voip/pricing`

Anahtar yetkisi: `sms.read` · Sandbox: Hayır

VoIP planınız, aylık sunucu fiyatı ve ödeme durumunuz.

Tutarlar riyal cinsindendir ve dize (string) olarak döner. Dakika başı arama ücreti için `GET /voip/price` kullanın.

**Örnek yanıt**

```json
{
  "plan": "standard",
  "monthlyFee": "1500000",
  "paidUntil": "2026-11-30T00:00:00.000Z",
  "status": "active"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |

</div>
</details>
