# Брокер событий

[← Все категории](README.md) · [فارسی](../fa/broker.md) · [English](../en/broker.md) · [العربية](../ar/broker.md) · [Türkçe](../tr/broker.md) · **Русский**

<div>

Нажмите на элемент, чтобы раскрыть его.

</div>

<a id="broker-list"></a>
<details>
<summary><code>GET</code> <b>Список сервисов</b> — <code>/broker/bots</code></summary>

<div>

`GET /broker/bots`

Права ключа: `broker.read` · Песочница: Нет

Список зарегистрированных в брокере ссылок с сервисом, выделенной ссылкой и статусом.

`entitled` показывает, есть ли у вас сейчас доступ к брокеру. Когда подписка/дополнение не активны, ссылки переходят в состояние `suspended`, а после повторной активации автоматически восстанавливаются.

**Поля ответа:** `entitled` — текущий доступ к брокеру, `needsSubscription` — требуется подписка, `maxBots` — максимальное количество ботов и `bots` — список ботов.

**Поля каждого бота:**
- `id` — идентификатор бота в брокере; `service` — тип сервиса; `label` — отображаемое название; `username` — имя пользователя Telegram-бота (для остальных сервисов `null`).
- `link` — адрес брокера, который нужно использовать вместо основного адреса сервиса.
- `suspended` — `true` означает, что ссылка сейчас приостановлена (подписка/дополнение не активны) и запросы отклоняются.
- `syncing` — `true` означает, что состояние ссылки ещё не синхронизировано с вашим текущим доступом и вскоре будет исправлено автоматически.
- `syncError` — последняя ошибка синхронизации; в нормальном состоянии `null`.
- `webhookUrl` / `webhookSetAt` — адрес вебхука и время его установки; если не установлен — `null`.
- `createdAt` — время создания (ISO 8601, UTC).

**Пример ответа**

```json
{
  "entitled": true,
  "needsSubscription": false,
  "maxBots": 3,
  "bots": [
    {
      "id": "31",
      "service": "telegram",
      "label": "ربات فروشگاه",
      "username": "my_shop_bot",
      "link": "https://broker.irnoti.com/b3f9a1c2/9e1f0c…",
      "suspended": false,
      "syncing": false,
      "syncError": null,
      "webhookUrl": null,
      "webhookSetAt": null,
      "createdAt": "2026-10-12T08:00:00.000Z"
    }
  ]
}
```

</div>
</details>


<a id="broker-get"></a>
<details>
<summary><code>GET</code> <b>Просмотр бота</b> — <code>/broker/bots/{id}</code></summary>

<div>

`GET /broker/bots/{id}`

Права ключа: `broker.read` · Песочница: Нет

Сведения о боте, включая ссылку и зарегистрированный адрес вебхука.

**Поля каждого бота:**
- `id` — идентификатор бота в брокере; `service` — тип сервиса; `label` — отображаемое название; `username` — имя пользователя Telegram-бота (для остальных сервисов `null`).
- `link` — адрес брокера, который нужно использовать вместо основного адреса сервиса.
- `suspended` — `true` означает, что ссылка сейчас приостановлена (подписка/дополнение не активны) и запросы отклоняются.
- `syncing` — `true` означает, что состояние ссылки ещё не синхронизировано с вашим текущим доступом и вскоре будет исправлено автоматически.
- `syncError` — последняя ошибка синхронизации; в нормальном состоянии `null`.
- `webhookUrl` / `webhookSetAt` — адрес вебхука и время его установки; если не установлен — `null`.
- `createdAt` — время создания (ISO 8601, UTC).

**Параметры**

| Параметр | Где | Тип | Обязательный | Описание |
|---|---|---|---|---|
| `id` | path | `string` | Да | Идентификатор бота в брокере. |

**Параметры пути**

```json
{
  "id": "31"
}
```

**Пример ответа**

```json
{
  "id": "31",
  "label": "ربات فروشگاه",
  "username": "my_shop_bot",
  "link": "https://broker.irnoti.com/b3f9a1c2/9e1f0c…",
  "suspended": false,
  "syncing": false,
  "syncError": null,
  "webhookUrl": null,
  "webhookSetAt": null,
  "createdAt": "2026-10-12T08:00:00.000Z"
}
```

**Ошибки**

| HTTP | Код | Описание |
|---|---|---|
| 404 | `` | Бот не найден. |

</div>
</details>


<a id="broker-create"></a>
<details>
<summary><code>POST</code> <b>Регистрация сервиса</b> — <code>/broker/bots</code></summary>

<div>

`POST /broker/bots`

Права ключа: `broker.write` · Песочница: Нет

Выберите сервис, зарегистрируйте его токен или ключ и получите выделенную ссылку.

`service` — одно из значений `telegram` (по умолчанию), `gemini`, `openai`, `anthropic`, `groq`, `openrouter`, `mistral`, `deepseek`, `elevenlabs`, `github`, `stripe`, `sendgrid`. Учётные данные проверяются через брокер (Telegram — методом `getMe`, остальные — лёгким запросом к самому сервису) и хранятся в зашифрованном виде; в ответах они никогда не возвращаются. Подставьте ссылку вместо основного адреса сервиса и не передавайте заголовок аутентификации. Методы `request`, `updates` и `webhook` доступны только для `telegram`. API-ключ работает только тогда, когда ваша подписка включает возможности «Ключ веб-сервиса» и брокер.

**Поля ответа:** `id`, `service`, `label`, `username`, `link`, `webhookUrl` и `suspended` — как в списке ботов. Токен никогда не возвращается.

**Параметры**

| Параметр | Где | Тип | Обязательный | Описание |
|---|---|---|---|---|
| `service` | body | `string` | Нет | Тип сервиса; по умолчанию telegram. |
| `label` | body | `string` | Да | Произвольное название (не более 80 символов). |
| `token` | body | `string` | Да | Токен бота (от BotFather) или API-ключ сервиса. |

**Пример запроса**

```json
{
  "service": "openai",
  "label": "دستیار فروشگاه",
  "token": "sk-xxxxxxxxxxxxxxxxxxxxxxxxxxxx"
}
```

**Пример ответа**

```json
{
  "id": "31",
  "service": "openai",
  "label": "دستیار فروشگاه",
  "username": null,
  "link": "https://broker.irnoti.com/ok3f9a1c2/9e1f0c…",
  "webhookUrl": null,
  "suspended": false
}
```

**Ошибки**

| HTTP | Код | Описание |
|---|---|---|
| 400 | `invalid_token` | Целевой сервис не принял учётные данные. |
| 409 | `bot_limit` | Вы достигли максимального количества ссылок. |
| 409 | `bot_exists` | Этот бот уже зарегистрирован. |
| 403 | `subscription_required` | Для использования требуется активная подписка. |

</div>
</details>


<a id="broker-rename"></a>
<details>
<summary><code>PATCH</code> <b>Изменение названия</b> — <code>/broker/bots/{id}</code></summary>

<div>

`PATCH /broker/bots/{id}`

Права ключа: `broker.write` · Песочница: Нет

Измените отображаемое название бота.

Успешный ответ без тела (204).

**Параметры**

| Параметр | Где | Тип | Обязательный | Описание |
|---|---|---|---|---|
| `id` | path | `string` | Да | Идентификатор бота в брокере. |
| `label` | body | `string` | Да | Новое название. |

**Параметры пути**

```json
{
  "id": "31"
}
```

**Пример запроса**

```json
{
  "label": "ربات پشتیبانی"
}
```

</div>
</details>


<a id="broker-token"></a>
<details>
<summary><code>PUT</code> <b>Замена токена</b> — <code>/broker/bots/{id}/token</code></summary>

<div>

`PUT /broker/bots/{id}/token`

Права ключа: `broker.write` · Песочница: Нет

После создания нового токена в BotFather замените его для этого же бота.

Создаётся новая ссылка, предыдущая регистрация удаляется, а прежний вебхук очищается (настройте его заново).

**Ответ:** `link` — новый адрес брокера; старый адрес больше не работает.

**Параметры**

| Параметр | Где | Тип | Обязательный | Описание |
|---|---|---|---|---|
| `id` | path | `string` | Да | Идентификатор бота в брокере. |
| `token` | body | `string` | Да | Новый токен. |

**Параметры пути**

```json
{
  "id": "31"
}
```

**Пример запроса**

```json
{
  "token": "987654321:BBxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
}
```

**Пример ответа**

```json
{
  "link": "https://broker.irnoti.com/c7d2e4aa/1a2b3c…"
}
```

**Ошибки**

| HTTP | Код | Описание |
|---|---|---|
| 409 | `same_token` | Это тот же текущий токен. |

</div>
</details>


<a id="broker-rotate"></a>
<details>
<summary><code>POST</code> <b>Новая ссылка</b> — <code>/broker/bots/{id}/rotate</code></summary>

<div>

`POST /broker/bots/{id}/rotate`

Права ключа: `broker.write` · Песочница: Нет

Если ссылка утекла, создайте новую; старая перестанет работать.

**Ответ:** `link` — новый адрес брокера для того же токена; старый адрес больше не работает.

**Параметры**

| Параметр | Где | Тип | Обязательный | Описание |
|---|---|---|---|---|
| `id` | path | `string` | Да | Идентификатор бота в брокере. |

**Параметры пути**

```json
{
  "id": "31"
}
```

**Пример ответа**

```json
{
  "link": "https://broker.irnoti.com/b3f9a1c2/77aa00…"
}
```

</div>
</details>


<a id="broker-delete"></a>
<details>
<summary><code>DELETE</code> <b>Удаление бота</b> — <code>/broker/bots/{id}</code></summary>

<div>

`DELETE /broker/bots/{id}`

Права ключа: `broker.write` · Песочница: Нет

Удалите бота из брокера; ссылка и регистрация в брокере стираются.

Успешный ответ без тела (204). Сам бот в Telegram остаётся без изменений.

**Параметры**

| Параметр | Где | Тип | Обязательный | Описание |
|---|---|---|---|---|
| `id` | path | `string` | Да | Идентификатор бота в брокере. |

**Параметры пути**

```json
{
  "id": "31"
}
```

</div>
</details>


<a id="broker-request"></a>
<details>
<summary><code>POST</code> <b>Отправка запроса в Telegram</b> — <code>/broker/bots/{id}/request</code></summary>

<div>

`POST /broker/bots/{id}/request`

Права ключа: `broker.request` · Песочница: Нет

Выполняйте любой метод Bot API (sendMessage, sendPhoto, getChat, …) через брокер (только сервис telegram).

`method` — имя метода Telegram, `params` — его параметры (JSON). Ответ самого Telegram возвращается в `response`, а его HTTP-код — в `status`; ошибки Telegram приходят здесь же. Прямая загрузка файлов (multipart) не поддерживается; передайте `file_id` или URL либо работайте напрямую по ссылке бота. Методы `logOut` и `close` запрещены, а `setWebhook` / `deleteWebhook` регистрируются так же, как эндпоинты вебхука.

**Ответ:** `status` — HTTP-код, возвращённый целевым сервисом, и `response` — тело того же ответа (без изменений).

**Параметры**

| Параметр | Где | Тип | Обязательный | Описание |
|---|---|---|---|---|
| `id` | path | `string` | Да | Идентификатор бота в брокере. |
| `method` | body | `string` | Да | Имя метода Bot API. |
| `params` | body | `object` | Нет | Параметры метода. |

**Параметры пути**

```json
{
  "id": "31"
}
```

**Пример запроса**

```json
{
  "method": "sendMessage",
  "params": {
    "chat_id": 123456789,
    "text": "سلام از ایران 👋"
  }
}
```

**Пример ответа**

```json
{
  "status": 200,
  "response": {
    "ok": true,
    "result": {
      "message_id": 55,
      "chat": {
        "id": 123456789
      },
      "text": "سلام از ایران 👋"
    }
  }
}
```

**Ошибки**

| HTTP | Код | Описание |
|---|---|---|
| 400 | `invalid_method` | Имя метода недопустимо или запрещено. |
| 403 | `subscription_required` | Подписка или дополнение брокера не активны. |
| 503 | `broker_unavailable` | Не удалось подключиться к брокеру; повторите попытку чуть позже. |

</div>
</details>


<a id="broker-updates"></a>
<details>
<summary><code>POST</code> <b>Получение обновлений (Polling)</b> — <code>/broker/bots/{id}/updates</code></summary>

<div>

`POST /broker/bots/{id}/updates`

Права ключа: `broker.request` · Песочница: Нет

Читайте входящие сообщения бота (getUpdates) без сервера вебхуков.

Работает только когда вебхук не установлен (правило Telegram). Для подтверждения получения задайте `offset` равным последнему `update_id` + 1. `timeout` — до 25 секунд для long polling.

**Ответ:** `status` — HTTP-код, возвращённый целевым сервисом, и `response` — тело того же ответа (без изменений).

**Параметры**

| Параметр | Где | Тип | Обязательный | Описание |
|---|---|---|---|---|
| `id` | path | `string` | Да | Идентификатор бота в брокере. |
| `offset` | body | `number` | Нет | Идентификатор первого нужного обновления. |
| `limit` | body | `number` | Нет | От 1 до 100 (по умолчанию 100). |
| `timeout` | body | `number` | Нет | Секунды, не более 25. |
| `allowedUpdates` | body | `string[]` | Нет | Типы нужных обновлений. |

**Параметры пути**

```json
{
  "id": "31"
}
```

**Пример запроса**

```json
{
  "limit": 10,
  "timeout": 10
}
```

**Пример ответа**

```json
{
  "status": 200,
  "response": {
    "ok": true,
    "result": [
      {
        "update_id": 801,
        "message": {
          "message_id": 5,
          "text": "سلام",
          "chat": {
            "id": 123456789
          }
        }
      }
    ]
  }
}
```

**Ошибки**

| HTTP | Код | Описание |
|---|---|---|
| 200 | `` | Если вебхук активен, Telegram вернёт в response ошибку 409; сначала удалите вебхук. |

</div>
</details>


<a id="broker-webhook-get"></a>
<details>
<summary><code>GET</code> <b>Статус вебхука</b> — <code>/broker/bots/{id}/webhook</code></summary>

<div>

`GET /broker/bots/{id}/webhook`

Права ключа: `broker.read` · Песочница: Нет

Установленный адрес обратного вызова (вебхук) и состояние доставки по нему.

`url` — адрес вашего сервера (а не внутренний адрес брокера). `info` — ответ getWebhookInfo от Telegram (обновления в очереди, последняя ошибка).

**Поля ответа:** `url` — адрес вашего вебхука, `setAt` — время установки, `status` — HTTP-код Telegram и `info` — тело `getWebhookInfo`.

**Параметры**

| Параметр | Где | Тип | Обязательный | Описание |
|---|---|---|---|---|
| `id` | path | `string` | Да | Идентификатор бота в брокере. |

**Параметры пути**

```json
{
  "id": "31"
}
```

**Пример ответа**

```json
{
  "url": "https://shop.example.ir/telegram",
  "setAt": "2026-10-12T08:30:00.000Z",
  "status": 200,
  "info": {
    "ok": true,
    "result": {
      "url": "https://shop.example.ir/telegram",
      "pending_update_count": 0
    }
  }
}
```

</div>
</details>


<a id="broker-webhook-set"></a>
<details>
<summary><code>PUT</code> <b>Установка адреса обратного вызова (вебхука)</b> — <code>/broker/bots/{id}/webhook</code></summary>

<div>

`PUT /broker/bots/{id}/webhook`

Права ключа: `broker.write` · Песочница: Нет

Укажите адрес своего сервера; обновления Telegram будут отправляться на него методом POST через брокер.

Адрес должен быть публичным http/https (адреса внутренней сети отклоняются). Если передать `secretToken`, брокер будет отправлять его в заголовке `X-Telegram-Bot-Api-Secret-Token` каждого запроса, чтобы вы могли проверить подлинность. Адрес также отображается в панели. Ответ вашего сервера (например, inline-reply) передаётся обратно в Telegram.

**Ответ:** `status` — HTTP-код, возвращённый целевым сервисом, и `response` — тело того же ответа (без изменений).

**Параметры**

| Параметр | Где | Тип | Обязательный | Описание |
|---|---|---|---|---|
| `id` | path | `string` | Да | Идентификатор бота в брокере. |
| `url` | body | `string` | Да | Адрес вебхука вашего сервера. |
| `secretToken` | body | `string` | Нет | Не более 256 символов: латинские буквы, цифры, _ и -. |
| `allowedUpdates` | body | `string[]` | Нет | Например, ["message", "callback_query"]. |
| `dropPendingUpdates` | body | `boolean` | Нет | Удалить ожидающие обновления. |

**Параметры пути**

```json
{
  "id": "31"
}
```

**Пример запроса**

```json
{
  "url": "https://shop.example.ir/telegram",
  "secretToken": "my_secret_123"
}
```

**Пример ответа**

```json
{
  "status": 200,
  "response": {
    "ok": true,
    "result": true,
    "description": "Webhook was set"
  }
}
```

**Ошибки**

| HTTP | Код | Описание |
|---|---|---|
| 400 | `invalid_webhook_url` | Адрес некорректен или является внутренним. |

</div>
</details>


<a id="broker-webhook-delete"></a>
<details>
<summary><code>DELETE</code> <b>Удаление вебхука</b> — <code>/broker/bots/{id}/webhook</code></summary>

<div>

`DELETE /broker/bots/{id}/webhook`

Права ключа: `broker.write` · Песочница: Нет

Снимите вебхук (чтобы использовать getUpdates).

Необязательное тело: `{ "dropPendingUpdates": true }`.

**Ответ:** `status` — HTTP-код, возвращённый целевым сервисом, и `response` — тело того же ответа (без изменений).

**Параметры**

| Параметр | Где | Тип | Обязательный | Описание |
|---|---|---|---|---|
| `id` | path | `string` | Да | Идентификатор бота в брокере. |

**Параметры пути**

```json
{
  "id": "31"
}
```

**Пример ответа**

```json
{
  "status": 200,
  "response": {
    "ok": true,
    "result": true
  }
}
```

</div>
</details>


<a id="broker-move"></a>
<details>
<summary><code>POST</code> <b>Перенос бота в проект</b> — <code>/broker/bots/{id}/move</code></summary>

<div>

`POST /broker/bots/{id}/move`

Права ключа: `broker.write` · Песочница: Нет

Переносит бота в корпоративный проект.

Может только владелец аккаунта. После переноса участники проекта получают доступ к боту согласно своим ролям.

**Параметры**

| Параметр | Где | Тип | Обязательный | Описание |
|---|---|---|---|---|
| `id` | path | `string` | Да | Идентификатор бота. |
| `projectId` | body | `string` | Да | Идентификатор целевого проекта. |

**Параметры пути**

```json
{
  "id": "31"
}
```

**Пример запроса**

```json
{
  "projectId": "4"
}
```

**Пример ответа**

```json
{
  "id": "31",
  "projectId": "4"
}
```

**Ошибки**

| HTTP | Код | Описание |
|---|---|---|
| 401 | `unauthorized` | API-ключ недействителен или истёк. |
| 403 | `insufficient_scope` | У API-ключа нет необходимой области доступа. |
| 404 | `not_found` | Бот или проект не найден или не принадлежит вам. |

</div>
</details>
