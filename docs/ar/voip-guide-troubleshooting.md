# دليل VoIP: استكشاف أخطاء المكالمات وإصلاحها

[← جميع الفئات](README.md) · [فارسی](../fa/voip-guide-troubleshooting.md) · [English](../en/voip-guide-troubleshooting.md) · **العربية** · [Türkçe](../tr/voip-guide-troubleshooting.md) · [Русский](../ru/voip-guide-troubleshooting.md)

<div dir="rtl">

انقر على أي عنصر لفتحه.

</div>

<a id="voip-guide-ts-agent"></a>
<details>
<summary>📘 <b>الوكيل لا يصبح متصلًا أو يعطي الخطأ 404</b></summary>

<div dir="rtl">

إذا لم يظهر الوكيل «متصلًا» في اللوحة بعد التثبيت، أو انتهى التثبيت بخطأ، فالسبب في الغالب أحد ما يلي.

## الخطوات

1. الخطأ «HTTP 404 … /v1/api/v1/agent/hello» يعني أن عنوان --api منتهٍ بـ /v1. أعد تشغيل أمر التثبيت بعنوان الجذر (https://api.irnoti.com).
2. الخطأ 401/403 يعني أن الرمز خاطئ أو مُبطَل؛ من «الإدارة ← VoIP» اضغط «رمز جديد» ونفّذ الأمر الجديد.
3. إذا لم تعمل الخدمة: اطّلع على systemctl status irnoti-asterisk و journalctl -u irnoti-asterisk -n 50 --no-pager.
4. إذا كان الوكيل متصلًا لكن دون «ARI متصل»: يجب أن يعرض asterisk -rx "ari show users" المستخدم irnoti، وأن يعرض asterisk -rx "ari show apps" التطبيق irnoti. وإذا لم يظهرا فأعد تشغيل التثبيت.
5. يجب أن يكون لدى الخادم وصول صادر إلى api.irnoti.com على المنفذ 443: يجب أن يستجيب curl -sS https://api.irnoti.com/.

## ملاحظات

- لا حاجة إلى فتح منفذ وارد على الخادم؛ يكفي اتصال HTTPS الصادر.

</div>
</details>


<a id="voip-guide-ts-busy"></a>
<details>
<summary>📘 <b>تسمع نغمة المشغول بعد الاتصال</b></summary>

<div dir="rtl">

نغمة المشغول تعني أن المكالمة انقطعت في مكان ما بعد وصولها إلى المقسم. أول ما عليك فعله هو معرفة أين ذهبت المكالمة.

## الخطوات

1. بعد المكالمة نفّذ هذا الأمر: grep -n "irnoti-inbound\|from-pstn-legacy\|invalid extension" /var/log/asterisk/full | tail -10 | cut -c1-200.
2. إذا رأيت Stasis(irnoti,inbound,…) يليه مباشرة Goto(from-pstn-legacy…) وinvalid extension: فالمكالمة وصلت إلى IRNoti لكنه لم يقبلها. تحقق من الرقم في «بيع خطوط وأرقام VoIP»: الحالة «مُباع»، وله مالك، وتاريخ انتهائه في المستقبل، وفي «أرقامي» المسار مفعّل ومحفوظ.
3. إذا لم يوجد أي سطر فيه irnoti-inbound: فالمكالمة لم تصل إلى IRNoti أصلًا. تحقق من Inbound Route في Issabel ووجهته (الخطوة ۲) ومن أنك ضغطت Apply Config.
4. إذا ذهب Dial(...) إلى الـ Trunk وعاد 486 Busy أو 480: فالمشكلة في الخط الصادر؛ تحقق من الرصيد ومن أن الخط مسموح له.
5. في إعدادات الوكيل، يجب أن يكون «السياق الافتراضي للرقم دون مسار» سياقًا موجودًا فعلًا على الخادم أو يبقى فارغًا؛ فإذا وضعت اسمًا غير موجود، فستحصل المكالمات دون مسار دائمًا على نغمة المشغول.

## ملاحظات

- لرؤية المسار الكامل لمكالمة: اترك asterisk -rvvv مفتوحًا واتصل في الوقت نفسه؛ تُطبع كل تعليمة من مخطط الاتصال في لحظتها.

## فحص سريع

```
asterisk -rx "ari show apps"
asterisk -rx "dialplan show irnoti-inbound"
grep -n "irnoti-inbound" /etc/asterisk/extensions_additional.conf
```

</div>
</details>


<a id="voip-guide-ts-nodial"></a>
<details>
<summary>📘 <b>المكالمة تصل إلى IRNoti لكن هاتف الوجهة لا يرن</b></summary>

<div dir="rtl">

أي أن الوارد سليم والمشكلة في الاتصال الصادر.

## الخطوات

1. ابحث في السجل عن هذا السطر: grep -n "ari/channels?endpoint" /var/log/asterisk/full | tail -2. يجب أن تكون قيمة endpoint هي نفسها التي حفظتها في إعدادات الوكيل.
2. إذا كنت ما زلت ترى PJSIP/…@trunk بينما المقسم لا يحتوي على PJSIP: غيّر قناة الاتصال في إعدادات الوكيل واحفظ، وانتظر دقيقة (الخطوة ۴).
3. إذا رأيت Local/…@from-internal: فإن grep -E "Dial\(|DIALSTATUS|Got SIP response" على سجل تلك المكالمة يبيّن رد الـ Trunk.
4. 486 Busy أو 403 Forbidden أو 402 Payment Required تعني أن المشغّل لم يقبل الخط الصادر؛ تحقق من الرصيد، ومن السماح بالمكالمات الصادرة، ومن Route CID.
5. في المكالمة ثنائية الطرف من اللوحة، إذا رن هاتفك دون الوجهة ورأيت في السجل DIALSTATUS=CHANUNAVAIL، فغالبًا الخط الصادر أحادي القناة (أخذ هاتفك القناة الأولى والثانية غير متاحة)، أو أن مخطط اتصال الوكيل ما زال يحمل القناة القديمة: يجب أن يعرض asterisk -rx "dialplan show irnoti-outbound" القيمة Dial(Local/${EXTEN}@from-internal,60). للخط أحادي القناة اجعل السعة 1 في إعدادات الوكيل حتى تُعطَّل المكالمة ثنائية الطرف.
6. إذا ذهب Dial إلى الـ Trunk وشُغِّلت رسالة المشغّل «المشترك غير متاح»: فهاتف الوجهة مطفأ أو خارج التغطية أو محوَّل. جرّب جوالًا آخر.

## ملاحظات

- إذا كان خط واحد فقط من خطوطك مسموحًا له بالمكالمات الصادرة، فضع ذلك الـ Trunk أولًا في Outbound Route واضبط Route CID على رقم ذلك الخط.

## نتيجة اتصال مكالمة

```
grep -n "Called SIP\|DIALSTATUS\|Got SIP response\|is ringing\|is busy" /var/log/asterisk/full | tail -10 | cut -c1-200
```

</div>
</details>


<a id="voip-guide-ts-time"></a>
<details>
<summary>📘 <b>ساعة الخادم والأمان بعد الإعداد</b></summary>

<div dir="rtl">

ضبط ساعة الخادم بشكل صحيح ضروري لقراءة السجلات ومطابقتها مع التقارير. وبعد الإعداد يجب أيضًا تنفيذ بعض الإجراءات الأمنية.

## الخطوات

1. اضبط الساعة على طهران: timedatectl set-timezone Asia/Tehran وفعّل المزامنة التلقائية: timedatectl set-ntp true (وإذا أعطى خطأً: yum install -y chrony && systemctl enable --now chronyd).
2. لكي يقرأ Asterisk الساعة الجديدة، أعد تشغيله عندما لا تكون هناك مكالمة نشطة: asterisk -rx "core restart when convenient". إعادة التشغيل تقطع المكالمات الجارية.
3. إذا كنت قد عرضت كلمة مرور تسجيل الخطوط في أي مكان (محادثة، تذكرة، صورة)، فغيّرها من لوحة المشغّل، وضع الكلمة الجديدة في قسم Trunks في Issabel أيضًا واضغط Apply Config.
4. إذا تسرّب رمز الوكيل أو عُرض، فغيّره من «الإدارة ← VoIP» عبر «رمز جديد» ونفّذ أمر التثبيت الجديد على الخادم.
5. بعد انتهاء الاختبار، أرجع الوجهات التجريبية إلى حالتها الأولى (مثلًا إذا كان الرقم يذهب سابقًا إلى IVR، فأرجع وجهته في Issabel).

## ملاحظات

- تُخزَّن التواريخ في قاعدة بيانات IRNoti بتوقيت UTC وتُعرض في اللوحة بالتقويم الشمسي (الهجري الشمسي)؛ لذا لا تؤثر ساعة خادم المقسم إلا على سجلات ذلك الخادم.

## أوامر الساعة

```
timedatectl
timedatectl set-timezone Asia/Tehran
timedatectl set-ntp true
date
```

</div>
</details>


<a id="voip-guide-ts-webphone"></a>
<details>
<summary>📘 <b>هاتف اللوحة لا يتصل أو لا يوجد صوت</b></summary>

<div dir="rtl">

الحالة «فاشل» أو غياب الصوت سببهما في الغالب إعداد المقسم. تقدّم بحسب العَرَض.

**المسار في لوحة التحكم:** «الهاتف البرمجي» (`/panel/voip/softphone`)

## الخطوات

1. الحالة «فاشل» وخطأ WebSocket في وحدة تحكم المتصفح: sipWsUrl خاطئ، أو المنفذ أو الوكيل مغلق، أو الشهادة غير صالحة لذلك النطاق. شهادة Origin الخاصة بـ CDN ليست موثوقة لدى المتصفح مباشرة؛ أنهِ TLS على CDN (خطوة CDN).
2. يعطي module load res_pjsip_transport_websocket.so الرسالة «Unable to load»: ما زال chan_sip محمَّلًا؛ بعد noload يجب إعادة تشغيل Asterisk ‏(restart)، ولا يكفي reload.
3. يعرض odbc show لـ irnoti-pjsip القيمتين «Number of active connections: 0» و«Last fail connection attempt»: مشغّل MySQL ODBC الإصدار ۵ له مكتبته الخاصة، ودون Socket= يبحث عن /tmp/mysql.sock. اعرف مسار المقبس (socket) بـ SELECT @@socket، وضع السطر Socket=المسار تحت [irnoti-pjsip] في /etc/odbc.ini (السكربت الجديد يكتبه بنفسه) ونفّذ asterisk -rx "module reload res_odbc.so"؛ وإن لم ينجح، فراجع Database= والمستخدم وكلمة المرور في res_odbc.conf و/var/log/asterisk/full.
4. التسجيل لا يتم (۴۰۱ أو ۴۰۳): اضغط «كلمة مرور جديدة» وأعد الاتصال؛ وفي المقسم راجع pjsip list endpoints وodbc show.
5. إنشاء الحساب يعطي خطأً (softphone_unavailable أو ۵۰۲): sipDomain وsipWsUrl غير موجودين في إعداد خادم VoIP، أو الوكيل/ARI غير متاح، أو مستخدم ARI للقراءة فقط.
6. في السجل «Unknown column» أو خطأ ps_endpoints: جداول ps_* لم تُنشأ باستخدام migration الرسمية لذلك الإصدار من Asterisk.
7. يتم التسجيل لكن لا يوجد أي صوت (تظهر في اللوحة الرسالة «لم يُفتح مسار الصوت»): لا يمر الصوت عبر CDN بل يذهب مباشرة إلى عنوان IP العام للمقسم. على الموجّه (مثلًا MikroTik: ‏IP ← Firewall ← NAT، ‏chain=dstnat) وجّه النطاق من rtpstart إلى rtpend (الافتراضي 10000-20000) ببروتوكول udp (لا tcp) من عنوان IP العام إلى عنوان IP الداخلي للمقسم؛ ويطبع السكربت هذه القاعدة نفسها في نهايته. إذا كان للموجّه عدة عناوين IP عامة، فيجب أن يخرج صوت المقسم من العنوان نفسه أيضًا (قاعدة srcnat لـ udp على نطاق RTP نفسه مع to-addresses=IP-العام، فوق قاعدة masquerade)، وإلا فإن NAT المتصفح يتجاهل الحزم القادمة من عنوان آخر، فيصل صوتك فقط إلى الطرف الآخر؛ وتظهر في اللوحة الرسالة «لا يصل أي صوت من المقسم». أما الجدار الناري للمقسم نفسه فيفتحه السكربت. ويجب أن يكون في rtp.conf: ‏icesupport=yes و[ice_host_candidates] بالصيغة «IP-الداخلي => IP-العام» (يكتبه السكربت بالخيار --public-ip أو بالكشف التلقائي).
8. المتصفح لا يطلب الميكروفون أو تظهر «لم يُمنح إذن الميكروفون»: يجب أن تكون الصفحة عبر HTTPS، وألا يكون إذن الميكروفون للموقع محظورًا، وأن يكون هناك ميكروفون (أو سماعة رأس) موصول ومفعّل في Windows (تعرض JsSIP كل خطأ في الميكروفون بهذه الرسالة نفسها). في Console المتصفح: navigator.mediaDevices.getUserMedia({audio:true}).catch(e=>console.log(e.name)).
9. المكالمة تعطي الخطأ «SIP Failure Code» أو ۵۰۰ ويوجد في السجل «Unable to retrieve PJSIP transport transport-wss»: ‏sipTransport للخادم ليس على transport-ws، أو أن مستخدم ARI/الوكيل أنشأ الحساب قبل الإعداد؛ صحّح sipTransport واضغط «كلمة مرور جديدة».
10. في السجل «Session timer minimum expires time must be 90» أو «Incompatible SDP»: يقرأ Asterisk أعداد ps_endpoints على أنها 0 (مشغّل ODBC). يختبر السكربت ذلك ويصلحه تلقائيًا: أعد تشغيله.
11. المكالمة الصادرة تعطي «No channel type registered for SIP»: أُوقف chan_sip بـ noload؛ أعد تشغيل السكربت ليعود.
12. طارت الإعدادات بعد Apply Config في FreePBX/Issabel: انقل الكتل إلى ملفات *_custom.conf (مثل http_custom.conf وpjsip_custom.conf).

## ملاحظات

- لكل تغيير يجريه السكربت نسخة احتياطية: /var/lib/irnoti-asterisk/pjsip-backup/. اطّلع على الحالة الحالية بـ --check.

## فحص سريع

```
asterisk -rx "module show like pjsip_transport_websocket"
asterisk -rx "pjsip show transports"
asterisk -rx "pjsip list endpoints"
asterisk -rx "odbc show"
asterisk -rx "http show status"
```

</div>
</details>
