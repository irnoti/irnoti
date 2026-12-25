# Metinden konuşmaya (TTS)

[← Tüm kategoriler](README.md) · [فارسی](../fa/tts.md) · [English](../en/tts.md) · [العربية](../ar/tts.md) · **Türkçe** · [Русский](../ru/tts.md)

<div>

Açmak için bir öğeye tıklayın.

</div>

<a id="tts-voip-guide"></a>
<details>
<summary>📘 <b>VoIP ve IVR'de TTS kurulumu</b></summary>

<div>

## Hizmet adresi

```
https://tts.irnoti.com/say?key=KEY&text={text}
```

`{text}` yerine Farsça metin (URL-encoded) gelir. Yanıt, Asterisk'in doğrudan çaldığı tek kanallı 8 kHz WAV dosyasıdır.

## IRNoti VoIP ajanına bağlama

Ajan ayarlarında (`ttsUrl`) bu adresi `{text}` ile birlikte girin:

```json
{ "ttsUrl": "https://tts.irnoti.com/say?key=irn_live_xxxxxxxx&text={text}" }
```

Bundan sonra sesli menü (IVR), telesekreter, arama kampanyası ve sesli OTP'deki her metin mesajı bu hizmetle okunur.

## Asterisk (ARI)

```
POST /channels/{id}/play?media=sound:https://tts.irnoti.com/say?key=KEY%26text=%D8%B3%D9%84%D8%A7%D9%85
```

Asterisk 16 ve sonrası dosyayı medya önbelleğinde tutar. Daha eski sürümlerde dosyayı bir kez indirip `/var/lib/asterisk/sounds/` dizinine koyun.

## Anahtar ve güvenlik

- Panel ← Web hizmeti bölümünde **tts.say** kapsamlı bir anahtar oluşturun ve santralin IP listesini ona tanımlayın.
- Anahtar adreste görünür; bu yüzden yalnızca bu iş için oluşturun ve sızarsa iptal edin.
- Test (Sandbox) anahtarının ücreti yoktur ve test sesi verir; bağlantıyı denemek için uygundur.

## Ücret

Yeni cümlenin her harfi için. Tekrarlanan cümle (aynı metin, ses ve biçim) her müşteri için yalnızca bir kez ücretlendirilir; yani bin kez çalınan bir karşılama mesajı bir kez ücretlendirilir. Üretilen dosyalar bir süre (varsayılan 30 gün) saklanır.

## Sesler ve biçimler

`voice`, `GET /public/tts/info` içindeki kimliklerden biridir; `format` ise `wav8k` (varsayılan), `wav16k`, `sln`, `ulaw`, `alaw` değerlerinden biridir.

## Metinle ilgili ipuçları

- Doğru telaffuz için sayıları yazıyla yazın (örneğin bir kod için “dört sekiz iki dokuz bir üç”).
- `[ ]` ve `( )` içindeki açıklamalar okunmaz.
- Duraklama için nokta ve virgül kullanın.

</div>
</details>


<a id="tts-say-get"></a>
<details>
<summary><code>GET</code> <b>Metinden konuşmaya (GET)</b> — <code>/tts/say</code></summary>

<div>

`GET /tts/say`

Anahtar yetkisi: `tts.say` · Sandbox: Evet

Farsça metin → IVR ve VoIP için 8 kHz ses dosyası; santralin ttsUrl adresi için uygundur.

Farsça metni santrale hazır tek kanallı ses dosyasına dönüştürür ve **dosyanın kendisini** döndürür (JSON değil). Bu hizmetin özel alan adında aynı işlem kısa yolla `https://tts.irnoti.com/say?text=...` adresinde de kullanılabilir.

**Ücret:** yeni cümlenin her harfi başına (cümle başına bir alt sınırla). Yinelenen her cümle (aynı metin, ses ve biçim), santral onu yüzlerce kez alsa bile size yalnızca bir kez faturalanır. `[ ]` ve `( )` içindeki metin ile Markdown işaretleri okunmaz ve ücrete sayılmaz.

**Anahtarsız:** `key` olmayan istek ücretsiz denemedir (kısa metin, hız sınırı ve platformun günlük sınırı). **Anahtarlı:** ücret anahtar sahibinin cüzdanından düşülür; test (Sandbox) anahtarı deneme sesi verir ve ücretsizdir.

**Güvenlik:** santraller genellikle yalnızca adres açabildiği için anahtar `key=` içine konabilir; anahtar için mutlaka izinli IP listesi tanımlayın. Uygulamalarda `Authorization: Bearer` başlığını kullanın.

**Yanıt başlıkları:** `X-TTS-Chars` (okunan harf sayısı), `X-TTS-Price` (riyal; yeniden alımda 0), `X-TTS-Duration-Ms`. Yanıt bir gün boyunca önbelleğe alınabilir.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `text` | query | `string` | Evet | Farsça metin; en fazla 1500 harf (sistem ayarı; ücretsiz denemede daha kısa). |
| `voice` | query | `string` | Hayır | char_teacher_lady gibi ses kimliği; liste GET /public/tts/info içinde. Varsayılan: sistemin varsayılan sesi. |
| `format` | query | `string` | Hayır | wav8k (varsayılan), wav16k, sln, ulaw veya alaw. |
| `key` | query | `string` | Hayır | tts.say kapsamlı API anahtarı (santraller için Authorization başlığı yerine). |

**Sorgu parametreleri**

```json
{
  "text": "سلام، به شرکت ما خوش آمدید",
  "voice": "char_teacher_lady",
  "format": "wav8k"
}
```

**Örnek yanıt**

```
(باینری audio/wav) — X-TTS-Chars: 25, X-TTS-Price: 500, X-TTS-Duration-Ms: 2400
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | Anahtar geçersiz veya ücretsiz deneme kapatılmış ve anahtar göndermediniz (key_required). |
| 402 | `insufficient_balance` | Bu cümle için bakiye yetersiz; ses üretilmeden reddedilir ve ücret kesilmez. |
| 403 | `forbidden` | Anahtarda tts.say kapsamı yok veya hesabınız için TTS özelliği etkin değil. |
| 409 | `kyc_required` | Kimlik doğrulaması onaylanmamış. |
| 422 | `text_too_long` | Metin izin verilen sınırdan uzun (ücretsiz denemede sınır daha kısadır). |
| 422 | `empty_text` | Metinde okunacak bir şey yok (örneğin yalnızca [ ] veya ( ) içinde açıklama var). |
| 422 | `unknown_voice` | İstenen ses kullanılamıyor; listeyi GET /public/tts/info ile alın. |
| 422 | `unknown_format` | İstenen biçim kullanılamıyor. |
| 422 | `daily_limit` | Anahtarın günlük harf sınırı doldu. |
| 429 | `demo_limit` | Ücretsiz denemenin günlük sınırı doldu veya dakikadaki istek sayısı fazlaydı; API anahtarıyla devam edin. |
| 502 | `tts_failed` | Ses motoru yanıt vermedi; ücret kesilmedi, tekrar deneyin. |
| 503 | `tts_disabled` | Hizmet geçici olarak devre dışı. |

</div>
</details>


<a id="tts-say-post"></a>
<details>
<summary><code>POST</code> <b>Metinden konuşmaya (POST)</b> — <code>/tts/say</code></summary>

<div>

`POST /tts/say`

Anahtar yetkisi: `tts.say` · Sandbox: Evet

GET işleminin JSON gövdeli hali; uzun metinler için veya metnin adreste görünmesini istemediğinizde.

Farsça metni santrale hazır tek kanallı ses dosyasına dönüştürür ve **dosyanın kendisini** döndürür (JSON değil). Ücret kuralları, sesler, biçimler ve hatalar `GET /tts/say` ile tamamen aynıdır. Anahtarı `Authorization: Bearer irn_…` başlığında gönderin.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `text` | body | `string` | Evet | Farsça metin. |
| `voice` | body | `string` | Hayır | Ses kimliği. |
| `format` | body | `string` | Hayır | wav8k, wav16k, sln, ulaw veya alaw. |

**Örnek istek**

```json
{
  "text": "کد تأیید شما چهار هشت دو نه یک سه است",
  "format": "alaw"
}
```

**Örnek yanıt**

```
(باینری) — X-TTS-Chars: 36, X-TTS-Price: 720
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | Anahtar geçersiz veya ücretsiz deneme kapatılmış ve anahtar göndermediniz (key_required). |
| 402 | `insufficient_balance` | Bu cümle için bakiye yetersiz; ses üretilmeden reddedilir ve ücret kesilmez. |
| 403 | `forbidden` | Anahtarda tts.say kapsamı yok veya hesabınız için TTS özelliği etkin değil. |
| 409 | `kyc_required` | Kimlik doğrulaması onaylanmamış. |
| 422 | `text_too_long` | Metin izin verilen sınırdan uzun (ücretsiz denemede sınır daha kısadır). |
| 422 | `empty_text` | Metinde okunacak bir şey yok (örneğin yalnızca [ ] veya ( ) içinde açıklama var). |
| 422 | `unknown_voice` | İstenen ses kullanılamıyor; listeyi GET /public/tts/info ile alın. |
| 422 | `unknown_format` | İstenen biçim kullanılamıyor. |
| 422 | `daily_limit` | Anahtarın günlük harf sınırı doldu. |
| 429 | `demo_limit` | Ücretsiz denemenin günlük sınırı doldu veya dakikadaki istek sayısı fazlaydı; API anahtarıyla devam edin. |
| 502 | `tts_failed` | Ses motoru yanıt vermedi; ücret kesilmedi, tekrar deneyin. |
| 503 | `tts_disabled` | Hizmet geçici olarak devre dışı. |

</div>
</details>


<a id="tts-info"></a>
<details>
<summary><code>GET</code> <b>TTS sesleri, biçimleri ve tarifesi</b> — <code>/public/tts/info</code></summary>

<div>

`GET /public/tts/info`

Sandbox: Hayır

Kullanılabilir ses ve biçimlerin listesi, sınırlar ve temel tarife; anahtarsız.

Uygulamanızda ses seçim listesi oluşturmak veya tarifeyi göstermek için. `defaultVoice`, `voice` göndermediğinizde okunan sestir.

**Örnek yanıt**

```json
{
  "enabled": true,
  "defaultVoice": "char_officer_serious",
  "voices": [
    {
      "id": "char_officer_serious",
      "nameFa": "آقای افشار",
      "roleFa": "مدیر مصمم، قانون‌مدار و اداری",
      "avatarEmoji": "👔",
      "category": "adult"
    }
  ],
  "formats": [
    {
      "id": "wav8k",
      "ext": "wav",
      "rate": 8000,
      "labelFa": "WAV ۸ کیلوهرتز"
    }
  ],
  "limits": {
    "maxChars": 500,
    "demoEnabled": true,
    "demoMaxChars": 80
  },
  "tariff": {
    "perChar": "20",
    "minRequest": "200"
  }
}
```

</div>
</details>
