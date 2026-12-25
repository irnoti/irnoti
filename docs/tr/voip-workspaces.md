# VoIP: projeler (dört mod), trunk ve sunucu

[← Tüm kategoriler](README.md) · [فارسی](../fa/voip-workspaces.md) · [English](../en/voip-workspaces.md) · [العربية](../ar/voip-workspaces.md) · **Türkçe** · [Русский](../ru/voip-workspaces.md)

<div>

Açmak için bir öğeye tıklayın.

</div>

<a id="voip-ws-list"></a>
<details>
<summary><code>GET</code> <b>VoIP projeleri listesi</b> — <code>/voip/workspaces</code></summary>

<div>

`GET /voip/workspaces`

Anahtar yetkisi: `sms.read` · Sandbox: Hayır

VoIP projeleriniz.

VoIP projesinin dört modu vardır (`hosted`, `own_pbx_number`, `managed_pbx`, `shared`); mod, numaranın bizden satın alınıp alınmadığını ve sunucunun bize mi yoksa kendi santralinize mi ait olduğunu belirler. Proje her zaman kişiseldir; proje anahtarı (project key) bu yollara erişemez ve kullanıcı grubunda VoIP yetkisi gerekir. Okuma için `sms.read`, değiştirme için `sms.send` kapsamı gerekir.

**Örnek yanıt**

```json
[
  {
    "id": "3",
    "name": "دفتر مرکزی",
    "mode": "hosted"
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


<a id="voip-ws-create"></a>
<details>
<summary><code>POST</code> <b>VoIP projesi oluşturma</b> — <code>/voip/workspaces</code></summary>

<div>

`POST /voip/workspaces`

Anahtar yetkisi: `sms.send` · Sandbox: Hayır

Dört moddan biriyle yeni bir proje oluşturur.

VoIP projesinin dört modu vardır (`hosted`, `own_pbx_number`, `managed_pbx`, `shared`); mod, numaranın bizden satın alınıp alınmadığını ve sunucunun bize mi yoksa kendi santralinize mi ait olduğunu belirler. Proje her zaman kişiseldir; proje anahtarı (project key) bu yollara erişemez ve kullanıcı grubunda VoIP yetkisi gerekir. Okuma için `sms.read`, değiştirme için `sms.send` kapsamı gerekir. Sınır: dakikada 10 istek.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `name` | body | `string` | Evet | Proje adı (en fazla 80 karakter). |
| `mode` | body | `string` | Evet | `hosted`, `own_pbx_number`, `managed_pbx`, `shared` değerlerinden biri. |

**Örnek istek**

```json
{
  "name": "دفتر مرکزی",
  "mode": "hosted"
}
```

**Örnek yanıt**

```json
{
  "id": "3",
  "name": "دفتر مرکزی",
  "mode": "hosted"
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


<a id="voip-ws-get"></a>
<details>
<summary><code>GET</code> <b>VoIP projesi ayrıntıları</b> — <code>/voip/workspaces/{id}</code></summary>

<div>

`GET /voip/workspaces/{id}`

Anahtar yetkisi: `sms.read` · Sandbox: Hayır

Projenin numaraları, trunk'ları, sunucusu ve hazırlık durumu.

VoIP projesinin dört modu vardır (`hosted`, `own_pbx_number`, `managed_pbx`, `shared`); mod, numaranın bizden satın alınıp alınmadığını ve sunucunun bize mi yoksa kendi santralinize mi ait olduğunu belirler. Proje her zaman kişiseldir; proje anahtarı (project key) bu yollara erişemez ve kullanıcı grubunda VoIP yetkisi gerekir. Okuma için `sms.read`, değiştirme için `sms.send` kapsamı gerekir.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | VoIP projesi kimliği. |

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
  "name": "دفتر مرکزی",
  "mode": "hosted",
  "numbers": [],
  "trunks": []
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Proje veya öğe bulunamadı ya da size ait değil. |

</div>
</details>


<a id="voip-ws-rename"></a>
<details>
<summary><code>PATCH</code> <b>VoIP projesini yeniden adlandırma</b> — <code>/voip/workspaces/{id}</code></summary>

<div>

`PATCH /voip/workspaces/{id}`

Anahtar yetkisi: `sms.send` · Sandbox: Hayır

Proje adını değiştirir.

VoIP projesinin dört modu vardır (`hosted`, `own_pbx_number`, `managed_pbx`, `shared`); mod, numaranın bizden satın alınıp alınmadığını ve sunucunun bize mi yoksa kendi santralinize mi ait olduğunu belirler. Proje her zaman kişiseldir; proje anahtarı (project key) bu yollara erişemez ve kullanıcı grubunda VoIP yetkisi gerekir. Okuma için `sms.read`, değiştirme için `sms.send` kapsamı gerekir.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | VoIP projesi kimliği. |
| `name` | body | `string` | Evet | Yeni ad (en fazla 80 karakter). |

**Yol parametreleri**

```json
{
  "id": "3"
}
```

**Örnek istek**

```json
{
  "name": "شعبه شرق"
}
```

**Örnek yanıt**

```json
{
  "id": "3",
  "name": "شعبه شرق"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 400 | `validation_error` | Girdi geçersiz (ayrıntılar yanıtta). |
| 404 | `not_found` | Proje veya öğe bulunamadı ya da size ait değil. |

</div>
</details>


<a id="voip-ws-delete"></a>
<details>
<summary><code>DELETE</code> <b>VoIP projesini silme</b> — <code>/voip/workspaces/{id}</code></summary>

<div>

`DELETE /voip/workspaces/{id}`

Anahtar yetkisi: `sms.send` · Sandbox: Hayır

Projeyi siler (204 yanıtı, gövdesiz).

VoIP projesinin dört modu vardır (`hosted`, `own_pbx_number`, `managed_pbx`, `shared`); mod, numaranın bizden satın alınıp alınmadığını ve sunucunun bize mi yoksa kendi santralinize mi ait olduğunu belirler. Proje her zaman kişiseldir; proje anahtarı (project key) bu yollara erişemez ve kullanıcı grubunda VoIP yetkisi gerekir. Okuma için `sms.read`, değiştirme için `sms.send` kapsamı gerekir.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | VoIP projesi kimliği. |

**Yol parametreleri**

```json
{
  "id": "3"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Proje veya öğe bulunamadı ya da size ait değil. |

</div>
</details>


<a id="voip-ws-agent-rotate"></a>
<details>
<summary><code>POST</code> <b>Santral ajanı token'ını yenileme</b> — <code>/voip/workspaces/{id}/agent/rotate</code></summary>

<div>

`POST /voip/workspaces/{id}/agent/rotate`

Anahtar yetkisi: `sms.send` · Sandbox: Hayır

Kendi santralinize kurulu ajanın (Agent) token'ını değiştirir.

VoIP projesinin dört modu vardır (`hosted`, `own_pbx_number`, `managed_pbx`, `shared`); mod, numaranın bizden satın alınıp alınmadığını ve sunucunun bize mi yoksa kendi santralinize mi ait olduğunu belirler. Proje her zaman kişiseldir; proje anahtarı (project key) bu yollara erişemez ve kullanıcı grubunda VoIP yetkisi gerekir. Okuma için `sms.read`, değiştirme için `sms.send` kapsamı gerekir. Önceki token hemen geçersiz olur ve yeni token yalnızca bir kez gösterilir. Sınır: dakikada 5 istek.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | VoIP projesi kimliği. |

**Yol parametreleri**

```json
{
  "id": "3"
}
```

**Örnek yanıt**

```json
{
  "token": "irn_agent_…"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Proje veya öğe bulunamadı ya da size ait değil. |
| 429 | `rate_limited` | İstek sayısı izin verilen sınırı aştı; `Retry-After` süresinden sonra tekrar deneyin. |

</div>
</details>


<a id="voip-ws-server-get"></a>
<details>
<summary><code>GET</code> <b>Sunucu ayarlarını okuma</b> — <code>/voip/workspaces/{id}/server</code></summary>

<div>

`GET /voip/workspaces/{id}/server`

Anahtar yetkisi: `sms.read` · Sandbox: Hayır

Projenin adresleri, portları ve santral ayarları.

VoIP projesinin dört modu vardır (`hosted`, `own_pbx_number`, `managed_pbx`, `shared`); mod, numaranın bizden satın alınıp alınmadığını ve sunucunun bize mi yoksa kendi santralinize mi ait olduğunu belirler. Proje her zaman kişiseldir; proje anahtarı (project key) bu yollara erişemez ve kullanıcı grubunda VoIP yetkisi gerekir. Okuma için `sms.read`, değiştirme için `sms.send` kapsamı gerekir.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | VoIP projesi kimliği. |

**Yol parametreleri**

```json
{
  "id": "3"
}
```

**Örnek yanıt**

```json
{
  "sipDomain": "pbx.example.com",
  "sipUdpPort": 5060
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Proje veya öğe bulunamadı ya da size ait değil. |

</div>
</details>


<a id="voip-ws-server-put"></a>
<details>
<summary><code>PUT</code> <b>Sunucu ayarlarını kaydetme</b> — <code>/voip/workspaces/{id}/server</code></summary>

<div>

`PUT /voip/workspaces/{id}/server`

Anahtar yetkisi: `sms.send` · Sandbox: Hayır

Santralin alan adını, SIP adresini ve portlarını, yedek adreslerini ve kanal sınırını kaydeder.

VoIP projesinin dört modu vardır (`hosted`, `own_pbx_number`, `managed_pbx`, `shared`); mod, numaranın bizden satın alınıp alınmadığını ve sunucunun bize mi yoksa kendi santralinize mi ait olduğunu belirler. Proje her zaman kişiseldir; proje anahtarı (project key) bu yollara erişemez ve kullanıcı grubunda VoIP yetkisi gerekir. Okuma için `sms.read`, değiştirme için `sms.send` kapsamı gerekir. Sınır: dakikada 20 istek.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | VoIP projesi kimliği. |
| `sipDomain` | body | `string` | Hayır | SIP alan adı. |
| `sipHost` | body | `string` | Hayır | Sunucunun ana adresi. |
| `sipBackupHosts` | body | `string[]` | Hayır | Yedek adresler. |
| `sipUdpPort` | body | `integer` | Hayır | UDP portu. |
| `sipTcpPort` | body | `integer` | Hayır | TCP portu. |
| `sipTlsPort` | body | `integer` | Hayır | TLS portu. |
| `sipWsUrl` | body | `string` | Hayır | Softphone için WebSocket adresi. |
| `maxChannels` | body | `integer` | Hayır | Eşzamanlı arama sınırı. |

**Yol parametreleri**

```json
{
  "id": "3"
}
```

**Örnek istek**

```json
{
  "sipDomain": "pbx.example.com",
  "sipUdpPort": 5060
}
```

**Örnek yanıt**

```json
{
  "sipDomain": "pbx.example.com",
  "sipUdpPort": 5060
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


<a id="voip-ws-number-attach"></a>
<details>
<summary><code>POST</code> <b>Satın alınan numarayı bağlama</b> — <code>/voip/workspaces/{id}/numbers</code></summary>

<div>

`POST /voip/workspaces/{id}/numbers`

Anahtar yetkisi: `sms.send` · Sandbox: Hayır

Satın alınan numarayı projeye bağlar.

VoIP projesinin dört modu vardır (`hosted`, `own_pbx_number`, `managed_pbx`, `shared`); mod, numaranın bizden satın alınıp alınmadığını ve sunucunun bize mi yoksa kendi santralinize mi ait olduğunu belirler. Proje her zaman kişiseldir; proje anahtarı (project key) bu yollara erişemez ve kullanıcı grubunda VoIP yetkisi gerekir. Okuma için `sms.read`, değiştirme için `sms.send` kapsamı gerekir.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | VoIP projesi kimliği. |
| `numberId` | body | `string` | Evet | Satın alınan numaranın kimliği. |

**Yol parametreleri**

```json
{
  "id": "3"
}
```

**Örnek istek**

```json
{
  "numberId": "9"
}
```

**Örnek yanıt**

```json
{
  "numberId": "9",
  "workspaceId": "3"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 400 | `validation_error` | Girdi geçersiz (ayrıntılar yanıtta). |
| 404 | `not_found` | Proje veya öğe bulunamadı ya da size ait değil. |

</div>
</details>


<a id="voip-ws-number-detach"></a>
<details>
<summary><code>DELETE</code> <b>Numarayı projeden ayırma</b> — <code>/voip/workspaces/{id}/numbers/{numberId}</code></summary>

<div>

`DELETE /voip/workspaces/{id}/numbers/{numberId}`

Anahtar yetkisi: `sms.send` · Sandbox: Hayır

Numarayı projeden ayırır (204).

VoIP projesinin dört modu vardır (`hosted`, `own_pbx_number`, `managed_pbx`, `shared`); mod, numaranın bizden satın alınıp alınmadığını ve sunucunun bize mi yoksa kendi santralinize mi ait olduğunu belirler. Proje her zaman kişiseldir; proje anahtarı (project key) bu yollara erişemez ve kullanıcı grubunda VoIP yetkisi gerekir. Okuma için `sms.read`, değiştirme için `sms.send` kapsamı gerekir.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | VoIP projesi kimliği. |
| `numberId` | path | `string` | Evet | Numara kimliği. |

**Yol parametreleri**

```json
{
  "id": "3",
  "numberId": "9"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Proje veya öğe bulunamadı ya da size ait değil. |

</div>
</details>


<a id="voip-ws-own-numbers"></a>
<details>
<summary><code>POST</code> <b>Kendi numaralarınızı kaydetme</b> — <code>/voip/workspaces/{id}/own-numbers</code></summary>

<div>

`POST /voip/workspaces/{id}/own-numbers`

Anahtar yetkisi: `sms.send` · Sandbox: Hayır

Kendi hat numaralarınızı kaydeder (numaranın bizden satın alınmadığı modlar için).

VoIP projesinin dört modu vardır (`hosted`, `own_pbx_number`, `managed_pbx`, `shared`); mod, numaranın bizden satın alınıp alınmadığını ve sunucunun bize mi yoksa kendi santralinize mi ait olduğunu belirler. Proje her zaman kişiseldir; proje anahtarı (project key) bu yollara erişemez ve kullanıcı grubunda VoIP yetkisi gerekir. Okuma için `sms.read`, değiştirme için `sms.send` kapsamı gerekir. İstek başına en fazla 100 numara (5 ile 20 hane arası). Sınır: dakikada 10 istek.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | VoIP projesi kimliği. |
| `numbers` | body | `string[]` | Evet | Numara listesi, yalnızca rakam. |

**Yol parametreleri**

```json
{
  "id": "3"
}
```

**Örnek istek**

```json
{
  "numbers": [
    "02112345678"
  ]
}
```

**Örnek yanıt**

```json
{
  "added": 1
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


<a id="voip-ws-trunk-create"></a>
<details>
<summary><code>POST</code> <b>Özel trunk oluşturma</b> — <code>/voip/workspaces/{id}/trunks</code></summary>

<div>

`POST /voip/workspaces/{id}/trunks`

Anahtar yetkisi: `sms.send` · Sandbox: Hayır

Kendi santralinize bir SIP trunk oluşturur.

VoIP projesinin dört modu vardır (`hosted`, `own_pbx_number`, `managed_pbx`, `shared`); mod, numaranın bizden satın alınıp alınmadığını ve sunucunun bize mi yoksa kendi santralinize mi ait olduğunu belirler. Proje her zaman kişiseldir; proje anahtarı (project key) bu yollara erişemez ve kullanıcı grubunda VoIP yetkisi gerekir. Okuma için `sms.read`, değiştirme için `sms.send` kapsamı gerekir. `register` doğruysa (true) kullanıcı adı ve parola zorunludur. Kullanıcı adı ile parola birlikte verilmelidir. Sınır: dakikada 10 istek.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | VoIP projesi kimliği. |
| `name` | body | `string` | Evet | Trunk adı. |
| `host` | body | `string` | Evet | Adres veya IP. |
| `backupHosts` | body | `string[]` | Hayır | Yedek adresler. |
| `port` | body | `integer` | Hayır | Varsayılan 5060. |
| `transport` | body | `string` | Hayır | `udp`, `tcp` veya `tls`. |
| `username` | body | `string` | Hayır | Kullanıcı adı. |
| `secret` | body | `string` | Hayır | Parola. |
| `register` | body | `boolean` | Hayır | Hedef sunucuya kayıt (register). |
| `codecs` | body | `string[]` | Hayır | `alaw`, `ulaw`, `g722`, `g729`, `opus` arasından. |
| `maxChannels` | body | `integer` | Hayır | Kanal sınırı. |
| `isDefault` | body | `boolean` | Hayır | Varsayılan trunk. |

**Yol parametreleri**

```json
{
  "id": "3"
}
```

**Örnek istek**

```json
{
  "name": "سانترال مرکزی",
  "host": "203.0.113.9",
  "transport": "udp"
}
```

**Örnek yanıt**

```json
{
  "id": "12",
  "name": "سانترال مرکزی"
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


<a id="voip-ws-trunk-platform"></a>
<details>
<summary><code>POST</code> <b>Numaramız üzerinde trunk oluşturma</b> — <code>/voip/workspaces/{id}/trunks/platform</code></summary>

<div>

`POST /voip/workspaces/{id}/trunks/platform`

Anahtar yetkisi: `sms.send` · Sandbox: Hayır

Satın alınan numara için, santralinizin arama yapabilmesi amacıyla bir platform trunk'ı oluşturur.

VoIP projesinin dört modu vardır (`hosted`, `own_pbx_number`, `managed_pbx`, `shared`); mod, numaranın bizden satın alınıp alınmadığını ve sunucunun bize mi yoksa kendi santralinize mi ait olduğunu belirler. Proje her zaman kişiseldir; proje anahtarı (project key) bu yollara erişemez ve kullanıcı grubunda VoIP yetkisi gerekir. Okuma için `sms.read`, değiştirme için `sms.send` kapsamı gerekir. Sınır: dakikada 10 istek.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | VoIP projesi kimliği. |
| `numberId` | body | `string` | Evet | Numara kimliği. |
| `name` | body | `string` | Hayır | Trunk adı. |
| `allowedIps` | body | `string[]` | Hayır | İzin verilen IP veya CIDR (en fazla 10). |
| `transport` | body | `string` | Hayır | `udp`, `tcp` veya `tls`. |

**Yol parametreleri**

```json
{
  "id": "3"
}
```

**Örnek istek**

```json
{
  "numberId": "9",
  "allowedIps": [
    "203.0.113.9"
  ]
}
```

**Örnek yanıt**

```json
{
  "id": "13"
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


<a id="voip-ws-trunk-update"></a>
<details>
<summary><code>PUT</code> <b>Trunk'ı düzenleme</b> — <code>/voip/workspaces/{id}/trunks/{trunkId}</code></summary>

<div>

`PUT /voip/workspaces/{id}/trunks/{trunkId}`

Anahtar yetkisi: `sms.send` · Sandbox: Hayır

Özel trunk ayarını tamamen değiştirir (oluşturmadaki alanların aynısı).

VoIP projesinin dört modu vardır (`hosted`, `own_pbx_number`, `managed_pbx`, `shared`); mod, numaranın bizden satın alınıp alınmadığını ve sunucunun bize mi yoksa kendi santralinize mi ait olduğunu belirler. Proje her zaman kişiseldir; proje anahtarı (project key) bu yollara erişemez ve kullanıcı grubunda VoIP yetkisi gerekir. Okuma için `sms.read`, değiştirme için `sms.send` kapsamı gerekir. Sınır: dakikada 20 istek.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | VoIP projesi kimliği. |
| `trunkId` | path | `string` | Evet | Trunk kimliği. |
| `name` | body | `string` | Evet | Trunk adı. |
| `host` | body | `string` | Evet | Adres veya IP. |

**Yol parametreleri**

```json
{
  "id": "3",
  "trunkId": "12"
}
```

**Örnek istek**

```json
{
  "name": "سانترال مرکزی",
  "host": "203.0.113.10"
}
```

**Örnek yanıt**

```json
{
  "id": "12"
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


<a id="voip-ws-trunk-login"></a>
<details>
<summary><code>POST</code> <b>Trunk girişi</b> — <code>/voip/workspaces/{id}/trunks/{trunkId}/login</code></summary>

<div>

`POST /voip/workspaces/{id}/trunks/{trunkId}/login`

Anahtar yetkisi: `sms.send` · Sandbox: Hayır

Trunk kaydını (Register) hedef sunucuda yeniden yapar.

VoIP projesinin dört modu vardır (`hosted`, `own_pbx_number`, `managed_pbx`, `shared`); mod, numaranın bizden satın alınıp alınmadığını ve sunucunun bize mi yoksa kendi santralinize mi ait olduğunu belirler. Proje her zaman kişiseldir; proje anahtarı (project key) bu yollara erişemez ve kullanıcı grubunda VoIP yetkisi gerekir. Okuma için `sms.read`, değiştirme için `sms.send` kapsamı gerekir. Sınır: dakikada 20 istek.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | VoIP projesi kimliği. |
| `trunkId` | path | `string` | Evet | Trunk kimliği. |

**Yol parametreleri**

```json
{
  "id": "3",
  "trunkId": "12"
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
| 404 | `not_found` | Proje veya öğe bulunamadı ya da size ait değil. |
| 429 | `rate_limited` | İstek sayısı izin verilen sınırı aştı; `Retry-After` süresinden sonra tekrar deneyin. |

</div>
</details>


<a id="voip-ws-trunk-sync"></a>
<details>
<summary><code>POST</code> <b>Trunk eşitleme</b> — <code>/voip/workspaces/{id}/trunks/{trunkId}/sync</code></summary>

<div>

`POST /voip/workspaces/{id}/trunks/{trunkId}/sync`

Anahtar yetkisi: `sms.send` · Sandbox: Hayır

Trunk ayarını santrale yeniden uygular.

VoIP projesinin dört modu vardır (`hosted`, `own_pbx_number`, `managed_pbx`, `shared`); mod, numaranın bizden satın alınıp alınmadığını ve sunucunun bize mi yoksa kendi santralinize mi ait olduğunu belirler. Proje her zaman kişiseldir; proje anahtarı (project key) bu yollara erişemez ve kullanıcı grubunda VoIP yetkisi gerekir. Okuma için `sms.read`, değiştirme için `sms.send` kapsamı gerekir. Sınır: dakikada 20 istek.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | VoIP projesi kimliği. |
| `trunkId` | path | `string` | Evet | Trunk kimliği. |

**Yol parametreleri**

```json
{
  "id": "3",
  "trunkId": "12"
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
| 404 | `not_found` | Proje veya öğe bulunamadı ya da size ait değil. |
| 429 | `rate_limited` | İstek sayısı izin verilen sınırı aştı; `Retry-After` süresinden sonra tekrar deneyin. |

</div>
</details>


<a id="voip-ws-trunk-check"></a>
<details>
<summary><code>POST</code> <b>Trunk durumlarını denetleme</b> — <code>/voip/workspaces/{id}/trunks/check</code></summary>

<div>

`POST /voip/workspaces/{id}/trunks/check`

Anahtar yetkisi: `sms.read` · Sandbox: Hayır

Projenin trunk'larının bağlantı durumunu ölçer.

VoIP projesinin dört modu vardır (`hosted`, `own_pbx_number`, `managed_pbx`, `shared`); mod, numaranın bizden satın alınıp alınmadığını ve sunucunun bize mi yoksa kendi santralinize mi ait olduğunu belirler. Proje her zaman kişiseldir; proje anahtarı (project key) bu yollara erişemez ve kullanıcı grubunda VoIP yetkisi gerekir. Okuma için `sms.read`, değiştirme için `sms.send` kapsamı gerekir. Sınır: dakikada 30 istek.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | VoIP projesi kimliği. |

**Yol parametreleri**

```json
{
  "id": "3"
}
```

**Örnek yanıt**

```json
{
  "trunks": [
    {
      "id": "12",
      "online": true
    }
  ]
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Proje veya öğe bulunamadı ya da size ait değil. |
| 429 | `rate_limited` | İstek sayısı izin verilen sınırı aştı; `Retry-After` süresinden sonra tekrar deneyin. |

</div>
</details>


<a id="voip-ws-trunk-delete"></a>
<details>
<summary><code>DELETE</code> <b>Trunk'ı silme</b> — <code>/voip/workspaces/{id}/trunks/{trunkId}</code></summary>

<div>

`DELETE /voip/workspaces/{id}/trunks/{trunkId}`

Anahtar yetkisi: `sms.send` · Sandbox: Hayır

Trunk'ı siler (204).

VoIP projesinin dört modu vardır (`hosted`, `own_pbx_number`, `managed_pbx`, `shared`); mod, numaranın bizden satın alınıp alınmadığını ve sunucunun bize mi yoksa kendi santralinize mi ait olduğunu belirler. Proje her zaman kişiseldir; proje anahtarı (project key) bu yollara erişemez ve kullanıcı grubunda VoIP yetkisi gerekir. Okuma için `sms.read`, değiştirme için `sms.send` kapsamı gerekir.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | VoIP projesi kimliği. |
| `trunkId` | path | `string` | Evet | Trunk kimliği. |

**Yol parametreleri**

```json
{
  "id": "3",
  "trunkId": "12"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Proje veya öğe bulunamadı ya da size ait değil. |

</div>
</details>
