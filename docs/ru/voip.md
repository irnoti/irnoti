# Звонки и VoIP

[← Все категории](README.md) · [فارسی](../fa/voip.md) · [English](../en/voip.md) · [العربية](../ar/voip.md) · [Türkçe](../tr/voip.md) · **Русский**

<div>

Нажмите на элемент, чтобы раскрыть его.

</div>

<a id="voip-quickstart"></a>
<details>
<summary>📘 <b>Быстрый старт звонков через API</b></summary>

<div>

С областью `sms.send` устанавливайте звонки, а с `sms.read` получайте отчёты.

```bash
curl -X POST https://api.irnoti.com/v1/voip/calls -H "Authorization: Bearer $API_KEY" -H "Content-Type: application/json" \
  -d '{"from":"09121234567","to":"02112345678"}'
```

Другие возможности под тем же префиксом: входящие маршруты (`/voip/routes`), голосовое меню (`/voip/ivrs`), временные условия (`/voip/time-conditions`), внутренние номера (`/voip/extensions`), кампании обзвона (`/voip/campaigns`), конференции (`/voip/conferences`), SIP-аккаунты (`/voip/sip-accounts`), записи (`/voip/recordings`), конструктор сценариев звонка (`/voip/flows`) и чёрный список (`/voip/blocklist`). Запись разговоров разрешена только при подтверждении, что стороны уведомлены.

</div>
</details>


<a id="voip-price"></a>
<details>
<summary><code>GET</code> <b>Тариф звонков</b> — <code>/voip/price</code></summary>

<div>

`GET /voip/price`

Права ключа: `sms.read` · Песочница: Нет

Цена минуты звонка для вас.

Сумма указана в риалах строкой.

**Пример ответа**

```json
{
  "price": "1200"
}
```

</div>
</details>


<a id="voip-call"></a>
<details>
<summary><code>POST</code> <b>Установление звонка (Click-to-Call)</b> — <code>/voip/calls</code></summary>

<div>

`POST /voip/calls`

Права ключа: `sms.send` · Песочница: Нет

Сначала звонит на `from` и после ответа соединяет с `to`.

Запись разговора разрешена только с `recordConsent: true` (система уведомляет обе стороны). Лимит: 20 запросов в минуту.

**Параметры**

| Параметр | Где | Тип | Обязательный | Описание |
|---|---|---|---|---|
| `from` | body | `string` | Да | Первый номер (от 10 до 15 цифр). |
| `to` | body | `string` | Да | Номер назначения. |
| `callerId` | body | `string` | Нет | Отображаемый номер из ваших линий. |
| `projectId` | body | `string` | Нет | Проект. |
| `record` | body | `boolean` | Нет | Запись разговора. |
| `recordConsent` | body | `boolean` | Нет | Подтверждение уведомления сторон о записи; обязательно при `record`. |

**Пример запроса**

```json
{
  "from": "09121234567",
  "to": "02112345678"
}
```

**Пример ответа**

```json
{
  "id": "501",
  "status": "ringing"
}
```

**Ошибки**

| HTTP | Код | Описание |
|---|---|---|
| 400 | `validation_error` | `record` без `recordConsent`. |
| 402 | `insufficient_balance` | Недостаточно средств. |

</div>
</details>


<a id="voip-calls"></a>
<details>
<summary><code>GET</code> <b>История звонков</b> — <code>/voip/calls</code></summary>

<div>

`GET /voip/calls`

Права ключа: `sms.read` · Песочница: Нет

Зарегистрированные звонки с фильтром по проекту.

Сводные отчёты находятся в `/voip/reports/summary` и `/voip/reports/calls`, а выгрузка в CSV — в `/voip/reports/calls.csv`.

**Параметры**

| Параметр | Где | Тип | Обязательный | Описание |
|---|---|---|---|---|
| `projectId` | query | `string` | Нет | Только один проект. |

**Пример ответа**

```json
{
  "items": [
    {
      "id": "501",
      "status": "answered",
      "durationSec": 62
    }
  ]
}
```

</div>
</details>


<a id="voip-otp"></a>
<details>
<summary><code>POST</code> <b>Голосовой код подтверждения</b> — <code>/voip/otp</code></summary>

<div>

`POST /voip/otp`

Права ключа: `sms.send` · Песочница: Нет

Зачитывает код подтверждения по телефонному звонку (`201`).

Подходит пользователям, которые не получают SMS. Лимит: 10 запросов в минуту.

**Пример запроса**

```json
{
  "to": "09121234567"
}
```

**Пример ответа**

```json
{
  "id": "510",
  "status": "queued"
}
```

**Ошибки**

| HTTP | Код | Описание |
|---|---|---|
| 402 | `insufficient_balance` | Недостаточно средств. |

</div>
</details>


<a id="voip-live"></a>
<details>
<summary><code>GET</code> <b>Активные звонки</b> — <code>/voip/live</code></summary>

<div>

`GET /voip/live`

Права ключа: `sms.read` · Песочница: Нет

Текущие звонки.

Для каждого активного звонка можно вызвать `POST /voip/calls/{id}/hangup`, `/hold`, `/transfer` или `/spy` (область `sms.send`).

**Пример ответа**

```json
{
  "items": [
    {
      "id": "501",
      "from": "0912…",
      "to": "021…",
      "startedAt": "2026-10-27T10:00:00.000Z"
    }
  ]
}
```

</div>
</details>
