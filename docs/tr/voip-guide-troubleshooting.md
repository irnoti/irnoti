# VoIP eğitimi: Arama sorunlarını giderme

[← Tüm kategoriler](README.md) · [فارسی](../fa/voip-guide-troubleshooting.md) · [English](../en/voip-guide-troubleshooting.md) · [العربية](../ar/voip-guide-troubleshooting.md) · **Türkçe** · [Русский](../ru/voip-guide-troubleshooting.md)

<div>

Açmak için bir öğeye tıklayın.

</div>

<a id="voip-guide-ts-agent"></a>
<details>
<summary>📘 <b>Ajan çevrimiçi olmuyor veya 404 hatası veriyor</b></summary>

<div>

Kurulumdan sonra ajan panelde “çevrimiçi” olmadıysa veya kurulum hatayla bittiyse, çoğu zaman nedeni aşağıdakilerden biridir.

## Adımlar

1. “HTTP 404 … /v1/api/v1/agent/hello” hatası, --api adresinin /v1 ile bittiği anlamına gelir. Kurulum komutunu kök adresle (https://api.irnoti.com) yeniden çalıştırın.
2. 401/403 hatası token'ın yanlış veya iptal edilmiş olduğunu gösterir; “Yönetim ← VoIP” sayfasında “yeni token”a basıp yeni komutu çalıştırın.
3. Hizmet çalışmıyorsa: systemctl status irnoti-asterisk ve journalctl -u irnoti-asterisk -n 50 --no-pager çıktısına bakın.
4. Ajan çevrimiçi ama “ARI bağlı” değilse: asterisk -rx "ari show users" irnoti kullanıcısını, asterisk -rx "ari show apps" irnoti uygulamasını göstermelidir. Göstermiyorsa kurulumu yeniden çalıştırın.
5. Sunucunun api.irnoti.com adresine 443 üzerinden giden erişimi olmalıdır: curl -sS https://api.irnoti.com/ yanıt vermelidir.

## İpuçları

- Sunucuda gelen port açmaya gerek yoktur; yalnızca giden HTTPS bağlantısı gerekir.

</div>
</details>


<a id="voip-guide-ts-busy"></a>
<details>
<summary>📘 <b>Aradıktan sonra meşgul tonu geliyor</b></summary>

<div>

Meşgul tonu, aramanın santrale ulaştıktan sonra bir yerde kesildiği anlamına gelir. İlk iş aramanın nereye gittiğine bakmaktır.

## Adımlar

1. Aramadan sonra şu komutu çalıştırın: grep -n "irnoti-inbound\|from-pstn-legacy\|invalid extension" /var/log/asterisk/full | tail -10 | cut -c1-200.
2. Stasis(irnoti,inbound,…) ve hemen ardından Goto(from-pstn-legacy…) ile invalid extension görürseniz: arama IRNoti'ye ulaşmış ama IRNoti kabul etmemiştir. Numarayı “VoIP hat ve numara satışı” bölümünde denetleyin: durum “satıldı”, sahibi var, son kullanma tarihi ileride ve “Numaralarım” bölümünde akış açık ve kaydedilmiş olmalı.
3. irnoti-inbound içeren hiçbir satır yoksa: arama IRNoti'ye hiç ulaşmamıştır. Issabel'deki Inbound Route'u ve hedefini (2. adım) denetleyin ve Apply Config'e basmış olduğunuzdan emin olun.
4. Dial(...) trunk'a gitmiş ve 486 Busy veya 480 dönmüşse: sorun giden hattadır; hattın kredisini ve izinli olup olmadığını denetleyin.
5. Ajan ayarlarındaki “akışı olmayan numara için varsayılan bağlam”, sunucuda gerçekten var olan bir bağlam olmalı veya boş kalmalıdır; var olmayan bir ad yazarsanız akışsız aramalar her zaman meşgul tonu alır.

## İpuçları

- Bir aramanın tam yolunu görmek için: asterisk -rvvv açık bırakıp aynı anda arayın; her dialplan komutu anında yazdırılır.

## Hızlı denetim

```
asterisk -rx "ari show apps"
asterisk -rx "dialplan show irnoti-inbound"
grep -n "irnoti-inbound" /etc/asterisk/extensions_additional.conf
```

</div>
</details>


<a id="voip-guide-ts-nodial"></a>
<details>
<summary>📘 <b>Arama IRNoti'ye ulaşıyor ama hedef telefon çalmıyor</b></summary>

<div>

Yani gelen taraf sağlamdır, sorun giden aramada.

## Adımlar

1. Logda şu satırı bulun: grep -n "ari/channels?endpoint" /var/log/asterisk/full | tail -2. endpoint değeri, ajan ayarlarında kaydettiğiniz değerle aynı olmalıdır.
2. Santralde PJSIP olmadığı halde hâlâ PJSIP/…@trunk görüyorsanız: ajan ayarlarında arama kanalını değiştirip kaydedin ve bir dakika bekleyin (4. adım).
3. Local/…@from-internal görüyorsanız: aynı aramanın logunda grep -E "Dial\(|DIALSTATUS|Got SIP response", trunk'ın ne yanıt verdiğini gösterir.
4. 486 Busy, 403 Forbidden veya 402 Payment Required, operatörün giden hattı kabul etmediği anlamına gelir; krediyi, giden aramaya izin verilip verilmediğini ve Route CID'yi denetleyin.
5. Paneldeki iki yönlü aramada kendi telefonunuz çalıp hedef çalmadıysa ve logda DIALSTATUS=CHANUNAVAIL görüyorsanız, genellikle giden hat tek kanallıdır (ilk kanalı telefonunuz almış, ikinci kanal boş değil) veya ajanın dialplan'i hâlâ eski kanalı taşıyordur: asterisk -rx "dialplan show irnoti-outbound" Dial(Local/${EXTEN}@from-internal,60) göstermelidir. Tek kanallı hat için, iki yönlü arama devre dışı kalsın diye ajan ayarlarında kapasiteyi 1 yapın.
6. Dial trunk'a gittiyse ve operatörün “aboneye ulaşılamıyor” mesajı çalındıysa: hedef telefon kapalı, kapsama dışında veya yönlendirilmiştir. Başka bir cep telefonu deneyin.

## İpuçları

- Yalnızca bir hattınızın giden aramaya izni varsa Outbound Route'ta o trunk'ı ilk sıraya koyun ve Route CID'yi o hattın numarasına ayarlayın.

## Bir aramanın çevirme sonucu

```
grep -n "Called SIP\|DIALSTATUS\|Got SIP response\|is ringing\|is busy" /var/log/asterisk/full | tail -10 | cut -c1-200
```

</div>
</details>


<a id="voip-guide-ts-time"></a>
<details>
<summary>📘 <b>Kurulumdan sonra sunucu saati ve güvenlik</b></summary>

<div>

Logları okumak ve raporlarla eşleştirmek için sunucu saatinin doğru olması gerekir. Kurulumdan sonra birkaç güvenlik işlemi de yapılmalıdır.

## Adımlar

1. Saati Tahran'a ayarlayın: timedatectl set-timezone Asia/Tehran ve otomatik eşitlemeyi açın: timedatectl set-ntp true (hata verirse: yum install -y chrony && systemctl enable --now chronyd).
2. Asterisk'in yeni saati okuması için etkin arama yokken yeniden başlatın: asterisk -rx "core restart when convenient". Yeniden başlatma süren aramaları keser.
3. Trunk kayıt parolasını bir yerde (sohbet, destek talebi, ekran görüntüsü) gösterdiyseniz operatör panelinden değiştirin, Issabel'de Trunks bölümüne yeni parolayı girip Apply Config'e basın.
4. Ajan token'ı sızdıysa veya gösterildiyse “Yönetim ← VoIP” sayfasında “yeni token” ile değiştirin ve yeni kurulum komutunu sunucuda çalıştırın.
5. Test bittikten sonra deneme hedeflerini eski haline getirin (örneğin numara önceden IVR'ye gidiyorsa Issabel'de hedefini geri alın).

## İpuçları

- IRNoti veritabanında tarihler UTC olarak saklanır ve panelde Celali (Şemsi) takvimle gösterilir; bu yüzden santral sunucusunun saati yalnızca o sunucunun loglarını etkiler.

## Saat komutları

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
<summary>📘 <b>Panel içindeki telefon bağlanmıyor veya ses yok</b></summary>

<div>

“Başarısız” durumu veya sesin olmaması neredeyse her zaman santral ayarından kaynaklanır. Belirtiye göre ilerleyin.

**Paneldeki yol:** “Softphone” (`/panel/voip/softphone`)

## Adımlar

1. “Başarısız” durumu ve tarayıcı konsolunda WebSocket hatası: sipWsUrl yanlıştır, port veya proxy kapalıdır ya da sertifika o alan adı için geçerli değildir. CDN'e özel Origin sertifikası doğrudan tarayıcı için geçerli değildir; TLS'i CDN'de sonlandırın (CDN adımı).
2. module load res_pjsip_transport_websocket.so “Unable to load” veriyor: chan_sip hâlâ yüklüdür; noload'dan sonra Asterisk yeniden başlatılmalıdır, reload yeterli değildir.
3. odbc show, irnoti-pjsip için “Number of active connections: 0” ve “Last fail connection attempt” gösteriyor: MySQL ODBC sürücüsünün 5. sürümü kendi kütüphanesini kullanır ve Socket= olmadan /tmp/mysql.sock dosyasını arar. Soket yolunu SELECT @@socket ile bulun, /etc/odbc.ini içinde [irnoti-pjsip] altına Socket=yol satırını koyun (yeni betik kendisi yazar) ve asterisk -rx "module reload res_odbc.so" çalıştırın; olmazsa res_odbc.conf içindeki Database=, kullanıcı ve parolaya ve /var/log/asterisk/full dosyasına bakın.
4. Kayıt yapılamıyor (401 veya 403): “yeni parola”ya basıp yeniden bağlanın; santralde pjsip list endpoints ve odbc show çıktısına bakın.
5. Hesap oluşturma hata veriyor (softphone_unavailable veya 502): VoIP sunucu ayarında sipDomain ve sipWsUrl yoktur, ajan/ARI erişilemezdir ya da ARI kullanıcısı salt okunurdur.
6. Logda “Unknown column” veya ps_endpoints hatası: ps_* tabloları aynı sürümün resmi Asterisk migration'ı ile oluşturulmamıştır.
7. Kayıt oluyor ama hiç ses yok (panelde “ses yolu açılamadı” mesajı gelir): ses CDN'den geçmez, doğrudan santralin genel IP'sine gider. Yönlendiricide (örneğin MikroTik: IP ← Firewall ← NAT, chain=dstnat) rtpstart ile rtpend aralığını (varsayılan 10000-20000) udp (tcp değil) protokolüyle genel IP'den santralin iç IP'sine yönlendirin; betik sonunda aynı kuralı yazdırır. Yönlendiricinin birden fazla genel IP'si varsa santralin sesi de aynı IP'den çıkmalıdır (aynı RTP aralığında udp için to-addresses=genel-IP ile, masquerade'in üstünde bir srcnat kuralı), aksi halde tarayıcının NAT'ı başka IP'den gelen paketleri atar ve yalnızca sizin sesiniz karşıya gider; panelde “santralden hiç ses gelmiyor” mesajı görünür. Santralin kendi güvenlik duvarını betik açar. rtp.conf içinde icesupport=yes ve “iç-IP => genel-IP” ile [ice_host_candidates] bulunmalıdır (betik --public-ip ile veya otomatik algılayarak yazar).
8. Tarayıcı mikrofon istemiyor veya “mikrofon izni verilmedi” mesajı geliyor: sayfa HTTPS olmalı, sitenin mikrofon izni engellenmemiş olmalı ve bir mikrofon (veya kulaklık) bağlı ve Windows'ta etkin olmalıdır (JsSIP her mikrofon hatasını bu mesajla gösterir). Tarayıcı Console'unda: navigator.mediaDevices.getUserMedia({audio:true}).catch(e=>console.log(e.name)).
9. Arama “SIP Failure Code” veya 500 hatası veriyor ve logda “Unable to retrieve PJSIP transport transport-wss” var: sunucunun sipTransport değeri transport-ws değildir ya da ARI kullanıcısı/ajan hesabı ayardan önce oluşturmuştur; sipTransport'u düzeltip “yeni parola”ya basın.
10. Logda “Session timer minimum expires time must be 90” veya “Incompatible SDP”: Asterisk ps_endpoints sayılarını 0 okuyordur (ODBC sürücüsü). Betik bunu test edip otomatik giderir: yeniden çalıştırın.
11. Giden arama “No channel type registered for SIP” veriyor: chan_sip noload ile kapatılmıştır; geri gelmesi için betiği yeniden çalıştırın.
12. FreePBX/Issabel'de Apply Config'ten sonra ayarlar silindi: blokları *_custom.conf dosyalarına (http_custom.conf ve pjsip_custom.conf gibi) taşıyın.

## İpuçları

- Betiğin her değişikliğinin yedeği vardır: /var/lib/irnoti-asterisk/pjsip-backup/. Mevcut durumu --check ile görün.

## Hızlı denetim

```
asterisk -rx "module show like pjsip_transport_websocket"
asterisk -rx "pjsip show transports"
asterisk -rx "pjsip list endpoints"
asterisk -rx "odbc show"
asterisk -rx "http show status"
```

</div>
</details>
