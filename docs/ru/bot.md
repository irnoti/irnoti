# Конструктор ботов (Telegram и Bale)

[← Все категории](README.md) · [فارسی](../fa/bot.md) · [English](../en/bot.md) · [العربية](../ar/bot.md) · [Türkçe](../tr/bot.md) · **Русский**

<div>

Нажмите на элемент, чтобы раскрыть его.

</div>

<a id="bot-quickstart"></a>
<details>
<summary>📘 <b>Быстрый старт: конструктор ботов</b></summary>

<div>

Конструктор ботов создаёт бота Telegram или Bale с вашим токеном и подготавливает его к отправке сообщений и кодов подтверждения.

## 1. Ключ
Создайте ключ с областями `bot.read` (чтение) и `bot.send` (отправка).

## 2. Боты
```bash
curl https://api.irnoti.com/v1/botbuilder/bots -H "Authorization: Bearer $API_KEY"
```
Создание и продление бота (цена и тип) выполняется из панели; `joinUrl` — это ссылка для вступления, и для каждой кампании можно задать метку `ref` (`…/b/ab12cd/ig-campaign`).

## 3. Отправка сообщения
```bash
curl -X POST https://api.irnoti.com/v1/botbuilder/bots/5/send \
  -H "Authorization: Bearer $API_KEY" -H "Content-Type: application/json" -H "Idempotency-Key: order-18" \
  -d '{"to":{"phone":"09121234567"},"message":{"text":"Ваш заказ отправлен ✅"}}'
```
`to` содержит ровно одно из `chatId`, `ref`, `phone` или `all`. Подписчик должен предварительно запустить бота.

## 4. Код подтверждения
`POST …/otp` отправляет код из 4–8 цифр и возвращает сам код в ответе, чтобы вы сравнили его с вводом пользователя; дешёвая замена SMS для пользователей бота.

</div>
</details>


<a id="bot-info"></a>
<details>
<summary><code>GET</code> <b>Сведения о конструкторе ботов</b> — <code>/botbuilder/info</code></summary>

<div>

`GET /botbuilder/info`

Права ключа: `bot.read` · Песочница: Нет

Типы ботов, тарифы и ограничения вашего аккаунта.

Для отображения вариантов создания бота (визитка, магазин, …), ежемесячной цены каждого типа и сроков продления (1, 3, 6 или 12 месяцев).

**Пример ответа**

```json
{
  "kinds": [
    {
      "kind": "shop",
      "label": "فروشگاهی",
      "monthlyFee": "300000"
    }
  ],
  "termMonths": [
    1,
    3,
    6,
    12
  ]
}
```

**Ошибки**

| HTTP | Код | Описание |
|---|---|---|
| 401 | `unauthorized` | API-ключ недействителен или истёк. |
| 403 | `insufficient_scope` | У API-ключа нет необходимой области доступа. |

</div>
</details>


<a id="bot-list"></a>
<details>
<summary><code>GET</code> <b>Список ботов</b> — <code>/botbuilder/bots</code></summary>

<div>

`GET /botbuilder/bots`

Права ключа: `bot.read` · Песочница: Нет

Боты, созданные конструктором ботов.

Каждый бот: идентификатор, канал (`telegram`/`bale`), название и имя пользователя, статус (`active`/`paused`), тип, дата окончания подписки (`paidUntil`), ссылка для вступления (`joinUrl`), прямая ссылка и количество подписчиков. Парный бот (Telegram+Bale) находится в `pair`.

**Параметры**

| Параметр | Где | Тип | Обязательный | Описание |
|---|---|---|---|---|
| `projectId` | query | `string` | Нет | Только боты одного проекта. |

**Пример ответа**

```json
[
  {
    "id": "5",
    "projectId": null,
    "channel": "telegram",
    "name": "فروشگاه من",
    "username": "my_shop_bot",
    "status": "active",
    "kind": "shop",
    "kindLabel": "فروشگاهی",
    "paidUntil": "2026-12-01T00:00:00.000Z",
    "expired": false,
    "joinUrl": "https://irnoti.com/b/ab12cd",
    "directUrl": "https://t.me/my_shop_bot",
    "subscribers": 124
  }
]
```

**Ошибки**

| HTTP | Код | Описание |
|---|---|---|
| 401 | `unauthorized` | API-ключ недействителен или истёк. |
| 403 | `insufficient_scope` | У API-ключа нет необходимой области доступа. |

</div>
</details>


<a id="bot-get"></a>
<details>
<summary><code>GET</code> <b>Сведения о боте</b> — <code>/botbuilder/bots/{id}</code></summary>

<div>

`GET /botbuilder/bots/{id}`

Права ключа: `bot.read` · Песочница: Нет

Параметры одного бота.

Та же структура, что у элемента списка, плюс приветственный текст и справка.

**Параметры**

| Параметр | Где | Тип | Обязательный | Описание |
|---|---|---|---|---|
| `id` | path | `string` | Да | Идентификатор бота. |

**Параметры пути**

```json
{
  "id": "5"
}
```

**Пример ответа**

```json
{
  "id": "5",
  "channel": "telegram",
  "name": "فروشگاه من",
  "status": "active",
  "welcomeText": "خوش آمدید!",
  "helpText": null,
  "subscribers": 124
}
```

**Ошибки**

| HTTP | Код | Описание |
|---|---|---|
| 401 | `unauthorized` | API-ключ недействителен или истёк. |
| 403 | `insufficient_scope` | У API-ключа нет необходимой области доступа. |
| 404 | `not_found` | Бот не найден или не принадлежит вам. |

</div>
</details>


<a id="bot-customers"></a>
<details>
<summary><code>GET</code> <b>Клиенты бота</b> — <code>/botbuilder/bots/{id}/customers</code></summary>

<div>

`GET /botbuilder/bots/{id}/customers`

Права ключа: `bot.read` · Песочница: Нет

Зарегистрированные клиенты (имя, телефон, адрес).

Поиск через `q`, пагинация через `take`/`before`.

**Параметры**

| Параметр | Где | Тип | Обязательный | Описание |
|---|---|---|---|---|
| `id` | path | `string` | Да | Идентификатор бота. |
| `q` | query | `string` | Нет | Поисковый запрос. |
| `take` | query | `integer` | Нет | Количество. |
| `before` | query | `string` | Нет | Только идентификаторы меньше указанного. |

**Параметры пути**

```json
{
  "id": "5"
}
```

**Пример ответа**

```json
[
  {
    "id": "71",
    "fullName": "علی رضایی",
    "phone": "09121234567",
    "address": "تهران"
  }
]
```

**Ошибки**

| HTTP | Код | Описание |
|---|---|---|
| 401 | `unauthorized` | API-ключ недействителен или истёк. |
| 403 | `insufficient_scope` | У API-ключа нет необходимой области доступа. |
| 404 | `not_found` | Бот не найден или не принадлежит вам. |

</div>
</details>


<a id="bot-subscribers"></a>
<details>
<summary><code>GET</code> <b>Подписчики бота</b> — <code>/botbuilder/bots/{id}/subscribers</code></summary>

<div>

`GET /botbuilder/bots/{id}/subscribers`

Права ключа: `bot.read` · Песочница: Нет

Пользователи, запустившие бота.

Сначала самые новые; пагинация через `take`/`before`.

**Параметры**

| Параметр | Где | Тип | Обязательный | Описание |
|---|---|---|---|---|
| `id` | path | `string` | Да | Идентификатор бота. |
| `take` | query | `integer` | Нет | Количество. |
| `before` | query | `string` | Нет | Только идентификаторы меньше указанного. |

**Параметры пути**

```json
{
  "id": "5"
}
```

**Пример ответа**

```json
[
  {
    "id": "901",
    "chatId": "123456",
    "username": "ali",
    "firstName": "علی",
    "ref": "ig-campaign",
    "status": "active",
    "joinedAt": "2026-10-01T09:00:00.000Z",
    "phone": null,
    "fullName": null,
    "address": null
  }
]
```

**Ошибки**

| HTTP | Код | Описание |
|---|---|---|
| 401 | `unauthorized` | API-ключ недействителен или истёк. |
| 403 | `insufficient_scope` | У API-ключа нет необходимой области доступа. |
| 404 | `not_found` | Бот не найден или не принадлежит вам. |

</div>
</details>


<a id="bot-messages"></a>
<details>
<summary><code>GET</code> <b>Отправленные сообщения бота</b> — <code>/botbuilder/bots/{id}/messages</code></summary>

<div>

`GET /botbuilder/bots/{id}/messages`

Права ключа: `bot.read` · Песочница: Нет

История сообщений, отправленных ботом.

Каждая строка: статус (`queued`/`sent`/`failed`), ошибка и стоимость (риалы, строка).

**Параметры**

| Параметр | Где | Тип | Обязательный | Описание |
|---|---|---|---|---|
| `id` | path | `string` | Да | Идентификатор бота. |
| `take` | query | `integer` | Нет | Количество (не более 200). |
| `before` | query | `string` | Нет | Только идентификаторы меньше указанного. |

**Параметры пути**

```json
{
  "id": "5"
}
```

**Пример ответа**

```json
[
  {
    "id": "3301",
    "chatId": "123456",
    "kind": "text",
    "status": "sent",
    "error": null,
    "price": "0",
    "createdAt": "2026-10-30T10:00:00.000Z"
  }
]
```

**Ошибки**

| HTTP | Код | Описание |
|---|---|---|
| 401 | `unauthorized` | API-ключ недействителен или истёк. |
| 403 | `insufficient_scope` | У API-ключа нет необходимой области доступа. |
| 404 | `not_found` | Бот не найден или не принадлежит вам. |

</div>
</details>


<a id="bot-stats"></a>
<details>
<summary><code>GET</code> <b>Статистика отправки бота</b> — <code>/botbuilder/bots/{id}/stats</code></summary>

<div>

`GET /botbuilder/bots/{id}/stats`

Права ключа: `bot.read` · Песочница: Нет

Количество отправленных, неудачных и находящихся в очереди сообщений.

Целые числа.

**Параметры**

| Параметр | Где | Тип | Обязательный | Описание |
|---|---|---|---|---|
| `id` | path | `string` | Да | Идентификатор бота. |

**Параметры пути**

```json
{
  "id": "5"
}
```

**Пример ответа**

```json
{
  "sent": 1200,
  "failed": 14,
  "queued": 0
}
```

**Ошибки**

| HTTP | Код | Описание |
|---|---|---|
| 401 | `unauthorized` | API-ключ недействителен или истёк. |
| 403 | `insufficient_scope` | У API-ключа нет необходимой области доступа. |
| 404 | `not_found` | Бот не найден или не принадлежит вам. |

</div>
</details>


<a id="bot-shop-orders"></a>
<details>
<summary><code>GET</code> <b>Заказы магазина бота</b> — <code>/botbuilder/bots/{id}/shop/orders</code></summary>

<div>

`GET /botbuilder/bots/{id}/shop/orders`

Права ключа: `bot.read` · Песочница: Нет

Заказы, оформленные в магазинном боте.

Статус: `new`, `confirmed`, `shipped`, `done`, `canceled`. `payment` фильтрует по способу оплаты.

**Параметры**

| Параметр | Где | Тип | Обязательный | Описание |
|---|---|---|---|---|
| `id` | path | `string` | Да | Идентификатор бота. |
| `status` | query | `string` | Нет | Фильтр по статусу заказа. |
| `payment` | query | `string` | Нет | Фильтр по способу оплаты. |

**Параметры пути**

```json
{
  "id": "5"
}
```

**Параметры запроса**

```json
{
  "status": "new"
}
```

**Пример ответа**

```json
[
  {
    "id": "18",
    "status": "new",
    "total": "1250000",
    "items": [
      {
        "title": "کفش ورزشی",
        "qty": 1
      }
    ],
    "createdAt": "2026-10-30T09:30:00.000Z"
  }
]
```

**Ошибки**

| HTTP | Код | Описание |
|---|---|---|
| 401 | `unauthorized` | API-ключ недействителен или истёк. |
| 403 | `insufficient_scope` | У API-ключа нет необходимой области доступа. |
| 404 | `not_found` | Бот не найден или не принадлежит вам. |

</div>
</details>


<a id="bot-shop-stats"></a>
<details>
<summary><code>GET</code> <b>Статистика магазина бота</b> — <code>/botbuilder/bots/{id}/shop/stats</code></summary>

<div>

`GET /botbuilder/bots/{id}/shop/stats`

Права ключа: `bot.read` · Песочница: Нет

Суммарные заказы и продажи.

Суммы — в риалах, строками.

**Параметры**

| Параметр | Где | Тип | Обязательный | Описание |
|---|---|---|---|---|
| `id` | path | `string` | Да | Идентификатор бота. |

**Параметры пути**

```json
{
  "id": "5"
}
```

**Пример ответа**

```json
{
  "orders": 42,
  "revenue": "52000000",
  "pending": 3
}
```

**Ошибки**

| HTTP | Код | Описание |
|---|---|---|
| 401 | `unauthorized` | API-ключ недействителен или истёк. |
| 403 | `insufficient_scope` | У API-ключа нет необходимой области доступа. |
| 404 | `not_found` | Бот не найден или не принадлежит вам. |

</div>
</details>


<a id="bot-send"></a>
<details>
<summary><code>POST</code> <b>Отправка сообщения от бота</b> — <code>/botbuilder/bots/{id}/send</code></summary>

<div>

`POST /botbuilder/bots/{id}/send`

Права ключа: `bot.send` · Песочница: Нет

Отправляет сообщение или медиа одному подписчику (или всем).

Отправка всегда асинхронна и идёт через очередь. Для одного получателя в ответе есть `recipient`. Отправка `all` разрешена только ботам с активной подпиской.

**Примечание:** подписчик должен был ранее запустить бота.

**Параметры**

| Параметр | Где | Тип | Обязательный | Описание |
|---|---|---|---|---|
| `id` | path | `string` | Да | Идентификатор бота. |
| `to` | body | `object` | Да | Получатель; ровно одно из `chatId`, `ref` (метка ссылки вступления), `phone` (номер, зарегистрированный в боте) или `all: true` (все подписчики). |
| `message` | body | `object` | Да | `{ text?, parseMode?: HTML\|Markdown, buttons?, media?: {type, url}, silent? }`; обязателен текст или медиа (текст ≤4000 символов, подпись ≤1000). Кнопки — массив рядов (в каждом ряду от 1 до 4 кнопок с `url` или `callback`), а адрес медиа должен быть https. |
| `Idempotency-Key` | header | `string` | Нет | Уникальный ключ (не более 100 символов). Повторная отправка с тем же ключом не создаёт дублирующую задачу, а возвращает предыдущий результат. |

**Параметры пути**

```json
{
  "id": "5"
}
```

**Заголовки**

```json
{
  "Idempotency-Key": "order-18-shipped"
}
```

**Пример запроса**

```json
{
  "to": {
    "phone": "09121234567"
  },
  "message": {
    "text": "سفارش شما ارسال شد ✅",
    "buttons": [
      [
        {
          "text": "پیگیری",
          "url": "https://shop.example.com/track/18"
        }
      ]
    ]
  }
}
```

**Пример ответа**

```json
{
  "queued": 1,
  "recipient": {
    "ref": "ig-campaign",
    "chatId": "123456"
  }
}
```

**Ошибки**

| HTTP | Код | Описание |
|---|---|---|
| 401 | `unauthorized` | API-ключ недействителен или истёк. |
| 403 | `insufficient_scope` | У API-ключа нет необходимой области доступа. |
| 400 | `validation_error` | Некорректные входные данные (подробности в ответе). |
| 404 | `not_found` | Бот или подписчик не найден или не принадлежит вам. |
| 409 | `conflict` | Подписка бота истекла. |

</div>
</details>


<a id="bot-otp"></a>
<details>
<summary><code>POST</code> <b>Отправка кода подтверждения от бота</b> — <code>/botbuilder/bots/{id}/otp</code></summary>

<div>

`POST /botbuilder/bots/{id}/otp`

Права ключа: `bot.send` · Песочница: Нет

Создаёт числовой код, отправляет его подписчику и возвращает сам код.

Для подтверждения входа через бота вместо SMS. `length` — от 4 до 8, `template` — текст с `{code}`. Сравнивать код с вводом пользователя должны вы сами; срок действия по умолчанию — несколько минут (`expiresInSec`).

**Параметры**

| Параметр | Где | Тип | Обязательный | Описание |
|---|---|---|---|---|
| `id` | path | `string` | Да | Идентификатор бота. |
| `to` | body | `object` | Да | Получатель; ровно одно из `chatId`, `ref` (метка ссылки вступления), `phone` (номер, зарегистрированный в боте) или `all: true` (все подписчики). |
| `length` | body | `integer` | Нет | Количество цифр (от 4 до 8). |
| `template` | body | `string` | Нет | Текст сообщения, содержащий `{code}`. |
| `Idempotency-Key` | header | `string` | Нет | Уникальный ключ (не более 100 символов). Повторная отправка с тем же ключом не создаёт дублирующую задачу, а возвращает предыдущий результат. |

**Параметры пути**

```json
{
  "id": "5"
}
```

**Пример запроса**

```json
{
  "to": {
    "phone": "09121234567"
  },
  "length": 6
}
```

**Пример ответа**

```json
{
  "queued": 1,
  "code": "482910",
  "expiresInSec": 300,
  "recipient": {
    "ref": null,
    "chatId": "123456"
  }
}
```

**Ошибки**

| HTTP | Код | Описание |
|---|---|---|
| 401 | `unauthorized` | API-ключ недействителен или истёк. |
| 403 | `insufficient_scope` | У API-ключа нет необходимой области доступа. |
| 400 | `validation_error` | Некорректные входные данные (подробности в ответе). |
| 404 | `not_found` | Бот или подписчик не найден или не принадлежит вам. |

</div>
</details>
