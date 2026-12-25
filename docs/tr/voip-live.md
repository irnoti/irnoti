# VoIP: canlı arama ve konferans

[← Tüm kategoriler](README.md) · [فارسی](../fa/voip-live.md) · [English](../en/voip-live.md) · [العربية](../ar/voip-live.md) · **Türkçe** · [Русский](../ru/voip-live.md)

<div>

Açmak için bir öğeye tıklayın.

</div>

<a id="voip-hangup"></a>
<details>
<summary><code>POST</code> <b>Aramayı sonlandırma</b> — <code>/voip/calls/{id}/hangup</code></summary>

<div>

`POST /voip/calls/{id}/hangup`

Anahtar yetkisi: `sms.send` · Sandbox: Hayır

Devam eden aramayı sonlandırır.

Yanıtın gövdesi yoktur (204). Kimliği `GET /voip/live` yanıtından alın.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Arama kimliği. |

**Yol parametreleri**

```json
{
  "id": "120"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Arama bulunamadı veya size ait değil. |

</div>
</details>


<a id="voip-hold"></a>
<details>
<summary><code>POST</code> <b>Aramayı bekletme</b> — <code>/voip/calls/{id}/hold</code></summary>

<div>

`POST /voip/calls/{id}/hold`

Anahtar yetkisi: `sms.send` · Sandbox: Hayır

Aramayı beklemeye alır veya beklemeden çıkarır.

Yanıtın gövdesi yoktur (204).

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Arama kimliği. |
| `on` | body | `boolean` | Hayır | `true` (varsayılan) beklet, `false` devam et. |

**Yol parametreleri**

```json
{
  "id": "120"
}
```

**Örnek istek**

```json
{
  "on": true
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Arama bulunamadı veya size ait değil. |

</div>
</details>


<a id="voip-transfer"></a>
<details>
<summary><code>POST</code> <b>Arama aktarma</b> — <code>/voip/calls/{id}/transfer</code></summary>

<div>

`POST /voip/calls/{id}/transfer`

Anahtar yetkisi: `sms.send` · Sandbox: Hayır

Aramayı başka bir numaraya veya dahiliye aktarır.

Yanıtın gövdesi yoktur (204).

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Arama kimliği. |
| `to` | body | `string` | Evet | Hedef (numara veya dahili). |

**Yol parametreleri**

```json
{
  "id": "120"
}
```

**Örnek istek**

```json
{
  "to": "102"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Arama bulunamadı veya size ait değil. |

</div>
</details>


<a id="voip-spy"></a>
<details>
<summary><code>POST</code> <b>Süpervizör dinlemesi</b> — <code>/voip/calls/{id}/spy</code></summary>

<div>

`POST /voip/calls/{id}/spy`

Anahtar yetkisi: `sms.send` · Sandbox: Hayır

Bir süpervizörü aramaya bağlar.

`mode`: `listen` yalnızca dinleme, `whisper` yalnızca çalışanla konuşma, `barge` görüşmeye katılma. Kayda geçer. Sınır: dakikada 10.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Arama kimliği. |
| `supervisor` | body | `string` | Evet | Süpervizörün numarası. |
| `mode` | body | `string` | Hayır | `listen` (varsayılan), `whisper` veya `barge`. |

**Yol parametreleri**

```json
{
  "id": "120"
}
```

**Örnek istek**

```json
{
  "supervisor": "09121234567",
  "mode": "listen"
}
```

**Örnek yanıt**

```json
{
  "ok": true
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Arama bulunamadı veya size ait değil. |
| 429 | `rate_limited` | İstek sayısı izin verilen sınırı aştı; `Retry-After` süresinden sonra tekrar deneyin. |

</div>
</details>


<a id="voip-conf-list"></a>
<details>
<summary><code>GET</code> <b>Konferanslar</b> — <code>/voip/conferences</code></summary>

<div>

`GET /voip/conferences`

Anahtar yetkisi: `sms.read` · Sandbox: Hayır

Etkin ve son konferanslar.

Her biri için mevcut katılımcılar döner.

**Örnek yanıt**

```json
[
  {
    "id": "3",
    "name": "جلسه هفتگی",
    "status": "active",
    "participants": 3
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


<a id="voip-conf-create"></a>
<details>
<summary><code>POST</code> <b>Konferans oluşturma</b> — <code>/voip/conferences</code></summary>

<div>

`POST /voip/conferences`

Anahtar yetkisi: `sms.send` · Sandbox: Hayır

Konferans odası oluşturur ve katılımcıları arar.

En fazla 20 katılımcı. Ücret her katılımcının arama tarifesine göredir. Sınır: dakikada 10.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `name` | body | `string` | Evet | Ad. |
| `participants` | body | `string[]` | Hayır | Numaralar (en fazla 20). |
| `callerId` | body | `string` | Hayır | Gösterilecek numara. |

**Örnek istek**

```json
{
  "name": "جلسه هفتگی",
  "participants": [
    "09121234567",
    "09351234567"
  ]
}
```

**Örnek yanıt**

```json
{
  "id": "3",
  "name": "جلسه هفتگی",
  "status": "active"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 400 | `validation_error` | Girdi geçersiz (ayrıntılar yanıtta). |
| 402 | `insufficient_balance` | Bakiye yetersiz. |
| 429 | `rate_limited` | İstek sayısı izin verilen sınırı aştı; `Retry-After` süresinden sonra tekrar deneyin. |

</div>
</details>


<a id="voip-conf-add"></a>
<details>
<summary><code>POST</code> <b>Katılımcı ekleme</b> — <code>/voip/conferences/{id}/participants</code></summary>

<div>

`POST /voip/conferences/{id}/participants`

Anahtar yetkisi: `sms.send` · Sandbox: Hayır

Konferansa başka birini davet eder.

Sınır: dakikada 30.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Konferans kimliği. |
| `number` | body | `string` | Evet | Numara. |
| `callerId` | body | `string` | Hayır | Gösterilecek numara. |

**Yol parametreleri**

```json
{
  "id": "3"
}
```

**Örnek istek**

```json
{
  "number": "09351234567"
}
```

**Örnek yanıt**

```json
{
  "ok": true
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Konferans bulunamadı veya size ait değil. |
| 402 | `insufficient_balance` | Bakiye yetersiz. |
| 429 | `rate_limited` | İstek sayısı izin verilen sınırı aştı; `Retry-After` süresinden sonra tekrar deneyin. |

</div>
</details>


<a id="voip-conf-end"></a>
<details>
<summary><code>POST</code> <b>Konferansı bitirme</b> — <code>/voip/conferences/{id}/end</code></summary>

<div>

`POST /voip/conferences/{id}/end`

Anahtar yetkisi: `sms.send` · Sandbox: Hayır

Konferansı kapatır ve herkesin bağlantısını keser.

Yanıt süre özetini içerir.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Konferans kimliği. |

**Yol parametreleri**

```json
{
  "id": "3"
}
```

**Örnek yanıt**

```json
{
  "id": "3",
  "status": "ended"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Konferans bulunamadı veya size ait değil. |

</div>
</details>
