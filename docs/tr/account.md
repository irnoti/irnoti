# Hesap ve bakiye

[← Tüm kategoriler](README.md) · [فارسی](../fa/account.md) · [English](../en/account.md) · [العربية](../ar/account.md) · **Türkçe** · [Русский](../ru/account.md)

<div>

Açmak için bir öğeye tıklayın.

</div>

<a id="get-wallet"></a>
<details>
<summary><code>GET</code> <b>Bakiye</b> — <code>/wallet</code></summary>

<div>

`GET /wallet`

Anahtar yetkisi: `wallet.read` · Sandbox: Hayır

Riyal cinsinden cüzdan bakiyesi.

Hassasiyet kaybolmasın diye tutarlar her zaman riyal cinsinden tam sayı olarak ve dize biçiminde döndürülür.

**Yanıt alanları:** `balance` riyal cinsinden cüzdan bakiyesi (dize) ve `currency` her zaman `IRR`.

**Örnek yanıt**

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
<summary><code>GET</code> <b>Cüzdan işlemleri</b> — <code>/wallet/transactions</code></summary>

<div>

`GET /wallet/transactions`

Anahtar yetkisi: `wallet.read` · Sandbox: Hayır

Mali işlem geçmişi (yükleme, kesinti, iade).

`page`/`pageSize` ile sayfalanır; bunlar olmadan yakın geçmişin tamamı döner. Tutarlar riyal cinsinden dizedir, tarihler UTC (ISO 8601).

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `page` | query | `integer` | Hayır | Sayfa numarası. |
| `pageSize` | query | `integer` | Hayır | Sayfa boyutu. |

**Sorgu parametreleri**

```json
{
  "page": "1",
  "pageSize": "20"
}
```

**Örnek yanıt**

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

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |

</div>
</details>
