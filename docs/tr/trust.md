# Güven ve veri güvenliği

[← Tüm kategoriler](README.md) · [پارسی](../fa/trust.md) · [English](../en/trust.md) · [العربية](../ar/trust.md) · **Türkçe** · [Русский](../ru/trust.md)

<div>

Açmak için bir öğeye tıklayın.

</div>

<a id="trust-data-retention"></a>
<details>
<summary>📘 <b>Veri saklama süresi</b></summary>

<div>

IRNoti verileri nasıl sakladığının ve koruduğunun özeti. Tam ve esas metin [Güven Merkezi](https://irnoti.com/trust-center) sayfasındadır (Farsça).

Aşağıdaki süreler sistem varsayılanlarıdır. Bazılarını sistem yöneticisi, bayi veya kullanıcının kendisi değiştirebilir.

- VoIP çağrı kayıtları ve sesli mesajlar: 90 gün
- Site asistanı sohbetleri (giriş yapmış kullanıcı): 30 gün, 365 güne kadar ayarlanabilir
- Akıllı operatör sohbet metinleri: 30 gün; sahibi 0 ila 365 gün ayarlar
- Widget ziyaretçi istatistikleri: 90 gün; sahibi 30 gün ile bir yıl arasında ayarlar
- Stüdyo video ve kurgu dosyaları, yapay zekâ görselleri, metinden sese çıktıları: 30 gün
- Dublaj ve pazar stüdyosu analizleri: 90 gün
- IVR sesleri: siz silene kadar
- Site kesinti izleme: kontrol ayrıntıları 35 gün, uyarılar 90 gün, günlük özetler ve kapanmış olaylar 730 gün
- Uygulama bildirim listesi: 14 gün
- Teknik hata raporları: incelenmemişse 14 gün, kapatıldıktan sonra 7 gün

Ek depolama satın alınırsa stüdyo dosyaları daha uzun kalabilir.

Mesaj ve alıcı geçmişi, kişiler, cüzdan ve defter işlemleri, faturalar, kimlik belgeleri ve denetim günlüğü otomatik olarak silinmez. Hesap etkin olduğu sürece ve sonrasında vergi ve iletişim yasalarının gerektirdiği kadar saklanır.

[Tam metin](https://irnoti.com/trust-center#data-retention)

</div>
</details>

<a id="trust-data-processing"></a>
<details>
<summary>📘 <b>Veri işleme</b></summary>

<div>

Kullanıcının alıcılarına ve müşterilerine ait veriler istenen hizmeti sunmak için işlenir; alıcı onayı almak ve ziyaretçiyi bilgilendirmek kullanıcının sorumluluğundadır. Veriler satılmaz ve yalnızca gerektiği kadar şuralara gönderilir:

- Operatörler ve iletişim sağlayıcıları: mesaj, arama ve e-posta göndermek için
- Telegram ve Bale: botu veya bildirimleri açıkken
- Ödeme altyapısı: ödeme sırasında
- Yapay zekâ modeli sağlayıcısı (İran dışında olabilir): yapay zekâ özellikleri kullanılırken
- Google, Bing, Yandex, Cloudflare ve sosyal ağlar: yalnızca kendi hesabınızı bağladığınızda
- Bayi: onun alan adından kayıt olduysanız
- Yargı ve yasal merciler: yasal zorunluluk halinde

Bazı yabancı hizmetlere giden istekler aracı bir sunucudan geçebilir.

[Tam metin](https://irnoti.com/trust-center#data-processing)

</div>
</details>

<a id="trust-encryption"></a>
<details>
<summary>📘 <b>Şifreleme</b></summary>

<div>

- Site, panel ve API: HTTPS. Telefon yollarının tümü şifreli değildir.
- Kimlik belgeleri, yüklenen dosyalar, çağrı kayıtları, e-posta ekleri, ulusal kimlik numarası, TOTP ve hizmet sırları: AES-256-GCM
- API anahtarları: yalnızca özeti (hash) saklanır
- Mesaj metinlerinde, kişilerde ve kayıtlarda alan düzeyinde şifreleme yoktur
- Uçtan uca şifreleme iddia edilmez

[Tam metin](https://irnoti.com/trust-center#encryption)

</div>
</details>

<a id="trust-data-location"></a>
<details>
<summary>📘 <b>Verilerin saklandığı yer</b></summary>

<div>

Asıl veriler platformun kendi sunucularındadır. Yedekler S3 uyumlu bulut depolamada olabilir. Veriler yalnızca «Veri işleme» bölümündeki dış alıcılara gider ve bazıları İran dışındadır.

[Tam metin](https://irnoti.com/trust-center#data-location)

</div>
</details>

<a id="trust-deletion"></a>
<details>
<summary>📘 <b>Veri silme</b></summary>

<div>

Kişileri, kayıtları ve stüdyo dosyalarını kullanıcı kendisi siler. Hesabın tamamen silinmesi için otomatik bir düğme yoktur; hesaptaki cep telefonu veya e-posta ile destekten talep edilir. Yasanın saklanmasını gerektirdiği veriler (mali kayıtlar gibi) silinmez ve silinen veriler, yedeklerin ömrü dolana kadar yedeklerde kalır.

[Tam metin](https://irnoti.com/trust-center#deletion)

</div>
</details>

<a id="trust-staff-access"></a>
<details>
<summary>📘 <b>Çalışan erişimi</b></summary>

<div>

- Yönetim erişimi role dayalıdır
- Gerekli yetkiye sahip çalışan, destek, ihlal incelemesi ve yasal zorunluluk için mesaj kayıtları dahil müşteri hesabı verilerini görebilir
- Sunucu yöneticilerinin altyapıya ve veritabanına teknik erişimi vardır
- «Kullanıcı olarak görüntüleme» yalnızca üst yönetici içindir, salt okunurdur, 30 dakika sürer ve kaydedilir
- Kimlik belgelerinin görüntülenmesi ve hassas yönetim işlemleri denetim günlüğüne yazılır

[Tam metin](https://irnoti.com/trust-center#staff-access)

</div>
</details>

<a id="trust-backup"></a>
<details>
<summary>📘 <b>Yedekleme</b></summary>

<div>

- Yerel: günlük, 14 gün saklanır
- Sunucu dışı (S3): ayarlanabilir zamanlama, varsayılan 30 gün ve en az son 3 kopya
- Yedek kilitleme mümkündür (S3 Object Lock)

[Tam metin](https://irnoti.com/trust-center#backup)

</div>
</details>

<a id="trust-incident-response"></a>
<details>
<summary>📘 <b>Olay müdahalesi</b></summary>

<div>

1. Tespit
2. Değerlendirme
3. Sınırlama
4. Giderme ve kurtarma
5. Bilgilendirme: müşteri verisi etkilenmişse müşteriye gereksiz gecikme olmadan bildirilir
6. Ders çıkarma

[Tam metin](https://irnoti.com/trust-center#incident-response)

</div>
</details>

<a id="trust-legal"></a>
<details>
<summary>📘 <b>Gizlilik, koşullar ve iletişim</b></summary>

<div>

- [Gizlilik politikası](https://irnoti.com/privacy)
- [Kullanım koşulları](https://irnoti.com/terms)
- [Bize ulaşın](https://irnoti.com/contact)

</div>
</details>
