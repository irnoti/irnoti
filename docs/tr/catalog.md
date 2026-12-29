# Hizmet ve özelliklerin tam listesi

[← Tüm kategoriler](README.md) · [پارسی](../fa/catalog.md) · [English](../en/catalog.md) · [العربية](../ar/catalog.md) · **Türkçe** · [Русский](../ru/catalog.md)

<div>

Açmak için bir öğeye tıklayın.

</div>

<a id="platform-catalog"></a>
<details>
<summary>📘 <b>IRNoti hizmetlerinin tam listesi ve her birinin API erişimi</b></summary>

<div>

Bu sayfa platformun tam haritasıdır: her hizmet, API üzerinden onunla yapabilecekleriniz ve gerekli anahtar kapsamı (scope). Her yolun ayrıntıları bu başvurunun ilgili grubundadır.

## 1. SMS
| Özellik | Yollar | scope |
|---|---|---|
| Normal, zamanlanmış, kademeli gönderim | `POST /sms/send` | `sms.send` |
| Garantili gönderim (SOS) | `POST /sms/sos` | `sms.send` |
| Kalıp (pattern) gönderimi (OTP ve şablon) | `POST /sms/pattern` | `sms.send` |
| Maliyet tahmini | `POST /sms/quote` | `sms.read` |
| Toplu gönderimi iptal/duraklatma/sürdürme, zamanlanmışların listesi | `/sms/batches/{id}/…`, `GET /sms/scheduled` | `sms.send` / `sms.read` |
| Mesaj takibi ve anlık durum sorgusu | `GET /sms/messages`, `POST /sms/messages/{id}/check` | `sms.read` |
| Hatlar | `GET /sms/lines` | `sms.read` |
| İzlenen kısa bağlantı + A/B testi | `/link-tracker/*` | `sms.send` / `sms.read` |
| Numara veritabanından hedefli gönderim | `/number-banks/*` | `sms.send` / `sms.read` |
| Kurumsal SMS (proje paketi) | `/project-sms/*` | `project.sms.send` / `project.sms.read` |
| Telefon rehberi (grup, kişi, içe aktarma) | `/phonebook/*` | `phonebook.read` / `phonebook.write` |

## 2. Mesajlaşma uygulamaları ve botlar
- **Telegram/Bale aracısı (broker):** `/broker/bots/*` (scope `broker.read|write|request`) — bot token'ınızı kaydedin ve Bot API'nin her metodunu IRNoti üzerinden çağırın; tam başvuru “Telegram Bot API” ve “Bale Bot API” hizmetlerindedir.
- **Bot oluşturucu:** `/botbuilder/*` (scope `bot.read|send`) — hazır tanıtım/mağaza botları; bottan mesaj ve doğrulama kodu gönderimi, aboneler, müşteriler ve siparişler.
- **Push SDK (uygulama ve web):** `/sdk-apps/*` (scope `broker.read|write`) — uygulama oluşturma, cihazlar, segmentasyon/zamanlama/A/B ile push gönderimi, olay tabanlı otomasyon, form ve akış (feed).

## 3. E-posta
Alan adı, posta kutusu, gönderme ve alma, şablon, kural, etiket, kişiler, engelleme listesi ve OTP yeniden iletimi — `/email/*` (scope `email.send|read|manage`).

## 4. Ses ve arama
- **Metinden sese:** `GET|POST /tts/say` (scope `tts.say`).
- **Arama ve VoIP:** giden arama, sesli OTP, gelen arama yönlendirmesi, çaldırma grubu, IVR, zaman koşulu, dahili, SIP softphone, canlı arama/konferans, arama kampanyası, telefonla doğrulama, kayıt ve sesli mesaj, raporlar, engelleme, akış tasarım tuvali, arama bildirimi — `/voip/*` ve `/voice-confirm` (scope `sms.send|read`).

## 5. Yapay zekâ ve video
- **OpenAI uyumlu:** `/ai/models`, `/ai/balance`, `/ai/chat/completions`, `/ai/images/generations`, `/ai/embeddings`, `/ai/moderations`, `/ai/audio/transcriptions` (scope `ai.read|chat|image|embed|moderate|stt`).
- **Video:** `/video/*` (scope `video.read|create`).

## 6. Kimlik ve doğrulama
SMS, bot veya push ile numara doğrulama/tek kullanımlık kod: `/verify/*` (scope `verify.read|send`).

## 7. Hizmet siparişi ve finans
- Bölgesel, hedefli, mesajlaşma uygulaması, sesli ve uluslararası SMS siparişi: `/services/*`.
- Cüzdan: `GET /wallet`, `GET /wallet/transactions` (scope `wallet.read`).

## 8. Yalnızca panel üzerinden (API anahtarı yok)
Elektronik kartvizit, mağaza ve pazaryeri, yapay zekâ stüdyosu (görsel/ses/dublaj/kurgu), otomasyon ve iş akışı, USSD, hat ve numara satın alma, kimlik doğrulama (KYC), destek talebi, bayilik ve marka ayarları. Bu bölümler, bu başvuruda bir yolu olmadığı sürece yalnızca panelden kullanılabilir.

## Ortak notlar
- Kimlik doğrulama: `Authorization: Bearer irn_…`; test (sandbox) anahtarının maliyeti yoktur.
- Canlı API anahtarında `sms.send`, `project.sms.send` ve `verify.send` kapsamları yalnızca kimliği doğrulanmış aktif hesaplar içindir; aksi halde anahtarı oluşturmak veya kullanmak `kyc_required` koduyla 403 hatası verir. Test (Sandbox) anahtarı ve diğer kapsamlar kimlik doğrulaması gerektirmez.
- Para her yerde riyaldir ve sayısal dize olarak verilir; tarihler UTC ve ISO 8601 biçimindedir.
- Gönderimler eşzamansızdır ve `Idempotency-Key` ile güvenle tekrarlanabilir.
- Proje anahtarı yalnızca proje hizmetlerine (`broker.*`, `bot.*`, `project.sms.*`) erişebilir.

</div>
</details>
