# إنشاء الفيديو بالذكاء الاصطناعي

[← جميع الفئات](README.md) · [فارسی](../fa/video.md) · [English](../en/video.md) · **العربية** · [Türkçe](../tr/video.md) · [Русский](../ru/video.md)

<div dir="rtl">

انقر على أي عنصر لفتحه.

</div>

<a id="video-quickstart"></a>
<details>
<summary>📘 <b>بداية سريعة لإنشاء الفيديو</b></summary>

<div dir="rtl">

إنشاء الفيديو غير متزامن: تقدّم الطلب، ثم تستعلم عن الحالة، وبعد `done` تحصل على الملف.

## ۱. المفتاح
مفتاح بنطاقَي الصلاحية `video.create` (التقديم والإلغاء) و`video.read` (النماذج والحالة والملف). مفتاح sandbox لا ينشئ فيديو.

## ۲. الخطوات
```bash
# النماذج
curl https://api.irnoti.com/v1/video/models -H "Authorization: Bearer $API_KEY"

# التقديم
curl -X POST https://api.irnoti.com/v1/video/jobs -H "Authorization: Bearer $API_KEY" -H "Content-Type: application/json" \
  -H "Idempotency-Key: vid-1001" \
  -d '{"model":"veo-fast","prompt":"غروب الشمس على بحر قزوين","durationSec":6}'

# الحالة (كل بضع ثوانٍ)
curl https://api.irnoti.com/v1/video/jobs/77 -H "Authorization: Bearer $API_KEY"

# الملف
curl -L -o out.mp4 https://api.irnoti.com/v1/video/jobs/77/file -H "Authorization: Bearer $API_KEY"
```

## التكلفة
رصيد كل ثانية من `GET /video/models`. يُحجز عند التقديم، ويُسوَّى عند الانتهاء الناجح ويُحرَّر عند الفشل أو الإلغاء. المهام النشطة المتزامنة لكل مستخدم محدودة، والمهمة البطيئة أكثر من اللازم تفشل تلقائيًا.

</div>
</details>


<a id="video-models"></a>
<details>
<summary><code>GET</code> <b>قائمة نماذج الفيديو</b> — <code>/video/models</code></summary>

<div dir="rtl">

`GET /video/models`

صلاحية المفتاح: `video.read` · البيئة التجريبية: لا

نماذج إنشاء الفيديو والمدة القصوى ورصيد كل ثانية.

لكل نموذج: الرمز والاسم وإمكانية إدخال صورة وأقصى عدد ثوانٍ ومعدل الرصيد لكل ثانية بدقة ۷۲۰p و۱۰۸۰p (مع خصم مجموعتك). الحد ۶۰ طلبًا في الدقيقة.

**مثال الاستجابة**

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

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو دون نطاق الصلاحية المطلوب. |

</div>
</details>


<a id="video-create"></a>
<details>
<summary><code>POST</code> <b>تقديم طلب إنشاء فيديو</b> — <code>/video/jobs</code></summary>

<div dir="rtl">

`POST /video/jobs`

صلاحية المفتاح: `video.create` · البيئة التجريبية: لا

يضع مهمة إنشاء فيديو في قائمة الانتظار ويعيد `201`.

يُحجز الرصيد اللازم عند التقديم ويُسوَّى بعد الانتهاء؛ وإذا فشلت المهمة أو أُلغيت يُحرَّر الحجز. مفتاح sandbox لا يصل إلى المزود ويحصل على `403 sandbox_unsupported`. عدد المهام المتزامنة لكل مستخدم محدود. تابع الحالة عبر `GET /video/jobs/{id}`.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `prompt` | body | `string` | نعم | وصف المشهد (من ۳ إلى ۲۰۰۰ محرف). |
| `durationSec` | body | `integer` | نعم | مدة الفيديو بالثواني (من ۱ إلى ۶۰، بحد أقصى حسب النموذج). |
| `model` | body | `string` | لا | رمز النموذج من `GET /video/models`؛ وإذا لم يُحدَّد يختاره الاستوديو. |
| `negativePrompt` | body | `string` | لا | ما يجب ألا يظهر في الفيديو (بحد أقصى ۱۰۰۰ محرف). |
| `imageMediaId` | body | `string` | لا | معرّف صورة مرفوعة لإنشاء فيديو انطلاقًا من الصورة. |
| `aspect` | body | `'16:9' \| '9:16' \| '1:1'` | لا | نسبة الأبعاد؛ الافتراضي `16:9`. |
| `resolution` | body | `'720p' \| '1080p'` | لا | الجودة؛ الافتراضي `720p`. |
| `seed` | body | `integer` | لا | بذرة عشوائية لنتيجة قابلة للتكرار. |
| `Idempotency-Key` | header | `string` | لا | مفتاح فريد (بحد أقصى ۱۰۰ محرف) لمنع التقديم المكرر. |

**الترويسات**

```json
{
  "Idempotency-Key": "vid-1001"
}
```

**مثال الطلب**

```json
{
  "model": "veo-fast",
  "prompt": "غروب خورشید روی دریای خزر",
  "durationSec": 6,
  "aspect": "16:9",
  "resolution": "720p"
}
```

**مثال الاستجابة**

```json
{
  "id": "77",
  "status": "queued",
  "progress": 0
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 402 | `insufficient_credit` | الرصيد غير كافٍ. |
| 403 | `sandbox_unsupported` | مفتاح sandbox لا ينشئ فيديو. |
| 429 | `too_many_active` | عدد المهام النشطة يتجاوز السقف. |

</div>
</details>


<a id="video-list"></a>
<details>
<summary><code>GET</code> <b>قائمة الفيديوهات</b> — <code>/video/jobs</code></summary>

<div dir="rtl">

`GET /video/jobs`

صلاحية المفتاح: `video.read` · البيئة التجريبية: لا

مهام إنشاء الفيديو الخاصة بك، مقسَّمة إلى صفحات.

أحدث المهام أولًا. الحد ۱۲۰ طلبًا في الدقيقة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `page` | query | `integer` | لا | رقم الصفحة، الافتراضي ۱. |
| `pageSize` | query | `integer` | لا | حجم الصفحة، الافتراضي ۲۰. |

**معاملات الاستعلام**

```json
{
  "page": 1,
  "pageSize": 20
}
```

**مثال الاستجابة**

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

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو دون نطاق الصلاحية المطلوب. |

</div>
</details>


<a id="video-get"></a>
<details>
<summary><code>GET</code> <b>حالة فيديو</b> — <code>/video/jobs/{id}</code></summary>

<div dir="rtl">

`GET /video/jobs/{id}`

صلاحية المفتاح: `video.read` · البيئة التجريبية: لا

حالة المهمة وتقدمها.

الحالة إحدى `queued` أو `running` أو `done` أو `failed` أو `canceled`. بعد `done` احصل على الملف عبر `GET /video/jobs/{id}/file`. الحد ۳۰۰ طلب في الدقيقة؛ للمتابعة استخدم الويب هوك أو فاصلًا من بضع ثوانٍ.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف المهمة. |

**معاملات المسار**

```json
{
  "id": "77"
}
```

**مثال الاستجابة**

```json
{
  "id": "77",
  "status": "running",
  "progress": 40
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 404 | `not_found` | لم يُعثر على المهمة. |

</div>
</details>


<a id="video-cancel"></a>
<details>
<summary><code>POST</code> <b>إلغاء إنشاء الفيديو</b> — <code>/video/jobs/{id}/cancel</code></summary>

<div dir="rtl">

`POST /video/jobs/{id}/cancel`

صلاحية المفتاح: `video.create` · البيئة التجريبية: لا

يلغي المهمة المنتظرة أو الجارية ويحرر حجز الرصيد.

للمهمة المنتهية يعود `409 job_finished`.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف المهمة. |

**معاملات المسار**

```json
{
  "id": "77"
}
```

**مثال الاستجابة**

```json
{
  "id": "77",
  "status": "canceled"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 409 | `job_finished` | المهمة منتهية سلفًا. |

</div>
</details>


<a id="video-file"></a>
<details>
<summary><code>GET</code> <b>تنزيل ملف الفيديو</b> — <code>/video/jobs/{id}/file</code></summary>

<div dir="rtl">

`GET /video/jobs/{id}/file`

صلاحية المفتاح: `video.read` · البيئة التجريبية: لا

ملف الفيديو المُنشأ؛ يدعم `Range`.

الاستجابة هي الملف نفسه (`Content-Disposition: attachment`) ولا تُخزَّن (`no-store`). قبل `done` تحصل على الخطأ ۴۰۹.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف المهمة. |
| `Range` | header | `string` | لا | مثلًا `bytes=0-1048575` للتنزيل الجزئي. |

**معاملات المسار**

```json
{
  "id": "77"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 404 | `not_found` | لم يُعثر على المهمة أو الملف. |

</div>
</details>
