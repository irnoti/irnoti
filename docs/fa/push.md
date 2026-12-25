# SDK پوش: اپ، وب، فرم و اتوماسیون

[← همهٔ دسته‌ها](README.md) · **فارسی** · [English](../en/push.md) · [العربية](../ar/push.md) · [Türkçe](../tr/push.md) · [Русский](../ru/push.md)

<div dir="rtl">

روی هر مورد بزنید تا باز شود.

</div>

<a id="push-quickstart"></a>
<details>
<summary>📘 <b>شروع سریع SDK پوش</b></summary>

<div dir="rtl">

SDK پوش به اپ اندروید، iOS و وب شما اجازه می‌دهد بدون سرور اختصاصی اعلان بفرستید.

## ۱. ساخت اپ
فایل حساب سرویس Firebase را بدهید:
```bash
curl -X POST https://api.irnoti.com/v1/sdk-apps -H "Authorization: Bearer $API_KEY" -H "Content-Type: application/json" \
  -d '{"name":"اپ فروشگاه","serviceAccount":{...},"platforms":["android","ios","web"]}'
```
`publicKey` پاسخ را در SDK قرار دهید. برای iOS مستقیم `PUT …/apns` و برای وب `POST …/webpush` را فعال کنید.

## ۲. ارسال
```bash
curl -X POST https://api.irnoti.com/v1/sdk-apps/8/send -H "Authorization: Bearer $API_KEY" -H "Content-Type: application/json" \
  -d '{"message":{"title":"تخفیف ویژه","body":"تا فردا"},"target":{"segment":{"platform":"android","activeWithinDays":30}}}'
```
مخاطب: همه، موضوع، شناسه کاربر، موبایل، گروه دفترچه یا بخش‌بندی (پلتفرم، زبان، نسخه، برچسب، کشور/شهر، فاصله از یک نقطه، رفتار). زمان‌بندی، ساعت محلی هر دستگاه، ساعت سکوت، آزمون A/B و پیامک جایگزین را در همین درخواست بدهید.

## ۳. اتوماسیون، فرم، فید
- **اتوماسیون:** با رویداد اپ (مثل سبد رهاشده) پوش می‌فرستد و با رویداد دیگر (خرید) لغو می‌شود.
- **فرم:** ثبت‌نام یا نظرسنجی درون اپ؛ ثبت‌ها به گروه دفترچه می‌روند.
- **فید:** با انتشار هر مطلب در RSS/Atom به‌صورت خودکار پوش می‌شود.

## ۴. تحلیل
`analytics`، `insights` و آمار هر پیام شامل تحویل، باز شدن و کلیک است؛ خروجی CSV هم دارد.


</div>
</details>


<a id="push-apps"></a>
<details>
<summary><code>GET</code> <b>فهرست اپ‌های پوش</b> — <code>/sdk-apps</code></summary>

<div dir="rtl">

`GET /sdk-apps`

دامنهٔ کلید: `broker.read` · سندباکس: خیر

اپ‌های SDK پوش حساب یا پروژه.

اپ یک اعتبارنامه بروکر است؛ برای هر اپ کلید عمومی (`publicKey`) برای قرار دادن در SDK برمی‌گردد.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `projectId` | query | `string` | خیر | فقط اپ‌های یک پروژه. |

**نمونهٔ پاسخ**

```json
[
  {
    "id": "8",
    "name": "اپ فروشگاه",
    "publicKey": "pk_live_…",
    "platforms": [
      "android",
      "ios",
      "web"
    ],
    "devices": 1840,
    "createdAt": "2026-09-01T08:00:00.000Z"
  }
]
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |

</div>
</details>


<a id="push-app-get"></a>
<details>
<summary><code>GET</code> <b>جزئیات اپ پوش</b> — <code>/sdk-apps/{id}</code></summary>

<div dir="rtl">

`GET /sdk-apps/{id}`

دامنهٔ کلید: `broker.read` · سندباکس: خیر

مشخصات یک اپ.

شامل پلتفرم‌ها، وضعیت اعتبارنامه FCM، APNs و وب‌پوش.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه اپ. |

**پارامترهای مسیر**

```json
{
  "id": "8"
}
```

**نمونهٔ پاسخ**

```json
{
  "id": "8",
  "name": "اپ فروشگاه",
  "publicKey": "pk_live_…",
  "platforms": [
    "android",
    "ios",
    "web"
  ]
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | اپ پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="push-app-create"></a>
<details>
<summary><code>POST</code> <b>ساخت اپ پوش</b> — <code>/sdk-apps</code></summary>

<div dir="rtl">

`POST /sdk-apps`

دامنهٔ کلید: `broker.write` · سندباکس: خیر

اپ می‌سازد و کلید عمومی SDK را برمی‌گرداند.

فایل حساب سرویس Firebase (`serviceAccount`) را به‌صورت شیء JSON یا متن بدهید؛ رمزنگاری‌شده ذخیره می‌شود و هرگز بازگردانده نمی‌شود. فقط مالک حساب. سقف ۲۰ اپ در ساعت.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `name` | body | `string` | بله | نام اپ (۱ تا ۸۰ نویسه). |
| `serviceAccount` | body | `object \| string` | بله | فایل حساب سرویس Firebase. |
| `projectId` | body | `string` | خیر | پروژه سازمانی. |
| `description` | body | `string` | خیر | توضیح (≤۲۵۵). |
| `logo` | body | `string` | خیر | نشانی لوگو (http/https). |
| `platforms` | body | `string[]` | خیر | زیرمجموعه `android`، `ios`، `web`. |

**نمونهٔ درخواست**

```json
{
  "name": "اپ فروشگاه",
  "serviceAccount": {
    "type": "service_account",
    "project_id": "my-app"
  },
  "platforms": [
    "android",
    "ios"
  ]
}
```

**نمونهٔ پاسخ**

```json
{
  "id": "8",
  "name": "اپ فروشگاه",
  "publicKey": "pk_live_…"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 400 | `validation_error` | ورودی نامعتبر است (جزئیات در پاسخ). |
| 429 | `rate_limited` | تعداد درخواست از سقف مجاز بیشتر شد؛ پس از زمان `Retry-After` دوباره تلاش کنید. |

</div>
</details>


<a id="push-app-update"></a>
<details>
<summary><code>PATCH</code> <b>ویرایش اپ پوش</b> — <code>/sdk-apps/{id}</code></summary>

<div dir="rtl">

`PATCH /sdk-apps/{id}`

دامنهٔ کلید: `broker.write` · سندباکس: خیر

نام، توضیح، لوگو یا پلتفرم‌ها را تغییر می‌دهد.

فقط مالک؛ حداقل یک فیلد.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه اپ. |
| `name` | body | `string` | خیر | نام. |
| `description` | body | `string` | خیر | توضیح یا `null`. |
| `logo` | body | `string` | خیر | لوگو یا `null`. |
| `platforms` | body | `string[]` | خیر | پلتفرم‌ها. |

**پارامترهای مسیر**

```json
{
  "id": "8"
}
```

**نمونهٔ درخواست**

```json
{
  "name": "اپ فروشگاه نسخه ۲"
}
```

**نمونهٔ پاسخ**

```json
{
  "id": "8",
  "name": "اپ فروشگاه نسخه ۲"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | اپ پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="push-app-credential"></a>
<details>
<summary><code>PUT</code> <b>جایگزینی اعتبارنامه Firebase</b> — <code>/sdk-apps/{id}/credential</code></summary>

<div dir="rtl">

`PUT /sdk-apps/{id}/credential`

دامنهٔ کلید: `broker.write` · سندباکس: خیر

حساب سرویس Firebase را عوض می‌کند.

فقط مالک؛ سقف ۱۰ بار در ساعت.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه اپ. |
| `serviceAccount` | body | `object \| string` | بله | فایل حساب سرویس. |

**پارامترهای مسیر**

```json
{
  "id": "8"
}
```

**نمونهٔ درخواست**

```json
{
  "serviceAccount": {
    "type": "service_account",
    "project_id": "my-app"
  }
}
```

**نمونهٔ پاسخ**

```json
{
  "id": "8",
  "credential": "updated"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 400 | `validation_error` | ورودی نامعتبر است (جزئیات در پاسخ). |
| 404 | `not_found` | اپ پیدا نشد یا متعلق به شما نیست. |
| 429 | `rate_limited` | تعداد درخواست از سقف مجاز بیشتر شد؛ پس از زمان `Retry-After` دوباره تلاش کنید. |

</div>
</details>


<a id="push-app-rotate"></a>
<details>
<summary><code>POST</code> <b>چرخش کلید عمومی</b> — <code>/sdk-apps/{id}/rotate-key</code></summary>

<div dir="rtl">

`POST /sdk-apps/{id}/rotate-key`

دامنهٔ کلید: `broker.write` · سندباکس: خیر

کلید عمومی جدید می‌سازد.

کلید قبلی از همان لحظه کار نمی‌کند؛ SDK اپ باید با کلید جدید منتشر شود. فقط مالک؛ سقف ۱۰ بار در ساعت.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه اپ. |

**پارامترهای مسیر**

```json
{
  "id": "8"
}
```

**نمونهٔ پاسخ**

```json
{
  "id": "8",
  "publicKey": "pk_live_new…"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | اپ پیدا نشد یا متعلق به شما نیست. |
| 429 | `rate_limited` | تعداد درخواست از سقف مجاز بیشتر شد؛ پس از زمان `Retry-After` دوباره تلاش کنید. |

</div>
</details>


<a id="push-app-move"></a>
<details>
<summary><code>POST</code> <b>انتقال اپ به پروژه</b> — <code>/sdk-apps/{id}/move</code></summary>

<div dir="rtl">

`POST /sdk-apps/{id}/move`

دامنهٔ کلید: `broker.write` · سندباکس: خیر

اپ را به یک پروژه سازمانی می‌برد.

فقط مالک.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه اپ. |
| `projectId` | body | `string` | بله | پروژه مقصد. |

**پارامترهای مسیر**

```json
{
  "id": "8"
}
```

**نمونهٔ درخواست**

```json
{
  "projectId": "4"
}
```

**نمونهٔ پاسخ**

```json
{
  "id": "8",
  "projectId": "4"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | اپ یا پروژه پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="push-app-delete"></a>
<details>
<summary><code>DELETE</code> <b>حذف اپ پوش</b> — <code>/sdk-apps/{id}</code></summary>

<div dir="rtl">

`DELETE /sdk-apps/{id}`

دامنهٔ کلید: `broker.write` · سندباکس: خیر

اپ و دستگاه‌هایش را حذف می‌کند.

پاسخ بدون بدنه (۲۰۴)؛ برگشت‌پذیر نیست. فقط مالک.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه اپ. |

**پارامترهای مسیر**

```json
{
  "id": "8"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | اپ پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="push-devices"></a>
<details>
<summary><code>GET</code> <b>دستگاه‌های اپ</b> — <code>/sdk-apps/{id}/devices</code></summary>

<div dir="rtl">

`GET /sdk-apps/{id}/devices`

دامنهٔ کلید: `broker.read` · سندباکس: خیر

دستگاه‌های ثبت‌شده با فیلتر و صفحه‌بندی.

`status`: `active`، `inactive` یا `unregistered`. `linked=true` فقط دستگاه‌های وصل‌شده به مخاطب دفترچه. `q` در شناسه بیرونی و موبایل/نام مخاطب جست‌وجو می‌کند.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه اپ. |
| `page` | query | `integer` | خیر | صفحه (پیش‌فرض ۱). |
| `pageSize` | query | `integer` | خیر | اندازه (۱ تا ۱۰۰، پیش‌فرض ۲۵). |
| `externalId` | query | `string` | خیر | شناسه کاربر در سامانه شما. |
| `status` | query | `string` | خیر | وضعیت دستگاه. |
| `linked` | query | `string` | خیر | `true` یا `false`. |
| `q` | query | `string` | خیر | جست‌وجو. |

**پارامترهای مسیر**

```json
{
  "id": "8"
}
```

**پارامترهای پرس‌وجو**

```json
{
  "status": "active",
  "pageSize": "2"
}
```

**نمونهٔ پاسخ**

```json
{
  "items": [
    {
      "id": "dev_301",
      "platform": "android",
      "externalId": "user-77",
      "status": "active",
      "lastSeenAt": "2026-10-30T09:00:00.000Z"
    }
  ],
  "total": 1840
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | اپ پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="push-device"></a>
<details>
<summary><code>GET</code> <b>جزئیات دستگاه</b> — <code>/sdk-apps/{id}/devices/{deviceId}</code></summary>

<div dir="rtl">

`GET /sdk-apps/{id}/devices/{deviceId}`

دامنهٔ کلید: `broker.read` · سندباکس: خیر

مشخصات، برچسب‌ها، مخاطب وصل‌شده و آخرین رویدادهای یک دستگاه.

مکان تقریبی (حدود ۱ کیلومتر) و رویدادهای گزارش‌شده اپ در صورت وجود می‌آید.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه اپ. |
| `deviceId` | path | `string` | بله | شناسه دستگاه (`dev_…` یا عدد). |

**پارامترهای مسیر**

```json
{
  "id": "8",
  "deviceId": "dev_301"
}
```

**نمونهٔ پاسخ**

```json
{
  "id": "dev_301",
  "platform": "android",
  "externalId": "user-77",
  "tags": {
    "plan": "pro"
  },
  "contact": null
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | دستگاه پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="push-device-delete"></a>
<details>
<summary><code>DELETE</code> <b>حذف دستگاه</b> — <code>/sdk-apps/{id}/devices/{deviceId}</code></summary>

<div dir="rtl">

`DELETE /sdk-apps/{id}/devices/{deviceId}`

دامنهٔ کلید: `broker.write` · سندباکس: خیر

دستگاه را از اپ حذف می‌کند.

پاسخ بدون بدنه (۲۰۴). فقط مالک.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه اپ. |
| `deviceId` | path | `string` | بله | شناسه دستگاه (`dev_…` یا عدد). |

**پارامترهای مسیر**

```json
{
  "id": "8",
  "deviceId": "dev_301"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | دستگاه پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="push-contact-lookup"></a>
<details>
<summary><code>GET</code> <b>جست‌وجوی مخاطب برای اتصال</b> — <code>/sdk-apps/{id}/contacts</code></summary>

<div dir="rtl">

`GET /sdk-apps/{id}/contacts`

دامنهٔ کلید: `broker.write` · سندباکس: خیر

مخاطبان دفترچه مالک را بر اساس موبایل/ایمیل/نام می‌یابد.

برای وصل کردن دستگاه به یک مخاطب موجود. سقف ۱۲۰ در دقیقه.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه اپ. |
| `q` | query | `string` | خیر | عبارت جست‌وجو (≤۱۰۰). |

**پارامترهای مسیر**

```json
{
  "id": "8"
}
```

**پارامترهای پرس‌وجو**

```json
{
  "q": "0912"
}
```

**نمونهٔ پاسخ**

```json
[
  {
    "id": "801",
    "mobile": "09121234567",
    "name": "علی"
  }
]
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | اپ پیدا نشد یا متعلق به شما نیست. |
| 429 | `rate_limited` | تعداد درخواست از سقف مجاز بیشتر شد؛ پس از زمان `Retry-After` دوباره تلاش کنید. |

</div>
</details>


<a id="push-device-link"></a>
<details>
<summary><code>PUT</code> <b>اتصال دستگاه به مخاطب</b> — <code>/sdk-apps/{id}/devices/{deviceId}/contact</code></summary>

<div dir="rtl">

`PUT /sdk-apps/{id}/devices/{deviceId}/contact`

دامنهٔ کلید: `broker.write` · سندباکس: خیر

دستگاه را به یک مخاطب موجود یا جدید وصل می‌کند.

با آن، همان شخص با پیامک و ربات هم قابل دسترسی می‌شود. یا `contactId` بدهید یا `contact` (موبایل، نام، نام خانوادگی، شرکت، ایمیل، شهر، یادداشت، تولد شمسی).

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه اپ. |
| `deviceId` | path | `string` | بله | شناسه دستگاه (`dev_…` یا عدد). |
| `contactId` | body | `string` | خیر | شناسه مخاطب موجود. |
| `contact` | body | `object` | خیر | مشخصات مخاطب جدید/به‌روزشده. |

**پارامترهای مسیر**

```json
{
  "id": "8",
  "deviceId": "dev_301"
}
```

**نمونهٔ درخواست**

```json
{
  "contact": {
    "mobile": "09121234567",
    "name": "علی"
  }
}
```

**نمونهٔ پاسخ**

```json
{
  "deviceId": "dev_301",
  "contactId": "801"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 400 | `validation_error` | ورودی نامعتبر است (جزئیات در پاسخ). |
| 404 | `not_found` | دستگاه پیدا نشد یا متعلق به شما نیست. |
| 429 | `rate_limited` | تعداد درخواست از سقف مجاز بیشتر شد؛ پس از زمان `Retry-After` دوباره تلاش کنید. |

</div>
</details>


<a id="push-device-unlink"></a>
<details>
<summary><code>DELETE</code> <b>جدا کردن دستگاه از مخاطب</b> — <code>/sdk-apps/{id}/devices/{deviceId}/contact</code></summary>

<div dir="rtl">

`DELETE /sdk-apps/{id}/devices/{deviceId}/contact`

دامنهٔ کلید: `broker.write` · سندباکس: خیر

ارتباط دستگاه با مخاطب را برمی‌دارد.

پاسخ بدون بدنه (۲۰۴). مخاطب حذف نمی‌شود.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه اپ. |
| `deviceId` | path | `string` | بله | شناسه دستگاه (`dev_…` یا عدد). |

**پارامترهای مسیر**

```json
{
  "id": "8",
  "deviceId": "dev_301"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | دستگاه پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="push-send"></a>
<details>
<summary><code>POST</code> <b>ارسال پوش</b> — <code>/sdk-apps/{id}/send</code></summary>

<div dir="rtl">

`POST /sdk-apps/{id}/send`

دامنهٔ کلید: `broker.write` · سندباکس: خیر

پوش را به همه دستگاه‌ها، یک موضوع، شناسه‌ها، موبایل‌ها، گروه دفترچه یا یک بخش‌بندی می‌فرستد.

دقیقاً با یکی از حالت‌های `target` مخاطب را مشخص کنید:
- `all: true` همه دستگاه‌ها
- `topic`
- `externalIds` یا `deviceIds` (تا ۱۰۰۰)
- `phones` (موبایل‌هایی که کاربر در اپ معرفی کرده)
- `groupId` گروه دفترچه
- `segment` ترکیب شرط‌ها: `platform`، `locale`، `appVersion`، `tags`، `activeWithinDays`، `identified`، `country`، `city`، `near {lat, lon, radiusKm}`، `performed` (رویداد گزارش‌شده)

**امکانات:** زمان‌بندی (`sendAt`، حداکثر ۳۰ روز)، ساعت محلی هر دستگاه (`sendLocal.time`)، ساعت سکوت (`quietHours`)، آزمون A/B (`variants` با سهم درصدی) و پیامک جایگزین برای دستگاه‌های ناموفق (`smsFallback.text`).

**پیام:** `title`، `body`، `image`، `url`/`deepLink`، `data` و … طبق ساختار پیام SDK. سقف ۶۰ درخواست در دقیقه.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه اپ. |
| `message` | body | `object` | بله | محتوای پوش (عنوان، متن، تصویر، لینک، داده). |
| `target` | body | `object` | بله | مخاطب (بالا). |
| `sendAt` | body | `string (ISO 8601)` | خیر | ارسال بعداً (حداکثر ۳۰ روز). |
| `sendLocal` | body | `object` | خیر | `{ time: "HH:MM" }` ارسال با ساعت محلی هر دستگاه؛ همراه `sendAt` نمی‌آید. |
| `quietHours` | body | `object` | خیر | `{ from, to }` (HH:MM) بازه سکوت؛ ممکن است از نیمه‌شب بگذرد. |
| `variants` | body | `object[]` | خیر | تا ۳ نسخه: `{ message, percent }`؛ جمع درصدها ≤۹۹. |
| `smsFallback` | body | `object` | خیر | `{ text }` پیامک جایگزین (فقط اپ شخصی). |

**پارامترهای مسیر**

```json
{
  "id": "8"
}
```

**نمونهٔ درخواست**

```json
{
  "message": {
    "title": "تخفیف ویژه",
    "body": "تا فردا ۳۰٪ تخفیف",
    "url": "https://shop.example.com/offer"
  },
  "target": {
    "segment": {
      "platform": "android",
      "activeWithinDays": 30
    }
  }
}
```

**نمونهٔ پاسخ**

```json
{
  "messageId": "msg_901",
  "messageIds": [
    "msg_901"
  ],
  "status": "queued",
  "targeted": 1320
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 400 | `validation_error` | ورودی نامعتبر است (جزئیات در پاسخ). |
| 404 | `not_found` | اپ پیدا نشد یا متعلق به شما نیست. |
| 429 | `rate_limited` | تعداد درخواست از سقف مجاز بیشتر شد؛ پس از زمان `Retry-After` دوباره تلاش کنید. |

</div>
</details>


<a id="push-message-cancel"></a>
<details>
<summary><code>POST</code> <b>لغو پوش زمان‌بندی‌شده</b> — <code>/sdk-apps/{id}/messages/{messageId}/cancel</code></summary>

<div dir="rtl">

`POST /sdk-apps/{id}/messages/{messageId}/cancel`

دامنهٔ کلید: `broker.write` · سندباکس: خیر

پوشی را که هنوز ارسال نشده لغو می‌کند.

پوش‌های در حال ارسال یا تمام‌شده قابل لغو نیستند.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه اپ. |
| `messageId` | path | `string` | بله | شناسه پیام. |

**پارامترهای مسیر**

```json
{
  "id": "8",
  "messageId": "msg_901"
}
```

**نمونهٔ پاسخ**

```json
{
  "messageId": "msg_901",
  "status": "cancelled"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | پیام پیدا نشد یا متعلق به شما نیست. |
| 409 | `conflict` | پیام دیگر قابل لغو نیست. |

</div>
</details>


<a id="push-messages"></a>
<details>
<summary><code>GET</code> <b>پوش‌های ارسالی</b> — <code>/sdk-apps/{id}/messages</code></summary>

<div dir="rtl">

`GET /sdk-apps/{id}/messages`

دامنهٔ کلید: `broker.read` · سندباکس: خیر

تاریخچه پوش‌ها با وضعیت و شمارنده‌ها.

صفحه‌بندی با `page`/`pageSize`.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه اپ. |
| `page` | query | `integer` | خیر | صفحه. |
| `pageSize` | query | `integer` | خیر | اندازه (۱ تا ۱۰۰). |

**پارامترهای مسیر**

```json
{
  "id": "8"
}
```

**نمونهٔ پاسخ**

```json
{
  "items": [
    {
      "id": "msg_901",
      "status": "sent",
      "targeted": 1320,
      "delivered": 1280,
      "opened": 210,
      "createdAt": "2026-10-30T10:00:00.000Z"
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
| 404 | `not_found` | اپ پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="push-message-stats"></a>
<details>
<summary><code>GET</code> <b>آمار یک پوش</b> — <code>/sdk-apps/{id}/messages/{messageId}/stats</code></summary>

<div dir="rtl">

`GET /sdk-apps/{id}/messages/{messageId}/stats`

دامنهٔ کلید: `broker.read` · سندباکس: خیر

تحویل، باز شدن و کلیک و ریز هر نسخه A/B.

اعداد تجمیعی؛ برای آزمون A/B به‌ازای هر نسخه جدا.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه اپ. |
| `messageId` | path | `string` | بله | شناسه پیام. |

**پارامترهای مسیر**

```json
{
  "id": "8",
  "messageId": "msg_901"
}
```

**نمونهٔ پاسخ**

```json
{
  "sent": 1320,
  "delivered": 1280,
  "opened": 210,
  "clicked": 95,
  "variants": []
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | پیام پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="push-messages-csv"></a>
<details>
<summary><code>GET</code> <b>خروجی CSV پوش‌ها</b> — <code>/sdk-apps/{id}/messages/export.csv</code></summary>

<div dir="rtl">

`GET /sdk-apps/{id}/messages/export.csv`

دامنهٔ کلید: `broker.read` · سندباکس: خیر

همه پوش‌های اپ را به‌صورت فایل CSV می‌دهد.

پاسخ `text/csv` و ضمیمه با نام `push-messages.csv` است. سقف ۱۰ درخواست در دقیقه.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه اپ. |

**پارامترهای مسیر**

```json
{
  "id": "8"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | اپ پیدا نشد یا متعلق به شما نیست. |
| 429 | `rate_limited` | تعداد درخواست از سقف مجاز بیشتر شد؛ پس از زمان `Retry-After` دوباره تلاش کنید. |

</div>
</details>


<a id="push-analytics"></a>
<details>
<summary><code>GET</code> <b>تحلیل اپ</b> — <code>/sdk-apps/{id}/analytics</code></summary>

<div dir="rtl">

`GET /sdk-apps/{id}/analytics`

دامنهٔ کلید: `broker.read` · سندباکس: خیر

شمار دستگاه فعال، ارسال، تحویل و باز شدن در بازه روزهای اخیر.

`days` از ۱ تا ۳۶۶ (پیش‌فرض ۳۰).

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه اپ. |
| `days` | query | `integer` | خیر | تعداد روز. |

**پارامترهای مسیر**

```json
{
  "id": "8"
}
```

**پارامترهای پرس‌وجو**

```json
{
  "days": "30"
}
```

**نمونهٔ پاسخ**

```json
{
  "devices": 1840,
  "activeDevices": 1250,
  "sent": 15000,
  "delivered": 14600,
  "opened": 2100
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | اپ پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="push-insights"></a>
<details>
<summary><code>GET</code> <b>بینش رفتار کاربران</b> — <code>/sdk-apps/{id}/insights</code></summary>

<div dir="rtl">

`GET /sdk-apps/{id}/insights`

دامنهٔ کلید: `broker.read` · سندباکس: خیر

ترکیب پلتفرم، کشور، نسخه و رویدادهای پرتکرار اپ.

`days` از ۱ تا ۳۶۶.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه اپ. |
| `days` | query | `integer` | خیر | تعداد روز. |

**پارامترهای مسیر**

```json
{
  "id": "8"
}
```

**پارامترهای پرس‌وجو**

```json
{
  "days": "30"
}
```

**نمونهٔ پاسخ**

```json
{
  "platforms": [
    {
      "key": "android",
      "count": 1100
    }
  ],
  "countries": [
    {
      "key": "IR",
      "count": 1700
    }
  ],
  "topEvents": []
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | اپ پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="push-transports"></a>
<details>
<summary><code>GET</code> <b>وضعیت کانال‌های ارسال</b> — <code>/sdk-apps/{id}/transports</code></summary>

<div dir="rtl">

`GET /sdk-apps/{id}/transports`

دامنهٔ کلید: `broker.read` · سندباکس: خیر

کدام کانال‌ها (FCM، APNs مستقیم، وب‌پوش) تنظیم شده‌اند.

اسرار هرگز برنمی‌گردند؛ فقط بخش عمومی (شناسه کلید، کلید عمومی VAPID).

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه اپ. |

**پارامترهای مسیر**

```json
{
  "id": "8"
}
```

**نمونهٔ پاسخ**

```json
{
  "fcm": {
    "configured": true
  },
  "apns": {
    "configured": false
  },
  "webpush": {
    "configured": true,
    "publicKey": "BN…"
  }
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | اپ پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="push-apns-set"></a>
<details>
<summary><code>PUT</code> <b>تنظیم APNs مستقیم</b> — <code>/sdk-apps/{id}/apns</code></summary>

<div dir="rtl">

`PUT /sdk-apps/{id}/apns`

دامنهٔ کلید: `broker.write` · سندباکس: خیر

کلید APNs اپل را برای ارسال مستقیم به iOS ثبت می‌کند.

فایل `.p8` رمزنگاری‌شده ذخیره می‌شود. فقط مالک؛ سقف ۱۰ بار در ساعت.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه اپ. |
| `keyId` | body | `string` | بله | شناسه کلید (۱۰ نویسه بزرگ/رقم). |
| `teamId` | body | `string` | بله | شناسه تیم (۱۰ نویسه). |
| `bundleId` | body | `string` | بله | شناسه بسته. |
| `key` | body | `string` | بله | محتوای فایل `.p8`. |
| `sandbox` | body | `boolean` | خیر | محیط آزمایشی اپل. |

**پارامترهای مسیر**

```json
{
  "id": "8"
}
```

**نمونهٔ درخواست**

```json
{
  "keyId": "ABCDE12345",
  "teamId": "TEAM123456",
  "bundleId": "com.example.shop",
  "key": "-----BEGIN PRIVATE KEY-----…"
}
```

**نمونهٔ پاسخ**

```json
{
  "configured": true,
  "keyId": "ABCDE12345"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 400 | `validation_error` | ورودی نامعتبر است (جزئیات در پاسخ). |
| 429 | `rate_limited` | تعداد درخواست از سقف مجاز بیشتر شد؛ پس از زمان `Retry-After` دوباره تلاش کنید. |

</div>
</details>


<a id="push-apns-delete"></a>
<details>
<summary><code>DELETE</code> <b>حذف APNs</b> — <code>/sdk-apps/{id}/apns</code></summary>

<div dir="rtl">

`DELETE /sdk-apps/{id}/apns`

دامنهٔ کلید: `broker.write` · سندباکس: خیر

تنظیمات APNs را پاک می‌کند.

پاسخ بدون بدنه (۲۰۴). فقط مالک.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه اپ. |

**پارامترهای مسیر**

```json
{
  "id": "8"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | اپ پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="push-webpush-set"></a>
<details>
<summary><code>POST</code> <b>فعال‌سازی وب‌پوش</b> — <code>/sdk-apps/{id}/webpush</code></summary>

<div dir="rtl">

`POST /sdk-apps/{id}/webpush`

دامنهٔ کلید: `broker.write` · سندباکس: خیر

کلید VAPID می‌سازد (یا می‌چرخاند) و کلید عمومی را برمی‌گرداند.

`subject` باید `mailto:` یا `https://` باشد. با `rotate: true` کلید جدید جایگزین می‌شود و مشترکین باید دوباره مشترک شوند. فقط مالک؛ سقف ۱۰ بار در ساعت.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه اپ. |
| `subject` | body | `string` | بله | مثل `mailto:admin@example.com`. |
| `rotate` | body | `boolean` | خیر | ساخت کلید تازه. |

**پارامترهای مسیر**

```json
{
  "id": "8"
}
```

**نمونهٔ درخواست**

```json
{
  "subject": "mailto:admin@example.com"
}
```

**نمونهٔ پاسخ**

```json
{
  "configured": true,
  "publicKey": "BN…"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 400 | `validation_error` | ورودی نامعتبر است (جزئیات در پاسخ). |
| 429 | `rate_limited` | تعداد درخواست از سقف مجاز بیشتر شد؛ پس از زمان `Retry-After` دوباره تلاش کنید. |

</div>
</details>


<a id="push-webpush-delete"></a>
<details>
<summary><code>DELETE</code> <b>حذف وب‌پوش</b> — <code>/sdk-apps/{id}/webpush</code></summary>

<div dir="rtl">

`DELETE /sdk-apps/{id}/webpush`

دامنهٔ کلید: `broker.write` · سندباکس: خیر

کلیدهای VAPID را حذف می‌کند.

پاسخ بدون بدنه (۲۰۴). فقط مالک.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه اپ. |

**پارامترهای مسیر**

```json
{
  "id": "8"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | اپ پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="push-auto-list"></a>
<details>
<summary><code>GET</code> <b>اتوماسیون‌های پوش</b> — <code>/sdk-apps/{id}/automations</code></summary>

<div dir="rtl">

`GET /sdk-apps/{id}/automations`

دامنهٔ کلید: `broker.read` · سندباکس: خیر

پوش‌های رویدادمحور اپ.

هر اتوماسیون با دیدن رویداد (مثلاً «سبد رهاشده») بعد از تأخیر پوش می‌فرستد.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه اپ. |

**پارامترهای مسیر**

```json
{
  "id": "8"
}
```

**نمونهٔ پاسخ**

```json
[
  {
    "id": "3",
    "name": "سبد رهاشده",
    "triggerEvent": "cart_abandoned",
    "delaySeconds": 3600,
    "status": "active"
  }
]
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | اپ پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="push-auto-create"></a>
<details>
<summary><code>POST</code> <b>ساخت اتوماسیون پوش</b> — <code>/sdk-apps/{id}/automations</code></summary>

<div dir="rtl">

`POST /sdk-apps/{id}/automations`

دامنهٔ کلید: `broker.write` · سندباکس: خیر

یک پوش رویدادمحور تعریف می‌کند.

اجراها با همان فرایند ارسال عادی می‌روند (بررسی پلن، رسید، تحلیل).

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه اپ. |
| `name` | body | `string` | بله | نام (≤۸۰). |
| `triggerEvent` | body | `string` | بله | رویدادی که اپ گزارش می‌دهد و اجرا را آغاز می‌کند. |
| `cancelOnEvent` | body | `string` | خیر | رویدادی که اجرای در انتظار را لغو می‌کند (مثلاً خرید). |
| `delaySeconds` | body | `integer` | خیر | تأخیر تا ارسال. |
| `capHours` | body | `integer` | خیر | حداقل فاصله دو ارسال برای یک دستگاه (ساعت، حداکثر ۲۱۶۰). |
| `message` | body | `object` | بله | محتوای پوش. |

**پارامترهای مسیر**

```json
{
  "id": "8"
}
```

**نمونهٔ درخواست**

```json
{
  "name": "سبد رهاشده",
  "triggerEvent": "cart_abandoned",
  "cancelOnEvent": "purchase",
  "delaySeconds": 3600,
  "capHours": 24,
  "message": {
    "title": "سبدتان منتظر است",
    "body": "خرید را کامل کنید"
  }
}
```

**نمونهٔ پاسخ**

```json
{
  "id": "3",
  "status": "active"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 400 | `validation_error` | ورودی نامعتبر است (جزئیات در پاسخ). |

</div>
</details>


<a id="push-auto-update"></a>
<details>
<summary><code>PATCH</code> <b>ویرایش اتوماسیون</b> — <code>/sdk-apps/{id}/automations/{aid}</code></summary>

<div dir="rtl">

`PATCH /sdk-apps/{id}/automations/{aid}`

دامنهٔ کلید: `broker.write` · سندباکس: خیر

فیلدهای اتوماسیون یا وضعیت (`active`/`paused`) را تغییر می‌دهد.

حداقل یک فیلد.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه اپ. |
| `aid` | path | `string` | بله | شناسه اتوماسیون. |
| `status` | body | `string` | خیر | `active` یا `paused`. |
| `delaySeconds` | body | `integer` | خیر | تأخیر. |
| `message` | body | `object` | خیر | محتوای جدید. |

**پارامترهای مسیر**

```json
{
  "id": "8",
  "aid": "3"
}
```

**نمونهٔ درخواست**

```json
{
  "status": "paused"
}
```

**نمونهٔ پاسخ**

```json
{
  "id": "3",
  "status": "paused"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | اتوماسیون پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="push-auto-delete"></a>
<details>
<summary><code>DELETE</code> <b>حذف اتوماسیون</b> — <code>/sdk-apps/{id}/automations/{aid}</code></summary>

<div dir="rtl">

`DELETE /sdk-apps/{id}/automations/{aid}`

دامنهٔ کلید: `broker.write` · سندباکس: خیر

اتوماسیون را حذف می‌کند.

پاسخ بدون بدنه (۲۰۴).

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه اپ. |
| `aid` | path | `string` | بله | شناسه اتوماسیون. |

**پارامترهای مسیر**

```json
{
  "id": "8",
  "aid": "3"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | اتوماسیون پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="push-auto-runs"></a>
<details>
<summary><code>GET</code> <b>اجراهای اتوماسیون</b> — <code>/sdk-apps/{id}/automations/{aid}/runs</code></summary>

<div dir="rtl">

`GET /sdk-apps/{id}/automations/{aid}/runs`

دامنهٔ کلید: `broker.read` · سندباکس: خیر

اجراهای اخیر (در انتظار، ارسال‌شده، لغوشده).

برای عیب‌یابی.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه اپ. |
| `aid` | path | `string` | بله | شناسه اتوماسیون. |

**پارامترهای مسیر**

```json
{
  "id": "8",
  "aid": "3"
}
```

**نمونهٔ پاسخ**

```json
[
  {
    "id": "77",
    "deviceId": "dev_301",
    "status": "sent",
    "dueAt": "2026-10-30T11:00:00.000Z"
  }
]
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | اتوماسیون پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="push-forms"></a>
<details>
<summary><code>GET</code> <b>فرم‌های اپ</b> — <code>/sdk-apps/{id}/forms</code></summary>

<div dir="rtl">

`GET /sdk-apps/{id}/forms`

دامنهٔ کلید: `broker.read` · سندباکس: خیر

فرم‌های ثبت‌نام/نظرسنجی که در اپ یا وب نمایش داده می‌شود.

ثبت فرم، مخاطب را در گروهی از دفترچه می‌گذارد.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه اپ. |

**پارامترهای مسیر**

```json
{
  "id": "8"
}
```

**نمونهٔ پاسخ**

```json
[
  {
    "id": "4",
    "name": "ثبت‌نام خبرنامه",
    "title": "عضو شوید",
    "status": "active"
  }
]
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | اپ پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="push-form-create"></a>
<details>
<summary><code>POST</code> <b>ساخت فرم</b> — <code>/sdk-apps/{id}/forms</code></summary>

<div dir="rtl">

`POST /sdk-apps/{id}/forms`

دامنهٔ کلید: `broker.write` · سندباکس: خیر

فرم با فیلدهای دلخواه می‌سازد.

`fields` فهرست فیلد (نوع، برچسب، الزامی بودن). `consentText` تیک رضایت اجباری می‌گذارد. اگر تأیید پیامکی شماره موبایل لازم است، `verifyLineId` خطی را بدهید که کدها را می‌فرستد و هزینه‌اش را می‌پردازد.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه اپ. |
| `name` | body | `string` | بله | نام داخلی (≤۸۰). |
| `title` | body | `string` | بله | عنوان نمایشی (≤۱۲۰). |
| `description` | body | `string` | خیر | توضیح (≤۵۰۰). |
| `fields` | body | `object[]` | خیر | فیلدهای فرم. |
| `groupName` | body | `string` | خیر | گروه دفترچه برای ثبت‌ها. |
| `consentText` | body | `string` | خیر | متن رضایت (≤۳۰۰). |
| `submitText` | body | `string` | خیر | متن دکمه. |
| `successMessage` | body | `string` | خیر | پیام موفقیت. |
| `verifyLineId` | body | `string` | خیر | خط ارسال کد تأیید موبایل. |

**پارامترهای مسیر**

```json
{
  "id": "8"
}
```

**نمونهٔ درخواست**

```json
{
  "name": "ثبت‌نام خبرنامه",
  "title": "عضو خبرنامه شوید",
  "fields": [
    {
      "key": "mobile",
      "type": "mobile",
      "label": "موبایل",
      "required": true
    }
  ],
  "consentText": "با دریافت پیام موافقم"
}
```

**نمونهٔ پاسخ**

```json
{
  "id": "4",
  "name": "ثبت‌نام خبرنامه",
  "status": "active"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 400 | `validation_error` | ورودی نامعتبر است (جزئیات در پاسخ). |

</div>
</details>


<a id="push-form-update"></a>
<details>
<summary><code>PATCH</code> <b>ویرایش فرم</b> — <code>/sdk-apps/{id}/forms/{fid}</code></summary>

<div dir="rtl">

`PATCH /sdk-apps/{id}/forms/{fid}`

دامنهٔ کلید: `broker.write` · سندباکس: خیر

فیلدهای فرم را تغییر می‌دهد.

هر فیلد ساخت قابل ویرایش است.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه اپ. |
| `fid` | path | `string` | بله | شناسه فرم. |
| `title` | body | `string` | خیر | عنوان. |
| `fields` | body | `object[]` | خیر | فیلدها. |
| `status` | body | `string` | خیر | وضعیت. |

**پارامترهای مسیر**

```json
{
  "id": "8",
  "fid": "4"
}
```

**نمونهٔ درخواست**

```json
{
  "title": "عضو شوید"
}
```

**نمونهٔ پاسخ**

```json
{
  "id": "4",
  "title": "عضو شوید"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | فرم پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="push-form-delete"></a>
<details>
<summary><code>DELETE</code> <b>حذف فرم</b> — <code>/sdk-apps/{id}/forms/{fid}</code></summary>

<div dir="rtl">

`DELETE /sdk-apps/{id}/forms/{fid}`

دامنهٔ کلید: `broker.write` · سندباکس: خیر

فرم را حذف می‌کند.

پاسخ بدون بدنه (۲۰۴). مخاطبان ثبت‌شده می‌مانند.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه اپ. |
| `fid` | path | `string` | بله | شناسه فرم. |

**پارامترهای مسیر**

```json
{
  "id": "8",
  "fid": "4"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | فرم پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="push-form-stats"></a>
<details>
<summary><code>GET</code> <b>آمار فرم</b> — <code>/sdk-apps/{id}/forms/{fid}/stats</code></summary>

<div dir="rtl">

`GET /sdk-apps/{id}/forms/{fid}/stats`

دامنهٔ کلید: `broker.read` · سندباکس: خیر

نمایش، ثبت و نرخ تبدیل فرم.

`days` از ۱ تا ۳۶۶.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه اپ. |
| `fid` | path | `string` | بله | شناسه فرم. |
| `days` | query | `integer` | خیر | تعداد روز. |

**پارامترهای مسیر**

```json
{
  "id": "8",
  "fid": "4"
}
```

**پارامترهای پرس‌وجو**

```json
{
  "days": "30"
}
```

**نمونهٔ پاسخ**

```json
{
  "views": 900,
  "submissions": 140,
  "conversion": 15.6
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | فرم پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="push-feeds"></a>
<details>
<summary><code>GET</code> <b>فیدهای خودکار</b> — <code>/sdk-apps/{id}/feeds</code></summary>

<div dir="rtl">

`GET /sdk-apps/{id}/feeds`

دامنهٔ کلید: `broker.read` · سندباکس: خیر

فیدهای RSS/Atom که با انتشار مطلب جدید پوش می‌فرستند.

بازه بررسی ۱۵ تا ۱۴۴۰ دقیقه.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه اپ. |

**پارامترهای مسیر**

```json
{
  "id": "8"
}
```

**نمونهٔ پاسخ**

```json
[
  {
    "id": "2",
    "name": "وبلاگ",
    "url": "https://blog.example.com/feed",
    "intervalMinutes": 60,
    "status": "active"
  }
]
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | اپ پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="push-feed-create"></a>
<details>
<summary><code>POST</code> <b>ساخت فید</b> — <code>/sdk-apps/{id}/feeds</code></summary>

<div dir="rtl">

`POST /sdk-apps/{id}/feeds`

دامنهٔ کلید: `broker.write` · سندباکس: خیر

یک فید را به اپ وصل می‌کند.

در هر بررسی حداکثر `maxPerRun` (۱ تا ۵) مطلب جدید پوش می‌شود. سقف ۲۰ فید در ساعت.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه اپ. |
| `name` | body | `string` | بله | نام. |
| `url` | body | `string` | بله | نشانی فید (۸ تا ۵۰۰ نویسه). |
| `intervalMinutes` | body | `integer` | خیر | بازه بررسی (۱۵ تا ۱۴۴۰، پیش‌فرض ۶۰). |
| `maxPerRun` | body | `integer` | خیر | سقف مطلب در هر بررسی (۱ تا ۵، پیش‌فرض ۳). |
| `target` | body | `object` | خیر | مخاطب پوش؛ پیش‌فرض `{ all: true }`. |

**پارامترهای مسیر**

```json
{
  "id": "8"
}
```

**نمونهٔ درخواست**

```json
{
  "name": "وبلاگ",
  "url": "https://blog.example.com/feed",
  "intervalMinutes": 60
}
```

**نمونهٔ پاسخ**

```json
{
  "id": "2",
  "status": "active"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 400 | `validation_error` | ورودی نامعتبر است (جزئیات در پاسخ). |
| 429 | `rate_limited` | تعداد درخواست از سقف مجاز بیشتر شد؛ پس از زمان `Retry-After` دوباره تلاش کنید. |

</div>
</details>


<a id="push-feed-update"></a>
<details>
<summary><code>PATCH</code> <b>ویرایش فید</b> — <code>/sdk-apps/{id}/feeds/{fid}</code></summary>

<div dir="rtl">

`PATCH /sdk-apps/{id}/feeds/{fid}`

دامنهٔ کلید: `broker.write` · سندباکس: خیر

تنظیمات یا وضعیت فید را تغییر می‌دهد.

سقف ۳۰ بار در ساعت.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه اپ. |
| `fid` | path | `string` | بله | شناسه فید. |
| `intervalMinutes` | body | `integer` | خیر | بازه بررسی. |
| `status` | body | `string` | خیر | `active` یا `paused`. |

**پارامترهای مسیر**

```json
{
  "id": "8",
  "fid": "2"
}
```

**نمونهٔ درخواست**

```json
{
  "status": "paused"
}
```

**نمونهٔ پاسخ**

```json
{
  "id": "2",
  "status": "paused"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | فید پیدا نشد یا متعلق به شما نیست. |
| 429 | `rate_limited` | تعداد درخواست از سقف مجاز بیشتر شد؛ پس از زمان `Retry-After` دوباره تلاش کنید. |

</div>
</details>


<a id="push-feed-delete"></a>
<details>
<summary><code>DELETE</code> <b>حذف فید</b> — <code>/sdk-apps/{id}/feeds/{fid}</code></summary>

<div dir="rtl">

`DELETE /sdk-apps/{id}/feeds/{fid}`

دامنهٔ کلید: `broker.write` · سندباکس: خیر

فید را حذف می‌کند.

پاسخ بدون بدنه (۲۰۴).

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه اپ. |
| `fid` | path | `string` | بله | شناسه فید. |

**پارامترهای مسیر**

```json
{
  "id": "8",
  "fid": "2"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | فید پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="push-feed-check"></a>
<details>
<summary><code>POST</code> <b>بررسی فوری فید</b> — <code>/sdk-apps/{id}/feeds/{fid}/check</code></summary>

<div dir="rtl">

`POST /sdk-apps/{id}/feeds/{fid}/check`

دامنهٔ کلید: `broker.write` · سندباکس: خیر

فید را همین حالا می‌خواند و مطالب جدید را پوش می‌کند.

سقف ۱۰ بار در دقیقه.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه اپ. |
| `fid` | path | `string` | بله | شناسه فید. |

**پارامترهای مسیر**

```json
{
  "id": "8",
  "fid": "2"
}
```

**نمونهٔ پاسخ**

```json
{
  "found": 2,
  "sent": 2
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | فید پیدا نشد یا متعلق به شما نیست. |
| 429 | `rate_limited` | تعداد درخواست از سقف مجاز بیشتر شد؛ پس از زمان `Retry-After` دوباره تلاش کنید. |

</div>
</details>
