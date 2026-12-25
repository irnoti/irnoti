# Hizmet siparişi (bölgesel, hedefli, mesajlaşma uygulaması, sesli, uluslararası)

[← Tüm kategoriler](README.md) · [فارسی](../fa/services.md) · [English](../en/services.md) · [العربية](../ar/services.md) · **Türkçe** · [Русский](../ru/services.md)

<div>

Açmak için bir öğeye tıklayın.

</div>

<a id="services-quickstart"></a>
<details>
<summary>📘 <b>Hizmet siparişi rehberi</b></summary>

<div>

`/services/{product}` yolları özel gönderimler için tek bir akış sunar: **regional** (bölgesel), **targeted** (hedefli), **peyamap** (Peyamap), **lbs** (konum tabanlı), **smart** (akıllı), **messenger** (mesajlaşma uygulaması), **voice** (sesli) ve **international** (uluslararası).

1. `GET /services/availability` ve `GET /services/prices` yanıtlarını okuyun.
2. `POST /services/{product}/quote` ile fiyatı alın (bakiye kesilmez).
3. `POST /services/{product}` ile siparişi oluşturun.
4. `GET /services/{product}/{id}` ile takip edin veya `/refresh` ile durumu sağlayıcıdan yenileyin.

Bazı ürünler hesap için özelliğin etkinleştirilmesini ve kimlik doğrulaması gerektirir.

</div>
</details>


<a id="services-availability"></a>
<details>
<summary><code>GET</code> <b>Etkin hizmetler</b> — <code>/services/availability</code></summary>

<div>

`GET /services/availability`

Anahtar yetkisi: `sms.read` · Sandbox: Hayır

Hangi sipariş hizmetlerinin kullanılabilir olduğu.

Ürünler: `regional`, `targeted`, `peyamap`, `lbs`, `keywords`, `p2p`, `voicefile`, `voiceupload`, `smart`, `messenger`, `voice`, `international`.

**Örnek yanıt**

```json
{
  "regional": true,
  "voice": true
}
```

</div>
</details>


<a id="services-prices"></a>
<details>
<summary><code>GET</code> <b>Hizmet tarifesi</b> — <code>/services/prices</code></summary>

<div>

`GET /services/prices`

Anahtar yetkisi: `sms.read` · Sandbox: Hayır

Kullanıcı grubunuz için her ürünün birim fiyatı.

Tutarlar riyal cinsinden ve dizedir. Uluslararası hedeflerin ücretleri `GET /services/international/rates` içindedir.

**Örnek yanıt**

```json
{
  "regional": "260",
  "targeted": "300"
}
```

</div>
</details>


<a id="services-intl-rates"></a>
<details>
<summary><code>GET</code> <b>Uluslararası SMS ücretleri</b> — <code>/services/international/rates</code></summary>

<div>

`GET /services/international/rates`

Anahtar yetkisi: `sms.read` · Sandbox: Hayır

Hedefler ve her SMS parçasının fiyatı.

`POST /services/international` öncesinde hedef ücretini bu listeden görün.

**Örnek yanıt**

```json
{
  "items": [
    {
      "code": "TR",
      "name": "ترکیه",
      "pricePerPart": "900"
    }
  ]
}
```

</div>
</details>


<a id="services-voicefiles"></a>
<details>
<summary><code>GET</code> <b>Hazır sesli mesajlar</b> — <code>/services/voicefile/files</code></summary>

<div>

`GET /services/voicefile/files`

Anahtar yetkisi: `sms.read` · Sandbox: Hayır

`fileId` ve başlığıyla çalınabilir hazır sesli mesajların listesi.

Her numaraya aramayla çalınması için `fileId` değerini `POST /services/voicefile` isteğinde gönderin.

**Örnek yanıt**

```json
[
  {
    "fileId": 12,
    "title": "یادآوری قسط"
  }
]
```

</div>
</details>


<a id="services-smart-apps"></a>
<details>
<summary><code>GET</code> <b>Akıllı gönderim için bildirim uygulamaları</b> — <code>/services/smart/apps</code></summary>

<div>

`GET /services/smart/apps`

Anahtar yetkisi: `sms.read` · Sandbox: Hayır

Akıllı gönderimin bildirim yolladığı kişisel SDK uygulamalarınız.

`id` değerini `smart` siparişinin `appId` alanında gönderin.

**Örnek yanıt**

```json
[
  {
    "id": "3",
    "name": "اپ فروشگاه"
  }
]
```

</div>
</details>


<a id="services-route"></a>
<details>
<summary><code>GET</code> <b>Hizmetin gönderim hattı</b> — <code>/services/{product}/route</code></summary>

<div>

`GET /services/{product}/route`

Anahtar yetkisi: `sms.read` · Sandbox: Hayır

Bu hizmet için gönderim hattını kendiniz mi seçiyorsunuz ve hangi hatlar arasından.

Yalnızca `regional`, `targeted`, `peyamap`, `keywords` ve `p2p` için. `pickLine` true ise `lines` içinden birini siparişin `lineNumber` alanında gönderin; aksi halde hattı yönetim belirlemiştir.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `product` | path | `string` | Evet |  |

**Örnek yanıt**

```json
{
  "routed": true,
  "pickLine": true,
  "lines": [
    "30001234"
  ],
  "defaultLine": null
}
```

</div>
</details>


<a id="services-audience"></a>
<details>
<summary><code>GET</code> <b>Mevcut hedef kitle sayısı</b> — <code>/services/{product}/audience</code></summary>

<div>

`GET /services/{product}/audience`

Anahtar yetkisi: `sms.read` · Sandbox: Hayır

Bölgesel ve hedefli gönderim için, filtreye göre sağlayıcının veri bankasındaki kişi sayısını verir.

Sorgu parametreleri: `province`, `city`, `gender` (male|female), `operator` (mci|irancell|rightel), `ageFrom`, `ageTo`, `postalCode` (3 ile 5 hane, `peyamap` için). Sağlayıcı söyleyemiyorsa `total` null olur.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `product` | path | `string` | Evet |  |

**Örnek yanıt**

```json
{
  "total": 832572
}
```

</div>
</details>


<a id="services-quote"></a>
<details>
<summary><code>POST</code> <b>Sipariş fiyat tahmini</b> — <code>/services/{product}/quote</code></summary>

<div>

`POST /services/{product}/quote`

Anahtar yetkisi: `sms.read` · Sandbox: Hayır

Kayıt oluşturmadan ve bakiye kesmeden sipariş fiyatını verir.

Gövde, ilgili ürünün sipariş kaydıyla aynıdır. Ürün: `regional`, `targeted`, `peyamap`, `lbs`, `keywords`, `p2p`, `voicefile`, `voiceupload`, `smart`, `messenger`, `voice` veya `international`. Hizmet kullanıcı için etkin değilse erişim hatası alırsınız.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `product` | path | `string` | Evet | Ürün adı. |
| `text` | body | `string` | Evet | Mesaj metni (en fazla 900 karakter; sesli için en fazla 300). |

**Yol parametreleri**

```json
{
  "product": "regional"
}
```

**Örnek istek**

```json
{
  "province": "تهران",
  "count": 1000,
  "text": "تخفیف ویژه"
}
```

**Örnek yanıt**

```json
{
  "quantity": 1000,
  "unitPrice": "260",
  "total": "260000"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 400 | `validation_error` | Ürün parametreleri geçersiz. |

</div>
</details>


<a id="services-create"></a>
<details>
<summary><code>POST</code> <b>Hizmet siparişi oluşturma</b> — <code>/services/{product}</code></summary>

<div>

`POST /services/{product}`

Anahtar yetkisi: `sms.send` · Sandbox: Hayır

Siparişi kaydeder ve ücreti cüzdandan keser.

Gövde alanları ürüne bağlıdır: `regional` (`province`, `city?`, `count`, `text`, `scheduledAt?`, `lineNumber?` yalnızca yönetici hat seçimini kullanıcıya bıraktıysa), `targeted` (`gender`, `ageFrom`, `ageTo`, `province`, `operator`, `job` gibi hedef kitle filtreleri + `count`, `text`), `peyamap` (`operator`, `areas[]`, `text`), `voiceupload` (`mediaId` `POST /media?purpose=voice_message` ile yüklenen ses dosyası, `recipients[]`, `note?`; operatör elle gönderir ve sipariş bitene kadar `processing` kalır), `voicefile` (`fileId` `GET /services/voicefile/files` yanıtından, `recipients[]`; arama başına ücret, `voice` özelliği), `keywords` (`text` içinde %değişkenadı%, `mobile` ve `vars` içeren `rows[]`, `lineNumber?`), `p2p` (her biri `text` ve `recipients[]` içeren `peers[]`; her peer ayrı bir sipariş oluşturur ve yanıt `{orders}` olur), `lbs` (`text`, `count`, `latitude`, `longitude`, `radius` 200 ile 50000 metre arası, ISO biçiminde `startsAt`, `endsAt`, `address?`, `enter|present|exit` değerli `moment?`, `all|male|female` değerli `gender?`, `all|android|ios` değerli `device?`, `ageFrom?`, `ageTo?`), `smart` (`recipients[]`, SMS `text`, `appId`, `pushTitle?`, `pushBody?`, `waitMinutes` 5 ile 1440 arası, `delivered|clicked` değerli `seenBy`; önce uygulama bildirimi, süre sonunda yalnızca görmeyenlere SMS, peşin kesinti yapılmaz) ve `voice` / `international` (en fazla 10.000 numaralı `recipients[]` + `text`) ile `messenger` (`channel`, `recipients[]`, `text`). Bölgesel/hedefli adet 100 ile 1.000.000 arasıdır. Sınır: dakikada 30 sipariş.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `product` | path | `string` | Evet | Ürün adı. |
| `text` | body | `string` | Evet | Mesaj metni. |
| `count` | body | `integer` | Hayır | Hedef kitle sayısı (bölgesel/hedefli). |
| `recipients` | body | `string[]` | Hayır | Numaralar (smart, voice, messenger, international). |
| `scheduledAt` | body | `string` | Hayır | ISO 8601 (UTC) biçiminde gönderim zamanı. |

**Yol parametreleri**

```json
{
  "product": "smart"
}
```

**Örnek istek**

```json
{
  "recipients": [
    "09121234567"
  ],
  "text": "سلام"
}
```

**Örnek yanıt**

```json
{
  "id": "61",
  "status": "pending"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 402 | `insufficient_balance` | Bakiye yetersiz. |
| 403 | `kyc_required` | Kimlik doğrulaması gerekli. |

</div>
</details>


<a id="services-list"></a>
<details>
<summary><code>GET</code> <b>Bir hizmetin siparişleri</b> — <code>/services/{product}</code></summary>

<div>

`GET /services/{product}`

Anahtar yetkisi: `sms.read` · Sandbox: Hayır

Bir ürüne ait siparişleriniz.

Bilinmeyen ürün 404 verir.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `product` | path | `string` | Evet | Ürün adı. |

**Yol parametreleri**

```json
{
  "product": "smart"
}
```

**Örnek yanıt**

```json
{
  "items": [
    {
      "id": "61",
      "status": "delivered"
    }
  ]
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 404 | `not_found` | Bilinmeyen ürün. |

</div>
</details>


<a id="services-get"></a>
<details>
<summary><code>GET</code> <b>Sipariş ayrıntıları</b> — <code>/services/{product}/{id}</code></summary>

<div>

`GET /services/{product}/{id}`

Anahtar yetkisi: `sms.read` · Sandbox: Hayır

Bir siparişin durumu.

Durumu sağlayıcıdan güncellemek için `POST /services/{product}/{id}/refresh`, iptal için `POST /services/{product}/{id}/cancel` çağrısını yapın (`sms.send` kapsamı).

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `product` | path | `string` | Evet | Ürün adı. |
| `id` | path | `string` | Evet | Sipariş kimliği. |

**Yol parametreleri**

```json
{
  "product": "smart",
  "id": "61"
}
```

**Örnek yanıt**

```json
{
  "id": "61",
  "status": "delivered"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 404 | `not_found` | Sipariş bulunamadı. |

</div>
</details>


<a id="services-refresh"></a>
<details>
<summary><code>POST</code> <b>Sipariş durumunu güncelleme</b> — <code>/services/{product}/{id}/refresh</code></summary>

<div>

`POST /services/{product}/{id}/refresh`

Anahtar yetkisi: `sms.read` · Sandbox: Hayır

Bir siparişin durumunu tedarikçiden yeniden sorar.

Sipariş sonucunu beklediğiniz durumlar içindir. Ürünler, `GET /services/availability` yanıtındaki değerlerdir.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `product` | path | `string` | Evet | Ürün türü. |
| `id` | path | `string` | Evet | Sipariş kimliği. |

**Yol parametreleri**

```json
{
  "product": "targeted",
  "id": "15"
}
```

**Örnek yanıt**

```json
{
  "id": "15",
  "status": "processing"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Sipariş bulunamadı veya size ait değil. |

</div>
</details>


<a id="services-cancel"></a>
<details>
<summary><code>POST</code> <b>Siparişi iptal etme</b> — <code>/services/{product}/{id}/cancel</code></summary>

<div>

`POST /services/{product}/{id}/cancel`

Anahtar yetkisi: `sms.send` · Sandbox: Hayır

Henüz yürütülmemiş siparişi iptal eder ve ücreti iade eder.

Yalnızca bekleyen siparişler iptal edilebilir.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `product` | path | `string` | Evet | Ürün türü. |
| `id` | path | `string` | Evet | Sipariş kimliği. |

**Yol parametreleri**

```json
{
  "product": "targeted",
  "id": "15"
}
```

**Örnek yanıt**

```json
{
  "id": "15",
  "status": "cancelled",
  "refunded": "250000"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Sipariş bulunamadı veya size ait değil. |
| 409 | `conflict` | Sipariş artık iptal edilemez. |

</div>
</details>
