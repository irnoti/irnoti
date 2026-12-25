# VoIP: SIP hesapları (softphone)

[← Tüm kategoriler](README.md) · [فارسی](../fa/voip-sip.md) · [English](../en/voip-sip.md) · [العربية](../ar/voip-sip.md) · **Türkçe** · [Русский](../ru/voip-sip.md)

<div>

Açmak için bir öğeye tıklayın.

</div>

<a id="voip-sip-list"></a>
<details>
<summary><code>GET</code> <b>SIP hesapları</b> — <code>/voip/sip-accounts</code></summary>

<div>

`GET /voip/sip-accounts`

Anahtar yetkisi: `sms.read` · Sandbox: Hayır

Softphone'larınız (mobil, masaüstü, WebRTC).

Her hesap bir kullanıcı adı ve (isteğe bağlı) dahili numara taşır. Parola asla döndürülmez.

**Örnek yanıt**

```json
[
  {
    "id": "2",
    "label": "میز فروش",
    "extension": "101",
    "username": "u1234",
    "registered": true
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


<a id="voip-sip-create"></a>
<details>
<summary><code>POST</code> <b>SIP hesabı oluşturma</b> — <code>/voip/sip-accounts</code></summary>

<div>

`POST /voip/sip-accounts`

Anahtar yetkisi: `sms.send` · Sandbox: Hayır

Yeni softphone hesabı ve parolasını (yalnızca bu bir kez) verir.

Parolayı kaydedin; sonradan yalnızca `credentials` veya `rotate` ile yeni parola alınabilir. Sınır: dakikada 10.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `label` | body | `string` | Evet | Etiket (≤80). |
| `extension` | body | `string` | Hayır | Dahili (2 ile 8 hane). |

**Örnek istek**

```json
{
  "label": "میز فروش",
  "extension": "101"
}
```

**Örnek yanıt**

```json
{
  "id": "2",
  "username": "u1234",
  "password": "S3cr3t…",
  "domain": "sip.irnoti.com"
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


<a id="voip-sip-update"></a>
<details>
<summary><code>PATCH</code> <b>Hesabın dahilisini değiştirme</b> — <code>/voip/sip-accounts/{id}</code></summary>

<div>

`PATCH /voip/sip-accounts/{id}`

Anahtar yetkisi: `sms.send` · Sandbox: Hayır

Hesabın dahili numarasını değiştirir veya temizler (`null`).

Sınır: dakikada 30.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Hesap kimliği. |
| `extension` | body | `string` | Evet | Yeni dahili veya `null`. |

**Yol parametreleri**

```json
{
  "id": "4"
}
```

**Örnek istek**

```json
{
  "extension": "102"
}
```

**Örnek yanıt**

```json
{
  "id": "4",
  "extension": "102"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Hesap bulunamadı veya size ait değil. |
| 409 | `conflict` | Dahili numara yineleniyor. |

</div>
</details>


<a id="voip-sip-config"></a>
<details>
<summary><code>GET</code> <b>Softphone bağlantı ayarları</b> — <code>/voip/sip-accounts/{id}/config</code></summary>

<div>

`GET /voip/sip-accounts/{id}/config`

Anahtar yetkisi: `sms.read` · Sandbox: Hayır

Softphone'a girmek için sunucu, port, protokol ve WebRTC adresi.

Parola içermez; parola için `credentials` kullanın.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Hesap kimliği. |

**Yol parametreleri**

```json
{
  "id": "4"
}
```

**Örnek yanıt**

```json
{
  "server": "sip.irnoti.com",
  "port": 5061,
  "transport": "tls",
  "wss": "wss://sip.irnoti.com/ws",
  "username": "u1234"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Hesap bulunamadı veya size ait değil. |

</div>
</details>


<a id="voip-sip-credentials"></a>
<details>
<summary><code>POST</code> <b>Giriş bilgilerini alma</b> — <code>/voip/sip-accounts/{id}/credentials</code></summary>

<div>

`POST /voip/sip-accounts/{id}/credentials`

Anahtar yetkisi: `sms.send` · Sandbox: Hayır

Hesabın giriş kimlik bilgilerini gösterir.

Her çağrı kaydedilir. Sınır: dakikada 30.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Hesap kimliği. |

**Yol parametreleri**

```json
{
  "id": "4"
}
```

**Örnek yanıt**

```json
{
  "username": "u1234",
  "password": "S3cr3t…"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Hesap bulunamadı veya size ait değil. |
| 429 | `rate_limited` | İstek sayısı izin verilen sınırı aştı; `Retry-After` süresinden sonra tekrar deneyin. |

</div>
</details>


<a id="voip-sip-sync"></a>
<details>
<summary><code>POST</code> <b>Santralle eşitleme</b> — <code>/voip/sip-accounts/{id}/sync</code></summary>

<div>

`POST /voip/sip-accounts/{id}/sync`

Anahtar yetkisi: `sms.send` · Sandbox: Hayır

Hesabı telefon sunucusuna yeniden uygular.

Softphone kayıt olamıyorsa değişikliklerden sonra deneyin. Sınır: dakikada 20.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Hesap kimliği. |

**Yol parametreleri**

```json
{
  "id": "4"
}
```

**Örnek yanıt**

```json
{
  "synced": true
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Hesap bulunamadı veya size ait değil. |
| 429 | `rate_limited` | İstek sayısı izin verilen sınırı aştı; `Retry-After` süresinden sonra tekrar deneyin. |

</div>
</details>


<a id="voip-sip-rotate"></a>
<details>
<summary><code>POST</code> <b>Parolayı yenileme</b> — <code>/voip/sip-accounts/{id}/rotate</code></summary>

<div>

`POST /voip/sip-accounts/{id}/rotate`

Anahtar yetkisi: `sms.send` · Sandbox: Hayır

Yeni parola oluşturur; eski parola geçersiz olur.

Bağlı softphone'lar yeniden giriş yapmalıdır.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Hesap kimliği. |

**Yol parametreleri**

```json
{
  "id": "4"
}
```

**Örnek yanıt**

```json
{
  "username": "u1234",
  "password": "N3wS3cr3t…"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Hesap bulunamadı veya size ait değil. |

</div>
</details>


<a id="voip-sip-delete"></a>
<details>
<summary><code>DELETE</code> <b>SIP hesabını silme</b> — <code>/voip/sip-accounts/{id}</code></summary>

<div>

`DELETE /voip/sip-accounts/{id}`

Anahtar yetkisi: `sms.send` · Sandbox: Hayır

Hesabı siler.

Yanıtın gövdesi yoktur (204).

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Hesap kimliği. |

**Yol parametreleri**

```json
{
  "id": "4"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Hesap bulunamadı veya size ait değil. |

</div>
</details>


<a id="voip-sip-settings"></a>
<details>
<summary><code>PUT</code> <b>SIP hesabı ayarları</b> — <code>/voip/sip-accounts/{id}/settings</code></summary>

<div>

`PUT /voip/sip-accounts/{id}/settings`

Anahtar yetkisi: `sms.send` · Sandbox: Hayır

IP telefon kayıt ayarını, çağrı yönetimini (rahatsız etmeyin, yönlendirme) ve hesabın etkin olup olmadığını değiştirir.

VoIP projesinin dört modu vardır (`hosted`, `own_pbx_number`, `managed_pbx`, `shared`); mod, numaranın bizden satın alınıp alınmadığını ve sunucunun bize mi yoksa kendi santralinize mi ait olduğunu belirler. Proje her zaman kişiseldir; proje anahtarı (project key) bu yollara erişemez ve kullanıcı grubunda VoIP yetkisi gerekir. Okuma için `sms.read`, değiştirme için `sms.send` kapsamı gerekir. Yalnızca gönderilen alanlar değişir. Sınır: dakikada 30 istek.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | SIP hesabı kimliği. |
| `ipPhone` | body | `object` | Hayır | `transport`, `allowedIps`, `codecs`, `maxContacts`, `registerExpiry`, `qualifySec`. |
| `handling` | body | `object` | Hayır | Çağrı yönetimi: rahatsız etmeyin ve meşgul/yanıtsız/ulaşılamıyor durumlarında yönlendirme. |
| `active` | body | `boolean` | Hayır | Etkin/devre dışı. |

**Yol parametreleri**

```json
{
  "id": "5"
}
```

**Örnek istek**

```json
{
  "ipPhone": {
    "maxContacts": 2
  },
  "active": true
}
```

**Örnek yanıt**

```json
{
  "id": "5",
  "active": true
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 400 | `validation_error` | Girdi geçersiz (ayrıntılar yanıtta). |
| 404 | `not_found` | Proje veya öğe bulunamadı ya da size ait değil. |
| 429 | `rate_limited` | İstek sayısı izin verilen sınırı aştı; `Retry-After` süresinden sonra tekrar deneyin. |

</div>
</details>
