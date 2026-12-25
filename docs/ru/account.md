# Аккаунт и баланс

[← Все категории](README.md) · [فارسی](../fa/account.md) · [English](../en/account.md) · [العربية](../ar/account.md) · [Türkçe](../tr/account.md) · **Русский**

<div>

Нажмите на элемент, чтобы раскрыть его.

</div>

<a id="get-wallet"></a>
<details>
<summary><code>GET</code> <b>Баланс</b> — <code>/wallet</code></summary>

<div>

`GET /wallet`

Права ключа: `wallet.read` · Песочница: Нет

Остаток кошелька в риалах.

Суммы всегда возвращаются целыми числами в риалах и в виде строки, чтобы не терять точность.

**Поля ответа:** `balance` — остаток кошелька в риалах (строка) и `currency` — всегда `IRR`.

**Пример ответа**

```json
{
  "balance": "1840000",
  "currency": "IRR"
}
```

</div>
</details>


<a id="wallet-transactions"></a>
<details>
<summary><code>GET</code> <b>Транзакции кошелька</b> — <code>/wallet/transactions</code></summary>

<div>

`GET /wallet/transactions`

Права ключа: `wallet.read` · Песочница: Нет

История финансовых операций (пополнения, списания, возвраты).

Постраничный вывод через `page`/`pageSize`; без них возвращается вся недавняя история. Суммы — в риалах строками, даты — UTC (ISO 8601).

**Параметры**

| Параметр | Где | Тип | Обязательный | Описание |
|---|---|---|---|---|
| `page` | query | `integer` | Нет | Номер страницы. |
| `pageSize` | query | `integer` | Нет | Размер страницы. |

**Параметры запроса**

```json
{
  "page": "1",
  "pageSize": "20"
}
```

**Пример ответа**

```json
{
  "items": [
    {
      "id": "5001",
      "type": "debit",
      "amount": "980",
      "balanceAfter": "499020",
      "description": "ارسال پیامک",
      "createdAt": "2026-10-30T10:20:00.000Z"
    }
  ],
  "total": 1
}
```

**Ошибки**

| HTTP | Код | Описание |
|---|---|---|
| 401 | `unauthorized` | API-ключ недействителен или истёк. |
| 403 | `insufficient_scope` | У API-ключа нет необходимой области доступа. |

</div>
</details>
