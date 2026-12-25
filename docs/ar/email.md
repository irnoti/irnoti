# البريد الإلكتروني

[← جميع الفئات](README.md) · [فارسی](../fa/email.md) · [English](../en/email.md) · **العربية** · [Türkçe](../tr/email.md) · [Русский](../ru/email.md)

<div dir="rtl">

انقر على أي عنصر لفتحه.

</div>

<a id="email-quickstart"></a>
<details>
<summary>📘 <b>البدء السريع مع البريد الإلكتروني</b></summary>

<div dir="rtl">

تتيح لك هذه الخدمة امتلاك بريد مؤسسي على نطاقك الخاص، ورؤية حساباتك الشخصية (Gmail وغيره) في لوحة واحدة، وإرسال البريد المعاملاتي عبر API أو SMTP. هذه الصفحة هي أقصر طريق إلى أول رسالة بريد.

## ۱. الحزمة والوصول
من لوحة التحكم، في «البريد الإلكتروني ← الحزمة والإضافات ورصيد الإرسال»، احصل على اشتراك (أو اشترِ حزمة إرسال فقط). من دون حزمة يمكنك ربط حساب شخصي وقراءته، لكن الإرسال عبر API يتطلب حزمة تتضمن `API`. الحزم وأسعارها في الصفحة العامة `/email-plans`.

## ۲. مفتاح API
في «مفاتيح API» أنشئ مفتاحًا بنطاقي `email.send` و`email.read`. التفاصيل في دليل «مفتاح API ونطاقات الوصول».

## ۳. نطاق المُرسِل
يجب أن يكون `from` صندوق بريدك أو عنوانًا على نطاق **موثَّق**. أضف النطاق عبر `POST /email/domains`، وضع سجلات DNS، ثم وثّقه عبر `POST /email/domains/{id}/check`. الدليل: «إعداد النطاق وسجلات DNS».

## ۴. أول إرسال
```bash
curl -X POST https://api.irnoti.com/v1/email/send \
  -H "Authorization: Bearer $API_KEY" -H "Content-Type: application/json" \
  -H "Idempotency-Key: order-1042" \
  -d '{"from":"noreply@example.ir","to":["customer@gmail.com"],"subject":"تم تسجيل طلبك","html":"<p>مرحبًا!</p>"}'
```
الاستجابة `202`: أي أن الرسالة وُضعت في قائمة الانتظار. احصل على الحالة النهائية عبر `GET /email/outbound/{id}` أو عبر Webhook.

## ۵. بعد الإرسال
- Webhook التسليم والارتداد: «Webhooks البريد الإلكتروني».
- قائمة الحظر: تُستبعد العناوين المرتدة تلقائيًا.
- الإرسال عبر SMTP بدلًا من REST: «بوابة SMTP وIMAP/POP3».

</div>
</details>


<a id="email-auth"></a>
<details>
<summary>📘 <b>مفتاح API ونطاقات الوصول</b></summary>

<div dir="rtl">

تتم المصادقة على طلبات البريد الإلكتروني، مثل بقية API، عبر الترويسة `Authorization: Bearer irn_...`. ولا يُعرض المفتاح إلا مرة واحدة عند إنشائه.

## نطاقات الوصول (scope)
| النطاق | ما يسمح به |
|---|---|
| `email.send` | الإرسال (`POST /email/send`) وإلغاء الإرسال المجدول |
| `email.read` | قراءة الرسائل، وقائمة صناديق البريد والنطاقات، والتقارير، وقراءة OTP، وجهات الاتصال، والقواعد |
| `email.manage` | إنشاء وتعديل صندوق البريد، والنطاق، والاسم المستعار، والقالب، وقائمة الحظر، والوسم، والقاعدة، وجهة الاتصال، وإعادة توجيه OTP |

للخدمة التي ترسل البريد فقط يكفي `email.send`؛ لا تمنح نطاقات أكثر من الحاجة. ويمكن تقييد المفتاح بعنوان IP محدد.

## المسارات نفسها في لوحة التحكم
تعمل مسارات `/email/*` مع جلسة لوحة التحكم ومع مفتاح API على حد سواء. ولكي لا تمر كلمات المرور عبر API، تُنفَّذ العمليات التالية **من لوحة التحكم فقط** ولا يقبلها مفتاح API:
- ربط حساب شخصي (`/email/external`) لأنه يأخذ كلمة مرور الحساب؛
- إنشاء اسم المستخدم وكلمة مرور SMTP (`/email/smtp-credentials`)؛
- رفع المرفقات وتنزيلها في بريد الويب (`/email/attachments`)؛
- شراء الحزمة وتجديدها وتغييرها (`/email/billing/*`).

## الميزات المرتبطة بالحزمة
تتطلب مسارات النطاق وصندوق البريد المؤسسي والاسم المستعار ميزة «البريد المؤسسي»، ويتطلب الإرسال عبر API أو SMTP أن تتضمنهما حزمتك. وإلا ستتلقى الخطأ `403` بالرمز `feature_disabled` أو `api_not_in_plan` أو `smtp_not_in_plan`.

</div>
</details>


<a id="email-domain-setup"></a>
<details>
<summary>📘 <b>إعداد النطاق وسجلات DNS</b></summary>

<div dir="rtl">

لاستخدام البريد على نطاقك الخاص، يجب أن تثبت ملكية النطاق وتضع سجلات تضمن قابلية التسليم.

## الخطوات
1. `POST /email/domains` مع `name` و`mode`. الوضع `hosted` يعني الإرسال والاستقبال معًا (صندوق بريد مؤسسي)؛ والوضع `sending` للإرسال فقط (البريد المعاملاتي) ولا يتطلب سجل MX.
2. يعيد `GET /email/domains/{id}` السجلات. لكل سجل `type` و`host` و`value` و`purpose`.
3. أنشئ السجلات في DNS الخاص بالنطاق.
4. يستعلم `POST /email/domains/{id}/check` عن DNS ويعيد حالة كل سجل. وعندما تكون كلها صحيحة تصبح قيمة `status` هي `verified`.

## السجلات
| purpose | وظيفته |
|---|---|
| `verify` | سجل TXT لإثبات الملكية |
| `mx` | مسار البريد الوارد (`hosted` فقط) |
| `spf` | الإعلان عن الخوادم المخوَّلة بالإرسال باسم النطاق |
| `dkim` | التوقيع المشفّر للرسائل؛ ويأتي المفتاح العام من الخادم |
| `dmarc` | سياسة التعامل مع الرسائل التي تفشل في SPF أو DKIM، وعنوان استلام التقارير |

يبدأ سجل `dmarc` بالسياسة `p=none` حتى لا تنقطع رسائلك الشرعية. وبعد أن تطّلع على التقارير وتطمئن، شدّده إلى `quarantine` أو `reject`.

## ملاحظات
- قد يستغرق انتشار DNS أحيانًا عدة ساعات؛ وهذا ليس خطأً. أعد تنفيذ `check` بعد بضع دقائق.
- يجب أن يكون للنطاق سجل SPF **واحد**. إذا كان لديك SPF مسبقًا، فأضف آلياتنا إلى السجل نفسه، لا في سجل ثانٍ.
- ما لم يصبح النطاق `verified`، يعطي الإرسال بعنوان `from` عليه الخطأ `domain_not_verified`.
- بعد التوثيق، أنشئ صندوق البريد عبر `POST /email/mailboxes` والاسم المستعار عبر `POST /email/domains/{id}/aliases`. ويوجّه `PUT /email/domains/{id}/catch-all` كل العناوين غير الموجودة إلى صندوق واحد.

</div>
</details>


<a id="email-smtp"></a>
<details>
<summary>📘 <b>بوابة SMTP وIMAP/POP3</b></summary>

<div dir="rtl">

إذا كان برنامجك يرسل البريد عبر SMTP (مثل WordPress أو Laravel أو برامج المحاسبة)، فلا حاجة إلى تغيير الشيفرة.

## بوابة إرسال البرامج
يعطيك `GET /email/info` المضيف والمنفذ (`smtp.host` و`smtp.port` و`smtp.security`). أنشئ اسم مستخدم وكلمة مرور SMTP من لوحة التحكم «البريد الإلكتروني ← API وSMTP» بالزر «إنشاء بيانات اعتماد»؛ تُعرض كلمة المرور مرة واحدة فقط، ويمكن إبطال كل بيانات اعتماد على حدة.

- اسم المستخدم على الشكل `smtp_...` وهو مختلف عن مفتاح API.
- يجب أن يكون الاتصال عبر TLS (STARTTLS).
- يخضع عنوان `From` لقواعد API نفسها: صندوق بريدك أو نطاق موثَّق.
- تمر الرسالة عبر قائمة الانتظار والتكلفة والحدود نفسها الخاصة بـ API، وترسل Webhooks ذاتها.
- يجب أن تتضمن حزمتك «بوابة SMTP»، وإلا ستتلقى `smtp_not_in_plan`.

## قراءة صندوق البريد في Outlook والجوال
لكل صندوق مؤسسي يعطي `GET /email/mailboxes/{id}/settings` المضيف والمنفذ ونوع الأمان لكل من IMAP وPOP3 وSMTP. والمعتاد:

| البروتوكول | المنفذ | الأمان |
|---|---|---|
| IMAP | ۹۹۳ | SSL/TLS |
| POP3 | ۹۹۵ | SSL/TLS |
| SMTP للإرسال | ۵۸۷ | STARTTLS |

اسم المستخدم هو عنوان صندوق البريد الكامل. وإذا فقدت كلمة المرور فاحصل على كلمة جديدة عبر `POST /email/mailboxes/{id}/password`.

</div>
</details>


<a id="email-webhooks"></a>
<details>
<summary>📘 <b>Webhooks البريد الإلكتروني</b></summary>

<div dir="rtl">

بدلًا من الاستعلام المستمر عن الحالة، استقبل الأحداث على عنوانك الخاص. أنشئ Webhook من لوحة التحكم «مفاتيح API ← Webhooks» واختر أحداث `email.*`. بنية الطلب والترويسات وطريقة التحقق من التوقيع موضحة في صفحة «Webhooks»؛ وهي مطابقة تمامًا للبريد الإلكتروني (`X-Irnoti-Event` و`X-Irnoti-Delivery` و`X-Irnoti-Signature`).

## الأحداث
| الحدث | متى يقع | حقول `data` |
|---|---|---|
| `email.sent` | سُلِّمت الرسالة إلى الخادم الوجهة | `id`، `messageId`، `from`، `to`، `subject` |
| `email.delivered` | تأكد التسليم إلى صندوق المستلم | `id`، `from`، `recipient`، `subject`، `detail` |
| `email.bounced` | ارتداد (عنوان غير صالح، صندوق ممتلئ، رفض) | كما سبق؛ والسبب في `detail` |
| `email.complained` | صنّفها المستلم بريدًا مزعجًا | كما سبق |
| `email.failed` | فشل الإرسال؛ وتُسترد التكلفة | `id`، `from`، `to`، `subject`، `error` |
| `email.received` | وصلت رسالة إلى أحد صناديقك | `id`، `mailbox`، `from`، `subject`، `category`، `snippet` |
| `email.otp` | تم التعرف على رمز تحقق في رسالة واردة | `id`، `mailbox`، `from`، `sender`، `code` |

`id` هو معرّف الإرسال في الأحداث الصادرة، ومعرّف الرسالة في `email.received` و`email.otp`.

## توصيات
- أي استجابة `2xx` تعني الاستلام بنجاح؛ نفّذ العمل الثقيل في قائمة الانتظار الخاصة بك بعد الرد.
- قد يصل الحدث مرتين وترتيبه غير مضمون؛ احذف المكرر باستخدام `X-Irnoti-Delivery`.
- احرص على معالجة `email.bounced` و`email.complained` واحذف ذلك المستخدم من قائمتك. يُسجَّل العنوان في قائمة الحظر لدينا أيضًا، لكن يجب أن تكون قائمتك محدَّثة كذلك.

</div>
</details>


<a id="email-errors"></a>
<details>
<summary>📘 <b>أخطاء ورموز البريد الإلكتروني</b></summary>

<div dir="rtl">

الأخطاء بصيغة JSON، والحقل `code` مخصص للبرمجة و`message` للإنسان. خطأ التحقق من المدخلات هو `400` مع `code: validation_error`، ويأتي خطأ كل حقل في `details`.

## الإرسال (`POST /email/send`)
| الحالة | code | المعنى |
|---|---|---|
| ۴۰۰ | `bad_from` | عنوان المُرسِل غير صالح |
| ۴۰۰ | `bad_recipient` | عنوان أحد المستلمين غير صالح |
| ۴۰۰ | `too_many_recipients` | يتجاوز الحد الأقصى للمستلمين في الرسالة (حسب الحزمة) |
| ۴۰۰ | `empty_mail` | الموضوع والنص كلاهما فارغ |
| ۴۰۰ | `bad_subject` | الموضوع أطول من ۵۰۰ محرف أو يحتوي على فاصل أسطر |
| ۴۰۰ | `body_too_large` | نص الرسالة أكبر من الحد الأقصى |
| ۴۰۰ | `bad_attachment` / `attachments_too_large` | مرفق غير صالح أو أكبر من حد الحزمة |
| ۴۰۰ | `template_not_found` | لا يوجد قالب بهذا الاسم |
| ۴۰۳ | `sender_not_allowed` | `from` ليس صندوق بريدك ولا نطاقك |
| ۴۰۳ | `domain_not_verified` / `domain_suspended` | النطاق غير موثَّق أو موقوف |
| ۴۰۳ | `mailbox_inactive` | صندوق البريد غير مفعّل (مثلًا انتهى الاشتراك) |
| ۴۰۳ | `api_not_in_plan` / `smtp_not_in_plan` | حزمتك لا تتضمن طريقة الإرسال هذه |
| ۴۰۳ | `email_sending_blocked` | حُظر إرسالك بسبب ارتفاع معدل الارتداد/الشكاوى؛ والسبب في الرسالة |
| ۴۰۹ | `cannot_cancel` | لا يُلغى إلا الإرسال المجدول الذي لم يُرسَل بعد |
| ۴۲۲ | `all_suppressed` | جميع المستلمين في قائمة الحظر |
| ۴۲۹ | `rate_limited` | تجاوز حد الطلبات؛ الإرسال حتى ۶۰۰ طلب في الدقيقة |

## أخطاء عامة
| الحالة | code | المعنى |
|---|---|---|
| ۴۰۱ | `unauthorized` | مفتاح غير صالح أو منتهي الصلاحية |
| ۴۰۳ | `insufficient_scope` | لا يملك المفتاح النطاق المطلوب |
| ۴۰۳ | `feature_disabled` | الميزة غير مفعّلة لحسابك |
| ۴۰۴ | `not_found` | المورد غير موجود أو لا يخصك |

## الإرسال الآمن عند حدوث خطأ
استخدم الترويسة `Idempotency-Key`: إذا لم تستلم الاستجابة بسبب انقطاع الشبكة، فأعد الطلب نفسه بالمفتاح نفسه. لن يُرسَل مرة أخرى ولن تُحتسب تكلفة ثانية؛ وتعود الاستجابة مع `duplicate: true`.

</div>
</details>


<a id="email-otp-guide"></a>
<details>
<summary>📘 <b>قراءة رمز التحقق وإعادة توجيهه</b></summary>

<div dir="rtl">

تتعرف الخدمة على رموز التحقق (الفارسية والإنجليزية) في الرسائل الواردة، وتعرضها بخط بارز، وتتيحها لك عبر API أيضًا.

## الاختبار الآلي لتسجيل الدخول
عندما ترسل خدمتك رمزًا إلى المستخدم بالبريد، يمكن لاختبار E2E قراءة الرمز:
```bash
# ينتظر رمزًا جديدًا (حتى timeout ثانية كحد أقصى) ثم يعيده
curl "https://api.irnoti.com/v1/email/otp/wait?mailboxId=12&timeout=30&sender=github" \
  -H "Authorization: Bearer $API_KEY"
```
- اترك `since` دون تحديد لتظهر رموز الدقيقة الأخيرة أيضًا؛ وفي الاختبارات المتكررة مرّر وقت بدء الاختبار حتى لا يعود رمز قديم.
- يعيد `sender` رموز الرسائل التي يطابق مُرسِلها ذلك النص فقط.
- `timeout` من ۱ إلى ۶۰ ثانية؛ الحد الأقصى ۳۰ طلبًا في الدقيقة.
- يعطي `GET /email/otp` أحدث الرموز دون انتظار.
- يمكنك تنفيذ `POST /email/sync` فور الإرسال لتصل الرسالة أسرع.

لا تُخزَّن استجابات OTP مؤقتًا (`Cache-Control: private, no-store`).

## إعادة التوجيه إلى الرسائل القصيرة وBale وTelegram
باستخدام `POST /email/otp-relays` يمكنك إرسال كل رمز تحقق يصل إلى صندوق البريد تلقائيًا إلى رقم جوال أو محادثة Bale/Telegram؛ مثلًا رمز الدخول إلى حساب مشترك للفريق إلى جوال المدير. يجب توثيق الوجهة برمز من ۶ أرقام (`verify`) حتى لا يستطيع أحد تحويل الرموز إلى رقم آخر. قيّد النطاق بـ `senderContains` و`mailbox` وجرّب المسار بـ `test`.

</div>
</details>


<a id="email-external"></a>
<details>
<summary>📘 <b>ربط Gmail والحسابات الشخصية</b></summary>

<div dir="rtl">

يمكن قراءة الحسابات الشخصية (Gmail وYahoo وOutlook وiCloud وأي خادم IMAP/SMTP) والإرسال منها من اللوحة نفسها.

## الطريقة
من لوحة التحكم «البريد الإلكتروني ← صناديق البريد والحسابات الشخصية ← إضافة حساب». للخدمات المعروفة إعدادات مسبقة (يعطي `GET /email/presets` القائمة ودليل كل خدمة)؛ أما الخادم الشخصي فأدخل مضيف ومنفذ IMAP وSMTP بنفسك.

## كلمة مرور التطبيق (App Password)
لا يقبل Gmail ومعظم الخدمات كلمة المرور الأساسية للحساب من التطبيقات الأخرى. من إعدادات أمان الحساب فعّل التحقق بخطوتين، وأنشئ «كلمة مرور للتطبيق» وأدخلها. إذا أُبطلت كلمة مرور التطبيق، تظهر على الصندوق `lastError`، وتدخل كلمة جديدة من لوحة التحكم عبر `POST /email/external/{id}/password`.

## ملاحظات
- تُخزَّن كلمة المرور مشفّرة، ولا تُستخدم إلا للاتصال بخادمك. ربط الحساب ممكن من لوحة التحكم فقط، لا بمفتاح API.
- عدد الحسابات الشخصية المجانية محدد في الحزمة (`freeExternal`)؛ وما زاد عليه يتطلب إضافة.
- حذف الحساب يزيل الربط والنسخة المحفوظة في IRNoti فقط، لا صندوق بريدك الأصلي.

</div>
</details>


<a id="email-limits"></a>
<details>
<summary>📘 <b>الحدود والتكلفة وجودة الإرسال</b></summary>

<div dir="rtl">

## التكلفة
تُحتسب كل رسالة لكل مستلم، وتُخصم بالترتيب من هذه المصادر:
1. الحصة الشهرية للاشتراك؛
2. حزمة إرسال بعدد محدد (حتى انتهاء صلاحيتها)؛
3. المحفظة، إذا كان «الدفع مقابل الإرسال» مفعّلًا (سعر كل ۱۰۰۰ رسالة).

إذا لم تُرسَل الرسالة إطلاقًا (`failed` أو أُلغيت) تُسترد التكلفة. يعرض `GET /email/me` الحصة والاستهلاك، ويبيّن `billedVia` في استجابة الإرسال المصدر الذي خُصم منه.

## الحدود القصوى
- ۲۰ مرفقًا كحد أقصى في الرسالة؛ ومجموع المرفقات حسب الحزمة (`attachmentMaxMb`).
- الموضوع ۵۰۰ محرف كحد أقصى؛ والنص وHTML معًا ۵ ملايين محرف كحد أقصى.
- المستلمون في `to` و`cc` و`bcc` مجتمعين حسب الحزمة (الافتراضي ۵۰).
- الإرسال اليومي حسب الحزمة (`dailySends`).
- `scheduledAt` حتى سنة قادمة.
- الإرسال حتى ۶۰۰ طلب في الدقيقة.

## جودة الإرسال
لكي يتمتع نطاقك بسمعة جيدة:
- حافظ على صحة SPF وDKIM وDMARC؛
- أرسل فقط إلى المستلمين الموافقين، وضع في البريد الدعائي رابط إلغاء الاشتراك (`List-Unsubscribe` في `headers`)؛
- احذف العناوين المرتدة من قائمتك؛
- تجنّب الإرسال المفاجئ لكميات كبيرة من نطاق جديد.

يؤدي ارتفاع معدل الارتداد أو الشكاوى إلى حظر الإرسال تلقائيًا (`email_sending_blocked`). يعرض `GET /email/report` معدلاتك.

</div>
</details>


<a id="send-email"></a>
<details>
<summary><code>POST</code> <b>إرسال بريد إلكتروني</b> — <code>/email/send</code></summary>

<div dir="rtl">

`POST /email/send`

صلاحية المفتاح: `email.send` · البيئة التجريبية: لا

إرسال بريد معاملات بنص/HTML ومرفقات وقوالب وجدولة.

تمر الرسالة عبر قائمة الانتظار وتعود الاستجابة `202` فورًا؛ احصل على الحالة النهائية (الإرسال والتسليم والارتداد) عبر `GET /email/outbound/{id}` أو ويب هوكات `email.sent` و`email.delivered` و`email.bounced` و`email.complained` و`email.failed`.

**المرسِل (`from`)** يجب أن يكون أحد صناديقك أو عنوانًا من أحد نطاقاتك **الموثَّقة**. تُخصم **التكلفة** بالترتيب من الحصة الشهرية للباقة، ثم حزمة الإرسال، وأخيرًا المحفظة (إذا كان الدفع لكل إرسال مفعَّلًا)، وتُعاد إذا لم تُرسل الرسالة قط. يُستبعد المستلمون الموجودون في قائمة المنع (ارتداد، شكوى، إلغاء اشتراك)؛ وإذا استُبعد الجميع تحصل على الخطأ `422 all_suppressed`.

باستخدام الحقل `template` يمكنك تقديم اسم القالب وقيم المتغيرات (`{{name}}` في القالب) بدلًا من `subject/html/text`.

**حقول الاستجابة:** `id`، `status` (`queued|sent|failed`)، `recipients`، `billedVia` (`plan|pack|wallet|mixed`)، `cost` و`duplicate` (إذا سبق ورود `Idempotency-Key` نفسه).

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `from` | body | `string` | نعم | عنوان المرسِل (صندوقك أو نطاق موثَّق). |
| `fromName` | body | `string` | لا | اسم العرض للمرسِل. |
| `to` | body | `string \| string[]` | نعم | المستلم(ون)؛ بحد أقصى ما تسمح به الباقة (الافتراضي ۵۰ إجمالًا في to/cc/bcc). |
| `cc` | body | `string[]` | لا | نسخة. |
| `bcc` | body | `string[]` | لا | نسخة مخفية. |
| `replyTo` | body | `string` | لا | عنوان الرد. |
| `subject` | body | `string` | لا | الموضوع (بحد أقصى ۵۰۰ محرف). |
| `text` | body | `string` | لا | نص عادي. |
| `html` | body | `string` | لا | متن HTML؛ وإذا لم يوجد `text` يُنشأ منه. |
| `attachments` | body | `object[]` | لا | المرفقات: `{filename, contentBase64, contentType?, cid?}` (بحد أقصى ۲۰ مرفقًا؛ والمجموع بحسب سقف الباقة). باستخدام `cid` تصبح الصورة مضمَّنة داخل النص. |
| `headers` | body | `object` | لا | ترويسات مخصصة (بحد أقصى ۱۰)، مثل `List-Unsubscribe`. |
| `tags` | body | `string[]` | لا | وسوم إحصائية (بحد أقصى ۱۰). |
| `scheduledAt` | body | `string (ISO 8601)` | لا | الإرسال في المستقبل (حتى سنة). |
| `template` | body | `object` | لا | `{name, variables}` لاستخدام قالب محفوظ. |
| `Idempotency-Key` | header | `string` | لا | مفتاح فريد؛ تكرار الطلب لا يعيد الإرسال ولا يخصم التكلفة مرة أخرى. |

**الترويسات**

```json
{
  "Idempotency-Key": "order-1042"
}
```

**مثال الطلب**

```json
{
  "from": "noreply@example.ir",
  "fromName": "فروشگاه نمونه",
  "to": [
    "customer@gmail.com"
  ],
  "subject": "سفارش شما ثبت شد",
  "html": "<p>سلام! سفارش <b>۱۰۴۲</b> ثبت شد.</p>",
  "tags": [
    "order"
  ]
}
```

**مثال الاستجابة**

```json
{
  "id": "5012",
  "status": "sent",
  "from": "noreply@example.ir",
  "to": [
    "customer@gmail.com"
  ],
  "subject": "سفارش شما ثبت شد",
  "recipients": 1,
  "billedVia": "plan",
  "cost": "0",
  "error": null,
  "createdAt": "2026-10-21T10:00:00.000Z",
  "sentAt": "2026-10-21T10:00:01.000Z",
  "scheduledAt": null,
  "duplicate": false
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 400 | `bad_recipient` | عنوان المستلم غير صالح. |
| 402 | `email_no_credit` | حصة الباقة وحزمة الإرسال ورصيد المحفظة لا تكفي لهذا الإرسال. |
| 403 | `sender_not_allowed` | المرسِل لا يخصك. |
| 403 | `domain_not_verified` | لم يُوثَّق نطاق المرسِل بعد. |
| 403 | `email_sending_blocked` | عُلِّق إرسال الحساب بسبب ارتفاع معدل الارتداد/الشكاوى. |
| 422 | `all_suppressed` | جميع المستلمين موجودون في قائمة المنع. |
| 429 | `daily_limit` | امتلأ حد الإرسال اليومي للباقة. |
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `feature_disabled` | ميزة البريد الإلكتروني (أو نطاق الصلاحية المطلوب) غير مفعَّلة لمفتاحك/حسابك. |

</div>
</details>


<a id="get-email-status"></a>
<details>
<summary><code>GET</code> <b>حالة رسالة بريد وأحداثها</b> — <code>/email/outbound/{id}</code></summary>

<div dir="rtl">

`GET /email/outbound/{id}`

صلاحية المفتاح: `email.read` · البيئة التجريبية: لا

حالة الإرسال والخط الزمني للأحداث (الإرسال، التسليم، الارتداد، الشكوى).

يتضمن الحقل `events` الأحداث `sent` أو `delivered` أو `bounced` أو `complained` أو `failed` مع المستلم وتوضيح خادم الوجهة. الحالات: `queued`، `sending`، `sent`، `delivered`، `bounced`، `failed`، `complained`، `canceled`.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | المعرّف العائد من `POST /email/send`. |

**معاملات المسار**

```json
{
  "id": "5012"
}
```

**مثال الاستجابة**

```json
{
  "id": "5012",
  "status": "delivered",
  "source": "api",
  "fromAddr": "noreply@example.ir",
  "toAddrs": [
    "customer@gmail.com"
  ],
  "subject": "سفارش شما ثبت شد",
  "recipients": 1,
  "billedVia": "plan",
  "events": [
    {
      "id": "1",
      "type": "sent",
      "recipient": null,
      "detail": null,
      "createdAt": "2026-10-21T10:00:01.000Z"
    },
    {
      "id": "2",
      "type": "delivered",
      "recipient": "customer@gmail.com",
      "detail": null,
      "createdAt": "2026-10-21T10:00:04.000Z"
    }
  ]
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 404 | `not_found` | لم يُعثر على الرسالة. |
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `feature_disabled` | ميزة البريد الإلكتروني (أو نطاق الصلاحية المطلوب) غير مفعَّلة لمفتاحك/حسابك. |

</div>
</details>


<a id="list-email-outbound"></a>
<details>
<summary><code>GET</code> <b>قائمة الرسائل المرسلة</b> — <code>/email/outbound</code></summary>

<div dir="rtl">

`GET /email/outbound`

صلاحية المفتاح: `email.read` · البيئة التجريبية: لا

إرسالاتك مع التصفية بالحالة والبحث؛ التقسيم إلى صفحات بـ `before`.

الاستجابة `{items, next}`؛ أرسل `next` بوصفه `before`. تصدير CSV: `GET /email/outbound.csv`.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `status` | query | `string` | لا | `queued\|sending\|sent\|delivered\|bounced\|failed\|complained\|canceled` |
| `source` | query | `string` | لا | `panel\|api\|smtp\|system` |
| `q` | query | `string` | لا | البحث في الموضوع والمرسِل. |
| `before` | query | `string` | لا | المعرّف للصفحة التالية. |
| `limit` | query | `number` | لا | حتى ۲۰۰ (الافتراضي ۵۰). |

**معاملات الاستعلام**

```json
{
  "status": "bounced",
  "limit": "20"
}
```

**مثال الاستجابة**

```json
{
  "items": [
    {
      "id": "5012",
      "source": "api",
      "fromAddr": "noreply@example.ir",
      "toAddrs": [
        "customer@gmail.com"
      ],
      "subject": "سفارش شما ثبت شد",
      "status": "delivered",
      "recipients": 1,
      "billedVia": "plan",
      "cost": "0"
    }
  ],
  "next": null
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `feature_disabled` | ميزة البريد الإلكتروني (أو نطاق الصلاحية المطلوب) غير مفعَّلة لمفتاحك/حسابك. |

</div>
</details>


<a id="cancel-email"></a>
<details>
<summary><code>POST</code> <b>إلغاء رسالة مجدولة</b> — <code>/email/outbound/{id}/cancel</code></summary>

<div dir="rtl">

`POST /email/outbound/{id}/cancel`

صلاحية المفتاح: `email.send` · البيئة التجريبية: لا

يلغي رسالة مجدولة لم تُرسل بعد ويعيد التكلفة.

فقط للرسائل `queued` التي لها `scheduledAt` في المستقبل؛ وإلا `409 cannot_cancel`.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف الرسالة. |

**معاملات المسار**

```json
{
  "id": "5012"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 409 | `cannot_cancel` | لم يعد بالإمكان إلغاء الرسالة. |
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `feature_disabled` | ميزة البريد الإلكتروني (أو نطاق الصلاحية المطلوب) غير مفعَّلة لمفتاحك/حسابك. |

</div>
</details>


<a id="email-otp"></a>
<details>
<summary><code>GET</code> <b>أحدث رموز التحقق في صندوق البريد</b> — <code>/email/otp</code></summary>

<div dir="rtl">

`GET /email/otp`

صلاحية المفتاح: `email.read` · البيئة التجريبية: لا

رموز OTP المكتشَفة في الرسائل الواردة (الأحدث أولًا).

تُكتشف الرموز بالفارسية والإنجليزية وللرسائل الواردة خلال آخر ۶ ساعات فقط. باستخدام `since` تحصل فقط على الرموز الواردة بعد ذلك الوقت (وقت وصولها إلى النظام).

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `mailboxId` | query | `string` | لا | صندوق واحد فقط. |
| `since` | query | `string (ISO 8601)` | لا | الرموز الواردة بعد هذا الوقت. |
| `sender` | query | `string` | لا | جزء من اسم المرسِل أو عنوانه (مثل `github`). |
| `limit` | query | `number` | لا | حتى ۱۰۰. |

**معاملات الاستعلام**

```json
{
  "mailboxId": "12",
  "limit": "3"
}
```

**مثال الاستجابة**

```json
[
  {
    "id": "9001",
    "mailboxId": "12",
    "code": "905566",
    "otpSender": "GitHub",
    "fromAddr": "noreply@github.com",
    "subject": "GitHub launch code",
    "receivedAt": "2026-10-21T10:00:00.000Z",
    "isRead": false,
    "ageSec": 4
  }
]
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `feature_disabled` | ميزة البريد الإلكتروني (أو نطاق الصلاحية المطلوب) غير مفعَّلة لمفتاحك/حسابك. |

</div>
</details>


<a id="email-otp-wait"></a>
<details>
<summary><code>GET</code> <b>انتظار رمز تحقق جديد</b> — <code>/email/otp/wait</code></summary>

<div dir="rtl">

`GET /email/otp/wait`

صلاحية المفتاح: `email.read` · البيئة التجريبية: لا

يفحص الصندوق حتى وصول رمز جديد (بحد أقصى ۶۰ ثانية)؛ مناسب لاختبار تسجيل الدخول الآلي.

يُزامَن الصندوق ويُبحث فيه كل ۱–۲ ثانية حتى يصل رمز بعد `since`. إذا لم يصل ضمن مهلة `timeout` يعود الخطأ `409 otp_timeout`.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `mailboxId` | query | `string` | نعم | الصندوق الذي يصل إليه الرمز. |
| `since` | query | `string (ISO 8601)` | لا | الافتراضي: قبل دقيقة. |
| `sender` | query | `string` | لا | تصفية بالمرسِل. |
| `timeout` | query | `number` | لا | بالثواني، من ۱ إلى ۶۰ (الافتراضي ۳۰). |

**معاملات الاستعلام**

```json
{
  "mailboxId": "12",
  "sender": "github",
  "timeout": "30"
}
```

**مثال الاستجابة**

```json
{
  "id": "9001",
  "mailboxId": "12",
  "code": "905566",
  "otpSender": "GitHub",
  "fromAddr": "noreply@github.com",
  "subject": "GitHub launch code",
  "receivedAt": "2026-10-21T10:00:00.000Z",
  "ageSec": 2
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 409 | `otp_timeout` | لم يصل أي رمز ضمن المهلة المحددة. |
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `feature_disabled` | ميزة البريد الإلكتروني (أو نطاق الصلاحية المطلوب) غير مفعَّلة لمفتاحك/حسابك. |

</div>
</details>


<a id="list-email-messages"></a>
<details>
<summary><code>GET</code> <b>قائمة الرسائل الواردة</b> — <code>/email/messages</code></summary>

<div dir="rtl">

`GET /email/messages`

صلاحية المفتاح: `email.read` · البيئة التجريبية: لا

رسائل الصندوق مع المجلدات والفئات والبحث والتقسيم إلى صفحات.

`folder`: `inbox|sent|drafts|spam|trash|archive|all`. `category`: `primary|otp|updates|promotions|social`. الاستجابة `{items, next}`.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `mailboxId` | query | `string` | لا | صندوق واحد (الافتراضي: كل الصناديق). |
| `folder` | query | `string` | لا | الافتراضي `inbox`. |
| `category` | query | `string` | لا | فئة صندوق الوارد. |
| `q` | query | `string` | لا | البحث في كل المجلدات. |
| `unread` | query | `boolean` | لا | غير المقروءة فقط. |
| `starred` | query | `boolean` | لا | المميَّزة بنجمة فقط. |
| `hasAttachment` | query | `boolean` | لا | ذات المرفقات فقط. |
| `before` | query | `string` | لا | الصفحة التالية. |
| `limit` | query | `number` | لا | حتى ۱۰۰. |

**معاملات الاستعلام**

```json
{
  "mailboxId": "12",
  "category": "otp"
}
```

**مثال الاستجابة**

```json
{
  "items": [
    {
      "id": "9001",
      "mailboxId": "12",
      "folder": "inbox",
      "fromName": "GitHub",
      "fromAddr": "noreply@github.com",
      "subject": "GitHub launch code",
      "snippet": "Your GitHub code: 905566",
      "isRead": false,
      "isStarred": false,
      "category": "otp",
      "otpCode": "905566",
      "receivedAt": "2026-10-21T10:00:00.000Z",
      "hasAttachments": false
    }
  ],
  "next": null
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `feature_disabled` | ميزة البريد الإلكتروني (أو نطاق الصلاحية المطلوب) غير مفعَّلة لمفتاحك/حسابك. |

</div>
</details>


<a id="get-email-message"></a>
<details>
<summary><code>GET</code> <b>قراءة رسالة</b> — <code>/email/messages/{id}</code></summary>

<div dir="rtl">

`GET /email/messages/{id}`

صلاحية المفتاح: `email.read` · البيئة التجريبية: لا

النص الكامل للرسالة مع HTML مؤمَّن وقائمة المرفقات.

تُنقَّى رسالة HTML من السكربتات والنماذج وتُحظر الصور الخارجية (`blockedImages` يوضح العدد؛ وتُعرض مع `images=1`). قراءة الرسالة تعلِّمها «مقروءة».

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف الرسالة. |
| `images` | query | `string` | لا | `1` لعرض الصور الخارجية. |

**معاملات المسار**

```json
{
  "id": "9001"
}
```

**مثال الاستجابة**

```json
{
  "id": "9001",
  "subject": "GitHub launch code",
  "fromAddr": "noreply@github.com",
  "bodyText": "Your GitHub code: 905566",
  "html": null,
  "blockedImages": 0,
  "attachments": [],
  "otpCode": "905566"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 404 | `not_found` | لم يُعثر على الرسالة. |
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `feature_disabled` | ميزة البريد الإلكتروني (أو نطاق الصلاحية المطلوب) غير مفعَّلة لمفتاحك/حسابك. |

</div>
</details>


<a id="email-message-actions"></a>
<details>
<summary><code>POST</code> <b>عمليات على الرسائل</b> — <code>/email/messages/actions</code></summary>

<div dir="rtl">

`POST /email/messages/actions`

صلاحية المفتاح: `email.manage` · البيئة التجريبية: لا

تعليم مقروء/نجمة/نقل/حذف/بريد مزعج/تصنيف لعدة رسائل.

`action`: `read unread star unstar trash delete spam notspam archive inbox move label unlabel`. يحذف `delete` الرسائل نهائيًا إذا كانت في سلة المهملات، وإلا ينقلها إليها. يُطبَّق التغيير على خادم البريد أيضًا لتبقى التطبيقات الأخرى متزامنة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `ids` | body | `string[]` | نعم | حتى ۵۰۰ معرّف. |
| `action` | body | `string` | نعم | إحدى العمليات أعلاه. |
| `folder` | body | `string` | لا | لـ `move`. |
| `labelId` | body | `string` | لا | لـ `label` و`unlabel`. |

**مثال الطلب**

```json
{
  "ids": [
    "9001",
    "9002"
  ],
  "action": "archive"
}
```

**مثال الاستجابة**

```json
{
  "affected": 2
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `feature_disabled` | ميزة البريد الإلكتروني (أو نطاق الصلاحية المطلوب) غير مفعَّلة لمفتاحك/حسابك. |

</div>
</details>


<a id="list-email-domains"></a>
<details>
<summary><code>GET</code> <b>قائمة النطاقات</b> — <code>/email/domains</code></summary>

<div dir="rtl">

`GET /email/domains`

صلاحية المفتاح: `email.read` · البيئة التجريبية: لا

نطاقاتك مع حالة التوثيق وعدد الصناديق.

**مثال الاستجابة**

```json
[
  {
    "id": "3",
    "name": "example.ir",
    "status": "verified",
    "dnsState": {
      "txt": true,
      "mx": true,
      "spf": true,
      "dkim": true,
      "dmarc": false
    },
    "_count": {
      "mailboxes": 4,
      "aliases": 1
    }
  }
]
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `feature_disabled` | ميزة البريد الإلكتروني (أو نطاق الصلاحية المطلوب) غير مفعَّلة لمفتاحك/حسابك. |

</div>
</details>


<a id="add-email-domain"></a>
<details>
<summary><code>POST</code> <b>إضافة نطاق</b> — <code>/email/domains</code></summary>

<div dir="rtl">

`POST /email/domains`

صلاحية المفتاح: `email.manage` · البيئة التجريبية: لا

يسجّل النطاق ويعيد سجلات DNS المطلوبة.

`mode`: `hosted` (بريد مؤسسي؛ استقبال وإرسال) أو `sending` (إرسال فقط). سجّل السجلات في DNS النطاق ثم استدعِ `POST /email/domains/{id}/check`.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `name` | body | `string` | نعم | اسم النطاق. |
| `mode` | body | `string` | لا | `hosted` (الافتراضي) أو `sending`. |

**مثال الطلب**

```json
{
  "name": "example.ir",
  "mode": "hosted"
}
```

**مثال الاستجابة**

```json
{
  "id": "3",
  "name": "example.ir",
  "status": "pending",
  "records": [
    {
      "type": "TXT",
      "host": "example.ir",
      "value": "irnoti-verify=…",
      "purpose": "verify"
    },
    {
      "type": "MX",
      "host": "example.ir",
      "value": "mail.irnoti.com",
      "priority": 10,
      "purpose": "mx"
    }
  ]
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 402 | `plan_limit` | امتلأ سقف النطاقات في الباقة. |
| 409 | `domain_taken` | النطاق مسجَّل سابقًا. |
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `feature_disabled` | ميزة البريد الإلكتروني (أو نطاق الصلاحية المطلوب) غير مفعَّلة لمفتاحك/حسابك. |

</div>
</details>


<a id="check-email-domain"></a>
<details>
<summary><code>POST</code> <b>فحص سجلات DNS</b> — <code>/email/domains/{id}/check</code></summary>

<div dir="rtl">

`POST /email/domains/{id}/check`

صلاحية المفتاح: `email.manage` · البيئة التجريبية: لا

يفحص DNS ويوثّق النطاق إذا كانت السجلات كاملة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف النطاق. |

**معاملات المسار**

```json
{
  "id": "3"
}
```

**مثال الاستجابة**

```json
{
  "status": "verified",
  "ready": true,
  "state": {
    "txt": true,
    "mx": true,
    "spf": true,
    "dkim": true,
    "dmarc": true
  }
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `feature_disabled` | ميزة البريد الإلكتروني (أو نطاق الصلاحية المطلوب) غير مفعَّلة لمفتاحك/حسابك. |

</div>
</details>


<a id="create-email-mailbox"></a>
<details>
<summary><code>POST</code> <b>إنشاء صندوق مؤسسي</b> — <code>/email/mailboxes</code></summary>

<div dir="rtl">

`POST /email/mailboxes`

صلاحية المفتاح: `email.manage` · البيئة التجريبية: لا

أنشئ صندوقًا (وصناديق فرعية) لنطاقك.

إذا لم تقدّم `password` تُنشأ كلمة مرور تلقائيًا و**تُعاد في الاستجابة هذه المرة فقط** (يبقى على الخادم تجزئتها فقط). يجعل `parentId` الصندوق فرعًا من صندوق آخر. يتطلب تحققًا من الهوية معتمدًا.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `domainId` | body | `string` | نعم | معرّف النطاق. |
| `local` | body | `string` | نعم | الجزء الذي قبل @. |
| `displayName` | body | `string` | لا | اسم العرض. |
| `password` | body | `string` | لا | ۱۰ محارف على الأقل. |
| `quotaMb` | body | `number` | لا | الحجم؛ بحد أقصى سقف الباقة. |
| `parentId` | body | `string` | لا | الصندوق الأب. |

**مثال الطلب**

```json
{
  "domainId": "3",
  "local": "support",
  "displayName": "پشتیبانی"
}
```

**مثال الاستجابة**

```json
{
  "mailbox": {
    "id": "15",
    "address": "support@example.ir",
    "kind": "hosted",
    "status": "active"
  },
  "password": "p9Kx…"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 402 | `plan_limit` | امتلأ سقف صناديق الباقة. |
| 409 | `address_taken` | هذا العنوان مستخدم سابقًا. |
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `feature_disabled` | ميزة البريد الإلكتروني (أو نطاق الصلاحية المطلوب) غير مفعَّلة لمفتاحك/حسابك. |

</div>
</details>


<a id="put-email-template"></a>
<details>
<summary><code>PUT</code> <b>إنشاء قالب أو تحديثه</b> — <code>/email/templates</code></summary>

<div dir="rtl">

`PUT /email/templates`

صلاحية المفتاح: `email.manage` · البيئة التجريبية: لا

قالب بريد معاملات بمتغيرات `{{name}}`.

تُؤمَّن قيم المتغيرات في HTML. عند الإرسال: `"template": {"name":"welcome","variables":{"name":"علی"}}`.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `name` | body | `string` | نعم | اسم إنجليزي فريد. |
| `subject` | body | `string` | نعم | الموضوع (يمكن أن يتضمن متغيرات). |
| `html` | body | `string` | لا | HTML. |
| `text` | body | `string` | لا | نص عادي. |

**مثال الطلب**

```json
{
  "name": "welcome",
  "subject": "خوش آمدید {{name}}",
  "html": "<p>سلام {{name}}!</p>"
}
```

**مثال الاستجابة**

```json
{
  "id": "7",
  "name": "welcome"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `feature_disabled` | ميزة البريد الإلكتروني (أو نطاق الصلاحية المطلوب) غير مفعَّلة لمفتاحك/حسابك. |

</div>
</details>


<a id="add-email-suppression"></a>
<details>
<summary><code>POST</code> <b>الإضافة إلى قائمة المنع</b> — <code>/email/suppressions</code></summary>

<div dir="rtl">

`POST /email/suppressions`

صلاحية المفتاح: `email.manage` · البيئة التجريبية: لا

لن يُرسل بريد بعد الآن إلى العنوان المضاف.

تُسجَّل الارتدادات الدائمة والشكاوى تلقائيًا. للحذف: `DELETE /email/suppressions?address=…`؛ للقائمة: `GET /email/suppressions`.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `address` | body | `string` | نعم | عنوان البريد الإلكتروني. |

**مثال الطلب**

```json
{
  "address": "unsubscribed@example.com"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `feature_disabled` | ميزة البريد الإلكتروني (أو نطاق الصلاحية المطلوب) غير مفعَّلة لمفتاحك/حسابك. |

</div>
</details>


<a id="email-me"></a>
<details>
<summary><code>GET</code> <b>حالة الاشتراك واستهلاك البريد</b> — <code>/email/me</code></summary>

<div dir="rtl">

`GET /email/me`

صلاحية المفتاح: `email.read` · البيئة التجريبية: لا

الاشتراك الفعّال والحدود والحصة الشهرية وحزمة الإرسال ورصيد المحفظة للبريد.

قبل الإرسال بالجملة أو في لوحة المعلومات الخاصة بك اقرأ من هذا المسار الاستهلاك والحصة المتبقية. `sends.planLeft` الحصة المتبقية من الاشتراك، و`sends.packLeft` مجموع حزمة الإرسال، و`sends.todaySent` إرسال اليوم (UTC). وإذا عُلِّق الحساب تلقائيًا بسبب إساءة الاستخدام يرد السبب في `blocked`.

**مثال الاستجابة**

```json
{
  "subscription": {
    "id": "4",
    "planName": "حرفه‌ای",
    "period": "monthly",
    "expiresAt": "2026-11-23T10:00:00.000Z",
    "autoRenew": true
  },
  "sends": {
    "planQuota": 20000,
    "planUsed": 1200,
    "planLeft": 18800,
    "packLeft": 0,
    "todaySent": 35,
    "dailyLimit": 2000
  },
  "blocked": null
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |

</div>
</details>


<a id="email-info"></a>
<details>
<summary><code>GET</code> <b>عنوان SMTP وأحداث الويب هوك</b> — <code>/email/info</code></summary>

<div dir="rtl">

`GET /email/info`

صلاحية المفتاح: `email.read` · البيئة التجريبية: لا

مضيف ومنفذ بوابة SMTP وقائمة الأحداث التي يمكن الاشتراك فيها.

إذا كانت بوابة SMTP مفعَّلة يتضمن `smtp` القيم `host` و`port` و`security`، وإلا `null`. أنشئ اسم مستخدم SMTP وكلمة مروره من اللوحة («البريد ← API وSMTP»)؛ فهما يختلفان عن مفتاح API ولا يُنشآن عبر API.

**مثال الاستجابة**

```json
{
  "smtp": {
    "host": "smtp.irnoti.ir",
    "port": 587,
    "security": "STARTTLS"
  },
  "webhookEvents": [
    "email.sent",
    "email.delivered",
    "email.bounced",
    "email.complained",
    "email.failed",
    "email.received",
    "email.otp"
  ]
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |

</div>
</details>


<a id="email-report"></a>
<details>
<summary><code>GET</code> <b>تقرير الاستهلاك وجودة الإرسال</b> — <code>/email/report</code></summary>

<div dir="rtl">

`GET /email/report`

صلاحية المفتاح: `email.read` · البيئة التجريبية: لا

مجموع الإرسال والتسليم والارتداد والشكاوى والاستقبال مع الاتجاه اليومي.

تقرير آخر `days` يومًا (الافتراضي ۳۰). نسب `rates` مئوية من إجمالي الإرسال، وارتفاع معدل الارتداد أو الشكاوى يقيّد الإرسال تلقائيًا؛ لذا راجع هذا التقرير دوريًا. يعرض `problems` آخر عشر رسائل فاشلة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `days` | query | `number` | لا | عدد الأيام الماضية؛ الافتراضي ۳۰. |

**معاملات الاستعلام**

```json
{
  "days": "7"
}
```

**مثال الاستجابة**

```json
{
  "days": 7,
  "totals": {
    "sent": 410,
    "delivered": 402,
    "bounced": 6,
    "complained": 0,
    "received": 88,
    "spam": 12,
    "otp": 9
  },
  "rates": {
    "delivered": 98.0,
    "bounced": 1.5,
    "complained": 0
  },
  "daily": [
    {
      "day": "2026-10-23",
      "sent": 60,
      "delivered": 59,
      "bounced": 1,
      "received": 14,
      "spam": 2,
      "otp": 1
    }
  ]
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |

</div>
</details>


<a id="email-outbound-csv"></a>
<details>
<summary><code>GET</code> <b>تصدير الإرسالات بصيغة CSV</b> — <code>/email/outbound.csv</code></summary>

<div dir="rtl">

`GET /email/outbound.csv`

صلاحية المفتاح: `email.read` · البيئة التجريبية: لا

قائمة الإرسالات نفسها بعوامل التصفية ذاتها، على شكل ملف CSV.

المعاملات مثل `GET /email/outbound`. الاستجابة `text/csv` باسم الملف `email-outbound.csv`.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `status` | query | `string` | لا | الحالة: queued أو sent أو delivered أو bounced أو complained أو failed. |
| `from` | query | `string (ISO 8601)` | لا | من تاريخ. |
| `to` | query | `string (ISO 8601)` | لا | إلى تاريخ. |

**معاملات الاستعلام**

```json
{
  "status": "bounced",
  "from": "2026-10-01T00:00:00Z"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |

</div>
</details>


<a id="email-counts"></a>
<details>
<summary><code>GET</code> <b>عدد غير المقروءة</b> — <code>/email/counts</code></summary>

<div dir="rtl">

`GET /email/counts`

صلاحية المفتاح: `email.read` · البيئة التجريبية: لا

عدد الرسائل غير المقروءة حسب المجلد والفئة، مع المميَّزة بنجمة والمسودات.

لعرض الشارة العددية لصندوق الوارد. إذا لم تقدّم `mailboxId` يُحسب مجموع كل صناديقك.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `mailboxId` | query | `string` | لا | صندوق واحد فقط. |

**معاملات الاستعلام**

```json
{
  "mailboxId": "12"
}
```

**مثال الاستجابة**

```json
{
  "folders": {
    "inbox": 5,
    "spam": 2
  },
  "categories": {
    "primary": 3,
    "updates": 2
  },
  "starred": 4,
  "drafts": 1
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |

</div>
</details>


<a id="email-thread"></a>
<details>
<summary><code>GET</code> <b>سلسلة المحادثة</b> — <code>/email/threads/{threadId}</code></summary>

<div dir="rtl">

`GET /email/threads/{threadId}`

صلاحية المفتاح: `email.read` · البيئة التجريبية: لا

كل رسائل المحادثة مرتبة زمنيًا.

يرد `threadId` في قائمة كل رسالة وتفاصيلها (`threadId`). تُجمَّع الرسائل استنادًا إلى ترويستي `In-Reply-To` و`References`.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `threadId` | path | `string` | نعم | معرّف المحادثة. |

**معاملات المسار**

```json
{
  "threadId": "a1b2c3d4e5"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على المحادثة أو أنها لا تخصك. |

</div>
</details>


<a id="email-check"></a>
<details>
<summary><code>POST</code> <b>فاحص البريد المزعج قبل الإرسال</b> — <code>/email/check</code></summary>

<div dir="rtl">

`POST /email/check`

صلاحية المفتاح: `email.send` · البيئة التجريبية: لا

يعطي درجة احتمال تصنيف الرسالة بريدًا مزعجًا قبل إرسالها.

استشاري فقط ولا يرسل شيئًا. `from` إلزامي ويجب أن يكون عنوان إرسال خاصًا بك. `level` إحدى القيم `clean` أو `suspicious` أو `spam`، ويعطي `checks` قائمة الفحوص (DNS نطاق المرسِل، النص، الروابط، المرفقات، المستلمون). الحد: ۱۲۰ طلبًا في الدقيقة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `from` | body | `string` | نعم | عنوان المرسِل. |
| `to` | body | `array` | لا | المستلمون (حتى ۵۰۰). |
| `subject` | body | `string` | لا | الموضوع. |
| `text` | body | `string` | لا | نص عادي. |
| `html` | body | `string` | لا | متن HTML. |
| `attachmentNames` | body | `array` | لا | أسماء ملفات المرفقات. |
| `listUnsubscribe` | body | `boolean` | لا | هل توجد ترويسة إلغاء الاشتراك. |

**مثال الطلب**

```json
{
  "from": "info@example.com",
  "to": [
    "ali@example.net"
  ],
  "subject": "سلام",
  "text": "متن نامه"
}
```

**مثال الاستجابة**

```json
{
  "score": 1,
  "level": "clean",
  "checks": [],
  "domain": "example.com"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 400 | `bad_from` | لم يُقدَّم عنوان المرسِل. |
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 429 | `rate_limited` | تجاوزت حد عدد الطلبات؛ أعد المحاولة بعد بضع ثوانٍ. |

</div>
</details>


<a id="email-check-sender"></a>
<details>
<summary><code>POST</code> <b>التحقق من أصالة المرسِل</b> — <code>/email/messages/{id}/check-sender</code></summary>

<div dir="rtl">

`POST /email/messages/{id}/check-sender`

صلاحية المفتاح: `email.read` · البيئة التجريبية: لا

يعيد قراءة ترويسة المصادقة للرسالة من الخادم ويبيّن لماذا تملك «العلامة الزرقاء» أو لا تملكها.

تظهر العلامة الزرقاء «البريد الرسمي للمؤسسة» فقط للمرسِلين الموثَّقين في المنصة وعندما تكون SPF وDKIM وDMARC للرسالة صالحة. `state` إحدى القيم `ok` أو `failed` أو `no_header` أو `unreachable`. الحد: ۳۰ طلبًا في الدقيقة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف الرسالة. |

**معاملات المسار**

```json
{
  "id": "9812"
}
```

**مثال الاستجابة**

```json
{
  "state": "ok",
  "evidence": "dmarc=pass; spf=pass; dkim=pass"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على الرسالة أو أنها لا تخصك. |
| 429 | `rate_limited` | تجاوزت حد عدد الطلبات؛ أعد المحاولة بعد بضع ثوانٍ. |

</div>
</details>


<a id="email-save-draft"></a>
<details>
<summary><code>POST</code> <b>حفظ مسودة</b> — <code>/email/drafts</code></summary>

<div dir="rtl">

`POST /email/drafts`

صلاحية المفتاح: `email.manage` · البيئة التجريبية: لا

ينشئ مسودة جديدة، أو يعدّل مسودة موجودة باستخدام `id`.

تُحفظ المسودة في مجلد `drafts` للصندوق نفسه. لإرسالها قدّم `draftId` في `POST /email/send`.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | body | `string` | لا | معرّف المسودة للتعديل. |
| `mailboxId` | body | `string` | نعم | صندوق المصدر. |
| `to` | body | `string[]` | لا | المستلمون. |
| `cc` | body | `string[]` | لا | نسخة. |
| `bcc` | body | `string[]` | لا | نسخة مخفية. |
| `subject` | body | `string` | لا | الموضوع. |
| `text` | body | `string` | لا | نص عادي. |
| `html` | body | `string` | لا | متن HTML. |

**مثال الطلب**

```json
{
  "mailboxId": "12",
  "to": [
    "customer@gmail.com"
  ],
  "subject": "پیشنهاد همکاری",
  "html": "<p>سلام</p>"
}
```

**مثال الاستجابة**

```json
{
  "id": "9930"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على الصندوق أو أنه لا يخصك. |
| 400 | `validation_error` | المدخلات غير صالحة؛ خطأ كل حقل وارد في `details`. |

</div>
</details>


<a id="email-empty-folder"></a>
<details>
<summary><code>POST</code> <b>إفراغ سلة المهملات أو البريد المزعج</b> — <code>/email/messages/empty</code></summary>

<div dir="rtl">

`POST /email/messages/empty`

صلاحية المفتاح: `email.manage` · البيئة التجريبية: لا

يحذف نهائيًا كل رسائل مجلد `trash` أو `spam`.

هذا الإجراء لا يمكن التراجع عنه. بدون `mailboxId` يُطبَّق على كل صناديقك.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `folder` | body | `string` | نعم | `trash` أو `spam`. |
| `mailboxId` | body | `string` | لا | صندوق واحد فقط. |

**مثال الطلب**

```json
{
  "folder": "spam"
}
```

**مثال الاستجابة**

```json
{
  "removed": 14
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |

</div>
</details>


<a id="email-sync"></a>
<details>
<summary><code>POST</code> <b>مزامنة فورية للصندوق</b> — <code>/email/sync</code></summary>

<div dir="rtl">

`POST /email/sync`

صلاحية المفتاح: `email.read` · البيئة التجريبية: لا

يجلب الرسائل الجديدة من الخادم الآن بدلًا من انتظار المزامنة الدورية.

بدون `mailboxId` تُزامَن كل الصناديق. إذا كان الصندوق نفسه قد زومن قبل أقل من ۳ ثوانٍ يُتجاهل الطلب. بعد المزامنة اقرأ من `GET /email/otp/wait` أو `GET /email/messages`. الحد: ۶۰ طلبًا في الدقيقة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `mailboxId` | body | `string` | لا | صندوق واحد فقط. |

**مثال الطلب**

```json
{
  "mailboxId": "12"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على الصندوق أو أنه لا يخصك. |
| 429 | `rate_limited` | تجاوزت حد عدد الطلبات؛ أعد المحاولة بعد بضع ثوانٍ. |

</div>
</details>


<a id="email-list-mailboxes"></a>
<details>
<summary><code>GET</code> <b>قائمة الصناديق</b> — <code>/email/mailboxes</code></summary>

<div dir="rtl">

`GET /email/mailboxes`

صلاحية المفتاح: `email.read` · البيئة التجريبية: لا

صناديقك المؤسسية وحساباتك الشخصية المتصلة، والصناديق المخصَّصة لك.

`kind` إما `hosted` (صندوق على نطاقك) أو `external` (Gmail وYahoo وOutlook وخادم شخصي). يعرض `lastError` آخر خطأ مزامنة؛ مثل انتهاء صلاحية كلمة مرور التطبيق.

**مثال الاستجابة**

```json
[
  {
    "id": "12",
    "address": "sales@example.ir",
    "kind": "hosted",
    "displayName": "فروش",
    "status": "active",
    "quotaMb": 2048,
    "usedBytes": 5242880,
    "lastSyncAt": "2026-10-24T08:30:00.000Z",
    "lastError": null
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


<a id="email-mailbox-settings"></a>
<details>
<summary><code>GET</code> <b>إعدادات ربط برنامج البريد</b> — <code>/email/mailboxes/{id}/settings</code></summary>

<div dir="rtl">

`GET /email/mailboxes/{id}/settings`

صلاحية المفتاح: `email.read` · البيئة التجريبية: لا

المضيف والمنفذ ونوع الأمان لـ IMAP وPOP3 وSMTP لربط Outlook أو Thunderbird أو الهاتف.

اسم المستخدم هو عنوان الصندوق نفسه. تُعرض كلمة المرور مرة واحدة فقط عند إنشاء الصندوق ولا يمكن قراءتها لاحقًا؛ وإذا فقدتها فاحصل على كلمة جديدة عبر `POST /email/mailboxes/{id}/password`.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف الصندوق. |

**معاملات المسار**

```json
{
  "id": "12"
}
```

**مثال الاستجابة**

```json
{
  "username": "sales@example.ir",
  "imap": {
    "host": "mail.example.com",
    "port": 993,
    "security": "SSL/TLS"
  },
  "pop3": {
    "host": "mail.example.com",
    "port": 995,
    "security": "SSL/TLS"
  },
  "smtp": {
    "host": "mail.example.com",
    "port": 587,
    "security": "STARTTLS"
  }
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على الصندوق أو أنه لا يخصك. |

</div>
</details>


<a id="email-update-mailbox"></a>
<details>
<summary><code>PATCH</code> <b>تعديل الصندوق</b> — <code>/email/mailboxes/{id}</code></summary>

<div dir="rtl">

`PATCH /email/mailboxes/{id}`

صلاحية المفتاح: `email.manage` · البيئة التجريبية: لا

يغيّر اسم العرض والتوقيع والرد الآلي والتخصيص لزميل وحصة المساحة.

تتغير الحقول المرسلة فقط. يمكن مسح التوقيع أو الرد الآلي بـ `null`. لا يُرسل الرد الآلي إلى النشرات البريدية والروبوتات. لا يتجاوز `quotaMb` سقف الباقة؛ ولمزيد من المساحة اشترِ إضافة مساحة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف الصندوق. |
| `displayName` | body | `string \| null` | لا | اسم العرض. |
| `signature` | body | `string \| null` | لا | التوقيع التلقائي (بحد أقصى ۵۰۰۰ محرف). |
| `autoReply` | body | `object \| null` | لا | `{enabled, subject, body, until?}`. |
| `assigneeUserId` | body | `string \| null` | لا | معرّف الزميل الذي يُخصَّص له الصندوق. |
| `quotaMb` | body | `number` | لا | حصة المساحة (من ۵۰ إلى ۱٬۰۰۰٬۰۰۰ ميغابايت). |
| `portalEnabled` | body | `boolean` | لا | الوصول إلى بريد الويب. |

**معاملات المسار**

```json
{
  "id": "12"
}
```

**مثال الطلب**

```json
{
  "displayName": "تیم فروش",
  "autoReply": {
    "enabled": true,
    "subject": "خارج از دفتر",
    "body": "تا شنبه پاسخ می‌دهیم.",
    "until": "2026-10-31"
  }
}
```

**مثال الاستجابة**

```json
{
  "id": "12",
  "address": "sales@example.ir",
  "kind": "hosted",
  "displayName": "فروش",
  "status": "active",
  "quotaMb": 2048,
  "usedBytes": 5242880,
  "lastSyncAt": "2026-10-24T08:30:00.000Z",
  "lastError": null
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على الصندوق أو أنه لا يخصك. |
| 400 | `validation_error` | المدخلات غير صالحة؛ خطأ كل حقل وارد في `details`. |

</div>
</details>


<a id="email-reset-mailbox-password"></a>
<details>
<summary><code>POST</code> <b>كلمة مرور جديدة للصندوق</b> — <code>/email/mailboxes/{id}/password</code></summary>

<div dir="rtl">

`POST /email/mailboxes/{id}/password`

صلاحية المفتاح: `email.manage` · البيئة التجريبية: لا

ينشئ للصندوق المؤسسي كلمة مرور جديدة (أو يضع كلمة المرور التي تختارها) ويعيدها مرة واحدة في الحال.

تُخزَّن كلمة المرور على خادم البريد فقط على شكل تجزئة ولا يمكن عرضها مجددًا. يجب على برامج بريد الموظف تسجيل الدخول من جديد بالكلمة الجديدة. كلمة المرور المختارة ۱۰ محارف على الأقل.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف الصندوق. |
| `password` | body | `string` | لا | كلمة مرور مختارة؛ وإذا لم تُحدَّد تُنشأ كلمة عشوائية. |

**معاملات المسار**

```json
{
  "id": "12"
}
```

**مثال الاستجابة**

```json
{
  "password": "Qx7-mT2pVn9aLc4e"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 403 | `feature_disabled` | ميزة البريد (أو البريد المؤسسي `email.hosted`) غير مفعَّلة لحسابك. |
| 404 | `not_found` | لم يُعثر على الصندوق أو أنه لا يخصك. |

</div>
</details>


<a id="email-delete-mailbox"></a>
<details>
<summary><code>DELETE</code> <b>حذف الصندوق</b> — <code>/email/mailboxes/{id}</code></summary>

<div dir="rtl">

`DELETE /email/mailboxes/{id}`

صلاحية المفتاح: `email.manage` · البيئة التجريبية: لا

يحذف الصندوق وكل رسائله.

لا يمكن التراجع عنه. بالنسبة للصندوق المؤسسي يُمسح من خادم البريد أيضًا؛ أما الحساب الشخصي فيُحذف الربط والنسخة المحفوظة في IRNoti فقط ويبقى صندوقك الأصلي (Gmail وغيره) دون تغيير. الاستجابة الناجحة `204` بلا متن.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف الصندوق. |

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
| 404 | `not_found` | لم يُعثر على الصندوق أو أنه لا يخصك. |

</div>
</details>


<a id="email-get-domain"></a>
<details>
<summary><code>GET</code> <b>تفاصيل النطاق وسجلات DNS</b> — <code>/email/domains/{id}</code></summary>

<div dir="rtl">

`GET /email/domains/{id}`

صلاحية المفتاح: `email.read` · البيئة التجريبية: لا

حالة النطاق وسجلات DNS التي يجب إنشاؤها (توثيق الملكية، MX، SPF، DKIM، DMARC).

ضع السجلات كما هي في DNS النطاق ثم استدعِ `POST /email/domains/{id}/check`. لا يُفعَّل الإرسال والاستقبال حتى تصبح `status` بقيمة `verified`. قد يستغرق انتشار DNS بضع ساعات.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف النطاق. |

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
  "name": "example.ir",
  "status": "pending",
  "mode": "hosted",
  "hosted": true,
  "records": [
    {
      "type": "TXT",
      "host": "example.ir",
      "value": "irnoti-verify=abc123",
      "purpose": "verify"
    },
    {
      "type": "MX",
      "host": "example.ir",
      "value": "mail.example.com",
      "priority": 10,
      "purpose": "mx"
    },
    {
      "type": "TXT",
      "host": "example.ir",
      "value": "v=spf1 mx ~all",
      "purpose": "spf"
    },
    {
      "type": "TXT",
      "host": "irnoti._domainkey.example.ir",
      "value": "v=DKIM1; k=rsa; p=MIIB…",
      "purpose": "dkim"
    },
    {
      "type": "TXT",
      "host": "_dmarc.example.ir",
      "value": "v=DMARC1; p=quarantine; rua=mailto:dmarc@example.ir; adkim=r; aspf=r",
      "purpose": "dmarc"
    }
  ]
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 403 | `feature_disabled` | ميزة البريد (أو البريد المؤسسي `email.hosted`) غير مفعَّلة لحسابك. |
| 404 | `not_found` | لم يُعثر على النطاق أو أنه لا يخصك. |

</div>
</details>


<a id="email-set-catch-all"></a>
<details>
<summary><code>PUT</code> <b>ضبط Catch-all</b> — <code>/email/domains/{id}/catch-all</code></summary>

<div dir="rtl">

`PUT /email/domains/{id}/catch-all`

صلاحية المفتاح: `email.manage` · البيئة التجريبية: لا

يوصل الرسائل المرسلة إلى أي عنوان غير موجود في النطاق إلى صندوق واحد.

يجب أن يكون `address` أحد صناديق هذا النطاق أو أسمائه المستعارة. تُوقَف خاصية Catch-all بـ `null` وتُرفض رسائل العناوين غير الموجودة. يستقبل Catch-all بريدًا مزعجًا أكثر؛ ويُطبَّق عليه مرشح البريد المزعج أيضًا.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف النطاق. |
| `address` | body | `string \| null` | نعم | عنوان الوجهة أو null. |

**معاملات المسار**

```json
{
  "id": "3"
}
```

**مثال الطلب**

```json
{
  "address": "info@example.ir"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 403 | `feature_disabled` | ميزة البريد (أو البريد المؤسسي `email.hosted`) غير مفعَّلة لحسابك. |
| 404 | `not_found` | لم يُعثر على النطاق أو أنه لا يخصك. |

</div>
</details>


<a id="email-delete-domain"></a>
<details>
<summary><code>DELETE</code> <b>حذف النطاق</b> — <code>/email/domains/{id}</code></summary>

<div dir="rtl">

`DELETE /email/domains/{id}`

صلاحية المفتاح: `email.manage` · البيئة التجريبية: لا

يُحذف النطاق مع كل صناديقه وأسمائه المستعارة ورسائله.

لا يمكن التراجع عنه. بعد الحذف امسح سجلات DNS للنطاق من طرفك أيضًا.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف النطاق. |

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
| 403 | `feature_disabled` | ميزة البريد (أو البريد المؤسسي `email.hosted`) غير مفعَّلة لحسابك. |
| 404 | `not_found` | لم يُعثر على النطاق أو أنه لا يخصك. |

</div>
</details>


<a id="email-list-aliases"></a>
<details>
<summary><code>GET</code> <b>قائمة الأسماء المستعارة</b> — <code>/email/domains/{id}/aliases</code></summary>

<div dir="rtl">

`GET /email/domains/{id}/aliases`

صلاحية المفتاح: `email.read` · البيئة التجريبية: لا

الأسماء المستعارة (إعادة التوجيه) لنطاق.

يوصل كل اسم مستعار الرسالة إلى صندوق أو أكثر؛ مثل `info@` إلى كل أعضاء الفريق.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف النطاق. |

**معاملات المسار**

```json
{
  "id": "3"
}
```

**مثال الاستجابة**

```json
[
  {
    "id": "7",
    "local": "info",
    "address": "info@example.ir",
    "targets": [
      "sales@example.ir",
      "support@example.ir"
    ]
  }
]
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 403 | `feature_disabled` | ميزة البريد (أو البريد المؤسسي `email.hosted`) غير مفعَّلة لحسابك. |
| 404 | `not_found` | لم يُعثر على النطاق أو أنه لا يخصك. |

</div>
</details>


<a id="email-add-alias"></a>
<details>
<summary><code>POST</code> <b>إضافة اسم مستعار</b> — <code>/email/domains/{id}/aliases</code></summary>

<div dir="rtl">

`POST /email/domains/{id}/aliases`

صلاحية المفتاح: `email.manage` · البيئة التجريبية: لا

ينشئ عنوانًا جديدًا تصل رسائله إلى صناديق الوجهة.

`local` هو الجزء الذي قبل `@`. عدد الأسماء المستعارة يحدده سقف الباقة. لكل اسم مستعار ۲۰ وجهة كحد أقصى.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف النطاق. |
| `local` | body | `string` | نعم | الجزء المحلي من العنوان (بحد أقصى ۶۴ محرفًا). |
| `targets` | body | `string[]` | نعم | عناوين الوجهة. |

**معاملات المسار**

```json
{
  "id": "3"
}
```

**مثال الطلب**

```json
{
  "local": "info",
  "targets": [
    "sales@example.ir"
  ]
}
```

**مثال الاستجابة**

```json
{
  "id": "7",
  "local": "info",
  "address": "info@example.ir",
  "targets": [
    "sales@example.ir",
    "support@example.ir"
  ]
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 403 | `feature_disabled` | ميزة البريد (أو البريد المؤسسي `email.hosted`) غير مفعَّلة لحسابك. |
| 404 | `not_found` | لم يُعثر على النطاق أو أنه لا يخصك. |
| 400 | `validation_error` | المدخلات غير صالحة؛ خطأ كل حقل وارد في `details`. |

</div>
</details>


<a id="email-update-alias"></a>
<details>
<summary><code>PATCH</code> <b>تعديل وجهات الاسم المستعار</b> — <code>/email/aliases/{id}</code></summary>

<div dir="rtl">

`PATCH /email/aliases/{id}`

صلاحية المفتاح: `email.manage` · البيئة التجريبية: لا

يستبدل قائمة وجهات اسم مستعار.

تحل القائمة الجديدة محل السابقة بالكامل.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف الاسم المستعار. |
| `targets` | body | `string[]` | نعم | عناوين الوجهة. |

**معاملات المسار**

```json
{
  "id": "7"
}
```

**مثال الطلب**

```json
{
  "targets": [
    "support@example.ir"
  ]
}
```

**مثال الاستجابة**

```json
{
  "id": "7",
  "local": "info",
  "address": "info@example.ir",
  "targets": [
    "sales@example.ir",
    "support@example.ir"
  ]
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 403 | `feature_disabled` | ميزة البريد (أو البريد المؤسسي `email.hosted`) غير مفعَّلة لحسابك. |
| 404 | `not_found` | لم يُعثر على الاسم المستعار أو أنه لا يخصك. |
| 400 | `validation_error` | المدخلات غير صالحة؛ خطأ كل حقل وارد في `details`. |

</div>
</details>


<a id="email-delete-alias"></a>
<details>
<summary><code>DELETE</code> <b>حذف الاسم المستعار</b> — <code>/email/aliases/{id}</code></summary>

<div dir="rtl">

`DELETE /email/aliases/{id}`

صلاحية المفتاح: `email.manage` · البيئة التجريبية: لا

يحذف الاسم المستعار.

تُرفض الرسائل اللاحقة إلى ذلك العنوان (إلا إذا كان Catch-all مفعَّلًا).

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف الاسم المستعار. |

**معاملات المسار**

```json
{
  "id": "7"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 403 | `feature_disabled` | ميزة البريد (أو البريد المؤسسي `email.hosted`) غير مفعَّلة لحسابك. |
| 404 | `not_found` | لم يُعثر على الاسم المستعار أو أنه لا يخصك. |

</div>
</details>


<a id="email-list-contacts"></a>
<details>
<summary><code>GET</code> <b>قائمة جهات الاتصال</b> — <code>/email/contacts</code></summary>

<div dir="rtl">

`GET /email/contacts`

صلاحية المفتاح: `email.read` · البيئة التجريبية: لا

جهات اتصال البريد مع البحث وتصفية المجموعات.

تُكمَل جهات الاتصال تلقائيًا عند كتابة الرسالة، ويُضاف المرسِلون المجهولون أيضًا بعد أول رسالة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `q` | query | `string` | لا | البحث في الاسم والعنوان. |
| `group` | query | `string` | لا | اسم المجموعة. |
| `blocked` | query | `boolean` | لا | المحظورون فقط. |

**معاملات الاستعلام**

```json
{
  "q": "علی"
}
```

**مثال الاستجابة**

```json
[
  {
    "id": "31",
    "email": "ali@example.com",
    "name": "علی رضایی",
    "company": "نمونه",
    "phone": "09120000000",
    "note": null,
    "groups": [
      "مشتری"
    ],
    "isBlocked": false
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


<a id="email-add-contact"></a>
<details>
<summary><code>POST</code> <b>إضافة جهات اتصال</b> — <code>/email/contacts</code></summary>

<div dir="rtl">

`POST /email/contacts`

صلاحية المفتاح: `email.manage` · البيئة التجريبية: لا

ينشئ جهة اتصال جديدة.

العنوان المكرر يعيد خطأ.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `email` | body | `string` | نعم | عنوان البريد الإلكتروني. |
| `name` | body | `string` | لا | الاسم. |
| `company` | body | `string` | لا | الشركة. |
| `phone` | body | `string` | لا | الهاتف. |
| `note` | body | `string` | لا | ملاحظة (بحد أقصى ۵۰۰ محرف). |
| `groups` | body | `string[]` | لا | المجموعات (بحد أقصى ۱۰). |
| `isBlocked` | body | `boolean` | لا | محظور؛ تذهب رسائل هذا المرسِل إلى البريد المزعج. |

**مثال الطلب**

```json
{
  "email": "ali@example.com",
  "name": "علی رضایی",
  "groups": [
    "مشتری"
  ]
}
```

**مثال الاستجابة**

```json
{
  "id": "31",
  "email": "ali@example.com",
  "name": "علی رضایی",
  "company": "نمونه",
  "phone": "09120000000",
  "note": null,
  "groups": [
    "مشتری"
  ],
  "isBlocked": false
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 400 | `validation_error` | المدخلات غير صالحة؛ خطأ كل حقل وارد في `details`. |

</div>
</details>


<a id="email-update-contact"></a>
<details>
<summary><code>PATCH</code> <b>تعديل جهة اتصال</b> — <code>/email/contacts/{id}</code></summary>

<div dir="rtl">

`PATCH /email/contacts/{id}`

صلاحية المفتاح: `email.manage` · البيئة التجريبية: لا

تتغير الحقول المرسلة فقط.

يتم حظر جهة الاتصال بـ `isBlocked: true`.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف جهة الاتصال. |
| `email` | body | `string` | لا | عنوان البريد الإلكتروني. |
| `name` | body | `string` | لا | الاسم. |
| `company` | body | `string` | لا | الشركة. |
| `phone` | body | `string` | لا | الهاتف. |
| `note` | body | `string` | لا | ملاحظة (بحد أقصى ۵۰۰ محرف). |
| `groups` | body | `string[]` | لا | المجموعات (بحد أقصى ۱۰). |
| `isBlocked` | body | `boolean` | لا | محظور؛ تذهب رسائل هذا المرسِل إلى البريد المزعج. |

**معاملات المسار**

```json
{
  "id": "31"
}
```

**مثال الطلب**

```json
{
  "isBlocked": true
}
```

**مثال الاستجابة**

```json
{
  "id": "31",
  "email": "ali@example.com",
  "name": "علی رضایی",
  "company": "نمونه",
  "phone": "09120000000",
  "note": null,
  "groups": [
    "مشتری"
  ],
  "isBlocked": true
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على جهة الاتصال أو أنها لا تخصك. |
| 400 | `validation_error` | المدخلات غير صالحة؛ خطأ كل حقل وارد في `details`. |

</div>
</details>


<a id="email-delete-contact"></a>
<details>
<summary><code>DELETE</code> <b>حذف جهة اتصال</b> — <code>/email/contacts/{id}</code></summary>

<div dir="rtl">

`DELETE /email/contacts/{id}`

صلاحية المفتاح: `email.manage` · البيئة التجريبية: لا

يحذف جهة الاتصال.

تبقى الرسائل السابقة دون تغيير.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف جهة الاتصال. |

**معاملات المسار**

```json
{
  "id": "31"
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


<a id="email-contacts-csv"></a>
<details>
<summary><code>GET</code> <b>تصدير جهات الاتصال بصيغة CSV</b> — <code>/email/contacts.csv</code></summary>

<div dir="rtl">

`GET /email/contacts.csv`

صلاحية المفتاح: `email.read` · البيئة التجريبية: لا

كل جهات الاتصال على شكل ملف CSV.

الاستجابة `text/csv` باسم `contacts.csv` وتُفتح بشكل صحيح في إكسل الفارسي (UTF-8).

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |

</div>
</details>


<a id="email-import-contacts-csv"></a>
<details>
<summary><code>POST</code> <b>استيراد جهات الاتصال من CSV</b> — <code>/email/contacts/import/csv</code></summary>

<div dir="rtl">

`POST /email/contacts/import/csv`

صلاحية المفتاح: `email.manage` · البيئة التجريبية: لا

يقرأ نص CSV ويضيف جهات الاتصال الجديدة.

الأعمدة `email` و`name` و`company` و`phone` و`groups` مدعومة، والعمود الأول هو العنوان. تُرفض الصفوف غير الصالحة أو المكررة وتُحصى في الاستجابة. الحد: ۱۰ طلبات في الدقيقة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `text` | body | `string` | نعم | محتوى ملف CSV. |

**مثال الطلب**

```json
{
  "text": "email,name\nali@example.com,علی\n"
}
```

**مثال الاستجابة**

```json
{
  "added": 1,
  "skipped": 0
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 400 | `validation_error` | المدخلات غير صالحة؛ خطأ كل حقل وارد في `details`. |
| 429 | `rate_limited` | تجاوزت حد عدد الطلبات؛ أعد المحاولة بعد بضع ثوانٍ. |

</div>
</details>


<a id="email-import-contacts-vcard"></a>
<details>
<summary><code>POST</code> <b>استيراد جهات الاتصال من vCard</b> — <code>/email/contacts/import/vcard</code></summary>

<div dir="rtl">

`POST /email/contacts/import/vcard`

صلاحية المفتاح: `email.manage` · البيئة التجريبية: لا

يقرأ ملف vCard (‎.vcf) ويضيف جهات الاتصال.

يمكن تقديم تصدير جهات اتصال الهاتف وGmail مباشرة. الحد: ۱۰ طلبات في الدقيقة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `text` | body | `string` | نعم | محتوى ملف vCard. |

**مثال الطلب**

```json
{
  "text": "BEGIN:VCARD\nVERSION:3.0\nFN:علی رضایی\nEMAIL:ali@example.com\nEND:VCARD"
}
```

**مثال الاستجابة**

```json
{
  "added": 1,
  "skipped": 0
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 400 | `validation_error` | المدخلات غير صالحة؛ خطأ كل حقل وارد في `details`. |
| 429 | `rate_limited` | تجاوزت حد عدد الطلبات؛ أعد المحاولة بعد بضع ثوانٍ. |

</div>
</details>


<a id="email-list-labels"></a>
<details>
<summary><code>GET</code> <b>قائمة التصنيفات</b> — <code>/email/labels</code></summary>

<div dir="rtl">

`GET /email/labels`

صلاحية المفتاح: `email.read` · البيئة التجريبية: لا

تصنيفاتك.

تُضاف إلى الرسائل عبر `POST /email/messages/actions` مع `action: label`.

**مثال الاستجابة**

```json
[
  {
    "id": "5",
    "name": "مالی",
    "color": "#FF3300"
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


<a id="email-add-label"></a>
<details>
<summary><code>POST</code> <b>إنشاء تصنيف</b> — <code>/email/labels</code></summary>

<div dir="rtl">

`POST /email/labels`

صلاحية المفتاح: `email.manage` · البيئة التجريبية: لا

تصنيف جديد.

`color` بصيغة `#RRGGBB`.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `name` | body | `string` | نعم | الاسم (بحد أقصى ۶۰ محرفًا). |
| `color` | body | `string` | لا | اللون مثل `#FF3300`. |

**مثال الطلب**

```json
{
  "name": "مالی",
  "color": "#FF3300"
}
```

**مثال الاستجابة**

```json
{
  "id": "5",
  "name": "مالی",
  "color": "#FF3300"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 400 | `validation_error` | المدخلات غير صالحة؛ خطأ كل حقل وارد في `details`. |

</div>
</details>


<a id="email-update-label"></a>
<details>
<summary><code>PATCH</code> <b>تعديل تصنيف</b> — <code>/email/labels/{id}</code></summary>

<div dir="rtl">

`PATCH /email/labels/{id}`

صلاحية المفتاح: `email.manage` · البيئة التجريبية: لا

اسم التصنيف أو لونه.

الاستجابة الناجحة `204`.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف التصنيف. |
| `name` | body | `string` | لا | الاسم. |
| `color` | body | `string` | لا | اللون. |

**معاملات المسار**

```json
{
  "id": "5"
}
```

**مثال الطلب**

```json
{
  "name": "حسابداری"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على التصنيف أو أنه لا يخصك. |
| 400 | `validation_error` | المدخلات غير صالحة؛ خطأ كل حقل وارد في `details`. |

</div>
</details>


<a id="email-delete-label"></a>
<details>
<summary><code>DELETE</code> <b>حذف تصنيف</b> — <code>/email/labels/{id}</code></summary>

<div dir="rtl">

`DELETE /email/labels/{id}`

صلاحية المفتاح: `email.manage` · البيئة التجريبية: لا

يزيل التصنيف من كل الرسائل.

لا تُحذف الرسائل نفسها.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف التصنيف. |

**معاملات المسار**

```json
{
  "id": "5"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على التصنيف أو أنه لا يخصك. |

</div>
</details>


<a id="email-list-rules"></a>
<details>
<summary><code>GET</code> <b>قائمة القواعد</b> — <code>/email/rules</code></summary>

<div dir="rtl">

`GET /email/rules`

صلاحية المفتاح: `email.read` · البيئة التجريبية: لا

قواعد المعالجة التلقائية للبريد الوارد.

تُطبَّق القواعد على البريد الوارد بترتيب `sort` حتى تصل إلى الإجراء `stop`.

**مثال الاستجابة**

```json
[
  {
    "id": "2",
    "name": "صورت‌حساب‌ها",
    "mailboxId": null,
    "matchAll": true,
    "conditions": [
      {
        "field": "from",
        "op": "contains",
        "value": "billing@"
      }
    ],
    "actions": [
      {
        "type": "label",
        "labelId": "5"
      },
      {
        "type": "markRead"
      }
    ],
    "sort": 0,
    "enabled": true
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


<a id="email-add-rule"></a>
<details>
<summary><code>POST</code> <b>إنشاء قاعدة</b> — <code>/email/rules</code></summary>

<div dir="rtl">

`POST /email/rules`

صلاحية المفتاح: `email.manage` · البيئة التجريبية: لا

قاعدة جديدة للرسائل الواردة.

مثال: كل رسالة يتضمن مرسِلها `billing@` تُعطى تصنيف «المالية» وتُعلَّم مقروءة. لا تتم إعادة التوجيه التلقائية إلا إلى العناوين الصالحة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `name` | body | `string` | نعم | اسم القاعدة. |
| `mailboxId` | body | `string \| null` | لا | صندوق واحد فقط؛ null تعني الكل. |
| `matchAll` | body | `boolean` | لا | true تعني كل الشروط (و)، وfalse تعني أيًّا منها (أو). الافتراضي true. |
| `conditions` | body | `object[]` | نعم | `{field, op, value?}`؛ field: from، to، subject، body، hasAttachment، category؛ op: contains، equals، startsWith، endsWith، not_contains، is_true (بحد أقصى ۱۰). |
| `actions` | body | `object[]` | نعم | إحدى: `{type:"move",folder}`، `{type:"label",labelId}`، `markRead`، `star`، `{type:"forward",to}`، `{type:"category",category}`، `stop` (بحد أقصى ۱۰). |
| `sort` | body | `number` | لا | ترتيب التنفيذ؛ الأصغر أولًا. |
| `enabled` | body | `boolean` | لا | مفعَّلة أو معطَّلة. |

**مثال الطلب**

```json
{
  "name": "صورت‌حساب‌ها",
  "matchAll": true,
  "conditions": [
    {
      "field": "from",
      "op": "contains",
      "value": "billing@"
    }
  ],
  "actions": [
    {
      "type": "label",
      "labelId": "5"
    },
    {
      "type": "markRead"
    }
  ]
}
```

**مثال الاستجابة**

```json
{
  "id": "2",
  "name": "صورت‌حساب‌ها",
  "mailboxId": null,
  "matchAll": true,
  "conditions": [
    {
      "field": "from",
      "op": "contains",
      "value": "billing@"
    }
  ],
  "actions": [
    {
      "type": "label",
      "labelId": "5"
    },
    {
      "type": "markRead"
    }
  ],
  "sort": 0,
  "enabled": true
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 400 | `validation_error` | المدخلات غير صالحة؛ خطأ كل حقل وارد في `details`. |

</div>
</details>


<a id="email-update-rule"></a>
<details>
<summary><code>PATCH</code> <b>تعديل قاعدة</b> — <code>/email/rules/{id}</code></summary>

<div dir="rtl">

`PATCH /email/rules/{id}`

صلاحية المفتاح: `email.manage` · البيئة التجريبية: لا

تتغير الحقول المرسلة فقط.

الاستجابة الناجحة `204`.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف القاعدة. |
| `name` | body | `string` | لا | اسم القاعدة. |
| `mailboxId` | body | `string \| null` | لا | صندوق واحد فقط؛ null تعني الكل. |
| `matchAll` | body | `boolean` | لا | true تعني كل الشروط (و)، وfalse تعني أيًّا منها (أو). الافتراضي true. |
| `conditions` | body | `object[]` | لا | `{field, op, value?}`؛ field: from، to، subject، body، hasAttachment، category؛ op: contains، equals، startsWith، endsWith، not_contains، is_true (بحد أقصى ۱۰). |
| `actions` | body | `object[]` | لا | إحدى: `{type:"move",folder}`، `{type:"label",labelId}`، `markRead`، `star`، `{type:"forward",to}`، `{type:"category",category}`، `stop` (بحد أقصى ۱۰). |
| `sort` | body | `number` | لا | ترتيب التنفيذ؛ الأصغر أولًا. |
| `enabled` | body | `boolean` | لا | مفعَّلة أو معطَّلة. |

**معاملات المسار**

```json
{
  "id": "2"
}
```

**مثال الطلب**

```json
{
  "enabled": false
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على القاعدة أو أنها لا تخصك. |
| 400 | `validation_error` | المدخلات غير صالحة؛ خطأ كل حقل وارد في `details`. |

</div>
</details>


<a id="email-delete-rule"></a>
<details>
<summary><code>DELETE</code> <b>حذف قاعدة</b> — <code>/email/rules/{id}</code></summary>

<div dir="rtl">

`DELETE /email/rules/{id}`

صلاحية المفتاح: `email.manage` · البيئة التجريبية: لا

يحذف القاعدة.

الرسائل المعالَجة سابقًا لا تتغير.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف القاعدة. |

**معاملات المسار**

```json
{
  "id": "2"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على القاعدة أو أنها لا تخصك. |

</div>
</details>


<a id="email-list-templates"></a>
<details>
<summary><code>GET</code> <b>قائمة القوالب</b> — <code>/email/templates</code></summary>

<div dir="rtl">

`GET /email/templates`

صلاحية المفتاح: `email.read` · البيئة التجريبية: لا

قوالب الإرسال المحفوظة.

تُستخدم عبر `template: {name, variables}` في `POST /email/send`.

**مثال الاستجابة**

```json
[
  {
    "id": "8",
    "name": "welcome",
    "subject": "خوش آمدید {{name}}",
    "html": "<p>سلام {{name}}</p>",
    "text": null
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


<a id="email-delete-template"></a>
<details>
<summary><code>DELETE</code> <b>حذف قالب</b> — <code>/email/templates/{id}</code></summary>

<div dir="rtl">

`DELETE /email/templates/{id}`

صلاحية المفتاح: `email.manage` · البيئة التجريبية: لا

يحذف القالب.

الإرسالات التي تشير إلى هذا الاسم بعد الحذف تحصل على الخطأ `template_not_found`.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف القالب. |

**معاملات المسار**

```json
{
  "id": "8"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على القالب أو أنه لا يخصك. |

</div>
</details>


<a id="email-list-suppressions"></a>
<details>
<summary><code>GET</code> <b>قائمة المنع</b> — <code>/email/suppressions</code></summary>

<div dir="rtl">

`GET /email/suppressions`

صلاحية المفتاح: `email.read` · البيئة التجريبية: لا

العناوين التي لا يُرسل إليها.

تُضاف العناوين تلقائيًا بعد ارتداد دائم (bounce) أو شكوى أو إلغاء اشتراك (`reason`)، وتُضاف يدويًا أيضًا عبر `POST /email/suppressions` (`manual`). تعاد آخر ۵۰۰ مدخلة كحد أقصى. تُحذف هذه العناوين من المستلمين عند الإرسال.

**مثال الاستجابة**

```json
[
  {
    "id": "40",
    "address": "old@example.com",
    "reason": "bounce",
    "createdAt": "2026-10-02T09:00:00.000Z"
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


<a id="email-remove-suppression"></a>
<details>
<summary><code>DELETE</code> <b>الإخراج من قائمة المنع</b> — <code>/email/suppressions</code></summary>

<div dir="rtl">

`DELETE /email/suppressions`

صلاحية المفتاح: `email.manage` · البيئة التجريبية: لا

يسمح بالإرسال إلى عنوان من جديد.

افعل ذلك فقط عندما تتأكد من حل مشكلة العنوان؛ فالإرسال المتكرر إلى عنوان مرتد يخفض سمعة نطاقك.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `address` | query | `string` | نعم | عنوان البريد الإلكتروني. |

**معاملات الاستعلام**

```json
{
  "address": "old@example.com"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |

</div>
</details>


<a id="email-list-otp-relays"></a>
<details>
<summary><code>GET</code> <b>قائمة إعادة إرسال رموز التحقق</b> — <code>/email/otp-relays</code></summary>

<div dir="rtl">

`GET /email/otp-relays`

صلاحية المفتاح: `email.read` · البيئة التجريبية: لا

قواعد ترسل رمز التحقق الواصل إلى البريد إلى SMS أو «بله» (Bale) أو تيليجرام.

يجب تأكيد الوجهة برمز (`verified`) حتى لا يذهب رمز شخص ما إلى أرقام غيره.

**مثال الاستجابة**

```json
[
  {
    "id": "3",
    "channel": "sms",
    "target": "09120000000",
    "mailbox": "login@example.ir",
    "senderContains": "github",
    "label": "کد گیت‌هاب",
    "enabled": true,
    "verified": true,
    "sentTotal": 12,
    "lastSentAt": "2026-10-23T18:00:00.000Z",
    "lastError": null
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


<a id="email-add-otp-relay"></a>
<details>
<summary><code>POST</code> <b>إنشاء إعادة إرسال لرمز التحقق</b> — <code>/email/otp-relays</code></summary>

<div dir="rtl">

`POST /email/otp-relays`

صلاحية المفتاح: `email.manage` · البيئة التجريبية: لا

يرسل رمز OTP المكتشَف في الصندوق تلقائيًا إلى الوجهة التي تختارها.

بعد الإنشاء يُرسل رمز من ۶ أرقام إلى الوجهة؛ أكّده عبر `POST /email/otp-relays/{id}/verify`. يحدد `mailbox` و`senderContains` نطاق إعادة الإرسال. `channel` إحدى القيم `sms` أو `bale` أو `telegram`.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `channel` | body | `string` | نعم | قناة الوجهة. |
| `target` | body | `string` | نعم | رقم الجوال أو معرّف المحادثة. |
| `mailbox` | body | `string` | لا | هذا الصندوق فقط. |
| `senderContains` | body | `string` | لا | المرسِل الذي يتضمن عنوانه هذا النص فقط. |
| `label` | body | `string` | لا | تسمية العرض. |

**مثال الطلب**

```json
{
  "channel": "sms",
  "target": "09120000000",
  "senderContains": "github"
}
```

**مثال الاستجابة**

```json
{
  "id": "3",
  "channel": "sms",
  "target": "09120000000",
  "mailbox": "login@example.ir",
  "senderContains": "github",
  "label": "کد گیت‌هاب",
  "enabled": false,
  "verified": false,
  "sentTotal": 12,
  "lastSentAt": "2026-10-23T18:00:00.000Z",
  "lastError": null
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 400 | `validation_error` | المدخلات غير صالحة؛ خطأ كل حقل وارد في `details`. |

</div>
</details>


<a id="email-verify-otp-relay"></a>
<details>
<summary><code>POST</code> <b>تأكيد وجهة إعادة الإرسال</b> — <code>/email/otp-relays/{id}/verify</code></summary>

<div dir="rtl">

`POST /email/otp-relays/{id}/verify`

صلاحية المفتاح: `email.manage` · البيئة التجريبية: لا

يؤكد الرمز المكوّن من ۶ أرقام الواصل إلى الوجهة.

الحد: ۱۰ طلبات في الدقيقة. الاستجابة الناجحة `204`.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف إعادة الإرسال. |
| `code` | body | `string` | نعم | الرمز المكوّن من ۶ أرقام. |

**معاملات المسار**

```json
{
  "id": "3"
}
```

**مثال الطلب**

```json
{
  "code": "482913"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على إعادة الإرسال أو أنها لا تخصك. |
| 400 | `validation_error` | المدخلات غير صالحة؛ خطأ كل حقل وارد في `details`. |
| 429 | `rate_limited` | تجاوزت حد عدد الطلبات؛ أعد المحاولة بعد بضع ثوانٍ. |

</div>
</details>


<a id="email-resend-otp-relay"></a>
<details>
<summary><code>POST</code> <b>إعادة إرسال رمز تأكيد الوجهة</b> — <code>/email/otp-relays/{id}/resend</code></summary>

<div dir="rtl">

`POST /email/otp-relays/{id}/resend`

صلاحية المفتاح: `email.manage` · البيئة التجريبية: لا

يرسل رمز تأكيد الوجهة مرة أخرى.

الحد: ۵ طلبات في الدقيقة. الاستجابة الناجحة `204`.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف إعادة الإرسال. |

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
| 404 | `not_found` | لم يُعثر على إعادة الإرسال أو أنها لا تخصك. |
| 429 | `rate_limited` | تجاوزت حد عدد الطلبات؛ أعد المحاولة بعد بضع ثوانٍ. |

</div>
</details>


<a id="email-test-otp-relay"></a>
<details>
<summary><code>POST</code> <b>إرسال تجريبي</b> — <code>/email/otp-relays/{id}/test</code></summary>

<div dir="rtl">

`POST /email/otp-relays/{id}/test`

صلاحية المفتاح: `email.manage` · البيئة التجريبية: لا

يرسل رمزًا نموذجيًا إلى الوجهة لتجرب المسار.

للوجهة المؤكَّدة فقط. إذا فشل الإرسال إلى الوجهة يعود `ok: false` ونص الخطأ في `error`. الحد: ۵ طلبات في الدقيقة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف إعادة الإرسال. |

**معاملات المسار**

```json
{
  "id": "3"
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
| 404 | `not_found` | لم يُعثر على إعادة الإرسال أو أنها لا تخصك. |
| 429 | `rate_limited` | تجاوزت حد عدد الطلبات؛ أعد المحاولة بعد بضع ثوانٍ. |

</div>
</details>


<a id="email-toggle-otp-relay"></a>
<details>
<summary><code>PATCH</code> <b>تشغيل إعادة الإرسال أو إيقافها</b> — <code>/email/otp-relays/{id}</code></summary>

<div dir="rtl">

`PATCH /email/otp-relays/{id}`

صلاحية المفتاح: `email.manage` · البيئة التجريبية: لا

يفعّل إعادة الإرسال أو يعطلها دون حذفها.

الاستجابة الناجحة `204`.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف إعادة الإرسال. |
| `enabled` | body | `boolean` | نعم | مفعَّلة أو معطَّلة. |

**معاملات المسار**

```json
{
  "id": "3"
}
```

**مثال الطلب**

```json
{
  "enabled": false
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |
| 404 | `not_found` | لم يُعثر على إعادة الإرسال أو أنها لا تخصك. |

</div>
</details>


<a id="email-delete-otp-relay"></a>
<details>
<summary><code>DELETE</code> <b>حذف إعادة الإرسال</b> — <code>/email/otp-relays/{id}</code></summary>

<div dir="rtl">

`DELETE /email/otp-relays/{id}`

صلاحية المفتاح: `email.manage` · البيئة التجريبية: لا

يحذف إعادة الإرسال.

الاستجابة الناجحة `204`.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `id` | path | `string` | نعم | معرّف إعادة الإرسال. |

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
| 404 | `not_found` | لم يُعثر على إعادة الإرسال أو أنها لا تخصك. |

</div>
</details>


<a id="email-sender-icon"></a>
<details>
<summary><code>GET</code> <b>أيقونة المرسِل</b> — <code>/email/sender-icon/{domain}</code></summary>

<div dir="rtl">

`GET /email/sender-icon/{domain}`

صلاحية المفتاح: `email.read` · البيئة التجريبية: لا

صورة رمز نطاق المرسِل لعرضها في صندوق البريد.

الاستجابة صورة ثنائية (لا JSON)، وللنطاقات التي لا أيقونة لها يعود رمز افتراضي. الحد ۳۰۰ طلب في الدقيقة.

**المعاملات**

| المعامل | الموضع | النوع | إلزامي | الوصف |
|---|---|---|---|---|
| `domain` | path | `string` | نعم | النطاق، مثل `example.com`. |

**معاملات المسار**

```json
{
  "domain": "example.com"
}
```

**الأخطاء**

| HTTP | الرمز | الوصف |
|---|---|---|
| 401 | `unauthorized` | مفتاح API غير صالح أو منتهي الصلاحية. |
| 403 | `insufficient_scope` | مفتاح API لا يملك نطاق الصلاحية المطلوب. |

</div>
</details>
