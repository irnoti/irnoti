# Site sıralaması (WordPress eklentisi)

[← Tüm kategoriler](README.md) · [پارسی](../fa/rank.md) · [English](../en/rank.md) · [العربية](../ar/rank.md) · **Türkçe** · [Русский](../ru/rank.md)

<div>

Açmak için bir öğeye tıklayın.

</div>

<a id="rank-plugin-overview"></a>
<details>
<summary><code>GET</code> <b>Site puanı ve sırası (eklenti)</b> — <code>/rank/plugin/overview</code></summary>

<div>

`GET /rank/plugin/overview`

Anahtar yetkisi: `rank.claim` · Sandbox: Hayır

Bir alan adı için sahiplik talebi durumunu, puanı, sırayı ve en önemli düzeltmeleri döndürür.

Herkes iki düzeltme görür; o alan adının profesyonel planına sahip olan site sahibi daha uzun bir liste alır. Sandbox anahtarı reddedilir (403). Sınır: dakikada 30 istek.

**Yanıt alanları:** `claimed` site bu hesaba kayıtlı; `claimedByOther` site başka bir hesaba kayıtlı; `measured` site ölçülmüş (`false` ise puan ve sıra yoktur); `score` 100 üzerinden teknik kalite puanı; `axes` her alanın puanı (`label` ve `score`); `rank.position` tüm siteler arasındaki sıra; `overall` genel adil puan; `fixes` en önemli düzeltmeler (`label` başlık, `fix` çözüm yolu); `moreFixes` o alan adının profesyonel planında görünen diğer düzeltmelerin sayısı.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `domain` | query | `string` | Evet | Sitenin alan adı, örneğin `example.com`. |

**Sorgu parametreleri**

```json
{
  "domain": "example.com"
}
```

**Örnek yanıt**

```json
{
  "claimed": true,
  "claimedByOther": false,
  "measured": true,
  "score": 82,
  "axes": [
    {
      "label": "Hız",
      "score": 74
    },
    {
      "label": "SEO",
      "score": 90
    }
  ],
  "rank": {
    "position": 1250
  },
  "overall": 78,
  "fixes": [
    {
      "label": "Meta açıklaması",
      "fix": "Ana sayfa için bir meta açıklaması yazın."
    },
    {
      "label": "Sıkıştırma",
      "fix": "gzip veya brotli sıkıştırmasını açın."
    }
  ],
  "moreFixes": 5
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | Anahtarda `rank.claim` yetkisi yok. |
| 429 | `rate_limited` | Dakikalık istek sınırı aşıldı. |

</div>
</details>


<a id="rank-plugin-claim-start"></a>
<details>
<summary><code>POST</code> <b>Site sahipliği talebini başlat</b> — <code>/rank/plugin/claim/start</code></summary>

<div>

`POST /rank/plugin/claim/start`

Anahtar yetkisi: `rank.claim` · Sandbox: Hayır

Sitenin ana sayfası için `irnoti-site-verification` meta etiketinin belirtecini verir.

Etiketi ana sayfanın `<head>` bölümüne koyun, ardından `POST /rank/plugin/claim/check` çağrısını yapın:

```html
<meta name="irnoti-site-verification" content="TOKEN">
```

Aynı alan adı için yeniden istek aynı belirteci döndürür. Sandbox anahtarı reddedilir (403). Sınır: dakikada 10 istek.

**Yanıt alanları:** `token` meta etiketinin `content` özniteliğine yazılacak değer.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `domain` | body | `string` | Evet | Sitenin alan adı, örneğin `example.com`. |

**Örnek istek**

```json
{
  "domain": "example.com"
}
```

**Örnek yanıt**

```json
{
  "token": "3f9c2a7b8d1e4c5a"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | Anahtarda `rank.claim` yetkisi yok. |
| 429 | `rate_limited` | Dakikalık istek sınırı aşıldı. |

</div>
</details>


<a id="rank-plugin-claim-check"></a>
<details>
<summary><code>POST</code> <b>Etiketi denetle ve sahipliği kaydet</b> — <code>/rank/plugin/claim/check</code></summary>

<div>

`POST /rank/plugin/claim/check`

Anahtar yetkisi: `rank.claim` · Sandbox: Hayır

Sitenin ana sayfası dışarıdan okunur ve etiket görülürse site, anahtar sahibinin hesabına eklenir.

Önce `POST /rank/plugin/claim/start` çağrısını yapıp etiketi ana sayfaya koymalısınız. Sandbox anahtarı reddedilir (403). Sınır: dakikada 6 istek.

**Yanıt alanları:** `claimed` sahipliğin kaydedilip kaydedilmediği; `message` sonucun açıklaması.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `domain` | body | `string` | Evet | Sitenin alan adı, örneğin `example.com`. |

**Örnek istek**

```json
{
  "domain": "example.com"
}
```

**Örnek yanıt**

```json
{
  "claimed": true,
  "message": "Site sahipliği kaydedildi."
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | Anahtarda `rank.claim` yetkisi yok. |
| 409 | `not_started` | Bu alan adı için `claim/start` çağrılmamış. |
| 429 | `rate_limited` | Dakikalık istek sınırı aşıldı. |

</div>
</details>
