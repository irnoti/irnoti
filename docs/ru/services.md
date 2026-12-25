# Заказ услуг (региональные, целевые, мессенджеры, голосовые, международные)

[← Все категории](README.md) · [فارسی](../fa/services.md) · [English](../en/services.md) · [العربية](../ar/services.md) · [Türkçe](../tr/services.md) · **Русский**

<div>

Нажмите на элемент, чтобы раскрыть его.

</div>

<a id="services-quickstart"></a>
<details>
<summary>📘 <b>Руководство по заказу услуг</b></summary>

<div>

Пути `/services/{product}` — это единый сценарий для специальных рассылок: **regional** (региональная), **targeted** (целевая), **peyamap** (Peyamap), **lbs** (по местоположению), **smart** (умная), **messenger** (мессенджеры), **voice** (голосовая) и **international** (международная).

1. Прочитайте `GET /services/availability` и `GET /services/prices`.
2. Получите цену через `POST /services/{product}/quote` (средства не списываются).
3. Оформите заказ через `POST /services/{product}`.
4. Отслеживайте его через `GET /services/{product}/{id}` или обновите статус от провайдера через `/refresh`.

Для некоторых продуктов требуется включить функцию для аккаунта и пройти верификацию личности.

</div>
</details>


<a id="services-availability"></a>
<details>
<summary><code>GET</code> <b>Активные сервисы</b> — <code>/services/availability</code></summary>

<div>

`GET /services/availability`

Права ключа: `sms.read` · Песочница: Нет

Какие сервисы заказов доступны.

Продукты: `regional`, `targeted`, `peyamap`, `lbs`, `keywords`, `p2p`, `voicefile`, `voiceupload`, `smart`, `messenger`, `voice`, `international`.

**Пример ответа**

```json
{
  "regional": true,
  "voice": true
}
```

</div>
</details>


<a id="services-prices"></a>
<details>
<summary><code>GET</code> <b>Тарифы сервисов</b> — <code>/services/prices</code></summary>

<div>

`GET /services/prices`

Права ключа: `sms.read` · Песочница: Нет

Цена за единицу каждого продукта для вашей группы пользователей.

Суммы указаны в риалах строками. Тарифы для международных направлений — в `GET /services/international/rates`.

**Пример ответа**

```json
{
  "regional": "260",
  "targeted": "300"
}
```

</div>
</details>


<a id="services-intl-rates"></a>
<details>
<summary><code>GET</code> <b>Тариф международных SMS</b> — <code>/services/international/rates</code></summary>

<div>

`GET /services/international/rates`

Права ключа: `sms.read` · Песочница: Нет

Направления и цена каждой части SMS.

Перед `POST /services/international` посмотрите тариф направления в этом списке.

**Пример ответа**

```json
{
  "items": [
    {
      "code": "TR",
      "name": "ترکیه",
      "pricePerPart": "900"
    }
  ]
}
```

</div>
</details>


<a id="services-voicefiles"></a>
<details>
<summary><code>GET</code> <b>Готовые голосовые сообщения</b> — <code>/services/voicefile/files</code></summary>

<div>

`GET /services/voicefile/files`

Права ключа: `sms.read` · Песочница: Нет

Список готовых к воспроизведению голосовых сообщений с `fileId` и названием.

Передайте `fileId` в `POST /services/voicefile`, чтобы оно было воспроизведено при звонке на каждый номер.

**Пример ответа**

```json
[
  {
    "fileId": 12,
    "title": "یادآوری قسط"
  }
]
```

</div>
</details>


<a id="services-smart-apps"></a>
<details>
<summary><code>GET</code> <b>Приложения уведомлений для умной отправки</b> — <code>/services/smart/apps</code></summary>

<div>

`GET /services/smart/apps`

Права ключа: `sms.read` · Песочница: Нет

Ваши собственные приложения с SDK, из которых умная отправка рассылает уведомления.

Передайте `id` в поле `appId` заказа `smart`.

**Пример ответа**

```json
[
  {
    "id": "3",
    "name": "اپ فروشگاه"
  }
]
```

</div>
</details>


<a id="services-route"></a>
<details>
<summary><code>GET</code> <b>Линия отправки сервиса</b> — <code>/services/{product}/route</code></summary>

<div>

`GET /services/{product}/route`

Права ключа: `sms.read` · Песочница: Нет

Выбираете ли вы линию отправки для этого сервиса сами и из каких линий.

Только для `regional`, `targeted`, `peyamap`, `keywords` и `p2p`. Если `pickLine` равно true, передайте одну из `lines` в поле `lineNumber` заказа; иначе линию определяет администрация.

**Параметры**

| Параметр | Где | Тип | Обязательный | Описание |
|---|---|---|---|---|
| `product` | path | `string` | Да |  |

**Пример ответа**

```json
{
  "routed": true,
  "pickLine": true,
  "lines": [
    "30001234"
  ],
  "defaultLine": null
}
```

</div>
</details>


<a id="services-audience"></a>
<details>
<summary><code>GET</code> <b>Количество доступных контактов</b> — <code>/services/{product}/audience</code></summary>

<div>

`GET /services/{product}/audience`

Права ключа: `sms.read` · Песочница: Нет

Для региональной и целевой рассылки возвращает количество людей в базе провайдера, соответствующих фильтру.

Параметры запроса: `province`, `city`, `gender` (male|female), `operator` (mci|irancell|rightel), `ageFrom`, `ageTo`, `postalCode` (от 3 до 5 цифр, для `peyamap`). Если провайдер не может сообщить число, `total` равно null.

**Параметры**

| Параметр | Где | Тип | Обязательный | Описание |
|---|---|---|---|---|
| `product` | path | `string` | Да |  |

**Пример ответа**

```json
{
  "total": 832572
}
```

</div>
</details>


<a id="services-quote"></a>
<details>
<summary><code>POST</code> <b>Оценка стоимости заказа</b> — <code>/services/{product}/quote</code></summary>

<div>

`POST /services/{product}/quote`

Права ключа: `sms.read` · Песочница: Нет

Возвращает стоимость заказа без его оформления и без списания средств.

Тело запроса такое же, как при оформлении заказа того же продукта. Продукт: `regional`, `targeted`, `peyamap`, `lbs`, `keywords`, `p2p`, `voicefile`, `voiceupload`, `smart`, `messenger`, `voice` или `international`. Если сервис не активен для пользователя, вы получите ошибку доступа.

**Параметры**

| Параметр | Где | Тип | Обязательный | Описание |
|---|---|---|---|---|
| `product` | path | `string` | Да | Название продукта. |
| `text` | body | `string` | Да | Текст сообщения (до 900 символов; голосовое — до 300). |

**Параметры пути**

```json
{
  "product": "regional"
}
```

**Пример запроса**

```json
{
  "province": "تهران",
  "count": 1000,
  "text": "تخفیف ویژه"
}
```

**Пример ответа**

```json
{
  "quantity": 1000,
  "unitPrice": "260",
  "total": "260000"
}
```

**Ошибки**

| HTTP | Код | Описание |
|---|---|---|
| 400 | `validation_error` | Некорректные параметры продукта. |

</div>
</details>


<a id="services-create"></a>
<details>
<summary><code>POST</code> <b>Оформление заказа услуги</b> — <code>/services/{product}</code></summary>

<div>

`POST /services/{product}`

Права ключа: `sms.send` · Песочница: Нет

Оформляет заказ и списывает стоимость из кошелька.

Поля тела зависят от продукта: `regional` (`province`, `city?`, `count`, `text`, `scheduledAt?`, `lineNumber?` — только когда администратор разрешил пользователю выбирать линию), `targeted` (фильтры аудитории, такие как `gender`, `ageFrom`, `ageTo`, `province`, `operator`, `job` + `count`, `text`), `peyamap` (`operator`, `areas[]`, `text`), `voiceupload` (`mediaId` аудиофайла, загруженного через `POST /media?purpose=voice_message`, `recipients[]`, `note?`; оператор отправляет вручную, и заказ остаётся в статусе `processing` до завершения), `voicefile` (`fileId` из `GET /services/voicefile/files`, `recipients[]`; оплата за каждый звонок, функция `voice`), `keywords` (`text` с %имя_переменной%, `rows[]` с `mobile` и `vars`, `lineNumber?`), `p2p` (`peers[]`, каждый с `text` и `recipients[]`; каждый peer создаёт отдельный заказ, а ответ — `{orders}`), `lbs` (`text`, `count`, `latitude`, `longitude`, `radius` от 200 до 50000 метров, `startsAt`, `endsAt` в формате ISO, `address?`, `moment?` со значениями `enter|present|exit`, `gender?` — `all|male|female`, `device?` — `all|android|ios`, `ageFrom?`, `ageTo?`), `smart` (`recipients[]`, `text` SMS, `appId`, `pushTitle?`, `pushBody?`, `waitMinutes` от 5 до 1440, `seenBy` — `delivered|clicked`; сначала уведомление в приложении, а по истечении срока — SMS только тем, кто не увидел, без предварительного списания) и `voice` / `international` (`recipients[]` до 10 000 номеров + `text`) и `messenger` (`channel`, `recipients[]`, `text`). Количество для региональной/целевой рассылки — от 100 до 1 000 000. Лимит: 30 заказов в минуту.

**Параметры**

| Параметр | Где | Тип | Обязательный | Описание |
|---|---|---|---|---|
| `product` | path | `string` | Да | Название продукта. |
| `text` | body | `string` | Да | Текст сообщения. |
| `count` | body | `integer` | Нет | Количество получателей (региональная/целевая). |
| `recipients` | body | `string[]` | Нет | Номера (smart, voice, messenger, international). |
| `scheduledAt` | body | `string` | Нет | Время отправки в формате ISO 8601 (UTC). |

**Параметры пути**

```json
{
  "product": "smart"
}
```

**Пример запроса**

```json
{
  "recipients": [
    "09121234567"
  ],
  "text": "سلام"
}
```

**Пример ответа**

```json
{
  "id": "61",
  "status": "pending"
}
```

**Ошибки**

| HTTP | Код | Описание |
|---|---|---|
| 402 | `insufficient_balance` | Недостаточно средств. |
| 403 | `kyc_required` | Требуется верификация личности. |

</div>
</details>


<a id="services-list"></a>
<details>
<summary><code>GET</code> <b>Заказы одного сервиса</b> — <code>/services/{product}</code></summary>

<div>

`GET /services/{product}`

Права ключа: `sms.read` · Песочница: Нет

Ваши заказы по одному продукту.

Неизвестный продукт возвращает 404.

**Параметры**

| Параметр | Где | Тип | Обязательный | Описание |
|---|---|---|---|---|
| `product` | path | `string` | Да | Название продукта. |

**Параметры пути**

```json
{
  "product": "smart"
}
```

**Пример ответа**

```json
{
  "items": [
    {
      "id": "61",
      "status": "delivered"
    }
  ]
}
```

**Ошибки**

| HTTP | Код | Описание |
|---|---|---|
| 404 | `not_found` | Неизвестный продукт. |

</div>
</details>


<a id="services-get"></a>
<details>
<summary><code>GET</code> <b>Сведения о заказе</b> — <code>/services/{product}/{id}</code></summary>

<div>

`GET /services/{product}/{id}`

Права ключа: `sms.read` · Песочница: Нет

Статус одного заказа.

Чтобы обновить статус от провайдера, вызовите `POST /services/{product}/{id}/refresh`, а для отмены — `POST /services/{product}/{id}/cancel` (область `sms.send`).

**Параметры**

| Параметр | Где | Тип | Обязательный | Описание |
|---|---|---|---|---|
| `product` | path | `string` | Да | Название продукта. |
| `id` | path | `string` | Да | Идентификатор заказа. |

**Параметры пути**

```json
{
  "product": "smart",
  "id": "61"
}
```

**Пример ответа**

```json
{
  "id": "61",
  "status": "delivered"
}
```

**Ошибки**

| HTTP | Код | Описание |
|---|---|---|
| 404 | `not_found` | Заказ не найден. |

</div>
</details>


<a id="services-refresh"></a>
<details>
<summary><code>POST</code> <b>Обновление статуса заказа</b> — <code>/services/{product}/{id}/refresh</code></summary>

<div>

`POST /services/{product}/{id}/refresh`

Права ключа: `sms.read` · Песочница: Нет

Заново запрашивает статус заказа у поставщика.

Для случаев, когда вы ждёте результата заказа. Продукты — те же значения, что в `GET /services/availability`.

**Параметры**

| Параметр | Где | Тип | Обязательный | Описание |
|---|---|---|---|---|
| `product` | path | `string` | Да | Тип продукта. |
| `id` | path | `string` | Да | Идентификатор заказа. |

**Параметры пути**

```json
{
  "product": "targeted",
  "id": "15"
}
```

**Пример ответа**

```json
{
  "id": "15",
  "status": "processing"
}
```

**Ошибки**

| HTTP | Код | Описание |
|---|---|---|
| 401 | `unauthorized` | API-ключ недействителен или истёк. |
| 403 | `insufficient_scope` | У API-ключа нет необходимой области доступа. |
| 404 | `not_found` | Заказ не найден или не принадлежит вам. |

</div>
</details>


<a id="services-cancel"></a>
<details>
<summary><code>POST</code> <b>Отмена заказа</b> — <code>/services/{product}/{id}/cancel</code></summary>

<div>

`POST /services/{product}/{id}/cancel`

Права ключа: `sms.send` · Песочница: Нет

Отменяет ещё не выполненный заказ и возвращает стоимость.

Отменить можно только заказы в ожидании.

**Параметры**

| Параметр | Где | Тип | Обязательный | Описание |
|---|---|---|---|---|
| `product` | path | `string` | Да | Тип продукта. |
| `id` | path | `string` | Да | Идентификатор заказа. |

**Параметры пути**

```json
{
  "product": "targeted",
  "id": "15"
}
```

**Пример ответа**

```json
{
  "id": "15",
  "status": "cancelled",
  "refunded": "250000"
}
```

**Ошибки**

| HTTP | Код | Описание |
|---|---|---|
| 401 | `unauthorized` | API-ключ недействителен или истёк. |
| 403 | `insufficient_scope` | У API-ключа нет необходимой области доступа. |
| 404 | `not_found` | Заказ не найден или не принадлежит вам. |
| 409 | `conflict` | Заказ уже нельзя отменить. |

</div>
</details>
