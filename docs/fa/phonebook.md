# دفترچه تلفن

[← همهٔ دسته‌ها](README.md) · **فارسی** · [English](../en/phonebook.md) · [العربية](../ar/phonebook.md) · [Türkçe](../tr/phonebook.md) · [Русский](../ru/phonebook.md)

<div dir="rtl">

روی هر مورد بزنید تا باز شود.

</div>

<a id="list-groups"></a>
<details>
<summary><code>GET</code> <b>گروه‌های دفترچه تلفن</b> — <code>/phonebook/groups</code></summary>

<div dir="rtl">

`GET /phonebook/groups`

دامنهٔ کلید: `phonebook.read` · سندباکس: خیر

فهرست گروه‌ها با تعداد مخاطبین.

شناسه گروه را در `groupIds` ارسال گروهی استفاده کنید.

**فیلدهای هر گروه:** `id` شناسه، `name` نام، `contacts` تعداد مخاطبان، `createdAt` زمان ساخت (ISO 8601، UTC).

**نمونهٔ پاسخ**

```json
[
  {
    "id": "12",
    "name": "مشتریان",
    "contacts": 1840,
    "createdAt": "2026-09-20T08:00:00.000Z"
  }
]
```

</div>
</details>


<a id="create-group"></a>
<details>
<summary><code>POST</code> <b>ساخت گروه</b> — <code>/phonebook/groups</code></summary>

<div dir="rtl">

`POST /phonebook/groups`

دامنهٔ کلید: `phonebook.write` · سندباکس: خیر

یک گروه جدید در دفترچه تلفن بسازید.

نام گروه باید یکتا باشد.

**فیلدهای پاسخ:** `id` شناسه گروه جدید و `name` نام ثبت‌شده.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `name` | body | `string` | بله | نام گروه (حداکثر ۱۲۰ نویسه). |

**نمونهٔ درخواست**

```json
{
  "name": "مشتریان وفادار"
}
```

**نمونهٔ پاسخ**

```json
{
  "id": "13",
  "name": "مشتریان وفادار"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 409 | `` | گروهی با این نام وجود دارد. |

</div>
</details>


<a id="add-contacts"></a>
<details>
<summary><code>POST</code> <b>افزودن مخاطب</b> — <code>/phonebook/groups/{id}/contacts</code></summary>

<div dir="rtl">

`POST /phonebook/groups/{id}/contacts`

دامنهٔ کلید: `phonebook.write` · سندباکس: خیر

افزودن چند مخاطب به یک گروه.

شماره‌های نامعتبر و تکراری رد می‌شوند و در پاسخ شمارش می‌شوند؛ باقی ثبت می‌شود. حداکثر ۱۰٬۰۰۰ مخاطب در هر درخواست.

**فیلدهای پاسخ:**
- `added` — تعداد مخاطب جدیدِ ثبت‌شده.
- `duplicates` — تعداد شماره‌های تکراری (در همین درخواست یا از قبل در گروه) که نادیده گرفته شد.
- `invalid` — تعداد شماره‌های نامعتبر که رد شد.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه گروه. |
| `contacts` | body | `object[]` | بله | آرایه‌ای از `{ mobile, name? }`. |

**پارامترهای مسیر**

```json
{
  "id": "12"
}
```

**نمونهٔ درخواست**

```json
{
  "contacts": [
    {
      "mobile": "09121234567",
      "name": "علی"
    },
    {
      "mobile": "09351234567"
    }
  ]
}
```

**نمونهٔ پاسخ**

```json
{
  "added": 2,
  "duplicates": 0,
  "invalid": 0
}
```

</div>
</details>


<a id="pb-group-get"></a>
<details>
<summary><code>GET</code> <b>جزئیات گروه</b> — <code>/phonebook/groups/{id}</code></summary>

<div dir="rtl">

`GET /phonebook/groups/{id}`

دامنهٔ کلید: `phonebook.read` · سندباکس: خیر

مشخصات یک گروه و تعداد اعضا.

شامل نام، توضیح، تعداد مخاطب و تعداد لغو عضویت‌شده‌ها.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه گروه. |

**پارامترهای مسیر**

```json
{
  "id": "12"
}
```

**نمونهٔ پاسخ**

```json
{
  "id": "12",
  "name": "مشتریان ویژه",
  "description": null,
  "contactCount": 340,
  "optedOut": 4
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | گروه پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="pb-group-update"></a>
<details>
<summary><code>PATCH</code> <b>ویرایش گروه</b> — <code>/phonebook/groups/{id}</code></summary>

<div dir="rtl">

`PATCH /phonebook/groups/{id}`

دامنهٔ کلید: `phonebook.write` · سندباکس: خیر

نام یا توضیح گروه را تغییر می‌دهد.

فقط فیلدهای ارسالی تغییر می‌کنند.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه گروه. |
| `name` | body | `string` | خیر | نام جدید (حداکثر ۱۲۰ نویسه). |
| `description` | body | `string` | خیر | توضیح (حداکثر ۳۰۰ نویسه). |

**پارامترهای مسیر**

```json
{
  "id": "12"
}
```

**نمونهٔ درخواست**

```json
{
  "name": "مشتریان طلایی"
}
```

**نمونهٔ پاسخ**

```json
{
  "id": "12",
  "name": "مشتریان طلایی"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | گروه پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="pb-group-delete"></a>
<details>
<summary><code>DELETE</code> <b>حذف گروه</b> — <code>/phonebook/groups/{id}</code></summary>

<div dir="rtl">

`DELETE /phonebook/groups/{id}`

دامنهٔ کلید: `phonebook.write` · سندباکس: خیر

گروه را حذف می‌کند.

پاسخ بدون بدنه (۲۰۴). خود مخاطبان حذف نمی‌شوند و در «همه مخاطبان» می‌مانند.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه گروه. |

**پارامترهای مسیر**

```json
{
  "id": "12"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | گروه پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="pb-group-contacts"></a>
<details>
<summary><code>GET</code> <b>مخاطبین یک گروه</b> — <code>/phonebook/groups/{id}/contacts</code></summary>

<div dir="rtl">

`GET /phonebook/groups/{id}/contacts`

دامنهٔ کلید: `phonebook.read` · سندباکس: خیر

فهرست اعضای گروه با جست‌وجو و صفحه‌بندی.

یا صفحه‌بندی عددی (`page`/`pageSize`) یا مکان‌نمایی (`take`/`after`). `q` در نام، شماره و ایمیل جست‌وجو می‌کند.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه گروه. |
| `q` | query | `string` | خیر | عبارت جست‌وجو. |
| `page` | query | `integer` | خیر | شماره صفحه. |
| `pageSize` | query | `integer` | خیر | اندازه صفحه. |
| `take` | query | `integer` | خیر | تعداد (حالت مکان‌نما). |
| `after` | query | `string` | خیر | شناسه آخرین ردیف صفحه قبل. |

**پارامترهای مسیر**

```json
{
  "id": "12"
}
```

**پارامترهای پرس‌وجو**

```json
{
  "take": "2"
}
```

**نمونهٔ پاسخ**

```json
[
  {
    "id": "801",
    "mobile": "09121234567",
    "name": "علی",
    "optedOut": false
  }
]
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | گروه پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="pb-group-import"></a>
<details>
<summary><code>POST</code> <b>درون‌ریزی مخاطب از فایل</b> — <code>/phonebook/groups/{id}/import</code></summary>

<div dir="rtl">

`POST /phonebook/groups/{id}/import`

دامنهٔ کلید: `phonebook.write` · سندباکس: خیر

فایل CSV/TXT را به گروه اضافه می‌کند.

درخواست `multipart/form-data` با فیلد `file` (حداکثر ۵ مگابایت). هر خط: `شماره[,نام]`. پاسخ مثل افزودن مخاطب شامل `added`، `duplicates` و `invalid` است.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه گروه. |
| `file` | body | `file` | بله | فایل CSV یا TXT. |

**پارامترهای مسیر**

```json
{
  "id": "12"
}
```

**نمونهٔ پاسخ**

```json
{
  "added": 120,
  "duplicates": 3,
  "invalid": 1
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 400 | `validation_error` | ورودی نامعتبر است (جزئیات در پاسخ). |
| 404 | `not_found` | گروه پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="pb-group-members-add"></a>
<details>
<summary><code>POST</code> <b>افزودن مخاطب موجود به گروه</b> — <code>/phonebook/groups/{id}/members</code></summary>

<div dir="rtl">

`POST /phonebook/groups/{id}/members`

دامنهٔ کلید: `phonebook.write` · سندباکس: خیر

مخاطبین موجود را به گروه هم اضافه می‌کند (عضویت در چند گروه ممکن است).

تا ۵۰۰۰ شناسه در هر درخواست.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه گروه. |
| `contactIds` | body | `string[]` | بله | شناسه مخاطبین. |

**پارامترهای مسیر**

```json
{
  "id": "12"
}
```

**نمونهٔ درخواست**

```json
{
  "contactIds": [
    "801",
    "802"
  ]
}
```

**نمونهٔ پاسخ**

```json
{
  "added": 2
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | گروه پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="pb-group-member-remove"></a>
<details>
<summary><code>DELETE</code> <b>خروج یک مخاطب از گروه</b> — <code>/phonebook/groups/{id}/contacts/{contactId}</code></summary>

<div dir="rtl">

`DELETE /phonebook/groups/{id}/contacts/{contactId}`

دامنهٔ کلید: `phonebook.write` · سندباکس: خیر

مخاطب را فقط از این گروه خارج می‌کند.

پاسخ بدون بدنه (۲۰۴). خود مخاطب حذف نمی‌شود.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه گروه. |
| `contactId` | path | `string` | بله | شناسه مخاطب. |

**پارامترهای مسیر**

```json
{
  "id": "12",
  "contactId": "801"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | گروه یا مخاطب پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="pb-group-members-remove"></a>
<details>
<summary><code>POST</code> <b>خروج چند مخاطب از گروه</b> — <code>/phonebook/groups/{id}/members/remove</code></summary>

<div dir="rtl">

`POST /phonebook/groups/{id}/members/remove`

دامنهٔ کلید: `phonebook.write` · سندباکس: خیر

چند مخاطب را یک‌جا از گروه بیرون می‌آورد.

تا ۵۰۰ شناسه. پاسخ تعداد خارج‌شده‌ها را می‌دهد.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه گروه. |
| `contactIds` | body | `string[]` | بله | شناسه مخاطبین. |

**پارامترهای مسیر**

```json
{
  "id": "12"
}
```

**نمونهٔ درخواست**

```json
{
  "contactIds": [
    "801",
    "802"
  ]
}
```

**نمونهٔ پاسخ**

```json
{
  "removed": 2
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | گروه پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="pb-contacts"></a>
<details>
<summary><code>GET</code> <b>همه مخاطبان</b> — <code>/phonebook/contacts</code></summary>

<div dir="rtl">

`GET /phonebook/contacts`

دامنهٔ کلید: `phonebook.read` · سندباکس: خیر

همه افراد دفترچه (پیامک، ایمیل، دستگاه‌های اپ، فرم‌ها).

`groupless=1` فقط مخاطبانی را می‌دهد که در هیچ گروهی نیستند.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `q` | query | `string` | خیر | عبارت جست‌وجو. |
| `groupless` | query | `string` | خیر | `1` یا `true` برای مخاطبان بدون گروه. |
| `page` | query | `integer` | خیر | شماره صفحه. |
| `pageSize` | query | `integer` | خیر | اندازه صفحه. |
| `take` | query | `integer` | خیر | تعداد (حالت مکان‌نما). |
| `after` | query | `string` | خیر | شناسه آخرین ردیف. |

**پارامترهای پرس‌وجو**

```json
{
  "groupless": "1",
  "take": "20"
}
```

**نمونهٔ پاسخ**

```json
[
  {
    "id": "801",
    "mobile": "09121234567",
    "name": "علی",
    "email": null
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


<a id="pb-contact-create"></a>
<details>
<summary><code>POST</code> <b>ساخت مخاطب</b> — <code>/phonebook/contacts</code></summary>

<div dir="rtl">

`POST /phonebook/contacts`

دامنهٔ کلید: `phonebook.write` · سندباکس: خیر

یک مخاطب با جزئیات کامل می‌سازد و می‌تواند هم‌زمان به گروه‌ها اضافه کند.

حداقل یکی از `mobile` یا `email` لازم است. `birth` را شمسی بدهید (`YYYY/MM/DD` یا `MM/DD`) و در پایگاه داده میلادی ذخیره می‌شود. `fields` تا ۱۲ فیلد دلخواه (کلید ≤۴۰، مقدار ≤۲۰۰ نویسه).

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `mobile` | body | `string` | خیر | شماره موبایل. |
| `email` | body | `string` | خیر | ایمیل. |
| `name` | body | `string` | خیر | نام. |
| `lastName` | body | `string` | خیر | نام خانوادگی. |
| `company` | body | `string` | خیر | شرکت. |
| `city` | body | `string` | خیر | شهر. |
| `note` | body | `string` | خیر | یادداشت. |
| `birth` | body | `string` | خیر | تولد شمسی. |
| `fields` | body | `object` | خیر | فیلدهای دلخواه. |
| `groupIds` | body | `string[]` | خیر | گروه‌هایی که مخاطب به آن‌ها اضافه شود (حداکثر ۵۰). |
| `optedOut` | body | `boolean` | خیر | لغو عضویت از ارسال‌ها. |

**نمونهٔ درخواست**

```json
{
  "mobile": "09121234567",
  "name": "علی",
  "lastName": "رضایی",
  "birth": "1370/05/12",
  "groupIds": [
    "12"
  ]
}
```

**نمونهٔ پاسخ**

```json
{
  "id": "801",
  "mobile": "09121234567",
  "name": "علی"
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


<a id="pb-contacts-delete"></a>
<details>
<summary><code>POST</code> <b>حذف گروهی مخاطبان</b> — <code>/phonebook/contacts/delete</code></summary>

<div dir="rtl">

`POST /phonebook/contacts/delete`

دامنهٔ کلید: `phonebook.write` · سندباکس: خیر

چند مخاطب را از همه گروه‌ها، ایمیل و دستگاه‌ها حذف می‌کند.

تا ۵۰۰ شناسه در هر درخواست؛ برگشت‌پذیر نیست.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `contactIds` | body | `string[]` | بله | شناسه مخاطبین. |

**نمونهٔ درخواست**

```json
{
  "contactIds": [
    "801",
    "802"
  ]
}
```

**نمونهٔ پاسخ**

```json
{
  "deleted": 2
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |

</div>
</details>


<a id="pb-contact-update"></a>
<details>
<summary><code>PATCH</code> <b>ویرایش مخاطب</b> — <code>/phonebook/contacts/{id}</code></summary>

<div dir="rtl">

`PATCH /phonebook/contacts/{id}`

دامنهٔ کلید: `phonebook.write` · سندباکس: خیر

فیلدهای مخاطب را به‌روز می‌کند.

فقط فیلدهای ارسالی تغییر می‌کنند. `optedOut: true` مخاطب را از همه ارسال‌ها کنار می‌گذارد.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه مخاطب. |
| `mobile` | body | `string` | خیر | موبایل. |
| `name` | body | `string` | خیر | نام. |
| `email` | body | `string` | خیر | ایمیل. |
| `optedOut` | body | `boolean` | خیر | لغو عضویت. |
| `fields` | body | `object` | خیر | فیلدهای دلخواه. |

**پارامترهای مسیر**

```json
{
  "id": "801"
}
```

**نمونهٔ درخواست**

```json
{
  "name": "علی‌اکبر"
}
```

**نمونهٔ پاسخ**

```json
{
  "id": "801",
  "name": "علی‌اکبر"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | مخاطب پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="pb-contact-delete"></a>
<details>
<summary><code>DELETE</code> <b>حذف مخاطب</b> — <code>/phonebook/contacts/{id}</code></summary>

<div dir="rtl">

`DELETE /phonebook/contacts/{id}`

دامنهٔ کلید: `phonebook.write` · سندباکس: خیر

مخاطب را از همه‌جا حذف می‌کند.

پاسخ بدون بدنه (۲۰۴).

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه مخاطب. |

**پارامترهای مسیر**

```json
{
  "id": "801"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | مخاطب پیدا نشد یا متعلق به شما نیست. |

</div>
</details>
