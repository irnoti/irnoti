# Обучение VoIP: софтфон на вашей АТС (PJSIP / WebRTC)

[← Все категории](README.md) · [فارسی](../fa/voip-guide-webphone-pbx.md) · [English](../en/voip-guide-webphone-pbx.md) · [العربية](../ar/voip-guide-webphone-pbx.md) · [Türkçe](../tr/voip-guide-webphone-pbx.md) · **Русский**

<div>

Нажмите на элемент, чтобы раскрыть его.

</div>

<a id="voip-guide-wp-overview"></a>
<details>
<summary>📘 <b>Как работает софтфон и что для него нужно</b></summary>

<div>

Телефон внутри панели регистрируется на PJSIP вашей АТС по защищённому WebSocket (WSS). Аккаунты браузера платформа создаёт через ARI, и они хранятся в базе данных PJSIP (realtime). Если ваша АТС на IRNoti, эта часть уже готова; если вы подключили собственный Asterisk, на нём нужно настроить несколько вещей, что делает готовый скрипт.

**Путь в панели:** «Софтфон» (`/panel/voip/softphone`)

## Этапы

1. Asterisk версии 16 или выше с включённым PJSIP (следующий шаг покажет).
2. chan_sip не должен быть загружен: в Asterisk 16 при загруженном chan_sip модуль WebSocket PJSIP не запускается.
3. TLS должен завершаться в одной точке: либо на CDN/прокси (без сертификата на АТС), либо на самом Asterisk с действительным сертификатом.
4. MySQL/MariaDB с драйвером ODBC для таблиц ps_endpoints, ps_auths и ps_aors.
5. Диапазон RTP (UDP) открыт на публичный IP АТС: звук никогда не проходит через CDN.

## Замечания

- Если на этой же АТС есть старые внутренние номера SIP (chan_sip), отключение chan_sip оборвёт их; проведите работы на тестовом сервере или выделите для IRNoti отдельный Asterisk.
- Исходящие звонки платформы (канал набора вроде Local/{number}@from-internal) настраиваются отдельно и не меняются; софтфону PJSIP нужен только для регистрации браузера.

</div>
</details>


<a id="voip-guide-wp-check"></a>
<details>
<summary>📘 <b>Шаг 1: проверьте состояние АТС</b></summary>

<div>

Прежде чем что-либо менять, посмотрите, что есть на вашей АТС. Все команды только читают и ничего не изменяют. Готовый скрипт выполняет те же проверки с опцией --check.

## Этапы

1. Версия: asterisk -rx "core show version" (16 или выше).
2. Модуль WebSocket PJSIP: res_pjsip_transport_websocket.so должен быть Running. Если Not Running, см. следующий шаг.
3. chan_sip: если он Running, главная причина именно в нём.
4. ODBC и SRTP: res_odbc.so, res_config_odbc.so и res_srtp.so должны быть Running.
5. Транспорты: pjsip show transports; «No objects found» означает, что transport-ws или transport-wss ещё не определён.
6. HTTP-порты: http show status показывает, на каких адресах слушают HTTP- и HTTPS-серверы (важно для безопасности, см. шаг с прокси).

## Замечания

- Если module load res_pjsip_transport_websocket.so выдаёт ошибку «Unable to load», то две строки в /var/log/asterisk/full — «Registered SIP service WebSocket Transport Module» и сразу следом «Unregistered SIP service WebSocket Transport Module» — означают тот самый конфликт с chan_sip.
- Строки настроек (например, tlsenable=yes или [transport-wss]) вносите в файл, а не в терминал; в терминале они станут лишь переменными оболочки, и ни один файл не изменится.

## Команды проверки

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
<summary>📘 <b>Шаг 2: конфликт с chan_sip (Asterisk 16) — автоматически</b></summary>

<div>

chan_sip регистрирует за собой WebSocket-протокол с именем sip и выводит из строя модуль WebSocket PJSIP. Отключать chan_sip не нужно: скрипт лишь задаёт для chan_sip websocket_enabled=no (в sip_general_custom.conf или в разделе [general] файла sip.conf); внутренние номера и транки chan_sip остаются работоспособными. В Asterisk 20 и выше chan_sip удалён, и этой проблемы нет.

## Этапы

1. Этот шаг скрипт выполняет сам; нужен только один restart (его делает скрипт, reload недостаточно).
2. Если раньше с --disable-chan-sip вы добавили строку noload => chan_sip.so, повторный запуск скрипта уберёт её, чтобы транки и внутренние номера chan_sip вернулись (признак: «No channel type registered for SIP» в логе).
3. Вручную (без скрипта): добавьте строку websocket_enabled=no под [general] в sip_general_custom.conf и перезапустите (restart) Asterisk.

## Замечания

- --disable-chan-sip (noload) — только крайняя мера: он отключает все внутренние номера и транки chan_sip; не используйте на АТС с SIP-транком.
- Без restart параметр websocket_enabled не действует.

</div>
</details>


<a id="voip-guide-wp-script"></a>
<details>
<summary>📘 <b>Шаг 3: запуск скрипта подготовки</b></summary>

<div>

Скрипт pjsip-webrtc-setup.sh находится в репозитории агента (irnoti/asterisk-agent) и запускается на самой АТС. Без каких-либо опций он выполняет всю работу: считает, что TLS завершается на CDN, находит публичный IP (за NAT), прописывает прокси /ws в Apache, сохраняет работоспособность chan_sip, проверяет и устраняет проблему чтения чисел из базы данных, открывает диапазон RTP в файрволе самой АТС и перезапускает (restart) Asterisk. Каждое изменение — в помеченном блоке, с резервной копией, и повторный запуск безопасен.

## Этапы

1. Скачайте скрипт на АТС.
2. Сначала только посмотрите состояние: --check (ничего не меняется).
3. Затем --dry-run: выводит все изменения и ничего не меняет.
4. Нет сертификата или TLS на CDN? Не указывайте никаких опций. Передавайте --cert и --key, только когда TLS завершает сам Asterisk.
5. Зависимости (ODBC, mysql, python3) проверяются до любых изменений; если их нет, скрипт останавливается, не меняя файлов.
6. HTTP-сервер Asterisk автоматически привязывается к 127.0.0.1, чтобы /ari не был доступен из сети.
7. Боевой запуск (по умолчанию перезапускает Asterisk, и текущие звонки обрываются; чтобы этого избежать, используйте --no-restart).
8. Прочитайте вывод «Needs your attention»: все настройки, которые вы ранее сделали вручную, остаются нетронутыми и перечисляются здесь.

## Замечания

- Что изменяется: sip_general_custom.conf (websocket_enabled=no), http_custom.conf, /etc/httpd/conf.d/irnoti-ws.conf (прокси только для /ws), pjsip_irnoti_ws.conf или pjsip_irnoti_wss.conf с include в pjsip_custom.conf (или pjsip.conf), rtp.conf (icesupport и [ice_host_candidates] с публичным IP), файрвол самой АТС для диапазона RTP, отдельные база данных и пользователь (irnoti_pjsip) с таблицами ps_*, /etc/odbc.ini и res_odbc.conf, sorcery.conf и extconfig.conf. С --disable-chan-sip: modules.conf.
- Зависимости: драйвер MySQL ODBC, клиент mysql, доступ к raw.githubusercontent.com за файлом таблиц и root-пароль базы данных (в Issabel читается из /etc/issabel.conf, иначе --mysql-root-pass). Только для версии, для которой нет готового файла, скрипт с --no-prebuilt-schema или автоматически переходит на миграции Asterisk, которым нужны python3 (с venv и pip) и доступ к downloads.asterisk.org; он тоже готовит их до изменения любого файла.
- Если для вашей версии Asterisk нет готового файла и python3 на CentOS 7 нужно ставить через yum: mirrorlist.centos.org больше не существует, а vault.centos.org из некоторых сетей отвечает 403; укажите в baseurl репозиториев зеркало вроде http://mirrors.aliyun.com/centos-vault/7.9.2009 или создайте SQL в другом месте и передайте его через --schema-sql.
- Таблицы базы данных (ps_*) подготовлены заранее и хранятся в репозитории агента (scripts/pjsip-schema): скрипт скачивает файл для вашей версии Asterisk (16.7.0, 16.30.1, 18.26.4, 20.21.0, 22.11.0), сверяет с SHA-256, зафиксированным в самом скрипте, и выполняет, только если в нём нет ничего, кроме создания таблиц. На АТС не нужны ни python, ни yum, ни доступ к исходникам Asterisk.
- В FreePBX/Issabel файл http.conf — это symlink на файл FreePBX, а http_additional.conf (генерируемый, с bindaddr=0.0.0.0 и tlsenable=yes) подключается после него и имеет приоритет. Наши настройки записываются в http_custom.conf (последний include, не затрагивается Apply Config).
- Ваши транки и ручные настройки PJSIP сохраняются: sorcery читает и из pjsip.conf, и из базы данных.
- Откат: удалите блоки «;--- BEGIN irnoti-pjsip:… ---» или верните файл из /var/lib/irnoti-asterisk/pjsip-backup/. База данных irnoti_pjsip отдельная и удаляется через DROP DATABASE.

## Запуск

```
curl -fsSLO https://raw.githubusercontent.com/irnoti/asterisk-agent/main/scripts/pjsip-webrtc-setup.sh
sudo bash pjsip-webrtc-setup.sh --dry-run   # только показывает
sudo bash pjsip-webrtc-setup.sh             # запуск (всё автоматически)

# только когда TLS завершает сам Asterisk:
sudo bash pjsip-webrtc-setup.sh --cert /root/fullchain.pem --key /root/privkey.pem

# только состояние:
sudo bash pjsip-webrtc-setup.sh --check
```

</div>
</details>


<a id="voip-guide-wp-cdn"></a>
<details>
<summary>📘 <b>TLS на CDN: прокси только для /ws</b></summary>

<div>

Если TLS завершается на CDN, сертификат на АТС не нужен: браузер подключается к wss://домен/ws, CDN расшифровывает соединение и передаёт АТС обычный WebSocket. Поскольку Asterisk отдаёт путь /ari (полный контроль над АТС) и /ws с одного HTTP-сервера, никогда не открывайте его в сеть; поставьте перед ним прокси, пропускающий только /ws.

## Этапы

1. Привяжите HTTP-сервер Asterisk к 127.0.0.1 и отключите его собственный HTTPS (tlsenable, порт 8089), поскольку он тоже отдаёт /ari: проще всего опцией скрипта --bind-http-local. Вручную: в http_custom.conf (в FreePBX/Issabel; иначе http.conf) добавьте две строки bindaddr=127.0.0.1 и tlsenable=no и выполните asterisk -rx "module reload http". Проверьте через http show status, что 0.0.0.0 больше нет.
2. Поставьте прокси, пропускающий только /ws: nginx (ниже) или, если nginx установить нельзя (например, CentOS 7 без EPEL), уже имеющийся в Issabel Apache с mod_proxy_wstunnel (файл /etc/httpd/conf.d/irnoti-ws.conf, пример в блоке команд). Порт 8080 открывайте только для адресов самого CDN. В Cloudflare origin по HTTP подключается только к портам 80, 8080, 8880, 2052, 2082, 2086 и 2095, а WebSocket должен быть включён для домена.
3. Запустите скрипт с --behind-proxy: он создаст transport-ws и проверит, что Asterisk слушает на 127.0.0.1.
4. В «Управление → Провайдеры», VoIP-сервер: задайте sipDomain равным домену, sipWsUrl — wss://домен/ws (без порта), а sipTransport — transport-ws.
5. Звук не проходит через CDN: у АТС должен быть публичный IP, а диапазон RTP (rtp.conf, UDP) — открыт; за NAT используйте external_media_address и external_signaling_address в transport и stunaddr в rtp.conf.

## Замечания

- nginx по умолчанию слушает порт 80 и конфликтует с Apache панели Issabel; замените его конфигурационный файл (после резервной копии) минимальной версией ниже. Apache панели Issabel (раз он уже работает) мы расширяем только отдельным файлом в conf.d и отдельным портом, не меняя настройки панели.
- Apache: после создания файла выполните httpd -t и service httpd reload; для проверки: curl -s -o /dev/null -w "%{http_code}" http://127.0.0.1:8080/ari/asterisk/info должен вернуть 403 (Apache) или 404 (nginx).
- Проверка WebSocket-подключения с самой АТС: curl -i -N -H "Connection: Upgrade" -H "Upgrade: websocket" -H "Sec-WebSocket-Version: 13" -H "Sec-WebSocket-Key: SGVsbG8gd29ybGQ=" -H "Sec-WebSocket-Protocol: sip" http://127.0.0.1:8080/ws должен вернуть 101 Switching Protocols.
- Если регистрация проходит и со значением sipTransport по умолчанию (transport-wss), менять его не нужно.

## Прокси только для /ws

```
# --- Apache (файл /etc/httpd/conf.d/irnoti-ws.conf; нужны mod_proxy и mod_proxy_wstunnel: httpd -M | grep proxy) ---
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

# --- или nginx (файл /etc/nginx/nginx.conf) ---
user nginx;
worker_processes 1;
pid /run/nginx.pid;
events { worker_connections 256; }
http {
  server_tokens off;
  server {
    listen 8080;
    location = /ws {
      proxy_pass http://127.0.0.1:8088/ws;   # реальный порт возьмите из http show status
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
<summary>📘 <b>TLS на самом Asterisk (сертификат и ключ)</b></summary>

<div>

Если CDN нет или браузер должен подключаться к АТС напрямую, TLS завершает сам Asterisk. Сертификат должен быть действительным для браузера.

## Этапы

1. Направьте DNS-запись домена (без прокси CDN) на IP АТС и откройте порт WSS (по умолчанию 8089).
2. Получите сертификат с полной цепочкой (fullchain.pem) и закрытый ключ (privkey.pem) в формате PEM; например, Let's Encrypt. Сертификат «Origin», предназначенный для CDN, напрямую для браузера недействителен. Если у вас файл .pfx: openssl pkcs12 -in file.pfx -nodes -out all.pem, затем разделите сертификат и ключ.
3. Запустите скрипт с --cert и --key; он проверит, что ключ соответствует сертификату, скопирует файлы в /etc/asterisk/keys/irnoti и настроит http.conf.
4. В настройках провайдера: sipDomain — домен, а sipWsUrl — wss://домен:8089/ws.
5. Проверка: openssl s_client -connect домен:8089 -servername домен, а curl -skI https://домен:8089/httpstatus должен вернуть 200.

## Замечания

- Порт 8089 — это тот же HTTP-сервер, и он отдаёт /ari; ограничьте его файрволом или используйте режим CDN с прокси только для /ws.
- За NAT для звука настройте external_media_address и stunaddr.

## Запуск

```
sudo bash pjsip-webrtc-setup.sh --cert /root/fullchain.pem --key /root/privkey.pem --dry-run
```

</div>
</details>


<a id="voip-guide-wp-platform"></a>
<details>
<summary>📘 <b>Шаг 4: настройка в IRNoti и проверка</b></summary>

<div>

Когда АТС готова, VoIP-серверу на платформе нужно знать адрес софтфона. Переменная окружения веб-приложения больше не требуется: адрес WebSocket берётся из этой настройки и разрешается в CSP только для страницы софтфона.

**Путь в панели:** «Софтфон» (`/panel/voip/softphone`)

## Этапы

1. «Управление → Провайдеры → VoIP-сервер этой АТС»: сохраните sipDomain и sipWsUrl (а в режиме CDN — sipTransport=transport-ws).
2. Проверьте на АТС: module show like pjsip_transport_websocket должен показывать Running, pjsip show transports — transport-ws или transport-wss, а odbc show — irnoti-pjsip в состоянии Connected.
3. В «Панель → Софтфон» создайте аккаунт и нажмите «Подключить телефон»; статус должен стать «Готов», а pjsip list endpoints на АТС должен показать этот аккаунт.
4. Сделайте тестовый звонок; в asterisk -rvvv должен выполниться Stasis(irnoti,softphone,…), а звонок — появиться в «Отчёте о звонках».

## Замечания

- Пользователь ARI не должен быть read_only, иначе создание браузерного аккаунта завершится ошибкой.
- При первом звонке браузер запрашивает доступ к микрофону, а страница должна быть HTTPS.

</div>
</details>


<a id="voip-guide-wp-manual"></a>
<details>
<summary>📘 <b>Ручная настройка без скрипта</b></summary>

<div>

Если вы не хотите запускать скрипт, внесите те же настройки в файлы (в FreePBX/Issabel — в файлы *_custom.conf, чтобы их не стёр Apply Config). Таблицы ps_* обязательно создавайте официальными миграциями Asterisk (contrib/ast-db-manage, alembic upgrade head), чтобы столбцы точно соответствовали версии.

## Этапы

1. http.conf: задайте режим TLS на Asterisk (под [general]) или в режиме CDN оставьте только bindaddr=127.0.0.1.
2. pjsip: определите один transport (wss или ws).
3. rtp.conf: icesupport=yes.
4. res_odbc.conf и odbc.ini: создайте DSN к базе данных PJSIP.
5. sorcery.conf и extconfig.conf: объекты PJSIP должны читаться также из базы данных (ниже).
6. Перезапустите (restart) Asterisk.

## Примеры настроек

```
; http.conf (под [general]), только когда TLS завершает сам Asterisk
tlsenable=yes
tlsbindaddr=0.0.0.0:8089
tlscertfile=/etc/asterisk/keys/irnoti/fullchain.pem
tlsprivatekey=/etc/asterisk/keys/irnoti/privkey.pem

; pjsip_custom.conf (или pjsip.conf)
[transport-wss]        ; за прокси: [transport-ws] с protocol=ws
type=transport
protocol=wss
bind=0.0.0.0

; rtp.conf (под [general])
icesupport=yes

; sorcery.conf
[res_pjsip]
endpoint=config,pjsip.conf,criteria=type=endpoint
endpoint=realtime,ps_endpoints
auth=config,pjsip.conf,criteria=type=auth
auth=realtime,ps_auths
aor=config,pjsip.conf,criteria=type=aor
aor=realtime,ps_aors

; extconfig.conf (под [settings])
ps_endpoints => odbc,irnoti-pjsip
ps_auths => odbc,irnoti-pjsip
ps_aors => odbc,irnoti-pjsip
```

</div>
</details>
