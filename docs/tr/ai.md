# Yapay zekâ (OpenAI uyumlu)

[← Tüm kategoriler](README.md) · [فارسی](../fa/ai.md) · [English](../en/ai.md) · [العربية](../ar/ai.md) · **Türkçe** · [Русский](../ru/ai.md)

<div>

Açmak için bir öğeye tıklayın.

</div>

<a id="ai-quickstart"></a>
<details>
<summary>📘 <b>OpenAI SDK ile yapay zekâya hızlı başlangıç</b></summary>

<div>

IRNoti yapay zekâ API'si OpenAI uyumludur; OpenAI ile çalışan her kütüphane yalnızca adres ve anahtar değiştirilerek çalışır.

## 1. Kredi ve anahtar
Panelde «Yapay zekâ» bölümünden kredi satın alın ve «API anahtarları» bölümünde `ai.chat` ve `ai.read` kapsamlı bir anahtar oluşturun. Kredi biterse, «Cüzdandan çekim» etkinse ücret cüzdandan düşülür; aksi halde 402 hatası alırsınız.

## 2. cURL
```bash
curl https://api.irnoti.com/v1/ai/chat/completions \
  -H "Authorization: Bearer $API_KEY" -H "Content-Type: application/json" \
  -d '{"model":"gpt-fast","messages":[{"role":"user","content":"Merhaba!"}]}'
```

## 3. Python
```python
from openai import OpenAI
client = OpenAI(base_url="https://api.irnoti.com/v1/ai", api_key="irn_...")
r = client.chat.completions.create(model="gpt-fast", messages=[{"role": "user", "content": "Merhaba!"}])
print(r.choices[0].message.content)
```

## 4. Node.js ve akış (stream)
```js
import OpenAI from "openai";
const client = new OpenAI({ baseURL: "https://api.irnoti.com/v1/ai", apiKey: process.env.API_KEY });
const stream = await client.chat.completions.create({ model: "gpt-fast", messages: [{ role: "user", content: "Merhaba!" }], stream: true });
for await (const c of stream) process.stdout.write(c.choices[0]?.delta?.content ?? "");
```

## Ücret ve sınırlar
- Model kodlarını `GET /ai/models` ile alın; her modelin ücreti bir kredi katsayısıdır ve grubunuzun indirimiyle hesaplanır.
- Her yanıtın ücreti `X-Credits-Charged` ve `X-Credits-Balance` başlıklarındadır; bakiyeyi `GET /ai/balance` ile görün.
- Yalnızca metin desteklenir; istek başına en fazla 200 mesaj ve 400.000 karakter; dakikada 120 istek.

</div>
</details>


<a id="ai-models"></a>
<details>
<summary><code>GET</code> <b>Yapay zekâ modellerinin listesi</b> — <code>/ai/models</code></summary>

<div>

`GET /ai/models`

Anahtar yetkisi: `ai.read` · Sandbox: Hayır

Etkin modeller ve her birinin kredi katsayısı, OpenAI biçiminde.

OpenAI'daki `GET /v1/models` ile aynıdır; her modelde `id` (sohbette `model` alanı için model kodu), `object` ve `owned_by` bulunur ve kredi katsayısı kullanıcı grubunuzun indirimiyle hesaplanır. Sınır: dakikada 60 istek.

**Örnek yanıt**

```json
{
  "object": "list",
  "data": [
    {
      "id": "gpt-fast",
      "object": "model",
      "owned_by": "irnoti"
    }
  ]
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya gerekli kapsamı yok. |

</div>
</details>


<a id="ai-balance"></a>
<details>
<summary><code>GET</code> <b>Yapay zekâ kredi bakiyesi</b> — <code>/ai/balance</code></summary>

<div>

`GET /ai/balance`

Anahtar yetkisi: `ai.read` · Sandbox: Hayır

Kullanılabilir kredi, bloke kredi ve indiriminiz.

`balance` serbest kredi, `held` devam eden isteklerin bloke kredisi, `discountPercent` grubunuzun indirimi; `walletFallback` ise kredi bitince cüzdandan (riyal) kesilip kesilmeyeceğini gösterir. Sayısal değerler dize olarak döner.

**Örnek yanıt**

```json
{
  "balance": "120000",
  "held": "0",
  "discountPercent": 10,
  "walletFallback": true
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya gerekli kapsamı yok. |

</div>
</details>


<a id="ai-chat"></a>
<details>
<summary><code>POST</code> <b>Modelle sohbet (Chat Completions)</b> — <code>/ai/chat/completions</code></summary>

<div>

`POST /ai/chat/completions`

Anahtar yetkisi: `ai.chat` · Sandbox: Hayır

Normal veya akışlı (SSE) yanıtlı, OpenAI uyumlu sohbet isteği.

OpenAI uyumlu herhangi bir SDK'yı yalnızca `base_url` değerini `https://api.irnoti.com/v1/ai` yapıp `irn_…` anahtarını vererek kullanın. `stream: true` ile yanıt server-sent events olarak gelir ve `data: [DONE]` ile biter. Ücret kullanıcının yapay zekâ kredisinden düşülür ve `X-Credits-Charged`, `X-Credits-Balance`, `X-Wallet-Rial-Charged` başlıklarında ve yanıttaki `irnoti` bloğunda belirtilir. Görsel henüz desteklenmiyor; `content` bir dize veya `{type:"text"}` parçalarının listesidir. En fazla 200 mesaj ve 400.000 karakter; sınır dakikada 120 istektir.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `model` | body | `string` | Hayır | `GET /ai/models` yanıtındaki model kodu (en fazla 60 karakter). Göndermezseniz platformun varsayılan modeli kullanılır ve adı yanıttaki `model` alanında döner. |
| `messages` | body | `{role, content}[]` | Evet | Mesajlar; `role` değeri `system`, `user`, `assistant` olur. |
| `max_tokens` | body | `integer` | Hayır | Çıktı token sınırı (1 ile 200.000 arası). |
| `temperature` | body | `number` | Hayır | Yaratıcılık, 0 ile 2 arası. |
| `top_p` | body | `number` | Hayır | Çekirdek olasılık örneklemesi (nucleus sampling), 0'dan büyük ve en fazla 1. |
| `stop` | body | `string \| string[]` | Hayır | En fazla 4 durdurma dizesi. |
| `stream` | body | `boolean` | Hayır | Akışlı SSE yanıtı. |

**Örnek istek**

```json
{
  "model": "gpt-fast",
  "messages": [
    {
      "role": "system",
      "content": "به فارسی کوتاه پاسخ بده."
    },
    {
      "role": "user",
      "content": "سلام!"
    }
  ],
  "max_tokens": 200
}
```

**Örnek yanıt**

```json
{
  "id": "chatcmpl-5521",
  "object": "chat.completion",
  "created": 1767000000,
  "model": "gpt-fast",
  "choices": [
    {
      "index": 0,
      "message": {
        "role": "assistant",
        "content": "سلام! چطور کمکتان کنم؟"
      },
      "finish_reason": "stop"
    }
  ],
  "usage": {
    "prompt_tokens": 24,
    "completion_tokens": 9,
    "total_tokens": 33
  },
  "irnoti": {
    "credits_charged": "33",
    "wallet_rial_charged": "0",
    "credits_balance": "119967"
  }
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 400 | `validation_error` | Geçersiz girdi veya gereğinden uzun metin. |
| 401 | `unauthorized` | API anahtarı geçersiz veya gerekli kapsamı yok. |
| 402 | `insufficient_credit` | Yapay zekâ kredisi (ve etkinse cüzdan) yetersiz. |
| 429 | `rate_limited` | İstek sayısı izin verilen sınırı aştı. |

</div>
</details>


<a id="ai-images"></a>
<details>
<summary><code>POST</code> <b>Görsel oluşturma</b> — <code>/ai/images/generations</code></summary>

<div>

`POST /ai/images/generations`

Anahtar yetkisi: `ai.image` · Sandbox: Hayır

Metinden görsel oluşturma, OpenAI uyumlu.

Görseller her zaman `data[].b64_json` içinde base64 olarak döner (bağlantı değil). İstek başına en fazla 4 görsel. İzin verilen boyutlar: `256x256`, `512x512`, `1024x1024`, `1024x1536`, `1536x1024`, `1024x1792`, `1792x1024`; model boyutu kabul etmezse hata alırsınız. Ücret yapay zekâ kredisinden, görsel başına kesilir. Yanıtta `X-Credits-Charged`, `X-Credits-Balance` ve `X-Wallet-Rial-Charged` başlıkları tüketimi gösterir ve `irnoti` bloğu aynı değerleri gövdede içerir. Sınır: dakikada 30 istek.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `prompt` | body | `string` | Evet | Görsel açıklaması (en fazla 4000 karakter). |
| `model` | body | `string` | Hayır | Model kodu (yalnızca grubunuzun seçim izni varsa). |
| `n` | body | `integer` | Hayır | Görsel sayısı (1 ile 4, varsayılan 1). |
| `size` | body | `string` | Hayır | Boyut; varsayılan `1024x1024`. |

**Örnek istek**

```json
{
  "prompt": "گربه‌ای فضانورد روی ماه",
  "n": 1,
  "size": "1024x1024"
}
```

**Örnek yanıt**

```json
{
  "created": 1790000000,
  "data": [
    {
      "b64_json": "iVBORw0KGgo…"
    }
  ],
  "irnoti": {
    "model": "img-1",
    "credits_charged": "40",
    "wallet_rial_charged": "0",
    "credits_balance": "960"
  }
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 400 | `validation_error` | Girdi geçersiz (ayrıntılar yanıtta). |
| 402 | `insufficient_credit` | Yapay zekâ kredisi yetersiz. |
| 429 | `rate_limited` | İstek sayısı izin verilen sınırı aştı; `Retry-After` süresinden sonra tekrar deneyin. |

</div>
</details>


<a id="ai-embeddings"></a>
<details>
<summary><code>POST</code> <b>Anlamsal vektör (Embedding)</b> — <code>/ai/embeddings</code></summary>

<div>

`POST /ai/embeddings`

Anahtar yetkisi: `ai.embed` · Sandbox: Hayır

Metni vektöre dönüştürme, OpenAI uyumlu.

`input`, bir dize veya en fazla 96 dizelik bir dizidir (her biri en fazla 32.000 karakter). Vektörler her zaman sayısal float değerlerdir. Ücret girdi tokenlarına göredir. Yanıtta `X-Credits-Charged`, `X-Credits-Balance` ve `X-Wallet-Rial-Charged` başlıkları tüketimi gösterir ve `irnoti` bloğu aynı değerleri gövdede içerir. Sınır: dakikada 120 istek.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `input` | body | `string \| string[]` | Evet | Metin(ler). |
| `model` | body | `string` | Hayır | Model kodu. |
| `encoding_format` | body | `string` | Hayır | Yalnızca `float`. |

**Örnek istek**

```json
{
  "input": [
    "سلام دنیا"
  ]
}
```

**Örnek yanıt**

```json
{
  "object": "list",
  "model": "emb-1",
  "data": [
    {
      "object": "embedding",
      "index": 0,
      "embedding": [
        0.012,
        -0.034
      ]
    }
  ],
  "usage": {
    "prompt_tokens": 4,
    "total_tokens": 4
  },
  "irnoti": {
    "credits_charged": "1",
    "wallet_rial_charged": "0",
    "credits_balance": "999"
  }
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


<a id="ai-moderations"></a>
<details>
<summary><code>POST</code> <b>İçerik denetimi (Moderation)</b> — <code>/ai/moderations</code></summary>

<div>

`POST /ai/moderations`

Anahtar yetkisi: `ai.moderate` · Sandbox: Hayır

Uygunsuz içerik tespiti, OpenAI uyumlu.

`input`, bir dize veya en fazla 32 dizelik bir dizidir. Sonuç modelden aynen gelir. Ücret istek başınadır. Yanıtta `X-Credits-Charged`, `X-Credits-Balance` ve `X-Wallet-Rial-Charged` başlıkları tüketimi gösterir ve `irnoti` bloğu aynı değerleri gövdede içerir. Sınır: dakikada 120 istek.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `input` | body | `string \| string[]` | Evet | Metin(ler). |
| `model` | body | `string` | Hayır | Model kodu. |

**Örnek istek**

```json
{
  "input": "متن نمونه"
}
```

**Örnek yanıt**

```json
{
  "id": "modr-77",
  "model": "mod-1",
  "results": [
    {
      "flagged": false,
      "categories": {},
      "category_scores": {}
    }
  ],
  "irnoti": {
    "credits_charged": "1",
    "wallet_rial_charged": "0",
    "credits_balance": "998"
  }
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


<a id="ai-transcriptions"></a>
<details>
<summary><code>POST</code> <b>Konuşmadan metne</b> — <code>/ai/audio/transcriptions</code></summary>

<div>

`POST /ai/audio/transcriptions`

Anahtar yetkisi: `ai.stt` · Sandbox: Hayır

Ses dosyasının yazıya dökülmesi, OpenAI uyumlu.

`file` alanlı `multipart/form-data` isteği (mp3, mp4, m4a, mpeg, mpga, wav, webm, ogg, oga, flac; en fazla 25 MB). Ücret, başlanan her megabayt başınadır. `response_format=text` ile yalnızca düz metin döner. Yanıtta `X-Credits-Charged`, `X-Credits-Balance` ve `X-Wallet-Rial-Charged` başlıkları tüketimi gösterir ve `irnoti` bloğu aynı değerleri gövdede içerir. Sınır: dakikada 30 istek.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `file` | body | `file` | Evet | Ses dosyası. |
| `model` | body | `string` | Hayır | Model kodu. |
| `language` | body | `string` | Hayır | `fa` gibi ISO dil kodu. |
| `prompt` | body | `string` | Hayır | Yönlendirme metni (en fazla 1000 karakter). |
| `response_format` | body | `string` | Hayır | `json` (varsayılan) veya `text`. |

**Örnek yanıt**

```json
{
  "text": "سلام، این یک آزمایش است.",
  "language": "fa",
  "duration": 4.2,
  "irnoti": {
    "model": "stt-1",
    "credits_charged": "2",
    "wallet_rial_charged": "0",
    "credits_balance": "996"
  }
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


<a id="ai-decisions"></a>
<details>
<summary><code>POST</code> <b>Karar verme (türü belirli soru)</b> — <code>/ai/decisions</code></summary>

<div>

`POST /ai/decisions`

Anahtar yetkisi: `ai.decide` · Sandbox: Hayır

Bir `state` hakkındaki birkaç soruyu olasılıkla yanıtlar; üretilmiş metin yoktur.

Her soru üç türden biridir: `noul` (evet/hayır), `choice` (birkaç seçenek arasından seçim) ve `score` (birkaç basamaklı puanlama). `state` metin, nesne veya liste olabilir. İstek başına en fazla 20 soru ve en fazla 60.000 karakter. İstek yapısı OpenRouter hizmetinin Decisions API'si gibidir. Ücret yapay zekâ kredisinden, girdi token'ı esas alınarak düşülür. Yanıtta `X-Credits-Charged`, `X-Credits-Balance` ve `X-Wallet-Rial-Charged` başlıkları tüketimi gösterir; `irnoti` bloğu da aynı değerleri gövdede taşır. Sınır: dakikada 120 istek.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `state` | body | `string \| object \| array` | Evet | Hakkında soru sorulan konu. |
| `questions` | body | `object` | Evet | Kimlik (İngilizce harf/rakam, en fazla 40 karakter) ← soru; her soru: `type`, `instructions` ve `criteria`. |
| `model` | body | `string` | Hayır | Model kodu (yalnızca grubunuzun seçim izni varsa). |

**Örnek istek**

```json
{
  "state": {
    "review": "ارسال سریع بود ولی بسته‌بندی خراب رسید"
  },
  "questions": {
    "negative": {
      "type": "noul",
      "instructions": "آیا نظر منفی است؟"
    },
    "topic": {
      "type": "choice",
      "instructions": "موضوع اصلی؟",
      "criteria": {
        "shipping": "ارسال",
        "packaging": "بسته‌بندی"
      }
    }
  }
}
```

**Örnek yanıt**

```json
{
  "model": "dec-1",
  "answers": {
    "negative": {
      "true": 0.62,
      "false": 0.38
    },
    "topic": {
      "shipping": 0.3,
      "packaging": 0.7
    }
  },
  "usage": {
    "input_tokens": 120
  },
  "irnoti": {
    "credits_charged": "20",
    "wallet_rial_charged": "0",
    "credits_balance": "980"
  }
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 400 | `validation_error` | Girdi geçersiz (ayrıntılar yanıtta). |
| 402 | `insufficient_credit` | Yapay zekâ kredisi yetersiz. |
| 429 | `rate_limited` | İstek sayısı izin verilen sınırı aştı; `Retry-After` süresinden sonra tekrar deneyin. |

</div>
</details>


<a id="ai-rerank"></a>
<details>
<summary><code>POST</code> <b>İlgiye göre sıralama (Rerank)</b> — <code>/ai/rerank</code></summary>

<div>

`POST /ai/rerank`

Anahtar yetkisi: `ai.rerank` · Sandbox: Hayır

Belgeleri bir sorguyla ilgisine göre sıralar (Cohere tarzı).

`results[].index`, belgenin istekteki `documents` dizisindeki konumunu gösterir; `relevance_score` ise puanıdır. En fazla 100 belge ve belge başına en fazla 8000 karakter. İstek başına ücret, belge sayısından bağımsız olarak sabittir. Yanıtta `X-Credits-Charged`, `X-Credits-Balance` ve `X-Wallet-Rial-Charged` başlıkları tüketimi gösterir; `irnoti` bloğu da aynı değerleri gövdede taşır. Sınır: dakikada 60 istek.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `query` | body | `string` | Evet | Sorgu (en fazla 2000 karakter). |
| `documents` | body | `string[]` | Evet | Belgeler (1 ile 100 öğe arası). |
| `top_n` | body | `integer` | Hayır | Yalnızca en iyi n sonuç; varsayılan olarak tümü. |
| `model` | body | `string` | Hayır | Model kodu (yalnızca grubunuzun seçim izni varsa). |

**Örnek istek**

```json
{
  "query": "ارسال پیامک تبلیغاتی",
  "documents": [
    "قیمت پیامک تبلیغاتی",
    "دستور پخت قورمه‌سبزی",
    "راهنمای خط خدماتی"
  ],
  "top_n": 2
}
```

**Örnek yanıt**

```json
{
  "model": "rank-1",
  "results": [
    {
      "index": 0,
      "relevance_score": 0.93
    },
    {
      "index": 2,
      "relevance_score": 0.41
    }
  ],
  "irnoti": {
    "credits_charged": "20",
    "wallet_rial_charged": "0",
    "credits_balance": "980"
  }
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 400 | `validation_error` | Girdi geçersiz (ayrıntılar yanıtta). |
| 402 | `insufficient_credit` | Yapay zekâ kredisi yetersiz. |
| 429 | `rate_limited` | İstek sayısı izin verilen sınırı aştı; `Retry-After` süresinden sonra tekrar deneyin. |

</div>
</details>


<a id="ai-audio"></a>
<details>
<summary><code>POST</code> <b>Müzik ve ses efekti üretme</b> — <code>/ai/audio/generations</code></summary>

<div>

`POST /ai/audio/generations`

Anahtar yetkisi: `ai.audio` · Sandbox: Hayır

Metinden müzik veya ses efekti üretir.

Ses dosyası `data[0].b64_json` içinde base64 olarak, türü ise `data[0].mime` içinde döner (bağlantı olarak değil). 300 saniyeye kadar verilebilen `durationSec` model için yalnızca yol göstericidir; birçok model süreyi kendisi belirler. İstek başına ücret sabittir. Yanıtta `X-Credits-Charged`, `X-Credits-Balance` ve `X-Wallet-Rial-Charged` başlıkları tüketimi gösterir; `irnoti` bloğu da aynı değerleri gövdede taşır. Sınır: dakikada 20 istek.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `prompt` | body | `string` | Evet | Sesin açıklaması (en fazla 2000 karakter). |
| `durationSec` | body | `integer` | Hayır | Saniye cinsinden yaklaşık süre (1 ile 300 arası, varsayılan 10). |
| `model` | body | `string` | Hayır | Model kodu (yalnızca grubunuzun seçim izni varsa). |

**Örnek istek**

```json
{
  "prompt": "پیانوی آرام و ملایم",
  "durationSec": 10
}
```

**Örnek yanıt**

```json
{
  "created": 1790000000,
  "data": [
    {
      "b64_json": "UklGRiQ…",
      "mime": "audio/mpeg"
    }
  ],
  "irnoti": {
    "credits_charged": "20",
    "wallet_rial_charged": "0",
    "credits_balance": "980",
    "model": "aud-1"
  }
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 400 | `validation_error` | Girdi geçersiz (ayrıntılar yanıtta). |
| 402 | `insufficient_credit` | Yapay zekâ kredisi yetersiz. |
| 429 | `rate_limited` | İstek sayısı izin verilen sınırı aştı; `Retry-After` süresinden sonra tekrar deneyin. |

</div>
</details>
