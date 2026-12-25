# Numara bankası (hedefli gönderim)

[← Tüm kategoriler](README.md) · [فارسی](../fa/numberbank.md) · [English](../en/numberbank.md) · [العربية](../ar/numberbank.md) · **Türkçe** · [Русский](../ru/numberbank.md)

<div>

Açmak için bir öğeye tıklayın.

</div>

<a id="nb-list"></a>
<details>
<summary><code>GET</code> <b>Numara bankalarının listesi</b> — <code>/number-banks</code></summary>

<div>

`GET /number-banks`

Anahtar yetkisi: `sms.read` · Sandbox: Hayır

Rehberinizin dışındaki kişilere hedefli gönderim için kullanılabilir numara bankaları.

Her banka: ad, kategori, açıklama, etiketler, etkin numara sayısı ve numara başına ücret (riyal). Numaralar size gösterilmez; yalnızca filtreyle belirli sayıda numaraya gönderim yapabilirsiniz.

**Örnek yanıt**

```json
[
  {
    "id": "3",
    "name": "مشتریان تهران",
    "category": "فروشگاه",
    "description": null,
    "tags": [
      "تهران"
    ],
    "available": 48210,
    "feePerNumber": "20"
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


<a id="nb-facets"></a>
<details>
<summary><code>GET</code> <b>Banka filtreleri</b> — <code>/number-banks/{id}/facets</code></summary>

<div>

`GET /number-banks/{id}/facets`

Anahtar yetkisi: `sms.read` · Sandbox: Hayır

Seçilebilir değerler (operatör, il, şehir, etiket) ve her birinin sayısı.

`POST /number-banks/quote|send` filtresi oluşturmak için kullanılır.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Banka kimliği. |

**Yol parametreleri**

```json
{
  "id": "3"
}
```

**Örnek yanıt**

```json
{
  "operators": [
    {
      "key": "mci",
      "count": 21000
    }
  ],
  "provinces": [
    {
      "key": "تهران",
      "count": 30100
    }
  ],
  "cities": [],
  "tags": []
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Banka bulunamadı veya size ait değil. |

</div>
</details>


<a id="nb-quote"></a>
<details>
<summary><code>POST</code> <b>Bankadan gönderim ücreti tahmini</b> — <code>/number-banks/quote</code></summary>

<div>

`POST /number-banks/quote`

Anahtar yetkisi: `sms.read` · Sandbox: Hayır

Filtrelenmiş `count` numaraya gönderim ücretini, gönderim yapmadan hesaplar.

**Yanıt alanları:** `available` filtreyle eşleşen numara sayısı, `parts` SMS parça sayısı, `smsPriceEach` her SMS'in fiyatı, `estimatedSms` SMS toplamı, `fee` banka ücreti ve `estimatedTotal` genel toplam (tümü riyal ve dize).

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `bankId` | body | `string` | Evet | Banka kimliği. |
| `count` | body | `integer` | Evet | Hedef numara sayısı. |
| `filters` | body | `object` | Hayır | `{ operator?: mci\|irancell\|rightel\|other, province?, city?, tag? }`; tüm koşullar birlikte uygulanır. |
| `lineId` | body | `string` | Evet | Gönderici hat. |
| `text` | body | `string` | Evet | Mesaj metni (en fazla 1000 karakter). |

**Örnek istek**

```json
{
  "bankId": "3",
  "count": 1000,
  "filters": {
    "operator": "mci",
    "province": "تهران"
  },
  "lineId": "1",
  "text": "سلام، تخفیف ویژه!"
}
```

**Örnek yanıt**

```json
{
  "available": 21000,
  "parts": 1,
  "smsPriceEach": "980",
  "estimatedSms": "980000",
  "fee": "20000",
  "estimatedTotal": "1000000"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 400 | `validation_error` | Girdi geçersiz (ayrıntılar yanıtta). |
| 404 | `not_found` | Banka bulunamadı veya size ait değil. |

</div>
</details>


<a id="nb-send"></a>
<details>
<summary><code>POST</code> <b>Banka numaralarına gönderim</b> — <code>/number-banks/send</code></summary>

<div>

`POST /number-banks/send`

Anahtar yetkisi: `sms.send` · Sandbox: Hayır

Mesajı bankadan filtrelenen `count` numaraya gönderir; banka ücreti ve SMS ücreti birlikte kesilir.

Ücret kesildikten sonra gönderim reddedilirse banka ücreti iade edilir. Engel listesindeki / aboneliğini iptal etmiş alıcılar çıkarılır. Tam kimlik doğrulaması gerekir.

**Yanıt alanları:** `batchId`, `count`, `smsPrice` ve `fee` (riyal, dize) ile `replayed`.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `bankId` | body | `string` | Evet | Banka kimliği. |
| `count` | body | `integer` | Evet | Hedef numara sayısı. |
| `filters` | body | `object` | Hayır | `{ operator?: mci\|irancell\|rightel\|other, province?, city?, tag? }`; tüm koşullar birlikte uygulanır. |
| `lineId` | body | `string` | Evet | Gönderici hat. |
| `text` | body | `string` | Evet | Mesaj metni. |
| `Idempotency-Key` | header | `string` | Hayır | Benzersiz anahtar (en fazla 100 karakter). Aynı anahtarla yeniden gönderim yinelenen iş oluşturmaz, önceki sonucu döndürür. |

**Başlıklar**

```json
{
  "Idempotency-Key": "nb-77"
}
```

**Örnek istek**

```json
{
  "bankId": "3",
  "count": 1000,
  "filters": {
    "operator": "mci"
  },
  "lineId": "1",
  "text": "سلام، تخفیف ویژه!"
}
```

**Örnek yanıt**

```json
{
  "batchId": "940",
  "count": 1000,
  "smsPrice": "980000",
  "fee": "20000",
  "replayed": false
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 400 | `validation_error` | Girdi geçersiz (ayrıntılar yanıtta). |
| 402 | `insufficient_balance` | Bakiye yetersiz. |
| 404 | `not_found` | Banka bulunamadı veya size ait değil. |

</div>
</details>
