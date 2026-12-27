# هوش مصنوعی (سازگار با OpenAI)

[← همهٔ دسته‌ها](README.md) · **فارسی** · [English](../en/ai.md) · [العربية](../ar/ai.md) · [Türkçe](../tr/ai.md) · [Русский](../ru/ai.md)

<div dir="rtl">

روی هر مورد بزنید تا باز شود.

</div>

<a id="ai-quickstart"></a>
<details>
<summary>📘 <b>شروع سریع هوش مصنوعی با SDK اوپن‌ای‌آی</b></summary>

<div dir="rtl">

API هوش مصنوعی آی‌آر‌نوتی با OpenAI سازگار است؛ هر کتابخانه‌ای که با OpenAI کار می‌کند فقط با تغییر آدرس و کلید کار می‌کند.

## ۱. اعتبار و کلید
در پنل از «هوش مصنوعی» اعتبار بخرید و در «کلیدهای API» کلیدی با دامنه‌های `ai.chat` و `ai.read` بسازید. اگر اعتبار تمام شود، در صورت فعال‌بودن «برداشت از کیف پول» هزینه از کیف پول کسر می‌شود؛ وگرنه خطای ۴۰۲ می‌گیرید.

## ۲. cURL
```bash
curl https://api.irnoti.com/v1/ai/chat/completions \
  -H "Authorization: Bearer $API_KEY" -H "Content-Type: application/json" \
  -d '{"model":"gpt-fast","messages":[{"role":"user","content":"سلام!"}]}'
```

## ۳. Python
```python
from openai import OpenAI
client = OpenAI(base_url="https://api.irnoti.com/v1/ai", api_key="irn_...")
r = client.chat.completions.create(model="gpt-fast", messages=[{"role": "user", "content": "سلام!"}])
print(r.choices[0].message.content)
```

## ۴. Node.js و جریان (stream)
```js
import OpenAI from "openai";
const client = new OpenAI({ baseURL: "https://api.irnoti.com/v1/ai", apiKey: process.env.API_KEY });
const stream = await client.chat.completions.create({ model: "gpt-fast", messages: [{ role: "user", content: "سلام!" }], stream: true });
for await (const c of stream) process.stdout.write(c.choices[0]?.delta?.content ?? "");
```

## هزینه و محدودیت
- کد مدل‌ها را از `GET /ai/models` بگیرید؛ هزینه هر مدل ضریبی از اعتبار است و با تخفیف گروه شما محاسبه می‌شود.
- هزینه هر پاسخ در هدرهای `X-Credits-Charged` و `X-Credits-Balance` است؛ موجودی را با `GET /ai/balance` ببینید.
- فقط متن پشتیبانی می‌شود؛ حداکثر ۲۰۰ پیام و ۴۰۰٬۰۰۰ نویسه در هر درخواست؛ ۱۲۰ درخواست در دقیقه.

</div>
</details>


<a id="ai-models"></a>
<details>
<summary><code>GET</code> <b>فهرست مدل‌های هوش مصنوعی</b> — <code>/ai/models</code></summary>

<div dir="rtl">

`GET /ai/models`

دامنهٔ کلید: `ai.read` · سندباکس: خیر

مدل‌های فعال و ضریب اعتبار هر کدام، به قالب OpenAI.

همان `GET /v1/models` در OpenAI است؛ هر مدل `id` (کد مدل برای فیلد `model` در چت)، `object` و `owned_by` دارد و ضریب اعتبار با تخفیف گروه کاربری شما محاسبه می‌شود. سقف ۶۰ درخواست در دقیقه.

**نمونهٔ پاسخ**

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

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا بدون دامنه لازم. |

</div>
</details>


<a id="ai-balance"></a>
<details>
<summary><code>GET</code> <b>موجودی اعتبار هوش مصنوعی</b> — <code>/ai/balance</code></summary>

<div dir="rtl">

`GET /ai/balance`

دامنهٔ کلید: `ai.read` · سندباکس: خیر

اعتبار قابل‌مصرف، اعتبار رزروشده و تخفیف شما.

`balance` اعتبار آزاد، `held` اعتبار رزروشده درخواست‌های در جریان، `discountPercent` تخفیف گروه شما و `walletFallback` نشان می‌دهد وقتی اعتبار تمام شود از کیف پول (ریال) کسر شود یا نه. مقادیر عددی به‌صورت رشته برمی‌گردند.

**نمونهٔ پاسخ**

```json
{
  "balance": "120000",
  "held": "0",
  "discountPercent": 10,
  "walletFallback": true
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا بدون دامنه لازم. |

</div>
</details>


<a id="ai-chat"></a>
<details>
<summary><code>POST</code> <b>گفتگو با مدل (Chat Completions)</b> — <code>/ai/chat/completions</code></summary>

<div dir="rtl">

`POST /ai/chat/completions`

دامنهٔ کلید: `ai.chat` · سندباکس: خیر

درخواست چت سازگار با OpenAI، با پاسخ عادی یا جریانی (SSE).

هر SDK سازگار با OpenAI را فقط با تغییر `base_url` به `https://api.irnoti.com/v1/ai` و کلید `irn_…` به‌کار بگیرید. با `stream: true` پاسخ به‌صورت server-sent events می‌رسد و با `data: [DONE]` پایان می‌یابد. هزینه از اعتبار هوش مصنوعی کاربر کسر می‌شود و در هدرهای `X-Credits-Charged`، `X-Credits-Balance` و `X-Wallet-Rial-Charged` و بلاک `irnoti` پاسخ آمده است. تصویر هنوز پشتیبانی نمی‌شود؛ `content` رشته یا فهرست بخش‌های `{type:"text"}` است. حداکثر ۲۰۰ پیام و ۴۰۰٬۰۰۰ نویسه؛ سقف ۱۲۰ درخواست در دقیقه.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `model` | body | `string` | خیر | کد مدل از `GET /ai/models` (حداکثر ۶۰ نویسه). اگر نفرستید، مدل پیش‌فرض پلتفرم استفاده می‌شود و نام آن در `model` پاسخ می‌آید. |
| `messages` | body | `{role, content}[]` | بله | پیام‌ها؛ `role` یکی از `system`، `user`، `assistant`. |
| `max_tokens` | body | `integer` | خیر | سقف توکن خروجی (۱ تا ۲۰۰٬۰۰۰). |
| `temperature` | body | `number` | خیر | خلاقیت، ۰ تا ۲. |
| `top_p` | body | `number` | خیر | نمونه‌گیری هسته احتمال، بیشتر از ۰ و حداکثر ۱. |
| `stop` | body | `string \| string[]` | خیر | تا ۴ رشته توقف. |
| `stream` | body | `boolean` | خیر | پاسخ جریانی SSE. |

**نمونهٔ درخواست**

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

**نمونهٔ پاسخ**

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

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 400 | `validation_error` | ورودی نامعتبر یا متن بیش از حد طولانی. |
| 401 | `unauthorized` | کلید API نامعتبر یا بدون دامنه لازم. |
| 402 | `insufficient_credit` | اعتبار هوش مصنوعی (و در صورت فعال‌بودن، کیف پول) کافی نیست. |
| 429 | `rate_limited` | تعداد درخواست از سقف مجاز بیشتر است. |

</div>
</details>


<a id="ai-images"></a>
<details>
<summary><code>POST</code> <b>ساخت تصویر</b> — <code>/ai/images/generations</code></summary>

<div dir="rtl">

`POST /ai/images/generations`

دامنهٔ کلید: `ai.image` · سندباکس: خیر

ساخت تصویر از متن، سازگار با OpenAI.

تصویرها همیشه به‌صورت base64 در `data[].b64_json` برمی‌گردند (نه لینک). تا ۴ تصویر در هر درخواست. اندازه‌های مجاز: `256x256`، `512x512`، `1024x1024`، `1024x1536`، `1536x1024`، `1024x1792`، `1792x1024`؛ اگر مدل اندازه را نپذیرد خطا می‌گیرید. هزینه به اعتبار هوش مصنوعی و به‌ازای هر تصویر است. در پاسخ، هدرهای `X-Credits-Charged`، `X-Credits-Balance` و `X-Wallet-Rial-Charged` مصرف را نشان می‌دهد و بلوک `irnoti` همان مقادیر را در بدنه دارد. سقف ۳۰ درخواست در دقیقه.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `prompt` | body | `string` | بله | توضیح تصویر (حداکثر ۴۰۰۰ نویسه). |
| `model` | body | `string` | خیر | کد مدل (فقط اگر گروه شما اجازه انتخاب دارد). |
| `n` | body | `integer` | خیر | تعداد تصویر (۱ تا ۴، پیش‌فرض ۱). |
| `size` | body | `string` | خیر | اندازه؛ پیش‌فرض `1024x1024`. |

**نمونهٔ درخواست**

```json
{
  "prompt": "گربه‌ای فضانورد روی ماه",
  "n": 1,
  "size": "1024x1024"
}
```

**نمونهٔ پاسخ**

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

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 400 | `validation_error` | ورودی نامعتبر است (جزئیات در پاسخ). |
| 402 | `insufficient_credit` | اعتبار هوش مصنوعی کافی نیست. |
| 429 | `rate_limited` | تعداد درخواست از سقف مجاز بیشتر شد؛ پس از زمان `Retry-After` دوباره تلاش کنید. |

</div>
</details>


<a id="ai-embeddings"></a>
<details>
<summary><code>POST</code> <b>بردار معنایی (Embedding)</b> — <code>/ai/embeddings</code></summary>

<div dir="rtl">

`POST /ai/embeddings`

دامنهٔ کلید: `ai.embed` · سندباکس: خیر

تبدیل متن به بردار، سازگار با OpenAI.

`input` رشته یا آرایه‌ای تا ۹۶ رشته (هر کدام تا ۳۲٬۰۰۰ نویسه). بردارها همیشه عددیِ float هستند. هزینه بر اساس توکن ورودی است. در پاسخ، هدرهای `X-Credits-Charged`، `X-Credits-Balance` و `X-Wallet-Rial-Charged` مصرف را نشان می‌دهد و بلوک `irnoti` همان مقادیر را در بدنه دارد. سقف ۱۲۰ درخواست در دقیقه.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `input` | body | `string \| string[]` | بله | متن(ها). |
| `model` | body | `string` | خیر | کد مدل. |
| `encoding_format` | body | `string` | خیر | فقط `float`. |

**نمونهٔ درخواست**

```json
{
  "input": [
    "سلام دنیا"
  ]
}
```

**نمونهٔ پاسخ**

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

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 400 | `validation_error` | ورودی نامعتبر است (جزئیات در پاسخ). |
| 429 | `rate_limited` | تعداد درخواست از سقف مجاز بیشتر شد؛ پس از زمان `Retry-After` دوباره تلاش کنید. |

</div>
</details>


<a id="ai-moderations"></a>
<details>
<summary><code>POST</code> <b>پایش محتوا (Moderation)</b> — <code>/ai/moderations</code></summary>

<div dir="rtl">

`POST /ai/moderations`

دامنهٔ کلید: `ai.moderate` · سندباکس: خیر

تشخیص محتوای نامناسب، سازگار با OpenAI.

`input` رشته یا آرایه‌ای تا ۳۲ رشته. نتیجه عیناً از مدل می‌آید. هزینه به‌ازای هر درخواست است. در پاسخ، هدرهای `X-Credits-Charged`، `X-Credits-Balance` و `X-Wallet-Rial-Charged` مصرف را نشان می‌دهد و بلوک `irnoti` همان مقادیر را در بدنه دارد. سقف ۱۲۰ درخواست در دقیقه.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `input` | body | `string \| string[]` | بله | متن(ها). |
| `model` | body | `string` | خیر | کد مدل. |

**نمونهٔ درخواست**

```json
{
  "input": "متن نمونه"
}
```

**نمونهٔ پاسخ**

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

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 400 | `validation_error` | ورودی نامعتبر است (جزئیات در پاسخ). |
| 429 | `rate_limited` | تعداد درخواست از سقف مجاز بیشتر شد؛ پس از زمان `Retry-After` دوباره تلاش کنید. |

</div>
</details>


<a id="ai-transcriptions"></a>
<details>
<summary><code>POST</code> <b>تبدیل گفتار به متن</b> — <code>/ai/audio/transcriptions</code></summary>

<div dir="rtl">

`POST /ai/audio/transcriptions`

دامنهٔ کلید: `ai.stt` · سندباکس: خیر

رونویسی فایل صوتی، سازگار با OpenAI.

درخواست `multipart/form-data` با فیلد `file` (mp3، mp4، m4a، mpeg، mpga، wav، webm، ogg، oga، flac؛ حداکثر ۲۵ مگابایت). هزینه به‌ازای هر مگابایتِ آغازشده است. با `response_format=text` فقط متن ساده برمی‌گردد. در پاسخ، هدرهای `X-Credits-Charged`، `X-Credits-Balance` و `X-Wallet-Rial-Charged` مصرف را نشان می‌دهد و بلوک `irnoti` همان مقادیر را در بدنه دارد. سقف ۳۰ درخواست در دقیقه.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `file` | body | `file` | بله | فایل صوتی. |
| `model` | body | `string` | خیر | کد مدل. |
| `language` | body | `string` | خیر | کد زبان ISO مثل `fa`. |
| `prompt` | body | `string` | خیر | راهنمای متنی (حداکثر ۱۰۰۰ نویسه). |
| `response_format` | body | `string` | خیر | `json` (پیش‌فرض) یا `text`. |

**نمونهٔ پاسخ**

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

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 400 | `validation_error` | ورودی نامعتبر است (جزئیات در پاسخ). |
| 429 | `rate_limited` | تعداد درخواست از سقف مجاز بیشتر شد؛ پس از زمان `Retry-After` دوباره تلاش کنید. |

</div>
</details>


<a id="ai-decisions"></a>
<details>
<summary><code>POST</code> <b>تصمیم‌گیری (پرسش نوع‌دار)</b> — <code>/ai/decisions</code></summary>

<div dir="rtl">

`POST /ai/decisions`

دامنهٔ کلید: `ai.decide` · سندباکس: خیر

به چند پرسش درباره یک `state` با احتمال جواب می‌دهد؛ بدون متن تولیدی.

هر پرسش یکی از سه نوع است: `noul` (بله/خیر)، `choice` (انتخاب از چند گزینه) و `score` (امتیاز روی چند پله). `state` متن، شیء یا فهرست است. تا ۲۰ پرسش و حداکثر ۶۰٬۰۰۰ نویسه در هر درخواست. ساختار درخواست مثل Decisions API سرویس OpenRouter است. هزینه به اعتبار هوش مصنوعی و بر پایه توکن ورودی است. در پاسخ، هدرهای `X-Credits-Charged`، `X-Credits-Balance` و `X-Wallet-Rial-Charged` مصرف را نشان می‌دهد و بلوک `irnoti` همان مقادیر را در بدنه دارد. سقف ۱۲۰ درخواست در دقیقه.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `state` | body | `string \| object \| array` | بله | موضوعی که درباره آن پرسیده می‌شود. |
| `questions` | body | `object` | بله | شناسه (حروف انگلیسی/عدد، حداکثر ۴۰ نویسه) ← پرسش؛ هر پرسش: `type`، `instructions` و `criteria`. |
| `model` | body | `string` | خیر | کد مدل (فقط اگر گروه شما اجازه انتخاب دارد). |

**نمونهٔ درخواست**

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

**نمونهٔ پاسخ**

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

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 400 | `validation_error` | ورودی نامعتبر است (جزئیات در پاسخ). |
| 402 | `insufficient_credit` | اعتبار هوش مصنوعی کافی نیست. |
| 429 | `rate_limited` | تعداد درخواست از سقف مجاز بیشتر شد؛ پس از زمان `Retry-After` دوباره تلاش کنید. |

</div>
</details>


<a id="ai-rerank"></a>
<details>
<summary><code>POST</code> <b>مرتب‌سازی بر اساس ربط (Rerank)</b> — <code>/ai/rerank</code></summary>

<div dir="rtl">

`POST /ai/rerank`

دامنهٔ کلید: `ai.rerank` · سندباکس: خیر

اسناد را بر اساس ربط به یک پرسش مرتب می‌کند (سبک Cohere).

`results[].index` به جایگاه سند در آرایه `documents` درخواست اشاره می‌کند و `relevance_score` امتیاز آن است. تا ۱۰۰ سند و هر سند حداکثر ۸۰۰۰ نویسه. هزینه برای هر درخواست ثابت است، فارغ از تعداد سند. در پاسخ، هدرهای `X-Credits-Charged`، `X-Credits-Balance` و `X-Wallet-Rial-Charged` مصرف را نشان می‌دهد و بلوک `irnoti` همان مقادیر را در بدنه دارد. سقف ۶۰ درخواست در دقیقه.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `query` | body | `string` | بله | پرسش (حداکثر ۲۰۰۰ نویسه). |
| `documents` | body | `string[]` | بله | اسناد (۱ تا ۱۰۰ مورد). |
| `top_n` | body | `integer` | خیر | فقط n نتیجه برتر؛ پیش‌فرض همه. |
| `model` | body | `string` | خیر | کد مدل (فقط اگر گروه شما اجازه انتخاب دارد). |

**نمونهٔ درخواست**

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

**نمونهٔ پاسخ**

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

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 400 | `validation_error` | ورودی نامعتبر است (جزئیات در پاسخ). |
| 402 | `insufficient_credit` | اعتبار هوش مصنوعی کافی نیست. |
| 429 | `rate_limited` | تعداد درخواست از سقف مجاز بیشتر شد؛ پس از زمان `Retry-After` دوباره تلاش کنید. |

</div>
</details>


<a id="ai-audio"></a>
<details>
<summary><code>POST</code> <b>ساخت موسیقی و افکت صوتی</b> — <code>/ai/audio/generations</code></summary>

<div dir="rtl">

`POST /ai/audio/generations`

دامنهٔ کلید: `ai.audio` · سندباکس: خیر

از روی متن موسیقی یا افکت صوتی می‌سازد.

فایل صوتی به‌صورت base64 در `data[0].b64_json` و نوع آن در `data[0].mime` برمی‌گردد (نه لینک). `durationSec` تا ۳۰۰ ثانیه راهنمای مدل است و بسیاری از مدل‌ها طول را خودشان تعیین می‌کنند. هزینه برای هر درخواست ثابت است. در پاسخ، هدرهای `X-Credits-Charged`، `X-Credits-Balance` و `X-Wallet-Rial-Charged` مصرف را نشان می‌دهد و بلوک `irnoti` همان مقادیر را در بدنه دارد. سقف ۲۰ درخواست در دقیقه.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `prompt` | body | `string` | بله | توضیح صدا (حداکثر ۲۰۰۰ نویسه). |
| `durationSec` | body | `integer` | خیر | طول تقریبی به ثانیه (۱ تا ۳۰۰، پیش‌فرض ۱۰). |
| `model` | body | `string` | خیر | کد مدل (فقط اگر گروه شما اجازه انتخاب دارد). |

**نمونهٔ درخواست**

```json
{
  "prompt": "پیانوی آرام و ملایم",
  "durationSec": 10
}
```

**نمونهٔ پاسخ**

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

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 400 | `validation_error` | ورودی نامعتبر است (جزئیات در پاسخ). |
| 402 | `insufficient_credit` | اعتبار هوش مصنوعی کافی نیست. |
| 429 | `rate_limited` | تعداد درخواست از سقف مجاز بیشتر شد؛ پس از زمان `Retry-After` دوباره تلاش کنید. |

</div>
</details>
