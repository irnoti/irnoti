# Kurumsal SMS (proje)

[← Tüm kategoriler](README.md) · [فارسی](../fa/project-sms.md) · [English](../en/project-sms.md) · [العربية](../ar/project-sms.md) · **Türkçe** · [Русский](../ru/project-sms.md)

<div>

Açmak için bir öğeye tıklayın.

</div>

<a id="prj-send"></a>
<details>
<summary><code>POST</code> <b>Proje SMS gönderimi</b> — <code>/project-sms/send</code></summary>

<div>

`POST /project-sms/send`

Anahtar yetkisi: `project.sms.send` · Sandbox: Hayır

Projenin SMS paketinden gönderim (kişisel cüzdandan değil).

`/sms` ile aynı gönderim motorudur, ancak ücret ve geçmiş projeye aittir. İstek başına en fazla 1000 alıcı ve 1600 karakter metin. Sınır: dakikada 600 istek. Tam kimlik doğrulaması gerekir.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `projectId` | body | `string` | Hayır | Proje kimliği. Proje anahtarı tek bir projeye bağlıdır ve bu alana ihtiyaç duymaz; kişisel anahtar ve panel tokenı bunu vermelidir. |
| `lineId` | body | `string` | Hayır | Gönderici hat; verilmezse projenin varsayılan hattı. |
| `to` | body | `string[]` | Evet | Alıcı numaraları. |
| `text` | body | `string` | Evet | Mesaj metni. |
| `Idempotency-Key` | header | `string` | Hayır | Benzersiz anahtar (en fazla 100 karakter). Aynı anahtarla yeniden gönderim yinelenen iş oluşturmaz, önceki sonucu döndürür. |

**Başlıklar**

```json
{
  "Idempotency-Key": "prj-1"
}
```

**Örnek istek**

```json
{
  "to": [
    "09121234567"
  ],
  "text": "گزارش روزانه آماده است"
}
```

**Örnek yanıt**

```json
{
  "batchId": "77",
  "count": 1,
  "totalPrice": "980",
  "replayed": false
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 400 | `project_required` | `projectId` olmadan kişisel anahtar. |
| 402 | `insufficient_balance` | Bakiye yetersiz. |

</div>
</details>


<a id="prj-pattern"></a>
<details>
<summary><code>POST</code> <b>Proje kalıp gönderimi</b> — <code>/project-sms/pattern</code></summary>

<div>

`POST /project-sms/pattern`

Anahtar yetkisi: `project.sms.send` · Sandbox: Hayır

Proje paketinden kalıp tabanlı mesaj (OTP gibi) gönderimi.

`POST /sms/pattern` gibidir; `params` şablon değişkenlerinin yerine geçer (her değer en fazla 500 karakter). Sınır: dakikada 1200 istek.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `projectId` | body | `string` | Hayır | Proje kimliği. Proje anahtarı tek bir projeye bağlıdır ve bu alana ihtiyaç duymaz; kişisel anahtar ve panel tokenı bunu vermelidir. |
| `code` | body | `string` | Evet | Kalıp kodu. |
| `to` | body | `string` | Evet | Alıcı numarası. |
| `params` | body | `object` | Hayır | Şablon değişkenlerinin değerleri, örneğin `{ "code": "123456" }`. |
| `Idempotency-Key` | header | `string` | Hayır | Benzersiz anahtar (en fazla 100 karakter). Aynı anahtarla yeniden gönderim yinelenen iş oluşturmaz, önceki sonucu döndürür. |

**Örnek istek**

```json
{
  "code": "login-otp",
  "to": "09121234567",
  "params": {
    "code": "123456"
  }
}
```

**Örnek yanıt**

```json
{
  "batchId": "78",
  "count": 1,
  "totalPrice": "980",
  "replayed": false
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Kalıp bulunamadı veya size ait değil. |

</div>
</details>


<a id="prj-quote"></a>
<details>
<summary><code>POST</code> <b>Proje SMS ücreti tahmini</b> — <code>/project-sms/quote</code></summary>

<div>

`POST /project-sms/quote`

Anahtar yetkisi: `project.sms.read` · Sandbox: Hayır

Ücreti ve parça sayısını gönderim yapmadan hesaplar.

Girdi `POST /project-sms/send` ile aynıdır.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `projectId` | body | `string` | Hayır | Proje kimliği. Proje anahtarı tek bir projeye bağlıdır ve bu alana ihtiyaç duymaz; kişisel anahtar ve panel tokenı bunu vermelidir. |
| `lineId` | body | `string` | Hayır | Gönderici hat. |
| `to` | body | `string[]` | Evet | Numaralar. |
| `text` | body | `string` | Evet | Metin. |

**Örnek istek**

```json
{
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

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |

</div>
</details>


<a id="prj-messages"></a>
<details>
<summary><code>GET</code> <b>Proje mesajları</b> — <code>/project-sms/messages</code></summary>

<div>

`GET /project-sms/messages`

Anahtar yetkisi: `project.sms.read` · Sandbox: Hayır

Projenin gönderilen SMS geçmişi, en yeniler önce.

Her mesajın yapısı `GET /sms/messages` ile aynıdır.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `projectId` | query | `string` | Hayır | Proje kimliği. Proje anahtarı tek bir projeye bağlıdır ve bu alana ihtiyaç duymaz; kişisel anahtar ve panel tokenı bunu vermelidir. |
| `take` | query | `integer` | Hayır | Adet (1 ile 200 arası). |
| `before` | query | `string` | Hayır | Yalnızca daha küçük kimlikli mesajlar. |

**Sorgu parametreleri**

```json
{
  "take": "20"
}
```

**Örnek yanıt**

```json
[
  {
    "id": "9001",
    "to": "09121234567",
    "status": "delivered",
    "totalPrice": "980"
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


<a id="prj-usage"></a>
<details>
<summary><code>GET</code> <b>Proje paketi kullanımı</b> — <code>/project-sms/usage</code></summary>

<div>

`GET /project-sms/usage`

Anahtar yetkisi: `project.sms.read` · Sandbox: Hayır

Paketin kalanı ve proje kullanımı.

Değerler adet/riyal cinsindendir.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `projectId` | query | `string` | Hayır | Proje kimliği. Proje anahtarı tek bir projeye bağlıdır ve bu alana ihtiyaç duymaz; kişisel anahtar ve panel tokenı bunu vermelidir. |

**Örnek yanıt**

```json
{
  "package": 10000,
  "used": 2310,
  "remaining": 7690
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |

</div>
</details>
