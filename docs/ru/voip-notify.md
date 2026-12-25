# VoIP: уведомление о звонке и коды набора

[← Все категории](README.md) · [فارسی](../fa/voip-notify.md) · [English](../en/voip-notify.md) · [العربية](../ar/voip-notify.md) · [Türkçe](../tr/voip-notify.md) · **Русский**

<div>

Нажмите на элемент, чтобы раскрыть его.

</div>

<a id="voip-secret-list"></a>
<details>
<summary><code>GET</code> <b>Секреты подписи вебхуков</b> — <code>/voip/notify/secrets</code></summary>

<div>

`GET /voip/notify/secrets`

Права ключа: `sms.read` · Песочница: Нет

Секреты, которыми подписываются вебхук-уведомления о звонках.

Значение секрета не возвращается.

**Пример ответа**

```json
[
  {
    "id": "3",
    "name": "CRM",
    "createdAt": "2026-10-01T08:00:00.000Z"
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


<a id="voip-secret-create"></a>
<details>
<summary><code>POST</code> <b>Создание секрета подписи</b> — <code>/voip/notify/secrets</code></summary>

<div>

`POST /voip/notify/secrets`

Права ключа: `sms.send` · Песочница: Нет

Создаёт новый секрет и показывает его только один раз.

Если `value` не передан, секрет генерируется автоматически (от 16 до 200 символов). Лимит 20 в минуту.

**Параметры**

| Параметр | Где | Тип | Обязательный | Описание |
|---|---|---|---|---|
| `name` | body | `string` | Да | Название (≤60). |
| `value` | body | `string` | Нет | Собственное значение. |

**Пример запроса**

```json
{
  "name": "CRM"
}
```

**Пример ответа**

```json
{
  "id": "3",
  "name": "CRM",
  "value": "whsec_…"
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


<a id="voip-secret-delete"></a>
<details>
<summary><code>DELETE</code> <b>Удаление секрета подписи</b> — <code>/voip/notify/secrets/{id}</code></summary>

<div>

`DELETE /voip/notify/secrets/{id}`

Права ключа: `sms.send` · Песочница: Нет

Удаляет секрет.

Ответ без тела (204). Уведомления, которые его использовали, больше не подписываются.

**Параметры**

| Параметр | Где | Тип | Обязательный | Описание |
|---|---|---|---|---|
| `id` | path | `string` | Да | Идентификатор секрета. |

**Параметры пути**

```json
{
  "id": "3"
}
```

**Ошибки**

| HTTP | Код | Описание |
|---|---|---|
| 401 | `unauthorized` | API-ключ недействителен или истёк. |
| 403 | `insufficient_scope` | У API-ключа нет необходимой области доступа. |
| 404 | `not_found` | Секрет не найден или не принадлежит вам. |

</div>
</details>


<a id="voip-notify-jobs"></a>
<details>
<summary><code>GET</code> <b>Последние уведомления</b> — <code>/voip/notify/jobs</code></summary>

<div>

`GET /voip/notify/jobs`

Права ключа: `sms.read` · Песочница: Нет

Последние отправленные уведомления о звонках (вебхук, SMS, email).

Каждое уведомление — это сохранённая задача (один раз на каждый звонок и этап), которая выполняется с несколькими попытками. Звонок никогда её не ждёт.

**Пример ответа**

```json
[
  {
    "id": "41",
    "channel": "webhook",
    "status": "sent",
    "attempts": 1,
    "createdAt": "2026-10-30T09:00:00.000Z"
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


<a id="voip-da-list"></a>
<details>
<summary><code>GET</code> <b>Коды набора</b> — <code>/voip/dial-actions</code></summary>

<div>

`GET /voip/dial-actions`

Права ключа: `sms.read` · Песочница: Нет

Коды, набор которых на софтфоне запускает уведомление.

Например, набор `*77` во время звонка отправляет статус в CRM.

**Пример ответа**

```json
[
  {
    "id": "5",
    "code": "*77",
    "name": "اعلان به CRM",
    "enabled": true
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


<a id="voip-da-create"></a>
<details>
<summary><code>POST</code> <b>Создание кода набора</b> — <code>/voip/dial-actions</code></summary>

<div>

`POST /voip/dial-actions`

Права ключа: `sms.send` · Песочница: Нет

Новый код и уведомление.

Лимит 20 в минуту.

**Параметры**

| Параметр | Где | Тип | Обязательный | Описание |
|---|---|---|---|---|
| `code` | body | `string` | Да | Код набора (например, `*77`). |
| `name` | body | `string` | Да | Название (≤80). |
| `notify` | body | `object` | Да | Определение уведомления: канал (`webhook`, `sms` или `email`) и получатель. |
| `enabled` | body | `boolean` | Нет | Активен (по умолчанию true). |

**Пример запроса**

```json
{
  "code": "*77",
  "name": "اعلان به CRM",
  "notify": {
    "channel": "webhook",
    "url": "https://crm.example.com/hook",
    "secretId": "3"
  },
  "enabled": true
}
```

**Пример ответа**

```json
{
  "id": "5",
  "code": "*77"
}
```

**Ошибки**

| HTTP | Код | Описание |
|---|---|---|
| 401 | `unauthorized` | API-ключ недействителен или истёк. |
| 403 | `insufficient_scope` | У API-ключа нет необходимой области доступа. |
| 400 | `validation_error` | Некорректные входные данные (подробности в ответе). |
| 409 | `conflict` | Этот код уже определён. |
| 429 | `rate_limited` | Превышен лимит количества запросов; повторите попытку по истечении времени `Retry-After`. |

</div>
</details>


<a id="voip-da-update"></a>
<details>
<summary><code>PUT</code> <b>Редактирование кода набора</b> — <code>/voip/dial-actions/{id}</code></summary>

<div>

`PUT /voip/dial-actions/{id}`

Права ключа: `sms.send` · Песочница: Нет

Перезаписывает определение.

Ответ без тела (204).

**Параметры**

| Параметр | Где | Тип | Обязательный | Описание |
|---|---|---|---|---|
| `id` | path | `string` | Да | Идентификатор кода. |
| `code` | body | `string` | Да | Код набора (например, `*77`). |
| `name` | body | `string` | Да | Название (≤80). |
| `notify` | body | `object` | Да | Определение уведомления: канал (`webhook`, `sms` или `email`) и получатель. |
| `enabled` | body | `boolean` | Нет | Активен (по умолчанию true). |

**Параметры пути**

```json
{
  "id": "5"
}
```

**Пример запроса**

```json
{
  "code": "*77",
  "name": "اعلان به CRM",
  "notify": {
    "channel": "webhook",
    "url": "https://crm.example.com/hook",
    "secretId": "3"
  },
  "enabled": true
}
```

**Ошибки**

| HTTP | Код | Описание |
|---|---|---|
| 401 | `unauthorized` | API-ключ недействителен или истёк. |
| 403 | `insufficient_scope` | У API-ключа нет необходимой области доступа. |
| 400 | `validation_error` | Некорректные входные данные (подробности в ответе). |
| 404 | `not_found` | Код не найден или не принадлежит вам. |

</div>
</details>


<a id="voip-da-delete"></a>
<details>
<summary><code>DELETE</code> <b>Удаление кода набора</b> — <code>/voip/dial-actions/{id}</code></summary>

<div>

`DELETE /voip/dial-actions/{id}`

Права ключа: `sms.send` · Песочница: Нет

Удаляет код.

Ответ без тела (204).

**Параметры**

| Параметр | Где | Тип | Обязательный | Описание |
|---|---|---|---|---|
| `id` | path | `string` | Да | Идентификатор кода. |

**Параметры пути**

```json
{
  "id": "5"
}
```

**Ошибки**

| HTTP | Код | Описание |
|---|---|---|
| 401 | `unauthorized` | API-ключ недействителен или истёк. |
| 403 | `insufficient_scope` | У API-ключа нет необходимой области доступа. |
| 404 | `not_found` | Код не найден или не принадлежит вам. |

</div>
</details>
