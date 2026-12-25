# VoIP tutorial: Softphone on your own PBX (PJSIP / WebRTC)

[← All categories](README.md) · [فارسی](../fa/voip-guide-webphone-pbx.md) · **English** · [العربية](../ar/voip-guide-webphone-pbx.md) · [Türkçe](../tr/voip-guide-webphone-pbx.md) · [Русский](../ru/voip-guide-webphone-pbx.md)

<div>

Click an item to open it.

</div>

<a id="voip-guide-wp-overview"></a>
<details>
<summary>📘 <b>How the softphone works and what it needs</b></summary>

<div>

The in-panel phone registers itself on the PBX's PJSIP over secure WebSocket (WSS). The platform creates browser accounts with ARI and they are stored in the PJSIP database (realtime). If your PBX is on IRNoti this part is ready; if you have connected your own Asterisk, a few things must be configured on it, which the ready-made script does.

**Panel path:** "Softphone" (`/panel/voip/softphone`)

## Steps

1. Asterisk 16 or later with PJSIP enabled (the next step shows how to check).
2. chan_sip must not be loaded: in Asterisk 16, with chan_sip loaded the PJSIP WebSocket module does not come up.
3. TLS terminates at one point: either on a CDN/proxy (no certificate on the PBX) or on Asterisk itself with a valid certificate.
4. MySQL/MariaDB with the ODBC driver, for the ps_endpoints, ps_auths and ps_aors tables.
5. The RTP range (UDP) open to the PBX's public IP: audio never goes through the CDN.

## Notes

- If you have old SIP (chan_sip) extensions on this PBX, turning chan_sip off disconnects them; try it on a test server or set up a separate Asterisk for IRNoti.
- The platform's outbound calling (a dialing channel such as Local/{number}@from-internal) is separate and does not change; the softphone needs PJSIP only for browser registration.

</div>
</details>


<a id="voip-guide-wp-check"></a>
<details>
<summary>📘 <b>Step 1: Assess the PBX</b></summary>

<div>

Before changing anything, see what your PBX has. All commands only read and change nothing. The ready-made script does the same checks with the --check option.

## Steps

1. Version: asterisk -rx "core show version" (16 or later).
2. PJSIP WebSocket module: res_pjsip_transport_websocket.so must be Running. If it is Not Running, see the next step.
3. chan_sip: if it is Running, it is the main cause.
4. ODBC and SRTP: res_odbc.so, res_config_odbc.so and res_srtp.so must be Running.
5. Transports: pjsip show transports; "No objects found" means transport-ws or transport-wss is not yet defined.
6. HTTP ports: http show status shows which address the HTTP and HTTPS server listens on (important for security, see the proxy step).

## Notes

- If module load res_pjsip_transport_websocket.so returns "Unable to load", the two lines "Registered SIP service WebSocket Transport Module" followed immediately by "Unregistered SIP service WebSocket Transport Module" in /var/log/asterisk/full indicate that chan_sip conflict.
- Put configuration lines (such as tlsenable=yes or [transport-wss]) inside the file, not the terminal; in the terminal they just become shell variables and no file changes.

## Check commands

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
<summary>📘 <b>Step 2: chan_sip conflict (Asterisk 16) — automatic</b></summary>

<div>

chan_sip registers the WebSocket protocol named sip for itself and disables the PJSIP WebSocket module. There is no need to turn chan_sip off: the script only sets websocket_enabled=no for chan_sip (in sip_general_custom.conf or the [general] section of sip.conf); chan_sip extensions and trunks stay intact. In Asterisk 20 and later chan_sip has been removed and this issue does not exist.

## Steps

1. The script performs this step itself; only a restart is needed (which the script does; a reload is not enough).
2. If you previously added the line noload => chan_sip.so with --disable-chan-sip, running the script again removes it so chan_sip trunks and extensions come back (symptom: "No channel type registered for SIP" in the log).
3. Manual (without the script): put the line websocket_enabled=no under [general] in sip_general_custom.conf and restart Asterisk.

## Notes

- --disable-chan-sip (noload) is only a last resort and disables all chan_sip extensions and trunks; do not use it on a PBX with a SIP trunk.
- Without a restart, websocket_enabled has no effect.

</div>
</details>


<a id="voip-guide-wp-script"></a>
<details>
<summary>📘 <b>Step 3: Run the preparation script</b></summary>

<div>

The pjsip-webrtc-setup.sh script is in the agent repository (irnoti/asterisk-agent) and runs on the PBX itself. With no options it completes the job: it assumes TLS is on a CDN, finds the public IP (behind NAT), writes the /ws proxy in Apache, keeps chan_sip intact, tests and fixes the problem of reading numbers from the database, opens the RTP range in the PBX's own firewall and restarts Asterisk. Every change is in a marked block, has a backup, and re-running is safe.

## Steps

1. Download the script on the PBX.
2. First just view the status: --check (nothing changes).
3. Then --dry-run: prints all changes and changes nothing.
4. No certificate, or TLS is on a CDN? Pass no options. Pass --cert and --key only when Asterisk itself terminates TLS.
5. Prerequisites (ODBC, mysql, python3) are checked before any change; if missing, the script stops without changing any file.
6. Asterisk HTTP is automatically bound to 127.0.0.1 so that /ari is not exposed to the network.
7. Real run (by default it restarts Asterisk and ongoing calls are dropped; use --no-restart to prevent this).
8. Read the "Needs your attention" output: any setting you had previously made by hand is left untouched and reported here.

## Notes

- What it changes: sip_general_custom.conf (websocket_enabled=no), http_custom.conf, /etc/httpd/conf.d/irnoti-ws.conf (proxy for /ws only), pjsip_irnoti_ws.conf or pjsip_irnoti_wss.conf with an include in pjsip_custom.conf (or pjsip.conf), rtp.conf (icesupport and [ice_host_candidates] with the public IP), the PBX's own firewall for the RTP range, a separate database and user (irnoti_pjsip) with the ps_* tables, /etc/odbc.ini and res_odbc.conf, sorcery.conf and extconfig.conf. With --disable-chan-sip: modules.conf.
- Prerequisites: the MySQL ODBC driver, the mysql client, access to raw.githubusercontent.com for the table file, and the database root password (on Issabel read from /etc/issabel.conf, otherwise --mysql-root-pass). Only for a version with no ready-made file does the script, with --no-prebuilt-schema or automatically, fall back to Asterisk migrations, which need python3 (with venv and pip) and access to downloads.asterisk.org; it also prepares these before changing any file.
- If your Asterisk version has no ready-made file and you have to install python3 on CentOS 7 with yum: mirrorlist.centos.org no longer exists and vault.centos.org returns 403 from some networks; put a mirror such as http://mirrors.aliyun.com/centos-vault/7.9.2009 in the repositories' baseurl, or generate the SQL elsewhere and pass it with --schema-sql.
- The database tables (ps_*) are prebuilt and kept in the agent repository (scripts/pjsip-schema): the script downloads the file for your Asterisk version (16.7.0, 16.30.1, 18.26.4, 20.21.0, 22.11.0), checks it against the SHA-256 pinned in the script itself and runs it only if it contains nothing but table creation. No python, yum or access to Asterisk source is needed on the PBX.
- In FreePBX/Issabel, http.conf is a symlink to a FreePBX file, and http_additional.conf (generated, with bindaddr=0.0.0.0 and tlsenable=yes) is included after it and wins. Our settings are written to http_custom.conf (the last include, untouched by Apply Config).
- Your manual PJSIP trunks and settings remain: sorcery reads from both pjsip.conf and the database.
- Reverting: remove the ";--- BEGIN irnoti-pjsip:… ---" blocks or restore the file from /var/lib/irnoti-asterisk/pjsip-backup/. The irnoti_pjsip database is separate and is removed with DROP DATABASE.

## Run

```
curl -fsSLO https://raw.githubusercontent.com/irnoti/asterisk-agent/main/scripts/pjsip-webrtc-setup.sh
sudo bash pjsip-webrtc-setup.sh --dry-run   # only shows
sudo bash pjsip-webrtc-setup.sh             # run (everything automatic)

# only when Asterisk itself terminates TLS:
sudo bash pjsip-webrtc-setup.sh --cert /root/fullchain.pem --key /root/privkey.pem

# status only:
sudo bash pjsip-webrtc-setup.sh --check
```

</div>
</details>


<a id="voip-guide-wp-cdn"></a>
<details>
<summary>📘 <b>TLS on a CDN: a proxy for /ws only</b></summary>

<div>

If TLS terminates on the CDN, no certificate is needed on the PBX: the browser connects to wss://domain/ws, the CDN decrypts it and hands a plain WebSocket to the PBX. Because Asterisk serves the /ari path (full control of the PBX) and /ws from one HTTP server, never expose it to the network; put a proxy in front of it that passes only /ws.

## Steps

1. Bind Asterisk HTTP to 127.0.0.1 and turn off its own HTTPS (tlsenable, port 8089), because it also serves /ari: the easiest way is the script's --bind-http-local option. Manually: in http_custom.conf (in FreePBX/Issabel; otherwise http.conf) add the two lines bindaddr=127.0.0.1 and tlsenable=no and run asterisk -rx "module reload http". Check with http show status that it is no longer 0.0.0.0.
2. Set up a proxy that passes only /ws: nginx (below), or if nginx cannot be installed (e.g. CentOS 7 without EPEL), the Apache already present in Issabel with mod_proxy_wstunnel (file /etc/httpd/conf.d/irnoti-ws.conf, sample in the run command).  Open port 8080 only to the CDN's own addresses. In Cloudflare, the origin over HTTP is reachable only on ports 80, 8080, 8880, 2052, 2082, 2086 and 2095, and WebSocket must be enabled for the domain.
3. Run the script with --behind-proxy: it creates transport-ws and checks that Asterisk is on 127.0.0.1.
4. In Admin → Providers, VoIP server: set sipDomain to the domain, sipWsUrl to wss://domain/ws (no port) and sipTransport to transport-ws.
5. Audio does not go through the CDN: the PBX must have a public IP and the RTP range (rtp.conf, UDP) must be open; behind NAT use external_media_address and external_signaling_address on the transport and stunaddr in rtp.conf.

## Notes

- By default nginx listens on port 80 and conflicts with the Issabel panel's Apache; replace its configuration file (after backing it up) with the minimal version below. We extend the Issabel panel's Apache (since it already works) only with a separate file in conf.d and a separate port, and do not change the panel's settings.
- Apache: after creating the file run httpd -t and service httpd reload; to test: curl -s -o /dev/null -w "%{http_code}" http://127.0.0.1:8080/ari/asterisk/info should return 403 (Apache) or 404 (nginx).
- WebSocket connection test from the PBX itself: curl -i -N -H "Connection: Upgrade" -H "Upgrade: websocket" -H "Sec-WebSocket-Version: 13" -H "Sec-WebSocket-Key: SGVsbG8gd29ybGQ=" -H "Sec-WebSocket-Protocol: sip" http://127.0.0.1:8080/ws should return 101 Switching Protocols.
- If registration also works with the default sipTransport (transport-wss), there is no need to change it.

## Proxy for /ws only

```
# --- Apache (file /etc/httpd/conf.d/irnoti-ws.conf; requires mod_proxy and mod_proxy_wstunnel: httpd -M | grep proxy) ---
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

# --- or nginx (file /etc/nginx/nginx.conf) ---
user nginx;
worker_processes 1;
pid /run/nginx.pid;
events { worker_connections 256; }
http {
  server_tokens off;
  server {
    listen 8080;
    location = /ws {
      proxy_pass http://127.0.0.1:8088/ws;   # get the actual port from http show status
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
<summary>📘 <b>TLS on Asterisk itself (certificate and key)</b></summary>

<div>

If you have no CDN, or the browser must connect directly to the PBX, Asterisk terminates TLS itself. The certificate must be valid for the browser.

## Steps

1. Point the domain's DNS record (without CDN proxy) to the PBX's IP and open the WSS port (default 8089).
2. Obtain the full-chain certificate (fullchain.pem) and private key (privkey.pem) in PEM format; e.g. from Let's Encrypt. A CDN "Origin" certificate is not valid for direct browser use. If you have a .pfx file: openssl pkcs12 -in file.pfx -nodes -out all.pem, then separate the certificate and key.
3. Run the script with --cert and --key; it checks that the key belongs to the certificate, copies the files to /etc/asterisk/keys/irnoti and configures http.conf.
4. In the provider: sipDomain is the domain and sipWsUrl is wss://domain:8089/ws.
5. Test: openssl s_client -connect domain:8089 -servername domain, and curl -skI https://domain:8089/httpstatus should return 200.

## Notes

- Port 8089 is the same HTTP server and also serves /ari; restrict it with a firewall or use the CDN mode with the /ws-only proxy.
- Behind NAT, set external_media_address and stunaddr for audio.

## Run

```
sudo bash pjsip-webrtc-setup.sh --cert /root/fullchain.pem --key /root/privkey.pem --dry-run
```

</div>
</details>


<a id="voip-guide-wp-platform"></a>
<details>
<summary>📘 <b>Step 4: Configure in IRNoti and test</b></summary>

<div>

After the PBX is ready, the VoIP server in the platform must know the softphone address. A web environment variable is no longer needed: the WebSocket address is taken from this same setting and is allowed in CSP only for the softphone page.

**Panel path:** "Softphone" (`/panel/voip/softphone`)

## Steps

1. Admin → Providers → this PBX's VoIP server: save sipDomain and sipWsUrl (and in CDN mode, sipTransport=transport-ws).
2. Check on the PBX: module show like pjsip_transport_websocket should be Running, pjsip show transports should show transport-ws or transport-wss, and odbc show should show irnoti-pjsip as Connected.
3. In the panel → Softphone, create an account and click "Connect phone"; the status should become "Ready", and on the PBX pjsip list endpoints should show that account.
4. Make a test call; in asterisk -rvvv, Stasis(irnoti,softphone,…) should execute and it should be recorded in "Call reports".

## Notes

- The ARI user must not be read_only, otherwise creating a browser account fails.
- The browser asks for microphone permission on the first call, and the page must be HTTPS.

</div>
</details>


<a id="voip-guide-wp-manual"></a>
<details>
<summary>📘 <b>Manual configuration without the script</b></summary>

<div>

If you don't want to run the script, put the same settings in the files (in FreePBX/Issabel in the *_custom.conf files so that Apply Config doesn't erase them). Be sure to create the ps_* tables with the official Asterisk migrations (contrib/ast-db-manage, alembic upgrade head) so the columns match your version exactly.

## Steps

1. http.conf: add the TLS-on-Asterisk settings (under [general]), or in CDN mode keep only bindaddr=127.0.0.1.
2. pjsip: define a transport (wss or ws).
3. rtp.conf: icesupport=yes.
4. res_odbc.conf and odbc.ini: create a DSN to the PJSIP database.
5. sorcery.conf and extconfig.conf: have PJSIP objects also read from the database (below).
6. Restart Asterisk.

## Sample settings

```
; http.conf (under [general]), only when Asterisk itself terminates TLS
tlsenable=yes
tlsbindaddr=0.0.0.0:8089
tlscertfile=/etc/asterisk/keys/irnoti/fullchain.pem
tlsprivatekey=/etc/asterisk/keys/irnoti/privkey.pem

; pjsip_custom.conf (or pjsip.conf)
[transport-wss]        ; behind a proxy: [transport-ws] with protocol=ws
type=transport
protocol=wss
bind=0.0.0.0

; rtp.conf (under [general])
icesupport=yes

; sorcery.conf
[res_pjsip]
endpoint=config,pjsip.conf,criteria=type=endpoint
endpoint=realtime,ps_endpoints
auth=config,pjsip.conf,criteria=type=auth
auth=realtime,ps_auths
aor=config,pjsip.conf,criteria=type=aor
aor=realtime,ps_aors

; extconfig.conf (under [settings])
ps_endpoints => odbc,irnoti-pjsip
ps_auths => odbc,irnoti-pjsip
ps_aors => odbc,irnoti-pjsip
```

</div>
</details>
