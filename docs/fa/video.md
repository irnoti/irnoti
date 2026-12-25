# ساخت ویدئو با هوش مصنوعی

[← همهٔ دسته‌ها](README.md) · **فارسی** · [English](../en/video.md) · [العربية](../ar/video.md) · [Türkçe](../tr/video.md) · [Русский](../ru/video.md)

<div dir="rtl">

روی هر مورد بزنید تا باز شود.

</div>

<a id="video-quickstart"></a>
<details>
<summary>📘 <b>شروع سریع ساخت ویدئو</b></summary>

<div dir="rtl">

ساخت ویدئو ناهم‌زمان است: درخواست را ثبت می‌کنید، وضعیت را می‌پرسید و پس از `done` فایل را می‌گیرید.

## ۱. کلید
کلید با دامنه‌های `video.create` (ثبت و لغو) و `video.read` (مدل‌ها، وضعیت، فایل). کلید سندباکس ویدئو نمی‌سازد.

## ۲. مراحل
```bash
# مدل‌ها
curl https://api.irnoti.com/v1/video/models -H "Authorization: Bearer $API_KEY"

# ثبت
curl -X POST https://api.irnoti.com/v1/video/jobs -H "Authorization: Bearer $API_KEY" -H "Content-Type: application/json" \
  -H "Idempotency-Key: vid-1001" \
  -d '{"model":"veo-fast","prompt":"غروب خورشید روی دریای خزر","durationSec":6}'

# وضعیت (هر چند ثانیه)
curl https://api.irnoti.com/v1/video/jobs/77 -H "Authorization: Bearer $API_KEY"

# فایل
curl -L -o out.mp4 https://api.irnoti.com/v1/video/jobs/77/file -H "Authorization: Bearer $API_KEY"
```

## هزینه
اعتبار هر ثانیه از `GET /video/models` است. هنگام ثبت رزرو می‌شود، با پایان موفق تسویه و با شکست یا لغو آزاد می‌گردد. کار فعال هم‌زمان هر کاربر محدود است و کار بیش از حد کند خودکار شکست می‌خورد.

</div>
</details>


<a id="video-models"></a>
<details>
<summary><code>GET</code> <b>فهرست مدل‌های ویدئو</b> — <code>/video/models</code></summary>

<div dir="rtl">

`GET /video/models`

دامنهٔ کلید: `video.read` · سندباکس: خیر

مدل‌های ساخت ویدئو، حداکثر مدت و اعتبار هر ثانیه.

برای هر مدل: کد، نام، امکان ورودی تصویر، حداکثر ثانیه و نرخ اعتبار در هر ثانیه ۷۲۰p و ۱۰۸۰p (با تخفیف گروه شما). سقف ۶۰ درخواست در دقیقه.

**نمونهٔ پاسخ**

```json
{
  "object": "list",
  "data": [
    {
      "code": "veo-fast",
      "name": "Veo Fast",
      "imageInput": true,
      "maxSeconds": 8
    }
  ]
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا بدون دامنه لازم. |

</div>
</details>


<a id="video-create"></a>
<details>
<summary><code>POST</code> <b>ثبت درخواست ساخت ویدئو</b> — <code>/video/jobs</code></summary>

<div dir="rtl">

`POST /video/jobs`

دامنهٔ کلید: `video.create` · سندباکس: خیر

یک کار ساخت ویدئو در صف می‌گذارد و `201` برمی‌گرداند.

اعتبار لازم هنگام ثبت رزرو و پس از پایان تسویه می‌شود؛ اگر کار شکست بخورد یا لغو شود رزرو آزاد می‌گردد. کلید سندباکس به پرووایدر نمی‌رسد و `403 sandbox_unsupported` می‌گیرد. تعداد کارهای هم‌زمان هر کاربر محدود است. وضعیت را با `GET /video/jobs/{id}` پیگیری کنید.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `prompt` | body | `string` | بله | توضیح صحنه (۳ تا ۲۰۰۰ نویسه). |
| `durationSec` | body | `integer` | بله | مدت ویدئو به ثانیه (۱ تا ۶۰، حداکثر طبق مدل). |
| `model` | body | `string` | خیر | کد مدل از `GET /video/models`؛ اگر نیاید استودیو انتخاب می‌کند. |
| `negativePrompt` | body | `string` | خیر | چیزهایی که نباید در ویدئو باشد (حداکثر ۱۰۰۰ نویسه). |
| `imageMediaId` | body | `string` | خیر | شناسه تصویر آپلودشده برای ساخت ویدئو از روی تصویر. |
| `aspect` | body | `'16:9' \| '9:16' \| '1:1'` | خیر | نسبت تصویر؛ پیش‌فرض `16:9`. |
| `resolution` | body | `'720p' \| '1080p'` | خیر | کیفیت؛ پیش‌فرض `720p`. |
| `seed` | body | `integer` | خیر | بذر تصادفی برای نتیجه تکرارپذیر. |
| `Idempotency-Key` | header | `string` | خیر | کلید یکتا (حداکثر ۱۰۰ نویسه) برای جلوگیری از ثبت دوباره. |

**سرآیندها**

```json
{
  "Idempotency-Key": "vid-1001"
}
```

**نمونهٔ درخواست**

```json
{
  "model": "veo-fast",
  "prompt": "غروب خورشید روی دریای خزر",
  "durationSec": 6,
  "aspect": "16:9",
  "resolution": "720p"
}
```

**نمونهٔ پاسخ**

```json
{
  "id": "77",
  "status": "queued",
  "progress": 0
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 402 | `insufficient_credit` | اعتبار کافی نیست. |
| 403 | `sandbox_unsupported` | کلید سندباکس ویدئو نمی‌سازد. |
| 429 | `too_many_active` | تعداد کارهای فعال از سقف بیشتر است. |

</div>
</details>


<a id="video-list"></a>
<details>
<summary><code>GET</code> <b>فهرست ویدئوها</b> — <code>/video/jobs</code></summary>

<div dir="rtl">

`GET /video/jobs`

دامنهٔ کلید: `video.read` · سندباکس: خیر

کارهای ساخت ویدئوی شما، صفحه‌بندی‌شده.

جدیدترین کارها اول. سقف ۱۲۰ درخواست در دقیقه.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `page` | query | `integer` | خیر | شماره صفحه، پیش‌فرض ۱. |
| `pageSize` | query | `integer` | خیر | اندازه صفحه، پیش‌فرض ۲۰. |

**پارامترهای پرس‌وجو**

```json
{
  "page": 1,
  "pageSize": 20
}
```

**نمونهٔ پاسخ**

```json
{
  "items": [
    {
      "id": "77",
      "status": "done",
      "progress": 100
    }
  ]
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا بدون دامنه لازم. |

</div>
</details>


<a id="video-get"></a>
<details>
<summary><code>GET</code> <b>وضعیت یک ویدئو</b> — <code>/video/jobs/{id}</code></summary>

<div dir="rtl">

`GET /video/jobs/{id}`

دامنهٔ کلید: `video.read` · سندباکس: خیر

وضعیت و پیشرفت کار.

وضعیت یکی از `queued`، `running`، `done`، `failed`، `canceled` است. بعد از `done` فایل را با `GET /video/jobs/{id}/file` بگیرید. سقف ۳۰۰ درخواست در دقیقه؛ برای پیگیری از وب‌هوک یا فاصله چند ثانیه استفاده کنید.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه کار. |

**پارامترهای مسیر**

```json
{
  "id": "77"
}
```

**نمونهٔ پاسخ**

```json
{
  "id": "77",
  "status": "running",
  "progress": 40
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 404 | `not_found` | کار پیدا نشد. |

</div>
</details>


<a id="video-cancel"></a>
<details>
<summary><code>POST</code> <b>لغو ساخت ویدئو</b> — <code>/video/jobs/{id}/cancel</code></summary>

<div dir="rtl">

`POST /video/jobs/{id}/cancel`

دامنهٔ کلید: `video.create` · سندباکس: خیر

کار در صف یا در حال اجرا را لغو و رزرو اعتبار را آزاد می‌کند.

برای کار تمام‌شده `409 job_finished` برمی‌گردد.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه کار. |

**پارامترهای مسیر**

```json
{
  "id": "77"
}
```

**نمونهٔ پاسخ**

```json
{
  "id": "77",
  "status": "canceled"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 409 | `job_finished` | کار قبلاً تمام شده است. |

</div>
</details>


<a id="video-file"></a>
<details>
<summary><code>GET</code> <b>دریافت فایل ویدئو</b> — <code>/video/jobs/{id}/file</code></summary>

<div dir="rtl">

`GET /video/jobs/{id}/file`

دامنهٔ کلید: `video.read` · سندباکس: خیر

فایل ویدئوی ساخته‌شده؛ از `Range` پشتیبانی می‌کند.

پاسخ خود فایل است (`Content-Disposition: attachment`) و ذخیره نمی‌شود (`no-store`). پیش از `done` خطای ۴۰۹ می‌گیرید.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه کار. |
| `Range` | header | `string` | خیر | مثلاً `bytes=0-1048575` برای دریافت بخشی. |

**پارامترهای مسیر**

```json
{
  "id": "77"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 404 | `not_found` | کار یا فایل پیدا نشد. |

</div>
</details>
