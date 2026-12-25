# Bot oluşturucu (Telegram ve Bale)

[← Tüm kategoriler](README.md) · [فارسی](../fa/bot.md) · [English](../en/bot.md) · [العربية](../ar/bot.md) · **Türkçe** · [Русский](../ru/bot.md)

<div>

Açmak için bir öğeye tıklayın.

</div>

<a id="bot-quickstart"></a>
<details>
<summary>📘 <b>Bot oluşturucuya hızlı başlangıç</b></summary>

<div>

Bot oluşturucu, kendi token'ınızla bir Telegram veya Bale botu kurar ve mesaj ile doğrulama kodu göndermeye hazır hale getirir.

## 1. Anahtar
`bot.read` (okuma) ve `bot.send` (gönderme) kapsamlarıyla bir anahtar oluşturun.

## 2. Botlar
```bash
curl https://api.irnoti.com/v1/botbuilder/bots -H "Authorization: Bearer $API_KEY"
```
Bot oluşturma ve yenileme (fiyat ve tür) panelden yapılır; `joinUrl` katılım bağlantısıdır ve her kampanya için bir `ref` etiketi ekleyebilirsiniz (`…/b/ab12cd/ig-campaign`).

## 3. Mesaj gönderme
```bash
curl -X POST https://api.irnoti.com/v1/botbuilder/bots/5/send \
  -H "Authorization: Bearer $API_KEY" -H "Content-Type: application/json" -H "Idempotency-Key: order-18" \
  -d '{"to":{"phone":"09121234567"},"message":{"text":"Siparişiniz gönderildi ✅"}}'
```
`to`, `chatId`, `ref`, `phone` veya `all` alanlarından tam olarak birini içerir. Abonenin botu daha önce başlatmış olması gerekir.

## 4. Doğrulama kodu
`POST …/otp` 4 ile 8 haneli bir kod gönderir ve kullanıcının girdiğiyle karşılaştırabilmeniz için kodu yanıtta döndürür; bot kullanıcıları için SMS'e ucuz bir alternatiftir.

</div>
</details>


<a id="bot-info"></a>
<details>
<summary><code>GET</code> <b>Bot oluşturucu bilgisi</b> — <code>/botbuilder/info</code></summary>

<div>

`GET /botbuilder/info`

Anahtar yetkisi: `bot.read` · Sandbox: Hayır

Bot türleri, tarife ve hesap sınırlarınız.

Bot oluşturma seçeneklerini (tanıtım, mağaza, …), her türün aylık fiyatını ve yenileme sürelerini (1, 3, 6 veya 12 ay) göstermek için.

**Örnek yanıt**

```json
{
  "kinds": [
    {
      "kind": "shop",
      "label": "فروشگاهی",
      "monthlyFee": "300000"
    }
  ],
  "termMonths": [
    1,
    3,
    6,
    12
  ]
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |

</div>
</details>


<a id="bot-list"></a>
<details>
<summary><code>GET</code> <b>Bot listesi</b> — <code>/botbuilder/bots</code></summary>

<div>

`GET /botbuilder/bots`

Anahtar yetkisi: `bot.read` · Sandbox: Hayır

Bot oluşturucuyla yapılan botlar.

Her bot: kimlik, kanal (`telegram`/`bale`), ad ve kullanıcı adı, durum (`active`/`paused`), tür, abonelik bitiş tarihi (`paidUntil`), katılım bağlantısı (`joinUrl`), doğrudan bağlantı ve abone sayısı. Eşleştirilmiş bot (Telegram+Bale) `pair` altında gelir.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `projectId` | query | `string` | Hayır | Yalnızca tek bir projenin botları. |

**Örnek yanıt**

```json
[
  {
    "id": "5",
    "projectId": null,
    "channel": "telegram",
    "name": "فروشگاه من",
    "username": "my_shop_bot",
    "status": "active",
    "kind": "shop",
    "kindLabel": "فروشگاهی",
    "paidUntil": "2026-12-01T00:00:00.000Z",
    "expired": false,
    "joinUrl": "https://irnoti.com/b/ab12cd",
    "directUrl": "https://t.me/my_shop_bot",
    "subscribers": 124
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


<a id="bot-get"></a>
<details>
<summary><code>GET</code> <b>Bot ayrıntıları</b> — <code>/botbuilder/bots/{id}</code></summary>

<div>

`GET /botbuilder/bots/{id}`

Anahtar yetkisi: `bot.read` · Sandbox: Hayır

Bir botun bilgileri.

Liste öğesiyle aynı yapıdadır; ayrıca karşılama ve yardım metnini içerir.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Bot kimliği. |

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
  "channel": "telegram",
  "name": "فروشگاه من",
  "status": "active",
  "welcomeText": "خوش آمدید!",
  "helpText": null,
  "subscribers": 124
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Bot bulunamadı veya size ait değil. |

</div>
</details>


<a id="bot-customers"></a>
<details>
<summary><code>GET</code> <b>Bot müşterileri</b> — <code>/botbuilder/bots/{id}/customers</code></summary>

<div>

`GET /botbuilder/bots/{id}/customers`

Anahtar yetkisi: `bot.read` · Sandbox: Hayır

Kayıt olan müşteriler (ad, telefon, adres).

`q` ile aranır, `take`/`before` ile sayfalanır.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Bot kimliği. |
| `q` | query | `string` | Hayır | Arama ifadesi. |
| `take` | query | `integer` | Hayır | Adet. |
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
    "id": "71",
    "fullName": "علی رضایی",
    "phone": "09121234567",
    "address": "تهران"
  }
]
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Bot bulunamadı veya size ait değil. |

</div>
</details>


<a id="bot-subscribers"></a>
<details>
<summary><code>GET</code> <b>Bot aboneleri</b> — <code>/botbuilder/bots/{id}/subscribers</code></summary>

<div>

`GET /botbuilder/bots/{id}/subscribers`

Anahtar yetkisi: `bot.read` · Sandbox: Hayır

Botu başlatan kullanıcılar.

En yeniler önce; `take`/`before` ile sayfalama.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Bot kimliği. |
| `take` | query | `integer` | Hayır | Adet. |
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
    "id": "901",
    "chatId": "123456",
    "username": "ali",
    "firstName": "علی",
    "ref": "ig-campaign",
    "status": "active",
    "joinedAt": "2026-10-01T09:00:00.000Z",
    "phone": null,
    "fullName": null,
    "address": null
  }
]
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Bot bulunamadı veya size ait değil. |

</div>
</details>


<a id="bot-messages"></a>
<details>
<summary><code>GET</code> <b>Botun gönderdiği mesajlar</b> — <code>/botbuilder/bots/{id}/messages</code></summary>

<div>

`GET /botbuilder/bots/{id}/messages`

Anahtar yetkisi: `bot.read` · Sandbox: Hayır

Botun gönderdiği mesajların geçmişi.

Her satır: durum (`queued`/`sent`/`failed`), hata ve ücret (riyal, dize).

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Bot kimliği. |
| `take` | query | `integer` | Hayır | Adet (en fazla 200). |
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
    "id": "3301",
    "chatId": "123456",
    "kind": "text",
    "status": "sent",
    "error": null,
    "price": "0",
    "createdAt": "2026-10-30T10:00:00.000Z"
  }
]
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Bot bulunamadı veya size ait değil. |

</div>
</details>


<a id="bot-stats"></a>
<details>
<summary><code>GET</code> <b>Bot gönderim istatistikleri</b> — <code>/botbuilder/bots/{id}/stats</code></summary>

<div>

`GET /botbuilder/bots/{id}/stats`

Anahtar yetkisi: `bot.read` · Sandbox: Hayır

Gönderilen, başarısız ve kuyruktaki mesaj sayıları.

Tam sayılar.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Bot kimliği. |

**Yol parametreleri**

```json
{
  "id": "5"
}
```

**Örnek yanıt**

```json
{
  "sent": 1200,
  "failed": 14,
  "queued": 0
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Bot bulunamadı veya size ait değil. |

</div>
</details>


<a id="bot-shop-orders"></a>
<details>
<summary><code>GET</code> <b>Bot mağazası siparişleri</b> — <code>/botbuilder/bots/{id}/shop/orders</code></summary>

<div>

`GET /botbuilder/bots/{id}/shop/orders`

Anahtar yetkisi: `bot.read` · Sandbox: Hayır

Mağaza botunda kaydedilen siparişler.

Durum: `new`, `confirmed`, `shipped`, `done`, `canceled`. `payment` ödeme yöntemine göre filtreler.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Bot kimliği. |
| `status` | query | `string` | Hayır | Sipariş durumu filtresi. |
| `payment` | query | `string` | Hayır | Ödeme yöntemi filtresi. |

**Yol parametreleri**

```json
{
  "id": "5"
}
```

**Sorgu parametreleri**

```json
{
  "status": "new"
}
```

**Örnek yanıt**

```json
[
  {
    "id": "18",
    "status": "new",
    "total": "1250000",
    "items": [
      {
        "title": "کفش ورزشی",
        "qty": 1
      }
    ],
    "createdAt": "2026-10-30T09:30:00.000Z"
  }
]
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Bot bulunamadı veya size ait değil. |

</div>
</details>


<a id="bot-shop-stats"></a>
<details>
<summary><code>GET</code> <b>Bot mağazası istatistikleri</b> — <code>/botbuilder/bots/{id}/shop/stats</code></summary>

<div>

`GET /botbuilder/bots/{id}/shop/stats`

Anahtar yetkisi: `bot.read` · Sandbox: Hayır

Toplam sipariş ve satış.

Tutarlar riyal cinsinden dizedir.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Bot kimliği. |

**Yol parametreleri**

```json
{
  "id": "5"
}
```

**Örnek yanıt**

```json
{
  "orders": 42,
  "revenue": "52000000",
  "pending": 3
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Bot bulunamadı veya size ait değil. |

</div>
</details>


<a id="bot-send"></a>
<details>
<summary><code>POST</code> <b>Bottan mesaj gönderme</b> — <code>/botbuilder/bots/{id}/send</code></summary>

<div>

`POST /botbuilder/bots/{id}/send`

Anahtar yetkisi: `bot.send` · Sandbox: Hayır

Bir aboneye (veya herkese) mesaj ya da medya gönderir.

Gönderim her zaman eşzamansızdır ve kuyruktadır. Tek alıcı için yanıtta `recipient` gelir. `all` gönderimine yalnızca aktif aboneliği olan botlar için izin verilir.

**Not:** abonenin botu daha önce başlatmış olması gerekir.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Bot kimliği. |
| `to` | body | `object` | Evet | Alıcı; `chatId`, `ref` (katılım bağlantısı etiketi), `phone` (botta kayıtlı numara) veya `all: true` (tüm aboneler) alanlarından tam olarak biri. |
| `message` | body | `object` | Evet | `{ text?, parseMode?: HTML\|Markdown, buttons?, media?: {type, url}, silent? }`; metin veya medya zorunludur (metin ≤4000 karakter, altyazı ≤1000). Düğmeler satırlardan oluşan bir dizidir (her satırda `url` veya `callback` içeren 1 ile 4 düğme) ve medya adresi https olmalıdır. |
| `Idempotency-Key` | header | `string` | Hayır | Benzersiz anahtar (en fazla 100 karakter). Aynı anahtarla yeniden gönderim yinelenen iş oluşturmaz, önceki sonucu döndürür. |

**Yol parametreleri**

```json
{
  "id": "5"
}
```

**Başlıklar**

```json
{
  "Idempotency-Key": "order-18-shipped"
}
```

**Örnek istek**

```json
{
  "to": {
    "phone": "09121234567"
  },
  "message": {
    "text": "سفارش شما ارسال شد ✅",
    "buttons": [
      [
        {
          "text": "پیگیری",
          "url": "https://shop.example.com/track/18"
        }
      ]
    ]
  }
}
```

**Örnek yanıt**

```json
{
  "queued": 1,
  "recipient": {
    "ref": "ig-campaign",
    "chatId": "123456"
  }
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 400 | `validation_error` | Girdi geçersiz (ayrıntılar yanıtta). |
| 404 | `not_found` | Bot veya abone bulunamadı ya da size ait değil. |
| 409 | `conflict` | Botun aboneliği sona ermiş. |

</div>
</details>


<a id="bot-otp"></a>
<details>
<summary><code>POST</code> <b>Bottan doğrulama kodu gönderme</b> — <code>/botbuilder/bots/{id}/otp</code></summary>

<div>

`POST /botbuilder/bots/{id}/otp`

Anahtar yetkisi: `bot.send` · Sandbox: Hayır

Sayısal bir kod üretir, aboneye gönderir ve kodun kendisini döndürür.

SMS yerine bot üzerinden giriş doğrulaması içindir. `length` 4 ile 8 arasıdır, `template` ise `{code}` içeren bir metindir. Kodu kullanıcının girdiğiyle sizin karşılaştırmanız gerekir; varsayılan geçerlilik birkaç dakikadır (`expiresInSec`).

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Bot kimliği. |
| `to` | body | `object` | Evet | Alıcı; `chatId`, `ref` (katılım bağlantısı etiketi), `phone` (botta kayıtlı numara) veya `all: true` (tüm aboneler) alanlarından tam olarak biri. |
| `length` | body | `integer` | Hayır | Hane sayısı (4 ile 8). |
| `template` | body | `string` | Hayır | `{code}` içeren mesaj metni. |
| `Idempotency-Key` | header | `string` | Hayır | Benzersiz anahtar (en fazla 100 karakter). Aynı anahtarla yeniden gönderim yinelenen iş oluşturmaz, önceki sonucu döndürür. |

**Yol parametreleri**

```json
{
  "id": "5"
}
```

**Örnek istek**

```json
{
  "to": {
    "phone": "09121234567"
  },
  "length": 6
}
```

**Örnek yanıt**

```json
{
  "queued": 1,
  "code": "482910",
  "expiresInSec": 300,
  "recipient": {
    "ref": null,
    "chatId": "123456"
  }
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 400 | `validation_error` | Girdi geçersiz (ayrıntılar yanıtta). |
| 404 | `not_found` | Bot veya abone bulunamadı ya da size ait değil. |

</div>
</details>
