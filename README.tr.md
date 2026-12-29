<div align="center">

<a href="https://irnoti.com"><img src="assets/hero-tr.png" alt="IRNoti: SMS, OTP, sesli arama, e-posta, bildirim, bot ve yapay zekâ için tek API" width="100%"></a>

<a href="README.md">English</a> · <a href="README.fa.md">پارسی</a> · <a href="README.ar.md">العربية</a> · <b>Türkçe</b> · <a href="README.ru.md">Русский</a>

</div>

<div align="center">

<a href="https://irnoti.com">Web sitesi</a>&nbsp; | &nbsp;<a href="https://irnoti.com/docs">Belgeler</a>&nbsp; | &nbsp;<a href="https://irnoti.com/panel/api-keys">API anahtarı alın</a>&nbsp; | &nbsp;<a href="https://irnoti.com/mcp-server">MCP sunucusu</a>&nbsp; | &nbsp;<a href="mailto:support@irnoti.com">Destek</a>

</div>

<div align="center">

<b><a href="docs/tr/README.md">📚 Bu depoda kategorilere ayrılmış tüm belgeler</a></b> &nbsp;|&nbsp; <b><a href="docs/tr/trust.md">🔒 Güven ve veri güvenliği</a></b>

</div>

**IRNoti** (Iran Notification), İran’daki işletmeler ve geliştiriciler için bir iletişim platformudur. Doğrulama kodu gönderin, çağrı merkezi kurun, kurumsal e-posta barındırın, uygulama kullanıcılarına bildirim iletin veya yapay zekâ modellerini kullanın. Hepsi tek API ve tek panelden.

## Neler yapabilirsiniz

| Hizmet | Sunduğu özellikler |
|---|---|
| **SMS** | Tekli, toplu ve zamanlanmış gönderim, onaylı şablonlar, teslim raporları, izlenebilir kısa bağlantılar ve telefon rehberi |
| **OTP doğrulama** | Yeniden gönderme, durum ve istatistik içeren hazır doğrulama oturumları, ayrıca kodu sesli aramayla okuma |
| **Sesli arama ve VoIP** | Tıkla-ara, IVR menüleri, çalma grupları, canlı arama kontrolü, kayıt ve yazıya dökme, arama kampanyaları, SIP hesapları ve görsel arama akışı tasarımı |
| **E-posta** | İşlemsel e-posta, kendi alan adınızda kurumsal posta kutuları, şablonlar, gönderim öncesi spam denetimi ve teslim olayları |
| **Anlık bildirim** | Konu, etiket, otomasyon ve tıklama analiziyle Android, iOS ve web bildirimleri |
| **Botlar** | Ürün, sipariş, toplu mesaj ve doğrulama kodu destekli Telegram ve Bale mağaza botları |
| **Yapay zekâ** | Sohbet, görsel ve video üretimi, konuşmadan metne, metinden konuşmaya, embedding, yeniden sıralama ve içerik denetimi |

## Hızlı başlangıç

[Panelden](https://irnoti.com/panel/api-keys) bir anahtar oluşturun. Sandbox anahtarıyla (`irn_test_…`) başlayın: ücretsizdir ve gerçek mesaj göndermez.

<details open>
<summary><b>cURL</b></summary>

```bash
curl -X POST https://api.irnoti.com/v1/sms/send \
  -H "Authorization: Bearer $IRNOTI_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: order-42" \
  -d '{"lineId":"sandbox","to":"09121234567","text":"Hello from IRNoti"}'
```

</details>

<details>
<summary><b>Node.js / TypeScript</b></summary>

```ts
// npm install irnoti
import { Irnoti } from 'irnoti';

const irnoti = new Irnoti({ apiKey: process.env.IRNOTI_API_KEY! });

await irnoti.sms.send({
  lineId: 'sandbox',
  to: '09121234567',
  text: 'Hello from IRNoti',
  idempotencyKey: 'order-42',
});
```

</details>

<details>
<summary><b>Python</b></summary>

```python
# pip install irnoti-sdk
import os
from irnoti import Irnoti

irnoti = Irnoti(api_key=os.environ["IRNOTI_API_KEY"])

irnoti.sms.send(
    line_id="sandbox",
    to="09121234567",
    text="Hello from IRNoti",
    idempotency_key="order-42",
)
```

</details>

<details>
<summary><b>PHP</b></summary>

```php
// composer require irnoti/sdk
$irnoti = new Irnoti\Client(getenv('IRNOTI_API_KEY'));

$irnoti->sms()->send([
    'lineId' => 'sandbox',
    'to' => '09121234567',
    'text' => 'Hello from IRNoti',
    'idempotencyKey' => 'order-42',
]);
```

</details>

<details>
<summary><b>Go</b></summary>

```go
// go get github.com/irnoti/go-sdk
c := irnoti.New(os.Getenv("IRNOTI_API_KEY"))

res, err := c.SMS.Send(ctx, &irnoti.SMSSendParams{
	LineID:         "sandbox",
	To:             "09121234567",
	Text:           "Hello from IRNoti",
	IdempotencyKey: "order-42",
})
```

</details>

Canlıya geçmek için `irn_live_…` anahtarını kullanın, `sandbox` hattını kaldırın ve cüzdanınıza bakiye yükleyin. Tüm başvuru belgeleri [irnoti.com/docs](https://irnoti.com/docs) adresinde.

## Parçalar nasıl birleşiyor

<img src="assets/flow-tr.png" alt="Ürününüz SDK, REST, MCP veya WordPress üzerinden tek bir IRNoti API anahtarına bağlanır; SMS, arama, e-posta, bildirim, bot ve yapay zekâya ulaşır. İmzalı webhook’lar sonucu geri iletir." width="100%">

## SDK’lar

Her tam SDK, API’nin tamamını kapsar: **25 kaynakta 318 işlem**. Hepsi MIT lisansıyla açık kaynaktır.

| Platform | Kurulum | Paket |
|---|---|---|
| [Node.js / TypeScript](https://github.com/irnoti/node-sdk) | `npm install irnoti` | <a href="https://www.npmjs.com/package/irnoti"><img src="https://img.shields.io/npm/v/irnoti?style=flat-square&color=FF3300&label=npm" alt="npm"></a> |
| [Python](https://github.com/irnoti/python-sdk) | `pip install irnoti-sdk` | <a href="https://pypi.org/project/irnoti-sdk/"><img src="https://img.shields.io/pypi/v/irnoti-sdk?style=flat-square&color=FF3300&label=PyPI" alt="PyPI"></a> |
| [PHP](https://github.com/irnoti/php-sdk) | `composer require irnoti/sdk` | <a href="https://packagist.org/packages/irnoti/sdk"><img src="https://img.shields.io/packagist/v/irnoti/sdk?style=flat-square&color=FF3300&label=Packagist" alt="Packagist"></a> |
| [Laravel](https://github.com/irnoti/laravel-sdk) | `composer require irnoti/laravel` | <a href="https://packagist.org/packages/irnoti/laravel"><img src="https://img.shields.io/packagist/v/irnoti/laravel?style=flat-square&color=FF3300&label=Packagist" alt="Packagist"></a> |
| [Go](https://github.com/irnoti/go-sdk) | `go get github.com/irnoti/go-sdk` | <a href="https://pkg.go.dev/github.com/irnoti/go-sdk"><img src="https://img.shields.io/github/v/tag/irnoti/go-sdk?style=flat-square&color=FF3300&label=Go" alt="Go"></a> |
| [.NET](https://github.com/irnoti/dotnet-sdk) | `dotnet add package Irnoti.Sdk` | <a href="https://www.nuget.org/packages/Irnoti.Sdk"><img src="https://img.shields.io/nuget/v/Irnoti.Sdk?style=flat-square&color=FF3300&label=NuGet" alt="NuGet"></a> |
| [Rust](https://github.com/irnoti/rust-sdk) | `cargo add irnoti` | <a href="https://crates.io/crates/irnoti"><img src="https://img.shields.io/crates/v/irnoti?style=flat-square&color=FF3300&label=crates.io" alt="crates.io"></a> |

**Mobil bildirim SDK’ları:** [Android](https://github.com/irnoti/andriod-sdk) (Kotlin ve Java, Android 6.0+) ve [iOS](https://github.com/irnoti/ios-sdk) (Swift Package Manager, iOS 15+).

Yalnızca SMS mi gerekiyor? SMS paneli için daha küçük paketler var: [Node.js](https://github.com/irnoti/node-sms-panel-api) · [Python](https://github.com/irnoti/python-sms-panel-api) · [PHP](https://github.com/irnoti/php-sms-panel-api) · [Laravel](https://github.com/irnoti/laravel-sms-panel-api) · [Go](https://github.com/irnoti/go-sms-panel-api) · [.NET](https://github.com/irnoti/dotnet-sms-panel-api) · [Rust](https://github.com/irnoti/rust-sms-panel-api)

## IRNoti’yi yapay zekâ asistanınızdan kullanın

Barındırdığımız [MCP sunucusu](https://github.com/irnoti/mcp) sayesinde Claude, Cursor, VS Code ve diğer MCP istemcileri bakiyenizi görebilir, mesaj fiyatını hesaplayabilir, SMS gönderebilir ve belgelerde arama yapabilir. Kurulum gerekmez. Örneğin Claude Code’da:

```bash
claude mcp add --transport http irnoti https://irnoti.com/mcp --header "Authorization: Bearer YOUR_API_KEY"
```

Gerçek gönderimler normal tarifenizden ücretlendirilir. Oturum açmadan yalnızca belgelere bakmak için `https://irnoti.com/mcp/public` adresini kullanın.

## Eklentiler ve kendi sunucunuzdaki araçlar

| Proje | Ne yapar |
|---|---|
| [**WordPress ve WooCommerce**](https://github.com/irnoti/wordpress-irnoti-service) | Sipariş SMS’leri, SMS ile giriş, mağaza botu eşitleme, e-posta, sohbet bileşeni, yapay zekâ destekli SEO araçları ve tarayıcı telefonu |
| [**Asterisk aracısı**](https://github.com/irnoti/asterisk-agent) | Kendi Asterisk, FreePBX veya Issabel sunucunuzu gelen bağlantı noktası açmadan IRNoti’ye bağlar |
| [**Posta sunucusu**](https://github.com/irnoti/mail-server) | Ubuntu’da tek komutla Postfix, Dovecot ve Rspamd kurulumu ve IRNoti paneline bağlantı |

## Canlı ortama hazır

- **Fiyatı önceden bilin:** `quote`, hiçbir şey gönderilmeden kesin tutarı döndürür.
- **Güvenle yeniden deneyin:** Aynı idempotency anahtarıyla tekrarlanan gönderim asla iki kez iletilmez.
- **Webhook’lara güvenin:** Her olay HMAC-SHA256 ile imzalanır; SDK’lar imzayı sizin için doğrular.
- **Her anahtarı sınırlayın:** Her anahtara yalnızca gereken yetkileri verin ve izinli IP listesiyle kısıtlayın.
- **Birden çok müşteriye hizmet verin:** Tek bir SDK örneğinden her müşteri anahtarı için bağımsız istemci oluşturun.

## Yardım ve güvenlik

- Sorular ve destek: [support@irnoti.com](mailto:support@irnoti.com)
- Güvenlik açığını gizli olarak bildirin: [security@irnoti.com](mailto:security@irnoti.com)
- SDK hataları: ilgili SDK’nın deposunda issue açın

<div align="center">
<br>
<a href="https://irnoti.com"><img src="assets/logo.png" alt="IRNoti" width="40"></a>
<br>
<sub>İran’daki geliştiriciler için. <a href="https://irnoti.com">irnoti.com</a></sub>
</div>
