# Push SDK: uygulama, web, form ve otomasyon

[← Tüm kategoriler](README.md) · [فارسی](../fa/push.md) · [English](../en/push.md) · [العربية](../ar/push.md) · **Türkçe** · [Русский](../ru/push.md)

<div>

Açmak için bir öğeye tıklayın.

</div>

<a id="push-quickstart"></a>
<details>
<summary>📘 <b>Push SDK'ya hızlı başlangıç</b></summary>

<div>

Push SDK, Android, iOS ve web uygulamanızın özel bir sunucu olmadan bildirim göndermesini sağlar.

## 1. Uygulama oluşturma
Firebase hizmet hesabı dosyasını verin:
```bash
curl -X POST https://api.irnoti.com/v1/sdk-apps -H "Authorization: Bearer $API_KEY" -H "Content-Type: application/json" \
  -d '{"name":"Mağaza uygulaması","serviceAccount":{...},"platforms":["android","ios","web"]}'
```
Yanıttaki `publicKey` değerini SDK'ya yerleştirin. Doğrudan iOS için `PUT …/apns`, web için `POST …/webpush` yolunu etkinleştirin.

## 2. Gönderme
```bash
curl -X POST https://api.irnoti.com/v1/sdk-apps/8/send -H "Authorization: Bearer $API_KEY" -H "Content-Type: application/json" \
  -d '{"message":{"title":"Özel indirim","body":"Yarına kadar"},"target":{"segment":{"platform":"android","activeWithinDays":30}}}'
```
Hedef kitle: herkes, konu, kullanıcı kimliği, cep telefonu, rehber grubu veya segment (platform, dil, sürüm, etiket, ülke/şehir, bir noktaya uzaklık, davranış). Zamanlama, her cihazın yerel saati, sessiz saatler, A/B testi ve yedek SMS'i aynı istekte verin.

## 3. Otomasyon, form, akış
- **Otomasyon:** bir uygulama olayıyla (örneğin terk edilmiş sepet) push gönderir ve başka bir olayla (satın alma) iptal edilir.
- **Form:** uygulama içi kayıt veya anket; kayıtlar rehber grubuna gider.
- **Akış (feed):** RSS/Atom'da yayımlanan her içerik otomatik olarak push edilir.

## 4. Analiz
`analytics`, `insights` ve her mesajın istatistikleri teslim, açılma ve tıklamayı içerir; CSV çıktısı da vardır.

</div>
</details>


<a id="push-apps"></a>
<details>
<summary><code>GET</code> <b>Push uygulamalarının listesi</b> — <code>/sdk-apps</code></summary>

<div>

`GET /sdk-apps`

Anahtar yetkisi: `broker.read` · Sandbox: Hayır

Hesabın veya projenin push SDK uygulamaları.

Uygulama bir aracı kimlik bilgisidir; her uygulama için SDK'ya yerleştirilecek açık anahtar (`publicKey`) döner.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `projectId` | query | `string` | Hayır | Yalnızca tek bir projenin uygulamaları. |

**Örnek yanıt**

```json
[
  {
    "id": "8",
    "name": "اپ فروشگاه",
    "publicKey": "pk_live_…",
    "platforms": [
      "android",
      "ios",
      "web"
    ],
    "devices": 1840,
    "createdAt": "2026-09-01T08:00:00.000Z"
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


<a id="push-app-get"></a>
<details>
<summary><code>GET</code> <b>Push uygulaması ayrıntıları</b> — <code>/sdk-apps/{id}</code></summary>

<div>

`GET /sdk-apps/{id}`

Anahtar yetkisi: `broker.read` · Sandbox: Hayır

Bir uygulamanın bilgileri.

Platformları ile FCM, APNs ve web push kimlik bilgisi durumunu içerir.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Uygulama kimliği. |

**Yol parametreleri**

```json
{
  "id": "8"
}
```

**Örnek yanıt**

```json
{
  "id": "8",
  "name": "اپ فروشگاه",
  "publicKey": "pk_live_…",
  "platforms": [
    "android",
    "ios",
    "web"
  ]
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Uygulama bulunamadı veya size ait değil. |

</div>
</details>


<a id="push-app-create"></a>
<details>
<summary><code>POST</code> <b>Push uygulaması oluşturma</b> — <code>/sdk-apps</code></summary>

<div>

`POST /sdk-apps`

Anahtar yetkisi: `broker.write` · Sandbox: Hayır

Uygulamayı oluşturur ve SDK açık anahtarını döndürür.

Firebase hizmet hesabı dosyasını (`serviceAccount`) JSON nesnesi veya metin olarak verin; şifrelenerek saklanır ve asla geri döndürülmez. Yalnızca hesap sahibi. Sınır: saatte 20 uygulama.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `name` | body | `string` | Evet | Uygulama adı (1 ile 80 karakter). |
| `serviceAccount` | body | `object \| string` | Evet | Firebase hizmet hesabı dosyası. |
| `projectId` | body | `string` | Hayır | Kurumsal proje. |
| `description` | body | `string` | Hayır | Açıklama (≤255). |
| `logo` | body | `string` | Hayır | Logo adresi (http/https). |
| `platforms` | body | `string[]` | Hayır | `android`, `ios`, `web` alt kümesi. |

**Örnek istek**

```json
{
  "name": "اپ فروشگاه",
  "serviceAccount": {
    "type": "service_account",
    "project_id": "my-app"
  },
  "platforms": [
    "android",
    "ios"
  ]
}
```

**Örnek yanıt**

```json
{
  "id": "8",
  "name": "اپ فروشگاه",
  "publicKey": "pk_live_…"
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


<a id="push-app-update"></a>
<details>
<summary><code>PATCH</code> <b>Push uygulamasını düzenleme</b> — <code>/sdk-apps/{id}</code></summary>

<div>

`PATCH /sdk-apps/{id}`

Anahtar yetkisi: `broker.write` · Sandbox: Hayır

Adı, açıklamayı, logoyu veya platformları değiştirir.

Yalnızca sahip; en az bir alan.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Uygulama kimliği. |
| `name` | body | `string` | Hayır | Ad. |
| `description` | body | `string` | Hayır | Açıklama veya `null`. |
| `logo` | body | `string` | Hayır | Logo veya `null`. |
| `platforms` | body | `string[]` | Hayır | Platformlar. |

**Yol parametreleri**

```json
{
  "id": "8"
}
```

**Örnek istek**

```json
{
  "name": "اپ فروشگاه نسخه ۲"
}
```

**Örnek yanıt**

```json
{
  "id": "8",
  "name": "اپ فروشگاه نسخه ۲"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Uygulama bulunamadı veya size ait değil. |

</div>
</details>


<a id="push-app-credential"></a>
<details>
<summary><code>PUT</code> <b>Firebase kimlik bilgisini değiştirme</b> — <code>/sdk-apps/{id}/credential</code></summary>

<div>

`PUT /sdk-apps/{id}/credential`

Anahtar yetkisi: `broker.write` · Sandbox: Hayır

Firebase hizmet hesabını değiştirir.

Yalnızca sahip; sınır: saatte 10 kez.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Uygulama kimliği. |
| `serviceAccount` | body | `object \| string` | Evet | Hizmet hesabı dosyası. |

**Yol parametreleri**

```json
{
  "id": "8"
}
```

**Örnek istek**

```json
{
  "serviceAccount": {
    "type": "service_account",
    "project_id": "my-app"
  }
}
```

**Örnek yanıt**

```json
{
  "id": "8",
  "credential": "updated"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 400 | `validation_error` | Girdi geçersiz (ayrıntılar yanıtta). |
| 404 | `not_found` | Uygulama bulunamadı veya size ait değil. |
| 429 | `rate_limited` | İstek sayısı izin verilen sınırı aştı; `Retry-After` süresinden sonra tekrar deneyin. |

</div>
</details>


<a id="push-app-rotate"></a>
<details>
<summary><code>POST</code> <b>Açık anahtarı yenileme</b> — <code>/sdk-apps/{id}/rotate-key</code></summary>

<div>

`POST /sdk-apps/{id}/rotate-key`

Anahtar yetkisi: `broker.write` · Sandbox: Hayır

Yeni bir açık anahtar oluşturur.

Önceki anahtar o andan itibaren çalışmaz; uygulamanın SDK'sı yeni anahtarla yayınlanmalıdır. Yalnızca sahip; sınır: saatte 10 kez.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Uygulama kimliği. |

**Yol parametreleri**

```json
{
  "id": "8"
}
```

**Örnek yanıt**

```json
{
  "id": "8",
  "publicKey": "pk_live_new…"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Uygulama bulunamadı veya size ait değil. |
| 429 | `rate_limited` | İstek sayısı izin verilen sınırı aştı; `Retry-After` süresinden sonra tekrar deneyin. |

</div>
</details>


<a id="push-app-move"></a>
<details>
<summary><code>POST</code> <b>Uygulamayı projeye taşıma</b> — <code>/sdk-apps/{id}/move</code></summary>

<div>

`POST /sdk-apps/{id}/move`

Anahtar yetkisi: `broker.write` · Sandbox: Hayır

Uygulamayı bir kurumsal projeye götürür.

Yalnızca sahip.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Uygulama kimliği. |
| `projectId` | body | `string` | Evet | Hedef proje. |

**Yol parametreleri**

```json
{
  "id": "8"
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
  "id": "8",
  "projectId": "4"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Uygulama veya proje bulunamadı ya da size ait değil. |

</div>
</details>


<a id="push-app-delete"></a>
<details>
<summary><code>DELETE</code> <b>Push uygulamasını silme</b> — <code>/sdk-apps/{id}</code></summary>

<div>

`DELETE /sdk-apps/{id}`

Anahtar yetkisi: `broker.write` · Sandbox: Hayır

Uygulamayı ve cihazlarını siler.

Yanıtın gövdesi yoktur (204); geri alınamaz. Yalnızca sahip.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Uygulama kimliği. |

**Yol parametreleri**

```json
{
  "id": "8"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Uygulama bulunamadı veya size ait değil. |

</div>
</details>


<a id="push-devices"></a>
<details>
<summary><code>GET</code> <b>Uygulama cihazları</b> — <code>/sdk-apps/{id}/devices</code></summary>

<div>

`GET /sdk-apps/{id}/devices`

Anahtar yetkisi: `broker.read` · Sandbox: Hayır

Filtre ve sayfalamayla kayıtlı cihazlar.

`status`: `active`, `inactive` veya `unregistered`. `linked=true` yalnızca rehberdeki bir kişiye bağlı cihazlar. `q` harici kimlikte ve kişinin cep telefonu/adında arar.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Uygulama kimliği. |
| `page` | query | `integer` | Hayır | Sayfa (varsayılan 1). |
| `pageSize` | query | `integer` | Hayır | Boyut (1 ile 100, varsayılan 25). |
| `externalId` | query | `string` | Hayır | Sisteminizdeki kullanıcı kimliği. |
| `status` | query | `string` | Hayır | Cihaz durumu. |
| `linked` | query | `string` | Hayır | `true` veya `false`. |
| `q` | query | `string` | Hayır | Arama. |

**Yol parametreleri**

```json
{
  "id": "8"
}
```

**Sorgu parametreleri**

```json
{
  "status": "active",
  "pageSize": "2"
}
```

**Örnek yanıt**

```json
{
  "items": [
    {
      "id": "dev_301",
      "platform": "android",
      "externalId": "user-77",
      "status": "active",
      "lastSeenAt": "2026-10-30T09:00:00.000Z"
    }
  ],
  "total": 1840
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Uygulama bulunamadı veya size ait değil. |

</div>
</details>


<a id="push-device"></a>
<details>
<summary><code>GET</code> <b>Cihaz ayrıntıları</b> — <code>/sdk-apps/{id}/devices/{deviceId}</code></summary>

<div>

`GET /sdk-apps/{id}/devices/{deviceId}`

Anahtar yetkisi: `broker.read` · Sandbox: Hayır

Bir cihazın özellikleri, etiketleri, bağlı kişisi ve son olayları.

Varsa yaklaşık konum (yaklaşık 1 km) ve uygulamanın bildirdiği olaylar gelir.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Uygulama kimliği. |
| `deviceId` | path | `string` | Evet | Cihaz kimliği (`dev_…` veya sayı). |

**Yol parametreleri**

```json
{
  "id": "8",
  "deviceId": "dev_301"
}
```

**Örnek yanıt**

```json
{
  "id": "dev_301",
  "platform": "android",
  "externalId": "user-77",
  "tags": {
    "plan": "pro"
  },
  "contact": null
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Cihaz bulunamadı veya size ait değil. |

</div>
</details>


<a id="push-device-delete"></a>
<details>
<summary><code>DELETE</code> <b>Cihazı silme</b> — <code>/sdk-apps/{id}/devices/{deviceId}</code></summary>

<div>

`DELETE /sdk-apps/{id}/devices/{deviceId}`

Anahtar yetkisi: `broker.write` · Sandbox: Hayır

Cihazı uygulamadan siler.

Yanıtın gövdesi yoktur (204). Yalnızca sahip.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Uygulama kimliği. |
| `deviceId` | path | `string` | Evet | Cihaz kimliği (`dev_…` veya sayı). |

**Yol parametreleri**

```json
{
  "id": "8",
  "deviceId": "dev_301"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Cihaz bulunamadı veya size ait değil. |

</div>
</details>


<a id="push-contact-lookup"></a>
<details>
<summary><code>GET</code> <b>Bağlamak için kişi arama</b> — <code>/sdk-apps/{id}/contacts</code></summary>

<div>

`GET /sdk-apps/{id}/contacts`

Anahtar yetkisi: `broker.write` · Sandbox: Hayır

Sahibin rehberindeki kişileri cep telefonu/e-posta/ada göre bulur.

Cihazı mevcut bir kişiye bağlamak için. Sınır: dakikada 120.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Uygulama kimliği. |
| `q` | query | `string` | Hayır | Arama ifadesi (≤100). |

**Yol parametreleri**

```json
{
  "id": "8"
}
```

**Sorgu parametreleri**

```json
{
  "q": "0912"
}
```

**Örnek yanıt**

```json
[
  {
    "id": "801",
    "mobile": "09121234567",
    "name": "علی"
  }
]
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Uygulama bulunamadı veya size ait değil. |
| 429 | `rate_limited` | İstek sayısı izin verilen sınırı aştı; `Retry-After` süresinden sonra tekrar deneyin. |

</div>
</details>


<a id="push-device-link"></a>
<details>
<summary><code>PUT</code> <b>Cihazı kişiye bağlama</b> — <code>/sdk-apps/{id}/devices/{deviceId}/contact</code></summary>

<div>

`PUT /sdk-apps/{id}/devices/{deviceId}/contact`

Anahtar yetkisi: `broker.write` · Sandbox: Hayır

Cihazı mevcut veya yeni bir kişiye bağlar.

Böylece aynı kişiye SMS ve bot ile de ulaşılabilir. `contactId` veya `contact` (cep telefonu, ad, soyadı, şirket, e-posta, şehir, not, Hicri Şemsi doğum tarihi) verin.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Uygulama kimliği. |
| `deviceId` | path | `string` | Evet | Cihaz kimliği (`dev_…` veya sayı). |
| `contactId` | body | `string` | Hayır | Mevcut kişinin kimliği. |
| `contact` | body | `object` | Hayır | Yeni/güncellenmiş kişi bilgileri. |

**Yol parametreleri**

```json
{
  "id": "8",
  "deviceId": "dev_301"
}
```

**Örnek istek**

```json
{
  "contact": {
    "mobile": "09121234567",
    "name": "علی"
  }
}
```

**Örnek yanıt**

```json
{
  "deviceId": "dev_301",
  "contactId": "801"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 400 | `validation_error` | Girdi geçersiz (ayrıntılar yanıtta). |
| 404 | `not_found` | Cihaz bulunamadı veya size ait değil. |
| 429 | `rate_limited` | İstek sayısı izin verilen sınırı aştı; `Retry-After` süresinden sonra tekrar deneyin. |

</div>
</details>


<a id="push-device-unlink"></a>
<details>
<summary><code>DELETE</code> <b>Cihazı kişiden ayırma</b> — <code>/sdk-apps/{id}/devices/{deviceId}/contact</code></summary>

<div>

`DELETE /sdk-apps/{id}/devices/{deviceId}/contact`

Anahtar yetkisi: `broker.write` · Sandbox: Hayır

Cihazın kişiyle bağlantısını kaldırır.

Yanıtın gövdesi yoktur (204). Kişi silinmez.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Uygulama kimliği. |
| `deviceId` | path | `string` | Evet | Cihaz kimliği (`dev_…` veya sayı). |

**Yol parametreleri**

```json
{
  "id": "8",
  "deviceId": "dev_301"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Cihaz bulunamadı veya size ait değil. |

</div>
</details>


<a id="push-send"></a>
<details>
<summary><code>POST</code> <b>Push gönderimi</b> — <code>/sdk-apps/{id}/send</code></summary>

<div>

`POST /sdk-apps/{id}/send`

Anahtar yetkisi: `broker.write` · Sandbox: Hayır

Push bildirimini tüm cihazlara, bir konuya, kimliklere, cep numaralarına, rehber grubuna veya bir segmente gönderir.

Hedef kitleyi `target` modlarından tam olarak biriyle belirtin:
- `all: true` tüm cihazlar
- `topic`
- `externalIds` veya `deviceIds` (en fazla 1000)
- `phones` (kullanıcının uygulamada bildirdiği cep numaraları)
- `groupId` rehber grubu
- `segment` koşul bileşimi: `platform`, `locale`, `appVersion`, `tags`, `activeWithinDays`, `identified`, `country`, `city`, `near {lat, lon, radiusKm}`, `performed` (bildirilen olay)

**Özellikler:** zamanlama (`sendAt`, en fazla 30 gün), her cihazın yerel saati (`sendLocal.time`), sessiz saatler (`quietHours`), A/B testi (yüzde paylı `variants`) ve başarısız cihazlar için yedek SMS (`smsFallback.text`).

**Mesaj:** SDK mesaj yapısına göre `title`, `body`, `image`, `url`/`deepLink`, `data` vb. Sınır: dakikada 60 istek.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Uygulama kimliği. |
| `message` | body | `object` | Evet | Push içeriği (başlık, metin, görsel, bağlantı, veri). |
| `target` | body | `object` | Evet | Hedef kitle (yukarıda). |
| `sendAt` | body | `string (ISO 8601)` | Hayır | Daha sonra gönder (en fazla 30 gün). |
| `sendLocal` | body | `object` | Hayır | Her cihazın yerel saatiyle gönderim için `{ time: "HH:MM" }`; `sendAt` ile birlikte kullanılmaz. |
| `quietHours` | body | `object` | Hayır | `{ from, to }` (HH:MM) sessiz aralık; gece yarısını aşabilir. |
| `variants` | body | `object[]` | Hayır | En fazla 3 sürüm: `{ message, percent }`; yüzdelerin toplamı ≤99. |
| `smsFallback` | body | `object` | Hayır | `{ text }` yedek SMS (yalnızca kişisel uygulama). |

**Yol parametreleri**

```json
{
  "id": "8"
}
```

**Örnek istek**

```json
{
  "message": {
    "title": "تخفیف ویژه",
    "body": "تا فردا ۳۰٪ تخفیف",
    "url": "https://shop.example.com/offer"
  },
  "target": {
    "segment": {
      "platform": "android",
      "activeWithinDays": 30
    }
  }
}
```

**Örnek yanıt**

```json
{
  "messageId": "msg_901",
  "messageIds": [
    "msg_901"
  ],
  "status": "queued",
  "targeted": 1320
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 400 | `validation_error` | Girdi geçersiz (ayrıntılar yanıtta). |
| 404 | `not_found` | Uygulama bulunamadı veya size ait değil. |
| 429 | `rate_limited` | İstek sayısı izin verilen sınırı aştı; `Retry-After` süresinden sonra tekrar deneyin. |

</div>
</details>


<a id="push-message-cancel"></a>
<details>
<summary><code>POST</code> <b>Zamanlanmış push'u iptal etme</b> — <code>/sdk-apps/{id}/messages/{messageId}/cancel</code></summary>

<div>

`POST /sdk-apps/{id}/messages/{messageId}/cancel`

Anahtar yetkisi: `broker.write` · Sandbox: Hayır

Henüz gönderilmemiş push'u iptal eder.

Gönderilmekte olan veya tamamlanmış push'lar iptal edilemez.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Uygulama kimliği. |
| `messageId` | path | `string` | Evet | Mesaj kimliği. |

**Yol parametreleri**

```json
{
  "id": "8",
  "messageId": "msg_901"
}
```

**Örnek yanıt**

```json
{
  "messageId": "msg_901",
  "status": "cancelled"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Mesaj bulunamadı veya size ait değil. |
| 409 | `conflict` | Mesaj artık iptal edilemez. |

</div>
</details>


<a id="push-messages"></a>
<details>
<summary><code>GET</code> <b>Gönderilen push'lar</b> — <code>/sdk-apps/{id}/messages</code></summary>

<div>

`GET /sdk-apps/{id}/messages`

Anahtar yetkisi: `broker.read` · Sandbox: Hayır

Durum ve sayaçlarıyla push geçmişi.

`page`/`pageSize` ile sayfalama.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Uygulama kimliği. |
| `page` | query | `integer` | Hayır | Sayfa. |
| `pageSize` | query | `integer` | Hayır | Boyut (1 ile 100). |

**Yol parametreleri**

```json
{
  "id": "8"
}
```

**Örnek yanıt**

```json
{
  "items": [
    {
      "id": "msg_901",
      "status": "sent",
      "targeted": 1320,
      "delivered": 1280,
      "opened": 210,
      "createdAt": "2026-10-30T10:00:00.000Z"
    }
  ],
  "total": 1
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Uygulama bulunamadı veya size ait değil. |

</div>
</details>


<a id="push-message-stats"></a>
<details>
<summary><code>GET</code> <b>Bir push'un istatistikleri</b> — <code>/sdk-apps/{id}/messages/{messageId}/stats</code></summary>

<div>

`GET /sdk-apps/{id}/messages/{messageId}/stats`

Anahtar yetkisi: `broker.read` · Sandbox: Hayır

Teslim, açılma, tıklama ve her A/B sürümünün dökümü.

Toplu sayılar; A/B testinde her sürüm için ayrı.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Uygulama kimliği. |
| `messageId` | path | `string` | Evet | Mesaj kimliği. |

**Yol parametreleri**

```json
{
  "id": "8",
  "messageId": "msg_901"
}
```

**Örnek yanıt**

```json
{
  "sent": 1320,
  "delivered": 1280,
  "opened": 210,
  "clicked": 95,
  "variants": []
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Mesaj bulunamadı veya size ait değil. |

</div>
</details>


<a id="push-messages-csv"></a>
<details>
<summary><code>GET</code> <b>Push'ların CSV çıktısı</b> — <code>/sdk-apps/{id}/messages/export.csv</code></summary>

<div>

`GET /sdk-apps/{id}/messages/export.csv`

Anahtar yetkisi: `broker.read` · Sandbox: Hayır

Uygulamanın tüm push'larını CSV dosyası olarak verir.

Yanıt `text/csv` biçimindedir ve `push-messages.csv` adlı ek olarak gelir. Sınır: dakikada 10 istek.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Uygulama kimliği. |

**Yol parametreleri**

```json
{
  "id": "8"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Uygulama bulunamadı veya size ait değil. |
| 429 | `rate_limited` | İstek sayısı izin verilen sınırı aştı; `Retry-After` süresinden sonra tekrar deneyin. |

</div>
</details>


<a id="push-analytics"></a>
<details>
<summary><code>GET</code> <b>Uygulama analitiği</b> — <code>/sdk-apps/{id}/analytics</code></summary>

<div>

`GET /sdk-apps/{id}/analytics`

Anahtar yetkisi: `broker.read` · Sandbox: Hayır

Son günler aralığında etkin cihaz, gönderim, teslim ve açılma sayıları.

`days` 1 ile 366 arası (varsayılan 30).

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Uygulama kimliği. |
| `days` | query | `integer` | Hayır | Gün sayısı. |

**Yol parametreleri**

```json
{
  "id": "8"
}
```

**Sorgu parametreleri**

```json
{
  "days": "30"
}
```

**Örnek yanıt**

```json
{
  "devices": 1840,
  "activeDevices": 1250,
  "sent": 15000,
  "delivered": 14600,
  "opened": 2100
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Uygulama bulunamadı veya size ait değil. |

</div>
</details>


<a id="push-insights"></a>
<details>
<summary><code>GET</code> <b>Kullanıcı davranışı içgörüleri</b> — <code>/sdk-apps/{id}/insights</code></summary>

<div>

`GET /sdk-apps/{id}/insights`

Anahtar yetkisi: `broker.read` · Sandbox: Hayır

Platform, ülke, sürüm dağılımı ve uygulamanın en sık olayları.

`days` 1 ile 366 arası.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Uygulama kimliği. |
| `days` | query | `integer` | Hayır | Gün sayısı. |

**Yol parametreleri**

```json
{
  "id": "8"
}
```

**Sorgu parametreleri**

```json
{
  "days": "30"
}
```

**Örnek yanıt**

```json
{
  "platforms": [
    {
      "key": "android",
      "count": 1100
    }
  ],
  "countries": [
    {
      "key": "IR",
      "count": 1700
    }
  ],
  "topEvents": []
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Uygulama bulunamadı veya size ait değil. |

</div>
</details>


<a id="push-transports"></a>
<details>
<summary><code>GET</code> <b>Gönderim kanallarının durumu</b> — <code>/sdk-apps/{id}/transports</code></summary>

<div>

`GET /sdk-apps/{id}/transports`

Anahtar yetkisi: `broker.read` · Sandbox: Hayır

Hangi kanalların (FCM, doğrudan APNs, web push) ayarlandığı.

Gizli bilgiler asla döndürülmez; yalnızca açık kısım (anahtar kimliği, VAPID açık anahtarı).

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Uygulama kimliği. |

**Yol parametreleri**

```json
{
  "id": "8"
}
```

**Örnek yanıt**

```json
{
  "fcm": {
    "configured": true
  },
  "apns": {
    "configured": false
  },
  "webpush": {
    "configured": true,
    "publicKey": "BN…"
  }
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Uygulama bulunamadı veya size ait değil. |

</div>
</details>


<a id="push-apns-set"></a>
<details>
<summary><code>PUT</code> <b>Doğrudan APNs ayarlama</b> — <code>/sdk-apps/{id}/apns</code></summary>

<div>

`PUT /sdk-apps/{id}/apns`

Anahtar yetkisi: `broker.write` · Sandbox: Hayır

iOS'a doğrudan gönderim için Apple APNs anahtarını kaydeder.

`.p8` dosyası şifrelenerek saklanır. Yalnızca sahip; sınır: saatte 10 kez.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Uygulama kimliği. |
| `keyId` | body | `string` | Evet | Anahtar kimliği (10 büyük harf/rakam karakteri). |
| `teamId` | body | `string` | Evet | Ekip kimliği (10 karakter). |
| `bundleId` | body | `string` | Evet | Paket kimliği (bundle ID). |
| `key` | body | `string` | Evet | `.p8` dosyasının içeriği. |
| `sandbox` | body | `boolean` | Hayır | Apple test ortamı. |

**Yol parametreleri**

```json
{
  "id": "8"
}
```

**Örnek istek**

```json
{
  "keyId": "ABCDE12345",
  "teamId": "TEAM123456",
  "bundleId": "com.example.shop",
  "key": "-----BEGIN PRIVATE KEY-----…"
}
```

**Örnek yanıt**

```json
{
  "configured": true,
  "keyId": "ABCDE12345"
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


<a id="push-apns-delete"></a>
<details>
<summary><code>DELETE</code> <b>APNs'i silme</b> — <code>/sdk-apps/{id}/apns</code></summary>

<div>

`DELETE /sdk-apps/{id}/apns`

Anahtar yetkisi: `broker.write` · Sandbox: Hayır

APNs ayarlarını temizler.

Yanıtın gövdesi yoktur (204). Yalnızca sahip.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Uygulama kimliği. |

**Yol parametreleri**

```json
{
  "id": "8"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Uygulama bulunamadı veya size ait değil. |

</div>
</details>


<a id="push-webpush-set"></a>
<details>
<summary><code>POST</code> <b>Web push'u etkinleştirme</b> — <code>/sdk-apps/{id}/webpush</code></summary>

<div>

`POST /sdk-apps/{id}/webpush`

Anahtar yetkisi: `broker.write` · Sandbox: Hayır

VAPID anahtarını oluşturur (veya yeniler) ve açık anahtarı döndürür.

`subject`, `mailto:` veya `https://` olmalıdır. `rotate: true` ile yeni anahtar eskisinin yerini alır ve abonelerin yeniden abone olması gerekir. Yalnızca sahip; sınır: saatte 10 kez.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Uygulama kimliği. |
| `subject` | body | `string` | Evet | `mailto:admin@example.com` gibi. |
| `rotate` | body | `boolean` | Hayır | Yeni anahtar oluştur. |

**Yol parametreleri**

```json
{
  "id": "8"
}
```

**Örnek istek**

```json
{
  "subject": "mailto:admin@example.com"
}
```

**Örnek yanıt**

```json
{
  "configured": true,
  "publicKey": "BN…"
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


<a id="push-webpush-delete"></a>
<details>
<summary><code>DELETE</code> <b>Web push'u silme</b> — <code>/sdk-apps/{id}/webpush</code></summary>

<div>

`DELETE /sdk-apps/{id}/webpush`

Anahtar yetkisi: `broker.write` · Sandbox: Hayır

VAPID anahtarlarını siler.

Yanıtın gövdesi yoktur (204). Yalnızca sahip.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Uygulama kimliği. |

**Yol parametreleri**

```json
{
  "id": "8"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Uygulama bulunamadı veya size ait değil. |

</div>
</details>


<a id="push-auto-list"></a>
<details>
<summary><code>GET</code> <b>Push otomasyonları</b> — <code>/sdk-apps/{id}/automations</code></summary>

<div>

`GET /sdk-apps/{id}/automations`

Anahtar yetkisi: `broker.read` · Sandbox: Hayır

Uygulamanın olay tabanlı push'ları.

Her otomasyon, olayı gördüğünde (örneğin «terk edilmiş sepet») bir gecikmeden sonra push gönderir.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Uygulama kimliği. |

**Yol parametreleri**

```json
{
  "id": "8"
}
```

**Örnek yanıt**

```json
[
  {
    "id": "3",
    "name": "سبد رهاشده",
    "triggerEvent": "cart_abandoned",
    "delaySeconds": 3600,
    "status": "active"
  }
]
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Uygulama bulunamadı veya size ait değil. |

</div>
</details>


<a id="push-auto-create"></a>
<details>
<summary><code>POST</code> <b>Push otomasyonu oluşturma</b> — <code>/sdk-apps/{id}/automations</code></summary>

<div>

`POST /sdk-apps/{id}/automations`

Anahtar yetkisi: `broker.write` · Sandbox: Hayır

Olay tabanlı bir push tanımlar.

Çalıştırmalar normal gönderim süreciyle aynı yoldan ilerler (plan kontrolü, makbuz, analiz).

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Uygulama kimliği. |
| `name` | body | `string` | Evet | Ad (≤80). |
| `triggerEvent` | body | `string` | Evet | Uygulamanın bildirdiği ve çalıştırmayı başlatan olay. |
| `cancelOnEvent` | body | `string` | Hayır | Bekleyen çalıştırmayı iptal eden olay (örneğin satın alma). |
| `delaySeconds` | body | `integer` | Hayır | Gönderime kadar gecikme. |
| `capHours` | body | `integer` | Hayır | Bir cihaz için iki gönderim arasındaki asgari süre (saat, en fazla 2160). |
| `message` | body | `object` | Evet | Push içeriği. |

**Yol parametreleri**

```json
{
  "id": "8"
}
```

**Örnek istek**

```json
{
  "name": "سبد رهاشده",
  "triggerEvent": "cart_abandoned",
  "cancelOnEvent": "purchase",
  "delaySeconds": 3600,
  "capHours": 24,
  "message": {
    "title": "سبدتان منتظر است",
    "body": "خرید را کامل کنید"
  }
}
```

**Örnek yanıt**

```json
{
  "id": "3",
  "status": "active"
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


<a id="push-auto-update"></a>
<details>
<summary><code>PATCH</code> <b>Otomasyonu düzenleme</b> — <code>/sdk-apps/{id}/automations/{aid}</code></summary>

<div>

`PATCH /sdk-apps/{id}/automations/{aid}`

Anahtar yetkisi: `broker.write` · Sandbox: Hayır

Otomasyonun alanlarını veya durumunu (`active`/`paused`) değiştirir.

En az bir alan.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Uygulama kimliği. |
| `aid` | path | `string` | Evet | Otomasyon kimliği. |
| `status` | body | `string` | Hayır | `active` veya `paused`. |
| `delaySeconds` | body | `integer` | Hayır | Gecikme. |
| `message` | body | `object` | Hayır | Yeni içerik. |

**Yol parametreleri**

```json
{
  "id": "8",
  "aid": "3"
}
```

**Örnek istek**

```json
{
  "status": "paused"
}
```

**Örnek yanıt**

```json
{
  "id": "3",
  "status": "paused"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Otomasyon bulunamadı veya size ait değil. |

</div>
</details>


<a id="push-auto-delete"></a>
<details>
<summary><code>DELETE</code> <b>Otomasyonu silme</b> — <code>/sdk-apps/{id}/automations/{aid}</code></summary>

<div>

`DELETE /sdk-apps/{id}/automations/{aid}`

Anahtar yetkisi: `broker.write` · Sandbox: Hayır

Otomasyonu siler.

Yanıtın gövdesi yoktur (204).

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Uygulama kimliği. |
| `aid` | path | `string` | Evet | Otomasyon kimliği. |

**Yol parametreleri**

```json
{
  "id": "8",
  "aid": "3"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Otomasyon bulunamadı veya size ait değil. |

</div>
</details>


<a id="push-auto-runs"></a>
<details>
<summary><code>GET</code> <b>Otomasyon çalıştırmaları</b> — <code>/sdk-apps/{id}/automations/{aid}/runs</code></summary>

<div>

`GET /sdk-apps/{id}/automations/{aid}/runs`

Anahtar yetkisi: `broker.read` · Sandbox: Hayır

Son çalıştırmalar (bekleyen, gönderilen, iptal edilen).

Hata ayıklama için.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Uygulama kimliği. |
| `aid` | path | `string` | Evet | Otomasyon kimliği. |

**Yol parametreleri**

```json
{
  "id": "8",
  "aid": "3"
}
```

**Örnek yanıt**

```json
[
  {
    "id": "77",
    "deviceId": "dev_301",
    "status": "sent",
    "dueAt": "2026-10-30T11:00:00.000Z"
  }
]
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Otomasyon bulunamadı veya size ait değil. |

</div>
</details>


<a id="push-forms"></a>
<details>
<summary><code>GET</code> <b>Uygulama formları</b> — <code>/sdk-apps/{id}/forms</code></summary>

<div>

`GET /sdk-apps/{id}/forms`

Anahtar yetkisi: `broker.read` · Sandbox: Hayır

Uygulamada veya web'de gösterilen kayıt/anket formları.

Formu göndermek kişiyi rehberdeki bir gruba ekler.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Uygulama kimliği. |

**Yol parametreleri**

```json
{
  "id": "8"
}
```

**Örnek yanıt**

```json
[
  {
    "id": "4",
    "name": "ثبت‌نام خبرنامه",
    "title": "عضو شوید",
    "status": "active"
  }
]
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Uygulama bulunamadı veya size ait değil. |

</div>
</details>


<a id="push-form-create"></a>
<details>
<summary><code>POST</code> <b>Form oluşturma</b> — <code>/sdk-apps/{id}/forms</code></summary>

<div>

`POST /sdk-apps/{id}/forms`

Anahtar yetkisi: `broker.write` · Sandbox: Hayır

İstenen alanlarla bir form oluşturur.

`fields` alan listesidir (tür, etiket, zorunluluk). `consentText` zorunlu bir onay kutusu ekler. Cep numarasının SMS ile doğrulanması gerekiyorsa, kodları gönderecek ve ücretini ödeyecek hattı `verifyLineId` ile verin.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Uygulama kimliği. |
| `name` | body | `string` | Evet | Dahili ad (≤80). |
| `title` | body | `string` | Evet | Görünen başlık (≤120). |
| `description` | body | `string` | Hayır | Açıklama (≤500). |
| `fields` | body | `object[]` | Hayır | Form alanları. |
| `groupName` | body | `string` | Hayır | Kayıtların ekleneceği rehber grubu. |
| `consentText` | body | `string` | Hayır | Onay metni (≤300). |
| `submitText` | body | `string` | Hayır | Düğme metni. |
| `successMessage` | body | `string` | Hayır | Başarı mesajı. |
| `verifyLineId` | body | `string` | Hayır | Cep numarası doğrulama kodunu gönderecek hat. |

**Yol parametreleri**

```json
{
  "id": "8"
}
```

**Örnek istek**

```json
{
  "name": "ثبت‌نام خبرنامه",
  "title": "عضو خبرنامه شوید",
  "fields": [
    {
      "key": "mobile",
      "type": "mobile",
      "label": "موبایل",
      "required": true
    }
  ],
  "consentText": "با دریافت پیام موافقم"
}
```

**Örnek yanıt**

```json
{
  "id": "4",
  "name": "ثبت‌نام خبرنامه",
  "status": "active"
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


<a id="push-form-update"></a>
<details>
<summary><code>PATCH</code> <b>Formu düzenleme</b> — <code>/sdk-apps/{id}/forms/{fid}</code></summary>

<div>

`PATCH /sdk-apps/{id}/forms/{fid}`

Anahtar yetkisi: `broker.write` · Sandbox: Hayır

Formun alanlarını değiştirir.

Oluşturmadaki her alan düzenlenebilir.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Uygulama kimliği. |
| `fid` | path | `string` | Evet | Form kimliği. |
| `title` | body | `string` | Hayır | Başlık. |
| `fields` | body | `object[]` | Hayır | Alanlar. |
| `status` | body | `string` | Hayır | Durum. |

**Yol parametreleri**

```json
{
  "id": "8",
  "fid": "4"
}
```

**Örnek istek**

```json
{
  "title": "عضو شوید"
}
```

**Örnek yanıt**

```json
{
  "id": "4",
  "title": "عضو شوید"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Form bulunamadı veya size ait değil. |

</div>
</details>


<a id="push-form-delete"></a>
<details>
<summary><code>DELETE</code> <b>Formu silme</b> — <code>/sdk-apps/{id}/forms/{fid}</code></summary>

<div>

`DELETE /sdk-apps/{id}/forms/{fid}`

Anahtar yetkisi: `broker.write` · Sandbox: Hayır

Formu siler.

Yanıtın gövdesi yoktur (204). Kaydedilen kişiler kalır.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Uygulama kimliği. |
| `fid` | path | `string` | Evet | Form kimliği. |

**Yol parametreleri**

```json
{
  "id": "8",
  "fid": "4"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Form bulunamadı veya size ait değil. |

</div>
</details>


<a id="push-form-stats"></a>
<details>
<summary><code>GET</code> <b>Form istatistikleri</b> — <code>/sdk-apps/{id}/forms/{fid}/stats</code></summary>

<div>

`GET /sdk-apps/{id}/forms/{fid}/stats`

Anahtar yetkisi: `broker.read` · Sandbox: Hayır

Formun görüntülenme, gönderim ve dönüşüm oranı.

`days` 1 ile 366 arası.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Uygulama kimliği. |
| `fid` | path | `string` | Evet | Form kimliği. |
| `days` | query | `integer` | Hayır | Gün sayısı. |

**Yol parametreleri**

```json
{
  "id": "8",
  "fid": "4"
}
```

**Sorgu parametreleri**

```json
{
  "days": "30"
}
```

**Örnek yanıt**

```json
{
  "views": 900,
  "submissions": 140,
  "conversion": 15.6
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Form bulunamadı veya size ait değil. |

</div>
</details>


<a id="push-feeds"></a>
<details>
<summary><code>GET</code> <b>Otomatik feed'ler</b> — <code>/sdk-apps/{id}/feeds</code></summary>

<div>

`GET /sdk-apps/{id}/feeds`

Anahtar yetkisi: `broker.read` · Sandbox: Hayır

Yeni içerik yayımlandığında push gönderen RSS/Atom feed'leri.

Kontrol aralığı 15 ile 1440 dakika arasıdır.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Uygulama kimliği. |

**Yol parametreleri**

```json
{
  "id": "8"
}
```

**Örnek yanıt**

```json
[
  {
    "id": "2",
    "name": "وبلاگ",
    "url": "https://blog.example.com/feed",
    "intervalMinutes": 60,
    "status": "active"
  }
]
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Uygulama bulunamadı veya size ait değil. |

</div>
</details>


<a id="push-feed-create"></a>
<details>
<summary><code>POST</code> <b>Feed oluşturma</b> — <code>/sdk-apps/{id}/feeds</code></summary>

<div>

`POST /sdk-apps/{id}/feeds`

Anahtar yetkisi: `broker.write` · Sandbox: Hayır

Bir feed'i uygulamaya bağlar.

Her kontrolde en fazla `maxPerRun` (1 ile 5) yeni içerik push edilir. Sınır: saatte 20 feed.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Uygulama kimliği. |
| `name` | body | `string` | Evet | Ad. |
| `url` | body | `string` | Evet | Feed adresi (8 ile 500 karakter). |
| `intervalMinutes` | body | `integer` | Hayır | Kontrol aralığı (15 ile 1440, varsayılan 60). |
| `maxPerRun` | body | `integer` | Hayır | Kontrol başına içerik sınırı (1 ile 5, varsayılan 3). |
| `target` | body | `object` | Hayır | Push hedef kitlesi; varsayılan `{ all: true }`. |

**Yol parametreleri**

```json
{
  "id": "8"
}
```

**Örnek istek**

```json
{
  "name": "وبلاگ",
  "url": "https://blog.example.com/feed",
  "intervalMinutes": 60
}
```

**Örnek yanıt**

```json
{
  "id": "2",
  "status": "active"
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


<a id="push-feed-update"></a>
<details>
<summary><code>PATCH</code> <b>Feed'i düzenleme</b> — <code>/sdk-apps/{id}/feeds/{fid}</code></summary>

<div>

`PATCH /sdk-apps/{id}/feeds/{fid}`

Anahtar yetkisi: `broker.write` · Sandbox: Hayır

Feed'in ayarlarını veya durumunu değiştirir.

Sınır: saatte 30 kez.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Uygulama kimliği. |
| `fid` | path | `string` | Evet | Feed kimliği. |
| `intervalMinutes` | body | `integer` | Hayır | Kontrol aralığı. |
| `status` | body | `string` | Hayır | `active` veya `paused`. |

**Yol parametreleri**

```json
{
  "id": "8",
  "fid": "2"
}
```

**Örnek istek**

```json
{
  "status": "paused"
}
```

**Örnek yanıt**

```json
{
  "id": "2",
  "status": "paused"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Feed bulunamadı veya size ait değil. |
| 429 | `rate_limited` | İstek sayısı izin verilen sınırı aştı; `Retry-After` süresinden sonra tekrar deneyin. |

</div>
</details>


<a id="push-feed-delete"></a>
<details>
<summary><code>DELETE</code> <b>Feed'i silme</b> — <code>/sdk-apps/{id}/feeds/{fid}</code></summary>

<div>

`DELETE /sdk-apps/{id}/feeds/{fid}`

Anahtar yetkisi: `broker.write` · Sandbox: Hayır

Feed'i siler.

Yanıtın gövdesi yoktur (204).

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Uygulama kimliği. |
| `fid` | path | `string` | Evet | Feed kimliği. |

**Yol parametreleri**

```json
{
  "id": "8",
  "fid": "2"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Feed bulunamadı veya size ait değil. |

</div>
</details>


<a id="push-feed-check"></a>
<details>
<summary><code>POST</code> <b>Feed'i hemen kontrol etme</b> — <code>/sdk-apps/{id}/feeds/{fid}/check</code></summary>

<div>

`POST /sdk-apps/{id}/feeds/{fid}/check`

Anahtar yetkisi: `broker.write` · Sandbox: Hayır

Feed'i hemen okur ve yeni içerikleri push eder.

Sınır: dakikada 10 kez.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Uygulama kimliği. |
| `fid` | path | `string` | Evet | Feed kimliği. |

**Yol parametreleri**

```json
{
  "id": "8",
  "fid": "2"
}
```

**Örnek yanıt**

```json
{
  "found": 2,
  "sent": 2
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Feed bulunamadı veya size ait değil. |
| 429 | `rate_limited` | İstek sayısı izin verilen sınırı aştı; `Retry-After` süresinden sonra tekrar deneyin. |

</div>
</details>
