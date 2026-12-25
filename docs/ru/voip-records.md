# VoIP: запись разговоров и голосовые сообщения

[← Все категории](README.md) · [فارسی](../fa/voip-records.md) · [English](../en/voip-records.md) · [العربية](../ar/voip-records.md) · [Türkçe](../tr/voip-records.md) · **Русский**

<div>

Нажмите на элемент, чтобы раскрыть его.

</div>

<a id="voip-rec-list"></a>
<details>
<summary><code>GET</code> <b>Записи и голосовые сообщения</b> — <code>/voip/recordings</code></summary>

<div>

`GET /voip/recordings`

Права ключа: `sms.read` · Песочница: Нет

Записи разговоров и голосовая почта.

`kind=call|voicemail`, `unheard=1` — только непрослушанные, `search` — по номеру и тексту расшифровки.

**Параметры**

| Параметр | Где | Тип | Обязательный | Описание |
|---|---|---|---|---|
| `kind` | query | `string` | Нет | `call` или `voicemail`. |
| `search` | query | `string` | Нет | Поисковая фраза (от 2 до 100 символов). |
| `before` | query | `string` | Нет | Только идентификаторы меньше указанного. |
| `unheard` | query | `string` | Нет | `1` или `true`. |

**Параметры запроса**

```json
{
  "kind": "voicemail",
  "unheard": "1"
}
```

**Пример ответа**

```json
[
  {
    "id": "33",
    "kind": "voicemail",
    "from": "09121234567",
    "durationSec": 24,
    "heard": false,
    "transcript": null,
    "createdAt": "2026-10-30T09:12:00.000Z"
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


<a id="voip-rec-get"></a>
<details>
<summary><code>GET</code> <b>Сведения о записи</b> — <code>/voip/recordings/{id}</code></summary>

<div>

`GET /voip/recordings/{id}`

Права ключа: `sms.read` · Песочница: Нет

Параметры одной записи или голосового сообщения.

Аудиофайл получают по временной ссылке (`link`).

**Параметры**

| Параметр | Где | Тип | Обязательный | Описание |
|---|---|---|---|---|
| `id` | path | `string` | Да | Идентификатор записи. |

**Параметры пути**

```json
{
  "id": "33"
}
```

**Пример ответа**

```json
{
  "id": "33",
  "kind": "voicemail",
  "durationSec": 24,
  "transcript": null
}
```

**Ошибки**

| HTTP | Код | Описание |
|---|---|---|
| 401 | `unauthorized` | API-ключ недействителен или истёк. |
| 403 | `insufficient_scope` | У API-ключа нет необходимой области доступа. |
| 404 | `not_found` | Запись не найдена или не принадлежит вам. |

</div>
</details>


<a id="voip-rec-link"></a>
<details>
<summary><code>POST</code> <b>Временная ссылка для прослушивания</b> — <code>/voip/recordings/{id}/link</code></summary>

<div>

`POST /voip/recordings/{id}/link`

Права ключа: `sms.read` · Песочница: Нет

Краткосрочный адрес без ключа для воспроизведения файла.

Ссылка истекает после `expiresAt`; создавайте её для конечного пользователя, а не для постоянного хранения.

**Параметры**

| Параметр | Где | Тип | Обязательный | Описание |
|---|---|---|---|---|
| `id` | path | `string` | Да | Идентификатор записи. |

**Параметры пути**

```json
{
  "id": "33"
}
```

**Пример ответа**

```json
{
  "url": "/api/v1/public/voip-recordings/tok_abc",
  "expiresAt": "2026-10-30T10:30:00.000Z"
}
```

**Ошибки**

| HTTP | Код | Описание |
|---|---|---|
| 401 | `unauthorized` | API-ключ недействителен или истёк. |
| 403 | `insufficient_scope` | У API-ключа нет необходимой области доступа. |
| 404 | `not_found` | Запись не найдена или не принадлежит вам. |

</div>
</details>


<a id="voip-rec-transcribe"></a>
<details>
<summary><code>POST</code> <b>Расшифровка записи</b> — <code>/voip/recordings/{id}/transcribe</code></summary>

<div>

`POST /voip/recordings/{id}/transcribe`

Права ключа: `sms.send` · Песочница: Нет

Преобразует запись в текст.

Стоимость списывается из кредитов ИИ. Лимит: 20 в минуту.

**Параметры**

| Параметр | Где | Тип | Обязательный | Описание |
|---|---|---|---|---|
| `id` | path | `string` | Да | Идентификатор записи. |

**Параметры пути**

```json
{
  "id": "33"
}
```

**Пример ответа**

```json
{
  "id": "33",
  "transcript": "سلام، لطفاً با من تماس بگیرید."
}
```

**Ошибки**

| HTTP | Код | Описание |
|---|---|---|
| 401 | `unauthorized` | API-ключ недействителен или истёк. |
| 403 | `insufficient_scope` | У API-ключа нет необходимой области доступа. |
| 404 | `not_found` | Запись не найдена или не принадлежит вам. |
| 402 | `insufficient_balance` | Недостаточно средств. |
| 429 | `rate_limited` | Превышен лимит количества запросов; повторите попытку по истечении времени `Retry-After`. |

</div>
</details>


<a id="voip-rec-delete"></a>
<details>
<summary><code>DELETE</code> <b>Удаление записи</b> — <code>/voip/recordings/{id}</code></summary>

<div>

`DELETE /voip/recordings/{id}`

Права ключа: `sms.send` · Песочница: Нет

Навсегда удаляет запись.

Ответ без тела (204).

**Параметры**

| Параметр | Где | Тип | Обязательный | Описание |
|---|---|---|---|---|
| `id` | path | `string` | Да | Идентификатор записи. |

**Параметры пути**

```json
{
  "id": "33"
}
```

**Ошибки**

| HTTP | Код | Описание |
|---|---|---|
| 401 | `unauthorized` | API-ключ недействителен или истёк. |
| 403 | `insufficient_scope` | У API-ключа нет необходимой области доступа. |
| 404 | `not_found` | Запись не найдена или не принадлежит вам. |

</div>
</details>
