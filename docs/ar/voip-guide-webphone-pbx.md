# دليل VoIP: الهاتف البرمجي على مقسمك الخاص (PJSIP / WebRTC)

[← جميع الفئات](README.md) · [فارسی](../fa/voip-guide-webphone-pbx.md) · [English](../en/voip-guide-webphone-pbx.md) · **العربية** · [Türkçe](../tr/voip-guide-webphone-pbx.md) · [Русский](../ru/voip-guide-webphone-pbx.md)

<div dir="rtl">

انقر على أي عنصر لفتحه.

</div>

<a id="voip-guide-wp-overview"></a>
<details>
<summary>📘 <b>كيف يعمل الهاتف البرمجي وماذا يتطلب</b></summary>

<div dir="rtl">

يُسجِّل الهاتف المدمج في اللوحة نفسه على PJSIP في المقسم عبر WebSocket آمن (WSS). تنشئ المنصة حسابات المتصفح عبر ARI وتُخزَّن في قاعدة بيانات PJSIP ‏(realtime). إذا كان مقسمك على IRNoti فهذا الجزء جاهز؛ أما إذا ربطت مقسم Asterisk الخاص بك، فيلزم ضبط بعض الأمور عليه، وهو ما ينفّذه السكربت الجاهز.

**المسار في لوحة التحكم:** «الهاتف البرمجي» (`/panel/voip/softphone`)

## الخطوات

1. Asterisk الإصدار ۱۶ أو أحدث مع تفعيل PJSIP (توضّحه الخطوة التالية).
2. يجب ألا يكون chan_sip محمَّلًا: في Asterisk 16، لا تعمل وحدة WebSocket الخاصة بـ PJSIP ما دام chan_sip محمَّلًا.
3. إنهاء TLS في نقطة واحدة: إما على CDN/وكيل (دون شهادة على المقسم) أو على Asterisk نفسه بشهادة صالحة.
4. MySQL/MariaDB مع مشغّل ODBC، لجداول ps_endpoints وps_auths وps_aors.
5. فتح نطاق RTP ‏(UDP) على عنوان IP العام للمقسم: لا يمر الصوت عبر CDN أبدًا.

## ملاحظات

- إذا كانت لديك على هذا المقسم تحويلات SIP قديمة (chan_sip)، فإن إيقاف chan_sip يقطعها؛ نفّذ ذلك على خادم اختبار أو خصّص لـ IRNoti مقسم Asterisk منفصلًا.
- المكالمات الصادرة من المنصة (قناة الاتصال مثل Local/{number}@from-internal) منفصلة ولا تتغير؛ فالهاتف البرمجي لا يحتاج إلى PJSIP إلا لتسجيل المتصفح.

</div>
</details>


<a id="voip-guide-wp-check"></a>
<details>
<summary>📘 <b>الخطوة ۱: قيّم حالة المقسم</b></summary>

<div dir="rtl">

قبل أي تغيير، اعرف ما يتوفر في مقسمك. جميع الأوامر للقراءة فقط ولا تغيّر شيئًا. والسكربت الجاهز ينفّذ الفحوص نفسها بالخيار --check.

## الخطوات

1. الإصدار: asterisk -rx "core show version" (۱۶ أو أحدث).
2. وحدة WebSocket الخاصة بـ PJSIP: يجب أن تكون res_pjsip_transport_websocket.so في حالة Running. وإن كانت Not Running فانظر الخطوة التالية.
3. chan_sip: إذا كانت Running فهي السبب الرئيسي.
4. ODBC وSRTP: يجب أن تكون res_odbc.so وres_config_odbc.so وres_srtp.so في حالة Running.
5. وسائل النقل (transports): ‏pjsip show transports؛ ظهور «No objects found» يعني أن transport-ws أو transport-wss لم يُعرَّف بعد.
6. منافذ HTTP: يبيّن http show status العنوان الذي يستمع عليه خادما HTTP وHTTPS (مهم للأمان، انظر خطوة الوكيل).

## ملاحظات

- إذا أعطى module load res_pjsip_transport_websocket.so الخطأ «Unable to load»، فإن ظهور السطرين «Registered SIP service WebSocket Transport Module» ثم مباشرة «Unregistered SIP service WebSocket Transport Module» في /var/log/asterisk/full يعني ذلك التعارض مع chan_sip.
- ضع أسطر الإعدادات (مثل tlsenable=yes أو [transport-wss]) داخل الملف لا في الطرفية؛ ففي الطرفية تصبح مجرد متغيرات صدفة (shell) ولا يتغير أي ملف.

## أوامر الفحص

```
asterisk -rx "core show version"
asterisk -rx "module show like pjsip_transport_websocket"
asterisk -rx "module show like chan_sip"
asterisk -rx "module show like odbc"
asterisk -rx "module show like srtp"
asterisk -rx "pjsip show transports"
asterisk -rx "http show status"
asterisk -rx "module load res_pjsip_transport_websocket.so"; tail -20 /var/log/asterisk/full
```

</div>
</details>


<a id="voip-guide-wp-chansip"></a>
<details>
<summary>📘 <b>الخطوة ۲: تعارض chan_sip ‏(Asterisk 16) — تلقائي</b></summary>

<div dir="rtl">

تسجّل chan_sip لنفسها بروتوكول WebSocket المسمى sip فتعطّل وحدة WebSocket الخاصة بـ PJSIP. ولا حاجة إلى إيقاف chan_sip: يكتفي السكربت بوضع websocket_enabled=no لـ chan_sip (في sip_general_custom.conf أو في قسم [general] من الملف sip.conf)؛ وتبقى تحويلات chan_sip وخطوطها سليمة. في Asterisk ۲۰ فما فوق أُزيلت chan_sip ولا توجد هذه المشكلة.

## الخطوات

1. ينفّذ السكربت هذه الخطوة بنفسه؛ ولا يلزم سوى restart واحد (ينفّذه السكربت، ولا يكفي reload).
2. إذا كنت قد أضفت سابقًا السطر noload => chan_sip.so باستخدام --disable-chan-sip، فإن إعادة تشغيل السكربت تزيله لتعود خطوط chan_sip وتحويلاته (العلامة: «No channel type registered for SIP» في السجل).
3. يدويًا (دون السكربت): ضع السطر websocket_enabled=no تحت [general] في sip_general_custom.conf وأعد تشغيل Asterisk ‏(restart).

## ملاحظات

- --disable-chan-sip ‏(noload) هو الملاذ الأخير فقط، ويعطّل كل تحويلات chan_sip وخطوطها؛ لا تستخدمه على مقسم فيه SIP Trunk.
- لا تأثير لـ websocket_enabled دون restart.

</div>
</details>


<a id="voip-guide-wp-script"></a>
<details>
<summary>📘 <b>الخطوة ۳: تشغيل سكربت التجهيز</b></summary>

<div dir="rtl">

السكربت pjsip-webrtc-setup.sh موجود في مستودع الوكيل (irnoti/asterisk-agent) ويُشغَّل على المقسم نفسه. دون أي خيارات ينجز العمل كاملًا: يفترض أن TLS على CDN، ويكتشف عنوان IP العام (خلف NAT)، ويكتب وكيل /ws في Apache، ويُبقي chan_sip سليمة، ويختبر مشكلة قراءة الأعداد من قاعدة البيانات ويصلحها، ويفتح نطاق RTP في الجدار الناري للمقسم نفسه، ويعيد تشغيل Asterisk. كل تغيير يقع في كتلة مُعلَّمة، وله نسخة احتياطية، وإعادة التشغيل آمنة.

## الخطوات

1. نزّل السكربت على المقسم.
2. أولًا اطّلع على الحالة فقط: --check (لا يتغير شيء).
3. ثم --dry-run: يطبع جميع التغييرات ولا يغيّر شيئًا.
4. ليست لديك شهادة أو TLS على CDN؟ لا تستخدم أي خيار. مرّر --cert و--key فقط عندما يُنهي Asterisk نفسه اتصال TLS.
5. تُفحص المتطلبات المسبقة (ODBC وmysql وpython3) قبل أي تغيير؛ وإذا غابت يتوقف السكربت دون تغيير أي ملف.
6. يُقيَّد HTTP في Asterisk تلقائيًا على 127.0.0.1 حتى لا يكون /ari متاحًا على الشبكة.
7. التنفيذ الفعلي (يعيد تشغيل Asterisk افتراضيًا وتنقطع المكالمات الجارية؛ لمنع ذلك استخدم --no-restart).
8. اقرأ قسم «Needs your attention» في المخرجات: كل إعداد كنت قد ضبطته يدويًا من قبل يبقى دون مساس ويُبلَّغ عنه هنا.

## ملاحظات

- ما الذي يغيّره: sip_general_custom.conf ‏(websocket_enabled=no)، وhttp_custom.conf، و/etc/httpd/conf.d/irnoti-ws.conf (وكيل لـ /ws فقط)، وpjsip_irnoti_ws.conf أو pjsip_irnoti_wss.conf مع include في pjsip_custom.conf (أو pjsip.conf)، وrtp.conf ‏(icesupport و[ice_host_candidates] بعنوان IP العام)، والجدار الناري للمقسم نفسه لنطاق RTP، وقاعدة بيانات ومستخدم منفصلان (irnoti_pjsip) مع جداول ps_*، و/etc/odbc.ini وres_odbc.conf، وsorcery.conf وextconfig.conf. ومع --disable-chan-sip: ‏modules.conf.
- المتطلبات المسبقة: مشغّل MySQL ODBC، وعميل mysql، والوصول إلى raw.githubusercontent.com لملف الجداول، وكلمة مرور root لقاعدة البيانات (في Issabel تُقرأ من /etc/issabel.conf، وإلا فـ --mysql-root-pass). وفقط للإصدارات التي ليس لها ملف جاهز، يعود السكربت مع --no-prebuilt-schema أو تلقائيًا إلى migrations الخاصة بـ Asterisk التي تتطلب python3 (مع venv وpip) والوصول إلى downloads.asterisk.org؛ ويجهّزها أيضًا قبل تغيير أي ملف.
- إذا لم يكن لإصدار Asterisk لديك ملف جاهز واضطررت إلى تثبيت python3 على CentOS 7 عبر yum: فإن mirrorlist.centos.org لم يعد موجودًا وvault.centos.org يعيد 403 من بعض الشبكات؛ ضع مرآة مثل http://mirrors.aliyun.com/centos-vault/7.9.2009 في baseurl للمستودعات، أو أنشئ SQL في مكان آخر ومرّره بـ --schema-sql.
- جداول قاعدة البيانات (ps_*) مُعدّة مسبقًا ومحفوظة في مستودع الوكيل (scripts/pjsip-schema): ينزّل السكربت ملف إصدار Asterisk لديك (۱۶٫۷٫۰، ۱۶٫۳۰٫۱، ۱۸٫۲۶٫۴، ۲۰٫۲۱٫۰، ۲۲٫۱۱٫۰)، ويطابقه مع SHA-256 المثبَّت داخل السكربت نفسه، ولا ينفّذه إلا إذا لم يتضمن سوى إنشاء الجداول. لا يلزم على المقسم python ولا yum ولا الوصول إلى الشيفرة المصدرية لـ Asterisk.
- في FreePBX/Issabel يكون الملف http.conf رابطًا رمزيًا (symlink) لملف FreePBX، ويُضمَّن بعده http_additional.conf (المُولَّد، مع bindaddr=0.0.0.0 وtlsenable=yes) فتكون له الغلبة. تُكتب إعداداتنا في http_custom.conf (آخر include، ولا يمسه Apply Config).
- تبقى خطوطك وإعدادات PJSIP اليدوية كما هي: إذ يقرأ sorcery من pjsip.conf ومن قاعدة البيانات معًا.
- الإرجاع: احذف كتل «;--- BEGIN irnoti-pjsip:… ---» أو استعد الملف من /var/lib/irnoti-asterisk/pjsip-backup/. قاعدة البيانات irnoti_pjsip منفصلة وتُحذف بـ DROP DATABASE.

## التشغيل

```
curl -fsSLO https://raw.githubusercontent.com/irnoti/asterisk-agent/main/scripts/pjsip-webrtc-setup.sh
sudo bash pjsip-webrtc-setup.sh --dry-run   # يعرض فقط
sudo bash pjsip-webrtc-setup.sh             # التنفيذ (كل شيء تلقائي)

# فقط عندما يُنهي Asterisk نفسه اتصال TLS:
sudo bash pjsip-webrtc-setup.sh --cert /root/fullchain.pem --key /root/privkey.pem

# الحالة فقط:
sudo bash pjsip-webrtc-setup.sh --check
```

</div>
</details>


<a id="voip-guide-wp-cdn"></a>
<details>
<summary>📘 <b>TLS على CDN: وكيل لـ /ws فقط</b></summary>

<div dir="rtl">

إذا كان TLS يُنهى على CDN فلا حاجة إلى شهادة على المقسم: يتصل المتصفح بـ wss://النطاق/ws، فيفك CDN التشفير ويمرر إلى المقسم WebSocket عاديًا. ولأن Asterisk يقدّم المسار /ari (التحكم الكامل بالمقسم) والمسار /ws من خادم HTTP واحد، فلا تفتحه أبدًا على الشبكة؛ ضع أمامه وكيلًا لا يمرر إلا /ws.

## الخطوات

1. قيّد Asterisk HTTP على 127.0.0.1 وأوقف HTTPS الخاص به (tlsenable، المنفذ ۸۰۸۹) لأنه يقدّم /ari أيضًا: أبسط طريقة هي الخيار --bind-http-local في السكربت. يدويًا: ضع في http_custom.conf (في FreePBX/Issabel؛ وإلا في http.conf) السطرين bindaddr=127.0.0.1 وtlsenable=no ثم نفّذ asterisk -rx "module reload http". تحقق بـ http show status أن العنوان لم يعد 0.0.0.0.
2. ضع وكيلًا لا يمرر إلا /ws: ‏nginx (أدناه)، أو إذا تعذّر تثبيت nginx (مثلًا CentOS 7 دون EPEL) فاستخدم Apache الموجود في Issabel مع mod_proxy_wstunnel (الملف /etc/httpd/conf.d/irnoti-ws.conf، والمثال في أمر التشغيل).  افتح المنفذ ۸۰۸۰ لعناوين CDN الخاص بك فقط. في Cloudflare لا يتصل بالخادم الأصلي (origin) عبر HTTP إلا على المنافذ 80 و8080 و8880 و2052 و2082 و2086 و2095، ويجب تفعيل WebSocket للنطاق.
3. شغّل السكربت بالخيار --behind-proxy: ينشئ transport-ws ويتحقق من أن Asterisk على 127.0.0.1.
4. في الإدارة ← مزوّدو الخدمة، خادم VoIP: اجعل sipDomain هو النطاق، وsipWsUrl هو wss://النطاق/ws (دون منفذ)، وsipTransport هو transport-ws.
5. لا يمر الصوت عبر CDN: يجب أن يكون للمقسم عنوان IP عام وأن يكون نطاق RTP ‏(rtp.conf، ‏UDP) مفتوحًا؛ وخلف NAT استخدم external_media_address وexternal_signaling_address على الـ transport وstunaddr في rtp.conf.

## ملاحظات

- يستمع nginx افتراضيًا على المنفذ ۸۰ فيتعارض مع Apache الخاص بلوحة Issabel؛ استبدل ملف إعداداته (بعد نسخه احتياطيًا) بالنسخة المصغّرة أدناه. أما Apache الخاص بلوحة Issabel (بما أنه يعمل الآن) فنوسّعه بملف منفصل في conf.d ومنفذ منفصل فقط، دون تغيير إعدادات اللوحة.
- Apache: بعد إنشاء الملف نفّذ httpd -t ثم service httpd reload؛ وللاختبار: يجب أن يعيد curl -s -o /dev/null -w "%{http_code}" http://127.0.0.1:8080/ari/asterisk/info القيمة 403 (في Apache) أو 404 (في nginx).
- اختبار اتصال WebSocket من المقسم نفسه: يجب أن يعيد curl -i -N -H "Connection: Upgrade" -H "Upgrade: websocket" -H "Sec-WebSocket-Version: 13" -H "Sec-WebSocket-Key: SGVsbG8gd29ybGQ=" -H "Sec-WebSocket-Protocol: sip" http://127.0.0.1:8080/ws القيمة 101 Switching Protocols.
- إذا نجح التسجيل مع sipTransport الافتراضي (transport-wss) أيضًا، فلا حاجة إلى تغييره.

## وكيل لـ /ws فقط

```
# --- Apache (الملف /etc/httpd/conf.d/irnoti-ws.conf؛ يتطلب mod_proxy وmod_proxy_wstunnel: ‏httpd -M | grep proxy) ---
Listen 8080
<VirtualHost *:8080>
  ProxyRequests Off
  <Location "/">
    Require all denied
  </Location>
  <Location "/ws">
    Require all granted
    ProxyPass "ws://127.0.0.1:8088/ws"
  </Location>
</VirtualHost>

# --- أو nginx (الملف /etc/nginx/nginx.conf) ---
user nginx;
worker_processes 1;
pid /run/nginx.pid;
events { worker_connections 256; }
http {
  server_tokens off;
  server {
    listen 8080;
    location = /ws {
      proxy_pass http://127.0.0.1:8088/ws;   # خذ المنفذ الفعلي من http show status
      proxy_http_version 1.1;
      proxy_set_header Upgrade $http_upgrade;
      proxy_set_header Connection "upgrade";
      proxy_set_header Host $host;
      proxy_read_timeout 3600s;
    }
    location / { return 404; }
  }
}
```

</div>
</details>


<a id="voip-guide-wp-tls"></a>
<details>
<summary>📘 <b>TLS على Asterisk نفسه (الشهادة والمفتاح)</b></summary>

<div dir="rtl">

إذا لم يكن لديك CDN أو كان على المتصفح الاتصال بالمقسم مباشرة، فإن Asterisk يُنهي TLS بنفسه. ويجب أن تكون الشهادة موثوقة لدى المتصفح.

## الخطوات

1. وجّه سجل DNS للنطاق (دون وكيل CDN) إلى عنوان IP المقسم، وافتح منفذ WSS (الافتراضي ۸۰۸۹).
2. احصل على شهادة السلسلة الكاملة (fullchain.pem) والمفتاح الخاص (privkey.pem) بصيغة PEM؛ مثلًا من Let's Encrypt. شهادة «Origin» الخاصة بـ CDN ليست موثوقة لدى المتصفح مباشرة. وإذا كان لديك ملف .pfx: ‏openssl pkcs12 -in file.pfx -nodes -out all.pem ثم افصل الشهادة عن المفتاح.
3. شغّل السكربت بالخيارين --cert و--key؛ فيتحقق من أن المفتاح يخص الشهادة، وينسخ الملفات إلى /etc/asterisk/keys/irnoti، ويضبط http.conf.
4. في مزوّد الخدمة: sipDomain هو النطاق وsipWsUrl يساوي wss://النطاق:8089/ws.
5. الاختبار: openssl s_client -connect النطاق:8089 -servername النطاق، ويجب أن يعيد curl -skI https://النطاق:8089/httpstatus القيمة 200.

## ملاحظات

- المنفذ ۸۰۸۹ هو خادم HTTP نفسه ويقدّم /ari أيضًا؛ قيّده بالجدار الناري أو استخدم وضع CDN مع وكيل لـ /ws فقط.
- خلف NAT اضبط external_media_address وstunaddr من أجل الصوت.

## التشغيل

```
sudo bash pjsip-webrtc-setup.sh --cert /root/fullchain.pem --key /root/privkey.pem --dry-run
```

</div>
</details>


<a id="voip-guide-wp-platform"></a>
<details>
<summary>📘 <b>الخطوة ۴: الإعداد في IRNoti والاختبار</b></summary>

<div dir="rtl">

بعد تجهيز المقسم، يجب أن يعرف خادم VoIP في المنصة عنوان الهاتف البرمجي. لم تعد هناك حاجة إلى متغير بيئة للويب: يؤخذ عنوان WebSocket من هذا الإعداد نفسه ويُسمح به في CSP لصفحة الهاتف البرمجي فقط.

**المسار في لوحة التحكم:** «الهاتف البرمجي» (`/panel/voip/softphone`)

## الخطوات

1. الإدارة ← مزوّدو الخدمة ← خادم VoIP لهذا المقسم: احفظ sipDomain وsipWsUrl (وفي وضع CDN، ‏sipTransport=transport-ws).
2. تحقق في المقسم: يجب أن تكون module show like pjsip_transport_websocket في حالة Running، وأن يعرض pjsip show transports القيمة transport-ws أو transport-wss، وأن يعرض odbc show أن irnoti-pjsip في حالة Connected.
3. من لوحة التحكم ← الهاتف البرمجي أنشئ حسابًا واضغط «توصيل الهاتف»؛ يجب أن تصبح الحالة «جاهز» وأن يعرض pjsip list endpoints في المقسم ذلك الحساب.
4. أجرِ مكالمة تجريبية؛ يجب أن يُنفَّذ Stasis(irnoti,softphone,…) في asterisk -rvvv وأن تُسجَّل في «تقرير المكالمات».

## ملاحظات

- يجب ألا يكون مستخدم ARI من نوع read_only، وإلا أعطى إنشاء حساب المتصفح خطأً.
- يطلب المتصفح إذن الميكروفون عند أول مكالمة، ويجب أن تكون الصفحة عبر HTTPS.

</div>
</details>


<a id="voip-guide-wp-manual"></a>
<details>
<summary>📘 <b>الإعداد اليدوي دون سكربت</b></summary>

<div dir="rtl">

إذا لم ترغب في تشغيل السكربت، فضع هذه الإعدادات نفسها في الملفات (في FreePBX/Issabel داخل ملفات *_custom.conf حتى لا يمحوها Apply Config). أنشئ جداول ps_* حتمًا باستخدام migrations الرسمية لـ Asterisk ‏(contrib/ast-db-manage، ‏alembic upgrade head) حتى تتطابق الأعمدة تمامًا مع الإصدار.

## الخطوات

1. http.conf: ضع وضع TLS على Asterisk (تحت [general])، أو في وضع CDN أبقِ bindaddr=127.0.0.1 فقط.
2. pjsip: عرّف transport واحدًا (wss أو ws).
3. rtp.conf: ‏icesupport=yes.
4. res_odbc.conf وodbc.ini: أنشئ DSN إلى قاعدة بيانات PJSIP.
5. sorcery.conf وextconfig.conf: لتُقرأ كائنات PJSIP من قاعدة البيانات أيضًا (أدناه).
6. أعد تشغيل Asterisk ‏(restart).

## أمثلة الإعدادات

```
; http.conf (تحت [general])، فقط عندما يُنهي Asterisk نفسه اتصال TLS
tlsenable=yes
tlsbindaddr=0.0.0.0:8089
tlscertfile=/etc/asterisk/keys/irnoti/fullchain.pem
tlsprivatekey=/etc/asterisk/keys/irnoti/privkey.pem

; pjsip_custom.conf (أو pjsip.conf)
[transport-wss]        ; خلف الوكيل: [transport-ws] مع protocol=ws
type=transport
protocol=wss
bind=0.0.0.0

; rtp.conf (تحت [general])
icesupport=yes

; sorcery.conf
[res_pjsip]
endpoint=config,pjsip.conf,criteria=type=endpoint
endpoint=realtime,ps_endpoints
auth=config,pjsip.conf,criteria=type=auth
auth=realtime,ps_auths
aor=config,pjsip.conf,criteria=type=aor
aor=realtime,ps_aors

; extconfig.conf (تحت [settings])
ps_endpoints => odbc,irnoti-pjsip
ps_auths => odbc,irnoti-pjsip
ps_aors => odbc,irnoti-pjsip
```

</div>
</details>
