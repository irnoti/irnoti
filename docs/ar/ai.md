# الذكاء الاصطناعي (متوافق مع OpenAI)

[← جميع الفئات](README.md) · [فارسی](../fa/ai.md) · [English](../en/ai.md) · **العربية** · [Türkçe](../tr/ai.md) · [Русский](../ru/ai.md)

<div dir="rtl">

انقر على أي عنصر لفتحه.

</div>

<a id="ai-quickstart"></a>
<details>
<summary>📘 <b>بداية سريعة للذكاء الاصطناعي باستخدام SDK الخاص بـ OpenAI</b></summary>

<div dir="rtl">

واجهة API للذكاء الاصطناعي في IRNoti متوافقة مع OpenAI؛ أي مكتبة تعمل مع OpenAI تعمل بمجرد تغيير العنوان والمفتاح.

## ۱. الرصيد والمفتاح
اشترِ رصيدًا من قسم «الذكاء الاصطناعي» في اللوحة، وأنشئ من «مفاتيح API» مفتاحًا بنطاقَي الصلاحية `ai.chat` و`ai.read`. إذا نفد الرصيد وكان «الخصم من المحفظة» مفعَّلًا تُخصم التكلفة من المحفظة؛ وإلا تحصل على الخطأ ۴۰۲.

## ۲. cURL
```bash
curl https://api.irnoti.com/v1/ai/chat/completions \
  -H "Authorization: Bearer $API_KEY" -H "Content-Type: application/json" \
  -d '{"model":"gpt-fast","messages":[{"role":"user","content":"مرحبًا!"}]}'
```

## ۳. Python
```python
from openai import OpenAI
client = OpenAI(base_url="https://api.irnoti.com/v1/ai", api_key="irn_...")
r = client.chat.completions.create(model="gpt-fast", messages=[{"role": "user", "content": "مرحبًا!"}])
print(r.choices[0].message.content)
```

## ۴. Node.js والتدفق (stream)
```js
import OpenAI from "openai";
const client = new OpenAI({ baseURL: "https://api.irnoti.com/v1/ai", apiKey: process.env.API_KEY });
const stream = await client.chat.completions.create({ model: "gpt-fast", messages: [{ role: "user", content: "مرحبًا!" }], stream: true });
for await (const c of stream) process.stdout.write(c.choices[0]?.delta?.content ?? "");
```

## التكلفة والقيود
- احصل على رموز النماذج من `GET /ai/models`؛ تكلفة كل نموذج معامل من الرصيد وتُحسب مع خصم مجموعتك.
- تكلفة كل استجابة في الترويستين `X-Credits-Charged` و`X-Credits-Balance`؛ اطّلع على الرصيد عبر `GET /ai/balance`.
- النص فقط مدعوم؛ بحد أقصى ۲۰۰ رسالة و۴۰۰٬۰۰۰ محرف في كل طلب؛ ۱۲۰ طلبًا في الدقيقة.

</div>
</details>


<a id="ai-models"></a>
<details>
<summary><code>GET</code> <b>قائمة نماذج الذكاء الاصطناعي</b> — <code>/ai/models</code></summary>

<div dir="rtl">

`GET /ai/models`

صلاحية المفتاح: `ai.read` · البيئة التجريبية: لا

النماذج النشطة ومعامل الرصيد لكل منها، بصيغة OpenAI.

هي نفسها `GET /v1/models` في OpenAI؛ لكل نموذج `id` (رمز النموذج لحقل `model` في المحادثة) و`object` و`owned_by`، ويُحسب معامل الرصيد مع خصم مجموعة المستخدمين لديك. الحد ۶۰ طلبًا في الدقيقة.

**مثال الاستجابة**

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

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو دون نطاق الصلاحية المطلوب. |

</div>
</details>


<a id="ai-balance"></a>
<details>
<summary><code>GET</code> <b>رصيد الذكاء الاصطناعي</b> — <code>/ai/balance</code></summary>

<div dir="rtl">

`GET /ai/balance`

صلاحية المفتاح: `ai.read` · البيئة التجريبية: لا

الرصيد القابل للاستهلاك والرصيد المحجوز وخصمك.

`balance` الرصيد الحر، و`held` رصيد الطلبات الجارية المحجوز، و`discountPercent` خصم مجموعتك، و`walletFallback` يوضح ما إذا كان يُخصم من المحفظة (بالريال) عند نفاد الرصيد. تعود القيم العددية على شكل سلسلة نصية.

**مثال الاستجابة**

```json
{
  "balance": "120000",
  "held": "0",
  "discountPercent": 10,
  "walletFallback": true
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو دون نطاق الصلاحية المطلوب. |

</div>
</details>


<a id="ai-chat"></a>
<details>
<summary><code>POST</code> <b>المحادثة مع النموذج (Chat Completions)</b> — <code>/ai/chat/completions</code></summary>

<div dir="rtl">

`POST /ai/chat/completions`

صلاحية المفتاح: `ai.chat` · البيئة التجريبية: لا

طلب محادثة متوافق مع OpenAI، باستجابة عادية أو متدفقة (SSE).

استخدم أي SDK متوافق مع OpenAI بمجرد تغيير `base_url` إلى `https://api.irnoti.com/v1/ai` واستخدام مفتاح `irn_…`. مع `stream: true` تصل الاستجابة على شكل server-sent events وتنتهي بـ `data: [DONE]`. تُخصم التكلفة من رصيد الذكاء الاصطناعي للمستخدم وتظهر في الترويسات `X-Credits-Charged` و`X-Credits-Balance` و`X-Wallet-Rial-Charged` وفي كتلة `irnoti` من الاستجابة. الصور غير مدعومة بعد؛ `content` سلسلة نصية أو قائمة أجزاء `{type:"text"}`. بحد أقصى ۲۰۰ رسالة و۴۰۰٬۰۰۰ محرف؛ والحد ۱۲۰ طلبًا في الدقيقة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `model` | body | `string` | لا | رمز النموذج من `GET /ai/models` (بحد أقصى ۶۰ محرفًا). إذا لم ترسله، يُستخدم النموذج الافتراضي للمنصة ويظهر اسمه في `model` في الاستجابة. |
| `messages` | body | `{role, content}[]` | نعم | الرسائل؛ `role` إحدى `system` أو `user` أو `assistant`. |
| `max_tokens` | body | `integer` | لا | سقف رموز (tokens) الإخراج (من ۱ إلى ۲۰۰٬۰۰۰). |
| `temperature` | body | `number` | لا | الإبداع، من ۰ إلى ۲. |
| `top_p` | body | `number` | لا | أخذ العينات بنواة الاحتمال (top-p)، أكبر من ۰ وبحد أقصى ۱. |
| `stop` | body | `string \| string[]` | لا | حتى ۴ سلاسل إيقاف. |
| `stream` | body | `boolean` | لا | استجابة متدفقة SSE. |

**مثال الطلب**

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

**مثال الاستجابة**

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

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 400 | `validation_error` | مدخلات غير صالحة أو نص أطول من اللازم. |
| 401 | `unauthorized` | مفتاح API غير صالح أو دون نطاق الصلاحية المطلوب. |
| 402 | `insufficient_credit` | رصيد الذكاء الاصطناعي (والمحفظة إن كانت مفعَّلة) غير كافٍ. |
| 429 | `rate_limited` | عدد الطلبات يتجاوز الحد المسموح. |

</div>
</details>


<a id="ai-images"></a>
<details>
<summary><code>POST</code> <b>إنشاء صورة</b> — <code>/ai/images/generations</code></summary>

<div dir="rtl">

`POST /ai/images/generations`

صلاحية المفتاح: `ai.image` · البيئة التجريبية: لا

إنشاء صورة من نص، متوافق مع OpenAI.

تعود الصور دائمًا بصيغة base64 في `data[].b64_json` (لا روابط). حتى ۴ صور في كل طلب. الأحجام المسموحة: `256x256`، `512x512`، `1024x1024`، `1024x1536`، `1536x1024`، `1024x1792`، `1792x1024`؛ وإذا لم يقبل النموذج الحجم تحصل على خطأ. التكلفة من رصيد الذكاء الاصطناعي ولكل صورة. في الاستجابة تبيّن الترويسات `X-Credits-Charged` و`X-Credits-Balance` و`X-Wallet-Rial-Charged` الاستهلاك، وتحمل كتلة `irnoti` القيم نفسها في المتن. الحد ۳۰ طلبًا في الدقيقة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `prompt` | body | `string` | نعم | وصف الصورة (بحد أقصى ۴۰۰۰ محرف). |
| `model` | body | `string` | لا | رمز النموذج (فقط إذا كانت مجموعتك تسمح بالاختيار). |
| `n` | body | `integer` | لا | عدد الصور (من ۱ إلى ۴، الافتراضي ۱). |
| `size` | body | `string` | لا | الحجم؛ الافتراضي `1024x1024`. |

**مثال الطلب**

```json
{
  "prompt": "گربه‌ای فضانورد روی ماه",
  "n": 1,
  "size": "1024x1024"
}
```

**مثال الاستجابة**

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

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 400 | `validation_error` | المدخلات غير صالحة (التفاصيل في الاستجابة). |
| 402 | `insufficient_credit` | رصيد الذكاء الاصطناعي غير كافٍ. |
| 429 | `rate_limited` | عدد الطلبات تجاوز الحد المسموح؛ أعد المحاولة بعد المدة `Retry-After`. |

</div>
</details>


<a id="ai-embeddings"></a>
<details>
<summary><code>POST</code> <b>المتجه الدلالي (Embedding)</b> — <code>/ai/embeddings</code></summary>

<div dir="rtl">

`POST /ai/embeddings`

صلاحية المفتاح: `ai.embed` · البيئة التجريبية: لا

تحويل النص إلى متجه، متوافق مع OpenAI.

`input` سلسلة نصية أو مصفوفة حتى ۹۶ سلسلة (كل منها حتى ۳۲٬۰۰۰ محرف). المتجهات دائمًا أعداد float. التكلفة بحسب رموز (tokens) الإدخال. في الاستجابة تبيّن الترويسات `X-Credits-Charged` و`X-Credits-Balance` و`X-Wallet-Rial-Charged` الاستهلاك، وتحمل كتلة `irnoti` القيم نفسها في المتن. الحد ۱۲۰ طلبًا في الدقيقة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `input` | body | `string \| string[]` | نعم | النص (النصوص). |
| `model` | body | `string` | لا | رمز النموذج. |
| `encoding_format` | body | `string` | لا | `float` فقط. |

**مثال الطلب**

```json
{
  "input": [
    "سلام دنیا"
  ]
}
```

**مثال الاستجابة**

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

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 400 | `validation_error` | المدخلات غير صالحة (التفاصيل في الاستجابة). |
| 429 | `rate_limited` | عدد الطلبات تجاوز الحد المسموح؛ أعد المحاولة بعد المدة `Retry-After`. |

</div>
</details>


<a id="ai-moderations"></a>
<details>
<summary><code>POST</code> <b>مراقبة المحتوى (Moderation)</b> — <code>/ai/moderations</code></summary>

<div dir="rtl">

`POST /ai/moderations`

صلاحية المفتاح: `ai.moderate` · البيئة التجريبية: لا

كشف المحتوى غير اللائق، متوافق مع OpenAI.

`input` سلسلة نصية أو مصفوفة حتى ۳۲ سلسلة. تأتي النتيجة كما هي من النموذج. التكلفة لكل طلب. في الاستجابة تبيّن الترويسات `X-Credits-Charged` و`X-Credits-Balance` و`X-Wallet-Rial-Charged` الاستهلاك، وتحمل كتلة `irnoti` القيم نفسها في المتن. الحد ۱۲۰ طلبًا في الدقيقة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `input` | body | `string \| string[]` | نعم | النص (النصوص). |
| `model` | body | `string` | لا | رمز النموذج. |

**مثال الطلب**

```json
{
  "input": "متن نمونه"
}
```

**مثال الاستجابة**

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

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 400 | `validation_error` | المدخلات غير صالحة (التفاصيل في الاستجابة). |
| 429 | `rate_limited` | عدد الطلبات تجاوز الحد المسموح؛ أعد المحاولة بعد المدة `Retry-After`. |

</div>
</details>


<a id="ai-transcriptions"></a>
<details>
<summary><code>POST</code> <b>تحويل الكلام إلى نص</b> — <code>/ai/audio/transcriptions</code></summary>

<div dir="rtl">

`POST /ai/audio/transcriptions`

صلاحية المفتاح: `ai.stt` · البيئة التجريبية: لا

تفريغ ملف صوتي، متوافق مع OpenAI.

طلب `multipart/form-data` بحقل `file` (mp3، mp4، m4a، mpeg، mpga، wav، webm، ogg، oga، flac؛ بحد أقصى ۲۵ ميغابايت). التكلفة لكل ميغابايت يبدأ. مع `response_format=text` يعود النص العادي فقط. في الاستجابة تبيّن الترويسات `X-Credits-Charged` و`X-Credits-Balance` و`X-Wallet-Rial-Charged` الاستهلاك، وتحمل كتلة `irnoti` القيم نفسها في المتن. الحد ۳۰ طلبًا في الدقيقة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `file` | body | `file` | نعم | ملف صوتي. |
| `model` | body | `string` | لا | رمز النموذج. |
| `language` | body | `string` | لا | رمز اللغة ISO مثل `fa`. |
| `prompt` | body | `string` | لا | توجيه نصي (بحد أقصى ۱۰۰۰ محرف). |
| `response_format` | body | `string` | لا | `json` (الافتراضي) أو `text`. |

**مثال الاستجابة**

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

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 400 | `validation_error` | المدخلات غير صالحة (التفاصيل في الاستجابة). |
| 429 | `rate_limited` | عدد الطلبات تجاوز الحد المسموح؛ أعد المحاولة بعد المدة `Retry-After`. |

</div>
</details>


<a id="ai-decisions"></a>
<details>
<summary><code>POST</code> <b>اتخاذ القرار (سؤال محدد النوع)</b> — <code>/ai/decisions</code></summary>

<div dir="rtl">

`POST /ai/decisions`

صلاحية المفتاح: `ai.decide` · البيئة التجريبية: لا

يجيب عن عدة أسئلة حول `state` واحدة مع الاحتمالات؛ دون نص مُولَّد.

كل سؤال من أحد ثلاثة أنواع: `noul` (نعم/لا)، و`choice` (اختيار من عدة خيارات)، و`score` (تقييم على عدة درجات). تكون `state` نصًا أو كائنًا أو قائمة. حتى ۲۰ سؤالًا و۶۰٬۰۰۰ محرف كحد أقصى في كل طلب. بنية الطلب مماثلة لـ Decisions API في خدمة OpenRouter. تُحتسب التكلفة من رصيد الذكاء الاصطناعي على أساس رموز الإدخال (tokens). تُظهر ترويسات الاستجابة `X-Credits-Charged` و`X-Credits-Balance` و`X-Wallet-Rial-Charged` الاستهلاك، وتحمل كتلة `irnoti` القيم نفسها في متن الاستجابة. الحد الأقصى ۱۲۰ طلبًا في الدقيقة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `state` | body | `string \| object \| array` | نعم | الموضوع الذي يُطرح السؤال بشأنه. |
| `questions` | body | `object` | نعم | المعرّف (حروف إنجليزية/أرقام، ۴۰ محرفًا كحد أقصى) ← السؤال؛ ولكل سؤال: `type` و`instructions` و`criteria`. |
| `model` | body | `string` | لا | رمز النموذج (فقط إذا كانت مجموعتك تسمح بالاختيار). |

**مثال الطلب**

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

**مثال الاستجابة**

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

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 400 | `validation_error` | المدخلات غير صالحة (التفاصيل في الاستجابة). |
| 402 | `insufficient_credit` | رصيد الذكاء الاصطناعي غير كافٍ. |
| 429 | `rate_limited` | عدد الطلبات تجاوز الحد المسموح؛ أعد المحاولة بعد المدة `Retry-After`. |

</div>
</details>


<a id="ai-rerank"></a>
<details>
<summary><code>POST</code> <b>الترتيب حسب الصلة (Rerank)</b> — <code>/ai/rerank</code></summary>

<div dir="rtl">

`POST /ai/rerank`

صلاحية المفتاح: `ai.rerank` · البيئة التجريبية: لا

يرتّب المستندات حسب صلتها بسؤال (على طريقة Cohere).

يشير `results[].index` إلى موضع المستند في مصفوفة `documents` في الطلب، و`relevance_score` هو درجته. حتى ۱۰۰ مستند، وكل مستند ۸۰۰۰ محرف كحد أقصى. تكلفة الطلب الواحد ثابتة، بصرف النظر عن عدد المستندات. تُظهر ترويسات الاستجابة `X-Credits-Charged` و`X-Credits-Balance` و`X-Wallet-Rial-Charged` الاستهلاك، وتحمل كتلة `irnoti` القيم نفسها في متن الاستجابة. الحد الأقصى ۶۰ طلبًا في الدقيقة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `query` | body | `string` | نعم | السؤال (۲۰۰۰ محرف كحد أقصى). |
| `documents` | body | `string[]` | نعم | المستندات (من ۱ إلى ۱۰۰ عنصر). |
| `top_n` | body | `integer` | لا | أفضل n نتيجة فقط؛ والافتراضي جميعها. |
| `model` | body | `string` | لا | رمز النموذج (فقط إذا كانت مجموعتك تسمح بالاختيار). |

**مثال الطلب**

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

**مثال الاستجابة**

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

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 400 | `validation_error` | المدخلات غير صالحة (التفاصيل في الاستجابة). |
| 402 | `insufficient_credit` | رصيد الذكاء الاصطناعي غير كافٍ. |
| 429 | `rate_limited` | عدد الطلبات تجاوز الحد المسموح؛ أعد المحاولة بعد المدة `Retry-After`. |

</div>
</details>


<a id="ai-audio"></a>
<details>
<summary><code>POST</code> <b>توليد الموسيقى والمؤثرات الصوتية</b> — <code>/ai/audio/generations</code></summary>

<div dir="rtl">

`POST /ai/audio/generations`

صلاحية المفتاح: `ai.audio` · البيئة التجريبية: لا

يولّد موسيقى أو مؤثرًا صوتيًا من نص.

يُعاد الملف الصوتي بصيغة base64 في `data[0].b64_json` ونوعه في `data[0].mime` (وليس رابطًا). `durationSec` حتى ۳۰۰ ثانية هو مجرد توجيه للنموذج، وكثير من النماذج تحدد المدة بنفسها. تكلفة الطلب الواحد ثابتة. تُظهر ترويسات الاستجابة `X-Credits-Charged` و`X-Credits-Balance` و`X-Wallet-Rial-Charged` الاستهلاك، وتحمل كتلة `irnoti` القيم نفسها في متن الاستجابة. الحد الأقصى ۲۰ طلبًا في الدقيقة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `prompt` | body | `string` | نعم | وصف الصوت (۲۰۰۰ محرف كحد أقصى). |
| `durationSec` | body | `integer` | لا | المدة التقريبية بالثواني (من ۱ إلى ۳۰۰، والافتراضي ۱۰). |
| `model` | body | `string` | لا | رمز النموذج (فقط إذا كانت مجموعتك تسمح بالاختيار). |

**مثال الطلب**

```json
{
  "prompt": "پیانوی آرام و ملایم",
  "durationSec": 10
}
```

**مثال الاستجابة**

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

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 400 | `validation_error` | المدخلات غير صالحة (التفاصيل في الاستجابة). |
| 402 | `insufficient_credit` | رصيد الذكاء الاصطناعي غير كافٍ. |
| 429 | `rate_limited` | عدد الطلبات تجاوز الحد المسموح؛ أعد المحاولة بعد المدة `Retry-After`. |

</div>
</details>
