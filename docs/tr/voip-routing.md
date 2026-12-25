# VoIP: gelen arama rotası, zil grubu, IVR, zaman koşulu ve dahili

[← Tüm kategoriler](README.md) · [فارسی](../fa/voip-routing.md) · [English](../en/voip-routing.md) · [العربية](../ar/voip-routing.md) · **Türkçe** · [Русский](../ru/voip-routing.md)

<div>

Açmak için bir öğeye tıklayın.

</div>

<a id="voip-routing-guide"></a>
<details>
<summary>📘 <b>Gelen arama yönlendirmesi ve telefon santrali kılavuzu</b></summary>

<div>

Her numaranızın gelen arama akışı aşağıdaki bileşenlerden oluşur:

1. **Numara yönlendirmesi** (`/voip/routes`): aramanın son hedefi.
2. **Çaldırma grubu** (`/voip/groups`): birkaç kişi veya softphone arasında dağıtım.
3. **IVR** (`/voip/ivrs`): “satış için biri tuşlayın” menüsü.
4. **Zaman koşulu** (`/voip/time-conditions`): mesai saatleri ve tatiller.
5. Çalışanların softphone'ları için **dahili** (`/voip/extensions`) ve **SIP hesabı** (`/voip/sip-accounts`).

Görsel tasarım ve gerçek arama yapmadan test için tuvali (`/voip/flows`) kullanın: taslağı kaydetme, `check`, `simulate`, ardından `publish`. Kayıt içeren her yönlendirme `recordConsent: true` almalıdır.

**Önerilen sıra:** SIP hesabı ← dahili ← çaldırma grubu ← IVR ← zaman koşulu ← numara yönlendirmesi (ya da hepsini tuvalde oluşturup yayımlayın).

</div>
</details>


<a id="voip-routes"></a>
<details>
<summary><code>GET</code> <b>Numaraların arama rotası</b> — <code>/voip/routes</code></summary>

<div>

`GET /voip/routes`

Anahtar yetkisi: `sms.read` · Sandbox: Hayır

Numaralarınızın gelen arama rotası.

Satın alınan her numara için rota yapılandırması (telefonu çaldırma, IVR, zaman koşulu vb.) ve etkin olup olmadığı. Tüm VoIP yolları `sms.read` (okuma) ve `sms.send` (değiştirme) kapsamlarıyla çalışır ve kullanıcı grubunda VoIP özelliği gerektirir. Proje anahtarı bu yollara erişemez.

**Örnek yanıt**

```json
[
  {
    "numberId": "9",
    "number": "02112345678",
    "enabled": true,
    "config": {
      "type": "forward",
      "to": [
        "09121234567"
      ]
    }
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


<a id="voip-route-put"></a>
<details>
<summary><code>PUT</code> <b>Bir numaranın rotasını ayarlama</b> — <code>/voip/routes/{numberId}</code></summary>

<div>

`PUT /voip/routes/{numberId}`

Anahtar yetkisi: `sms.send` · Sandbox: Hayır

Bir numaranın gelen arama rotasını kaydeder.

`config` rota tanımıdır (doğrudan hedef, zil grubu, IVR veya zaman koşulu). Rotada arama kaydı varsa `recordConsent: true` vermelisiniz; yani her iki taraf da kayıttan haberdar edilir.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `numberId` | path | `string` | Evet | Satın alınan numaranın kimliği. |
| `config` | body | `object` | Evet | Rota yapılandırması. |
| `recordConsent` | body | `boolean` | Hayır | Kaydın taraflara bildirileceğinin onayı. |
| `enabled` | body | `boolean` | Hayır | Etkin/devre dışı. |

**Yol parametreleri**

```json
{
  "numberId": "9"
}
```

**Örnek istek**

```json
{
  "config": {
    "type": "forward",
    "to": [
      "09121234567"
    ]
  },
  "enabled": true
}
```

**Örnek yanıt**

```json
{
  "numberId": "9",
  "enabled": true
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 400 | `validation_error` | Girdi geçersiz (ayrıntılar yanıtta). |
| 404 | `not_found` | Numara bulunamadı veya size ait değil. |

</div>
</details>


<a id="voip-route-delete"></a>
<details>
<summary><code>DELETE</code> <b>Numara rotasını silme</b> — <code>/voip/routes/{numberId}</code></summary>

<div>

`DELETE /voip/routes/{numberId}`

Anahtar yetkisi: `sms.send` · Sandbox: Hayır

Numaranın rotasını kaldırır.

Yanıtın gövdesi yoktur (204). Numara hâlâ sizindir, ancak gelen aramalar yanıtlanmaz.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `numberId` | path | `string` | Evet | Numara kimliği. |

**Yol parametreleri**

```json
{
  "numberId": "9"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Numara bulunamadı veya size ait değil. |

</div>
</details>


<a id="voip-route-preview"></a>
<details>
<summary><code>GET</code> <b>Belirli bir zamanda rota önizlemesi</b> — <code>/voip/routes/{numberId}/preview</code></summary>

<div>

`GET /voip/routes/{numberId}/preview`

Anahtar yetkisi: `sms.read` · Sandbox: Hayır

Verilen zamanda aramanın nereye gideceğini gösterir.

Zaman koşullarını ve tatilleri kontrol etmek içindir. `at` değerini ISO 8601 biçiminde verin; varsayılan şu an.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `numberId` | path | `string` | Evet | Numara kimliği. |
| `at` | query | `string (ISO 8601)` | Hayır | Varsayılan zaman. |

**Yol parametreleri**

```json
{
  "numberId": "9"
}
```

**Sorgu parametreleri**

```json
{
  "at": "2026-11-01T20:00:00Z"
}
```

**Örnek yanıt**

```json
{
  "destination": {
    "type": "voicemail"
  },
  "reason": "خارج از ساعت کاری"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Numara bulunamadı veya size ait değil. |

</div>
</details>


<a id="voip-groups"></a>
<details>
<summary><code>GET</code> <b>Zil grupları</b> — <code>/voip/groups</code></summary>

<div>

`GET /voip/groups`

Anahtar yetkisi: `sms.read` · Sandbox: Hayır

Aramayı birkaç kişiye dağıtan gruplar.

Üyeler telefon numaraları veya kendi softphone'larınızdan biridir.

**Örnek yanıt**

```json
[
  {
    "id": "4",
    "name": "پشتیبانی",
    "strategy": "ring_all",
    "members": [
      "09121234567",
      "sip:2"
    ],
    "ringTimeoutSec": 25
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


<a id="voip-group-create"></a>
<details>
<summary><code>POST</code> <b>Zil grubu oluşturma</b> — <code>/voip/groups</code></summary>

<div>

`POST /voip/groups`

Anahtar yetkisi: `sms.send` · Sandbox: Hayır

Yeni zil grubu.

Ardından numara rotasında veya IVR'da ona başvurun.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `name` | body | `string` | Evet | Grup adı (≤80). |
| `strategy` | body | `string` | Hayır | Çaldırma yöntemi; varsayılan `ring_all` (hepsi aynı anda). |
| `members` | body | `string[]` | Evet | Numaralar veya `sip:<hesap kimliği>` (1 ile 20 üye). |
| `ringTimeoutSec` | body | `integer` | Hayır | Çaldırma süresi (5 ile 120 saniye, varsayılan 25). |

**Örnek istek**

```json
{
  "name": "پشتیبانی",
  "members": [
    "09121234567",
    "sip:2"
  ],
  "ringTimeoutSec": 25
}
```

**Örnek yanıt**

```json
{
  "id": "4",
  "name": "پشتیبانی"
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


<a id="voip-group-update"></a>
<details>
<summary><code>PUT</code> <b>Zil grubunu düzenleme</b> — <code>/voip/groups/{id}</code></summary>

<div>

`PUT /voip/groups/{id}`

Anahtar yetkisi: `sms.send` · Sandbox: Hayır

Grubu tamamen yeniden yazar.

Yanıtın gövdesi yoktur (204).

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Grup kimliği. |
| `name` | body | `string` | Evet | Grup adı (≤80). |
| `strategy` | body | `string` | Hayır | Çaldırma yöntemi; varsayılan `ring_all` (hepsi aynı anda). |
| `members` | body | `string[]` | Evet | Numaralar veya `sip:<hesap kimliği>` (1 ile 20 üye). |
| `ringTimeoutSec` | body | `integer` | Hayır | Çaldırma süresi (5 ile 120 saniye, varsayılan 25). |

**Yol parametreleri**

```json
{
  "id": "4"
}
```

**Örnek istek**

```json
{
  "name": "پشتیبانی",
  "members": [
    "09121234567"
  ],
  "ringTimeoutSec": 30
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 400 | `validation_error` | Girdi geçersiz (ayrıntılar yanıtta). |
| 404 | `not_found` | Grup bulunamadı veya size ait değil. |

</div>
</details>


<a id="voip-group-delete"></a>
<details>
<summary><code>DELETE</code> <b>Zil grubunu silme</b> — <code>/voip/groups/{id}</code></summary>

<div>

`DELETE /voip/groups/{id}`

Anahtar yetkisi: `sms.send` · Sandbox: Hayır

Grubu siler.

Yanıtın gövdesi yoktur (204). Bir rota ona başvuruyorsa önce o rota düzeltilmelidir.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Grup kimliği. |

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
| 404 | `not_found` | Grup bulunamadı veya size ait değil. |
| 409 | `conflict` | Grup bir rotada veya IVR'da kullanılıyor. |

</div>
</details>


<a id="voip-ivrs"></a>
<details>
<summary><code>GET</code> <b>Sesli menüler (IVR)</b> — <code>/voip/ivrs</code></summary>

<div>

`GET /voip/ivrs`

Anahtar yetkisi: `sms.read` · Sandbox: Hayır

Oluşturulmuş etkileşimli menüler.

Her IVR, mesaj ve seçeneklerden oluşan bir ağaçtır.

**Örnek yanıt**

```json
[
  {
    "id": "6",
    "name": "منوی اصلی"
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


<a id="voip-ivr-create"></a>
<details>
<summary><code>POST</code> <b>IVR oluşturma</b> — <code>/voip/ivrs</code></summary>

<div>

`POST /voip/ivrs`

Anahtar yetkisi: `sms.send` · Sandbox: Hayır

Yeni sesli menü.

Görsel tasarım için tuvali (`/voip/flows`) de kullanabilirsiniz.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `name` | body | `string` | Evet | Ad (≤80). |
| `tree` | body | `object` | Evet | Menü ağacı: karşılama mesajı, seçenekler (0 ile 9 tuşları) ve her birinin hedefi. |

**Örnek istek**

```json
{
  "name": "منوی اصلی",
  "tree": {
    "prompt": {
      "type": "tts",
      "text": "برای فروش یک و برای پشتیبانی دو را بزنید"
    },
    "options": {
      "1": {
        "type": "forward",
        "to": [
          "09121234567"
        ]
      },
      "2": {
        "type": "group",
        "id": "4"
      }
    }
  }
}
```

**Örnek yanıt**

```json
{
  "id": "6",
  "name": "منوی اصلی"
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


<a id="voip-ivr-update"></a>
<details>
<summary><code>PUT</code> <b>IVR'ı düzenleme</b> — <code>/voip/ivrs/{id}</code></summary>

<div>

`PUT /voip/ivrs/{id}`

Anahtar yetkisi: `sms.send` · Sandbox: Hayır

IVR'ı yeniden yazar.

Yanıtın gövdesi yoktur (204).

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | IVR kimliği. |
| `name` | body | `string` | Evet | Ad (≤80). |
| `tree` | body | `object` | Evet | Menü ağacı: karşılama mesajı, seçenekler (0 ile 9 tuşları) ve her birinin hedefi. |

**Yol parametreleri**

```json
{
  "id": "6"
}
```

**Örnek istek**

```json
{
  "name": "منوی اصلی",
  "tree": {
    "prompt": {
      "type": "tts",
      "text": "برای فروش یک و برای پشتیبانی دو را بزنید"
    },
    "options": {
      "1": {
        "type": "forward",
        "to": [
          "09121234567"
        ]
      },
      "2": {
        "type": "group",
        "id": "4"
      }
    }
  }
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 400 | `validation_error` | Girdi geçersiz (ayrıntılar yanıtta). |
| 404 | `not_found` | IVR bulunamadı veya size ait değil. |

</div>
</details>


<a id="voip-ivr-delete"></a>
<details>
<summary><code>DELETE</code> <b>IVR'ı silme</b> — <code>/voip/ivrs/{id}</code></summary>

<div>

`DELETE /voip/ivrs/{id}`

Anahtar yetkisi: `sms.send` · Sandbox: Hayır

IVR'ı siler.

Yanıtın gövdesi yoktur (204).

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | IVR kimliği. |

**Yol parametreleri**

```json
{
  "id": "6"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | IVR bulunamadı veya size ait değil. |
| 409 | `conflict` | IVR bir rotada kullanılıyor. |

</div>
</details>


<a id="voip-tc-list"></a>
<details>
<summary><code>GET</code> <b>Zaman koşulları</b> — <code>/voip/time-conditions</code></summary>

<div>

`GET /voip/time-conditions`

Anahtar yetkisi: `sms.read` · Sandbox: Hayır

Arama hedefini saate ve tatillere göre değiştiren kurallar.

En fazla 50 koşul.

**Örnek yanıt**

```json
[
  {
    "id": "2",
    "name": "ساعت اداری"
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


<a id="voip-tc-create"></a>
<details>
<summary><code>POST</code> <b>Zaman koşulu oluşturma</b> — <code>/voip/time-conditions</code></summary>

<div>

`POST /voip/time-conditions`

Anahtar yetkisi: `sms.send` · Sandbox: Hayır

Yeni zaman koşulu.

Saat aralığı içinde `matchDest`, dışında (veya tatillerde) `elseDest` çalışır.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `name` | body | `string` | Evet | Ad (≤80). |
| `hours` | body | `object` | Evet | Her gün için haftalık çalışma saatleri. |
| `holidays` | body | `object[]` | Hayır | Tatiller (tarih). |
| `matchDest` | body | `object` | Evet | Çalışma saatlerindeki hedef. |
| `elseDest` | body | `object` | Evet | Mesai dışındaki veya tatillerdeki hedef. |

**Örnek istek**

```json
{
  "name": "ساعت اداری",
  "hours": {
    "sat": [
      [
        "08:00",
        "17:00"
      ]
    ]
  },
  "holidays": [],
  "matchDest": {
    "type": "group",
    "id": "4"
  },
  "elseDest": {
    "type": "voicemail"
  }
}
```

**Örnek yanıt**

```json
{
  "id": "2",
  "name": "ساعت اداری"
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


<a id="voip-tc-update"></a>
<details>
<summary><code>PUT</code> <b>Zaman koşulunu düzenleme</b> — <code>/voip/time-conditions/{id}</code></summary>

<div>

`PUT /voip/time-conditions/{id}`

Anahtar yetkisi: `sms.send` · Sandbox: Hayır

Koşulu yeniden yazar.

Yanıtın gövdesi yoktur (204).

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Koşul kimliği. |
| `name` | body | `string` | Evet | Ad (≤80). |
| `hours` | body | `object` | Evet | Her gün için haftalık çalışma saatleri. |
| `holidays` | body | `object[]` | Hayır | Tatiller (tarih). |
| `matchDest` | body | `object` | Evet | Çalışma saatlerindeki hedef. |
| `elseDest` | body | `object` | Evet | Mesai dışındaki veya tatillerdeki hedef. |

**Yol parametreleri**

```json
{
  "id": "2"
}
```

**Örnek istek**

```json
{
  "name": "ساعت اداری",
  "hours": {
    "sat": [
      [
        "08:00",
        "17:00"
      ]
    ]
  },
  "holidays": [],
  "matchDest": {
    "type": "group",
    "id": "4"
  },
  "elseDest": {
    "type": "voicemail"
  }
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 400 | `validation_error` | Girdi geçersiz (ayrıntılar yanıtta). |
| 404 | `not_found` | Koşul bulunamadı veya size ait değil. |

</div>
</details>


<a id="voip-tc-delete"></a>
<details>
<summary><code>DELETE</code> <b>Zaman koşulunu silme</b> — <code>/voip/time-conditions/{id}</code></summary>

<div>

`DELETE /voip/time-conditions/{id}`

Anahtar yetkisi: `sms.send` · Sandbox: Hayır

Koşulu siler.

Yanıtın gövdesi yoktur (204).

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Koşul kimliği. |

**Yol parametreleri**

```json
{
  "id": "2"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Koşul bulunamadı veya size ait değil. |

</div>
</details>


<a id="voip-ext-list"></a>
<details>
<summary><code>GET</code> <b>Dahili numaralar</b> — <code>/voip/extensions</code></summary>

<div>

`GET /voip/extensions`

Anahtar yetkisi: `sms.read` · Sandbox: Hayır

Telefon santralinin dahilileri (en fazla 100).

Arayan, IVR'da veya sesli doğrulamada dahiliyi seçebilir.

**Örnek yanıt**

```json
[
  {
    "id": "4",
    "number": "101",
    "name": "فروش"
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


<a id="voip-ext-create"></a>
<details>
<summary><code>POST</code> <b>Dahili oluşturma</b> — <code>/voip/extensions</code></summary>

<div>

`POST /voip/extensions`

Anahtar yetkisi: `sms.send` · Sandbox: Hayır

Yeni dahili.

Dahili numara hesabınızda benzersizdir.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `number` | body | `string` | Evet | Dahili numara (2 ile 8 hane). |
| `name` | body | `string` | Evet | Ad (≤80). |
| `sipAccountId` | body | `string` | Hayır | Çalacak softphone. |
| `forwardTo` | body | `string[]` | Hayır | Aynı anda çalacak numaralar (en fazla 5). |
| `ringTimeoutSec` | body | `integer` | Hayır | Çaldırma süresi (5 ile 120). |

**Örnek istek**

```json
{
  "number": "101",
  "name": "فروش",
  "sipAccountId": "2",
  "forwardTo": [
    "09121234567"
  ],
  "ringTimeoutSec": 25
}
```

**Örnek yanıt**

```json
{
  "id": "4",
  "number": "101"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 400 | `validation_error` | Girdi geçersiz (ayrıntılar yanıtta). |
| 409 | `conflict` | Bu dahili numara zaten mevcut. |

</div>
</details>


<a id="voip-ext-update"></a>
<details>
<summary><code>PUT</code> <b>Dahiliyi düzenleme</b> — <code>/voip/extensions/{id}</code></summary>

<div>

`PUT /voip/extensions/{id}`

Anahtar yetkisi: `sms.send` · Sandbox: Hayır

Dahiliyi yeniden yazar.

Yanıtın gövdesi yoktur (204).

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Dahili kimliği. |
| `number` | body | `string` | Evet | Dahili numara (2 ile 8 hane). |
| `name` | body | `string` | Evet | Ad (≤80). |
| `sipAccountId` | body | `string` | Hayır | Çalacak softphone. |
| `forwardTo` | body | `string[]` | Hayır | Aynı anda çalacak numaralar (en fazla 5). |
| `ringTimeoutSec` | body | `integer` | Hayır | Çaldırma süresi (5 ile 120). |

**Yol parametreleri**

```json
{
  "id": "4"
}
```

**Örnek istek**

```json
{
  "number": "101",
  "name": "فروش",
  "sipAccountId": "2",
  "forwardTo": [
    "09121234567"
  ],
  "ringTimeoutSec": 25
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 400 | `validation_error` | Girdi geçersiz (ayrıntılar yanıtta). |
| 404 | `not_found` | Dahili bulunamadı veya size ait değil. |

</div>
</details>


<a id="voip-ext-delete"></a>
<details>
<summary><code>DELETE</code> <b>Dahiliyi silme</b> — <code>/voip/extensions/{id}</code></summary>

<div>

`DELETE /voip/extensions/{id}`

Anahtar yetkisi: `sms.send` · Sandbox: Hayır

Dahiliyi siler.

Yanıtın gövdesi yoktur (204).

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Dahili kimliği. |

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
| 404 | `not_found` | Dahili bulunamadı veya size ait değil. |

</div>
</details>
