# وسيط الأحداث

[← جميع الفئات](README.md) · [فارسی](../fa/broker.md) · [English](../en/broker.md) · **العربية** · [Türkçe](../tr/broker.md) · [Русский](../ru/broker.md)

<div dir="rtl">

انقر على أي عنصر لفتحه.

</div>

<a id="broker-list"></a>
<details>
<summary><code>GET</code> <b>قائمة الخدمات</b> — <code>/broker/bots</code></summary>

<div dir="rtl">

`GET /broker/bots`

صلاحية المفتاح: `broker.read` · البيئة التجريبية: لا

قائمة الروابط المسجَّلة في الوسيط مع الخدمة والرابط المخصص والحالة.

يوضح `entitled` ما إذا كان لديك حاليًا وصول إلى الوسيط. عندما لا يكون الاشتراك/الإضافة مفعَّلًا تصبح الروابط `suspended`، وتعود تلقائيًا عند إعادة التفعيل.

**حقول الاستجابة:** `entitled` الوصول الحالي إلى الوسيط، `needsSubscription` الحاجة إلى اشتراك، `maxBots` الحد الأقصى لعدد البوتات و`bots` قائمة البوتات.

**حقول كل بوت:**
- `id` — معرّف البوت في الوسيط؛ `service` — نوع الخدمة؛ `label` — اسم العرض؛ `username` — اسم مستخدم بوت تيليجرام (`null` لبقية الخدمات).
- `link` — عنوان الوسيط الذي يجب استخدامه بدلًا من العنوان الأصلي للخدمة.
- `suspended` — القيمة `true` تعني أن الرابط معلَّق حاليًا (الاشتراك/الإضافة غير مفعَّل) وتُرفض الطلبات.
- `syncing` — القيمة `true` تعني أن حالة الرابط لم تتزامن بعد مع صلاحيتك الحالية وستُصحَّح تلقائيًا قريبًا.
- `syncError` — آخر خطأ في المزامنة؛ وفي الحالة العادية `null`.
- `webhookUrl` / `webhookSetAt` — عنوان الويب هوك ووقت ضبطه؛ `null` إن لم يُضبط.
- `createdAt` — وقت الإنشاء (ISO 8601، UTC).

**مثال الاستجابة**

```json
{
  "entitled": true,
  "needsSubscription": false,
  "maxBots": 3,
  "bots": [
    {
      "id": "31",
      "service": "telegram",
      "label": "ربات فروشگاه",
      "username": "my_shop_bot",
      "link": "https://broker.irnoti.com/b3f9a1c2/9e1f0c…",
      "suspended": false,
      "syncing": false,
      "syncError": null,
      "webhookUrl": null,
      "webhookSetAt": null,
      "createdAt": "2026-10-12T08:00:00.000Z"
    }
  ]
}
```

</div>
</details>


<a id="broker-get"></a>
<details>
<summary><code>GET</code> <b>عرض بوت</b> — <code>/broker/bots/{id}</code></summary>

<div dir="rtl">

`GET /broker/bots/{id}`

صلاحية المفتاح: `broker.read` · البيئة التجريبية: لا

تفاصيل بوت تشمل الرابط وعنوان الويب هوك المسجَّل.

**حقول كل بوت:**
- `id` — معرّف البوت في الوسيط؛ `service` — نوع الخدمة؛ `label` — اسم العرض؛ `username` — اسم مستخدم بوت تيليجرام (`null` لبقية الخدمات).
- `link` — عنوان الوسيط الذي يجب استخدامه بدلًا من العنوان الأصلي للخدمة.
- `suspended` — القيمة `true` تعني أن الرابط معلَّق حاليًا (الاشتراك/الإضافة غير مفعَّل) وتُرفض الطلبات.
- `syncing` — القيمة `true` تعني أن حالة الرابط لم تتزامن بعد مع صلاحيتك الحالية وستُصحَّح تلقائيًا قريبًا.
- `syncError` — آخر خطأ في المزامنة؛ وفي الحالة العادية `null`.
- `webhookUrl` / `webhookSetAt` — عنوان الويب هوك ووقت ضبطه؛ `null` إن لم يُضبط.
- `createdAt` — وقت الإنشاء (ISO 8601، UTC).

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف البوت في الوسيط. |

**معاملات المسار**

```json
{
  "id": "31"
}
```

**مثال الاستجابة**

```json
{
  "id": "31",
  "label": "ربات فروشگاه",
  "username": "my_shop_bot",
  "link": "https://broker.irnoti.com/b3f9a1c2/9e1f0c…",
  "suspended": false,
  "syncing": false,
  "syncError": null,
  "webhookUrl": null,
  "webhookSetAt": null,
  "createdAt": "2026-10-12T08:00:00.000Z"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 404 | `` | لم يُعثر على البوت. |

</div>
</details>


<a id="broker-create"></a>
<details>
<summary><code>POST</code> <b>تسجيل خدمة</b> — <code>/broker/bots</code></summary>

<div dir="rtl">

`POST /broker/bots`

صلاحية المفتاح: `broker.write` · البيئة التجريبية: لا

اختر الخدمة وسجّل رمزها أو مفتاحها لتحصل على رابط مخصص.

`service` إحدى القيم `telegram` (الافتراضية)، `gemini`، `openai`، `anthropic`، `groq`، `openrouter`، `mistral`، `deepseek`، `elevenlabs`، `github`، `stripe`، `sendgrid`. يجري التحقق من بيانات الاعتماد عبر الوسيط (تيليجرام بـ `getMe`، وغيرها بطلب خفيف إلى الخدمة نفسها) وتُخزَّن مشفَّرة؛ ولا تُعاد أبدًا في الاستجابات. ضع الرابط بدلًا من العنوان الأصلي للخدمة ولا ترسل ترويسة المصادقة. الدوال `request` و`updates` و`webhook` مخصصة لـ `telegram` فقط. لا يعمل مفتاح API إلا إذا كان اشتراكك يتضمن ميزة «مفتاح خدمة الويب» والوسيط.

**حقول الاستجابة:** `id`، `service`، `label`، `username`، `link`، `webhookUrl` و`suspended` كما في قائمة البوتات. لا يُعاد الرمز أبدًا.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `service` | body | `string` | لا | نوع الخدمة؛ الافتراضي telegram. |
| `label` | body | `string` | نعم | اسم من اختيارك (بحد أقصى ۸۰ محرفًا). |
| `token` | body | `string` | نعم | رمز البوت (من BotFather) أو مفتاح API للخدمة. |

**مثال الطلب**

```json
{
  "service": "openai",
  "label": "دستیار فروشگاه",
  "token": "sk-xxxxxxxxxxxxxxxxxxxxxxxxxxxx"
}
```

**مثال الاستجابة**

```json
{
  "id": "31",
  "service": "openai",
  "label": "دستیار فروشگاه",
  "username": null,
  "link": "https://broker.irnoti.com/ok3f9a1c2/9e1f0c…",
  "webhookUrl": null,
  "suspended": false
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 400 | `invalid_token` | رفضت الخدمة الوجهة بيانات الاعتماد. |
| 409 | `bot_limit` | بلغت الحد الأقصى لعدد الروابط. |
| 409 | `bot_exists` | هذا البوت مسجَّل سابقًا. |
| 403 | `subscription_required` | يلزم اشتراك فعّال للاستخدام. |

</div>
</details>


<a id="broker-rename"></a>
<details>
<summary><code>PATCH</code> <b>تعديل الاسم</b> — <code>/broker/bots/{id}</code></summary>

<div dir="rtl">

`PATCH /broker/bots/{id}`

صلاحية المفتاح: `broker.write` · البيئة التجريبية: لا

غيّر اسم العرض للبوت.

الاستجابة الناجحة بلا متن (۲۰۴).

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف البوت في الوسيط. |
| `label` | body | `string` | نعم | الاسم الجديد. |

**معاملات المسار**

```json
{
  "id": "31"
}
```

**مثال الطلب**

```json
{
  "label": "ربات پشتیبانی"
}
```

</div>
</details>


<a id="broker-token"></a>
<details>
<summary><code>PUT</code> <b>استبدال الرمز</b> — <code>/broker/bots/{id}/token</code></summary>

<div dir="rtl">

`PUT /broker/bots/{id}/token`

صلاحية المفتاح: `broker.write` · البيئة التجريبية: لا

بعد إنشاء رمز جديد في BotFather، ضعه بدلًا من القديم للبوت نفسه.

يُنشأ رابط جديد، ويُحذف التسجيل السابق ويُمسح الويب هوك السابق (أعد ضبطه).

**الاستجابة:** `link` — عنوان الوسيط الجديد؛ العنوان السابق لم يعد يعمل.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف البوت في الوسيط. |
| `token` | body | `string` | نعم | الرمز الجديد. |

**معاملات المسار**

```json
{
  "id": "31"
}
```

**مثال الطلب**

```json
{
  "token": "987654321:BBxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
}
```

**مثال الاستجابة**

```json
{
  "link": "https://broker.irnoti.com/c7d2e4aa/1a2b3c…"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 409 | `same_token` | هو الرمز الحالي نفسه. |

</div>
</details>


<a id="broker-rotate"></a>
<details>
<summary><code>POST</code> <b>رابط جديد</b> — <code>/broker/bots/{id}/rotate</code></summary>

<div dir="rtl">

`POST /broker/bots/{id}/rotate`

صلاحية المفتاح: `broker.write` · البيئة التجريبية: لا

إذا تسرّب الرابط، أنشئ رابطًا جديدًا؛ ويتوقف الرابط السابق عن العمل.

**الاستجابة:** `link` — عنوان الوسيط الجديد للرمز نفسه؛ العنوان السابق لم يعد يعمل.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف البوت في الوسيط. |

**معاملات المسار**

```json
{
  "id": "31"
}
```

**مثال الاستجابة**

```json
{
  "link": "https://broker.irnoti.com/b3f9a1c2/77aa00…"
}
```

</div>
</details>


<a id="broker-delete"></a>
<details>
<summary><code>DELETE</code> <b>حذف البوت</b> — <code>/broker/bots/{id}</code></summary>

<div dir="rtl">

`DELETE /broker/bots/{id}`

صلاحية المفتاح: `broker.write` · البيئة التجريبية: لا

احذف البوت من الوسيط؛ يُمسح الرابط والتسجيل في الوسيط.

الاستجابة الناجحة بلا متن (۲۰۴). يبقى البوت نفسه في تيليجرام دون تغيير.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف البوت في الوسيط. |

**معاملات المسار**

```json
{
  "id": "31"
}
```

</div>
</details>


<a id="broker-request"></a>
<details>
<summary><code>POST</code> <b>إرسال طلب إلى تيليجرام</b> — <code>/broker/bots/{id}/request</code></summary>

<div dir="rtl">

`POST /broker/bots/{id}/request`

صلاحية المفتاح: `broker.request` · البيئة التجريبية: لا

نفّذ أي دالة من Bot API (sendMessage، sendPhoto، getChat، …) عبر الوسيط (لخدمة telegram فقط).

`method` اسم دالة تيليجرام و`params` معاملاتها (JSON). يعود رد تيليجرام نفسه في `response` ورمز HTTP في `status`؛ وتظهر أخطاء تيليجرام هنا أيضًا. رفع الملفات المباشر (multipart) غير مدعوم؛ قدّم `file_id` أو URL، أو تعامل مباشرة مع رابط البوت. الدالتان `logOut` و`close` غير مسموحتين، ويُسجَّل `setWebhook` / `deleteWebhook` كما في نقاط الويب هوك.

**الاستجابة:** `status` رمز HTTP العائد من الخدمة الوجهة، و`response` متن تلك الاستجابة (دون تغيير).

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف البوت في الوسيط. |
| `method` | body | `string` | نعم | اسم دالة Bot API. |
| `params` | body | `object` | لا | معاملات الدالة. |

**معاملات المسار**

```json
{
  "id": "31"
}
```

**مثال الطلب**

```json
{
  "method": "sendMessage",
  "params": {
    "chat_id": 123456789,
    "text": "سلام از ایران 👋"
  }
}
```

**مثال الاستجابة**

```json
{
  "status": 200,
  "response": {
    "ok": true,
    "result": {
      "message_id": 55,
      "chat": {
        "id": 123456789
      },
      "text": "سلام از ایران 👋"
    }
  }
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 400 | `invalid_method` | اسم الدالة غير صالح أو غير مسموح. |
| 403 | `subscription_required` | اشتراك الوسيط أو إضافته غير مفعَّل. |
| 503 | `broker_unavailable` | تعذّر الاتصال بالوسيط؛ أعد المحاولة بعد قليل. |

</div>
</details>


<a id="broker-updates"></a>
<details>
<summary><code>POST</code> <b>استقبال الطلبات (Polling)</b> — <code>/broker/bots/{id}/updates</code></summary>

<div dir="rtl">

`POST /broker/bots/{id}/updates`

صلاحية المفتاح: `broker.request` · البيئة التجريبية: لا

اقرأ الرسائل الواردة إلى البوت (getUpdates) دون الحاجة إلى خادم ويب هوك.

يعمل فقط عندما لا يكون هناك ويب هوك مضبوط (قاعدة تيليجرام). لتأكيد الاستلام اضبط `offset` على آخر `update_id` + ۱. يصل `timeout` إلى ۲۵ ثانية للـ long polling.

**الاستجابة:** `status` رمز HTTP العائد من الخدمة الوجهة، و`response` متن تلك الاستجابة (دون تغيير).

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف البوت في الوسيط. |
| `offset` | body | `number` | لا | معرّف أول تحديث مطلوب. |
| `limit` | body | `number` | لا | من ۱ إلى ۱۰۰ (الافتراضي ۱۰۰). |
| `timeout` | body | `number` | لا | بالثواني، بحد أقصى ۲۵. |
| `allowedUpdates` | body | `string[]` | لا | أنواع التحديثات المطلوبة. |

**معاملات المسار**

```json
{
  "id": "31"
}
```

**مثال الطلب**

```json
{
  "limit": 10,
  "timeout": 10
}
```

**مثال الاستجابة**

```json
{
  "status": 200,
  "response": {
    "ok": true,
    "result": [
      {
        "update_id": 801,
        "message": {
          "message_id": 5,
          "text": "سلام",
          "chat": {
            "id": 123456789
          }
        }
      }
    ]
  }
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 200 | `` | إذا كان الويب هوك مفعَّلًا يعيد تيليجرام الخطأ 409 في response؛ احذف الويب هوك أولًا. |

</div>
</details>


<a id="broker-webhook-get"></a>
<details>
<summary><code>GET</code> <b>حالة الويب هوك</b> — <code>/broker/bots/{id}/webhook</code></summary>

<div dir="rtl">

`GET /broker/bots/{id}/webhook`

صلاحية المفتاح: `broker.read` · البيئة التجريبية: لا

عنوان الاستدعاء الراجع (الويب هوك) المضبوط وحالة التسليم إليه.

`url` هو عنوان خادمك (لا العنوان الداخلي للوسيط). و`info` هو رد getWebhookInfo من تيليجرام (التحديثات المنتظرة وآخر خطأ).

**حقول الاستجابة:** `url` عنوان الويب هوك الخاص بك، `setAt` وقت الضبط، `status` رمز HTTP من تيليجرام و`info` متن `getWebhookInfo`.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف البوت في الوسيط. |

**معاملات المسار**

```json
{
  "id": "31"
}
```

**مثال الاستجابة**

```json
{
  "url": "https://shop.example.ir/telegram",
  "setAt": "2026-10-12T08:30:00.000Z",
  "status": 200,
  "info": {
    "ok": true,
    "result": {
      "url": "https://shop.example.ir/telegram",
      "pending_update_count": 0
    }
  }
}
```

</div>
</details>


<a id="broker-webhook-set"></a>
<details>
<summary><code>PUT</code> <b>ضبط عنوان الاستدعاء الراجع (الويب هوك)</b> — <code>/broker/bots/{id}/webhook</code></summary>

<div dir="rtl">

`PUT /broker/bots/{id}/webhook`

صلاحية المفتاح: `broker.write` · البيئة التجريبية: لا

قدّم عنوان خادمك؛ تُرسل تحديثات تيليجرام إليه عبر الوسيط بطريقة POST.

يجب أن يكون العنوان http/https عامًا (تُرفض عناوين الشبكة الداخلية). إذا قدّمت `secretToken` يرسله الوسيط في ترويسة `X-Telegram-Bot-Api-Secret-Token` مع كل طلب لتتحقق من أصالته. ويظهر العنوان في اللوحة أيضًا. تعود استجابة خادمك (مثل reply المضمَّن) إلى تيليجرام.

**الاستجابة:** `status` رمز HTTP العائد من الخدمة الوجهة، و`response` متن تلك الاستجابة (دون تغيير).

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف البوت في الوسيط. |
| `url` | body | `string` | نعم | عنوان الويب هوك على خادمك. |
| `secretToken` | body | `string` | لا | بحد أقصى ۲۵۶ محرفًا: حروف لاتينية وأرقام و _ و -. |
| `allowedUpdates` | body | `string[]` | لا | مثلًا ["message", "callback_query"]. |
| `dropPendingUpdates` | body | `boolean` | لا | مسح التحديثات المعلَّقة. |

**معاملات المسار**

```json
{
  "id": "31"
}
```

**مثال الطلب**

```json
{
  "url": "https://shop.example.ir/telegram",
  "secretToken": "my_secret_123"
}
```

**مثال الاستجابة**

```json
{
  "status": 200,
  "response": {
    "ok": true,
    "result": true,
    "description": "Webhook was set"
  }
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 400 | `invalid_webhook_url` | العنوان غير صالح أو داخلي. |

</div>
</details>


<a id="broker-webhook-delete"></a>
<details>
<summary><code>DELETE</code> <b>حذف الويب هوك</b> — <code>/broker/bots/{id}/webhook</code></summary>

<div dir="rtl">

`DELETE /broker/bots/{id}/webhook`

صلاحية المفتاح: `broker.write` · البيئة التجريبية: لا

أزل الويب هوك (لاستخدام getUpdates).

المتن اختياري: `{ "dropPendingUpdates": true }`.

**الاستجابة:** `status` رمز HTTP العائد من الخدمة الوجهة، و`response` متن تلك الاستجابة (دون تغيير).

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف البوت في الوسيط. |

**معاملات المسار**

```json
{
  "id": "31"
}
```

**مثال الاستجابة**

```json
{
  "status": 200,
  "response": {
    "ok": true,
    "result": true
  }
}
```

</div>
</details>


<a id="broker-move"></a>
<details>
<summary><code>POST</code> <b>نقل البوت إلى مشروع</b> — <code>/broker/bots/{id}/move</code></summary>

<div dir="rtl">

`POST /broker/bots/{id}/move`

صلاحية المفتاح: `broker.write` · البيئة التجريبية: لا

ينقل البوت إلى مشروع مؤسسي.

يمكن لمالك الحساب فقط. بعد النقل يصل أعضاء المشروع إلى البوت بحسب أدوارهم.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف البوت. |
| `projectId` | body | `string` | نعم | معرّف المشروع الوجهة. |

**معاملات المسار**

```json
{
  "id": "31"
}
```

**مثال الطلب**

```json
{
  "projectId": "4"
}
```

**مثال الاستجابة**

```json
{
  "id": "31",
  "projectId": "4"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على البوت أو المشروع أو أنه لا يخصك. |

</div>
</details>
