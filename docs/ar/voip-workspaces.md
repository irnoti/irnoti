# VoIP: المشاريع (أربعة أوضاع) والـ trunk والخادم

[← جميع الفئات](README.md) · [فارسی](../fa/voip-workspaces.md) · [English](../en/voip-workspaces.md) · **العربية** · [Türkçe](../tr/voip-workspaces.md) · [Русский](../ru/voip-workspaces.md)

<div dir="rtl">

انقر على أي عنصر لفتحه.

</div>

<a id="voip-ws-list"></a>
<details>
<summary><code>GET</code> <b>قائمة مشاريع VoIP</b> — <code>/voip/workspaces</code></summary>

<div dir="rtl">

`GET /voip/workspaces`

صلاحية المفتاح: `sms.read` · البيئة التجريبية: لا

مشاريع VoIP الخاصة بك.

لمشروع VoIP أربعة أوضاع (`hosted` و`own_pbx_number` و`managed_pbx` و`shared`)، وهي تحدد هل يُشترى الرقم منا أم لا، وهل الخادم لدينا أم هو مقسمك الخاص (PBX). المشروع شخصي دائمًا؛ ولا يملك مفتاح المشروع (project key) صلاحية الوصول إلى هذه المسارات، ويلزم تفعيل ميزة VoIP في مجموعة المستخدم. نطاق `sms.read` للقراءة و`sms.send` للتعديل.

**مثال الاستجابة**

```json
[
  {
    "id": "3",
    "name": "دفتر مرکزی",
    "mode": "hosted"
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


<a id="voip-ws-create"></a>
<details>
<summary><code>POST</code> <b>إنشاء مشروع VoIP</b> — <code>/voip/workspaces</code></summary>

<div dir="rtl">

`POST /voip/workspaces`

صلاحية المفتاح: `sms.send` · البيئة التجريبية: لا

ينشئ مشروعًا جديدًا بأحد الأوضاع الأربعة.

لمشروع VoIP أربعة أوضاع (`hosted` و`own_pbx_number` و`managed_pbx` و`shared`)، وهي تحدد هل يُشترى الرقم منا أم لا، وهل الخادم لدينا أم هو مقسمك الخاص (PBX). المشروع شخصي دائمًا؛ ولا يملك مفتاح المشروع (project key) صلاحية الوصول إلى هذه المسارات، ويلزم تفعيل ميزة VoIP في مجموعة المستخدم. نطاق `sms.read` للقراءة و`sms.send` للتعديل. الحد الأقصى ۱۰ طلبات في الدقيقة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `name` | body | `string` | نعم | اسم المشروع (۸۰ محرفًا كحد أقصى). |
| `mode` | body | `string` | نعم | إحدى القيم `hosted` أو `own_pbx_number` أو `managed_pbx` أو `shared`. |

**مثال الطلب**

```json
{
  "name": "دفتر مرکزی",
  "mode": "hosted"
}
```

**مثال الاستجابة**

```json
{
  "id": "3",
  "name": "دفتر مرکزی",
  "mode": "hosted"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 400 | `validation_error` | المدخلات غير صالحة (التفاصيل في الاستجابة). |
| 429 | `rate_limited` | عدد الطلبات تجاوز الحد المسموح؛ أعد المحاولة بعد المدة `Retry-After`. |

</div>
</details>


<a id="voip-ws-get"></a>
<details>
<summary><code>GET</code> <b>تفاصيل مشروع VoIP</b> — <code>/voip/workspaces/{id}</code></summary>

<div dir="rtl">

`GET /voip/workspaces/{id}`

صلاحية المفتاح: `sms.read` · البيئة التجريبية: لا

الأرقام والخطوط الرئيسية (Trunks) والخادم وحالة جاهزية المشروع.

لمشروع VoIP أربعة أوضاع (`hosted` و`own_pbx_number` و`managed_pbx` و`shared`)، وهي تحدد هل يُشترى الرقم منا أم لا، وهل الخادم لدينا أم هو مقسمك الخاص (PBX). المشروع شخصي دائمًا؛ ولا يملك مفتاح المشروع (project key) صلاحية الوصول إلى هذه المسارات، ويلزم تفعيل ميزة VoIP في مجموعة المستخدم. نطاق `sms.read` للقراءة و`sms.send` للتعديل.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف مشروع VoIP. |

**معاملات المسار**

```json
{
  "id": "3"
}
```

**مثال الاستجابة**

```json
{
  "id": "3",
  "name": "دفتر مرکزی",
  "mode": "hosted",
  "numbers": [],
  "trunks": []
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | المشروع أو العنصر غير موجود أو لا يخصك. |

</div>
</details>


<a id="voip-ws-rename"></a>
<details>
<summary><code>PATCH</code> <b>تغيير اسم مشروع VoIP</b> — <code>/voip/workspaces/{id}</code></summary>

<div dir="rtl">

`PATCH /voip/workspaces/{id}`

صلاحية المفتاح: `sms.send` · البيئة التجريبية: لا

يغيّر اسم المشروع.

لمشروع VoIP أربعة أوضاع (`hosted` و`own_pbx_number` و`managed_pbx` و`shared`)، وهي تحدد هل يُشترى الرقم منا أم لا، وهل الخادم لدينا أم هو مقسمك الخاص (PBX). المشروع شخصي دائمًا؛ ولا يملك مفتاح المشروع (project key) صلاحية الوصول إلى هذه المسارات، ويلزم تفعيل ميزة VoIP في مجموعة المستخدم. نطاق `sms.read` للقراءة و`sms.send` للتعديل.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف مشروع VoIP. |
| `name` | body | `string` | نعم | الاسم الجديد (۸۰ محرفًا كحد أقصى). |

**معاملات المسار**

```json
{
  "id": "3"
}
```

**مثال الطلب**

```json
{
  "name": "شعبه شرق"
}
```

**مثال الاستجابة**

```json
{
  "id": "3",
  "name": "شعبه شرق"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 400 | `validation_error` | المدخلات غير صالحة (التفاصيل في الاستجابة). |
| 404 | `not_found` | المشروع أو العنصر غير موجود أو لا يخصك. |

</div>
</details>


<a id="voip-ws-delete"></a>
<details>
<summary><code>DELETE</code> <b>حذف مشروع VoIP</b> — <code>/voip/workspaces/{id}</code></summary>

<div dir="rtl">

`DELETE /voip/workspaces/{id}`

صلاحية المفتاح: `sms.send` · البيئة التجريبية: لا

يحذف المشروع (استجابة ۲۰۴ بلا متن).

لمشروع VoIP أربعة أوضاع (`hosted` و`own_pbx_number` و`managed_pbx` و`shared`)، وهي تحدد هل يُشترى الرقم منا أم لا، وهل الخادم لدينا أم هو مقسمك الخاص (PBX). المشروع شخصي دائمًا؛ ولا يملك مفتاح المشروع (project key) صلاحية الوصول إلى هذه المسارات، ويلزم تفعيل ميزة VoIP في مجموعة المستخدم. نطاق `sms.read` للقراءة و`sms.send` للتعديل.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف مشروع VoIP. |

**معاملات المسار**

```json
{
  "id": "3"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | المشروع أو العنصر غير موجود أو لا يخصك. |

</div>
</details>


<a id="voip-ws-agent-rotate"></a>
<details>
<summary><code>POST</code> <b>تدوير رمز وكيل المقسم</b> — <code>/voip/workspaces/{id}/agent/rotate</code></summary>

<div dir="rtl">

`POST /voip/workspaces/{id}/agent/rotate`

صلاحية المفتاح: `sms.send` · البيئة التجريبية: لا

يغيّر رمز الوكيل (Agent) المثبّت على مقسمك الخاص.

لمشروع VoIP أربعة أوضاع (`hosted` و`own_pbx_number` و`managed_pbx` و`shared`)، وهي تحدد هل يُشترى الرقم منا أم لا، وهل الخادم لدينا أم هو مقسمك الخاص (PBX). المشروع شخصي دائمًا؛ ولا يملك مفتاح المشروع (project key) صلاحية الوصول إلى هذه المسارات، ويلزم تفعيل ميزة VoIP في مجموعة المستخدم. نطاق `sms.read` للقراءة و`sms.send` للتعديل. يتوقف الرمز السابق عن العمل فورًا، ولا يُعرض الرمز الجديد إلا مرة واحدة. الحد الأقصى ۵ طلبات في الدقيقة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف مشروع VoIP. |

**معاملات المسار**

```json
{
  "id": "3"
}
```

**مثال الاستجابة**

```json
{
  "token": "irn_agent_…"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | المشروع أو العنصر غير موجود أو لا يخصك. |
| 429 | `rate_limited` | عدد الطلبات تجاوز الحد المسموح؛ أعد المحاولة بعد المدة `Retry-After`. |

</div>
</details>


<a id="voip-ws-server-get"></a>
<details>
<summary><code>GET</code> <b>قراءة إعدادات الخادم</b> — <code>/voip/workspaces/{id}/server</code></summary>

<div dir="rtl">

`GET /voip/workspaces/{id}/server`

صلاحية المفتاح: `sms.read` · البيئة التجريبية: لا

عناوين مقسم المشروع ومنافذه وإعداداته.

لمشروع VoIP أربعة أوضاع (`hosted` و`own_pbx_number` و`managed_pbx` و`shared`)، وهي تحدد هل يُشترى الرقم منا أم لا، وهل الخادم لدينا أم هو مقسمك الخاص (PBX). المشروع شخصي دائمًا؛ ولا يملك مفتاح المشروع (project key) صلاحية الوصول إلى هذه المسارات، ويلزم تفعيل ميزة VoIP في مجموعة المستخدم. نطاق `sms.read` للقراءة و`sms.send` للتعديل.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف مشروع VoIP. |

**معاملات المسار**

```json
{
  "id": "3"
}
```

**مثال الاستجابة**

```json
{
  "sipDomain": "pbx.example.com",
  "sipUdpPort": 5060
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | المشروع أو العنصر غير موجود أو لا يخصك. |

</div>
</details>


<a id="voip-ws-server-put"></a>
<details>
<summary><code>PUT</code> <b>حفظ إعدادات الخادم</b> — <code>/voip/workspaces/{id}/server</code></summary>

<div dir="rtl">

`PUT /voip/workspaces/{id}/server`

صلاحية المفتاح: `sms.send` · البيئة التجريبية: لا

يحفظ النطاق، وعنوان SIP ومنافذه، والعناوين الاحتياطية، والحد الأقصى لقنوات المقسم.

لمشروع VoIP أربعة أوضاع (`hosted` و`own_pbx_number` و`managed_pbx` و`shared`)، وهي تحدد هل يُشترى الرقم منا أم لا، وهل الخادم لدينا أم هو مقسمك الخاص (PBX). المشروع شخصي دائمًا؛ ولا يملك مفتاح المشروع (project key) صلاحية الوصول إلى هذه المسارات، ويلزم تفعيل ميزة VoIP في مجموعة المستخدم. نطاق `sms.read` للقراءة و`sms.send` للتعديل. الحد الأقصى ۲۰ طلبًا في الدقيقة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف مشروع VoIP. |
| `sipDomain` | body | `string` | لا | نطاق SIP. |
| `sipHost` | body | `string` | لا | العنوان الرئيسي للخادم. |
| `sipBackupHosts` | body | `string[]` | لا | العناوين الاحتياطية. |
| `sipUdpPort` | body | `integer` | لا | منفذ UDP. |
| `sipTcpPort` | body | `integer` | لا | منفذ TCP. |
| `sipTlsPort` | body | `integer` | لا | منفذ TLS. |
| `sipWsUrl` | body | `string` | لا | عنوان WebSocket للهاتف البرمجي. |
| `maxChannels` | body | `integer` | لا | الحد الأقصى للمكالمات المتزامنة. |

**معاملات المسار**

```json
{
  "id": "3"
}
```

**مثال الطلب**

```json
{
  "sipDomain": "pbx.example.com",
  "sipUdpPort": 5060
}
```

**مثال الاستجابة**

```json
{
  "sipDomain": "pbx.example.com",
  "sipUdpPort": 5060
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 400 | `validation_error` | المدخلات غير صالحة (التفاصيل في الاستجابة). |
| 404 | `not_found` | المشروع أو العنصر غير موجود أو لا يخصك. |
| 429 | `rate_limited` | عدد الطلبات تجاوز الحد المسموح؛ أعد المحاولة بعد المدة `Retry-After`. |

</div>
</details>


<a id="voip-ws-number-attach"></a>
<details>
<summary><code>POST</code> <b>ربط رقم مُشترى</b> — <code>/voip/workspaces/{id}/numbers</code></summary>

<div dir="rtl">

`POST /voip/workspaces/{id}/numbers`

صلاحية المفتاح: `sms.send` · البيئة التجريبية: لا

يربط الرقم المُشترى بالمشروع.

لمشروع VoIP أربعة أوضاع (`hosted` و`own_pbx_number` و`managed_pbx` و`shared`)، وهي تحدد هل يُشترى الرقم منا أم لا، وهل الخادم لدينا أم هو مقسمك الخاص (PBX). المشروع شخصي دائمًا؛ ولا يملك مفتاح المشروع (project key) صلاحية الوصول إلى هذه المسارات، ويلزم تفعيل ميزة VoIP في مجموعة المستخدم. نطاق `sms.read` للقراءة و`sms.send` للتعديل.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف مشروع VoIP. |
| `numberId` | body | `string` | نعم | معرّف الرقم المشترى. |

**معاملات المسار**

```json
{
  "id": "3"
}
```

**مثال الطلب**

```json
{
  "numberId": "9"
}
```

**مثال الاستجابة**

```json
{
  "numberId": "9",
  "workspaceId": "3"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 400 | `validation_error` | المدخلات غير صالحة (التفاصيل في الاستجابة). |
| 404 | `not_found` | المشروع أو العنصر غير موجود أو لا يخصك. |

</div>
</details>


<a id="voip-ws-number-detach"></a>
<details>
<summary><code>DELETE</code> <b>فصل رقم عن المشروع</b> — <code>/voip/workspaces/{id}/numbers/{numberId}</code></summary>

<div dir="rtl">

`DELETE /voip/workspaces/{id}/numbers/{numberId}`

صلاحية المفتاح: `sms.send` · البيئة التجريبية: لا

يفصل الرقم عن المشروع (۲۰۴).

لمشروع VoIP أربعة أوضاع (`hosted` و`own_pbx_number` و`managed_pbx` و`shared`)، وهي تحدد هل يُشترى الرقم منا أم لا، وهل الخادم لدينا أم هو مقسمك الخاص (PBX). المشروع شخصي دائمًا؛ ولا يملك مفتاح المشروع (project key) صلاحية الوصول إلى هذه المسارات، ويلزم تفعيل ميزة VoIP في مجموعة المستخدم. نطاق `sms.read` للقراءة و`sms.send` للتعديل.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف مشروع VoIP. |
| `numberId` | path | `string` | نعم | معرّف الرقم. |

**معاملات المسار**

```json
{
  "id": "3",
  "numberId": "9"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | المشروع أو العنصر غير موجود أو لا يخصك. |

</div>
</details>


<a id="voip-ws-own-numbers"></a>
<details>
<summary><code>POST</code> <b>تسجيل أرقامك الخاصة</b> — <code>/voip/workspaces/{id}/own-numbers</code></summary>

<div dir="rtl">

`POST /voip/workspaces/{id}/own-numbers`

صلاحية المفتاح: `sms.send` · البيئة التجريبية: لا

يسجّل أرقام خطك الخاص (للأوضاع التي لا يُشترى فيها الرقم منا).

لمشروع VoIP أربعة أوضاع (`hosted` و`own_pbx_number` و`managed_pbx` و`shared`)، وهي تحدد هل يُشترى الرقم منا أم لا، وهل الخادم لدينا أم هو مقسمك الخاص (PBX). المشروع شخصي دائمًا؛ ولا يملك مفتاح المشروع (project key) صلاحية الوصول إلى هذه المسارات، ويلزم تفعيل ميزة VoIP في مجموعة المستخدم. نطاق `sms.read` للقراءة و`sms.send` للتعديل. حتى ۱۰۰ رقم (من ۵ إلى ۲۰ خانة) في كل طلب. الحد الأقصى ۱۰ طلبات في الدقيقة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف مشروع VoIP. |
| `numbers` | body | `string[]` | نعم | قائمة الأرقام، أرقام فقط. |

**معاملات المسار**

```json
{
  "id": "3"
}
```

**مثال الطلب**

```json
{
  "numbers": [
    "02112345678"
  ]
}
```

**مثال الاستجابة**

```json
{
  "added": 1
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 400 | `validation_error` | المدخلات غير صالحة (التفاصيل في الاستجابة). |
| 404 | `not_found` | المشروع أو العنصر غير موجود أو لا يخصك. |
| 429 | `rate_limited` | عدد الطلبات تجاوز الحد المسموح؛ أعد المحاولة بعد المدة `Retry-After`. |

</div>
</details>


<a id="voip-ws-trunk-create"></a>
<details>
<summary><code>POST</code> <b>إنشاء Trunk مخصص</b> — <code>/voip/workspaces/{id}/trunks</code></summary>

<div dir="rtl">

`POST /voip/workspaces/{id}/trunks`

صلاحية المفتاح: `sms.send` · البيئة التجريبية: لا

ينشئ خط SIP Trunk إلى مقسمك الخاص.

لمشروع VoIP أربعة أوضاع (`hosted` و`own_pbx_number` و`managed_pbx` و`shared`)، وهي تحدد هل يُشترى الرقم منا أم لا، وهل الخادم لدينا أم هو مقسمك الخاص (PBX). المشروع شخصي دائمًا؛ ولا يملك مفتاح المشروع (project key) صلاحية الوصول إلى هذه المسارات، ويلزم تفعيل ميزة VoIP في مجموعة المستخدم. نطاق `sms.read` للقراءة و`sms.send` للتعديل. إذا كانت قيمة `register` صحيحة، يلزم اسم المستخدم وكلمة المرور. ويجب أن يُرسَل اسم المستخدم وكلمة المرور معًا. الحد الأقصى ۱۰ طلبات في الدقيقة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف مشروع VoIP. |
| `name` | body | `string` | نعم | اسم الـ Trunk. |
| `host` | body | `string` | نعم | العنوان أو عنوان IP. |
| `backupHosts` | body | `string[]` | لا | العناوين الاحتياطية. |
| `port` | body | `integer` | لا | الافتراضي ۵۰۶۰. |
| `transport` | body | `string` | لا | `udp` أو `tcp` أو `tls`. |
| `username` | body | `string` | لا | اسم المستخدم. |
| `secret` | body | `string` | لا | كلمة المرور. |
| `register` | body | `boolean` | لا | التسجيل (Register) على الخادم الوجهة. |
| `codecs` | body | `string[]` | لا | من `alaw` و`ulaw` و`g722` و`g729` و`opus`. |
| `maxChannels` | body | `integer` | لا | الحد الأقصى للقنوات. |
| `isDefault` | body | `boolean` | لا | الـ Trunk الافتراضي. |

**معاملات المسار**

```json
{
  "id": "3"
}
```

**مثال الطلب**

```json
{
  "name": "سانترال مرکزی",
  "host": "203.0.113.9",
  "transport": "udp"
}
```

**مثال الاستجابة**

```json
{
  "id": "12",
  "name": "سانترال مرکزی"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 400 | `validation_error` | المدخلات غير صالحة (التفاصيل في الاستجابة). |
| 404 | `not_found` | المشروع أو العنصر غير موجود أو لا يخصك. |
| 429 | `rate_limited` | عدد الطلبات تجاوز الحد المسموح؛ أعد المحاولة بعد المدة `Retry-After`. |

</div>
</details>


<a id="voip-ws-trunk-platform"></a>
<details>
<summary><code>POST</code> <b>إنشاء Trunk على رقمنا</b> — <code>/voip/workspaces/{id}/trunks/platform</code></summary>

<div dir="rtl">

`POST /voip/workspaces/{id}/trunks/platform`

صلاحية المفتاح: `sms.send` · البيئة التجريبية: لا

للرقم المُشترى، ينشئ Trunk تابعًا للمنصة كي يتصل به مقسمك.

لمشروع VoIP أربعة أوضاع (`hosted` و`own_pbx_number` و`managed_pbx` و`shared`)، وهي تحدد هل يُشترى الرقم منا أم لا، وهل الخادم لدينا أم هو مقسمك الخاص (PBX). المشروع شخصي دائمًا؛ ولا يملك مفتاح المشروع (project key) صلاحية الوصول إلى هذه المسارات، ويلزم تفعيل ميزة VoIP في مجموعة المستخدم. نطاق `sms.read` للقراءة و`sms.send` للتعديل. الحد الأقصى ۱۰ طلبات في الدقيقة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف مشروع VoIP. |
| `numberId` | body | `string` | نعم | معرّف الرقم. |
| `name` | body | `string` | لا | اسم الـ Trunk. |
| `allowedIps` | body | `string[]` | لا | عناوين IP أو CIDR المسموح بها (حتى ۱۰). |
| `transport` | body | `string` | لا | `udp` أو `tcp` أو `tls`. |

**معاملات المسار**

```json
{
  "id": "3"
}
```

**مثال الطلب**

```json
{
  "numberId": "9",
  "allowedIps": [
    "203.0.113.9"
  ]
}
```

**مثال الاستجابة**

```json
{
  "id": "13"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 400 | `validation_error` | المدخلات غير صالحة (التفاصيل في الاستجابة). |
| 404 | `not_found` | المشروع أو العنصر غير موجود أو لا يخصك. |
| 429 | `rate_limited` | عدد الطلبات تجاوز الحد المسموح؛ أعد المحاولة بعد المدة `Retry-After`. |

</div>
</details>


<a id="voip-ws-trunk-update"></a>
<details>
<summary><code>PUT</code> <b>تعديل Trunk</b> — <code>/voip/workspaces/{id}/trunks/{trunkId}</code></summary>

<div dir="rtl">

`PUT /voip/workspaces/{id}/trunks/{trunkId}`

صلاحية المفتاح: `sms.send` · البيئة التجريبية: لا

يستبدل إعدادات الـ Trunk المخصص بالكامل (الحقول نفسها المستخدمة عند الإنشاء).

لمشروع VoIP أربعة أوضاع (`hosted` و`own_pbx_number` و`managed_pbx` و`shared`)، وهي تحدد هل يُشترى الرقم منا أم لا، وهل الخادم لدينا أم هو مقسمك الخاص (PBX). المشروع شخصي دائمًا؛ ولا يملك مفتاح المشروع (project key) صلاحية الوصول إلى هذه المسارات، ويلزم تفعيل ميزة VoIP في مجموعة المستخدم. نطاق `sms.read` للقراءة و`sms.send` للتعديل. الحد الأقصى ۲۰ طلبًا في الدقيقة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف مشروع VoIP. |
| `trunkId` | path | `string` | نعم | معرّف الـ Trunk. |
| `name` | body | `string` | نعم | اسم الـ Trunk. |
| `host` | body | `string` | نعم | العنوان أو عنوان IP. |

**معاملات المسار**

```json
{
  "id": "3",
  "trunkId": "12"
}
```

**مثال الطلب**

```json
{
  "name": "سانترال مرکزی",
  "host": "203.0.113.10"
}
```

**مثال الاستجابة**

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
| 400 | `validation_error` | المدخلات غير صالحة (التفاصيل في الاستجابة). |
| 404 | `not_found` | المشروع أو العنصر غير موجود أو لا يخصك. |
| 429 | `rate_limited` | عدد الطلبات تجاوز الحد المسموح؛ أعد المحاولة بعد المدة `Retry-After`. |

</div>
</details>


<a id="voip-ws-trunk-login"></a>
<details>
<summary><code>POST</code> <b>تسجيل دخول الـ Trunk</b> — <code>/voip/workspaces/{id}/trunks/{trunkId}/login</code></summary>

<div dir="rtl">

`POST /voip/workspaces/{id}/trunks/{trunkId}/login`

صلاحية المفتاح: `sms.send` · البيئة التجريبية: لا

يعيد تنفيذ تسجيل (Register) الـ Trunk على الخادم الوجهة.

لمشروع VoIP أربعة أوضاع (`hosted` و`own_pbx_number` و`managed_pbx` و`shared`)، وهي تحدد هل يُشترى الرقم منا أم لا، وهل الخادم لدينا أم هو مقسمك الخاص (PBX). المشروع شخصي دائمًا؛ ولا يملك مفتاح المشروع (project key) صلاحية الوصول إلى هذه المسارات، ويلزم تفعيل ميزة VoIP في مجموعة المستخدم. نطاق `sms.read` للقراءة و`sms.send` للتعديل. الحد الأقصى ۲۰ طلبًا في الدقيقة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف مشروع VoIP. |
| `trunkId` | path | `string` | نعم | معرّف الـ Trunk. |

**معاملات المسار**

```json
{
  "id": "3",
  "trunkId": "12"
}
```

**مثال الاستجابة**

```json
{
  "ok": true
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | المشروع أو العنصر غير موجود أو لا يخصك. |
| 429 | `rate_limited` | عدد الطلبات تجاوز الحد المسموح؛ أعد المحاولة بعد المدة `Retry-After`. |

</div>
</details>


<a id="voip-ws-trunk-sync"></a>
<details>
<summary><code>POST</code> <b>مزامنة الـ Trunk</b> — <code>/voip/workspaces/{id}/trunks/{trunkId}/sync</code></summary>

<div dir="rtl">

`POST /voip/workspaces/{id}/trunks/{trunkId}/sync`

صلاحية المفتاح: `sms.send` · البيئة التجريبية: لا

يعيد تطبيق إعدادات الـ Trunk على المقسم.

لمشروع VoIP أربعة أوضاع (`hosted` و`own_pbx_number` و`managed_pbx` و`shared`)، وهي تحدد هل يُشترى الرقم منا أم لا، وهل الخادم لدينا أم هو مقسمك الخاص (PBX). المشروع شخصي دائمًا؛ ولا يملك مفتاح المشروع (project key) صلاحية الوصول إلى هذه المسارات، ويلزم تفعيل ميزة VoIP في مجموعة المستخدم. نطاق `sms.read` للقراءة و`sms.send` للتعديل. الحد الأقصى ۲۰ طلبًا في الدقيقة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف مشروع VoIP. |
| `trunkId` | path | `string` | نعم | معرّف الـ Trunk. |

**معاملات المسار**

```json
{
  "id": "3",
  "trunkId": "12"
}
```

**مثال الاستجابة**

```json
{
  "ok": true
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | المشروع أو العنصر غير موجود أو لا يخصك. |
| 429 | `rate_limited` | عدد الطلبات تجاوز الحد المسموح؛ أعد المحاولة بعد المدة `Retry-After`. |

</div>
</details>


<a id="voip-ws-trunk-check"></a>
<details>
<summary><code>POST</code> <b>فحص حالة خطوط Trunk</b> — <code>/voip/workspaces/{id}/trunks/check</code></summary>

<div dir="rtl">

`POST /voip/workspaces/{id}/trunks/check`

صلاحية المفتاح: `sms.read` · البيئة التجريبية: لا

يختبر حالة اتصال خطوط Trunk في المشروع.

لمشروع VoIP أربعة أوضاع (`hosted` و`own_pbx_number` و`managed_pbx` و`shared`)، وهي تحدد هل يُشترى الرقم منا أم لا، وهل الخادم لدينا أم هو مقسمك الخاص (PBX). المشروع شخصي دائمًا؛ ولا يملك مفتاح المشروع (project key) صلاحية الوصول إلى هذه المسارات، ويلزم تفعيل ميزة VoIP في مجموعة المستخدم. نطاق `sms.read` للقراءة و`sms.send` للتعديل. الحد الأقصى ۳۰ طلبًا في الدقيقة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف مشروع VoIP. |

**معاملات المسار**

```json
{
  "id": "3"
}
```

**مثال الاستجابة**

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

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | المشروع أو العنصر غير موجود أو لا يخصك. |
| 429 | `rate_limited` | عدد الطلبات تجاوز الحد المسموح؛ أعد المحاولة بعد المدة `Retry-After`. |

</div>
</details>


<a id="voip-ws-trunk-delete"></a>
<details>
<summary><code>DELETE</code> <b>حذف Trunk</b> — <code>/voip/workspaces/{id}/trunks/{trunkId}</code></summary>

<div dir="rtl">

`DELETE /voip/workspaces/{id}/trunks/{trunkId}`

صلاحية المفتاح: `sms.send` · البيئة التجريبية: لا

يحذف الـ Trunk (۲۰۴).

لمشروع VoIP أربعة أوضاع (`hosted` و`own_pbx_number` و`managed_pbx` و`shared`)، وهي تحدد هل يُشترى الرقم منا أم لا، وهل الخادم لدينا أم هو مقسمك الخاص (PBX). المشروع شخصي دائمًا؛ ولا يملك مفتاح المشروع (project key) صلاحية الوصول إلى هذه المسارات، ويلزم تفعيل ميزة VoIP في مجموعة المستخدم. نطاق `sms.read` للقراءة و`sms.send` للتعديل.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف مشروع VoIP. |
| `trunkId` | path | `string` | نعم | معرّف الـ Trunk. |

**معاملات المسار**

```json
{
  "id": "3",
  "trunkId": "12"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | المشروع أو العنصر غير موجود أو لا يخصك. |

</div>
</details>
