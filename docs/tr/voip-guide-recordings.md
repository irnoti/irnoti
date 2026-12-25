# VoIP eğitimi: Telesekreter ve kayıt

[← Tüm kategoriler](README.md) · [فارسی](../fa/voip-guide-recordings.md) · [English](../en/voip-guide-recordings.md) · [العربية](../ar/voip-guide-recordings.md) · **Türkçe** · [Русский](../ru/voip-guide-recordings.md)

<div>

Açmak için bir öğeye tıklayın.

</div>

<a id="voip-guide-recordings"></a>
<details>
<summary>📘 <b>Telesekreter, arama kaydı ve yazıya dökme</b></summary>

<div>

Arayanların mesajları ve kaydedilen görüşmeler burada saklanır. Dosyalar şifrelidir; dinleme/indirme yalnızca 5 dakikalık imzalı bir bağlantıyla mümkündür.

**Paneldeki yol:** “Telesekreter ve kayıtlar” (`/panel/voip/recordings`)

## Adımlar

1. Mesaj almak için “telesekreter”i bir yönlendirmenin veya ekibin yedek hedefi yapın.
2. Listede her satırda “dinleme bağlantısı”na tıklayın.
3. Mesajı metne çevirmek için “yazıya dök”e basın (konuşmadan metne hizmeti bağlıysa).
4. Gereksiz dosyaları silin.

## İpuçları

- Görüşme kaydı yalnızca onay alınarak ve her iki tarafa bildirilerek yapılır; yasal sorumluluk hesap sahibine aittir.
- Yeni mesaj kaydedildiğinde call.voicemail webhook'u ile haberdar olun.

## Dinleme bağlantısı

```
curl -X POST https://api.irnoti.com/api/v1/voip/recordings/812/link -H "Authorization: Bearer $API_KEY"
```

</div>
</details>
