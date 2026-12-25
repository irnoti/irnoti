# VoIP: отчёты и чёрный список

[← Все категории](README.md) · [فارسی](../fa/voip-reports.md) · [English](../en/voip-reports.md) · [العربية](../ar/voip-reports.md) · [Türkçe](../tr/voip-reports.md) · **Русский**

<div>

Нажмите на элемент, чтобы раскрыть его.

</div>

<a id="voip-rep-summary"></a>
<details>
<summary><code>GET</code> <b>Сводка звонков</b> — <code>/voip/reports/summary</code></summary>

<div>

`GET /voip/reports/summary`

Права ключа: `sms.read` · Песочница: Нет

Количество и длительность звонков за период.

Разбивка по направлению и статусу и общая стоимость.

**Параметры**

| Параметр | Где | Тип | Обязательный | Описание |
|---|---|---|---|---|
| `from` | query | `string (ISO 8601)` | Да | Начало периода. |
| `to` | query | `string (ISO 8601)` | Да | Конец периода. |

**Параметры запроса**

```json
{
  "from": "2026-10-01T00:00:00Z",
  "to": "2026-10-30T00:00:00Z"
}
```

**Пример ответа**

```json
{
  "total": 540,
  "answered": 410,
  "missed": 90,
  "failed": 40,
  "totalSeconds": 61200,
  "cost": "4200000"
}
```

**Ошибки**

| HTTP | Код | Описание |
|---|---|---|
| 401 | `unauthorized` | API-ключ недействителен или истёк. |
| 403 | `insufficient_scope` | У API-ключа нет необходимой области доступа. |
| 400 | `validation_error` | Некорректные входные данные (подробности в ответе). |

</div>
</details>


<a id="voip-rep-calls"></a>
<details>
<summary><code>GET</code> <b>Отчёт о звонках</b> — <code>/voip/reports/calls</code></summary>

<div>

`GET /voip/reports/calls`

Права ключа: `sms.read` · Песочница: Нет

Подробности каждого звонка (CDR) с фильтрами.

Для пагинации используйте `before`.

**Параметры**

| Параметр | Где | Тип | Обязательный | Описание |
|---|---|---|---|---|
| `from` | query | `string (ISO 8601)` | Да | Начало периода. |
| `to` | query | `string (ISO 8601)` | Да | Конец периода. |
| `direction` | query | `string` | Нет | `in`, `out` или `int`. |
| `status` | query | `string` | Нет | `ringing`, `answered`, `missed` или `failed`. |
| `cause` | query | `string` | Нет | Причина разъединения. |
| `region` | query | `string` | Нет | Регион. |
| `q` | query | `string` | Нет | Часть номера. |
| `before` | query | `string` | Нет | Только идентификаторы меньше указанного. |

**Параметры запроса**

```json
{
  "from": "2026-10-01T00:00:00Z",
  "to": "2026-10-30T00:00:00Z"
}
```

**Пример ответа**

```json
[
  {
    "id": "120",
    "direction": "out",
    "from": "02112345678",
    "to": "09121234567",
    "status": "answered",
    "durationSec": 62,
    "price": "1240",
    "startedAt": "2026-10-29T10:00:00.000Z"
  }
]
```

**Ошибки**

| HTTP | Код | Описание |
|---|---|---|
| 401 | `unauthorized` | API-ключ недействителен или истёк. |
| 403 | `insufficient_scope` | У API-ключа нет необходимой области доступа. |
| 400 | `validation_error` | Некорректные входные данные (подробности в ответе). |

</div>
</details>


<a id="voip-rep-csv"></a>
<details>
<summary><code>GET</code> <b>Выгрузка звонков в CSV</b> — <code>/voip/reports/calls.csv</code></summary>

<div>

`GET /voip/reports/calls.csv`

Права ключа: `sms.read` · Песочница: Нет

Тот же отчёт о звонках в виде CSV-файла.

Ответ — `text/csv` вложением с именем `calls.csv`. Лимит: 10 запросов в минуту.

**Параметры**

| Параметр | Где | Тип | Обязательный | Описание |
|---|---|---|---|---|
| `from` | query | `string (ISO 8601)` | Да | Начало периода. |
| `to` | query | `string (ISO 8601)` | Да | Конец периода. |
| `direction` | query | `string` | Нет | `in`, `out` или `int`. |
| `status` | query | `string` | Нет | `ringing`, `answered`, `missed` или `failed`. |
| `cause` | query | `string` | Нет | Причина разъединения. |
| `region` | query | `string` | Нет | Регион. |
| `q` | query | `string` | Нет | Часть номера. |

**Параметры запроса**

```json
{
  "from": "2026-10-01T00:00:00Z",
  "to": "2026-10-30T00:00:00Z"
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


<a id="voip-block-list"></a>
<details>
<summary><code>GET</code> <b>Чёрный список</b> — <code>/voip/blocklist</code></summary>

<div>

`GET /voip/blocklist`

Права ключа: `sms.read` · Песочница: Нет

Номера, звонки которых отклоняются.

Включает блокировки вашего аккаунта и глобальные блокировки.

**Пример ответа**

```json
[
  {
    "id": "9",
    "number": "09120000000",
    "reason": "مزاحم"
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


<a id="voip-block-add"></a>
<details>
<summary><code>POST</code> <b>Блокировка номера</b> — <code>/voip/blocklist</code></summary>

<div>

`POST /voip/blocklist`

Права ключа: `sms.send` · Песочница: Нет

Добавляет номер в чёрный список.

Входящий звонок с этого номера отклоняется, а исходящий на него не допускается.

**Параметры**

| Параметр | Где | Тип | Обязательный | Описание |
|---|---|---|---|---|
| `number` | body | `string` | Да | Номер (от 5 до 20 цифр). |
| `reason` | body | `string` | Нет | Причина (≤120). |

**Пример запроса**

```json
{
  "number": "09120000000",
  "reason": "مزاحم"
}
```

**Пример ответа**

```json
{
  "id": "9",
  "number": "09120000000"
}
```

**Ошибки**

| HTTP | Код | Описание |
|---|---|---|
| 401 | `unauthorized` | API-ключ недействителен или истёк. |
| 403 | `insufficient_scope` | У API-ключа нет необходимой области доступа. |
| 400 | `validation_error` | Некорректные входные данные (подробности в ответе). |

</div>
</details>


<a id="voip-block-remove"></a>
<details>
<summary><code>DELETE</code> <b>Разблокировка</b> — <code>/voip/blocklist/{id}</code></summary>

<div>

`DELETE /voip/blocklist/{id}`

Права ключа: `sms.send` · Песочница: Нет

Убирает номер из чёрного списка.

Ответ без тела (204).

**Параметры**

| Параметр | Где | Тип | Обязательный | Описание |
|---|---|---|---|---|
| `id` | path | `string` | Да | Идентификатор блокировки. |

**Параметры пути**

```json
{
  "id": "9"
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


<a id="voip-pricing-mine"></a>
<details>
<summary><code>GET</code> <b>VoIP-тариф моего аккаунта</b> — <code>/voip/pricing</code></summary>

<div>

`GET /voip/pricing`

Права ключа: `sms.read` · Песочница: Нет

Ваш тарифный план VoIP, ежемесячная цена сервера и статус оплаты.

Суммы указаны в риалах и передаются строками. Для поминутного тарифа звонков используйте `GET /voip/price`.

**Пример ответа**

```json
{
  "plan": "standard",
  "monthlyFee": "1500000",
  "paidUntil": "2026-11-30T00:00:00.000Z",
  "status": "active"
}
```

**Ошибки**

| HTTP | Код | Описание |
|---|---|---|
| 401 | `unauthorized` | API-ключ недействителен или истёк. |
| 403 | `insufficient_scope` | У API-ключа нет необходимой области доступа. |

</div>
</details>
