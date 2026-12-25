# Olay aracısı (broker)

[← Tüm kategoriler](README.md) · [فارسی](../fa/broker.md) · [English](../en/broker.md) · [العربية](../ar/broker.md) · **Türkçe** · [Русский](../ru/broker.md)

<div>

Açmak için bir öğeye tıklayın.

</div>

<a id="broker-list"></a>
<details>
<summary><code>GET</code> <b>Hizmet listesi</b> — <code>/broker/bots</code></summary>

<div>

`GET /broker/bots`

Anahtar yetkisi: `broker.read` · Sandbox: Hayır

Aracıda (broker) kayıtlı bağlantıların hizmeti, özel bağlantısı ve durumuyla listesi.

`entitled`, şu anda aracıya erişiminiz olup olmadığını gösterir. Abonelik/eklenti etkin değilken bağlantılar `suspended` olur ve yeniden etkinleştiğinde otomatik olarak geri döner.

**Yanıt alanları:** `entitled` aracıya mevcut erişim, `needsSubscription` abonelik gerekliliği, `maxBots` bot sayısı üst sınırı ve `bots` bot listesi.

**Her botun alanları:**
- `id` — botun aracıdaki kimliği; `service` — hizmet türü; `label` — görünen ad; `username` — Telegram botunun kullanıcı adı (diğer hizmetlerde `null`).
- `link` — hizmetin asıl adresi yerine kullanmanız gereken aracı adresi.
- `suspended` — `true` ise bağlantı şu anda askıdadır (abonelik/eklenti etkin değil) ve istekler reddedilir.
- `syncing` — `true` ise bağlantının durumu mevcut erişiminizle henüz eşitlenmemiştir ve kısa süre içinde otomatik düzeltilecektir.
- `syncError` — son eşitleme hatası; normalde `null`.
- `webhookUrl` / `webhookSetAt` — webhook adresi ve ayarlanma zamanı; ayarlanmamışsa `null`.
- `createdAt` — oluşturulma zamanı (ISO 8601, UTC).

**Örnek yanıt**

```json
{
  "entitled": true,
  "needsSubscription": false,
  "maxBots": 3,
  "bots": [
    {
      "id": "31",
      "service": "telegram",
      "label": "ربات فروشگاه",
      "username": "my_shop_bot",
      "link": "https://broker.irnoti.com/b3f9a1c2/9e1f0c…",
      "suspended": false,
      "syncing": false,
      "syncError": null,
      "webhookUrl": null,
      "webhookSetAt": null,
      "createdAt": "2026-10-12T08:00:00.000Z"
    }
  ]
}
```

</div>
</details>


<a id="broker-get"></a>
<details>
<summary><code>GET</code> <b>Bir botu görüntüleme</b> — <code>/broker/bots/{id}</code></summary>

<div>

`GET /broker/bots/{id}`

Anahtar yetkisi: `broker.read` · Sandbox: Hayır

Bağlantı ve kayıtlı webhook adresi dahil bir botun ayrıntıları.

**Her botun alanları:**
- `id` — botun aracıdaki kimliği; `service` — hizmet türü; `label` — görünen ad; `username` — Telegram botunun kullanıcı adı (diğer hizmetlerde `null`).
- `link` — hizmetin asıl adresi yerine kullanmanız gereken aracı adresi.
- `suspended` — `true` ise bağlantı şu anda askıdadır (abonelik/eklenti etkin değil) ve istekler reddedilir.
- `syncing` — `true` ise bağlantının durumu mevcut erişiminizle henüz eşitlenmemiştir ve kısa süre içinde otomatik düzeltilecektir.
- `syncError` — son eşitleme hatası; normalde `null`.
- `webhookUrl` / `webhookSetAt` — webhook adresi ve ayarlanma zamanı; ayarlanmamışsa `null`.
- `createdAt` — oluşturulma zamanı (ISO 8601, UTC).

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Botun aracıdaki kimliği. |

**Yol parametreleri**

```json
{
  "id": "31"
}
```

**Örnek yanıt**

```json
{
  "id": "31",
  "label": "ربات فروشگاه",
  "username": "my_shop_bot",
  "link": "https://broker.irnoti.com/b3f9a1c2/9e1f0c…",
  "suspended": false,
  "syncing": false,
  "syncError": null,
  "webhookUrl": null,
  "webhookSetAt": null,
  "createdAt": "2026-10-12T08:00:00.000Z"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 404 | `` | Bot bulunamadı. |

</div>
</details>


<a id="broker-create"></a>
<details>
<summary><code>POST</code> <b>Hizmet kaydı</b> — <code>/broker/bots</code></summary>

<div>

`POST /broker/bots`

Anahtar yetkisi: `broker.write` · Sandbox: Hayır

Hizmeti seçip tokenını veya anahtarını kaydedin; özel bir bağlantı alın.

`service` şunlardan biridir: `telegram` (varsayılan), `gemini`, `openai`, `anthropic`, `groq`, `openrouter`, `mistral`, `deepseek`, `elevenlabs`, `github`, `stripe`, `sendgrid`. Kimlik bilgisi aracı üzerinden doğrulanır (Telegram `getMe` ile, diğerleri ilgili hizmete yapılan hafif bir istekle) ve şifrelenerek saklanır; yanıtlarda asla döndürülmez. Bağlantıyı hizmetin asıl adresi yerine kullanın ve kimlik doğrulama başlığı göndermeyin. `request`, `updates` ve `webhook` metotları yalnızca `telegram` içindir. API anahtarı yalnızca aboneliğiniz «web servis anahtarı» ve aracı özelliklerini içeriyorsa çalışır.

**Yanıt alanları:** `id`, `service`, `label`, `username`, `link`, `webhookUrl` ve `suspended`, bot listesindekiyle aynıdır. Token asla döndürülmez.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `service` | body | `string` | Hayır | Hizmet türü; varsayılan telegram. |
| `label` | body | `string` | Evet | İsteğe bağlı ad (en fazla 80 karakter). |
| `token` | body | `string` | Evet | Bot tokenı (BotFather'dan) veya hizmetin API anahtarı. |

**Örnek istek**

```json
{
  "service": "openai",
  "label": "دستیار فروشگاه",
  "token": "sk-xxxxxxxxxxxxxxxxxxxxxxxxxxxx"
}
```

**Örnek yanıt**

```json
{
  "id": "31",
  "service": "openai",
  "label": "دستیار فروشگاه",
  "username": null,
  "link": "https://broker.irnoti.com/ok3f9a1c2/9e1f0c…",
  "webhookUrl": null,
  "suspended": false
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 400 | `invalid_token` | Hedef hizmet kimlik bilgisini kabul etmedi. |
| 409 | `bot_limit` | Bağlantı sayısı üst sınırına ulaştınız. |
| 409 | `bot_exists` | Bu bot daha önce kaydedilmiş. |
| 403 | `subscription_required` | Kullanmak için etkin abonelik gerekir. |

</div>
</details>


<a id="broker-rename"></a>
<details>
<summary><code>PATCH</code> <b>Adı düzenleme</b> — <code>/broker/bots/{id}</code></summary>

<div>

`PATCH /broker/bots/{id}`

Anahtar yetkisi: `broker.write` · Sandbox: Hayır

Botun görünen adını değiştirin.

Başarılı yanıtın gövdesi yoktur (204).

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Botun aracıdaki kimliği. |
| `label` | body | `string` | Evet | Yeni ad. |

**Yol parametreleri**

```json
{
  "id": "31"
}
```

**Örnek istek**

```json
{
  "label": "ربات پشتیبانی"
}
```

</div>
</details>


<a id="broker-token"></a>
<details>
<summary><code>PUT</code> <b>Token değiştirme</b> — <code>/broker/bots/{id}/token</code></summary>

<div>

`PUT /broker/bots/{id}/token`

Anahtar yetkisi: `broker.write` · Sandbox: Hayır

BotFather'da yeni token oluşturduktan sonra aynı bot için onu değiştirin.

Yeni bağlantı oluşturulur, önceki kayıt silinir ve önceki webhook temizlenir (yeniden ayarlayın).

**Yanıt:** `link` — aracının yeni adresi; önceki adres artık çalışmaz.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Botun aracıdaki kimliği. |
| `token` | body | `string` | Evet | Yeni token. |

**Yol parametreleri**

```json
{
  "id": "31"
}
```

**Örnek istek**

```json
{
  "token": "987654321:BBxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
}
```

**Örnek yanıt**

```json
{
  "link": "https://broker.irnoti.com/c7d2e4aa/1a2b3c…"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 409 | `same_token` | Mevcut token ile aynı. |

</div>
</details>


<a id="broker-rotate"></a>
<details>
<summary><code>POST</code> <b>Yeni bağlantı</b> — <code>/broker/bots/{id}/rotate</code></summary>

<div>

`POST /broker/bots/{id}/rotate`

Anahtar yetkisi: `broker.write` · Sandbox: Hayır

Bağlantı sızdıysa yeni bir bağlantı oluşturun; önceki bağlantı devre dışı kalır.

**Yanıt:** `link` — aynı token için aracının yeni adresi; önceki adres artık çalışmaz.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Botun aracıdaki kimliği. |

**Yol parametreleri**

```json
{
  "id": "31"
}
```

**Örnek yanıt**

```json
{
  "link": "https://broker.irnoti.com/b3f9a1c2/77aa00…"
}
```

</div>
</details>


<a id="broker-delete"></a>
<details>
<summary><code>DELETE</code> <b>Botu silme</b> — <code>/broker/bots/{id}</code></summary>

<div>

`DELETE /broker/bots/{id}`

Anahtar yetkisi: `broker.write` · Sandbox: Hayır

Botu aracıdan silin; bağlantı ve aracı kaydı temizlenir.

Başarılı yanıtın gövdesi yoktur (204). Botun kendisi Telegram'da olduğu gibi kalır.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Botun aracıdaki kimliği. |

**Yol parametreleri**

```json
{
  "id": "31"
}
```

</div>
</details>


<a id="broker-request"></a>
<details>
<summary><code>POST</code> <b>Telegram'a istek gönderme</b> — <code>/broker/bots/{id}/request</code></summary>

<div>

`POST /broker/bots/{id}/request`

Anahtar yetkisi: `broker.request` · Sandbox: Hayır

Herhangi bir Bot API metodunu (sendMessage, sendPhoto, getChat, …) aracı üzerinden çalıştırın (yalnızca telegram hizmeti).

`method` Telegram metodunun adı, `params` ise parametreleridir (JSON). Telegram'ın kendi yanıtı `response` içinde, HTTP kodu `status` içinde döner; Telegram hataları da burada gelir. Doğrudan dosya yükleme (multipart) desteklenmez; `file_id` veya URL verin ya da doğrudan bot bağlantısıyla çalışın. `logOut` ve `close` metotlarına izin verilmez; `setWebhook` / `deleteWebhook` ise webhook uç noktaları gibi kaydedilir.

**Yanıt:** `status` hedef hizmetten dönen HTTP kodu, `response` ise aynı yanıtın gövdesidir (değiştirilmeden).

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Botun aracıdaki kimliği. |
| `method` | body | `string` | Evet | Bot API metodunun adı. |
| `params` | body | `object` | Hayır | Metot parametreleri. |

**Yol parametreleri**

```json
{
  "id": "31"
}
```

**Örnek istek**

```json
{
  "method": "sendMessage",
  "params": {
    "chat_id": 123456789,
    "text": "سلام از ایران 👋"
  }
}
```

**Örnek yanıt**

```json
{
  "status": 200,
  "response": {
    "ok": true,
    "result": {
      "message_id": 55,
      "chat": {
        "id": 123456789
      },
      "text": "سلام از ایران 👋"
    }
  }
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 400 | `invalid_method` | Metot adı geçersiz veya izin verilmiyor. |
| 403 | `subscription_required` | Aracı aboneliği veya eklentisi etkin değil. |
| 503 | `broker_unavailable` | Aracıya bağlantı kurulamadı; biraz sonra tekrar deneyin. |

</div>
</details>


<a id="broker-updates"></a>
<details>
<summary><code>POST</code> <b>İstekleri alma (Polling)</b> — <code>/broker/bots/{id}/updates</code></summary>

<div>

`POST /broker/bots/{id}/updates`

Anahtar yetkisi: `broker.request` · Sandbox: Hayır

Bota gelen mesajları webhook sunucusuna gerek olmadan okuyun (getUpdates).

Yalnızca webhook ayarlı değilken çalışır (Telegram kuralı). Alındığını onaylamak için `offset` değerini son `update_id` + 1 yapın. Long polling için `timeout` en fazla 25 saniyedir.

**Yanıt:** `status` hedef hizmetten dönen HTTP kodu, `response` ise aynı yanıtın gövdesidir (değiştirilmeden).

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Botun aracıdaki kimliği. |
| `offset` | body | `number` | Hayır | İstenen ilk güncellemenin kimliği. |
| `limit` | body | `number` | Hayır | 1 ile 100 arası (varsayılan 100). |
| `timeout` | body | `number` | Hayır | Saniye, en fazla 25. |
| `allowedUpdates` | body | `string[]` | Hayır | İstenen güncelleme türleri. |

**Yol parametreleri**

```json
{
  "id": "31"
}
```

**Örnek istek**

```json
{
  "limit": 10,
  "timeout": 10
}
```

**Örnek yanıt**

```json
{
  "status": 200,
  "response": {
    "ok": true,
    "result": [
      {
        "update_id": 801,
        "message": {
          "message_id": 5,
          "text": "سلام",
          "chat": {
            "id": 123456789
          }
        }
      }
    ]
  }
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 200 | `` | Webhook etkinse Telegram response içinde 409 hatası verir; önce webhook'u silin. |

</div>
</details>


<a id="broker-webhook-get"></a>
<details>
<summary><code>GET</code> <b>Webhook durumu</b> — <code>/broker/bots/{id}/webhook</code></summary>

<div>

`GET /broker/bots/{id}/webhook`

Anahtar yetkisi: `broker.read` · Sandbox: Hayır

Ayarlanmış geri çağrı (webhook) adresi ve teslim durumu.

`url` sizin sunucu adresinizdir (aracının iç adresi değil). `info`, Telegram'ın getWebhookInfo yanıtıdır (kuyruktaki güncellemeler, son hata).

**Yanıt alanları:** `url` webhook adresiniz, `setAt` ayarlanma zamanı, `status` Telegram HTTP kodu ve `info` `getWebhookInfo` gövdesi.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Botun aracıdaki kimliği. |

**Yol parametreleri**

```json
{
  "id": "31"
}
```

**Örnek yanıt**

```json
{
  "url": "https://shop.example.ir/telegram",
  "setAt": "2026-10-12T08:30:00.000Z",
  "status": 200,
  "info": {
    "ok": true,
    "result": {
      "url": "https://shop.example.ir/telegram",
      "pending_update_count": 0
    }
  }
}
```

</div>
</details>


<a id="broker-webhook-set"></a>
<details>
<summary><code>PUT</code> <b>Geri çağrı (webhook) adresini ayarlama</b> — <code>/broker/bots/{id}/webhook</code></summary>

<div>

`PUT /broker/bots/{id}/webhook`

Anahtar yetkisi: `broker.write` · Sandbox: Hayır

Kendi sunucu adresinizi verin; Telegram güncellemeleri aracı üzerinden bu adrese POST edilir.

Adres herkese açık bir http/https adresi olmalıdır (iç ağ adresleri reddedilir). `secretToken` verirseniz aracı, doğruluğu kontrol edebilmeniz için bunu her istekte `X-Telegram-Bot-Api-Secret-Token` başlığında gönderir. Adres panelde de gösterilir. Sunucunuzun yanıtı (örneğin satır içi reply) Telegram'a geri iletilir.

**Yanıt:** `status` hedef hizmetten dönen HTTP kodu, `response` ise aynı yanıtın gövdesidir (değiştirilmeden).

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Botun aracıdaki kimliği. |
| `url` | body | `string` | Evet | Sunucunuzun webhook adresi. |
| `secretToken` | body | `string` | Hayır | En fazla 256 karakter: Latin harfleri, rakam, _ ve -. |
| `allowedUpdates` | body | `string[]` | Hayır | Örneğin ["message", "callback_query"]. |
| `dropPendingUpdates` | body | `boolean` | Hayır | Bekleyen güncellemeleri temizle. |

**Yol parametreleri**

```json
{
  "id": "31"
}
```

**Örnek istek**

```json
{
  "url": "https://shop.example.ir/telegram",
  "secretToken": "my_secret_123"
}
```

**Örnek yanıt**

```json
{
  "status": 200,
  "response": {
    "ok": true,
    "result": true,
    "description": "Webhook was set"
  }
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 400 | `invalid_webhook_url` | Adres geçersiz veya dahili. |

</div>
</details>


<a id="broker-webhook-delete"></a>
<details>
<summary><code>DELETE</code> <b>Webhook'u silme</b> — <code>/broker/bots/{id}/webhook</code></summary>

<div>

`DELETE /broker/bots/{id}/webhook`

Anahtar yetkisi: `broker.write` · Sandbox: Hayır

Webhook'u kaldırın (getUpdates kullanmak için).

İsteğe bağlı gövde: `{ "dropPendingUpdates": true }`.

**Yanıt:** `status` hedef hizmetten dönen HTTP kodu, `response` ise aynı yanıtın gövdesidir (değiştirilmeden).

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Botun aracıdaki kimliği. |

**Yol parametreleri**

```json
{
  "id": "31"
}
```

**Örnek yanıt**

```json
{
  "status": 200,
  "response": {
    "ok": true,
    "result": true
  }
}
```

</div>
</details>


<a id="broker-move"></a>
<details>
<summary><code>POST</code> <b>Botu projeye taşıma</b> — <code>/broker/bots/{id}/move</code></summary>

<div>

`POST /broker/bots/{id}/move`

Anahtar yetkisi: `broker.write` · Sandbox: Hayır

Botu bir kurumsal projeye taşır.

Bunu yalnızca hesap sahibi yapabilir. Taşımadan sonra proje üyeleri rollerine göre bota erişir.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Bot kimliği. |
| `projectId` | body | `string` | Evet | Hedef proje kimliği. |

**Yol parametreleri**

```json
{
  "id": "31"
}
```

**Örnek istek**

```json
{
  "projectId": "4"
}
```

**Örnek yanıt**

```json
{
  "id": "31",
  "projectId": "4"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Bot veya proje bulunamadı ya da size ait değil. |

</div>
</details>
