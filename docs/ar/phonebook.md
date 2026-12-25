# دليل الهاتف

[← جميع الفئات](README.md) · [فارسی](../fa/phonebook.md) · [English](../en/phonebook.md) · **العربية** · [Türkçe](../tr/phonebook.md) · [Русский](../ru/phonebook.md)

<div dir="rtl">

انقر على أي عنصر لفتحه.

</div>

<a id="list-groups"></a>
<details>
<summary><code>GET</code> <b>مجموعات دليل الهاتف</b> — <code>/phonebook/groups</code></summary>

<div dir="rtl">

`GET /phonebook/groups`

صلاحية المفتاح: `phonebook.read` · البيئة التجريبية: لا

قائمة المجموعات مع عدد جهات الاتصال.

استخدم معرّف المجموعة في `groupIds` عند الإرسال الجماعي.

**حقول كل مجموعة:** `id` المعرّف، `name` الاسم، `contacts` عدد جهات الاتصال، `createdAt` وقت الإنشاء (ISO 8601، UTC).

**مثال الاستجابة**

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
<summary><code>POST</code> <b>إنشاء مجموعة</b> — <code>/phonebook/groups</code></summary>

<div dir="rtl">

`POST /phonebook/groups`

صلاحية المفتاح: `phonebook.write` · البيئة التجريبية: لا

أنشئ مجموعة جديدة في دليل الهاتف.

يجب أن يكون اسم المجموعة فريدًا.

**حقول الاستجابة:** `id` معرّف المجموعة الجديدة و`name` الاسم المسجَّل.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `name` | body | `string` | نعم | اسم المجموعة (بحد أقصى ۱۲۰ محرفًا). |

**مثال الطلب**

```json
{
  "name": "مشتریان وفادار"
}
```

**مثال الاستجابة**

```json
{
  "id": "13",
  "name": "مشتریان وفادار"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 409 | `` | توجد مجموعة بهذا الاسم. |

</div>
</details>


<a id="add-contacts"></a>
<details>
<summary><code>POST</code> <b>إضافة جهات اتصال</b> — <code>/phonebook/groups/{id}/contacts</code></summary>

<div dir="rtl">

`POST /phonebook/groups/{id}/contacts`

صلاحية المفتاح: `phonebook.write` · البيئة التجريبية: لا

إضافة عدة جهات اتصال إلى مجموعة.

تُرفض الأرقام غير الصالحة والمكررة وتُحصى في الاستجابة، ويُسجَّل الباقي. بحد أقصى ۱۰٬۰۰۰ جهة اتصال في كل طلب.

**حقول الاستجابة:**
- `added` — عدد جهات الاتصال الجديدة المسجَّلة.
- `duplicates` — عدد الأرقام المكررة (ضمن الطلب نفسه أو الموجودة سلفًا في المجموعة) التي تم تجاهلها.
- `invalid` — عدد الأرقام غير الصالحة المرفوضة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف المجموعة. |
| `contacts` | body | `object[]` | نعم | مصفوفة من `{ mobile, name? }`. |

**معاملات المسار**

```json
{
  "id": "12"
}
```

**مثال الطلب**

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

**مثال الاستجابة**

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
<summary><code>GET</code> <b>تفاصيل مجموعة</b> — <code>/phonebook/groups/{id}</code></summary>

<div dir="rtl">

`GET /phonebook/groups/{id}`

صلاحية المفتاح: `phonebook.read` · البيئة التجريبية: لا

مواصفات مجموعة وعدد أعضائها.

تشمل الاسم والوصف وعدد جهات الاتصال وعدد الملغين اشتراكهم.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف المجموعة. |

**معاملات المسار**

```json
{
  "id": "12"
}
```

**مثال الاستجابة**

```json
{
  "id": "12",
  "name": "مشتریان ویژه",
  "description": null,
  "contactCount": 340,
  "optedOut": 4
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على المجموعة أو أنها لا تخصك. |

</div>
</details>


<a id="pb-group-update"></a>
<details>
<summary><code>PATCH</code> <b>تعديل مجموعة</b> — <code>/phonebook/groups/{id}</code></summary>

<div dir="rtl">

`PATCH /phonebook/groups/{id}`

صلاحية المفتاح: `phonebook.write` · البيئة التجريبية: لا

يغيّر اسم المجموعة أو وصفها.

تتغير الحقول المرسلة فقط.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف المجموعة. |
| `name` | body | `string` | لا | الاسم الجديد (بحد أقصى ۱۲۰ محرفًا). |
| `description` | body | `string` | لا | الوصف (بحد أقصى ۳۰۰ محرف). |

**معاملات المسار**

```json
{
  "id": "12"
}
```

**مثال الطلب**

```json
{
  "name": "مشتریان طلایی"
}
```

**مثال الاستجابة**

```json
{
  "id": "12",
  "name": "مشتریان طلایی"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على المجموعة أو أنها لا تخصك. |

</div>
</details>


<a id="pb-group-delete"></a>
<details>
<summary><code>DELETE</code> <b>حذف مجموعة</b> — <code>/phonebook/groups/{id}</code></summary>

<div dir="rtl">

`DELETE /phonebook/groups/{id}`

صلاحية المفتاح: `phonebook.write` · البيئة التجريبية: لا

يحذف المجموعة.

استجابة بلا متن (۲۰۴). لا تُحذف جهات الاتصال نفسها وتبقى في «كل جهات الاتصال».

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف المجموعة. |

**معاملات المسار**

```json
{
  "id": "12"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على المجموعة أو أنها لا تخصك. |

</div>
</details>


<a id="pb-group-contacts"></a>
<details>
<summary><code>GET</code> <b>جهات اتصال مجموعة</b> — <code>/phonebook/groups/{id}/contacts</code></summary>

<div dir="rtl">

`GET /phonebook/groups/{id}/contacts`

صلاحية المفتاح: `phonebook.read` · البيئة التجريبية: لا

قائمة أعضاء المجموعة مع البحث والتقسيم إلى صفحات.

إما تقسيم عددي (`page`/`pageSize`) أو بالمؤشر (`take`/`after`). يبحث `q` في الاسم والرقم والبريد.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف المجموعة. |
| `q` | query | `string` | لا | عبارة البحث. |
| `page` | query | `integer` | لا | رقم الصفحة. |
| `pageSize` | query | `integer` | لا | حجم الصفحة. |
| `take` | query | `integer` | لا | العدد (وضع المؤشر). |
| `after` | query | `string` | لا | معرّف آخر صف في الصفحة السابقة. |

**معاملات المسار**

```json
{
  "id": "12"
}
```

**معاملات الاستعلام**

```json
{
  "take": "2"
}
```

**مثال الاستجابة**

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

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على المجموعة أو أنها لا تخصك. |

</div>
</details>


<a id="pb-group-import"></a>
<details>
<summary><code>POST</code> <b>استيراد جهات الاتصال من ملف</b> — <code>/phonebook/groups/{id}/import</code></summary>

<div dir="rtl">

`POST /phonebook/groups/{id}/import`

صلاحية المفتاح: `phonebook.write` · البيئة التجريبية: لا

يضيف ملف CSV/TXT إلى المجموعة.

طلب `multipart/form-data` بحقل `file` (بحد أقصى ۵ ميغابايت). كل سطر: `شماره[,نام]`. تتضمن الاستجابة، كما عند إضافة جهة اتصال، `added` و`duplicates` و`invalid`.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف المجموعة. |
| `file` | body | `file` | نعم | ملف CSV أو TXT. |

**معاملات المسار**

```json
{
  "id": "12"
}
```

**مثال الاستجابة**

```json
{
  "added": 120,
  "duplicates": 3,
  "invalid": 1
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 400 | `validation_error` | المدخلات غير صالحة (التفاصيل في الاستجابة). |
| 404 | `not_found` | لم يُعثر على المجموعة أو أنها لا تخصك. |

</div>
</details>


<a id="pb-group-members-add"></a>
<details>
<summary><code>POST</code> <b>إضافة جهة اتصال موجودة إلى مجموعة</b> — <code>/phonebook/groups/{id}/members</code></summary>

<div dir="rtl">

`POST /phonebook/groups/{id}/members`

صلاحية المفتاح: `phonebook.write` · البيئة التجريبية: لا

يضيف جهات اتصال موجودة إلى المجموعة أيضًا (يمكن العضوية في عدة مجموعات).

حتى ۵۰۰۰ معرّف في كل طلب.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف المجموعة. |
| `contactIds` | body | `string[]` | نعم | معرّفات جهات الاتصال. |

**معاملات المسار**

```json
{
  "id": "12"
}
```

**مثال الطلب**

```json
{
  "contactIds": [
    "801",
    "802"
  ]
}
```

**مثال الاستجابة**

```json
{
  "added": 2
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على المجموعة أو أنها لا تخصك. |

</div>
</details>


<a id="pb-group-member-remove"></a>
<details>
<summary><code>DELETE</code> <b>إخراج جهة اتصال من مجموعة</b> — <code>/phonebook/groups/{id}/contacts/{contactId}</code></summary>

<div dir="rtl">

`DELETE /phonebook/groups/{id}/contacts/{contactId}`

صلاحية المفتاح: `phonebook.write` · البيئة التجريبية: لا

يخرج جهة الاتصال من هذه المجموعة فقط.

استجابة بلا متن (۲۰۴). لا تُحذف جهة الاتصال نفسها.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف المجموعة. |
| `contactId` | path | `string` | نعم | معرّف جهة الاتصال. |

**معاملات المسار**

```json
{
  "id": "12",
  "contactId": "801"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على المجموعة أو جهة الاتصال أو أنها لا تخصك. |

</div>
</details>


<a id="pb-group-members-remove"></a>
<details>
<summary><code>POST</code> <b>إخراج عدة جهات اتصال من مجموعة</b> — <code>/phonebook/groups/{id}/members/remove</code></summary>

<div dir="rtl">

`POST /phonebook/groups/{id}/members/remove`

صلاحية المفتاح: `phonebook.write` · البيئة التجريبية: لا

يخرج عدة جهات اتصال من المجموعة دفعة واحدة.

حتى ۵۰۰ معرّف. تعطي الاستجابة عدد من أُخرجوا.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف المجموعة. |
| `contactIds` | body | `string[]` | نعم | معرّفات جهات الاتصال. |

**معاملات المسار**

```json
{
  "id": "12"
}
```

**مثال الطلب**

```json
{
  "contactIds": [
    "801",
    "802"
  ]
}
```

**مثال الاستجابة**

```json
{
  "removed": 2
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على المجموعة أو أنها لا تخصك. |

</div>
</details>


<a id="pb-contacts"></a>
<details>
<summary><code>GET</code> <b>كل جهات الاتصال</b> — <code>/phonebook/contacts</code></summary>

<div dir="rtl">

`GET /phonebook/contacts`

صلاحية المفتاح: `phonebook.read` · البيئة التجريبية: لا

كل أشخاص الدليل (رسائل قصيرة، بريد، أجهزة التطبيق، النماذج).

`groupless=1` يعطي فقط جهات الاتصال التي ليست في أي مجموعة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `q` | query | `string` | لا | عبارة البحث. |
| `groupless` | query | `string` | لا | `1` أو `true` لجهات الاتصال بلا مجموعة. |
| `page` | query | `integer` | لا | رقم الصفحة. |
| `pageSize` | query | `integer` | لا | حجم الصفحة. |
| `take` | query | `integer` | لا | العدد (وضع المؤشر). |
| `after` | query | `string` | لا | معرّف آخر صف. |

**معاملات الاستعلام**

```json
{
  "groupless": "1",
  "take": "20"
}
```

**مثال الاستجابة**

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

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |

</div>
</details>


<a id="pb-contact-create"></a>
<details>
<summary><code>POST</code> <b>إنشاء جهة اتصال</b> — <code>/phonebook/contacts</code></summary>

<div dir="rtl">

`POST /phonebook/contacts`

صلاحية المفتاح: `phonebook.write` · البيئة التجريبية: لا

ينشئ جهة اتصال بتفاصيل كاملة ويمكنه إضافتها إلى مجموعات في الوقت نفسه.

يلزم `mobile` أو `email` على الأقل. أعطِ `birth` بالتقويم الهجري الشمسي (`YYYY/MM/DD` أو `MM/DD`) ويُخزَّن في قاعدة البيانات بالتقويم الميلادي. `fields` حتى ۱۲ حقلًا مخصصًا (المفتاح ≤۴۰ والقيمة ≤۲۰۰ محرف).

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `mobile` | body | `string` | لا | رقم الجوال. |
| `email` | body | `string` | لا | البريد الإلكتروني. |
| `name` | body | `string` | لا | الاسم. |
| `lastName` | body | `string` | لا | اسم العائلة. |
| `company` | body | `string` | لا | الشركة. |
| `city` | body | `string` | لا | المدينة. |
| `note` | body | `string` | لا | ملاحظة. |
| `birth` | body | `string` | لا | تاريخ الميلاد الهجري الشمسي. |
| `fields` | body | `object` | لا | حقول مخصصة. |
| `groupIds` | body | `string[]` | لا | المجموعات التي تُضاف إليها جهة الاتصال (بحد أقصى ۵۰). |
| `optedOut` | body | `boolean` | لا | إلغاء الاشتراك في الإرسالات. |

**مثال الطلب**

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

**مثال الاستجابة**

```json
{
  "id": "801",
  "mobile": "09121234567",
  "name": "علی"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 400 | `validation_error` | المدخلات غير صالحة (التفاصيل في الاستجابة). |

</div>
</details>


<a id="pb-contacts-delete"></a>
<details>
<summary><code>POST</code> <b>حذف جماعي لجهات الاتصال</b> — <code>/phonebook/contacts/delete</code></summary>

<div dir="rtl">

`POST /phonebook/contacts/delete`

صلاحية المفتاح: `phonebook.write` · البيئة التجريبية: لا

يحذف عدة جهات اتصال من كل المجموعات والبريد والأجهزة.

حتى ۵۰۰ معرّف في كل طلب؛ لا يمكن التراجع.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `contactIds` | body | `string[]` | نعم | معرّفات جهات الاتصال. |

**مثال الطلب**

```json
{
  "contactIds": [
    "801",
    "802"
  ]
}
```

**مثال الاستجابة**

```json
{
  "deleted": 2
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |

</div>
</details>


<a id="pb-contact-update"></a>
<details>
<summary><code>PATCH</code> <b>تعديل جهة اتصال</b> — <code>/phonebook/contacts/{id}</code></summary>

<div dir="rtl">

`PATCH /phonebook/contacts/{id}`

صلاحية المفتاح: `phonebook.write` · البيئة التجريبية: لا

يحدّث حقول جهة الاتصال.

تتغير الحقول المرسلة فقط. `optedOut: true` يستبعد جهة الاتصال من كل الإرسالات.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف جهة الاتصال. |
| `mobile` | body | `string` | لا | الجوال. |
| `name` | body | `string` | لا | الاسم. |
| `email` | body | `string` | لا | البريد الإلكتروني. |
| `optedOut` | body | `boolean` | لا | إلغاء الاشتراك. |
| `fields` | body | `object` | لا | حقول مخصصة. |

**معاملات المسار**

```json
{
  "id": "801"
}
```

**مثال الطلب**

```json
{
  "name": "علی‌اکبر"
}
```

**مثال الاستجابة**

```json
{
  "id": "801",
  "name": "علی‌اکبر"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على جهة الاتصال أو أنها لا تخصك. |

</div>
</details>


<a id="pb-contact-delete"></a>
<details>
<summary><code>DELETE</code> <b>حذف جهة اتصال</b> — <code>/phonebook/contacts/{id}</code></summary>

<div dir="rtl">

`DELETE /phonebook/contacts/{id}`

صلاحية المفتاح: `phonebook.write` · البيئة التجريبية: لا

يحذف جهة الاتصال من كل مكان.

استجابة بلا متن (۲۰۴).

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف جهة الاتصال. |

**معاملات المسار**

```json
{
  "id": "801"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على جهة الاتصال أو أنها لا تخصك. |

</div>
</details>
