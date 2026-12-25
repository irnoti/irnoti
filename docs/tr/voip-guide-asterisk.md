# VoIP eğitimi: Kendi Asterisk santraliniz

[← Tüm kategoriler](README.md) · [فارسی](../fa/voip-guide-asterisk.md) · [English](../en/voip-guide-asterisk.md) · [العربية](../ar/voip-guide-asterisk.md) · **Türkçe** · [Русский](../ru/voip-guide-asterisk.md)

<div>

Açmak için bir öğeye tıklayın.

</div>

<a id="voip-guide-agent"></a>
<details>
<summary>📘 <b>irnoti-asterisk ajanının kurulumu</b></summary>

<div>

Asterisk (veya Issabel / FreePBX) santraliniz varsa, üzerine ARI'yi ve dialplan'i otomatik olarak ayarlayan ve giden bir HTTPS bağlantısıyla platforma bağlı kalan küçük bir program kurulur. İş mantığı (fiyat, süre sınırı, güzergâh, IVR) platformda kalır.

## Adımlar

1. Sistem yöneticisinden “Yönetim ← VoIP ← Asterisk ajanları” bölümünde bir ajan oluşturmasını isteyin; kurulum komutunu (ve yalnızca bir kez token'ı) alırsınız.
2. Komutu Asterisk sunucusunda root yetkisiyle çalıştırın (--dry-run ile yalnızca ön izleme alabilirsiniz).
3. Trunk'ın gelen bağlamını (context) irnoti-inbound yapın (FreePBX/Issabel'de: irnoti-inbound,${EXTEN},1 ile Custom Destination).
4. Yönetim panelinde ajan “çevrimiçi” ve “ARI bağlı” görünmelidir.
5. VoIP numarasını bu sunucuya bağlayın ve yönlendirmesini ayarlayın.

## İpuçları

- Kurulum yalnızca kendine ait dosyaları (/etc/asterisk/irnoti dizini ve işaretli bloklar) değiştirir, öncesinde yedek alır ve hata olursa her şeyi geri alır.
- ARI parolası sunucunuzdan asla dışarı çıkmaz ve token platformda yalnızca hash olarak saklanır.
- Tamamen kaldırma: irnoti-asterisk uninstall --purge ve ardından yönetim panelinde ajanı silin.
- Sorun giderme: systemctl status irnoti-asterisk ve journalctl -u irnoti-asterisk -f.
- --api önündeki adres yalnızca alan adı köküdür (https://api.irnoti.com gibi), /v1 ve /api/v1 olmadan; sonu /v1 ise ajan 404 hatasıyla API'ye bağlanamaz.

## Kurulum

```
curl -fsSL https://raw.githubusercontent.com/irnoti/asterisk-agent/main/scripts/install.sh | sudo bash -s -- \
  --api https://api.example.com --token irna_xxxxxxxxxxxxxxxx
```

</div>
</details>


<a id="voip-guide-sounds-sync"></a>
<details>
<summary>📘 <b>Özel IVR sesi ve mesajlar: santrale otomatik gönderim</b></summary>

<div>

“IVR için ses hazırlama” bölümünde oluşturduğunuz ses dosyaları (WAV, SLN, µ-law veya A-law biçimi) birkaç saniye sonra kendiliğinden ajanın arkasındaki santrale gider ve dosya panelden silinince santralden de kaldırılır. Dosyayı artık elle kopyalamanız gerekmez.

**Paneldeki yol:** “Ses hazırlama” (`/panel/voiceprep`)

## Adımlar

1. “Ses hazırlama” bölümünde dosyayı oluşturun; dosya adının altında santraldeki tam adı yazar (irnoti-sync/u12/welcome gibi).
2. Sesli menü, telesekreter, arama tuvali veya kampanyada metin yerine “ses dosyası”nı seçin ve dosyayı listeden alın (veya tam adını yazın).
3. Ajan, başlangıçta ve liste her değiştiğinde yeni dosyaları indirir, SHA-256 ve boyutu denetler, /var/lib/asterisk/sounds/irnoti-sync/ dizinine kaydeder ve silinen dosyaları kaldırır.
4. Ajansız santral: dosyayı indirin, /var/lib/asterisk/sounds/irnoti/ dizinine koyun (sahibi: asterisk kullanıcısı) ve irnoti/ad adını uzantısız yazın.

## İpuçları

- Yalnızca irnoti-sync dizini içinde yazılır ve silinir; diğer her dosya (elle oluşturulan irnoti dizini dahil) dokunulmadan kalır.
- Bu özellikten önce kurulan ajan yeni sürüme güncellenmeli ve ses dizinine yazma izni alması için irnoti-asterisk install yeniden çalıştırılmalıdır.
- Asterisk ve Issabel için standart ve en güvenli biçim “WAV 8 kHz”tir; Asterisk uygun biçimi uzantıya göre kendisi seçer ve reload gerekmez.

</div>
</details>


<a id="voip-guide-direct"></a>
<details>
<summary>📘 <b>ARI'ye doğrudan bağlantı (ajansız)</b></summary>

<div>

Asterisk sunucunuza internetten erişilebiliyorsa, ajan yerine ARI adresini ve kullanıcısını yönetim paneline kaydedebilirsiniz. ARI'yi etkinleştirmenin tam kılavuzu belge deposunda (VOIP-ASTERISK) yer alır.

## Adımlar

1. http.conf içinde HTTP sunucusunu etkinleştirin ve ari.conf içinde bir kullanıcı oluşturun.
2. irnoti adlı Stasis uygulamasını dialplan'de aramalara bağlayın.
3. Adres, kullanıcı ve parolayı yönetim panelinde VoIP sunucu ayarlarına kaydedin.

## İpuçları

- Mutlaka HTTPS arkasına ve IP kısıtlamasıyla koyun; ARI santrale tam erişim verir.

</div>
</details>
