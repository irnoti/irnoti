# Искусственный интеллект (совместимый с OpenAI)

[← Все категории](README.md) · [پارسی](../fa/ai.md) · [English](../en/ai.md) · [العربية](../ar/ai.md) · [Türkçe](../tr/ai.md) · **Русский**

<div>

Нажмите на элемент, чтобы раскрыть его.

</div>

<a id="ai-quickstart"></a>
<details>
<summary>📘 <b>Быстрый старт с ИИ через SDK OpenAI</b></summary>

<div>

API искусственного интеллекта IRNoti совместим с OpenAI; любая библиотека, работающая с OpenAI, заработает после смены адреса и ключа.

## 1. Кредиты и ключ
В панели купите кредиты в разделе «Искусственный интеллект», а в разделе «API-ключи» создайте ключ с областями `ai.chat` и `ai.read`. Если кредиты закончатся, при включённом «списании из кошелька» стоимость будет взята из кошелька; иначе вы получите ошибку 402.

## 2. cURL
```bash
curl https://api.irnoti.com/v1/ai/chat/completions \
  -H "Authorization: Bearer $API_KEY" -H "Content-Type: application/json" \
  -d '{"model":"gpt-fast","messages":[{"role":"user","content":"Привет!"}]}'
```

## 3. Python
```python
from openai import OpenAI
client = OpenAI(base_url="https://api.irnoti.com/v1/ai", api_key="irn_...")
r = client.chat.completions.create(model="gpt-fast", messages=[{"role": "user", "content": "Привет!"}])
print(r.choices[0].message.content)
```

## 4. Node.js и потоковый режим (stream)
```js
import OpenAI from "openai";
const client = new OpenAI({ baseURL: "https://api.irnoti.com/v1/ai", apiKey: process.env.API_KEY });
const stream = await client.chat.completions.create({ model: "gpt-fast", messages: [{ role: "user", content: "Привет!" }], stream: true });
for await (const c of stream) process.stdout.write(c.choices[0]?.delta?.content ?? "");
```

## Стоимость и ограничения
- Коды моделей получайте из `GET /ai/models`; стоимость каждой модели выражается коэффициентом кредитов и рассчитывается с учётом скидки вашей группы.
- Стоимость каждого ответа указана в заголовках `X-Credits-Charged` и `X-Credits-Balance`; остаток смотрите через `GET /ai/balance`.
- Поддерживается только текст; не более 200 сообщений и 400 000 символов в одном запросе; 120 запросов в минуту.

</div>
</details>


<a id="ai-models"></a>
<details>
<summary><code>GET</code> <b>Список моделей ИИ</b> — <code>/ai/models</code></summary>

<div>

`GET /ai/models`

Права ключа: `ai.read` · Песочница: Нет

Активные модели и коэффициент расхода кредитов каждой, в формате OpenAI.

Это то же, что `GET /v1/models` в OpenAI; у каждой модели есть `id` (код модели для поля `model` в чате), `object` и `owned_by`, а коэффициент кредитов рассчитывается с учётом скидки вашей группы пользователей. Лимит: 60 запросов в минуту.

**Пример ответа**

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

**Ошибки**

| HTTP | Код | Описание |
|---|---|---|
| 401 | `unauthorized` | API-ключ недействителен или не имеет нужной области доступа. |

</div>
</details>


<a id="ai-balance"></a>
<details>
<summary><code>GET</code> <b>Остаток кредитов ИИ</b> — <code>/ai/balance</code></summary>

<div>

`GET /ai/balance`

Права ключа: `ai.read` · Песочница: Нет

Доступные кредиты, зарезервированные кредиты и ваша скидка.

`balance` — свободные кредиты, `held` — кредиты, зарезервированные под выполняющиеся запросы, `discountPercent` — скидка вашей группы, а `walletFallback` показывает, будет ли списание из кошелька (в риалах), когда кредиты закончатся. Числовые значения возвращаются строками.

**Пример ответа**

```json
{
  "balance": "120000",
  "held": "0",
  "discountPercent": 10,
  "walletFallback": true
}
```

**Ошибки**

| HTTP | Код | Описание |
|---|---|---|
| 401 | `unauthorized` | API-ключ недействителен или не имеет нужной области доступа. |

</div>
</details>


<a id="ai-chat"></a>
<details>
<summary><code>POST</code> <b>Диалог с моделью (Chat Completions)</b> — <code>/ai/chat/completions</code></summary>

<div>

`POST /ai/chat/completions`

Права ключа: `ai.chat` · Песочница: Нет

Чат-запрос, совместимый с OpenAI, с обычным или потоковым (SSE) ответом.

Используйте любой OpenAI-совместимый SDK, просто изменив `base_url` на `https://api.irnoti.com/v1/ai` и указав ключ `irn_…`. С `stream: true` ответ приходит в виде server-sent events и завершается `data: [DONE]`. Стоимость списывается из кредитов ИИ пользователя и указана в заголовках `X-Credits-Charged`, `X-Credits-Balance` и `X-Wallet-Rial-Charged` и в блоке `irnoti` ответа. Изображения пока не поддерживаются; `content` — это строка или список частей `{type:"text"}`. Не более 200 сообщений и 400 000 символов; лимит 120 запросов в минуту.

**Параметры**

| Параметр | Где | Тип | Обязательный | Описание |
|---|---|---|---|---|
| `model` | body | `string` | Нет | Код модели из `GET /ai/models` (не более 60 символов). Если не передать, используется модель платформы по умолчанию, а её название возвращается в поле `model` ответа. |
| `messages` | body | `{role, content}[]` | Да | Сообщения; `role` — одно из значений `system`, `user`, `assistant`. |
| `max_tokens` | body | `integer` | Нет | Лимит выходных токенов (от 1 до 200 000). |
| `temperature` | body | `number` | Нет | Креативность, от 0 до 2. |
| `top_p` | body | `number` | Нет | Ядерная (nucleus) выборка по вероятности, больше 0 и не более 1. |
| `stop` | body | `string \| string[]` | Нет | До 4 стоп-строк. |
| `stream` | body | `boolean` | Нет | Потоковый ответ SSE. |

**Пример запроса**

```json
{
  "model": "gpt-fast",
  "messages": [
    {
      "role": "system",
      "content": "به پارسی کوتاه پاسخ بده."
    },
    {
      "role": "user",
      "content": "درود!"
    }
  ],
  "max_tokens": 200
}
```

**Пример ответа**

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

**Ошибки**

| HTTP | Код | Описание |
|---|---|---|
| 400 | `validation_error` | Некорректные входные данные или слишком длинный текст. |
| 401 | `unauthorized` | API-ключ недействителен или не имеет нужной области доступа. |
| 402 | `insufficient_credit` | Недостаточно кредитов ИИ (и средств в кошельке, если списание из него включено). |
| 429 | `rate_limited` | Количество запросов превышает разрешённый лимит. |

</div>
</details>


<a id="ai-images"></a>
<details>
<summary><code>POST</code> <b>Создание изображения</b> — <code>/ai/images/generations</code></summary>

<div>

`POST /ai/images/generations`

Права ключа: `ai.image` · Песочница: Нет

Создание изображения по тексту, совместимое с OpenAI.

Изображения всегда возвращаются в base64 в `data[].b64_json` (не ссылкой). До 4 изображений в запросе. Допустимые размеры: `256x256`, `512x512`, `1024x1024`, `1024x1536`, `1536x1024`, `1024x1792`, `1792x1024`; если модель не поддерживает размер, вы получите ошибку. Оплата из кредитов ИИ за каждое изображение. В ответе заголовки `X-Credits-Charged`, `X-Credits-Balance` и `X-Wallet-Rial-Charged` показывают расход, а блок `irnoti` содержит те же значения в теле. Лимит: 30 запросов в минуту.

**Параметры**

| Параметр | Где | Тип | Обязательный | Описание |
|---|---|---|---|---|
| `prompt` | body | `string` | Да | Описание изображения (не более 4000 символов). |
| `model` | body | `string` | Нет | Код модели (только если ваша группа имеет право выбора). |
| `n` | body | `integer` | Нет | Количество изображений (от 1 до 4, по умолчанию 1). |
| `size` | body | `string` | Нет | Размер; по умолчанию `1024x1024`. |

**Пример запроса**

```json
{
  "prompt": "گربه‌ای فضانورد روی ماه",
  "n": 1,
  "size": "1024x1024"
}
```

**Пример ответа**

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

**Ошибки**

| HTTP | Код | Описание |
|---|---|---|
| 401 | `unauthorized` | API-ключ недействителен или истёк. |
| 403 | `insufficient_scope` | У API-ключа нет необходимой области доступа. |
| 400 | `validation_error` | Некорректные входные данные (подробности в ответе). |
| 402 | `insufficient_credit` | Недостаточно кредитов ИИ. |
| 429 | `rate_limited` | Превышен лимит количества запросов; повторите попытку по истечении времени `Retry-After`. |

</div>
</details>


<a id="ai-embeddings"></a>
<details>
<summary><code>POST</code> <b>Семантический вектор (Embedding)</b> — <code>/ai/embeddings</code></summary>

<div>

`POST /ai/embeddings`

Права ключа: `ai.embed` · Песочница: Нет

Преобразование текста в вектор, совместимое с OpenAI.

`input` — строка или массив до 96 строк (каждая до 32 000 символов). Векторы всегда числовые (float). Стоимость зависит от числа входных токенов. В ответе заголовки `X-Credits-Charged`, `X-Credits-Balance` и `X-Wallet-Rial-Charged` показывают расход, а блок `irnoti` содержит те же значения в теле. Лимит: 120 запросов в минуту.

**Параметры**

| Параметр | Где | Тип | Обязательный | Описание |
|---|---|---|---|---|
| `input` | body | `string \| string[]` | Да | Текст(ы). |
| `model` | body | `string` | Нет | Код модели. |
| `encoding_format` | body | `string` | Нет | Только `float`. |

**Пример запроса**

```json
{
  "input": [
    "درود دنیا"
  ]
}
```

**Пример ответа**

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

**Ошибки**

| HTTP | Код | Описание |
|---|---|---|
| 401 | `unauthorized` | API-ключ недействителен или истёк. |
| 403 | `insufficient_scope` | У API-ключа нет необходимой области доступа. |
| 400 | `validation_error` | Некорректные входные данные (подробности в ответе). |
| 429 | `rate_limited` | Превышен лимит количества запросов; повторите попытку по истечении времени `Retry-After`. |

</div>
</details>


<a id="ai-moderations"></a>
<details>
<summary><code>POST</code> <b>Модерация контента (Moderation)</b> — <code>/ai/moderations</code></summary>

<div>

`POST /ai/moderations`

Права ключа: `ai.moderate` · Песочница: Нет

Выявление недопустимого контента, совместимое с OpenAI.

`input` — строка или массив до 32 строк. Результат передаётся от модели без изменений. Оплата за каждый запрос. В ответе заголовки `X-Credits-Charged`, `X-Credits-Balance` и `X-Wallet-Rial-Charged` показывают расход, а блок `irnoti` содержит те же значения в теле. Лимит: 120 запросов в минуту.

**Параметры**

| Параметр | Где | Тип | Обязательный | Описание |
|---|---|---|---|---|
| `input` | body | `string \| string[]` | Да | Текст(ы). |
| `model` | body | `string` | Нет | Код модели. |

**Пример запроса**

```json
{
  "input": "متن نمونه"
}
```

**Пример ответа**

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

**Ошибки**

| HTTP | Код | Описание |
|---|---|---|
| 401 | `unauthorized` | API-ключ недействителен или истёк. |
| 403 | `insufficient_scope` | У API-ключа нет необходимой области доступа. |
| 400 | `validation_error` | Некорректные входные данные (подробности в ответе). |
| 429 | `rate_limited` | Превышен лимит количества запросов; повторите попытку по истечении времени `Retry-After`. |

</div>
</details>


<a id="ai-transcriptions"></a>
<details>
<summary><code>POST</code> <b>Преобразование речи в текст</b> — <code>/ai/audio/transcriptions</code></summary>

<div>

`POST /ai/audio/transcriptions`

Права ключа: `ai.stt` · Песочница: Нет

Расшифровка аудиофайла, совместимая с OpenAI.

Запрос `multipart/form-data` с полем `file` (mp3, mp4, m4a, mpeg, mpga, wav, webm, ogg, oga, flac; не более 25 мегабайт). Оплата за каждый начатый мегабайт. С `response_format=text` возвращается только простой текст. В ответе заголовки `X-Credits-Charged`, `X-Credits-Balance` и `X-Wallet-Rial-Charged` показывают расход, а блок `irnoti` содержит те же значения в теле. Лимит: 30 запросов в минуту.

**Параметры**

| Параметр | Где | Тип | Обязательный | Описание |
|---|---|---|---|---|
| `file` | body | `file` | Да | Аудиофайл. |
| `model` | body | `string` | Нет | Код модели. |
| `language` | body | `string` | Нет | Код языка ISO, например `fa`. |
| `prompt` | body | `string` | Нет | Текстовая подсказка (не более 1000 символов). |
| `response_format` | body | `string` | Нет | `json` (по умолчанию) или `text`. |

**Пример ответа**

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

**Ошибки**

| HTTP | Код | Описание |
|---|---|---|
| 401 | `unauthorized` | API-ключ недействителен или истёк. |
| 403 | `insufficient_scope` | У API-ключа нет необходимой области доступа. |
| 400 | `validation_error` | Некорректные входные данные (подробности в ответе). |
| 429 | `rate_limited` | Превышен лимит количества запросов; повторите попытку по истечении времени `Retry-After`. |

</div>
</details>


<a id="ai-decisions"></a>
<details>
<summary><code>POST</code> <b>Принятие решений (типизированные вопросы)</b> — <code>/ai/decisions</code></summary>

<div>

`POST /ai/decisions`

Права ключа: `ai.decide` · Песочница: Нет

Отвечает на несколько вопросов о `state` с вероятностями; без генерации текста.

Каждый вопрос относится к одному из трёх типов: `noul` (да/нет), `choice` (выбор из нескольких вариантов) и `score` (оценка по нескольким ступеням). `state` — это текст, объект или список. До 20 вопросов и не более 60 000 символов в одном запросе. Структура запроса такая же, как у Decisions API сервиса OpenRouter. Стоимость списывается с AI-кредитов и зависит от количества входных токенов. В ответе заголовки `X-Credits-Charged`, `X-Credits-Balance` и `X-Wallet-Rial-Charged` показывают расход, а блок `irnoti` содержит те же значения в теле. Лимит 120 запросов в минуту.

**Параметры**

| Параметр | Где | Тип | Обязательный | Описание |
|---|---|---|---|---|
| `state` | body | `string \| object \| array` | Да | Предмет, о котором задаются вопросы. |
| `questions` | body | `object` | Да | Идентификатор (латинские буквы/цифры, не более 40 символов) → вопрос; каждый вопрос: `type`, `instructions` и `criteria`. |
| `model` | body | `string` | Нет | Код модели (только если ваша группа имеет право выбора). |

**Пример запроса**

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

**Пример ответа**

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

**Ошибки**

| HTTP | Код | Описание |
|---|---|---|
| 401 | `unauthorized` | API-ключ недействителен или истёк. |
| 403 | `insufficient_scope` | У API-ключа нет необходимой области доступа. |
| 400 | `validation_error` | Некорректные входные данные (подробности в ответе). |
| 402 | `insufficient_credit` | Недостаточно кредитов ИИ. |
| 429 | `rate_limited` | Превышен лимит количества запросов; повторите попытку по истечении времени `Retry-After`. |

</div>
</details>


<a id="ai-rerank"></a>
<details>
<summary><code>POST</code> <b>Ранжирование по релевантности (Rerank)</b> — <code>/ai/rerank</code></summary>

<div>

`POST /ai/rerank`

Права ключа: `ai.rerank` · Песочница: Нет

Упорядочивает документы по релевантности запросу (в стиле Cohere).

`results[].index` указывает на позицию документа в массиве `documents` запроса, а `relevance_score` — его оценка. До 100 документов, каждый не более 8000 символов. Стоимость запроса фиксирована и не зависит от числа документов. В ответе заголовки `X-Credits-Charged`, `X-Credits-Balance` и `X-Wallet-Rial-Charged` показывают расход, а блок `irnoti` содержит те же значения в теле. Лимит 60 запросов в минуту.

**Параметры**

| Параметр | Где | Тип | Обязательный | Описание |
|---|---|---|---|---|
| `query` | body | `string` | Да | Запрос (не более 2000 символов). |
| `documents` | body | `string[]` | Да | Документы (от 1 до 100). |
| `top_n` | body | `integer` | Нет | Только n лучших результатов; по умолчанию все. |
| `model` | body | `string` | Нет | Код модели (только если ваша группа имеет право выбора). |

**Пример запроса**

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

**Пример ответа**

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

**Ошибки**

| HTTP | Код | Описание |
|---|---|---|
| 401 | `unauthorized` | API-ключ недействителен или истёк. |
| 403 | `insufficient_scope` | У API-ключа нет необходимой области доступа. |
| 400 | `validation_error` | Некорректные входные данные (подробности в ответе). |
| 402 | `insufficient_credit` | Недостаточно кредитов ИИ. |
| 429 | `rate_limited` | Превышен лимит количества запросов; повторите попытку по истечении времени `Retry-After`. |

</div>
</details>


<a id="ai-audio"></a>
<details>
<summary><code>POST</code> <b>Генерация музыки и звуковых эффектов</b> — <code>/ai/audio/generations</code></summary>

<div>

`POST /ai/audio/generations`

Права ключа: `ai.audio` · Песочница: Нет

Создаёт музыку или звуковой эффект по тексту.

Аудиофайл возвращается в base64 в `data[0].b64_json`, а его тип — в `data[0].mime` (не ссылка). `durationSec` до 300 секунд — ориентир для модели, и многие модели определяют длительность сами. Стоимость запроса фиксирована. В ответе заголовки `X-Credits-Charged`, `X-Credits-Balance` и `X-Wallet-Rial-Charged` показывают расход, а блок `irnoti` содержит те же значения в теле. Лимит 20 запросов в минуту.

**Параметры**

| Параметр | Где | Тип | Обязательный | Описание |
|---|---|---|---|---|
| `prompt` | body | `string` | Да | Описание звука (не более 2000 символов). |
| `durationSec` | body | `integer` | Нет | Примерная длительность в секундах (от 1 до 300, по умолчанию 10). |
| `model` | body | `string` | Нет | Код модели (только если ваша группа имеет право выбора). |

**Пример запроса**

```json
{
  "prompt": "پیانوی آرام و ملایم",
  "durationSec": 10
}
```

**Пример ответа**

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

**Ошибки**

| HTTP | Код | Описание |
|---|---|---|
| 401 | `unauthorized` | API-ключ недействителен или истёк. |
| 403 | `insufficient_scope` | У API-ключа нет необходимой области доступа. |
| 400 | `validation_error` | Некорректные входные данные (подробности в ответе). |
| 402 | `insufficient_credit` | Недостаточно кредитов ИИ. |
| 429 | `rate_limited` | Превышен лимит количества запросов; повторите попытку по истечении времени `Retry-After`. |

</div>
</details>
