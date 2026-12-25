# Kimlik doğrulama ve tek kullanımlık kod

[← Tüm kategoriler](README.md) · [فارسی](../fa/verify.md) · [English](../en/verify.md) · [العربية](../ar/verify.md) · **Türkçe** · [Русский](../ru/verify.md)

<div>

Açmak için bir öğeye tıklayın.

</div>

<a id="verify-quickstart"></a>
<details>
<summary>📘 <b>Numara doğrulama ve tek kullanımlık koda hızlı başlangıç</b></summary>

<div>

Doğrulama hizmeti kodu üretir, gönderir, kontrol eder ve deneme sınırını uygular; siz yalnızca sonucu alırsınız.

## Akış
1. `to` (cep telefonu) ve gerekiyorsa `callbackUrl` ile `POST /verify/sessions`.
2. Kullanıcı kodu markanızın doğrulama sayfasında (yanıttaki `link`) girer veya `mode: "link"` ile yalnızca bağlantıyı açar.
3. Sonuç webhook ile `callbackUrl` adresine gelir veya `GET /verify/sessions/{id}` ile okunur.

```bash
curl -X POST https://api.irnoti.com/v1/verify/sessions -H "Authorization: Bearer $API_KEY" -H "Content-Type: application/json" \
  -d '{"to":"09121234567","mode":"code","length":6,"ttlSec":300,"clientRef":"login-8841"}'
```

## Telefonsuz test
Sandbox anahtarıyla SMS gönderilmez ve `code`, oturum oluşturma yanıtında yer alır.

## Güvenlik
İzin verilen yanlış deneme sayısından sonra oturum `locked` olur; hedef numara yanıtlarda maskelenir. Kapsamlar: `verify.send` (oluşturma/iptal) ve `verify.read` (okuma).

</div>
</details>


<a id="verify-info"></a>
<details>
<summary><code>GET</code> <b>Doğrulama başına fiyat</b> — <code>/verify/info</code></summary>

<div>

`GET /verify/info`

Anahtar yetkisi: `verify.read` · Sandbox: Hayır

Her doğrulama oturumunun riyal cinsinden bedeli.

Her başarılı oturum için bakiyenizden düşülen fiyat (riyal, dize).

**Örnek yanıt**

```json
{
  "price": "1500"
}
```

</div>
</details>


<a id="verify-create"></a>
<details>
<summary><code>POST</code> <b>Doğrulama oturumu başlatma</b> — <code>/verify/sessions</code></summary>

<div>

`POST /verify/sessions`

Anahtar yetkisi: `verify.send` · Sandbox: Evet

Cep telefonuna, bota veya push ile tek kullanımlık kod ya da doğrulama bağlantısı gönderir.

`to` (cep telefonu) veya `bot` alanlarından tam olarak birini verin. Sandbox anahtarı SMS göndermez ve telefonsuz test edebilmeniz için `code` değerini yanıtta döndürür. `mode`: `code` (kod), `link` (bağlantı) veya `both`. Sınır: dakikada 300 istek. Sonucu `callbackUrl` (webhook) veya `GET /verify/sessions/{id}` ile alın.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `to` | body | `string` | Hayır | Hedef cep telefonu. |
| `bot` | body | `{id, ref}` | Hayır | Mesajlaşma botu üzerinden hedef. |
| `lineId` | body | `string` | Hayır | Gönderim hattı kimliği veya `sandbox`. |
| `push` | body | `{appId, fallbackSms?}` | Hayır | SMS'e geri dönüşlü push gönderimi; `to` gerektirir. |
| `mode` | body | `'code' \| 'link' \| 'both'` | Hayır | Doğrulama yöntemi. |
| `length` | body | `integer` | Hayır | Kod uzunluğu, 4 ile 8 arası. |
| `ttlSec` | body | `integer` | Hayır | Saniye cinsinden oturum geçerlilik süresi, 60 ile 1800 arası. |
| `maxAttempts` | body | `integer` | Hayır | Azami deneme, 3 ile 10 arası. |
| `redirectUrl` | body | `string` | Hayır | Doğrulama sonrası kullanıcının döneceği adres. |
| `callbackUrl` | body | `string` | Hayır | Sonuç webhook adresi. |
| `clientRef` | body | `string` | Hayır | Sizin belirlediğiniz kimlik (en fazla 100 karakter). |
| `brandName` | body | `string` | Hayır | Sayfada ve mesajda görünen marka adı. |
| `brandColor` | body | `string` | Hayır | Marka rengi, örneğin `#FF3300`. |

**Örnek istek**

```json
{
  "to": "09121234567",
  "mode": "code",
  "length": 6,
  "ttlSec": 300,
  "clientRef": "login-8841"
}
```

**Örnek yanıt**

```json
{
  "id": "312",
  "token": "vt_x9…",
  "link": "https://irnoti.com/v/vt_x9…",
  "status": "pending",
  "channel": "sms",
  "to": "0912***4567",
  "mode": "code",
  "expiresAt": "2026-10-27T10:05:00.000Z"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 400 | `validation_error` | `to`/`bot` alanlarının hiçbiri veya ikisi birden verilmiş. |
| 402 | `insufficient_balance` | Bakiye yetersiz. |
| 429 | `rate_limited` | Bu hedefe yapılan istek veya gönderim sayısı çok fazla. |

</div>
</details>


<a id="verify-list"></a>
<details>
<summary><code>GET</code> <b>Doğrulama oturumlarının listesi</b> — <code>/verify/sessions</code></summary>

<div>

`GET /verify/sessions`

Anahtar yetkisi: `verify.read` · Sandbox: Hayır

Kimlik tabanlı sayfalamayla son oturumlar.

Sonraki sayfa için `before` değerini son kaydın `id` değerine eşitleyin.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `take` | query | `integer` | Hayır | Adet. |
| `before` | query | `string` | Hayır | Yalnızca bu kimlikten eski oturumlar. |

**Sorgu parametreleri**

```json
{
  "take": 20
}
```

**Örnek yanıt**

```json
{
  "items": [
    {
      "id": "312",
      "status": "verified",
      "channel": "sms",
      "to": "0912***4567",
      "attempts": 1,
      "clientRef": "login-8841",
      "price": "1500"
    }
  ]
}
```

</div>
</details>


<a id="verify-get"></a>
<details>
<summary><code>GET</code> <b>Bir oturumun durumu</b> — <code>/verify/sessions/{id}</code></summary>

<div>

`GET /verify/sessions/{id}`

Anahtar yetkisi: `verify.read` · Sandbox: Hayır

Durum: `pending`, `verified`, `expired`, `locked` veya `canceled`.

Deneme ve yeniden gönderim sayısını, son geçerlilik zamanını ve doğrulama zamanını içerir.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Oturum kimliği. |

**Yol parametreleri**

```json
{
  "id": "312"
}
```

**Örnek yanıt**

```json
{
  "id": "312",
  "status": "verified",
  "verifiedAt": "2026-10-27T10:01:12.000Z"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 404 | `not_found` | Oturum bulunamadı. |

</div>
</details>


<a id="verify-cancel"></a>
<details>
<summary><code>POST</code> <b>Oturumu iptal etme</b> — <code>/verify/sessions/{id}/cancel</code></summary>

<div>

`POST /verify/sessions/{id}/cancel`

Anahtar yetkisi: `verify.send` · Sandbox: Hayır

Bekleyen oturumu iptal eder (`204`).

Yalnızca `pending` oturum iptal edilebilir, aksi halde 404.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Oturum kimliği. |

**Yol parametreleri**

```json
{
  "id": "312"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 404 | `not_found` | Oturum bulunamadı veya artık beklemede değil. |

</div>
</details>


<a id="verify-stats"></a>
<details>
<summary><code>GET</code> <b>Doğrulama istatistikleri</b> — <code>/verify/stats</code></summary>

<div>

`GET /verify/stats`

Anahtar yetkisi: `verify.read` · Sandbox: Hayır

Toplam, başarılı, iptal edilen ve kilitlenen sayıları ile başarı oranı.

`rate`, başarılı oturumların yüzdesidir.

**Örnek yanıt**

```json
{
  "total": 200,
  "verified": 170,
  "canceled": 10,
  "locked": 5,
  "rate": 85
}
```

</div>
</details>


<a id="verify-public-info"></a>
<details>
<summary><code>GET</code> <b>Doğrulama sayfası bilgisi</b> — <code>/verify/{token}</code></summary>

<div>

`GET /verify/{token}`

Sandbox: Hayır

Herkese açık sayfa için bir doğrulama oturumunun görüntüleme bilgisi (anahtarsız).

Token, kullanıcıya verdiğiniz bağlantının içindedir. Yalnızca herkese açık veriler (marka, renk, doğrulama modu, son geçerlilik zamanı) döner.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `token` | path | `string` | Evet | Oturum tokenı. |

**Yol parametreleri**

```json
{
  "token": "vt_abc123"
}
```

**Örnek yanıt**

```json
{
  "status": "pending",
  "mode": "code",
  "brandName": "فروشگاه نمونه",
  "brandColor": "#FF3300",
  "expiresAt": "2026-10-30T10:25:00.000Z"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 404 | `not_found` | Oturum bulunamadı veya size ait değil. |

</div>
</details>


<a id="verify-public-confirm"></a>
<details>
<summary><code>POST</code> <b>Oturumu kullanıcıyla doğrulama</b> — <code>/verify/{token}/confirm</code></summary>

<div>

`POST /verify/{token}/confirm`

Sandbox: Hayır

Kodu (kod modunda) veya bağlantı onayını kaydeder.

Anahtarsızdır ve doğrulama sayfasından çağrılır. İzin verilen deneme sayısından sonra oturum kilitlenir. Yanıtta `status` ve ayarlanmışsa `redirect` döner.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `token` | path | `string` | Evet | Oturum tokenı. |
| `code` | body | `string` | Hayır | 4 ile 8 haneli kod (kod modunda). |

**Yol parametreleri**

```json
{
  "token": "vt_abc123"
}
```

**Örnek istek**

```json
{
  "code": "123456"
}
```

**Örnek yanıt**

```json
{
  "status": "verified",
  "redirect": "https://shop.example.com/verified"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 400 | `invalid_code` | Kod yanlış. |
| 404 | `not_found` | Oturum bulunamadı veya size ait değil. |
| 429 | `rate_limited` | İstek sayısı izin verilen sınırı aştı; `Retry-After` süresinden sonra tekrar deneyin. |

</div>
</details>


<a id="verify-public-resend"></a>
<details>
<summary><code>POST</code> <b>Kodu yeniden gönderme</b> — <code>/verify/{token}/resend</code></summary>

<div>

`POST /verify/{token}/resend`

Sandbox: Hayır

Kodu tekrar gönderir.

Yeniden gönderim sayısı ve aralığı sınırlıdır; aşılırsa 429 hatası alırsınız.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `token` | path | `string` | Evet | Oturum tokenı. |

**Yol parametreleri**

```json
{
  "token": "vt_abc123"
}
```

**Örnek yanıt**

```json
{
  "status": "pending",
  "resentAt": "2026-10-30T10:21:00.000Z"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 404 | `not_found` | Oturum bulunamadı veya size ait değil. |
| 429 | `rate_limited` | İstek sayısı izin verilen sınırı aştı; `Retry-After` süresinden sonra tekrar deneyin. |

</div>
</details>
