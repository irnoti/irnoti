# Yapay zekâ ile video oluşturma

[← Tüm kategoriler](README.md) · [فارسی](../fa/video.md) · [English](../en/video.md) · [العربية](../ar/video.md) · **Türkçe** · [Русский](../ru/video.md)

<div>

Açmak için bir öğeye tıklayın.

</div>

<a id="video-quickstart"></a>
<details>
<summary>📘 <b>Video oluşturmaya hızlı başlangıç</b></summary>

<div>

Video oluşturma eşzamansızdır: isteği gönderirsiniz, durumu sorarsınız ve `done` sonrasında dosyayı alırsınız.

## 1. Anahtar
`video.create` (gönderme ve iptal) ile `video.read` (modeller, durum, dosya) kapsamlı bir anahtar. Sandbox anahtarı video üretmez.

## 2. Adımlar
```bash
# Modeller
curl https://api.irnoti.com/v1/video/models -H "Authorization: Bearer $API_KEY"

# Gönderme
curl -X POST https://api.irnoti.com/v1/video/jobs -H "Authorization: Bearer $API_KEY" -H "Content-Type: application/json" \
  -H "Idempotency-Key: vid-1001" \
  -d '{"model":"veo-fast","prompt":"Hazar Denizi üzerinde gün batımı","durationSec":6}'

# Durum (birkaç saniyede bir)
curl https://api.irnoti.com/v1/video/jobs/77 -H "Authorization: Bearer $API_KEY"

# Dosya
curl -L -o out.mp4 https://api.irnoti.com/v1/video/jobs/77/file -H "Authorization: Bearer $API_KEY"
```

## Ücret
Saniye başına kredi `GET /video/models` yanıtındadır. Gönderimde bloke edilir, başarıyla bitince mahsup edilir, başarısızlık veya iptalde serbest bırakılır. Kullanıcı başına eşzamanlı etkin iş sayısı sınırlıdır ve aşırı yavaş kalan iş otomatik olarak başarısız sayılır.

</div>
</details>


<a id="video-models"></a>
<details>
<summary><code>GET</code> <b>Video modellerinin listesi</b> — <code>/video/models</code></summary>

<div>

`GET /video/models`

Anahtar yetkisi: `video.read` · Sandbox: Hayır

Video oluşturma modelleri, azami süre ve saniye başına kredi.

Her model için: kod, ad, görsel girdi desteği, azami saniye ve 720p ile 1080p için saniye başına kredi oranı (grubunuzun indirimiyle). Sınır: dakikada 60 istek.

**Örnek yanıt**

```json
{
  "object": "list",
  "data": [
    {
      "code": "veo-fast",
      "name": "Veo Fast",
      "imageInput": true,
      "maxSeconds": 8
    }
  ]
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya gerekli kapsamı yok. |

</div>
</details>


<a id="video-create"></a>
<details>
<summary><code>POST</code> <b>Video oluşturma isteği gönderme</b> — <code>/video/jobs</code></summary>

<div>

`POST /video/jobs`

Anahtar yetkisi: `video.create` · Sandbox: Hayır

Kuyruğa bir video oluşturma işi ekler ve `201` döndürür.

Gerekli kredi kayıt sırasında bloke edilir ve iş bitince mahsup edilir; iş başarısız olur veya iptal edilirse bloke kaldırılır. Sandbox anahtarı sağlayıcıya ulaşmaz ve `403 sandbox_unsupported` alır. Her kullanıcının eşzamanlı iş sayısı sınırlıdır. Durumu `GET /video/jobs/{id}` ile takip edin.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `prompt` | body | `string` | Evet | Sahne açıklaması (3 ile 2000 karakter). |
| `durationSec` | body | `integer` | Evet | Saniye cinsinden video süresi (1 ile 60, azami değer modele göre). |
| `model` | body | `string` | Hayır | `GET /video/models` yanıtındaki model kodu; verilmezse stüdyo seçer. |
| `negativePrompt` | body | `string` | Hayır | Videoda olmaması gerekenler (en fazla 1000 karakter). |
| `imageMediaId` | body | `string` | Hayır | Görselden video üretmek için yüklenmiş görselin kimliği. |
| `aspect` | body | `'16:9' \| '9:16' \| '1:1'` | Hayır | En boy oranı; varsayılan `16:9`. |
| `resolution` | body | `'720p' \| '1080p'` | Hayır | Kalite; varsayılan `720p`. |
| `seed` | body | `integer` | Hayır | Tekrarlanabilir sonuç için rastgele tohum (seed). |
| `Idempotency-Key` | header | `string` | Hayır | Mükerrer kaydı önlemek için benzersiz anahtar (en fazla 100 karakter). |

**Başlıklar**

```json
{
  "Idempotency-Key": "vid-1001"
}
```

**Örnek istek**

```json
{
  "model": "veo-fast",
  "prompt": "غروب خورشید روی دریای خزر",
  "durationSec": 6,
  "aspect": "16:9",
  "resolution": "720p"
}
```

**Örnek yanıt**

```json
{
  "id": "77",
  "status": "queued",
  "progress": 0
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 402 | `insufficient_credit` | Bakiye yetersiz. |
| 403 | `sandbox_unsupported` | Sandbox anahtarı video üretmez. |
| 429 | `too_many_active` | Etkin iş sayısı sınırı aşıyor. |

</div>
</details>


<a id="video-list"></a>
<details>
<summary><code>GET</code> <b>Video listesi</b> — <code>/video/jobs</code></summary>

<div>

`GET /video/jobs`

Anahtar yetkisi: `video.read` · Sandbox: Hayır

Video oluşturma işleriniz, sayfalanmış olarak.

En yeni işler önce. Sınır: dakikada 120 istek.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `page` | query | `integer` | Hayır | Sayfa numarası, varsayılan 1. |
| `pageSize` | query | `integer` | Hayır | Sayfa boyutu, varsayılan 20. |

**Sorgu parametreleri**

```json
{
  "page": 1,
  "pageSize": 20
}
```

**Örnek yanıt**

```json
{
  "items": [
    {
      "id": "77",
      "status": "done",
      "progress": 100
    }
  ]
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya gerekli kapsamı yok. |

</div>
</details>


<a id="video-get"></a>
<details>
<summary><code>GET</code> <b>Bir videonun durumu</b> — <code>/video/jobs/{id}</code></summary>

<div>

`GET /video/jobs/{id}`

Anahtar yetkisi: `video.read` · Sandbox: Hayır

İşin durumu ve ilerlemesi.

Durum `queued`, `running`, `done`, `failed`, `canceled` değerlerinden biridir. `done` olduktan sonra dosyayı `GET /video/jobs/{id}/file` ile alın. Sınır: dakikada 300 istek; takip için webhook veya birkaç saniyelik aralık kullanın.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | İş kimliği. |

**Yol parametreleri**

```json
{
  "id": "77"
}
```

**Örnek yanıt**

```json
{
  "id": "77",
  "status": "running",
  "progress": 40
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 404 | `not_found` | İş bulunamadı. |

</div>
</details>


<a id="video-cancel"></a>
<details>
<summary><code>POST</code> <b>Video oluşturmayı iptal etme</b> — <code>/video/jobs/{id}/cancel</code></summary>

<div>

`POST /video/jobs/{id}/cancel`

Anahtar yetkisi: `video.create` · Sandbox: Hayır

Kuyruktaki veya çalışan işi iptal eder ve bloke krediyi serbest bırakır.

Tamamlanmış iş için `409 job_finished` döner.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | İş kimliği. |

**Yol parametreleri**

```json
{
  "id": "77"
}
```

**Örnek yanıt**

```json
{
  "id": "77",
  "status": "canceled"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 409 | `job_finished` | İş zaten tamamlanmış. |

</div>
</details>


<a id="video-file"></a>
<details>
<summary><code>GET</code> <b>Video dosyasını indirme</b> — <code>/video/jobs/{id}/file</code></summary>

<div>

`GET /video/jobs/{id}/file`

Anahtar yetkisi: `video.read` · Sandbox: Hayır

Oluşturulan video dosyası; `Range` desteklenir.

Yanıt dosyanın kendisidir (`Content-Disposition: attachment`) ve önbelleğe alınmaz (`no-store`). `done` olmadan 409 hatası alırsınız.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | İş kimliği. |
| `Range` | header | `string` | Hayır | Kısmi indirme için örneğin `bytes=0-1048575`. |

**Yol parametreleri**

```json
{
  "id": "77"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 404 | `not_found` | İş veya dosya bulunamadı. |

</div>
</details>
