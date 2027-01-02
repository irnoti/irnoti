# ترتيب الموقع (إضافة ووردبريس)

[← جميع الفئات](README.md) · [پارسی](../fa/rank.md) · [English](../en/rank.md) · **العربية** · [Türkçe](../tr/rank.md) · [Русский](../ru/rank.md)

<div dir="rtl">

انقر على أي عنصر لفتحه.

</div>

<a id="rank-plugin-overview"></a>
<details>
<summary><code>GET</code> <b>تقييم الموقع وترتيبه (الإضافة)</b> — <code>/rank/plugin/overview</code></summary>

<div dir="rtl">

`GET /rank/plugin/overview`

صلاحية المفتاح: `rank.claim` · البيئة التجريبية: لا

يعيد حالة المطالبة بملكية النطاق وتقييمه وترتيبه وأهم الإصلاحات.

يرى الجميع إصلاحين؛ أما المالك المشترك في الخطة الاحترافية لهذا النطاق فيحصل على قائمة أطول. يُرفض مفتاح البيئة التجريبية (403). الحد: 30 طلبًا في الدقيقة.

**حقول الاستجابة:** `claimed` الموقع مسجل لهذا الحساب؛ `claimedByOther` الموقع مسجل لحساب آخر؛ `measured` تم قياس الموقع (إذا كانت `false` فلا يوجد تقييم ولا ترتيب)؛ `score` تقييم الجودة التقنية من 100؛ `axes` تقييم كل محور (`label` و`score`)؛ `rank.position` الترتيب بين جميع المواقع؛ `overall` التقييم العادل الإجمالي؛ `fixes` أهم الإصلاحات (`label` العنوان و`fix` طريقة الحل)؛ `moreFixes` عدد الإصلاحات الأخرى التي تظهر في الخطة الاحترافية لهذا النطاق.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `domain` | query | `string` | نعم | نطاق الموقع، مثلًا `example.com`. |

**معاملات الاستعلام**

```json
{
  "domain": "example.com"
}
```

**مثال الاستجابة**

```json
{
  "claimed": true,
  "claimedByOther": false,
  "measured": true,
  "score": 82,
  "axes": [
    {
      "label": "السرعة",
      "score": 74
    },
    {
      "label": "SEO",
      "score": 90
    }
  ],
  "rank": {
    "position": 1250
  },
  "overall": 78,
  "fixes": [
    {
      "label": "وصف الميتا",
      "fix": "اكتب وصف ميتا للصفحة الرئيسية."
    },
    {
      "label": "الضغط",
      "fix": "فعّل ضغط gzip أو brotli."
    }
  ],
  "moreFixes": 5
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | المفتاح لا يملك الصلاحية `rank.claim`. |
| 429 | `rate_limited` | تم تجاوز حد الطلبات في الدقيقة. |

</div>
</details>


<a id="rank-plugin-claim-start"></a>
<details>
<summary><code>POST</code> <b>بدء المطالبة بملكية الموقع</b> — <code>/rank/plugin/claim/start</code></summary>

<div dir="rtl">

`POST /rank/plugin/claim/start`

صلاحية المفتاح: `rank.claim` · البيئة التجريبية: لا

يعطي رمز وسم الميتا `irnoti-site-verification` للصفحة الرئيسية للموقع.

ضع الوسم داخل `<head>` في الصفحة الرئيسية ثم استدعِ `POST /rank/plugin/claim/check`:

```html
<meta name="irnoti-site-verification" content="TOKEN">
```

تكرار الطلب للنطاق نفسه يعيد الرمز نفسه. يُرفض مفتاح البيئة التجريبية (403). الحد: 10 طلبات في الدقيقة.

**حقول الاستجابة:** `token` القيمة التي توضع في الخاصية `content` لوسم الميتا.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `domain` | body | `string` | نعم | نطاق الموقع، مثلًا `example.com`. |

**مثال الطلب**

```json
{
  "domain": "example.com"
}
```

**مثال الاستجابة**

```json
{
  "token": "3f9c2a7b8d1e4c5a"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | المفتاح لا يملك الصلاحية `rank.claim`. |
| 429 | `rate_limited` | تم تجاوز حد الطلبات في الدقيقة. |

</div>
</details>


<a id="rank-plugin-claim-check"></a>
<details>
<summary><code>POST</code> <b>التحقق من الوسم وتسجيل الملكية</b> — <code>/rank/plugin/claim/check</code></summary>

<div dir="rtl">

`POST /rank/plugin/claim/check`

صلاحية المفتاح: `rank.claim` · البيئة التجريبية: لا

تُقرأ الصفحة الرئيسية للموقع من الخارج، وإذا وُجد الوسم يُضاف الموقع إلى حساب صاحب المفتاح.

استدعِ أولًا `POST /rank/plugin/claim/start` وضع الوسم في الصفحة الرئيسية. يُرفض مفتاح البيئة التجريبية (403). الحد: 6 طلبات في الدقيقة.

**حقول الاستجابة:** `claimed` هل سُجلت الملكية؛ `message` شرح النتيجة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `domain` | body | `string` | نعم | نطاق الموقع، مثلًا `example.com`. |

**مثال الطلب**

```json
{
  "domain": "example.com"
}
```

**مثال الاستجابة**

```json
{
  "claimed": true,
  "message": "تم تسجيل ملكية الموقع."
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | المفتاح لا يملك الصلاحية `rank.claim`. |
| 409 | `not_started` | لم يُستدعَ `claim/start` لهذا النطاق. |
| 429 | `rate_limited` | تم تجاوز حد الطلبات في الدقيقة. |

</div>
</details>
