# رتبه سایت (افزونه وردپرس)

[← همهٔ دسته‌ها](README.md) · **پارسی** · [English](../en/rank.md) · [العربية](../ar/rank.md) · [Türkçe](../tr/rank.md) · [Русский](../ru/rank.md)

<div dir="rtl">

روی هر مورد بزنید تا باز شود.

</div>

<a id="rank-plugin-overview"></a>
<details>
<summary><code>GET</code> <b>امتیاز و رتبه سایت (افزونه)</b> — <code>/rank/plugin/overview</code></summary>

<div dir="rtl">

`GET /rank/plugin/overview`

دامنهٔ کلید: `rank.claim` · سندباکس: خیر

وضعیت ادعای مالکیت سایت، امتیاز، رتبه و مهم‌ترین اصلاح‌ها را برای یک دامنه برمی‌گرداند.

همه کاربران دو اصلاح می‌بینند؛ مالکی که پلن حرفه‌ای همان دامنه را دارد فهرست بلندتری می‌گیرد. کلید سندباکس رد می‌شود (خطای ۴۰۳). سقف ۳۰ درخواست در دقیقه.

**فیلدهای پاسخ:** `claimed` سایت به نام همین حساب ثبت است؛ `claimedByOther` سایت به نام حساب دیگری ثبت است؛ `measured` سایت سنجیده شده است (اگر `false` باشد امتیاز و رتبه‌ای نیست)؛ `score` امتیاز کیفیت فنی از ۱۰۰؛ `axes` امتیاز هر محور (`label` و `score`)؛ `rank.position` رتبه در میان همه سایت‌ها؛ `overall` امتیاز منصفانه کل؛ `fixes` مهم‌ترین اصلاح‌ها (`label` عنوان و `fix` راه رفع)؛ `moreFixes` تعداد اصلاح‌های دیگری که در پلن حرفه‌ای همان دامنه دیده می‌شود.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `domain` | query | `string` | بله | دامنه سایت، مثلاً `example.com`. |

**پارامترهای پرس‌وجو**

```json
{
  "domain": "example.com"
}
```

**نمونهٔ پاسخ**

```json
{
  "claimed": true,
  "claimedByOther": false,
  "measured": true,
  "score": 82,
  "axes": [
    {
      "label": "سرعت",
      "score": 74
    },
    {
      "label": "سئو",
      "score": 90
    }
  ],
  "rank": {
    "position": 1250
  },
  "overall": 78,
  "fixes": [
    {
      "label": "توضیحات متا",
      "fix": "برای صفحه اصلی توضیحات متا بنویسید."
    },
    {
      "label": "فشرده‌سازی",
      "fix": "فشرده‌سازی gzip یا brotli را روشن کنید."
    }
  ],
  "moreFixes": 5
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید دسترسی `rank.claim` ندارد. |
| 429 | `rate_limited` | از سقف درخواست در دقیقه بیشتر شده است. |

</div>
</details>


<a id="rank-plugin-claim-start"></a>
<details>
<summary><code>POST</code> <b>شروع ادعای مالکیت سایت</b> — <code>/rank/plugin/claim/start</code></summary>

<div dir="rtl">

`POST /rank/plugin/claim/start`

دامنهٔ کلید: `rank.claim` · سندباکس: خیر

توکن تگ متای `irnoti-site-verification` را برای صفحه اصلی سایت می‌دهد.

تگ را داخل `<head>` صفحه اصلی بگذارید و سپس `POST /rank/plugin/claim/check` را صدا بزنید:

```html
<meta name="irnoti-site-verification" content="TOKEN">
```

درخواست دوباره برای همان دامنه، همان توکن را برمی‌گرداند. کلید سندباکس رد می‌شود (خطای ۴۰۳). سقف ۱۰ درخواست در دقیقه.

**فیلدهای پاسخ:** `token` مقداری که در ویژگی `content` تگ متا قرار می‌گیرد.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `domain` | body | `string` | بله | دامنه سایت، مثلاً `example.com`. |

**نمونهٔ درخواست**

```json
{
  "domain": "example.com"
}
```

**نمونهٔ پاسخ**

```json
{
  "token": "3f9c2a7b8d1e4c5a"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید دسترسی `rank.claim` ندارد. |
| 429 | `rate_limited` | از سقف درخواست در دقیقه بیشتر شده است. |

</div>
</details>


<a id="rank-plugin-claim-check"></a>
<details>
<summary><code>POST</code> <b>بررسی تگ و ثبت مالکیت</b> — <code>/rank/plugin/claim/check</code></summary>

<div dir="rtl">

`POST /rank/plugin/claim/check`

دامنهٔ کلید: `rank.claim` · سندباکس: خیر

صفحه اصلی سایت از بیرون خوانده می‌شود و اگر تگ دیده شد، سایت به حساب صاحب کلید اضافه می‌شود.

پیش از آن باید `POST /rank/plugin/claim/start` را صدا زده و تگ را روی صفحه اصلی گذاشته باشید. کلید سندباکس رد می‌شود (خطای ۴۰۳). سقف ۶ درخواست در دقیقه.

**فیلدهای پاسخ:** `claimed` مالکیت ثبت شده است یا نه؛ `message` توضیح نتیجه.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `domain` | body | `string` | بله | دامنه سایت، مثلاً `example.com`. |

**نمونهٔ درخواست**

```json
{
  "domain": "example.com"
}
```

**نمونهٔ پاسخ**

```json
{
  "claimed": true,
  "message": "مالکیت سایت ثبت شد."
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید دسترسی `rank.claim` ندارد. |
| 409 | `not_started` | برای این دامنه `claim/start` صدا زده نشده است. |
| 429 | `rate_limited` | از سقف درخواست در دقیقه بیشتر شده است. |

</div>
</details>
