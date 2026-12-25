# Bağlantı oluşturucu, tıklama takibi ve A/B testi

[← Tüm kategoriler](README.md) · [فارسی](../fa/linktracker.md) · [English](../en/linktracker.md) · [العربية](../ar/linktracker.md) · **Türkçe** · [Русский](../ru/linktracker.md)

<div>

Açmak için bir öğeye tıklayın.

</div>

<a id="linktracker-quickstart"></a>
<details>
<summary>📘 <b>Kısa bağlantı ve A/B testi</b></summary>

<div>

Her alıcı benzersiz bir kısa bağlantı alır; tıklamalar sayılır.

```bash
curl -X POST https://api.irnoti.com/v1/link-tracker/send -H "Authorization: Bearer $API_KEY" -H "Content-Type: application/json" \
  -d '{"lineId":"1","text":"Özel indirim: {link}","url":"https://shop.example.com/offer","to":["09121234567"]}'
```

**A/B testi:** `variants` içinde en fazla iki sürüm daha verin. Kitlenin bir kısmı bekletilir ve belirlenen süreden sonra kazanan sürüm geri kalanlara gönderilir; tıklama oranı raporu: `GET /link-tracker/campaigns/{batchId}`. Hemen karar vermek için: `POST /link-tracker/holdouts/{id}/send-now`.

</div>
</details>


<a id="lt-send"></a>
<details>
<summary><code>POST</code> <b>Takip edilen kısa bağlantıyla gönderim</b> — <code>/link-tracker/send</code></summary>

<div>

`POST /link-tracker/send`

Anahtar yetkisi: `sms.send` · Sandbox: Hayır

Her alıcıya benzersiz kısa bağlantı içeren SMS; tıklamalar sayılır ve A/B testi yapabilirsiniz.

Metin, bağlantının yerini `{link}` ile göstermelidir. Her alıcı için 8 karakterlik bir kod üretilir ve `https://…/l/{code}` tıklamayı kaydettikten sonra `url` adresine yönlendirir.

**A/B testi:** `variants` içinde en fazla iki sürüm daha verin. Hedef kitlenin bir bölümü (`holdoutPercent`, 10 ile 70 arası) bekletilir; `decideAfterMinutes` süresinden (15 ile 10.080 dakika) sonra en çok tıklama alan sürüm kalanlara gönderilir. `POST /link-tracker/holdouts/{id}/send-now` ile daha erken karar verebilirsiniz.

Tam hesap doğrulaması ve kullanıcı grubunuzda «Bağlantı oluşturucu» özelliği gerekir. Sınır: dakikada 60 istek.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `lineId` | body | `string` | Evet | Gönderici hat kimliği. |
| `text` | body | `string` | Evet | `{link}` içeren mesaj metni (en fazla 900 karakter). |
| `url` | body | `string` | Evet | Hedef adres (http/https, en fazla 500 karakter). |
| `variants` | body | `string[]` | Hayır | A/B testi için metnin en fazla 2 sürümü daha. |
| `holdoutPercent` | body | `integer` | Hayır | Testin kazananını göndermek üzere bekletilen hedef kitle yüzdesi (10 ile 70 arası). |
| `decideAfterMinutes` | body | `integer` | Hayır | Kazananın kaç dakika sonra belirleneceği (15 ile 10.080 arası). |
| `to` | body | `string[]` | Hayır | Alıcı numaraları (en fazla 10.000). |
| `groupIds` | body | `string[]` | Hayır | Telefon rehberi grupları. `to` veya `groupIds` alanlarından en az biri zorunludur. |

**Örnek istek**

```json
{
  "lineId": "1",
  "text": "تخفیف ویژه: {link}",
  "url": "https://shop.example.com/offer",
  "variants": [
    "فقط امروز! {link}"
  ],
  "holdoutPercent": 30,
  "decideAfterMinutes": 120,
  "to": [
    "09121234567"
  ]
}
```

**Örnek yanıt**

```json
{
  "batchId": "930",
  "count": 1,
  "totalPrice": "980",
  "holdout": 0
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 400 | `validation_error` | Girdi geçersiz (ayrıntılar yanıtta). |
| 402 | `insufficient_balance` | Bakiye yetersiz. |
| 403 | `feature_locked` | Kullanıcı grubunuz için bağlantı oluşturucu özelliği etkin değil veya kimlik doğrulaması tamamlanmamış. |
| 429 | `rate_limited` | İstek sayısı izin verilen sınırı aştı; `Retry-After` süresinden sonra tekrar deneyin. |

</div>
</details>


<a id="lt-holdouts"></a>
<details>
<summary><code>GET</code> <b>Karar bekleyen testler</b> — <code>/link-tracker/holdouts</code></summary>

<div>

`GET /link-tracker/holdouts`

Anahtar yetkisi: `sms.read` · Sandbox: Hayır

Kazananı henüz belirlenmemiş A/B testleri.

Her test için kimlik, kaynak grup, bekletilen sayı ve otomatik karar zamanı döner.

**Örnek yanıt**

```json
[
  {
    "id": "12",
    "batchId": "930",
    "held": 150,
    "decideAt": "2026-10-30T12:00:00.000Z"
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


<a id="lt-holdout-now"></a>
<details>
<summary><code>POST</code> <b>Test kazananını hemen belirleme</b> — <code>/link-tracker/holdouts/{id}/send-now</code></summary>

<div>

`POST /link-tracker/holdouts/{id}/send-now`

Anahtar yetkisi: `sms.send` · Sandbox: Hayır

Kazananı hemen seçer ve bekletilen hedef kitleye gönderir.

O ana kadar tıklama oranı en yüksek olan sürüm kazanır.

**Yanıt alanları:** `winner` kazanan sürüm (`A`, `B`, …), `followBatchId` ikinci gönderim grubunun kimliği.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Test kimliği (`GET /link-tracker/holdouts` yanıtından). |

**Yol parametreleri**

```json
{
  "id": "12"
}
```

**Örnek yanıt**

```json
{
  "winner": "B",
  "followBatchId": "931"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Test bulunamadı veya size ait değil. |
| 402 | `insufficient_balance` | Bakiye yetersiz. |

</div>
</details>


<a id="lt-campaigns"></a>
<details>
<summary><code>GET</code> <b>Bağlantılı kampanyalar</b> — <code>/link-tracker/campaigns</code></summary>

<div>

`GET /link-tracker/campaigns`

Anahtar yetkisi: `sms.read` · Sandbox: Hayır

Bağlantı ve tıklama sayılarıyla takip edilen gönderimlerin listesi.

Her satır bir gruptur (`batchId`); her birinin ayrıntısını `GET /link-tracker/campaigns/{batchId}` ile görün.

**Örnek yanıt**

```json
[
  {
    "batchId": "930",
    "links": 1000,
    "uniqueClicks": 214,
    "createdAt": "2026-10-30T10:00:00.000Z"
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


<a id="lt-campaign"></a>
<details>
<summary><code>GET</code> <b>Bağlantılı kampanya raporu</b> — <code>/link-tracker/campaigns/{batchId}</code></summary>

<div>

`GET /link-tracker/campaigns/{batchId}`

Anahtar yetkisi: `sms.read` · Sandbox: Hayır

Her sürümün tıklama oranı ile ülke, cihaz ve saat dağılımı.

Benzersiz tıklamalar her alıcı için bir kez sayılır (botlar ve önizlemeler çıkarılır). `ctr` bir ondalık basamaklı yüzdedir.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `batchId` | path | `string` | Evet | Grup kimliği. |

**Yol parametreleri**

```json
{
  "batchId": "930"
}
```

**Örnek yanıt**

```json
{
  "variants": [
    {
      "variant": "A",
      "links": 350,
      "uniqueClicks": 61,
      "ctr": 17.4
    },
    {
      "variant": "B",
      "links": 350,
      "uniqueClicks": 88,
      "ctr": 25.1
    }
  ],
  "countries": [
    {
      "key": "IR",
      "count": 140
    }
  ]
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
