# SMS

[← Tüm kategoriler](README.md) · [فارسی](../fa/sms.md) · [English](../en/sms.md) · [العربية](../ar/sms.md) · **Türkçe** · [Русский](../ru/sms.md)

<div>

Açmak için bir öğeye tıklayın.

</div>

<a id="send-sos"></a>
<details>
<summary><code>POST</code> <b>Garantili gönderim (SOS)</b> — <code>/sms/sos</code></summary>

<div>

`POST /sms/sos`

Anahtar yetkisi: `sms.send` · Sandbox: Hayır

Kritik mesajı, sağlayıcıya otomatik yedek geçişiyle platform rotaları üzerinden gönderin.

Hattınızın sağlayıcısına bağlı olan normal gönderimin aksine, mesaj platformun etkin rotaları üzerinden (öncelik sırasıyla) gönderilir ve bir sağlayıcı hata verirse otomatik olarak sonraki sağlayıcı denenir. Yalnızca acil mesajlar içindir ve en fazla 200 alıcıya gönderilebilir; ayrı bir tarifeyle (`sms.sos`) ücretlendirilir ve kullanıcı grubunuz için SOS tarifesi tanımlanmamışsa 422 hatası alırsınız.

**Yanıt alanları:** `batchId`, `count`, `totalPrice` ve `replayed`, `POST /sms/send` ile aynıdır. Her mesajın durumunu `GET /sms/messages/{id}` ile takip edin.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `to` | body | `string \| string[]` | Evet | Alıcı numarası (numaraları); en fazla 200. |
| `text` | body | `string` | Evet | Mesaj metni (en fazla 1000 karakter). |
| `Idempotency-Key` | header | `string` | Hayır | Benzersiz anahtar (en fazla 100 karakter). Aynı anahtarla yeniden göndermek yinelenen mesaj oluşturmaz, önceki sonucu döndürür. |

**Başlıklar**

```json
{
  "Idempotency-Key": "alert-77"
}
```

**Örnek istek**

```json
{
  "to": [
    "09121234567"
  ],
  "text": "هشدار: قطعی سرویس"
}
```

**Örnek yanıt**

```json
{
  "batchId": "920",
  "count": 1,
  "totalPrice": "5000",
  "replayed": false
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 400 | `validation_error` | 200'den fazla alıcı veya geçersiz girdi. |
| 402 | `insufficient_balance` | Bakiye yetersiz. |
| 409 | `conflict` | Şu anda kullanılabilir bir gönderim rotası yok. |
| 422 | `no_price` | SOS hizmeti için tarife tanımlanmamış. |

</div>
</details>


<a id="send-sms"></a>
<details>
<summary><code>POST</code> <b>SMS gönderimi</b> — <code>/sms/send</code></summary>

<div>

`POST /sms/send`

Anahtar yetkisi: `sms.send` · Sandbox: Evet

Bir metni bir veya birden fazla alıcıya ya da telefon rehberi gruplarına gönderin.

Metni alıcı numaralarına gönderir. Numaralar otomatik olarak normalleştirilir ve yinelenenler kaldırılır; tek bir numara bile geçersizse isteğin tamamı reddedilir ve hiçbir ücret kesilmez. Ücret gönderimden önce bloke edilir ve gönderimden sonra kesinleşir; başarısız mesajların ücreti otomatik olarak iade edilir. Ücretsiz test için test anahtarı ve `lineId: "sandbox"` kullanın.

**Yanıt alanları:**
- `batchId` — gönderim grubunun kimliği; iptal/duraklatma/devam ettirme (`/sms/batches/{id}/…`) ve takip için kullanılır. Her gruptaki mesajları `GET /sms/messages` ile görürsünüz.
- `count` — kaydedilen mesaj sayısı (yinelenenler ve engellenenler çıkarıldıktan sonra).
- `totalPrice` — bloke edilen toplam ücret, riyal cinsinden (dize).
- `replayed` — `true` ise aynı `Idempotency-Key` daha önce kaydedilmiş ve önceki gönderimin sonucu döndürülmüştür; yeni mesaj oluşturulmadı ve ücret kesilmedi.
- `scheduledAt` — yalnızca zamanlanmış gönderimler için.
- `blocked` — yalnızca güvenlik duvarı bazı mesajları reddettiğinde; bunların sayısı (ücret kesilmez).
- `held` — yalnızca güvenlik duvarı bazı mesajları incelemeye aldığında; bunların sayısı.

Başarılı yanıt, mesajların teslim edildiği değil, **kabul edilip kuyruğa alındığı** anlamına gelir; her mesajın durumunu `GET /sms/messages/{id}` ile görün (`queued` → `sent` → `delivered` veya `failed`).

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `lineId` | body | `string` | Evet | Gönderici hattın kimliği (`GET /sms/lines` ile alınır). Test anahtarı için değer `sandbox`. |
| `to` | body | `string \| string[]` | Hayır | Alıcı numarası (numaraları); `09121234567`, `+989121234567` biçimleri ve Farsça rakamlar kabul edilir. En fazla 10.000 numara. |
| `groupIds` | body | `string[]` | Hayır | Telefon rehberi grup kimlikleri; aboneliğini iptal etmiş kişiler çıkarılır. `to` veya `groupIds` alanlarından en az biri zorunludur. |
| `text` | body | `string` | Evet | Mesaj metni (en fazla 1000 karakter). Farsça: tek parçalı mesajda 70 karakter, çok parçalı mesajın her parçasında 67 karakter. |
| `scheduledAt` | body | `string (ISO 8601)` | Hayır | Gelecekteki gönderim zamanı (en az 1 dakika, en fazla 60 gün sonra). Ücret o anda bloke edilir ve mesaj belirlenen zamanda gönderilir; o zamana kadar `POST /sms/batches/{batchId}/cancel` ile iptal edilebilir. Liste: `GET /sms/scheduled`. |
| `gradual` | body | `{ chunkSize, intervalMinutes }` | Hayır | Kademeli gönderim: her `intervalMinutes` dakikada (1 ile 1440 arası) `chunkSize` adet mesaj (1 ile 10.000 arası) serbest bırakılır. Toplam ücret baştan bloke edilir; duraklatma/devam/iptal: `POST /sms/batches/{batchId}/pause\|resume\|cancel` (iptal yalnızca kalan kısmı iade eder). `scheduledAt` ile birlikte kullanılabilir. |
| `sosFallback` | body | `boolean` | Hayır | Mesaj sonuçta ulaşmazsa (sağlayıcı reddettiyse veya «teslim edilmedi» raporu geldiyse) SOS hatlarından, SOS tarifesiyle, garantili gönderim (SOS) kullanılarak bir kez daha gönderilir. Varsayılan false. |
| `Idempotency-Key` | header | `string` | Hayır | Benzersiz anahtar (en fazla 100 karakter). Aynı anahtarla yeniden göndermek yinelenen mesaj oluşturmaz, önceki sonucu döndürür. |

**Başlıklar**

```json
{
  "Idempotency-Key": "order-1042"
}
```

**Örnek istek**

```json
{
  "lineId": "1",
  "to": [
    "09121234567",
    "09351234567"
  ],
  "text": "سفارش شما ارسال شد"
}
```

**Örnek yanıt**

```json
{
  "batchId": "918",
  "count": 2,
  "totalPrice": "1960",
  "replayed": false
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 400 | `invalid_recipients` | Bir veya birkaç numara geçersiz (liste `details` içinde). |
| 402 | `insufficient_balance` | Bakiye yetersiz. |
| 403 | `` | Hesap kimlik doğrulaması tamamlanmamış veya anahtarın `sms.send` izni yok. |
| 404 | `` | Hat mevcut değil veya erişiminize açık değil. |
| 422 | `no_price` | Bu hizmet için tarife tanımlanmamış. |

</div>
</details>


<a id="quote-sms"></a>
<details>
<summary><code>POST</code> <b>Ücret tahmini</b> — <code>/sms/quote</code></summary>

<div>

`POST /sms/quote`

Anahtar yetkisi: `sms.read` · Sandbox: Evet

Bir gönderimin kesin ücretini, gönderim yapmadan ve bakiye kesmeden döndürür.

`POST /sms/send` ile aynı hesaplamayı yapar (parça sayısı, operatör tarifesi ve hacim), ancak hiçbir şey oluşturmaz.

**Yanıt alanları:**
- `count` — geçerli alıcı sayısı (yinelenenler çıkarıldıktan sonra).
- `parts` — alıcı başına SMS parça sayısı (uzunluk ve karakter türüne göre).
- `totalPrice` — riyal cinsinden toplam ücret (dize).
- `blocked` / `held` — yalnızca güvenlik duvarı bazı mesajları reddettiğinde veya beklettiğinde.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `lineId` | body | `string` | Evet | Gönderici hat kimliği. |
| `to` | body | `string \| string[]` | Hayır | Alıcılar. |
| `groupIds` | body | `string[]` | Hayır | Telefon rehberi grupları. |
| `text` | body | `string` | Evet | Mesaj metni. |

**Örnek istek**

```json
{
  "lineId": "1",
  "to": [
    "09121234567"
  ],
  "text": "سلام"
}
```

**Örnek yanıt**

```json
{
  "count": 1,
  "parts": 1,
  "totalPrice": "980"
}
```

</div>
</details>


<a id="send-pattern"></a>
<details>
<summary><code>POST</code> <b>Kalıp (şablon) ile gönderim</b> — <code>/sms/pattern</code></summary>

<div>

`POST /sms/pattern`

Anahtar yetkisi: `sms.send` · Sandbox: Evet

Onaylı bir şablona parametre yerleştirerek mesaj gönderin — doğrulama kodları ve işlemsel mesajlar için uygundur.

Önce şablonu panelde («Mesaj kalıpları») oluşturun ve onaylanmasını bekleyin. Metindeki değişkenler `{name}` biçiminde yazılır ve tamamı `params` içinde yer almalıdır.

**Yanıt alanları:**
- `batchId` — gönderim grubunun kimliği; iptal/duraklatma/devam ettirme (`/sms/batches/{id}/…`) ve takip için kullanılır. Her gruptaki mesajları `GET /sms/messages` ile görürsünüz.
- `count` — kaydedilen mesaj sayısı (yinelenenler ve engellenenler çıkarıldıktan sonra).
- `totalPrice` — bloke edilen toplam ücret, riyal cinsinden (dize).
- `replayed` — `true` ise aynı `Idempotency-Key` daha önce kaydedilmiş ve önceki gönderimin sonucu döndürülmüştür; yeni mesaj oluşturulmadı ve ücret kesilmedi.
- `scheduledAt` — yalnızca zamanlanmış gönderimler için.
- `blocked` — yalnızca güvenlik duvarı bazı mesajları reddettiğinde; bunların sayısı (ücret kesilmez).
- `held` — yalnızca güvenlik duvarı bazı mesajları incelemeye aldığında; bunların sayısı.

Başarılı yanıt, mesajların teslim edildiği değil, **kabul edilip kuyruğa alındığı** anlamına gelir; her mesajın durumunu `GET /sms/messages/{id}` ile görün (`queued` → `sent` → `delivered` veya `failed`).

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `code` | body | `string` | Evet | Panelde şablon oluşturulduktan sonra gösterilen kalıp kodu. |
| `to` | body | `string` | Evet | Alıcı numarası (tek numara). |
| `params` | body | `object` | Hayır | Şablon değişkenlerinin değerleri, örneğin `{"code": "4821"}`. |
| `sosFallback` | body | `boolean` | Hayır | Bu gönderim için SOS yedeklemesi; verilmezse kalıbın kendi ayarı (panelde açık/kapalı) uygulanır. SOS mesajı, işlenmiş aynı metinle gider. |
| `Idempotency-Key` | header | `string` | Hayır | Benzersiz anahtar (en fazla 100 karakter). Aynı anahtarla yeniden göndermek yinelenen mesaj oluşturmaz, önceki sonucu döndürür. |

**Örnek istek**

```json
{
  "code": "k3f9a2",
  "to": "09121234567",
  "params": {
    "code": "4821"
  }
}
```

**Örnek yanıt**

```json
{
  "batchId": "919",
  "count": 1,
  "totalPrice": "980",
  "replayed": false
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 400 | `missing_params` | Şablon değişkenlerinden biri `params` içinde yok. |
| 403 | `` | Kalıp henüz onaylanmadı. |
| 404 | `` | Kalıp bulunamadı. |

</div>
</details>


<a id="list-messages"></a>
<details>
<summary><code>GET</code> <b>Mesaj listesi</b> — <code>/sms/messages</code></summary>

<div>

`GET /sms/messages`

Anahtar yetkisi: `sms.read` · Sandbox: Evet

Teslim durumlarıyla birlikte son gönderilen mesajlar.

En yeniler önce gelir. Sayfalama için `before` (önceki sayfanın son mesajının kimliği) kullanın. Çıktı bir mesaj dizisidir.

**Her mesajın alanları:**
- `id` — mesaj kimliği (dize).
- `kind` — tür: `normal` (normal gönderim), `pattern` (kalıp/şablon), `bulk` (toplu gönderim).
- `to` — alıcı numarası; `body` — mesaj metni; `parts` — SMS parça sayısı (mesaj uzunluğu).
- `totalPrice` — riyal cinsinden toplam ücret, dize olarak.
- `status` — mesaj durumu (aşağıdaki tablo).
- `error` — başarısızlık veya süre dolma nedeni; diğer durumlarda `null`.
- `sandbox` — `true` ise test anahtarıyla gönderilmiştir ve ücretsizdir.
- `createdAt` mesajın kaydı, `sentAt` operatöre iletim, `deliveredAt` alıcıya teslim (ISO 8601, UTC); o aşamaya ulaşılana kadar `null`.

**`status` değerleri:**
- `scheduled` — zamanlanmış; gönderim zamanı henüz gelmedi (ücret bloke edildi).
- `queued` — gönderim kuyruğunda.
- `sent` — operatöre iletildi; alıcıya teslim raporu bekleniyor.
- `delivered` — alıcının telefonuna ulaştı (nihai durum).
- `failed` — gönderim veya teslim başarısız; nedeni `error` alanındadır ve ücret (hat ayarına göre) cüzdana iade edilir (nihai durum).
- `blocked` — güvenlik duvarı mesajı veya içeriğini engelledi, gönderilmedi (nihai durum).
- `expired` — operatörden nihai rapor süresi içinde gelmedi; teslim durumu belirsiz (nihai durum).
- `cancelled` — gönderilmeden önce iptal edildi ve bloke edilen ücret iade edildi (nihai durum).

Normal akış: `queued` → `sent` → `delivered` veya `failed`. Test modunda (sandbox) mesaj hemen `delivered` olur.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `take` | query | `integer` | Hayır | Adet (varsayılan 50, en fazla 200). |
| `before` | query | `string` | Hayır | Yalnızca daha küçük kimlikli mesajlar. |

**Sorgu parametreleri**

```json
{
  "take": "2"
}
```

**Örnek yanıt**

```json
[
  {
    "id": "5521",
    "kind": "normal",
    "to": "09121234567",
    "body": "سلام",
    "parts": 1,
    "totalPrice": "980",
    "status": "delivered",
    "error": null,
    "sandbox": false,
    "createdAt": "2026-10-07T10:20:00.000Z",
    "sentAt": "2026-10-07T10:20:01.000Z",
    "deliveredAt": "2026-10-07T10:20:03.000Z"
  }
]
```

</div>
</details>


<a id="get-message"></a>
<details>
<summary><code>GET</code> <b>Tek mesajın ayrıntıları</b> — <code>/sms/messages/{id}</code></summary>

<div>

`GET /sms/messages/{id}`

Anahtar yetkisi: `sms.read` · Sandbox: Evet

Kimliğe göre bir mesajın durumu ve ayrıntıları.

Kimlik, mesaj listesi yanıtında yer alır. Yapı ve durum değerleri mesaj listesiyle aynıdır.

**Her mesajın alanları:**
- `id` — mesaj kimliği (dize).
- `kind` — tür: `normal` (normal gönderim), `pattern` (kalıp/şablon), `bulk` (toplu gönderim).
- `to` — alıcı numarası; `body` — mesaj metni; `parts` — SMS parça sayısı (mesaj uzunluğu).
- `totalPrice` — riyal cinsinden toplam ücret, dize olarak.
- `status` — mesaj durumu (aşağıdaki tablo).
- `error` — başarısızlık veya süre dolma nedeni; diğer durumlarda `null`.
- `sandbox` — `true` ise test anahtarıyla gönderilmiştir ve ücretsizdir.
- `createdAt` mesajın kaydı, `sentAt` operatöre iletim, `deliveredAt` alıcıya teslim (ISO 8601, UTC); o aşamaya ulaşılana kadar `null`.

**`status` değerleri:**
- `scheduled` — zamanlanmış; gönderim zamanı henüz gelmedi (ücret bloke edildi).
- `queued` — gönderim kuyruğunda.
- `sent` — operatöre iletildi; alıcıya teslim raporu bekleniyor.
- `delivered` — alıcının telefonuna ulaştı (nihai durum).
- `failed` — gönderim veya teslim başarısız; nedeni `error` alanındadır ve ücret (hat ayarına göre) cüzdana iade edilir (nihai durum).
- `blocked` — güvenlik duvarı mesajı veya içeriğini engelledi, gönderilmedi (nihai durum).
- `expired` — operatörden nihai rapor süresi içinde gelmedi; teslim durumu belirsiz (nihai durum).
- `cancelled` — gönderilmeden önce iptal edildi ve bloke edilen ücret iade edildi (nihai durum).

Normal akış: `queued` → `sent` → `delivered` veya `failed`. Test modunda (sandbox) mesaj hemen `delivered` olur.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Mesaj kimliği. |

**Yol parametreleri**

```json
{
  "id": "5521"
}
```

**Örnek yanıt**

```json
{
  "id": "5521",
  "kind": "normal",
  "to": "09121234567",
  "body": "سلام",
  "parts": 1,
  "totalPrice": "980",
  "status": "delivered",
  "error": null,
  "sandbox": false,
  "createdAt": "2026-10-07T10:20:00.000Z",
  "sentAt": "2026-10-07T10:20:01.000Z",
  "deliveredAt": "2026-10-07T10:20:03.000Z"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 404 | `` | Mesaj bulunamadı. |

</div>
</details>


<a id="list-lines"></a>
<details>
<summary><code>GET</code> <b>Hatlarım</b> — <code>/sms/lines</code></summary>

<div>

`GET /sms/lines`

Anahtar yetkisi: `sms.read` · Sandbox: Hayır

Gönderim yapabileceğiniz hatlar.

Size özel hatlarınızı ve hesabınıza açık paylaşımlı hatları içerir.

**Her hattın alanları:**
- `id` — hat kimliği (gönderimde `lineId` için).
- `number` — hat numarası.
- `kind` — hat türü: `shared` (paylaşımlı), `dedicated` (size özel), `service` (hizmet), `promo` (tanıtım); `lineId: "sandbox"` test hattı ayrıdır ve bu listede yer almaz.
- `enforceSuffix` / `requiredSuffix` — `enforceSuffix` `true` ise, `requiredSuffix` (örneğin «لغو۱۱») metinde yoksa her mesajın sonuna otomatik eklenir; parça sayısı ve ücret nihai metne göre hesaplanır.

Yalnızca etkin hatlar döndürülür.

**Örnek yanıt**

```json
[
  {
    "id": "1",
    "number": "30001234",
    "kind": "shared",
    "enforceSuffix": false,
    "requiredSuffix": null
  },
  {
    "id": "7",
    "number": "50009876",
    "kind": "dedicated",
    "enforceSuffix": true,
    "requiredSuffix": "لغو۱۱"
  }
]
```

</div>
</details>


<a id="sms-scheduled"></a>
<details>
<summary><code>GET</code> <b>Zamanlanmış ve kademeli gönderimler</b> — <code>/sms/scheduled</code></summary>

<div>

`GET /sms/scheduled`

Anahtar yetkisi: `sms.read` · Sandbox: Hayır

Henüz tamamlanmamış zamanlanmış veya kademeli gönderim grupları.

Her grup için: kimlik, toplam adet, bloke edilen ücret (riyal, dize), durum, gönderim zamanı (`scheduledAt`), kademeli gönderimde ayrıca `chunkSize`, `intervalMinutes` ve sonraki serbest bırakma zamanı (`nextReleaseAt`). `batchId` ile grubu iptal edebilir, duraklatabilir veya devam ettirebilirsiniz.

**Örnek yanıt**

```json
[
  {
    "id": "918",
    "total": 500,
    "totalPrice": "490000",
    "status": "scheduled",
    "scheduledAt": "2026-11-01T08:00:00.000Z",
    "chunkSize": null,
    "intervalMinutes": null,
    "nextReleaseAt": null,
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


<a id="sms-batch-cancel"></a>
<details>
<summary><code>POST</code> <b>Zamanlanmış grubu iptal etme</b> — <code>/sms/batches/{id}/cancel</code></summary>

<div>

`POST /sms/batches/{id}/cancel`

Anahtar yetkisi: `sms.send` · Sandbox: Hayır

Bir grubun gönderilmemiş mesajlarını iptal eder ve ücretlerini iade eder.

Yalnızca henüz gönderim kuyruğuna girmemiş mesajlar iptal edilir (zamanlanmış grup veya kademeli gönderimin kalanı). İade tutarı cüzdana döner.

**Yanıt alanları:** `cancelled` iptal edilen mesaj sayısı, `refunded` riyal cinsinden iade tutarı.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Grup kimliği (gönderim yanıtındaki `batchId`). |

**Yol parametreleri**

```json
{
  "id": "918"
}
```

**Örnek yanıt**

```json
{
  "batchId": "918",
  "cancelled": 500,
  "refunded": "490000"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Grup bulunamadı veya size ait değil. |

</div>
</details>


<a id="sms-batch-pause"></a>
<details>
<summary><code>POST</code> <b>Kademeli gönderimi duraklatma</b> — <code>/sms/batches/{id}/pause</code></summary>

<div>

`POST /sms/batches/{id}/pause`

Anahtar yetkisi: `sms.send` · Sandbox: Hayır

Kademeli bir grubun sonraki dilimlerinin serbest bırakılmasını durdurur.

Başarılı yanıtın gövdesi yoktur (204). Şimdiye kadar kuyruğa girmiş mesajlar gönderilir; kalanlar `resume` edilene kadar bekler ve ücretleri bloke kalır.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Kademeli grubun kimliği. |

**Yol parametreleri**

```json
{
  "id": "918"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Grup bulunamadı veya size ait değil. |
| 409 | `conflict` | Kademeli bir grup değil veya zaten tamamlanmış. |

</div>
</details>


<a id="sms-batch-resume"></a>
<details>
<summary><code>POST</code> <b>Kademeli gönderimi sürdürme</b> — <code>/sms/batches/{id}/resume</code></summary>

<div>

`POST /sms/batches/{id}/resume`

Anahtar yetkisi: `sms.send` · Sandbox: Hayır

Duraklatılmış kademeli gönderimi sürdürür.

Başarılı yanıtın gövdesi yoktur (204). Sonraki dilim, tanımlanan aynı aralıkta serbest bırakılır.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Kademeli grubun kimliği. |

**Yol parametreleri**

```json
{
  "id": "918"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Grup bulunamadı veya size ait değil. |
| 409 | `conflict` | Kademeli bir grup değil veya zaten tamamlanmış. |

</div>
</details>


<a id="sms-check"></a>
<details>
<summary><code>POST</code> <b>Teslim durumunu anında sorgulama</b> — <code>/sms/messages/{id}/check</code></summary>

<div>

`POST /sms/messages/{id}/check`

Anahtar yetkisi: `sms.read` · Sandbox: Hayır

Mesajın nihai durumunu hemen operatörden sorar.

Platform teslim durumunu arka planda otomatik olarak da kontrol eder; bu yol, sonucu hemen istediğiniz durumlar içindir. Sınır: dakikada 30 istek. Yanıt, `GET /sms/messages/{id}` ile aynı yapıdadır.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Mesaj kimliği. |

**Yol parametreleri**

```json
{
  "id": "5521"
}
```

**Örnek yanıt**

```json
{
  "id": "5521",
  "status": "delivered",
  "deliveredAt": "2026-10-30T10:20:03.000Z"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Mesaj bulunamadı veya size ait değil. |
| 429 | `rate_limited` | İstek sayısı izin verilen sınırı aştı; `Retry-After` süresinden sonra tekrar deneyin. |

</div>
</details>
