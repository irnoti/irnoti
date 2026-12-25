# آموزش VoIP: سافت‌فون روی سانترال خودتان (PJSIP / WebRTC)

[← همهٔ دسته‌ها](README.md) · **فارسی** · [English](../en/voip-guide-webphone-pbx.md) · [العربية](../ar/voip-guide-webphone-pbx.md) · [Türkçe](../tr/voip-guide-webphone-pbx.md) · [Русский](../ru/voip-guide-webphone-pbx.md)

<div dir="rtl">

روی هر مورد بزنید تا باز شود.

</div>

<a id="voip-guide-wp-overview"></a>
<details>
<summary>📘 <b>سافت‌فون چطور کار می‌کند و چه چیزی لازم دارد</b></summary>

<div dir="rtl">

تلفن داخل پنل خودش را با WebSocket امن (WSS) روی PJSIP سانترال ثبت می‌کند. حساب‌های مرورگر را پلتفرم با ARI می‌سازد و در دیتابیسِ PJSIP (realtime) ذخیره می‌شوند. اگر سانترال شما روی IRNoti است این بخش آماده است؛ اگر Asterisk خودتان را وصل کرده‌اید، چند چیز باید روی آن تنظیم شود که اسکریپت آماده انجام می‌دهد.

**مسیر در پنل:** «سافت‌فون» (`/panel/voip/softphone`)

## مراحل

1. Asterisk نسخه ۱۶ یا بالاتر با PJSIP فعال (گام بعد نشان می‌دهد).
2. chan_sip نباید لود باشد: در Asterisk 16 با لود بودن chan_sip ماژول WebSocketِ PJSIP بالا نمی‌آید.
3. TLS در یک نقطه تمام شود: یا روی CDN/پروکسی (بدون گواهی روی سانترال) یا روی خود Asterisk با گواهی معتبر.
4. MySQL/MariaDB با درایور ODBC، برای جدول‌های ps_endpoints و ps_auths و ps_aors.
5. باز بودن بازه RTP (UDP) به IP عمومی سانترال: صدا هیچ‌وقت از CDN رد نمی‌شود.

## نکته‌ها

- اگر داخلی‌های SIP قدیمی (chan_sip) روی همین سانترال دارید، خاموش کردن chan_sip آن‌ها را قطع می‌کند؛ روی سرور تست انجام دهید یا برای IRNoti یک Asterisk جدا بگذارید.
- تماس خروجی پلتفرم (کانال شماره‌گیری مثل Local/{number}@from-internal) جداست و تغییر نمی‌کند؛ سافت‌فون فقط برای ثبت‌نام مرورگر به PJSIP نیاز دارد.

</div>
</details>


<a id="voip-guide-wp-check"></a>
<details>
<summary>📘 <b>گام ۱: وضعیت سانترال را بسنجید</b></summary>

<div dir="rtl">

قبل از هر تغییر ببینید سانترال شما چه دارد. همه دستورها فقط می‌خوانند و چیزی را عوض نمی‌کنند. اسکریپت آماده هم همین‌ها را با گزینه --check انجام می‌دهد.

## مراحل

1. نسخه: asterisk -rx "core show version" (۱۶ یا بالاتر).
2. ماژول وب‌سوکتِ PJSIP: res_pjsip_transport_websocket.so باید Running باشد. اگر Not Running بود، گام بعد را ببینید.
3. chan_sip: اگر Running است، عامل اصلی همان است.
4. ODBC و SRTP: res_odbc.so و res_config_odbc.so و res_srtp.so باید Running باشند.
5. ترنسپورت‌ها: pjsip show transports؛ «No objects found» یعنی هنوز transport-ws یا transport-wss تعریف نشده است.
6. پورت‌های HTTP: http show status نشان می‌دهد سرور HTTP و HTTPS روی چه آدرسی گوش می‌دهند (مهم برای امنیت، گام پروکسی را ببینید).

## نکته‌ها

- اگر module load res_pjsip_transport_websocket.so خطای «Unable to load» داد، در /var/log/asterisk/full دو خط «Registered SIP service WebSocket Transport Module» و بلافاصله «Unregistered SIP service WebSocket Transport Module» یعنی همان تعارض chan_sip.
- خطوط تنظیمات (مثل tlsenable=yes یا [transport-wss]) را داخل فایل بگذارید، نه ترمینال؛ در ترمینال فقط متغیر شل می‌شوند و هیچ فایلی عوض نمی‌شود.

## دستورهای بررسی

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
<summary>📘 <b>گام ۲: تعارض chan_sip (Asterisk 16) — خودکار</b></summary>

<div dir="rtl">

chan_sip پروتکل WebSocket با نام sip را برای خودش ثبت می‌کند و ماژول WebSocketِ PJSIP را از کار می‌اندازد. نیازی به خاموش کردن chan_sip نیست: اسکریپت فقط websocket_enabled=no را برای chan_sip می‌گذارد (در sip_general_custom.conf یا بخش [general] فایل sip.conf)؛ داخلی‌ها و ترانک‌های chan_sip سالم می‌مانند. در Asterisk ۲۰ به بالا chan_sip حذف شده و این مسئله وجود ندارد.

## مراحل

1. این گام را اسکریپت خودش انجام می‌دهد؛ فقط یک restart لازم است (که اسکریپت می‌زند، reload کافی نیست).
2. اگر قبلاً با --disable-chan-sip خط noload => chan_sip.so گذاشته‌اید، اجرای دوباره اسکریپت آن را برمی‌دارد تا ترانک‌ها و داخلی‌های chan_sip برگردند (علامت: «No channel type registered for SIP» در لاگ).
3. دستی (بدون اسکریپت): خط websocket_enabled=no را زیر [general] در sip_general_custom.conf بگذارید و Asterisk را restart کنید.

## نکته‌ها

- --disable-chan-sip (noload) فقط آخرین راه است و همه داخلی‌ها و ترانک‌های chan_sip را از کار می‌اندازد؛ روی سانترال با ترانک SIP استفاده نکنید.
- بدون restart، websocket_enabled اثر ندارد.

</div>
</details>


<a id="voip-guide-wp-script"></a>
<details>
<summary>📘 <b>گام ۳: اجرای اسکریپت آماده‌سازی</b></summary>

<div dir="rtl">

اسکریپت pjsip-webrtc-setup.sh در مخزن عامل (irnoti/asterisk-agent) است و روی خود سانترال اجرا می‌شود. بدون هیچ گزینه‌ای کار را کامل می‌کند: TLS را روی CDN فرض می‌کند، IP عمومی را (پشت NAT) پیدا می‌کند، پروکسی /ws را در Apache می‌نویسد، chan_sip را سالم نگه می‌دارد، مشکل خواندن عددها از دیتابیس را آزمایش و رفع می‌کند، بازه RTP را در فایروال خود سانترال باز می‌کند و Asterisk را restart می‌کند. هر تغییر در یک بلوک علامت‌دار است، پشتیبان دارد و اجرای دوباره امن است.

## مراحل

1. اسکریپت را روی سانترال دانلود کنید.
2. اول فقط وضعیت را ببینید: --check (چیزی عوض نمی‌شود).
3. سپس --dry-run: همه تغییرها را چاپ می‌کند و هیچ چیز را عوض نمی‌کند.
4. گواهی ندارید یا TLS روی CDN است؟ هیچ گزینه‌ای نزنید. فقط وقتی خود Asterisk TLS را تمام می‌کند --cert و --key بدهید.
5. پیش‌نیازها (ODBC، mysql، python3) قبل از هر تغییر چک می‌شوند؛ اگر نبودند اسکریپت بدون تغییر فایل متوقف می‌شود.
6. HTTP آستریسک خودکار روی 127.0.0.1 بسته می‌شود تا /ari در دسترس شبکه نباشد.
7. اجرای واقعی (به‌طور پیش‌فرض Asterisk را restart می‌کند و تماس‌های جاری قطع می‌شوند؛ برای جلوگیری --no-restart).
8. خروجی «Needs your attention» را بخوانید: هر تنظیمی که از قبل دستی داشته‌اید دست‌نخورده می‌ماند و اینجا گزارش می‌شود.

## نکته‌ها

- چه چیزی را تغییر می‌دهد: sip_general_custom.conf (websocket_enabled=no)، http_custom.conf، /etc/httpd/conf.d/irnoti-ws.conf (پروکسی فقط /ws)، pjsip_irnoti_ws.conf یا pjsip_irnoti_wss.conf با include در pjsip_custom.conf (یا pjsip.conf)، rtp.conf (icesupport و [ice_host_candidates] با IP عمومی)، فایروال خود سانترال برای بازه RTP، دیتابیس و کاربر جدا (irnoti_pjsip) با جدول‌های ps_*، /etc/odbc.ini و res_odbc.conf، sorcery.conf و extconfig.conf. با --disable-chan-sip: modules.conf.
- پیش‌نیازها: درایور MySQL ODBC، کلاینت mysql، دسترسی به raw.githubusercontent.com برای فایل جدول‌ها، و رمز root دیتابیس (در Issabel از /etc/issabel.conf خوانده می‌شود، وگرنه --mysql-root-pass). فقط برای نسخه‌ای که فایل آماده ندارد، اسکریپت با --no-prebuilt-schema یا خودکار به migrationهای Asterisk برمی‌گردد که python3 (با venv و pip) و دسترسی به downloads.asterisk.org می‌خواهد؛ آن‌ها را هم قبل از تغییر هر فایل آماده می‌کند.
- اگر نسخه Asterisk شما فایل آماده ندارد و python3 را روی CentOS 7 باید با yum نصب کنید: mirrorlist.centos.org دیگر وجود ندارد و vault.centos.org از بعضی شبکه‌ها 403 می‌دهد؛ آینه‌ای مثل http://mirrors.aliyun.com/centos-vault/7.9.2009 را در baseurl مخزن‌ها بگذارید، یا SQL را جای دیگری بسازید و با --schema-sql بدهید.
- جدول‌های دیتابیس (ps_*) از قبل ساخته و در مخزن عامل (scripts/pjsip-schema) نگهداری می‌شوند: اسکریپت فایل نسخه Asterisk شما (۱۶٫۷٫۰، ۱۶٫۳۰٫۱، ۱۸٫۲۶٫۴، ۲۰٫۲۱٫۰، ۲۲٫۱۱٫۰) را دانلود، با SHA-256 ثابت‌شده در خود اسکریپت تطبیق و فقط در صورتی که چیزی جز ساخت جدول نباشد اجرا می‌کند. روی سانترال نه python لازم است نه yum و نه دسترسی به سورس Asterisk.
- در FreePBX/Issabel فایل http.conf یک symlink به فایل FreePBX است و http_additional.conf (تولیدشده، با bindaddr=0.0.0.0 و tlsenable=yes) بعد از آن include می‌شود و برنده است. تنظیم‌های ما در http_custom.conf (آخرین include، دست‌نخورده با Apply Config) نوشته می‌شود.
- ترانک‌ها و تنظیمات PJSIP دستی شما می‌ماند: sorcery هم از pjsip.conf و هم از دیتابیس می‌خواند.
- برگرداندن: بلوک‌های «;--- BEGIN irnoti-pjsip:… ---» را پاک کنید یا فایل را از /var/lib/irnoti-asterisk/pjsip-backup/ برگردانید. دیتابیس irnoti_pjsip جداست و با DROP DATABASE پاک می‌شود.

## اجرا

```
curl -fsSLO https://raw.githubusercontent.com/irnoti/asterisk-agent/main/scripts/pjsip-webrtc-setup.sh
sudo bash pjsip-webrtc-setup.sh --dry-run   # فقط نشان می‌دهد
sudo bash pjsip-webrtc-setup.sh             # اجرا (همه‌چیز خودکار)

# فقط وقتی خود Asterisk TLS را تمام می‌کند:
sudo bash pjsip-webrtc-setup.sh --cert /root/fullchain.pem --key /root/privkey.pem

# فقط وضعیت:
sudo bash pjsip-webrtc-setup.sh --check
```

</div>
</details>


<a id="voip-guide-wp-cdn"></a>
<details>
<summary>📘 <b>TLS روی CDN: پروکسی فقط برای /ws</b></summary>

<div dir="rtl">

اگر TLS روی CDN تمام می‌شود، روی سانترال گواهی لازم نیست: مرورگر به wss://دامنه/ws وصل می‌شود، CDN آن را باز می‌کند و یک WebSocket ساده به سانترال می‌دهد. چون Asterisk مسیر /ari (کنترل کامل سانترال) و /ws را از یک سرور HTTP می‌دهد، آن را هرگز روی شبکه باز نکنید؛ جلویش یک پروکسی بگذارید که فقط /ws را رد کند.

## مراحل

1. Asterisk HTTP را روی 127.0.0.1 ببندید و HTTPS خودش (tlsenable، پورت ۸۰۸۹) را خاموش کنید، چون آن هم /ari را می‌دهد: ساده‌ترین راه گزینه --bind-http-local اسکریپت است. دستی: در http_custom.conf (در FreePBX/Issabel؛ در غیر این صورت http.conf) دو خط bindaddr=127.0.0.1 و tlsenable=no بگذارید و asterisk -rx "module reload http" بزنید. با http show status چک کنید که دیگر 0.0.0.0 نباشد.
2. یک پروکسی بگذارید که فقط /ws را رد کند: nginx (پایین)، یا اگر nginx نصب‌شدنی نیست (مثلاً CentOS 7 بدون EPEL) همان Apache موجود در Issabel با mod_proxy_wstunnel (فایل /etc/httpd/conf.d/irnoti-ws.conf، نمونه در دستور اجرا).  پورت ۸۰۸۰ را فقط برای آدرس‌های خود CDN باز کنید. در Cloudflare، origin روی HTTP فقط به پورت‌های 80، 8080، 8880، 2052، 2082، 2086 و 2095 وصل می‌شود و WebSocket باید برای دامنه فعال باشد.
3. اسکریپت را با --behind-proxy اجرا کنید: transport-ws می‌سازد و چک می‌کند Asterisk روی 127.0.0.1 باشد.
4. در مدیریت ← ارائه‌دهندگان، سرور VoIP: sipDomain را دامنه، sipWsUrl را wss://دامنه/ws (بدون پورت) و sipTransport را transport-ws بگذارید.
5. صدا از CDN رد نمی‌شود: سانترال باید IP عمومی داشته باشد و بازه RTP (rtp.conf، UDP) باز باشد؛ پشت NAT از external_media_address و external_signaling_address روی transport و stunaddr در rtp.conf استفاده کنید.

## نکته‌ها

- nginx پیش‌فرض روی پورت ۸۰ گوش می‌دهد و با Apache پنل Issabel تداخل دارد؛ فایل تنظیماتش را (بعد از پشتیبان) با نسخه مینیمال زیر عوض کنید. Apache پنل Issabel را (چون همین الان کار می‌کند) فقط با یک فایل جدا در conf.d و پورت جدا گسترش می‌دهیم و تنظیمات پنل را تغییر نمی‌دهیم.
- Apache: بعد از ساخت فایل httpd -t را بزنید و service httpd reload؛ برای تست: curl -s -o /dev/null -w "%{http_code}" http://127.0.0.1:8080/ari/asterisk/info باید 403 (Apache) یا 404 (nginx) بدهد.
- تست اتصال WebSocket از خود سانترال: curl -i -N -H "Connection: Upgrade" -H "Upgrade: websocket" -H "Sec-WebSocket-Version: 13" -H "Sec-WebSocket-Key: SGVsbG8gd29ybGQ=" -H "Sec-WebSocket-Protocol: sip" http://127.0.0.1:8080/ws باید 101 Switching Protocols بدهد.
- اگر ثبت‌نام با sipTransport پیش‌فرض (transport-wss) هم انجام شد، تغییرش لازم نیست.

## پروکسی فقط برای /ws

```
# --- Apache (فایل /etc/httpd/conf.d/irnoti-ws.conf؛ نیازمند mod_proxy و mod_proxy_wstunnel: httpd -M | grep proxy) ---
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

# --- یا nginx (فایل /etc/nginx/nginx.conf) ---
user nginx;
worker_processes 1;
pid /run/nginx.pid;
events { worker_connections 256; }
http {
  server_tokens off;
  server {
    listen 8080;
    location = /ws {
      proxy_pass http://127.0.0.1:8088/ws;   # پورت واقعی را از http show status بگیرید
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
<summary>📘 <b>TLS روی خود Asterisk (گواهی و کلید)</b></summary>

<div dir="rtl">

اگر CDN ندارید یا مرورگر باید مستقیم به سانترال وصل شود، Asterisk خودش TLS را تمام می‌کند. گواهی باید برای مرورگر معتبر باشد.

## مراحل

1. رکورد DNS دامنه را (بدون پروکسی CDN) به IP سانترال بدهید و پورت WSS (پیش‌فرض ۸۰۸۹) را باز کنید.
2. گواهی زنجیره کامل (fullchain.pem) و کلید خصوصی (privkey.pem) در قالب PEM را بگیرید؛ مثلاً Let's Encrypt. گواهی «Origin» مخصوص CDN مستقیم برای مرورگر معتبر نیست. اگر فایل .pfx دارید: openssl pkcs12 -in file.pfx -nodes -out all.pem و سپس گواهی و کلید را جدا کنید.
3. اسکریپت را با --cert و --key اجرا کنید؛ چک می‌کند کلید به گواهی تعلق داشته باشد، فایل‌ها را در /etc/asterisk/keys/irnoti کپی می‌کند و http.conf را تنظیم می‌کند.
4. در ارائه‌دهنده: sipDomain دامنه و sipWsUrl برابر wss://دامنه:8089/ws.
5. تست: openssl s_client -connect دامنه:8089 -servername دامنه، و curl -skI https://دامنه:8089/httpstatus باید 200 بدهد.

## نکته‌ها

- پورت ۸۰۸۹ همان سرور HTTP است و /ari را هم می‌دهد؛ با فایروال محدودش کنید یا از حالت CDN با پروکسیِ فقط /ws استفاده کنید.
- پشت NAT برای صدا external_media_address و stunaddr را تنظیم کنید.

## اجرا

```
sudo bash pjsip-webrtc-setup.sh --cert /root/fullchain.pem --key /root/privkey.pem --dry-run
```

</div>
</details>


<a id="voip-guide-wp-platform"></a>
<details>
<summary>📘 <b>گام ۴: تنظیم در IRNoti و تست</b></summary>

<div dir="rtl">

بعد از آماده شدن سانترال، سرور VoIP در پلتفرم باید آدرس سافت‌فون را بداند. دیگر نیازی به متغیر محیطی وب نیست: آدرس WebSocket از همین تنظیم برداشته می‌شود و فقط برای صفحه سافت‌فون در CSP مجاز می‌شود.

**مسیر در پنل:** «سافت‌فون» (`/panel/voip/softphone`)

## مراحل

1. مدیریت ← ارائه‌دهندگان ← سرور VoIP این سانترال: sipDomain و sipWsUrl (و در حالت CDN، sipTransport=transport-ws) را ذخیره کنید.
2. در سانترال بررسی کنید: module show like pjsip_transport_websocket باید Running، pjsip show transports باید transport-ws یا transport-wss و odbc show باید irnoti-pjsip را Connected نشان بدهد.
3. در پنل ← سافت‌فون یک حساب بسازید و «اتصال تلفن» را بزنید؛ وضعیت باید «آماده» شود و در سانترال pjsip list endpoints همان حساب را نشان بدهد.
4. یک تماس آزمایشی بگیرید؛ در asterisk -rvvv باید Stasis(irnoti,softphone,…) اجرا شود و در «گزارش تماس‌ها» ثبت شود.

## نکته‌ها

- کاربر ARI نباید read_only باشد، وگرنه ساخت حساب مرورگر خطا می‌دهد.
- مرورگر برای اولین تماس مجوز میکروفون می‌خواهد و صفحه باید HTTPS باشد.

</div>
</details>


<a id="voip-guide-wp-manual"></a>
<details>
<summary>📘 <b>تنظیم دستی بدون اسکریپت</b></summary>

<div dir="rtl">

اگر نمی‌خواهید اسکریپت را اجرا کنید، همین تنظیمات را در فایل‌ها بگذارید (در FreePBX/Issabel در فایل‌های *_custom.conf تا با Apply Config پاک نشود). جدول‌های ps_* را حتماً با migrationهای رسمی Asterisk (contrib/ast-db-manage، alembic upgrade head) بسازید تا ستون‌ها دقیقاً با نسخه یکی باشد.

## مراحل

1. http.conf: حالت TLS روی Asterisk را (زیر [general]) بگذارید، یا در حالت CDN فقط bindaddr=127.0.0.1 را نگه دارید.
2. pjsip: یک transport (wss یا ws) تعریف کنید.
3. rtp.conf: icesupport=yes.
4. res_odbc.conf و odbc.ini: یک DSN به دیتابیس PJSIP بسازید.
5. sorcery.conf و extconfig.conf: شی‌های PJSIP از دیتابیس هم خوانده شوند (پایین).
6. Asterisk را restart کنید.

## نمونه تنظیم‌ها

```
; http.conf (زیر [general])، فقط وقتی Asterisk خودش TLS را تمام می‌کند
tlsenable=yes
tlsbindaddr=0.0.0.0:8089
tlscertfile=/etc/asterisk/keys/irnoti/fullchain.pem
tlsprivatekey=/etc/asterisk/keys/irnoti/privkey.pem

; pjsip_custom.conf (یا pjsip.conf)
[transport-wss]        ; پشت پروکسی: [transport-ws] با protocol=ws
type=transport
protocol=wss
bind=0.0.0.0

; rtp.conf (زیر [general])
icesupport=yes

; sorcery.conf
[res_pjsip]
endpoint=config,pjsip.conf,criteria=type=endpoint
endpoint=realtime,ps_endpoints
auth=config,pjsip.conf,criteria=type=auth
auth=realtime,ps_auths
aor=config,pjsip.conf,criteria=type=aor
aor=realtime,ps_aors

; extconfig.conf (زیر [settings])
ps_endpoints => odbc,irnoti-pjsip
ps_auths => odbc,irnoti-pjsip
ps_aors => odbc,irnoti-pjsip
```

</div>
</details>
