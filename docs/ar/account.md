# الحساب والرصيد

[← جميع الفئات](README.md) · [فارسی](../fa/account.md) · [English](../en/account.md) · **العربية** · [Türkçe](../tr/account.md) · [Русский](../ru/account.md)

<div dir="rtl">

انقر على أي عنصر لفتحه.

</div>

<a id="get-wallet"></a>
<details>
<summary><code>GET</code> <b>الرصيد</b> — <code>/wallet</code></summary>

<div dir="rtl">

`GET /wallet`

صلاحية المفتاح: `wallet.read` · البيئة التجريبية: لا

رصيد المحفظة بالريال.

تُعاد المبالغ دائمًا أعدادًا صحيحة بالريال وعلى شكل سلسلة نصية حفاظًا على الدقة.

**حقول الاستجابة:** `balance` رصيد المحفظة بالريال (سلسلة نصية) و`currency` دائمًا `IRR`.

**مثال الاستجابة**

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
<summary><code>GET</code> <b>معاملات المحفظة</b> — <code>/wallet/transactions</code></summary>

<div dir="rtl">

`GET /wallet/transactions`

صلاحية المفتاح: `wallet.read` · البيئة التجريبية: لا

سجل المعاملات المالية (الشحن، الخصم، الاسترداد).

تُقسَّم إلى صفحات بـ `page`/`pageSize`؛ وبدونهما يعود السجل الحديث كله. المبالغ بالريال وعلى شكل سلاسل نصية، والتواريخ UTC (ISO 8601).

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `page` | query | `integer` | لا | رقم الصفحة. |
| `pageSize` | query | `integer` | لا | حجم الصفحة. |

**معاملات الاستعلام**

```json
{
  "page": "1",
  "pageSize": "20"
}
```

**مثال الاستجابة**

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

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |

</div>
</details>
