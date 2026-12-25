# Account and credit

[← All categories](README.md) · [فارسی](../fa/account.md) · **English** · [العربية](../ar/account.md) · [Türkçe](../tr/account.md) · [Русский](../ru/account.md)

<div>

Click an item to open it.

</div>

<a id="get-wallet"></a>
<details>
<summary><code>GET</code> <b>Credit</b> — <code>/wallet</code></summary>

<div>

`GET /wallet`

Key scope: `wallet.read` · Sandbox: No

Wallet balance in rial.

Amounts are always returned as integers in rial, as strings, so that precision is not lost.

**Response fields:** `balance` wallet balance in rial (string) and `currency`, always `IRR`.

**Example response**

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
<summary><code>GET</code> <b>Wallet transactions</b> — <code>/wallet/transactions</code></summary>

<div>

`GET /wallet/transactions`

Key scope: `wallet.read` · Sandbox: No

History of financial transactions (top-up, deduction, refund).

Paginated with `page`/`pageSize`; without them the entire recent history is returned. Amounts are in rial, as strings; dates are UTC (ISO 8601).

**Parameters**

| Parameter | In | Type | Required | Description |
|---|---|---|---|---|
| `page` | query | `integer` | No | Page number. |
| `pageSize` | query | `integer` | No | Page size. |

**Query parameters**

```json
{
  "page": "1",
  "pageSize": "20"
}
```

**Example response**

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

**Errors**

| HTTP | Code | Description |
|---|---|---|
| 401 | `unauthorized` | The API key is invalid or expired. |
| 403 | `insufficient_scope` | The API key does not have the required scope. |

</div>
</details>
