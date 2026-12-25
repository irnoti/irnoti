# VoIP: پروژه‌ها (چهار حالت)، ترانک و سرور

[← همهٔ دسته‌ها](README.md) · **فارسی** · [English](../en/voip-workspaces.md) · [العربية](../ar/voip-workspaces.md) · [Türkçe](../tr/voip-workspaces.md) · [Русский](../ru/voip-workspaces.md)

<div dir="rtl">

روی هر مورد بزنید تا باز شود.

</div>

<a id="voip-ws-list"></a>
<details>
<summary><code>GET</code> <b>فهرست پروژه‌های VoIP</b> — <code>/voip/workspaces</code></summary>

<div dir="rtl">

`GET /voip/workspaces`

دامنهٔ کلید: `sms.read` · سندباکس: خیر

پروژه‌های VoIP شما.

پروژه VoIP چهار حالت دارد (`hosted`، `own_pbx_number`، `managed_pbx`، `shared`) و مشخص می‌کند شماره از ما خریده می‌شود یا نه و سرور از ماست یا سانترال خودتان. پروژه همیشه شخصی است؛ کلید پروژه (project key) به این مسیرها دسترسی ندارد و امکان VoIP در گروه کاربری لازم است. دامنه `sms.read` برای خواندن و `sms.send` برای تغییر.

**نمونهٔ پاسخ**

```json
[
  {
    "id": "3",
    "name": "دفتر مرکزی",
    "mode": "hosted"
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


<a id="voip-ws-create"></a>
<details>
<summary><code>POST</code> <b>ساخت پروژه VoIP</b> — <code>/voip/workspaces</code></summary>

<div dir="rtl">

`POST /voip/workspaces`

دامنهٔ کلید: `sms.send` · سندباکس: خیر

پروژه تازه با یکی از چهار حالت می‌سازد.

پروژه VoIP چهار حالت دارد (`hosted`، `own_pbx_number`، `managed_pbx`، `shared`) و مشخص می‌کند شماره از ما خریده می‌شود یا نه و سرور از ماست یا سانترال خودتان. پروژه همیشه شخصی است؛ کلید پروژه (project key) به این مسیرها دسترسی ندارد و امکان VoIP در گروه کاربری لازم است. دامنه `sms.read` برای خواندن و `sms.send` برای تغییر. سقف ۱۰ درخواست در دقیقه.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `name` | body | `string` | بله | نام پروژه (حداکثر ۸۰ نویسه). |
| `mode` | body | `string` | بله | یکی از `hosted`، `own_pbx_number`، `managed_pbx`، `shared`. |

**نمونهٔ درخواست**

```json
{
  "name": "دفتر مرکزی",
  "mode": "hosted"
}
```

**نمونهٔ پاسخ**

```json
{
  "id": "3",
  "name": "دفتر مرکزی",
  "mode": "hosted"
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


<a id="voip-ws-get"></a>
<details>
<summary><code>GET</code> <b>جزئیات پروژه VoIP</b> — <code>/voip/workspaces/{id}</code></summary>

<div dir="rtl">

`GET /voip/workspaces/{id}`

دامنهٔ کلید: `sms.read` · سندباکس: خیر

شماره‌ها، ترانک‌ها، سرور و وضعیت آمادگی پروژه.

پروژه VoIP چهار حالت دارد (`hosted`، `own_pbx_number`، `managed_pbx`، `shared`) و مشخص می‌کند شماره از ما خریده می‌شود یا نه و سرور از ماست یا سانترال خودتان. پروژه همیشه شخصی است؛ کلید پروژه (project key) به این مسیرها دسترسی ندارد و امکان VoIP در گروه کاربری لازم است. دامنه `sms.read` برای خواندن و `sms.send` برای تغییر.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه پروژه VoIP. |

**پارامترهای مسیر**

```json
{
  "id": "3"
}
```

**نمونهٔ پاسخ**

```json
{
  "id": "3",
  "name": "دفتر مرکزی",
  "mode": "hosted",
  "numbers": [],
  "trunks": []
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | پروژه یا مورد پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="voip-ws-rename"></a>
<details>
<summary><code>PATCH</code> <b>تغییر نام پروژه VoIP</b> — <code>/voip/workspaces/{id}</code></summary>

<div dir="rtl">

`PATCH /voip/workspaces/{id}`

دامنهٔ کلید: `sms.send` · سندباکس: خیر

نام پروژه را عوض می‌کند.

پروژه VoIP چهار حالت دارد (`hosted`، `own_pbx_number`، `managed_pbx`، `shared`) و مشخص می‌کند شماره از ما خریده می‌شود یا نه و سرور از ماست یا سانترال خودتان. پروژه همیشه شخصی است؛ کلید پروژه (project key) به این مسیرها دسترسی ندارد و امکان VoIP در گروه کاربری لازم است. دامنه `sms.read` برای خواندن و `sms.send` برای تغییر.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه پروژه VoIP. |
| `name` | body | `string` | بله | نام تازه (حداکثر ۸۰ نویسه). |

**پارامترهای مسیر**

```json
{
  "id": "3"
}
```

**نمونهٔ درخواست**

```json
{
  "name": "شعبه شرق"
}
```

**نمونهٔ پاسخ**

```json
{
  "id": "3",
  "name": "شعبه شرق"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 400 | `validation_error` | ورودی نامعتبر است (جزئیات در پاسخ). |
| 404 | `not_found` | پروژه یا مورد پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="voip-ws-delete"></a>
<details>
<summary><code>DELETE</code> <b>حذف پروژه VoIP</b> — <code>/voip/workspaces/{id}</code></summary>

<div dir="rtl">

`DELETE /voip/workspaces/{id}`

دامنهٔ کلید: `sms.send` · سندباکس: خیر

پروژه را حذف می‌کند (پاسخ ۲۰۴، بدون بدنه).

پروژه VoIP چهار حالت دارد (`hosted`، `own_pbx_number`، `managed_pbx`، `shared`) و مشخص می‌کند شماره از ما خریده می‌شود یا نه و سرور از ماست یا سانترال خودتان. پروژه همیشه شخصی است؛ کلید پروژه (project key) به این مسیرها دسترسی ندارد و امکان VoIP در گروه کاربری لازم است. دامنه `sms.read` برای خواندن و `sms.send` برای تغییر.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه پروژه VoIP. |

**پارامترهای مسیر**

```json
{
  "id": "3"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | پروژه یا مورد پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="voip-ws-agent-rotate"></a>
<details>
<summary><code>POST</code> <b>چرخش توکن عامل سانترال</b> — <code>/voip/workspaces/{id}/agent/rotate</code></summary>

<div dir="rtl">

`POST /voip/workspaces/{id}/agent/rotate`

دامنهٔ کلید: `sms.send` · سندباکس: خیر

توکن عامل (Agent) نصب‌شده روی سانترال خودتان را عوض می‌کند.

پروژه VoIP چهار حالت دارد (`hosted`، `own_pbx_number`، `managed_pbx`، `shared`) و مشخص می‌کند شماره از ما خریده می‌شود یا نه و سرور از ماست یا سانترال خودتان. پروژه همیشه شخصی است؛ کلید پروژه (project key) به این مسیرها دسترسی ندارد و امکان VoIP در گروه کاربری لازم است. دامنه `sms.read` برای خواندن و `sms.send` برای تغییر. توکن قبلی بلافاصله از کار می‌افتد و توکن تازه فقط یک بار نمایش داده می‌شود. سقف ۵ درخواست در دقیقه.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه پروژه VoIP. |

**پارامترهای مسیر**

```json
{
  "id": "3"
}
```

**نمونهٔ پاسخ**

```json
{
  "token": "irn_agent_…"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | پروژه یا مورد پیدا نشد یا متعلق به شما نیست. |
| 429 | `rate_limited` | تعداد درخواست از سقف مجاز بیشتر شد؛ پس از زمان `Retry-After` دوباره تلاش کنید. |

</div>
</details>


<a id="voip-ws-server-get"></a>
<details>
<summary><code>GET</code> <b>خواندن تنظیم سرور</b> — <code>/voip/workspaces/{id}/server</code></summary>

<div dir="rtl">

`GET /voip/workspaces/{id}/server`

دامنهٔ کلید: `sms.read` · سندباکس: خیر

آدرس‌ها، پورت‌ها و تنظیم سانترال پروژه.

پروژه VoIP چهار حالت دارد (`hosted`، `own_pbx_number`، `managed_pbx`، `shared`) و مشخص می‌کند شماره از ما خریده می‌شود یا نه و سرور از ماست یا سانترال خودتان. پروژه همیشه شخصی است؛ کلید پروژه (project key) به این مسیرها دسترسی ندارد و امکان VoIP در گروه کاربری لازم است. دامنه `sms.read` برای خواندن و `sms.send` برای تغییر.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه پروژه VoIP. |

**پارامترهای مسیر**

```json
{
  "id": "3"
}
```

**نمونهٔ پاسخ**

```json
{
  "sipDomain": "pbx.example.com",
  "sipUdpPort": 5060
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | پروژه یا مورد پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="voip-ws-server-put"></a>
<details>
<summary><code>PUT</code> <b>ذخیره تنظیم سرور</b> — <code>/voip/workspaces/{id}/server</code></summary>

<div dir="rtl">

`PUT /voip/workspaces/{id}/server`

دامنهٔ کلید: `sms.send` · سندباکس: خیر

دامنه، آدرس و پورت‌های SIP، آدرس‌های پشتیبان و سقف کانال سانترال را ذخیره می‌کند.

پروژه VoIP چهار حالت دارد (`hosted`، `own_pbx_number`، `managed_pbx`، `shared`) و مشخص می‌کند شماره از ما خریده می‌شود یا نه و سرور از ماست یا سانترال خودتان. پروژه همیشه شخصی است؛ کلید پروژه (project key) به این مسیرها دسترسی ندارد و امکان VoIP در گروه کاربری لازم است. دامنه `sms.read` برای خواندن و `sms.send` برای تغییر. سقف ۲۰ درخواست در دقیقه.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه پروژه VoIP. |
| `sipDomain` | body | `string` | خیر | دامنه SIP. |
| `sipHost` | body | `string` | خیر | آدرس اصلی سرور. |
| `sipBackupHosts` | body | `string[]` | خیر | آدرس‌های پشتیبان. |
| `sipUdpPort` | body | `integer` | خیر | پورت UDP. |
| `sipTcpPort` | body | `integer` | خیر | پورت TCP. |
| `sipTlsPort` | body | `integer` | خیر | پورت TLS. |
| `sipWsUrl` | body | `string` | خیر | آدرس WebSocket برای سافت‌فون. |
| `maxChannels` | body | `integer` | خیر | سقف تماس هم‌زمان. |

**پارامترهای مسیر**

```json
{
  "id": "3"
}
```

**نمونهٔ درخواست**

```json
{
  "sipDomain": "pbx.example.com",
  "sipUdpPort": 5060
}
```

**نمونهٔ پاسخ**

```json
{
  "sipDomain": "pbx.example.com",
  "sipUdpPort": 5060
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 400 | `validation_error` | ورودی نامعتبر است (جزئیات در پاسخ). |
| 404 | `not_found` | پروژه یا مورد پیدا نشد یا متعلق به شما نیست. |
| 429 | `rate_limited` | تعداد درخواست از سقف مجاز بیشتر شد؛ پس از زمان `Retry-After` دوباره تلاش کنید. |

</div>
</details>


<a id="voip-ws-number-attach"></a>
<details>
<summary><code>POST</code> <b>اتصال شماره خریداری‌شده</b> — <code>/voip/workspaces/{id}/numbers</code></summary>

<div dir="rtl">

`POST /voip/workspaces/{id}/numbers`

دامنهٔ کلید: `sms.send` · سندباکس: خیر

شماره خریداری‌شده را به پروژه وصل می‌کند.

پروژه VoIP چهار حالت دارد (`hosted`، `own_pbx_number`، `managed_pbx`، `shared`) و مشخص می‌کند شماره از ما خریده می‌شود یا نه و سرور از ماست یا سانترال خودتان. پروژه همیشه شخصی است؛ کلید پروژه (project key) به این مسیرها دسترسی ندارد و امکان VoIP در گروه کاربری لازم است. دامنه `sms.read` برای خواندن و `sms.send` برای تغییر.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه پروژه VoIP. |
| `numberId` | body | `string` | بله | شناسه شماره خریداری‌شده. |

**پارامترهای مسیر**

```json
{
  "id": "3"
}
```

**نمونهٔ درخواست**

```json
{
  "numberId": "9"
}
```

**نمونهٔ پاسخ**

```json
{
  "numberId": "9",
  "workspaceId": "3"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 400 | `validation_error` | ورودی نامعتبر است (جزئیات در پاسخ). |
| 404 | `not_found` | پروژه یا مورد پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="voip-ws-number-detach"></a>
<details>
<summary><code>DELETE</code> <b>جدا کردن شماره از پروژه</b> — <code>/voip/workspaces/{id}/numbers/{numberId}</code></summary>

<div dir="rtl">

`DELETE /voip/workspaces/{id}/numbers/{numberId}`

دامنهٔ کلید: `sms.send` · سندباکس: خیر

شماره را از پروژه جدا می‌کند (۲۰۴).

پروژه VoIP چهار حالت دارد (`hosted`، `own_pbx_number`، `managed_pbx`، `shared`) و مشخص می‌کند شماره از ما خریده می‌شود یا نه و سرور از ماست یا سانترال خودتان. پروژه همیشه شخصی است؛ کلید پروژه (project key) به این مسیرها دسترسی ندارد و امکان VoIP در گروه کاربری لازم است. دامنه `sms.read` برای خواندن و `sms.send` برای تغییر.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه پروژه VoIP. |
| `numberId` | path | `string` | بله | شناسه شماره. |

**پارامترهای مسیر**

```json
{
  "id": "3",
  "numberId": "9"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | پروژه یا مورد پیدا نشد یا متعلق به شما نیست. |

</div>
</details>


<a id="voip-ws-own-numbers"></a>
<details>
<summary><code>POST</code> <b>ثبت شماره‌های خودتان</b> — <code>/voip/workspaces/{id}/own-numbers</code></summary>

<div dir="rtl">

`POST /voip/workspaces/{id}/own-numbers`

دامنهٔ کلید: `sms.send` · سندباکس: خیر

شماره‌های خط خودتان را (برای حالت‌هایی که شماره از ما خریده نمی‌شود) ثبت می‌کند.

پروژه VoIP چهار حالت دارد (`hosted`، `own_pbx_number`، `managed_pbx`، `shared`) و مشخص می‌کند شماره از ما خریده می‌شود یا نه و سرور از ماست یا سانترال خودتان. پروژه همیشه شخصی است؛ کلید پروژه (project key) به این مسیرها دسترسی ندارد و امکان VoIP در گروه کاربری لازم است. دامنه `sms.read` برای خواندن و `sms.send` برای تغییر. تا ۱۰۰ شماره (۵ تا ۲۰ رقم) در هر درخواست. سقف ۱۰ درخواست در دقیقه.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه پروژه VoIP. |
| `numbers` | body | `string[]` | بله | فهرست شماره‌ها، فقط رقم. |

**پارامترهای مسیر**

```json
{
  "id": "3"
}
```

**نمونهٔ درخواست**

```json
{
  "numbers": [
    "02112345678"
  ]
}
```

**نمونهٔ پاسخ**

```json
{
  "added": 1
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 400 | `validation_error` | ورودی نامعتبر است (جزئیات در پاسخ). |
| 404 | `not_found` | پروژه یا مورد پیدا نشد یا متعلق به شما نیست. |
| 429 | `rate_limited` | تعداد درخواست از سقف مجاز بیشتر شد؛ پس از زمان `Retry-After` دوباره تلاش کنید. |

</div>
</details>


<a id="voip-ws-trunk-create"></a>
<details>
<summary><code>POST</code> <b>ساخت ترانک سفارشی</b> — <code>/voip/workspaces/{id}/trunks</code></summary>

<div dir="rtl">

`POST /voip/workspaces/{id}/trunks`

دامنهٔ کلید: `sms.send` · سندباکس: خیر

ترانک SIP به سانترال خودتان می‌سازد.

پروژه VoIP چهار حالت دارد (`hosted`، `own_pbx_number`، `managed_pbx`، `shared`) و مشخص می‌کند شماره از ما خریده می‌شود یا نه و سرور از ماست یا سانترال خودتان. پروژه همیشه شخصی است؛ کلید پروژه (project key) به این مسیرها دسترسی ندارد و امکان VoIP در گروه کاربری لازم است. دامنه `sms.read` برای خواندن و `sms.send` برای تغییر. اگر `register` درست باشد، نام کاربری و رمز لازم است. نام کاربری و رمز باید با هم بیایند. سقف ۱۰ درخواست در دقیقه.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه پروژه VoIP. |
| `name` | body | `string` | بله | نام ترانک. |
| `host` | body | `string` | بله | آدرس یا IP. |
| `backupHosts` | body | `string[]` | خیر | آدرس‌های پشتیبان. |
| `port` | body | `integer` | خیر | پیش‌فرض ۵۰۶۰. |
| `transport` | body | `string` | خیر | `udp`، `tcp` یا `tls`. |
| `username` | body | `string` | خیر | نام کاربری. |
| `secret` | body | `string` | خیر | رمز. |
| `register` | body | `boolean` | خیر | ثبت‌نام روی سرور مقصد. |
| `codecs` | body | `string[]` | خیر | از `alaw`، `ulaw`، `g722`، `g729`، `opus`. |
| `maxChannels` | body | `integer` | خیر | سقف کانال. |
| `isDefault` | body | `boolean` | خیر | ترانک پیش‌فرض. |

**پارامترهای مسیر**

```json
{
  "id": "3"
}
```

**نمونهٔ درخواست**

```json
{
  "name": "سانترال مرکزی",
  "host": "203.0.113.9",
  "transport": "udp"
}
```

**نمونهٔ پاسخ**

```json
{
  "id": "12",
  "name": "سانترال مرکزی"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 400 | `validation_error` | ورودی نامعتبر است (جزئیات در پاسخ). |
| 404 | `not_found` | پروژه یا مورد پیدا نشد یا متعلق به شما نیست. |
| 429 | `rate_limited` | تعداد درخواست از سقف مجاز بیشتر شد؛ پس از زمان `Retry-After` دوباره تلاش کنید. |

</div>
</details>


<a id="voip-ws-trunk-platform"></a>
<details>
<summary><code>POST</code> <b>ساخت ترانک روی شماره ما</b> — <code>/voip/workspaces/{id}/trunks/platform</code></summary>

<div dir="rtl">

`POST /voip/workspaces/{id}/trunks/platform`

دامنهٔ کلید: `sms.send` · سندباکس: خیر

برای شماره خریداری‌شده، ترانک پلتفرم می‌سازد تا سانترال شما با آن تماس بگیرد.

پروژه VoIP چهار حالت دارد (`hosted`، `own_pbx_number`، `managed_pbx`، `shared`) و مشخص می‌کند شماره از ما خریده می‌شود یا نه و سرور از ماست یا سانترال خودتان. پروژه همیشه شخصی است؛ کلید پروژه (project key) به این مسیرها دسترسی ندارد و امکان VoIP در گروه کاربری لازم است. دامنه `sms.read` برای خواندن و `sms.send` برای تغییر. سقف ۱۰ درخواست در دقیقه.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه پروژه VoIP. |
| `numberId` | body | `string` | بله | شناسه شماره. |
| `name` | body | `string` | خیر | نام ترانک. |
| `allowedIps` | body | `string[]` | خیر | IP یا CIDR مجاز (تا ۱۰). |
| `transport` | body | `string` | خیر | `udp`، `tcp` یا `tls`. |

**پارامترهای مسیر**

```json
{
  "id": "3"
}
```

**نمونهٔ درخواست**

```json
{
  "numberId": "9",
  "allowedIps": [
    "203.0.113.9"
  ]
}
```

**نمونهٔ پاسخ**

```json
{
  "id": "13"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 400 | `validation_error` | ورودی نامعتبر است (جزئیات در پاسخ). |
| 404 | `not_found` | پروژه یا مورد پیدا نشد یا متعلق به شما نیست. |
| 429 | `rate_limited` | تعداد درخواست از سقف مجاز بیشتر شد؛ پس از زمان `Retry-After` دوباره تلاش کنید. |

</div>
</details>


<a id="voip-ws-trunk-update"></a>
<details>
<summary><code>PUT</code> <b>ویرایش ترانک</b> — <code>/voip/workspaces/{id}/trunks/{trunkId}</code></summary>

<div dir="rtl">

`PUT /voip/workspaces/{id}/trunks/{trunkId}`

دامنهٔ کلید: `sms.send` · سندباکس: خیر

تنظیم ترانک سفارشی را کامل جایگزین می‌کند (همان فیلدهای ساخت).

پروژه VoIP چهار حالت دارد (`hosted`، `own_pbx_number`، `managed_pbx`، `shared`) و مشخص می‌کند شماره از ما خریده می‌شود یا نه و سرور از ماست یا سانترال خودتان. پروژه همیشه شخصی است؛ کلید پروژه (project key) به این مسیرها دسترسی ندارد و امکان VoIP در گروه کاربری لازم است. دامنه `sms.read` برای خواندن و `sms.send` برای تغییر. سقف ۲۰ درخواست در دقیقه.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه پروژه VoIP. |
| `trunkId` | path | `string` | بله | شناسه ترانک. |
| `name` | body | `string` | بله | نام ترانک. |
| `host` | body | `string` | بله | آدرس یا IP. |

**پارامترهای مسیر**

```json
{
  "id": "3",
  "trunkId": "12"
}
```

**نمونهٔ درخواست**

```json
{
  "name": "سانترال مرکزی",
  "host": "203.0.113.10"
}
```

**نمونهٔ پاسخ**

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
| 400 | `validation_error` | ورودی نامعتبر است (جزئیات در پاسخ). |
| 404 | `not_found` | پروژه یا مورد پیدا نشد یا متعلق به شما نیست. |
| 429 | `rate_limited` | تعداد درخواست از سقف مجاز بیشتر شد؛ پس از زمان `Retry-After` دوباره تلاش کنید. |

</div>
</details>


<a id="voip-ws-trunk-login"></a>
<details>
<summary><code>POST</code> <b>ورود ترانک</b> — <code>/voip/workspaces/{id}/trunks/{trunkId}/login</code></summary>

<div dir="rtl">

`POST /voip/workspaces/{id}/trunks/{trunkId}/login`

دامنهٔ کلید: `sms.send` · سندباکس: خیر

ثبت‌نام (Register) ترانک را روی سرور مقصد دوباره انجام می‌دهد.

پروژه VoIP چهار حالت دارد (`hosted`، `own_pbx_number`، `managed_pbx`، `shared`) و مشخص می‌کند شماره از ما خریده می‌شود یا نه و سرور از ماست یا سانترال خودتان. پروژه همیشه شخصی است؛ کلید پروژه (project key) به این مسیرها دسترسی ندارد و امکان VoIP در گروه کاربری لازم است. دامنه `sms.read` برای خواندن و `sms.send` برای تغییر. سقف ۲۰ درخواست در دقیقه.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه پروژه VoIP. |
| `trunkId` | path | `string` | بله | شناسه ترانک. |

**پارامترهای مسیر**

```json
{
  "id": "3",
  "trunkId": "12"
}
```

**نمونهٔ پاسخ**

```json
{
  "ok": true
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | پروژه یا مورد پیدا نشد یا متعلق به شما نیست. |
| 429 | `rate_limited` | تعداد درخواست از سقف مجاز بیشتر شد؛ پس از زمان `Retry-After` دوباره تلاش کنید. |

</div>
</details>


<a id="voip-ws-trunk-sync"></a>
<details>
<summary><code>POST</code> <b>همگام‌سازی ترانک</b> — <code>/voip/workspaces/{id}/trunks/{trunkId}/sync</code></summary>

<div dir="rtl">

`POST /voip/workspaces/{id}/trunks/{trunkId}/sync`

دامنهٔ کلید: `sms.send` · سندباکس: خیر

تنظیم ترانک را دوباره روی سانترال اعمال می‌کند.

پروژه VoIP چهار حالت دارد (`hosted`، `own_pbx_number`، `managed_pbx`، `shared`) و مشخص می‌کند شماره از ما خریده می‌شود یا نه و سرور از ماست یا سانترال خودتان. پروژه همیشه شخصی است؛ کلید پروژه (project key) به این مسیرها دسترسی ندارد و امکان VoIP در گروه کاربری لازم است. دامنه `sms.read` برای خواندن و `sms.send` برای تغییر. سقف ۲۰ درخواست در دقیقه.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه پروژه VoIP. |
| `trunkId` | path | `string` | بله | شناسه ترانک. |

**پارامترهای مسیر**

```json
{
  "id": "3",
  "trunkId": "12"
}
```

**نمونهٔ پاسخ**

```json
{
  "ok": true
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | پروژه یا مورد پیدا نشد یا متعلق به شما نیست. |
| 429 | `rate_limited` | تعداد درخواست از سقف مجاز بیشتر شد؛ پس از زمان `Retry-After` دوباره تلاش کنید. |

</div>
</details>


<a id="voip-ws-trunk-check"></a>
<details>
<summary><code>POST</code> <b>بررسی وضعیت ترانک‌ها</b> — <code>/voip/workspaces/{id}/trunks/check</code></summary>

<div dir="rtl">

`POST /voip/workspaces/{id}/trunks/check`

دامنهٔ کلید: `sms.read` · سندباکس: خیر

وضعیت اتصال ترانک‌های پروژه را می‌سنجد.

پروژه VoIP چهار حالت دارد (`hosted`، `own_pbx_number`، `managed_pbx`، `shared`) و مشخص می‌کند شماره از ما خریده می‌شود یا نه و سرور از ماست یا سانترال خودتان. پروژه همیشه شخصی است؛ کلید پروژه (project key) به این مسیرها دسترسی ندارد و امکان VoIP در گروه کاربری لازم است. دامنه `sms.read` برای خواندن و `sms.send` برای تغییر. سقف ۳۰ درخواست در دقیقه.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه پروژه VoIP. |

**پارامترهای مسیر**

```json
{
  "id": "3"
}
```

**نمونهٔ پاسخ**

```json
{
  "trunks": [
    {
      "id": "12",
      "online": true
    }
  ]
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | پروژه یا مورد پیدا نشد یا متعلق به شما نیست. |
| 429 | `rate_limited` | تعداد درخواست از سقف مجاز بیشتر شد؛ پس از زمان `Retry-After` دوباره تلاش کنید. |

</div>
</details>


<a id="voip-ws-trunk-delete"></a>
<details>
<summary><code>DELETE</code> <b>حذف ترانک</b> — <code>/voip/workspaces/{id}/trunks/{trunkId}</code></summary>

<div dir="rtl">

`DELETE /voip/workspaces/{id}/trunks/{trunkId}`

دامنهٔ کلید: `sms.send` · سندباکس: خیر

ترانک را حذف می‌کند (۲۰۴).

پروژه VoIP چهار حالت دارد (`hosted`، `own_pbx_number`، `managed_pbx`، `shared`) و مشخص می‌کند شماره از ما خریده می‌شود یا نه و سرور از ماست یا سانترال خودتان. پروژه همیشه شخصی است؛ کلید پروژه (project key) به این مسیرها دسترسی ندارد و امکان VoIP در گروه کاربری لازم است. دامنه `sms.read` برای خواندن و `sms.send` برای تغییر.

**پارامترها**

| پارامتر | محل | نوع | الزامی | توضیح |
|---|---|---|---|---|
| `id` | path | `string` | بله | شناسه پروژه VoIP. |
| `trunkId` | path | `string` | بله | شناسه ترانک. |

**پارامترهای مسیر**

```json
{
  "id": "3",
  "trunkId": "12"
}
```

**خطاها**

| HTTP | کد | توضیح |
|---|---|---|
| 401 | `unauthorized` | کلید API نامعتبر یا منقضی است. |
| 403 | `insufficient_scope` | کلید API دامنه دسترسی لازم را ندارد. |
| 404 | `not_found` | پروژه یا مورد پیدا نشد یا متعلق به شما نیست. |

</div>
</details>
