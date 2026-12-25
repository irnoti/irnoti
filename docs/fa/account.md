# حساب و اعتبار

[← همهٔ دسته‌ها](README.md) · **فارسی** · [English](../en/account.md) · [العربية](../ar/account.md) · [Türkçe](../tr/account.md) · [Русский](../ru/account.md)

<div dir="rtl">

روی هر مورد بزنید تا باز شود.

</div>

<a id="get-wallet"></a>
<details>
<summary><code>GET</code> <b>اعتبار</b> — <code>/wallet</code></summary>

<div dir="rtl">

`GET /wallet`

دامنهٔ کلید: `wallet.read` · سندباکس: خیر

موجودی کیف پول به ریال.

مبلغ‌ها همیشه عدد صحیح به ریال و به‌صورت رشته برگردانده می‌شوند تا دقت از بین نرود.

**فیلدهای پاسخ:** `balance` موجودی کیف پول به ریال (رشته) و `currency` همیشه `IRR`.

**نمونهٔ پاسخ**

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
<summary><code>GET</code> <b>تراکنش‌های کیف پول</b> — <code>/wallet/transactions</code></summary>

<div dir="rtl">

`GET /wallet/transactions`

دامنهٔ کلید: `wallet.read` · سندباکس: خیر

تاریخچه تراکنش‌های مالی (شارژ، کسر، بازگشت).

با `page`/`pageSize` صفحه‌بندی می‌شود؛ بدون آن‌ها کل تاریخچه اخیر برمی‌گردد. مبالغ ریال و رشته‌اند، تاریخ‌ها UTC (ISO 8601).

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `page` | query | `integer` | خیر | شماره صفحه. |
| `pageSize` | query | `integer` | خیر | اندازه صفحه. |

**پارامترهای پرس‌وجو**

```json
{
  "page": "1",
  "pageSize": "20"
}
```

**نمونهٔ پاسخ**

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

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |

</div>
</details>
