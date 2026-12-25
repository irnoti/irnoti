# Telefon rehberi

[← Tüm kategoriler](README.md) · [فارسی](../fa/phonebook.md) · [English](../en/phonebook.md) · [العربية](../ar/phonebook.md) · **Türkçe** · [Русский](../ru/phonebook.md)

<div>

Açmak için bir öğeye tıklayın.

</div>

<a id="list-groups"></a>
<details>
<summary><code>GET</code> <b>Telefon rehberi grupları</b> — <code>/phonebook/groups</code></summary>

<div>

`GET /phonebook/groups`

Anahtar yetkisi: `phonebook.read` · Sandbox: Hayır

Kişi sayılarıyla birlikte grup listesi.

Toplu gönderimde `groupIds` içinde grup kimliğini kullanın.

**Her grubun alanları:** `id` kimlik, `name` ad, `contacts` kişi sayısı, `createdAt` oluşturulma zamanı (ISO 8601, UTC).

**Örnek yanıt**

```json
[
  {
    "id": "12",
    "name": "مشتریان",
    "contacts": 1840,
    "createdAt": "2026-09-20T08:00:00.000Z"
  }
]
```

</div>
</details>


<a id="create-group"></a>
<details>
<summary><code>POST</code> <b>Grup oluşturma</b> — <code>/phonebook/groups</code></summary>

<div>

`POST /phonebook/groups`

Anahtar yetkisi: `phonebook.write` · Sandbox: Hayır

Telefon rehberinde yeni bir grup oluşturun.

Grup adı benzersiz olmalıdır.

**Yanıt alanları:** `id` yeni grubun kimliği ve `name` kaydedilen ad.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `name` | body | `string` | Evet | Grup adı (en fazla 120 karakter). |

**Örnek istek**

```json
{
  "name": "مشتریان وفادار"
}
```

**Örnek yanıt**

```json
{
  "id": "13",
  "name": "مشتریان وفادار"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 409 | `` | Bu adda bir grup zaten var. |

</div>
</details>


<a id="add-contacts"></a>
<details>
<summary><code>POST</code> <b>Kişi ekleme</b> — <code>/phonebook/groups/{id}/contacts</code></summary>

<div>

`POST /phonebook/groups/{id}/contacts`

Anahtar yetkisi: `phonebook.write` · Sandbox: Hayır

Bir gruba birden fazla kişi ekleyin.

Geçersiz ve yinelenen numaralar reddedilir ve yanıtta sayılır; kalanlar kaydedilir. İstek başına en fazla 10.000 kişi.

**Yanıt alanları:**
- `added` — kaydedilen yeni kişi sayısı.
- `duplicates` — yok sayılan yinelenen numara sayısı (aynı istekte veya grupta önceden mevcut).
- `invalid` — reddedilen geçersiz numara sayısı.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Grup kimliği. |
| `contacts` | body | `object[]` | Evet | `{ mobile, name? }` nesnelerinden oluşan dizi. |

**Yol parametreleri**

```json
{
  "id": "12"
}
```

**Örnek istek**

```json
{
  "contacts": [
    {
      "mobile": "09121234567",
      "name": "علی"
    },
    {
      "mobile": "09351234567"
    }
  ]
}
```

**Örnek yanıt**

```json
{
  "added": 2,
  "duplicates": 0,
  "invalid": 0
}
```

</div>
</details>


<a id="pb-group-get"></a>
<details>
<summary><code>GET</code> <b>Grup ayrıntıları</b> — <code>/phonebook/groups/{id}</code></summary>

<div>

`GET /phonebook/groups/{id}`

Anahtar yetkisi: `phonebook.read` · Sandbox: Hayır

Bir grubun bilgileri ve üye sayısı.

Ad, açıklama, kişi sayısı ve aboneliğini iptal edenlerin sayısını içerir.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Grup kimliği. |

**Yol parametreleri**

```json
{
  "id": "12"
}
```

**Örnek yanıt**

```json
{
  "id": "12",
  "name": "مشتریان ویژه",
  "description": null,
  "contactCount": 340,
  "optedOut": 4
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


<a id="pb-group-update"></a>
<details>
<summary><code>PATCH</code> <b>Grubu düzenleme</b> — <code>/phonebook/groups/{id}</code></summary>

<div>

`PATCH /phonebook/groups/{id}`

Anahtar yetkisi: `phonebook.write` · Sandbox: Hayır

Grubun adını veya açıklamasını değiştirir.

Yalnızca gönderilen alanlar değişir.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Grup kimliği. |
| `name` | body | `string` | Hayır | Yeni ad (en fazla 120 karakter). |
| `description` | body | `string` | Hayır | Açıklama (en fazla 300 karakter). |

**Yol parametreleri**

```json
{
  "id": "12"
}
```

**Örnek istek**

```json
{
  "name": "مشتریان طلایی"
}
```

**Örnek yanıt**

```json
{
  "id": "12",
  "name": "مشتریان طلایی"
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


<a id="pb-group-delete"></a>
<details>
<summary><code>DELETE</code> <b>Grubu silme</b> — <code>/phonebook/groups/{id}</code></summary>

<div>

`DELETE /phonebook/groups/{id}`

Anahtar yetkisi: `phonebook.write` · Sandbox: Hayır

Grubu siler.

Yanıtın gövdesi yoktur (204). Kişilerin kendisi silinmez ve «Tüm kişiler» içinde kalır.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Grup kimliği. |

**Yol parametreleri**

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
| 404 | `not_found` | Grup bulunamadı veya size ait değil. |

</div>
</details>


<a id="pb-group-contacts"></a>
<details>
<summary><code>GET</code> <b>Bir grubun kişileri</b> — <code>/phonebook/groups/{id}/contacts</code></summary>

<div>

`GET /phonebook/groups/{id}/contacts`

Anahtar yetkisi: `phonebook.read` · Sandbox: Hayır

Arama ve sayfalamayla grup üyelerinin listesi.

Sayısal sayfalama (`page`/`pageSize`) veya imleç tabanlı sayfalama (`take`/`after`). `q`; ad, numara ve e-postada arar.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Grup kimliği. |
| `q` | query | `string` | Hayır | Arama ifadesi. |
| `page` | query | `integer` | Hayır | Sayfa numarası. |
| `pageSize` | query | `integer` | Hayır | Sayfa boyutu. |
| `take` | query | `integer` | Hayır | Adet (imleç modu). |
| `after` | query | `string` | Hayır | Önceki sayfanın son satırının kimliği. |

**Yol parametreleri**

```json
{
  "id": "12"
}
```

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
    "id": "801",
    "mobile": "09121234567",
    "name": "علی",
    "optedOut": false
  }
]
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Grup bulunamadı veya size ait değil. |

</div>
</details>


<a id="pb-group-import"></a>
<details>
<summary><code>POST</code> <b>Dosyadan kişi içe aktarma</b> — <code>/phonebook/groups/{id}/import</code></summary>

<div>

`POST /phonebook/groups/{id}/import`

Anahtar yetkisi: `phonebook.write` · Sandbox: Hayır

CSV/TXT dosyasını gruba ekler.

`file` alanlı `multipart/form-data` isteği (en fazla 5 MB). Her satır: `numara[,ad]`. Yanıt, kişi eklemedeki gibi `added`, `duplicates` ve `invalid` içerir.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Grup kimliği. |
| `file` | body | `file` | Evet | CSV veya TXT dosyası. |

**Yol parametreleri**

```json
{
  "id": "12"
}
```

**Örnek yanıt**

```json
{
  "added": 120,
  "duplicates": 3,
  "invalid": 1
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


<a id="pb-group-members-add"></a>
<details>
<summary><code>POST</code> <b>Mevcut kişiyi gruba ekleme</b> — <code>/phonebook/groups/{id}/members</code></summary>

<div>

`POST /phonebook/groups/{id}/members`

Anahtar yetkisi: `phonebook.write` · Sandbox: Hayır

Mevcut kişileri gruba da ekler (birden fazla grupta üyelik mümkündür).

İstek başına en fazla 5000 kimlik.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Grup kimliği. |
| `contactIds` | body | `string[]` | Evet | Kişi kimlikleri. |

**Yol parametreleri**

```json
{
  "id": "12"
}
```

**Örnek istek**

```json
{
  "contactIds": [
    "801",
    "802"
  ]
}
```

**Örnek yanıt**

```json
{
  "added": 2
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


<a id="pb-group-member-remove"></a>
<details>
<summary><code>DELETE</code> <b>Bir kişiyi gruptan çıkarma</b> — <code>/phonebook/groups/{id}/contacts/{contactId}</code></summary>

<div>

`DELETE /phonebook/groups/{id}/contacts/{contactId}`

Anahtar yetkisi: `phonebook.write` · Sandbox: Hayır

Kişiyi yalnızca bu gruptan çıkarır.

Yanıtın gövdesi yoktur (204). Kişinin kendisi silinmez.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Grup kimliği. |
| `contactId` | path | `string` | Evet | Kişi kimliği. |

**Yol parametreleri**

```json
{
  "id": "12",
  "contactId": "801"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Grup veya kişi bulunamadı ya da size ait değil. |

</div>
</details>


<a id="pb-group-members-remove"></a>
<details>
<summary><code>POST</code> <b>Birden fazla kişiyi gruptan çıkarma</b> — <code>/phonebook/groups/{id}/members/remove</code></summary>

<div>

`POST /phonebook/groups/{id}/members/remove`

Anahtar yetkisi: `phonebook.write` · Sandbox: Hayır

Birden fazla kişiyi tek seferde gruptan çıkarır.

En fazla 500 kimlik. Yanıt, çıkarılanların sayısını verir.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Grup kimliği. |
| `contactIds` | body | `string[]` | Evet | Kişi kimlikleri. |

**Yol parametreleri**

```json
{
  "id": "12"
}
```

**Örnek istek**

```json
{
  "contactIds": [
    "801",
    "802"
  ]
}
```

**Örnek yanıt**

```json
{
  "removed": 2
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


<a id="pb-contacts"></a>
<details>
<summary><code>GET</code> <b>Tüm kişiler</b> — <code>/phonebook/contacts</code></summary>

<div>

`GET /phonebook/contacts`

Anahtar yetkisi: `phonebook.read` · Sandbox: Hayır

Rehberdeki herkes (SMS, e-posta, uygulama cihazları, formlar).

`groupless=1` yalnızca hiçbir grupta olmayan kişileri verir.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `q` | query | `string` | Hayır | Arama ifadesi. |
| `groupless` | query | `string` | Hayır | Grupsuz kişiler için `1` veya `true`. |
| `page` | query | `integer` | Hayır | Sayfa numarası. |
| `pageSize` | query | `integer` | Hayır | Sayfa boyutu. |
| `take` | query | `integer` | Hayır | Adet (imleç modu). |
| `after` | query | `string` | Hayır | Son satırın kimliği. |

**Sorgu parametreleri**

```json
{
  "groupless": "1",
  "take": "20"
}
```

**Örnek yanıt**

```json
[
  {
    "id": "801",
    "mobile": "09121234567",
    "name": "علی",
    "email": null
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


<a id="pb-contact-create"></a>
<details>
<summary><code>POST</code> <b>Kişi oluşturma</b> — <code>/phonebook/contacts</code></summary>

<div>

`POST /phonebook/contacts`

Anahtar yetkisi: `phonebook.write` · Sandbox: Hayır

Tam ayrıntılarla bir kişi oluşturur ve aynı anda gruplara ekleyebilir.

`mobile` veya `email` alanlarından en az biri gereklidir. `birth` değerini İran (Hicri Şemsi) takvimiyle verin (`YYYY/MM/DD` veya `MM/DD`); veritabanında miladi olarak saklanır. `fields` en fazla 12 özel alan alır (anahtar ≤40, değer ≤200 karakter).

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `mobile` | body | `string` | Hayır | Cep telefonu numarası. |
| `email` | body | `string` | Hayır | E-posta. |
| `name` | body | `string` | Hayır | Ad. |
| `lastName` | body | `string` | Hayır | Soyadı. |
| `company` | body | `string` | Hayır | Şirket. |
| `city` | body | `string` | Hayır | Şehir. |
| `note` | body | `string` | Hayır | Not. |
| `birth` | body | `string` | Hayır | Hicri Şemsi doğum tarihi. |
| `fields` | body | `object` | Hayır | Özel alanlar. |
| `groupIds` | body | `string[]` | Hayır | Kişinin ekleneceği gruplar (en fazla 50). |
| `optedOut` | body | `boolean` | Hayır | Gönderim aboneliğinden çıkma. |

**Örnek istek**

```json
{
  "mobile": "09121234567",
  "name": "علی",
  "lastName": "رضایی",
  "birth": "1370/05/12",
  "groupIds": [
    "12"
  ]
}
```

**Örnek yanıt**

```json
{
  "id": "801",
  "mobile": "09121234567",
  "name": "علی"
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


<a id="pb-contacts-delete"></a>
<details>
<summary><code>POST</code> <b>Toplu kişi silme</b> — <code>/phonebook/contacts/delete</code></summary>

<div>

`POST /phonebook/contacts/delete`

Anahtar yetkisi: `phonebook.write` · Sandbox: Hayır

Birden fazla kişiyi tüm gruplardan, e-postadan ve cihazlardan siler.

İstek başına en fazla 500 kimlik; geri alınamaz.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `contactIds` | body | `string[]` | Evet | Kişi kimlikleri. |

**Örnek istek**

```json
{
  "contactIds": [
    "801",
    "802"
  ]
}
```

**Örnek yanıt**

```json
{
  "deleted": 2
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |

</div>
</details>


<a id="pb-contact-update"></a>
<details>
<summary><code>PATCH</code> <b>Kişiyi düzenleme</b> — <code>/phonebook/contacts/{id}</code></summary>

<div>

`PATCH /phonebook/contacts/{id}`

Anahtar yetkisi: `phonebook.write` · Sandbox: Hayır

Kişinin alanlarını günceller.

Yalnızca gönderilen alanlar değişir. `optedOut: true` kişiyi tüm gönderimlerin dışında tutar.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Kişi kimliği. |
| `mobile` | body | `string` | Hayır | Cep telefonu. |
| `name` | body | `string` | Hayır | Ad. |
| `email` | body | `string` | Hayır | E-posta. |
| `optedOut` | body | `boolean` | Hayır | Abonelikten çıkma. |
| `fields` | body | `object` | Hayır | Özel alanlar. |

**Yol parametreleri**

```json
{
  "id": "801"
}
```

**Örnek istek**

```json
{
  "name": "علی‌اکبر"
}
```

**Örnek yanıt**

```json
{
  "id": "801",
  "name": "علی‌اکبر"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Kişi bulunamadı veya size ait değil. |

</div>
</details>


<a id="pb-contact-delete"></a>
<details>
<summary><code>DELETE</code> <b>Kişiyi silme</b> — <code>/phonebook/contacts/{id}</code></summary>

<div>

`DELETE /phonebook/contacts/{id}`

Anahtar yetkisi: `phonebook.write` · Sandbox: Hayır

Kişiyi her yerden siler.

Yanıtın gövdesi yoktur (204).

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Kişi kimliği. |

**Yol parametreleri**

```json
{
  "id": "801"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Kişi bulunamadı veya size ait değil. |

</div>
</details>
