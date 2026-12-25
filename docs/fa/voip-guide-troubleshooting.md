# آموزش VoIP: عیب‌یابی تماس

[← همهٔ دسته‌ها](README.md) · **فارسی** · [English](../en/voip-guide-troubleshooting.md) · [العربية](../ar/voip-guide-troubleshooting.md) · [Türkçe](../tr/voip-guide-troubleshooting.md) · [Русский](../ru/voip-guide-troubleshooting.md)

<div dir="rtl">

روی هر مورد بزنید تا باز شود.

</div>

<a id="voip-guide-ts-agent"></a>
<details>
<summary>📘 <b>عامل آنلاین نمی‌شود یا خطای 404 می‌دهد</b></summary>

<div dir="rtl">

اگر بعد از نصب، عامل در پنل «آنلاین» نشد یا نصب با خطا تمام شد، بیشتر وقت‌ها یکی از موارد زیر است.

## مراحل

1. خطای «HTTP 404 … /v1/api/v1/agent/hello» یعنی آدرس --api به /v1 ختم شده. دستور نصب را با آدرس ریشه (https://api.irnoti.com) دوباره اجرا کنید.
2. خطای 401/403 یعنی توکن اشتباه یا باطل است؛ در «مدیریت ← VoIP» «توکن جدید» بزنید و دستور جدید را اجرا کنید.
3. اگر سرویس اجرا نمی‌شود: systemctl status irnoti-asterisk و journalctl -u irnoti-asterisk -n 50 --no-pager را ببینید.
4. اگر عامل آنلاین است اما «ARI وصل» ندارد: asterisk -rx "ari show users" باید کاربر irnoti و asterisk -rx "ari show apps" باید برنامه irnoti را نشان بدهد. اگر نشان نداد، نصب را دوباره اجرا کنید.
5. سرور باید به api.irnoti.com روی 443 دسترسی خروجی داشته باشد: curl -sS https://api.irnoti.com/ باید پاسخ بدهد.

## نکته‌ها

- نیازی به باز کردن پورت ورودی روی سرور نیست؛ فقط اتصال خروجی HTTPS لازم است.

</div>
</details>


<a id="voip-guide-ts-busy"></a>
<details>
<summary>📘 <b>بعد از زنگ زدن بوق اشغال می‌آید</b></summary>

<div dir="rtl">

بوق اشغال یعنی تماس بعد از رسیدن به سانترال جایی قطع شده. اولین کار این است که ببینید تماس به کجا رفته.

## مراحل

1. بعد از تماس این دستور را بزنید: grep -n "irnoti-inbound\|from-pstn-legacy\|invalid extension" /var/log/asterisk/full | tail -10 | cut -c1-200.
2. اگر Stasis(irnoti,inbound,…) دیدید و بلافاصله بعدش Goto(from-pstn-legacy…) و invalid extension: تماس به IRNoti رسیده ولی IRNoti آن را قبول نکرده. شماره را در «فروش خط و شماره VoIP» چک کنید: وضعیت «فروخته‌شده»، صاحب‌دار، تاریخ انقضا در آینده، و در «شماره‌های من» مسیر روشن و ذخیره‌شده.
3. اگر هیچ خطی با irnoti-inbound نیست: تماس اصلاً به IRNoti نرسیده. Inbound Route در Issabel و مقصد آن (گام ۲) را چک کنید و Apply Config را زده باشید.
4. اگر Dial(...) به ترانک رفته و 486 Busy یا 480 برگشت: مشکل از خط خروجی است؛ شارژ و مجاز بودن خط را چک کنید.
5. در تنظیمات عامل، «کانتکست پیش‌فرض برای شماره بدون مسیر» باید یک کانتکست واقعاً موجود در سرور باشد یا خالی بماند؛ اگر اسمی بگذارید که وجود ندارد، تماس‌های بدون مسیر همیشه بوق اشغال می‌گیرند.

## نکته‌ها

- برای دیدن مسیر کامل یک تماس: asterisk -rvvv باز بگذارید و همزمان زنگ بزنید؛ هر دستور دایل‌پلن همان لحظه چاپ می‌شود.

## بررسی سریع

```
asterisk -rx "ari show apps"
asterisk -rx "dialplan show irnoti-inbound"
grep -n "irnoti-inbound" /etc/asterisk/extensions_additional.conf
```

</div>
</details>


<a id="voip-guide-ts-nodial"></a>
<details>
<summary>📘 <b>تماس به IRNoti می‌رسد ولی گوشی مقصد زنگ نمی‌خورد</b></summary>

<div dir="rtl">

یعنی ورودی سالم است و مشکل در شماره‌گیری خروجی است.

## مراحل

1. در لاگ این خط را پیدا کنید: grep -n "ari/channels?endpoint" /var/log/asterisk/full | tail -2. مقدار endpoint باید همان باشد که در تنظیمات عامل ذخیره کرده‌اید.
2. اگر هنوز PJSIP/…@trunk دیدید در حالی که سانترال PJSIP ندارد: کانال شماره‌گیری را در تنظیمات عامل عوض و ذخیره کنید و یک دقیقه صبر کنید (گام ۴).
3. اگر Local/…@from-internal دیدید: grep -E "Dial\(|DIALSTATUS|Got SIP response" روی لاگ همان تماس نشان می‌دهد ترانک چه جوابی داده است.
4. 486 Busy، 403 Forbidden یا 402 Payment Required یعنی اپراتور خط خروجی را نپذیرفته؛ شارژ، مجاز بودن تماس خروجی و Route CID را چک کنید.
5. در تماس دوطرفه پنل اگر گوشی خودتان زنگ خورد ولی مقصد نه و در لاگ DIALSTATUS=CHANUNAVAIL دیدید، معمولاً خط خروجی تک‌کانال است (کانال اول را گوشی شما گرفته و کانال دوم خالی نیست) یا دایل‌پلن عامل هنوز کانال قدیمی را دارد: asterisk -rx "dialplan show irnoti-outbound" باید Dial(Local/${EXTEN}@from-internal,60) نشان بدهد. برای خط تک‌کانال، ظرفیت را در تنظیمات عامل روی 1 بگذارید تا تماس دوطرفه غیرفعال شود.
6. اگر Dial به ترانک رفت و پیام اپراتور «مشترک در دسترس نیست» پخش شد: گوشی مقصد خاموش، خارج از آنتن یا دایورت‌شده است. یک موبایل دیگر را امتحان کنید.

## نکته‌ها

- اگر فقط یک خط شما اجازه تماس خروجی دارد، در Outbound Route همان ترانک را اول بگذارید و Route CID را روی شماره همان خط تنظیم کنید.

## نتیجه شماره‌گیری یک تماس

```
grep -n "Called SIP\|DIALSTATUS\|Got SIP response\|is ringing\|is busy" /var/log/asterisk/full | tail -10 | cut -c1-200
```

</div>
</details>


<a id="voip-guide-ts-time"></a>
<details>
<summary>📘 <b>ساعت سرور و امنیت بعد از راه‌اندازی</b></summary>

<div dir="rtl">

ساعت درست سرور برای خواندن لاگ‌ها و تطبیق با گزارش‌ها لازم است. بعد از راه‌اندازی، چند کار امنیتی هم باید انجام شود.

## مراحل

1. ساعت را روی تهران بگذارید: timedatectl set-timezone Asia/Tehran و همگام‌سازی خودکار را روشن کنید: timedatectl set-ntp true (اگر خطا داد: yum install -y chrony && systemctl enable --now chronyd).
2. برای اینکه Asterisk ساعت جدید را بخواند، وقتی تماس فعالی نیست ری‌استارتش کنید: asterisk -rx "core restart when convenient". ری‌استارت تماس‌های جاری را قطع می‌کند.
3. رمز ثبت‌نام ترانک‌ها را اگر جایی (گفتگو، تیکت، عکس) نمایش داده‌اید از پنل اپراتور عوض کنید و در Issabel در بخش Trunks هم رمز جدید را بگذارید و Apply Config بزنید.
4. توکن عامل را اگر لو رفته یا نمایش داده شده، در «مدیریت ← VoIP» با «توکن جدید» عوض کنید و دستور نصب جدید را روی سرور اجرا کنید.
5. بعد از پایان تست، مقصدهای آزمایشی را به حالت اول برگردانید (مثلاً اگر شماره قبلاً به IVR می‌رفت، در Issabel مقصدش را برگردانید).

## نکته‌ها

- تاریخ‌ها در دیتابیس IRNoti به UTC ذخیره می‌شوند و در پنل شمسی نمایش داده می‌شوند؛ پس ساعت سرور سانترال فقط روی لاگ‌های همان سرور اثر دارد.

## دستورهای ساعت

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
<summary>📘 <b>تلفن داخل پنل وصل نمی‌شود یا صدا ندارد</b></summary>

<div dir="rtl">

وضعیت «ناموفق» یا نبودن صدا تقریباً همیشه از تنظیم سانترال است. بر اساس نشانه جلو بروید.

**مسیر در پنل:** «سافت‌فون» (`/panel/voip/softphone`)

## مراحل

1. وضعیت «ناموفق» و خطای WebSocket در کنسول مرورگر: sipWsUrl اشتباه است، پورت یا پروکسی بسته است، یا گواهی برای آن دامنه معتبر نیست. گواهی Origin مخصوص CDN مستقیم برای مرورگر معتبر نیست؛ TLS را روی CDN تمام کنید (گام CDN).
2. module load res_pjsip_transport_websocket.so «Unable to load» می‌دهد: chan_sip هنوز لود است؛ بعد از noload باید Asterisk restart شود، reload کافی نیست.
3. odbc show برای irnoti-pjsip «Number of active connections: 0» و «Last fail connection attempt» نشان می‌دهد: درایور MySQL ODBC نسخه ۵ کتابخانه خودش را دارد و بدون Socket= سراغ /tmp/mysql.sock می‌رود. مسیر سوکت را با SELECT @@socket پیدا کنید، خط Socket=مسیر را زیر [irnoti-pjsip] در /etc/odbc.ini بگذارید (اسکریپت جدید خودش می‌نویسد) و asterisk -rx "module reload res_odbc.so" بزنید؛ اگر نشد، Database=، کاربر و رمز در res_odbc.conf و /var/log/asterisk/full را ببینید.
4. ثبت‌نام انجام نمی‌شود (۴۰۱ یا ۴۰۳): «رمز جدید» بزنید و دوباره وصل شوید؛ در سانترال pjsip list endpoints و odbc show را ببینید.
5. ساخت حساب خطا می‌دهد (softphone_unavailable یا ۵۰۲): sipDomain و sipWsUrl در تنظیم سرور VoIP نیست، یا عامل/ARI در دسترس نیست، یا کاربر ARI فقط‌خواندنی است.
6. در لاگ «Unknown column» یا خطای ps_endpoints: جدول‌های ps_* با migration رسمی Asterisk همان نسخه ساخته نشده‌اند.
7. ثبت‌نام می‌شود ولی هیچ صدایی نیست (در پنل پیام «مسیر صدا باز نشد» می‌آید): صدا از CDN رد نمی‌شود و مستقیم به IP عمومی سانترال می‌رود. روی روتر (مثلاً MikroTik: IP ← Firewall ← NAT، chain=dstnat) بازه rtpstart تا rtpend (پیش‌فرض 10000-20000) را با پروتکل udp (نه tcp) از IP عمومی به IP داخلی سانترال هدایت کنید؛ اسکریپت در پایان همین قانون را چاپ می‌کند. اگر روتر چند IP عمومی دارد، صدای سانترال هم باید از همان IP خارج شود (قانون srcnat برای udp روی همان بازه RTP با to-addresses=IP-عمومی، بالاتر از masquerade)، وگرنه NAT مرورگر بسته‌های رسیده از IP دیگر را دور می‌اندازد و فقط صدای شما به آن‌طرف می‌رود؛ در پنل پیام «هیچ صدایی از سانترال نمی‌رسد» می‌آید. فایروال خود سانترال را اسکریپت باز می‌کند. در rtp.conf باید icesupport=yes و [ice_host_candidates] با «IP-داخلی => IP-عمومی» باشد (اسکریپت با --public-ip یا تشخیص خودکار می‌نویسد).
8. مرورگر میکروفون نمی‌خواهد یا «اجازه میکروفون داده نشد» می‌آید: صفحه باید HTTPS باشد، مجوز میکروفون سایت مسدود نباشد، و میکروفونی (یا هدست) وصل و در ویندوز فعال باشد (JsSIP هر خطای میکروفون را با همین پیام نشان می‌دهد). در Console مرورگر: navigator.mediaDevices.getUserMedia({audio:true}).catch(e=>console.log(e.name)).
9. تماس خطای «SIP Failure Code» یا ۵۰۰ می‌دهد و در لاگ «Unable to retrieve PJSIP transport transport-wss» هست: sipTransport سرور روی transport-ws نیست، یا کاربر ARI/ایجنت قبل از تنظیم حساب را ساخته؛ sipTransport را درست کنید و «رمز جدید» بزنید.
10. در لاگ «Session timer minimum expires time must be 90» یا «Incompatible SDP»: Asterisk عددهای ps_endpoints را 0 می‌خواند (درایور ODBC). اسکریپت این را آزمایش و خودکار رفع می‌کند: دوباره اجرایش کنید.
11. تماس خروجی «No channel type registered for SIP» می‌دهد: chan_sip با noload خاموش شده؛ اسکریپت را دوباره اجرا کنید تا برگردد.
12. بعد از Apply Config در FreePBX/Issabel تنظیمات پرید: بلوک‌ها را به فایل‌های *_custom.conf (مثل http_custom.conf و pjsip_custom.conf) ببرید.

## نکته‌ها

- هر تغییر اسکریپت پشتیبان دارد: /var/lib/irnoti-asterisk/pjsip-backup/. با --check وضعیت فعلی را ببینید.

## بررسی سریع

```
asterisk -rx "module show like pjsip_transport_websocket"
asterisk -rx "pjsip show transports"
asterisk -rx "pjsip list endpoints"
asterisk -rx "odbc show"
asterisk -rx "http show status"
```

</div>
</details>
