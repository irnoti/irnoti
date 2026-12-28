# Artificial intelligence (OpenAI-compatible)

[← All categories](README.md) · [فارسی](../fa/ai.md) · **English** · [العربية](../ar/ai.md) · [Türkçe](../tr/ai.md) · [Русский](../ru/ai.md)

<div>

Click an item to open it.

</div>

<a id="ai-quickstart"></a>
<details>
<summary>📘 <b>AI quick start with the OpenAI SDK</b></summary>

<div>

The IRNoti AI API is OpenAI-compatible; any library that works with OpenAI works by changing only the address and key.

## 1. Credit and key
In the panel, buy credit under "Artificial intelligence", and under "API keys" create a key with the `ai.chat` and `ai.read` scopes. If credit runs out and "withdraw from wallet" is enabled, the cost is deducted from the wallet; otherwise you get a 402 error.

## 2. cURL
```bash
curl https://api.irnoti.com/v1/ai/chat/completions \
  -H "Authorization: Bearer $API_KEY" -H "Content-Type: application/json" \
  -d '{"model":"gpt-fast","messages":[{"role":"user","content":"Hello!"}]}'
```

## 3. Python
```python
from openai import OpenAI
client = OpenAI(base_url="https://api.irnoti.com/v1/ai", api_key="irn_...")
r = client.chat.completions.create(model="gpt-fast", messages=[{"role": "user", "content": "Hello!"}])
print(r.choices[0].message.content)
```

## 4. Node.js and streaming
```js
import OpenAI from "openai";
const client = new OpenAI({ baseURL: "https://api.irnoti.com/v1/ai", apiKey: process.env.API_KEY });
const stream = await client.chat.completions.create({ model: "gpt-fast", messages: [{ role: "user", content: "Hello!" }], stream: true });
for await (const c of stream) process.stdout.write(c.choices[0]?.delta?.content ?? "");
```

## Cost and limits
- Get model codes from `GET /ai/models`; the cost of each model is a credit multiplier and is calculated with your group discount.
- The cost of each response is in the `X-Credits-Charged` and `X-Credits-Balance` headers; see your balance with `GET /ai/balance`.
- Only text is supported; maximum 200 messages and 400,000 characters per request; 120 requests per minute.

</div>
</details>


<a id="ai-models"></a>
<details>
<summary><code>GET</code> <b>List AI models</b> — <code>/ai/models</code></summary>

<div>

`GET /ai/models`

Key scope: `ai.read` · Sandbox: No

Active models and each one's credit multiplier, in OpenAI format.

The same as OpenAI's `GET /v1/models`; each model has `id` (the model code for the `model` field in chat), `object` and `owned_by`, and the credit multiplier is calculated with your user group discount. Limit: 60 requests per minute.

**Example response**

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

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or lacks the required scope. |

</div>
</details>


<a id="ai-balance"></a>
<details>
<summary><code>GET</code> <b>AI credit balance</b> — <code>/ai/balance</code></summary>

<div>

`GET /ai/balance`

Key scope: `ai.read` · Sandbox: No

Spendable credit, reserved credit and your discount.

`balance` is free credit, `held` credit reserved by in-flight requests, `discountPercent` your group discount, and `walletFallback` indicates whether the wallet (rial) is charged when credit runs out. Numeric values are returned as strings.

**Example response**

```json
{
  "balance": "120000",
  "held": "0",
  "discountPercent": 10,
  "walletFallback": true
}
```

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or lacks the required scope. |

</div>
</details>


<a id="ai-chat"></a>
<details>
<summary><code>POST</code> <b>Chat with a model (Chat Completions)</b> — <code>/ai/chat/completions</code></summary>

<div>

`POST /ai/chat/completions`

Key scope: `ai.chat` · Sandbox: No

OpenAI-compatible chat request, with a regular or streaming (SSE) response.

Use any OpenAI-compatible SDK just by changing `base_url` to `https://api.irnoti.com/v1/ai` and using an `irn_…` key. With `stream: true` the response arrives as server-sent events and ends with `data: [DONE]`. The cost is deducted from the user's AI credit and is reported in the `X-Credits-Charged`, `X-Credits-Balance` and `X-Wallet-Rial-Charged` headers and in the `irnoti` block of the response. Images are not yet supported; `content` is a string or a list of `{type:"text"}` parts. Maximum 200 messages and 400,000 characters; limit 120 requests per minute.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `model` | body | `string` | No | Model code from `GET /ai/models` (maximum 60 characters). If omitted, the platform default model is used and its name is returned in the response `model` field. |
| `messages` | body | `{role, content}[]` | Yes | Messages; `role` is one of `system`, `user`, `assistant`. |
| `max_tokens` | body | `integer` | No | Output token limit (1 to 200,000). |
| `temperature` | body | `number` | No | Creativity, 0 to 2. |
| `top_p` | body | `number` | No | Nucleus (probability) sampling, greater than 0 and at most 1. |
| `stop` | body | `string \| string[]` | No | Up to 4 stop strings. |
| `stream` | body | `boolean` | No | SSE streaming response. |

**Example request**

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
      "content": "درود!"
    }
  ],
  "max_tokens": 200
}
```

**Example response**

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
        "content": "درود! چطور کمکتان کنم؟"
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

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 400 | `validation_error` | Invalid input or text too long. |
| 401 | `unauthorized` | The API key is invalid or lacks the required scope. |
| 402 | `insufficient_credit` | AI credit (and the wallet, if enabled) is not sufficient. |
| 429 | `rate_limited` | The number of requests exceeds the allowed limit. |

</div>
</details>


<a id="ai-images"></a>
<details>
<summary><code>POST</code> <b>Generate image</b> — <code>/ai/images/generations</code></summary>

<div>

`POST /ai/images/generations`

Key scope: `ai.image` · Sandbox: No

Generate an image from text, OpenAI-compatible.

Images are always returned as base64 in `data[].b64_json` (not as links). Up to 4 images per request. Allowed sizes: `256x256`, `512x512`, `1024x1024`, `1024x1536`, `1536x1024`, `1024x1792`, `1792x1024`; if the model does not accept the size you get an error. The cost is charged to AI credit, per image. In the response, the `X-Credits-Charged`, `X-Credits-Balance` and `X-Wallet-Rial-Charged` headers show usage, and the `irnoti` block carries the same values in the body. Limit: 30 requests per minute.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `prompt` | body | `string` | Yes | Image description (maximum 4000 characters). |
| `model` | body | `string` | No | Model code (only if your group is allowed to choose). |
| `n` | body | `integer` | No | Number of images (1 to 4, default 1). |
| `size` | body | `string` | No | Size; default `1024x1024`. |

**Example request**

```json
{
  "prompt": "گربه‌ای فضانورد روی ماه",
  "n": 1,
  "size": "1024x1024"
}
```

**Example response**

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

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 400 | `validation_error` | The input is invalid (details in the response). |
| 402 | `insufficient_credit` | Insufficient AI credit. |
| 429 | `rate_limited` | The number of requests exceeded the allowed limit; try again after the `Retry-After` time. |

</div>
</details>


<a id="ai-embeddings"></a>
<details>
<summary><code>POST</code> <b>Embeddings</b> — <code>/ai/embeddings</code></summary>

<div>

`POST /ai/embeddings`

Key scope: `ai.embed` · Sandbox: No

Convert text to vectors, OpenAI-compatible.

`input` is a string or an array of up to 96 strings (each up to 32,000 characters). Vectors are always float numbers. The cost is based on input tokens. In the response, the `X-Credits-Charged`, `X-Credits-Balance` and `X-Wallet-Rial-Charged` headers show usage, and the `irnoti` block carries the same values in the body. Limit: 120 requests per minute.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `input` | body | `string \| string[]` | Yes | Text(s). |
| `model` | body | `string` | No | Model code. |
| `encoding_format` | body | `string` | No | Only `float`. |

**Example request**

```json
{
  "input": [
    "درود دنیا"
  ]
}
```

**Example response**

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

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 400 | `validation_error` | The input is invalid (details in the response). |
| 429 | `rate_limited` | The number of requests exceeded the allowed limit; try again after the `Retry-After` time. |

</div>
</details>


<a id="ai-moderations"></a>
<details>
<summary><code>POST</code> <b>Content moderation</b> — <code>/ai/moderations</code></summary>

<div>

`POST /ai/moderations`

Key scope: `ai.moderate` · Sandbox: No

Detect inappropriate content, OpenAI-compatible.

`input` is a string or an array of up to 32 strings. The result comes directly from the model. The cost is per request. In the response, the `X-Credits-Charged`, `X-Credits-Balance` and `X-Wallet-Rial-Charged` headers show usage, and the `irnoti` block carries the same values in the body. Limit: 120 requests per minute.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `input` | body | `string \| string[]` | Yes | Text(s). |
| `model` | body | `string` | No | Model code. |

**Example request**

```json
{
  "input": "متن نمونه"
}
```

**Example response**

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

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 400 | `validation_error` | The input is invalid (details in the response). |
| 429 | `rate_limited` | The number of requests exceeded the allowed limit; try again after the `Retry-After` time. |

</div>
</details>


<a id="ai-transcriptions"></a>
<details>
<summary><code>POST</code> <b>Speech-to-text</b> — <code>/ai/audio/transcriptions</code></summary>

<div>

`POST /ai/audio/transcriptions`

Key scope: `ai.stt` · Sandbox: No

Audio file transcription, OpenAI-compatible.

A `multipart/form-data` request with a `file` field (mp3, mp4, m4a, mpeg, mpga, wav, webm, ogg, oga, flac; maximum 25 MB). The cost is per started megabyte. With `response_format=text` only plain text is returned. In the response, the `X-Credits-Charged`, `X-Credits-Balance` and `X-Wallet-Rial-Charged` headers show usage, and the `irnoti` block carries the same values in the body. Limit: 30 requests per minute.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `file` | body | `file` | Yes | Audio file. |
| `model` | body | `string` | No | Model code. |
| `language` | body | `string` | No | ISO language code such as `fa`. |
| `prompt` | body | `string` | No | Text prompt (maximum 1000 characters). |
| `response_format` | body | `string` | No | `json` (default) or `text`. |

**Example response**

```json
{
  "text": "درود، این یک آزمایش است.",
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

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 400 | `validation_error` | The input is invalid (details in the response). |
| 429 | `rate_limited` | The number of requests exceeded the allowed limit; try again after the `Retry-After` time. |

</div>
</details>


<a id="ai-decisions"></a>
<details>
<summary><code>POST</code> <b>Decisions (typed questions)</b> — <code>/ai/decisions</code></summary>

<div>

`POST /ai/decisions`

Key scope: `ai.decide` · Sandbox: No

Answers several questions about a `state` with probabilities; no generated text.

Each question is one of three types: `noul` (yes/no), `choice` (pick from several options) and `score` (rating on several levels). `state` is text, an object or a list. Up to 20 questions and at most 60,000 characters per request. The request structure matches the OpenRouter Decisions API. It is charged from AI credit, based on input tokens. In the response, the `X-Credits-Charged`, `X-Credits-Balance` and `X-Wallet-Rial-Charged` headers show the usage, and the `irnoti` block carries the same values in the body. Limit 120 requests per minute.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `state` | body | `string \| object \| array` | Yes | The subject being asked about. |
| `questions` | body | `object` | Yes | ID (English letters/digits, at most 40 characters) → question; each question has: `type`, `instructions` and `criteria`. |
| `model` | body | `string` | No | Model code (only if your group is allowed to choose). |

**Example request**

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

**Example response**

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

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 400 | `validation_error` | The input is invalid (details in the response). |
| 402 | `insufficient_credit` | Insufficient AI credit. |
| 429 | `rate_limited` | The number of requests exceeded the allowed limit; try again after the `Retry-After` time. |

</div>
</details>


<a id="ai-rerank"></a>
<details>
<summary><code>POST</code> <b>Rerank by relevance</b> — <code>/ai/rerank</code></summary>

<div>

`POST /ai/rerank`

Key scope: `ai.rerank` · Sandbox: No

Sorts documents by their relevance to a query (Cohere style).

`results[].index` refers to the position of the document in the request's `documents` array, and `relevance_score` is its score. Up to 100 documents, each at most 8000 characters. The cost is fixed per request, regardless of the number of documents. In the response, the `X-Credits-Charged`, `X-Credits-Balance` and `X-Wallet-Rial-Charged` headers show the usage, and the `irnoti` block carries the same values in the body. Limit 60 requests per minute.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `query` | body | `string` | Yes | Query (at most 2000 characters). |
| `documents` | body | `string[]` | Yes | Documents (1 to 100 items). |
| `top_n` | body | `integer` | No | Only the top n results; all by default. |
| `model` | body | `string` | No | Model code (only if your group is allowed to choose). |

**Example request**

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

**Example response**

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

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 400 | `validation_error` | The input is invalid (details in the response). |
| 402 | `insufficient_credit` | Insufficient AI credit. |
| 429 | `rate_limited` | The number of requests exceeded the allowed limit; try again after the `Retry-After` time. |

</div>
</details>


<a id="ai-audio"></a>
<details>
<summary><code>POST</code> <b>Generate music and sound effects</b> — <code>/ai/audio/generations</code></summary>

<div>

`POST /ai/audio/generations`

Key scope: `ai.audio` · Sandbox: No

Creates music or sound effects from text.

The audio file is returned as base64 in `data[0].b64_json` and its type in `data[0].mime` (not as a link). `durationSec` up to 300 seconds is a hint to the model, and many models decide the length themselves. The cost is fixed per request. In the response, the `X-Credits-Charged`, `X-Credits-Balance` and `X-Wallet-Rial-Charged` headers show the usage, and the `irnoti` block carries the same values in the body. Limit 20 requests per minute.

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `prompt` | body | `string` | Yes | Description of the sound (at most 2000 characters). |
| `durationSec` | body | `integer` | No | Approximate length in seconds (1 to 300, default 10). |
| `model` | body | `string` | No | Model code (only if your group is allowed to choose). |

**Example request**

```json
{
  "prompt": "پیانوی آرام و ملایم",
  "durationSec": 10
}
```

**Example response**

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

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |
| 400 | `validation_error` | The input is invalid (details in the response). |
| 402 | `insufficient_credit` | Insufficient AI credit. |
| 429 | `rate_limited` | The number of requests exceeded the allowed limit; try again after the `Retry-After` time. |

</div>
</details>
