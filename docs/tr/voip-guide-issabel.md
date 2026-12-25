# VoIP eğitimi: Issabel / FreePBX ile eksiksiz kurulum (adım adım)

[← Tüm kategoriler](README.md) · [فارسی](../fa/voip-guide-issabel.md) · [English](../en/voip-guide-issabel.md) · [العربية](../ar/voip-guide-issabel.md) · **Türkçe** · [Русский](../ru/voip-guide-issabel.md)

<div>

Açmak için bir öğeye tıklayın.

</div>

<a id="voip-guide-pbx-check"></a>
<details>
<summary>📘 <b>Adım 0: Başlamadan önce sunucunuzu tanıyın</b></summary>

<div>

Sonraki adımlar iki şeye bağlıdır: santraliniz Issabel/FreePBX mi yoksa yalın Asterisk mi ve trunk'larınız PJSIP türünde mi yoksa (daha eski olan) chan_sip mi. Bu ikisini birkaç basit komutla öğrenirsiniz. Tüm komutları santral sunucusunda root kullanıcısıyla çalıştırın.

## Adımlar

1. SSH ile santral sunucusuna bağlanın (örneğin PuTTY veya terminal ile) ve root kullanıcısına geçin.
2. Asterisk sürümüne bakın: asterisk -V. 16 ve üzeri sürümlerde sorun yoktur.
3. PJSIP trunk'larını görün: asterisk -rx "pjsip show endpoints". Yalnızca dummy_endpoint adlı tek bir öğe varsa PJSIP kullanılmıyor demektir.
4. chan_sip trunk'larını görün: asterisk -rx "sip show peers". Her trunk'ın adı (asiatech-6838 gibi) ve son sütundaki OK durumu önemlidir.
5. Hiçbiri trunk göstermiyorsa trunk'lar henüz tanımlanmamıştır ve önce Issabel panelinde “PBX ← PBX Configuration ← Trunks” bölümünden oluşturulmalıdır.
6. Trunk kayıtlarının kurulu olduğundan emin olun: asterisk -rx "sip show registry" State sütununda her trunk için Registered göstermelidir.
7. Sunucu saatini denetleyin: timedatectl. Saat dilimi Asia/Tehran olmalıdır (ayar kılavuzu bu sayfanın “Sunucu saati ve güvenlik” bölümündedir).

## İpuçları

- Trunk'larınız chan_sip ise “giden arama” adımında Local/{number}@from-internal kullanılır; PJSIP ise PJSIP/{number}@trunk-adı kullanılır.
- Tarayıcıdaki softphone yalnızca PJSIP üzerinde çalışır; chan_sip santrali ayrı bir ayar gerektirir.
- Her komutu aynen kopyalayın ve devam etmeden önce çıktısını okuyun. Unable to connect benzeri bir şey görürseniz Asterisk çalışmıyor demektir: systemctl status asterisk.

## Denetim komutlarının özeti

```
asterisk -V
asterisk -rx "pjsip show endpoints"
asterisk -rx "sip show peers"
asterisk -rx "sip show registry"
timedatectl
```

</div>
</details>


<a id="voip-guide-pbx-agent"></a>
<details>
<summary>📘 <b>Adım 1: Ajan oluşturma ve sunucuya kurma</b></summary>

<div>

Ajan (agent), santrale kurulan ve IRNoti ile otomatik olarak iletişim kuran küçük bir programdır. Bu işlemi yalnızca sistem yöneticisi yapar ve sunucuda yeni bir port açılmaz.

**Paneldeki yol:** “Asterisk ajanları (yönetim)” (`/admin/voip`)

## Adımlar

1. “Yönetim ← VoIP” sayfasına gidin ve “Asterisk sunucu Agent'ları” bölümünde “Yeni Agent”a tıklayın.
2. İstediğiniz bir ad verin (örneğin sunucu adı). “Arama için trunk kanalı” alanında şimdilik varsayılan değeri bırakın; 4. adımda düzelteceğiz.
3. Oluşturduktan sonra kurulum komutunu ve token'ı bir kez görürsünüz. Kopyalayın; token sonradan tekrar gösterilmez (yeni token için “yeni token”a basın).
4. Santral sunucusunda root ile kurulum komutunu çalıştırın. Çıktının sonu “installed” ise ve hata yoksa adım tamamdır.
5. Hizmeti denetleyin: systemctl status irnoti-asterisk, active (running) göstermeli ve logda connected to the API mesajını görmelisiniz.
6. “Yönetim ← VoIP” sayfasına dönüp sayfayı yenileyin. Ajan kartında iki yeşil etiket olmalıdır: “çevrimiçi” ve “ARI bağlı”.

## İpuçları

- Kurulum sırasında POST /hello için 404 hatası görürseniz --api adresi yanlıştır: yalnızca https://api.irnoti.com (/v1 olmadan) doğrudur. Panelde gösterilen komut bundan sonra kendiliğinden doğru üretilir.
- Eski sunuculardaki (CentOS 7) “Unknown lvalue ReadWritePaths” uyarısı zararsızdır; yalnızca isteğe bağlı bir güvenlik kısıtlaması uygulanmaz.
- Asıl kurulumdan önce yalnızca ön izleme almak için komutu --dry-run ile çalıştırabilirsiniz.
- Kurulum, değiştirilen dosyaların yedeğini alır ve bir şey bozulursa geri yükler.

## Sunucuya kurulumdan sonra (denetim)

```
systemctl status irnoti-asterisk
asterisk -rx "ari show apps"      # irnoti görünmeli
asterisk -rx "dialplan show irnoti-inbound"
```

</div>
</details>


<a id="voip-guide-pbx-inbound"></a>
<details>
<summary>📘 <b>Adım 2: Trunk'ın gelen aramasını IRNoti'ye bağlama (Issabel)</b></summary>

<div>

Ajan irnoti-inbound adlı bir bağlam (context) oluşturdu. IRNoti'nin yanıtlamasını istediğiniz her gelen numara Issabel'de bu hedefe gitmelidir. Önce bir “özel hedef” oluşturur, sonra gelen numarayı ona bağlarsınız. Bu işlemler dosya düzenleyerek değil, Issabel web arayüzünden yapılır.

## Adımlar

1. Issabel web paneline girin (https://sunucu-IP adresi) ve menüden “PBX ← PBX Configuration” sayfasını açın.
2. Sağdaki listede Advanced bölümü altında “Custom Destinations”a, ardından “Add Custom Destination”a tıklayın.
3. Custom Destination alanına tam olarak şunu yazın: irnoti-inbound,${EXTEN},1 (virgüllerle, boşluksuz). Description alanına IRNoti yazın. Submit Changes'e basın.
4. Aynı listede Inbound Call Control altında “Inbound Routes”a tıklayın. Numaranız için bir yönlendirme varsa onu açın; yoksa “Add Incoming Route”a basın.
5. DID Number alanına numarayı baştaki sıfır olmadan yazın (örneğin 2191018506); İranlı operatörler numarayı genellikle sıfırsız gönderir. IRNoti 02191018506 ve 2191018506 biçimlerinin ikisini de kabul eder.
6. Sayfanın altında Set Destination altında ilk listeyi Custom Destinations yapın ve ikinci listeden IRNoti'yi seçin.
7. Submit'e basın, ardından sayfanın üstündeki kırmızı Apply Config düğmesine basıp onaylayın.
8. Değişikliğin uygulandığını sunucuda denetleyin: grep -n "irnoti-inbound" /etc/asterisk/extensions_additional.conf numaranız için bir Goto satırı göstermelidir.

## İpuçları

- Kullanımdaki bir numaranın hedefini değiştirmeden önce geri alabilmek için eski hedefini (örneğin IVR veya dahili) not edin. Set Destination'da Error kelimesini görürseniz eski hedef Issabel'de geçerli değildir; Clear Destination & Submit ile temizleyebilirsiniz.
- extensions_additional.conf ve extensions_override_*.conf dosyalarını Issabel kendisi üretir; elle düzenlemeyin, çünkü sonraki Apply Config ile silinir.
- Gelen numara trunk üzerinde from-trunk bağlamıyla tanımlıysa (Issabel'in olağan durumu) bu Inbound Route yeterlidir ve trunk dosyasını değiştirmeye gerek yoktur. Trunk'ın bağlamını asterisk -rx "sip show peer trunk-adı" | grep -i context ile görün.

## Özel hedef değeri

```
irnoti-inbound,${EXTEN},1
```

</div>
</details>


<a id="voip-guide-pbx-number"></a>
<details>
<summary>📘 <b>Adım 3: Numarayı IRNoti'de kaydetme ve satın alma</b></summary>

<div>

Aramalarının kullanıcının akışına ulaşması için numara IRNoti'de tanımlanmalı ve bir kullanıcıya satılmalıdır. Sahibi olmayan veya açık bir akışı bulunmayan numara aramayı santrale geri gönderir.

**Paneldeki yol:** “VoIP hat ve numara satışı (yönetim)” (`/admin/line-sales`)

## Adımlar

1. Yönetici: “Yönetim ← VoIP hat ve numara satışı” sayfasını açın ve “VoIP numaraları” bölümünde “Özel liste”ye tıklayın.
2. Numarayı yazın (boşluksuz, örneğin 2191018506 veya 02191018506), bir başlık verin, satış fiyatını (riyal) ve dönem süresini girin. Fiyat boş kalırsa numara yalnızca kaydedilir ve satışta olmaz.
3. “VoIP sunucusu” listesinden sunucunuzu (ajanı) seçin. Bu alan isteğe bağlıdır ve sonradan her satırın “sunucu” sütunundan da değiştirilebilir.
4. “Mağazaya ekle”ye tıklayın; “1 öğe eklendi” mesajı görünmelidir.
5. Kullanıcı: kendi hesabınızla panelde “VoIP numarası”nı açın ve numarayı satın alın (cüzdandan). Satın aldıktan sonra “Numaralarım” bölümünde etkin görünmelidir.
6. Kullanıcı: “Numaralarım — gelen arama” (/panel/voip/inbound) bölümünde numaranın kartını bulun, hedefi (örneğin bir cep numarası) girin, akışı açın ve kaydedin.

## İpuçları

- Numara 0'lı kaydedilmiş ve operatör 0'sız gönderiyorsa (veya tersi) sorun yoktur: IRNoti her iki biçimi ve 98, +98, 0098 biçimlerini aynı kabul eder.
- Arama IRNoti'ye ulaşıyor ama “geri veriliyor”sa sırayla denetleyin: numara “satıldı” durumunda, son kullanma tarihi geçmemiş, bir sahibi var ve akışı açık ve kaydedilmiş.
- Her numaranın fiyatı ve yenilemesi sonradan aynı sayfadan değiştirilebilir; bir numara serisi için toplu fiyatlandırma da vardır.

</div>
</details>


<a id="voip-guide-pbx-outbound"></a>
<details>
<summary>📘 <b>Adım 4: Giden arama (arama kanalı ve trunk)</b></summary>

<div>

Akışınız “bu numarayı ara” dediğinde IRNoti, numarayı hangi Asterisk kanalından çevireceğini bilmelidir. Bu ayar, ajan ayarlarındaki “Arama için trunk kanalı”dır ve santralinizin türüne bağlıdır.

**Paneldeki yol:** “Asterisk ajanları (yönetim)” (`/admin/voip`)

## Adımlar

1. Santraliniz Issabel/FreePBX ise (önerimiz): değeri Local/{number}@from-internal yapın. Bu durumda çevirme Issabel'in kendi Outbound Routes'undan geçer ve kendi dahilileriniz gibi doğru trunk'tan çıkar. Operatörün numara biçimini kendiniz tahmin etmeniz gerekmez.
2. PJSIP'li yalın Asterisk'iniz varsa: PJSIP/{number}@trunk-endpoint-adı.
3. chan_sip'li yalın Asterisk'iniz varsa: SIP/trunk-adı/{number}.
4. “Yönetim ← VoIP” sayfasında ajan kartında “Ayarlar”a tıklayın, “Arama için trunk kanalı” alanını değiştirip “Kaydet”e basın. {number} ifadesini mutlaka koruyun.
5. Değişikliğin uygulanması için bir dakikaya kadar bekleyin.
6. Issabel'de: “PBX Configuration ← Outbound Routes” sayfasını açın ve hedef numara kalıbını (örneğin cep) yakalayan yönlendirmeyi bulun. Trunk Sequence for Matched Routes bölümünde giden araması olan ve kredisi bulunan trunk'ı ilk sıraya koyun, Submit ve Apply Config'e basın.
7. “Route CID” doluysa aramanın çıktığı hattın numarasıyla uyumlu hale getirin; bazı hatlar yalnızca kendi numarasıyla giden aramaya izin verir.
8. Hat kapasitesini belirtin: giden hattınız tek kanallıysa ajan ayarlarında “giden hattın eşzamanlı kanal sayısı” alanını 1 yapın. Paneldeki iki yönlü arama (click-to-call) aynı anda iki kanal ister (biri sizin telefonunuz, biri hedef için); bu yüzden tek kanallı sunucuda devre dışı kalır ve nedeni kullanıcıya gösterilir. Hat çok kanallıysa gerçek sayıyı (örneğin 30) yazın veya boş bırakın.

## İpuçları

- Varsayılan PJSIP/{number}@trunk değeri, PJSIP'i olmayan santralde çalışmaz; arama hiç çalmadan hemen kesilir.
- Bazı operatörler giden hatta kredi kalmayınca kredi mesajı yerine “meşgul” (486 Busy) döndürür; başka bir hata aramadan önce hattın kredisini denetleyin.
- Bu ayarı değiştirmek için yeniden başlatma gerekmez (o bir dakika yeterlidir).

## Arama kanalı örnek değerleri

```
# Issabel / FreePBX (önerilen)
Local/{number}@from-internal

# yalın Asterisk, PJSIP
PJSIP/{number}@my-trunk

# yalın Asterisk, chan_sip
SIP/my-trunk/{number}
```

</div>
</details>


<a id="voip-guide-pbx-test"></a>
<details>
<summary>📘 <b>Adım 5: İlk test araması</b></summary>

<div>

Şimdi her şeyi gerçek bir aramayla deniyoruz. İki telefona ihtiyacınız var: biri aramak için, diğeri (açık, boşta ve yönlendirmesiz olmalı) hedef olarak.

**Paneldeki yol:** “Arama raporları” (`/panel/voip/reports`)

## Adımlar

1. IRNoti'de numaranın akışını başka bir cep telefonuna (hedef) yönlendirin ve hedef telefonun açık, boşta olduğundan ve yönlendirme bulunmadığından emin olun.
2. Sunucuda iki terminal açın. İlkinde ajan logunu canlı görmek için: journalctl -u irnoti-asterisk -f. İkincisinde: asterisk -rvvv.
3. İlk telefonla IRNoti numarasını arayın.
4. Beklenen: hedef telefon çalar. Yanıtlayın, birkaç saniye konuşun ve kapatın.
5. Kullanıcı panelinde “Arama raporları” (/panel/voip) bölümünü açın; arama “yanıtlandı” durumu ve görüşme süresiyle kaydedilmiş olmalıdır.
6. Herhangi bir adım gerçekleşmediyse bu sayfanın altındaki “Sorun giderme” bölümüne gidip gördüğünüz belirtiyi bulun.

## İpuçları

- Arama eski IVR'ye veya dahiliye gidiyorsa, arama IRNoti'ye ulaşmamış ya da IRNoti onu geri vermiştir (nedenleri sorun giderme bölümünde).
- “Aradığınız abone şebekede bulunamıyor” mesajını duyarsanız, her şeyden önce hedef telefonun kapalı veya yönlendirilmiş olmadığından emin olun; testimizde sorun buydu ve akış tamamen sağlam çalışıyordu.
- Her testten sonra raporun panele gelmesi için bir dakika bekleyin.

## Sunucuda son aramaları görme

```
grep -n "irnoti-inbound\|ari/channels?endpoint" /var/log/asterisk/full | tail -5 | cut -c1-200
```

</div>
</details>
