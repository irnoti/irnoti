# VoIP eğitimi: Kendi santralinizde softphone (PJSIP / WebRTC)

[← Tüm kategoriler](README.md) · [فارسی](../fa/voip-guide-webphone-pbx.md) · [English](../en/voip-guide-webphone-pbx.md) · [العربية](../ar/voip-guide-webphone-pbx.md) · **Türkçe** · [Русский](../ru/voip-guide-webphone-pbx.md)

<div>

Açmak için bir öğeye tıklayın.

</div>

<a id="voip-guide-wp-overview"></a>
<details>
<summary>📘 <b>Softphone nasıl çalışır ve neler gerektirir</b></summary>

<div>

Panel içindeki telefon kendini güvenli WebSocket (WSS) ile santralin PJSIP'ine kaydeder. Tarayıcı hesaplarını platform ARI ile oluşturur ve bunlar PJSIP veritabanında (realtime) saklanır. Santraliniz IRNoti üzerindeyse bu kısım hazırdır; kendi Asterisk'inizi bağladıysanız üzerinde birkaç ayar yapılmalıdır ve hazır betik bunları yapar.

**Paneldeki yol:** “Softphone” (`/panel/voip/softphone`)

## Adımlar

1. PJSIP etkin Asterisk 16 veya üzeri (sonraki adım nasıl görüleceğini gösterir).
2. chan_sip yüklü olmamalı: Asterisk 16'da chan_sip yüklüyken PJSIP'in WebSocket modülü ayağa kalkmaz.
3. TLS tek bir noktada sonlandırılmalı: ya CDN/proxy üzerinde (santralde sertifika olmadan) ya da geçerli sertifikayla doğrudan Asterisk üzerinde.
4. ps_endpoints, ps_auths ve ps_aors tabloları için ODBC sürücülü MySQL/MariaDB.
5. Santralin genel IP'sine RTP (UDP) aralığı açık olmalı: ses hiçbir zaman CDN'den geçmez.

## İpuçları

- Aynı santralde eski SIP dahilileri (chan_sip) varsa chan_sip'i kapatmak onları keser; bunu test sunucusunda deneyin veya IRNoti için ayrı bir Asterisk kurun.
- Platformun giden araması (Local/{number}@from-internal gibi arama kanalı) ayrıdır ve değişmez; softphone'un PJSIP'e yalnızca tarayıcı kaydı için ihtiyacı vardır.

</div>
</details>


<a id="voip-guide-wp-check"></a>
<details>
<summary>📘 <b>Adım 1: Santralin durumunu ölçün</b></summary>

<div>

Herhangi bir değişiklikten önce santralinizde neler olduğuna bakın. Tüm komutlar yalnızca okur, hiçbir şeyi değiştirmez. Hazır betik de --check seçeneğiyle bunları yapar.

## Adımlar

1. Sürüm: asterisk -rx "core show version" (16 veya üzeri).
2. PJSIP'in web soketi modülü: res_pjsip_transport_websocket.so Running durumunda olmalıdır. Not Running ise sonraki adıma bakın.
3. chan_sip: Running ise asıl etken odur.
4. ODBC ve SRTP: res_odbc.so, res_config_odbc.so ve res_srtp.so Running olmalıdır.
5. Taşıma katmanları (transport): pjsip show transports; “No objects found”, henüz transport-ws veya transport-wss tanımlanmadığı anlamına gelir.
6. HTTP portları: http show status, HTTP ve HTTPS sunucusunun hangi adreste dinlediğini gösterir (güvenlik için önemli, proxy adımına bakın).

## İpuçları

- module load res_pjsip_transport_websocket.so “Unable to load” hatası verirse, /var/log/asterisk/full içinde “Registered SIP service WebSocket Transport Module” ve hemen ardından “Unregistered SIP service WebSocket Transport Module” satırlarının görülmesi, o chan_sip çakışması demektir.
- Ayar satırlarını (tlsenable=yes veya [transport-wss] gibi) terminale değil dosyanın içine yazın; terminalde yalnızca kabuk değişkeni olurlar ve hiçbir dosya değişmez.

## Denetim komutları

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
<summary>📘 <b>Adım 2: chan_sip çakışması (Asterisk 16) — otomatik</b></summary>

<div>

chan_sip, sip adlı WebSocket protokolünü kendisi için kaydeder ve PJSIP'in WebSocket modülünü devre dışı bırakır. chan_sip'i kapatmaya gerek yoktur: betik yalnızca chan_sip için websocket_enabled=no ayarını koyar (sip_general_custom.conf içinde veya sip.conf dosyasının [general] bölümünde); chan_sip dahilileri ve trunk'ları sağlam kalır. Asterisk 20 ve üzerinde chan_sip kaldırılmıştır ve bu sorun yoktur.

## Adımlar

1. Bu adımı betik kendisi yapar; yalnızca bir restart gerekir (betik bunu yapar, reload yeterli değildir).
2. Daha önce --disable-chan-sip ile noload => chan_sip.so satırını eklediyseniz, betiği yeniden çalıştırmak onu kaldırır ve chan_sip trunk'ları ile dahilileri geri gelir (belirtisi: logda “No channel type registered for SIP”).
3. Elle (betiksiz): websocket_enabled=no satırını sip_general_custom.conf içinde [general] altına koyun ve Asterisk'i yeniden başlatın.

## İpuçları

- --disable-chan-sip (noload) yalnızca son çaredir ve tüm chan_sip dahilileri ile trunk'larını devre dışı bırakır; SIP trunk'ı olan santralde kullanmayın.
- Restart olmadan websocket_enabled etki etmez.

</div>
</details>


<a id="voip-guide-wp-script"></a>
<details>
<summary>📘 <b>Adım 3: Hazırlık betiğini çalıştırma</b></summary>

<div>

pjsip-webrtc-setup.sh betiği ajan deposundadır (irnoti/asterisk-agent) ve doğrudan santralde çalıştırılır. Hiçbir seçenek vermeden işi tamamlar: TLS'in CDN'de olduğunu varsayar, genel IP'yi (NAT arkasında) bulur, Apache'ye /ws proxy'sini yazar, chan_sip'i sağlam bırakır, veritabanından sayı okuma sorununu test edip giderir, santralin kendi güvenlik duvarında RTP aralığını açar ve Asterisk'i yeniden başlatır. Her değişiklik işaretli bir blok içindedir, yedeği vardır ve yeniden çalıştırmak güvenlidir.

## Adımlar

1. Betiği santrale indirin.
2. Önce yalnızca durumu görün: --check (hiçbir şey değişmez).
3. Ardından --dry-run: tüm değişiklikleri yazdırır ve hiçbir şeyi değiştirmez.
4. Sertifikanız yok mu veya TLS CDN'de mi? Hiçbir seçenek vermeyin. Yalnızca TLS'i Asterisk'in kendisi sonlandırıyorsa --cert ve --key verin.
5. Ön koşullar (ODBC, mysql, python3) herhangi bir değişiklikten önce denetlenir; yoksa betik hiçbir dosyayı değiştirmeden durur.
6. /ari ağdan erişilebilir olmasın diye Asterisk HTTP otomatik olarak 127.0.0.1 üzerine bağlanır.
7. Gerçek çalıştırma (varsayılan olarak Asterisk'i yeniden başlatır ve süren aramalar kesilir; bunu önlemek için --no-restart).
8. “Needs your attention” çıktısını okuyun: önceden elle yaptığınız her ayar dokunulmadan kalır ve burada raporlanır.

## İpuçları

- Neleri değiştirir: sip_general_custom.conf (websocket_enabled=no), http_custom.conf, /etc/httpd/conf.d/irnoti-ws.conf (yalnızca /ws proxy'si), pjsip_custom.conf (veya pjsip.conf) içine include ile pjsip_irnoti_ws.conf veya pjsip_irnoti_wss.conf, rtp.conf (icesupport ve genel IP ile [ice_host_candidates]), RTP aralığı için santralin kendi güvenlik duvarı, ps_* tablolu ayrı veritabanı ve kullanıcı (irnoti_pjsip), /etc/odbc.ini ve res_odbc.conf, sorcery.conf ve extconfig.conf. --disable-chan-sip ile: modules.conf.
- Ön koşullar: MySQL ODBC sürücüsü, mysql istemcisi, tablo dosyası için raw.githubusercontent.com erişimi ve veritabanı root parolası (Issabel'de /etc/issabel.conf'tan okunur, aksi halde --mysql-root-pass). Yalnızca hazır dosyası olmayan sürümlerde betik --no-prebuilt-schema ile veya otomatik olarak Asterisk migration'larına döner; bunlar python3 (venv ve pip ile) ve downloads.asterisk.org erişimi ister; bunları da herhangi bir dosyayı değiştirmeden önce hazırlar.
- Asterisk sürümünüzün hazır dosyası yoksa ve CentOS 7'ye python3'ü yum ile kurmanız gerekiyorsa: mirrorlist.centos.org artık yoktur ve vault.centos.org bazı ağlardan 403 döndürür; depoların baseurl'üne http://mirrors.aliyun.com/centos-vault/7.9.2009 gibi bir ayna koyun ya da SQL'i başka yerde oluşturup --schema-sql ile verin.
- Veritabanı tabloları (ps_*) önceden üretilmiştir ve ajan deposunda (scripts/pjsip-schema) tutulur: betik Asterisk sürümünüzün dosyasını (16.7.0, 16.30.1, 18.26.4, 20.21.0, 22.11.0) indirir, betiğin içinde sabitlenmiş SHA-256 ile karşılaştırır ve yalnızca tablo oluşturmaktan başka bir şey içermiyorsa çalıştırır. Santralde ne python ne yum ne de Asterisk kaynak koduna erişim gerekir.
- FreePBX/Issabel'de http.conf, FreePBX dosyasına giden bir symlink'tir ve http_additional.conf (üretilen, bindaddr=0.0.0.0 ve tlsenable=yes içeren) ondan sonra include edilir ve geçerli olan odur. Bizim ayarlarımız http_custom.conf içine yazılır (son include, Apply Config ile bozulmaz).
- Trunk'larınız ve elle yaptığınız PJSIP ayarları kalır: sorcery hem pjsip.conf'tan hem veritabanından okur.
- Geri alma: “;--- BEGIN irnoti-pjsip:… ---” bloklarını silin veya dosyayı /var/lib/irnoti-asterisk/pjsip-backup/ dizininden geri yükleyin. irnoti_pjsip veritabanı ayrıdır ve DROP DATABASE ile silinir.

## Çalıştırma

```
curl -fsSLO https://raw.githubusercontent.com/irnoti/asterisk-agent/main/scripts/pjsip-webrtc-setup.sh
sudo bash pjsip-webrtc-setup.sh --dry-run   # yalnızca gösterir
sudo bash pjsip-webrtc-setup.sh             # çalıştır (her şey otomatik)

# yalnızca TLS'i Asterisk'in kendisi sonlandırdığında:
sudo bash pjsip-webrtc-setup.sh --cert /root/fullchain.pem --key /root/privkey.pem

# yalnızca durum:
sudo bash pjsip-webrtc-setup.sh --check
```

</div>
</details>


<a id="voip-guide-wp-cdn"></a>
<details>
<summary>📘 <b>CDN'de TLS: yalnızca /ws için proxy</b></summary>

<div>

TLS CDN'de sonlandırılıyorsa santralde sertifika gerekmez: tarayıcı wss://alanadı/ws adresine bağlanır, CDN bunu açar ve santrale düz bir WebSocket verir. Asterisk /ari (santralin tam kontrolü) ve /ws yollarını aynı HTTP sunucusundan sunduğu için onu asla ağa açmayın; önüne yalnızca /ws'yi geçiren bir proxy koyun.

## Adımlar

1. Asterisk HTTP'yi 127.0.0.1 üzerine bağlayın ve kendi HTTPS'ini (tlsenable, 8089 portu) kapatın, çünkü o da /ari sunar: en kolay yol betiğin --bind-http-local seçeneğidir. Elle: http_custom.conf içine (FreePBX/Issabel'de; aksi halde http.conf) bindaddr=127.0.0.1 ve tlsenable=no satırlarını koyup asterisk -rx "module reload http" çalıştırın. http show status ile artık 0.0.0.0 olmadığını doğrulayın.
2. Yalnızca /ws'yi geçiren bir proxy kurun: nginx (aşağıda) veya nginx kurulamıyorsa (örneğin EPEL'siz CentOS 7) Issabel'deki mevcut Apache ile mod_proxy_wstunnel (/etc/httpd/conf.d/irnoti-ws.conf dosyası, örneği çalıştırma komutunda). 8080 portunu yalnızca CDN'in adreslerine açın. Cloudflare'de origin HTTP üzerinden yalnızca 80, 8080, 8880, 2052, 2082, 2086 ve 2095 portlarına bağlanır ve alan adı için WebSocket etkin olmalıdır.
3. Betiği --behind-proxy ile çalıştırın: transport-ws oluşturur ve Asterisk'in 127.0.0.1 üzerinde olduğunu denetler.
4. Yönetim ← Sağlayıcılar bölümünde VoIP sunucusu için: sipDomain alanına alan adını, sipWsUrl alanına wss://alanadı/ws (portsuz), sipTransport alanına transport-ws yazın.
5. Ses CDN'den geçmez: santralin genel IP'si olmalı ve RTP aralığı (rtp.conf, UDP) açık olmalıdır; NAT arkasında transport üzerinde external_media_address ve external_signaling_address, rtp.conf'ta stunaddr kullanın.

## İpuçları

- nginx varsayılan olarak 80 portunu dinler ve Issabel panelinin Apache'siyle çakışır; ayar dosyasını (yedek aldıktan sonra) aşağıdaki minimal sürümle değiştirin. Issabel panelinin Apache'sini (hâlihazırda çalıştığı için) yalnızca conf.d içinde ayrı bir dosya ve ayrı bir portla genişletiriz, panel ayarlarını değiştirmeyiz.
- Apache: dosyayı oluşturduktan sonra httpd -t çalıştırın ve service httpd reload yapın; test için: curl -s -o /dev/null -w "%{http_code}" http://127.0.0.1:8080/ari/asterisk/info 403 (Apache) veya 404 (nginx) döndürmelidir.
- Santralin kendisinden WebSocket bağlantı testi: curl -i -N -H "Connection: Upgrade" -H "Upgrade: websocket" -H "Sec-WebSocket-Version: 13" -H "Sec-WebSocket-Key: SGVsbG8gd29ybGQ=" -H "Sec-WebSocket-Protocol: sip" http://127.0.0.1:8080/ws 101 Switching Protocols döndürmelidir.
- Varsayılan sipTransport (transport-wss) ile de kayıt yapılabiliyorsa değiştirmeye gerek yoktur.

## Yalnızca /ws için proxy

```
# --- Apache (/etc/httpd/conf.d/irnoti-ws.conf dosyası; mod_proxy ve mod_proxy_wstunnel gerektirir: httpd -M | grep proxy) ---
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

# --- veya nginx (/etc/nginx/nginx.conf dosyası) ---
user nginx;
worker_processes 1;
pid /run/nginx.pid;
events { worker_connections 256; }
http {
  server_tokens off;
  server {
    listen 8080;
    location = /ws {
      proxy_pass http://127.0.0.1:8088/ws;   # gerçek portu http show status çıktısından alın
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
<summary>📘 <b>Asterisk üzerinde TLS (sertifika ve anahtar)</b></summary>

<div>

CDN'iniz yoksa veya tarayıcının santrale doğrudan bağlanması gerekiyorsa TLS'i Asterisk kendisi sonlandırır. Sertifika tarayıcı için geçerli olmalıdır.

## Adımlar

1. Alan adının DNS kaydını (CDN proxy'si olmadan) santralin IP'sine yönlendirin ve WSS portunu (varsayılan 8089) açın.
2. PEM biçiminde tam zincir sertifikasını (fullchain.pem) ve özel anahtarı (privkey.pem) alın; örneğin Let's Encrypt. CDN'e özel “Origin” sertifikası doğrudan tarayıcı için geçerli değildir. .pfx dosyanız varsa: openssl pkcs12 -in file.pfx -nodes -out all.pem çalıştırıp sertifika ile anahtarı ayırın.
3. Betiği --cert ve --key ile çalıştırın; anahtarın sertifikaya ait olduğunu denetler, dosyaları /etc/asterisk/keys/irnoti dizinine kopyalar ve http.conf'u ayarlar.
4. Sağlayıcıda: sipDomain alan adı ve sipWsUrl ise wss://alanadı:8089/ws olmalıdır.
5. Test: openssl s_client -connect alanadı:8089 -servername alanadı ve curl -skI https://alanadı:8089/httpstatus 200 döndürmelidir.

## İpuçları

- 8089 portu aynı HTTP sunucusudur ve /ari'yi de sunar; güvenlik duvarıyla sınırlayın veya yalnızca /ws proxy'li CDN modunu kullanın.
- NAT arkasında ses için external_media_address ve stunaddr ayarlayın.

## Çalıştırma

```
sudo bash pjsip-webrtc-setup.sh --cert /root/fullchain.pem --key /root/privkey.pem --dry-run
```

</div>
</details>


<a id="voip-guide-wp-platform"></a>
<details>
<summary>📘 <b>Adım 4: IRNoti'de ayarlama ve test</b></summary>

<div>

Santral hazır olduktan sonra platformdaki VoIP sunucusunun softphone adresini bilmesi gerekir. Artık web ortam değişkenine gerek yoktur: WebSocket adresi bu ayardan alınır ve yalnızca softphone sayfası için CSP'de izin verilir.

**Paneldeki yol:** “Softphone” (`/panel/voip/softphone`)

## Adımlar

1. Yönetim ← Sağlayıcılar ← bu santralin VoIP sunucusu: sipDomain ve sipWsUrl (CDN modunda ayrıca sipTransport=transport-ws) değerlerini kaydedin.
2. Santralde denetleyin: module show like pjsip_transport_websocket Running, pjsip show transports transport-ws veya transport-wss, odbc show ise irnoti-pjsip'i Connected göstermelidir.
3. Panel ← Softphone bölümünde bir hesap oluşturun ve “telefonu bağla”ya basın; durum “hazır” olmalı ve santralde pjsip list endpoints bu hesabı göstermelidir.
4. Bir test araması yapın; asterisk -rvvv içinde Stasis(irnoti,softphone,…) çalışmalı ve arama “Arama raporları” bölümüne kaydedilmelidir.

## İpuçları

- ARI kullanıcısı read_only olmamalıdır, aksi halde tarayıcı hesabı oluşturma hata verir.
- Tarayıcı ilk aramada mikrofon izni ister ve sayfa HTTPS olmalıdır.

</div>
</details>


<a id="voip-guide-wp-manual"></a>
<details>
<summary>📘 <b>Betiksiz elle yapılandırma</b></summary>

<div>

Betiği çalıştırmak istemiyorsanız aynı ayarları dosyalara siz koyun (FreePBX/Issabel'de Apply Config ile silinmesin diye *_custom.conf dosyalarına). ps_* tablolarını, sütunlar sürümle tam olarak aynı olsun diye mutlaka Asterisk'in resmi migration'larıyla (contrib/ast-db-manage, alembic upgrade head) oluşturun.

## Adımlar

1. http.conf: Asterisk üzerinde TLS modu ayarlarını ([general] altına) koyun veya CDN modunda yalnızca bindaddr=127.0.0.1 bırakın.
2. pjsip: bir transport (wss veya ws) tanımlayın.
3. rtp.conf: icesupport=yes.
4. res_odbc.conf ve odbc.ini: PJSIP veritabanına bir DSN oluşturun.
5. sorcery.conf ve extconfig.conf: PJSIP nesneleri veritabanından da okunsun (aşağıda).
6. Asterisk'i yeniden başlatın.

## Örnek ayarlar

```
; http.conf ([general] altında), yalnızca TLS'i Asterisk'in kendisi sonlandırdığında
tlsenable=yes
tlsbindaddr=0.0.0.0:8089
tlscertfile=/etc/asterisk/keys/irnoti/fullchain.pem
tlsprivatekey=/etc/asterisk/keys/irnoti/privkey.pem

; pjsip_custom.conf (veya pjsip.conf)
[transport-wss]        ; proxy arkasında: protocol=ws ile [transport-ws]
type=transport
protocol=wss
bind=0.0.0.0

; rtp.conf ([general] altında)
icesupport=yes

; sorcery.conf
[res_pjsip]
endpoint=config,pjsip.conf,criteria=type=endpoint
endpoint=realtime,ps_endpoints
auth=config,pjsip.conf,criteria=type=auth
auth=realtime,ps_auths
aor=config,pjsip.conf,criteria=type=aor
aor=realtime,ps_aors

; extconfig.conf ([settings] altında)
ps_endpoints => odbc,irnoti-pjsip
ps_auths => odbc,irnoti-pjsip
ps_aors => odbc,irnoti-pjsip
```

</div>
</details>
