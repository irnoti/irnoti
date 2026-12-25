# E-posta

[← Tüm kategoriler](README.md) · [فارسی](../fa/email.md) · [English](../en/email.md) · [العربية](../ar/email.md) · **Türkçe** · [Русский](../ru/email.md)

<div>

Açmak için bir öğeye tıklayın.

</div>

<a id="email-quickstart"></a>
<details>
<summary>📘 <b>E-postaya hızlı başlangıç</b></summary>

<div>

Bu hizmetle kendi alan adınızla kurumsal e-posta kullanabilir, kişisel hesapları (Gmail vb.) tek panelde görebilir ve işlemsel e-postaları API veya SMTP ile gönderebilirsiniz. Bu sayfa ilk e-postaya giden en kısa yoldur.

## 1. Paket ve erişim
Panelde “E-posta ← Paket, eklenti ve gönderim kredisi” bölümünden bir abonelik alın (veya yalnızca gönderim paketi satın alın). Paket olmadan kişisel hesap bağlayıp okuyabilirsiniz, ancak API'den gönderim için `API` içeren bir paket gerekir. Paketler ve fiyatlar herkese açık `/email-plans` sayfasındadır.

## 2. API anahtarı
“API anahtarları” bölümünde `email.send` ve `email.read` kapsamlı bir anahtar oluşturun. Ayrıntılar “API anahtarı ve erişim kapsamları” kılavuzundadır.

## 3. Gönderen alan adı
`from`, kendi posta kutunuz veya **doğrulanmış** bir alan adına ait bir adres olmalıdır. Alan adını `POST /email/domains` ile ekleyin, DNS kayıtlarını girin ve `POST /email/domains/{id}/check` ile doğrulayın. Kılavuz: “Alan adı ve DNS kayıtlarının kurulumu”.

## 4. İlk gönderim
```bash
curl -X POST https://api.irnoti.com/v1/email/send \
  -H "Authorization: Bearer $API_KEY" -H "Content-Type: application/json" \
  -H "Idempotency-Key: order-1042" \
  -d '{"from":"noreply@example.ir","to":["customer@gmail.com"],"subject":"Siparişiniz alındı","html":"<p>Merhaba!</p>"}'
```
Yanıt `202` olur: e-posta kuyruğa alınmıştır. Nihai durumu `GET /email/outbound/{id}` veya webhook ile öğrenin.

## 5. Gönderimden sonra
- Teslim ve geri dönme (bounce) webhook'u: “E-posta webhook'ları”.
- Engelleme listesi: geri dönen adresler otomatik olarak çıkarılır.
- REST yerine SMTP ile gönderim: “SMTP ve IMAP/POP3 geçidi”.

</div>
</details>


<a id="email-auth"></a>
<details>
<summary>📘 <b>API anahtarı ve erişim kapsamları</b></summary>

<div>

E-posta istekleri, API'nin geri kalanı gibi `Authorization: Bearer irn_...` başlığıyla doğrulanır. Anahtar yalnızca oluşturulduğunda bir kez gösterilir.

## Erişim kapsamları (scope)
| Kapsam | İzin verdiği işlemler |
|---|---|
| `email.send` | Gönderme (`POST /email/send`) ve zamanlanmış gönderimi iptal etme |
| `email.read` | E-postaları, posta kutusu ve alan adı listelerini, raporları okuma, OTP okuma, kişiler, kurallar |
| `email.manage` | Posta kutusu, alan adı, takma ad, şablon, engelleme listesi, etiket, kural, kişi ve OTP yeniden iletimi oluşturma ve değiştirme |

Yalnızca e-posta gönderen bir hizmet için `email.send` yeterlidir; gerekenden fazla kapsam vermeyin. Anahtar belirli bir IP ile sınırlandırılabilir.

## Panelde aynı yollar
`/email/*` yolları hem panel oturumuyla hem de API anahtarıyla çalışır. Parolaların API'ye düşmemesi için aşağıdaki işlemler **yalnızca panelde** yapılır ve API anahtarı bunları kabul etmez:
- kişisel hesap bağlama (`/email/external`), çünkü hesap parolasını alır;
- SMTP kullanıcı adı ve parolası oluşturma (`/email/smtp-credentials`);
- web postada ek yükleme ve indirme (`/email/attachments`);
- paket satın alma, yenileme ve değiştirme (`/email/billing/*`).

## Pakete bağlı özellikler
Alan adı, kurumsal posta kutusu ve takma ad yolları “kurumsal e-posta” özelliğini gerektirir; API veya SMTP ile gönderim ise paketinizin bunları içermesine bağlıdır. İçermiyorsa `feature_disabled`, `api_not_in_plan` veya `smtp_not_in_plan` kodlu `403` hatası alırsınız.

</div>
</details>


<a id="email-domain-setup"></a>
<details>
<summary>📘 <b>Alan adı ve DNS kayıtlarının kurulumu</b></summary>

<div>

Kendi alan adınızla e-posta kullanmak için alan adının sahibi olduğunuzu kanıtlamalı ve teslim edilebilirliği güvenceye alan kayıtları eklemelisiniz.

## Adımlar
1. `name` ve `mode` ile `POST /email/domains`. `hosted` modu hem gönderme hem alma (kurumsal posta kutusu) demektir; `sending` modu yalnızca gönderme (işlemsel e-posta) içindir ve MX kaydı istemez.
2. `GET /email/domains/{id}` kayıtları verir. Her kaydın `type`, `host`, `value` ve `purpose` alanları vardır.
3. Kayıtları alan adının DNS'inde oluşturun.
4. `POST /email/domains/{id}/check` DNS'i sorgular ve her kaydın durumunu döndürür. Hepsi doğru olduğunda `status` değeri `verified` olur.

## Kayıtlar
| purpose | İşlevi |
|---|---|
| `verify` | Sahipliği kanıtlayan TXT kaydı |
| `mx` | Gelen e-posta yolu (yalnızca `hosted`) |
| `spf` | Alan adı adına hangi sunucuların gönderim yapabileceğini bildirir |
| `dkim` | E-postaların kriptografik imzası; açık anahtar sunucudan gelir |
| `dmarc` | SPF veya DKIM denetiminden geçemeyen e-postaya uygulanacak politika ve rapor adresi |

Meşru e-postanız kesilmesin diye `dmarc` kaydı `p=none` politikasıyla başlar. Raporları görüp emin olduktan sonra `quarantine` veya `reject` olarak sıkılaştırın.

## İpuçları
- DNS yayılımı bazen birkaç saat sürebilir; bu bir hata değildir. Birkaç dakika sonra yeniden `check` yapın.
- Alan adının SPF kaydı **tek** olmalıdır. Zaten bir SPF kaydınız varsa mekanizmalarımızı ikinci bir kayıt olarak değil, aynı kayda ekleyin.
- Alan adı `verified` olmadan o `from` ile gönderim `domain_not_verified` hatası verir.
- Doğrulamadan sonra posta kutusunu `POST /email/mailboxes`, takma adı `POST /email/domains/{id}/aliases` ile oluşturun. `PUT /email/domains/{id}/catch-all`, var olmayan tüm adresleri tek bir posta kutusuna yönlendirir.

</div>
</details>


<a id="email-smtp"></a>
<details>
<summary>📘 <b>SMTP ve IMAP/POP3 geçidi</b></summary>

<div>

Uygulamanız e-postayı SMTP ile gönderiyorsa (WordPress, Laravel, muhasebe yazılımları), kod değiştirmenize gerek yoktur.

## Uygulamalar için gönderim geçidi
`GET /email/info` sunucu adını ve portu verir (`smtp.host`, `smtp.port`, `smtp.security`). SMTP kullanıcı adı ve parolasını panelde “E-posta ← API ve SMTP” bölümünde “Kimlik bilgisi oluştur” düğmesiyle oluşturun; parola yalnızca bir kez gösterilir ve her kimlik bilgisi ayrı ayrı iptal edilebilir.

- Kullanıcı adı `smtp_...` biçimindedir ve API anahtarından farklıdır.
- Bağlantı TLS (STARTTLS) ile olmalıdır.
- `From` adresi API ile aynı kurallara tabidir: kendi posta kutunuz veya doğrulanmış alan adı.
- E-posta, API ile aynı kuyruktan, ücretlendirmeden ve sınırlamalardan geçer ve aynı webhook'ları gönderir.
- Paketinizde “SMTP geçidi” olmalıdır, aksi halde `smtp_not_in_plan` alırsınız.

## Posta kutusunu Outlook ve mobilde okuma
Her kurumsal posta kutusu için `GET /email/mailboxes/{id}/settings` IMAP, POP3 ve SMTP sunucu adını, portunu ve güvenlik türünü verir. Yaygın değerler:

| Protokol | Port | Güvenlik |
|---|---|---|
| IMAP | 993 | SSL/TLS |
| POP3 | 995 | SSL/TLS |
| SMTP gönderim | 587 | STARTTLS |

Kullanıcı adı posta kutusunun tam adresidir. Parolayı unutursanız `POST /email/mailboxes/{id}/password` ile yeni bir parola alın.

</div>
</details>


<a id="email-webhooks"></a>
<details>
<summary>📘 <b>E-posta webhook'ları</b></summary>

<div>

Durumu sürekli sorgulamak yerine olayları kendi adresinizde alın. Webhook'u panelde “API anahtarları ← Webhook'lar” bölümünden oluşturun ve `email.*` olaylarını seçin. İstek yapısı, başlıklar ve imza doğrulama yöntemi “Webhook'lar” sayfasında anlatılır; e-posta için de birebir aynıdır (`X-Irnoti-Event`, `X-Irnoti-Delivery` ve `X-Irnoti-Signature`).

## Olaylar
| Olay | Zamanı | `data` alanları |
|---|---|---|
| `email.sent` | E-posta hedef sunucuya teslim edildi | `id`, `messageId`, `from`, `to`, `subject` |
| `email.delivered` | Alıcının kutusuna teslim doğrulandı | `id`, `from`, `recipient`, `subject`, `detail` |
| `email.bounced` | Geri dönme (geçersiz adres, dolu kutu, reddedilme) | Yukarıdakiyle aynı; neden `detail` içinde |
| `email.complained` | Alıcı spam olarak işaretledi | Yukarıdakiyle aynı |
| `email.failed` | Gönderim başarısız; ücret iade edilir | `id`, `from`, `to`, `subject`, `error` |
| `email.received` | Posta kutularınızdan birine e-posta geldi | `id`, `mailbox`, `from`, `subject`, `category`, `snippet` |
| `email.otp` | Gelen e-postada doğrulama kodu tespit edildi | `id`, `mailbox`, `from`, `sender`, `code` |

`id`, giden olaylarda gönderim kimliği; `email.received` ve `email.otp` için e-posta kimliğidir.

## Öneriler
- Her `2xx` yanıtı başarılı alım demektir; ağır işi yanıt verdikten sonra kendi kuyruğunuzda yapın.
- Bir olay iki kez gelebilir ve sıra garanti edilmez; yinelenenleri `X-Irnoti-Delivery` ile ayıklayın.
- `email.bounced` ve `email.complained` olaylarını mutlaka işleyin ve o kullanıcıyı listenizden çıkarın. Adres bizim engelleme listemize de kaydedilir, ancak sizin listeniz de güncel olmalıdır.

</div>
</details>


<a id="email-errors"></a>
<details>
<summary>📘 <b>E-posta hataları ve kodları</b></summary>

<div>

Hatalar JSON'dur; `code` alanı programlama için, `message` ise insan içindir. Doğrulama hatası `code: validation_error` ile `400` döner ve her alanın hatası `details` içinde yer alır.

## Gönderim (`POST /email/send`)
| Durum | code | Anlamı |
|---|---|---|
| 400 | `bad_from` | Gönderen adresi geçersiz |
| 400 | `bad_recipient` | Bir alıcının adresi geçersiz |
| 400 | `too_many_recipients` | E-posta başına alıcı sınırı (paketteki) aşıldı |
| 400 | `empty_mail` | Hem konu hem metin boş |
| 400 | `bad_subject` | Konu 500 karakterden uzun veya satır sonu içeriyor |
| 400 | `body_too_large` | E-posta metni sınırdan büyük |
| 400 | `bad_attachment` / `attachments_too_large` | Ek geçersiz veya paket sınırından büyük |
| 400 | `template_not_found` | Bu adla bir şablon yok |
| 403 | `sender_not_allowed` | `from` sizin posta kutunuz veya alan adınız değil |
| 403 | `domain_not_verified` / `domain_suspended` | Alan adı doğrulanmamış veya askıda |
| 403 | `mailbox_inactive` | Posta kutusu etkin değil (örneğin abonelik süresi dolmuş) |
| 403 | `api_not_in_plan` / `smtp_not_in_plan` | Paketiniz bu gönderim yöntemini içermiyor |
| 403 | `email_sending_blocked` | Yüksek geri dönme/şikâyet oranı nedeniyle gönderiminiz engellendi; neden mesajda belirtilir |
| 409 | `cannot_cancel` | Yalnızca henüz gitmemiş zamanlanmış gönderim iptal edilebilir |
| 422 | `all_suppressed` | Tüm alıcılar engelleme listesinde |
| 429 | `rate_limited` | İstek sınırı; gönderim için dakikada en fazla 600 istek |

## Genel
| Durum | code | Anlamı |
|---|---|---|
| 401 | `unauthorized` | Geçersiz veya süresi dolmuş anahtar |
| 403 | `insufficient_scope` | Anahtarda gerekli kapsam yok |
| 403 | `feature_disabled` | Özellik hesabınızda etkin değil |
| 404 | `not_found` | Kaynak bulunamadı veya size ait değil |

## Hataya karşı güvenli gönderim
`Idempotency-Key` başlığını kullanın: ağ kesintisi nedeniyle yanıtı göremediyseniz aynı isteği aynı anahtarla tekrarlayın. Ne yeniden gönderir ne de yeniden ücret alır; yanıt `duplicate: true` ile döner.

</div>
</details>


<a id="email-otp-guide"></a>
<details>
<summary>📘 <b>Doğrulama kodunu okuma ve yeniden iletme</b></summary>

<div>

Hizmet, gelen e-postalardaki doğrulama kodlarını (Farsça ve İngilizce) tespit eder, büyük biçimde gösterir ve API üzerinden de kullanımınıza sunar.

## Otomatik giriş testi
Hizmetiniz kullanıcıya e-postayla kod gönderdiğinde, E2E testi kodu okuyabilir:
```bash
# Yeni kodu bekler (en fazla timeout saniye) ve onu döndürür
curl "https://api.irnoti.com/v1/email/otp/wait?mailboxId=12&timeout=30&sender=github" \
  -H "Authorization: Bearer $API_KEY"
```
- Son bir dakikanın kodları da görülsün isterseniz `since` vermeyin; tekrarlanan testlerde eski kod dönmesin diye testin başlangıç zamanını verin.
- `sender`, yalnızca göndereni bu metinle eşleşen e-postaların kodunu döndürür.
- `timeout` 1 ile 60 saniye arasındadır; sınır dakikada 30 istek.
- `GET /email/otp` son kodları beklemeden verir.
- E-postanın daha erken ulaşması için gönderimden hemen sonra `POST /email/sync` çağırabilirsiniz.

OTP yanıtları önbelleğe alınmaz (`Cache-Control: private, no-store`).

## SMS, Bale ve Telegram'a yeniden iletme
`POST /email/otp-relays` ile posta kutusuna gelen her doğrulama kodunu otomatik olarak bir cep numarasına veya Bale/Telegram sohbetine gönderebilirsiniz; örneğin ekibin ortak hesabının giriş kodunu yöneticinin telefonuna. Kimsenin kodları başka bir numaraya yönlendirememesi için hedef 6 haneli kodla doğrulanmalıdır (`verify`). Kapsamı `senderContains` ve `mailbox` ile daraltın, `test` ile yolu deneyin.

</div>
</details>


<a id="email-external"></a>
<details>
<summary>📘 <b>Gmail ve kişisel hesap bağlama</b></summary>

<div>

Kişisel hesaplar (Gmail, Yahoo, Outlook, iCloud ve her IMAP/SMTP sunucusu) aynı panelde okunabilir ve bunlardan e-posta gönderilebilir.

## Nasıl yapılır
Panelde “E-posta ← Posta kutuları ve kişisel hesaplar ← Hesap ekle”. Yaygın hizmetlerin hazır ayarları vardır (`GET /email/presets` listeyi ve her birinin kılavuzunu verir); kendi sunucunuz için IMAP ve SMTP sunucu adını ve portunu kendiniz girin.

## Uygulama parolası (App Password)
Gmail ve çoğu hizmet, diğer uygulamalar için hesabın ana parolasını kabul etmez. Hesabın güvenlik ayarlarında iki adımlı doğrulamayı açın, bir “uygulama parolası” oluşturun ve onu girin. Uygulama parolası iptal edilirse posta kutusunda `lastError` oluşur ve panelden `POST /email/external/{id}/password` ile yeni parolayı girersiniz.

## İpuçları
- Parola şifrelenmiş olarak saklanır ve yalnızca sizin sunucunuza bağlanmak için kullanılır. Hesap bağlama yalnızca panelden yapılabilir, API anahtarıyla yapılamaz.
- Ücretsiz kişisel hesap sayısı pakette belirtilir (`freeExternal`); daha fazlası eklenti gerektirir.
- Hesabı silmek yalnızca IRNoti'deki bağlantıyı ve saklanan kopyayı siler, asıl posta kutunuzu değil.

</div>
</details>


<a id="email-limits"></a>
<details>
<summary>📘 <b>Sınırlar, ücret ve gönderim kalitesi</b></summary>

<div>

## Ücret
Her e-posta alıcı başına hesaplanır ve sırasıyla şu kaynaklardan düşülür:
1. aboneliğin aylık kotası;
2. adet bazlı gönderim paketi (süresi dolana kadar);
3. “gönderim başına ödeme” etkinse cüzdan (her 1000 e-posta fiyatı).

E-posta hiç gönderilmezse (`failed` veya iptal) ücret iade edilir. `GET /email/me` kotayı ve tüketimi gösterir; gönderim yanıtındaki `billedVia` ise hangi kaynaktan düşüldüğünü belirtir.

## Sınırlar
- E-posta başına en fazla 20 ek; eklerin toplamı pakete göre (`attachmentMaxMb`).
- Konu en fazla 500 karakter; metin ve HTML toplamda en fazla 5 milyon karakter.
- `to`, `cc` ve `bcc` alıcıları toplamda pakete göre (varsayılan 50).
- Günlük gönderim pakete göre (`dailySends`).
- `scheduledAt` en fazla bir yıl sonrası.
- Gönderim için dakikada en fazla 600 istek.

## Gönderim kalitesi
Alan adınızın itibarının iyi olması için:
- SPF, DKIM ve DMARC'ı doğru tutun;
- yalnızca onay veren kişilere gönderin ve pazarlama e-postalarına abonelikten çıkma bağlantısı (`headers` içinde `List-Unsubscribe`) ekleyin;
- geri dönen adresleri listenizden silin;
- yeni bir alan adından aniden yüksek hacimli gönderim yapmaktan kaçının.

Yüksek geri dönme veya şikâyet oranı gönderimi otomatik olarak engeller (`email_sending_blocked`). `GET /email/report` oranlarınızı gösterir.

</div>
</details>


<a id="send-email"></a>
<details>
<summary><code>POST</code> <b>E-posta gönderimi</b> — <code>/email/send</code></summary>

<div>

`POST /email/send`

Anahtar yetkisi: `email.send` · Sandbox: Hayır

Metin/HTML, ek, şablon ve zamanlama desteğiyle işlemsel e-posta gönderin.

E-posta kuyruğa girer ve `202` yanıtı hemen döner; nihai durumu (gönderim, teslim, geri dönme) `GET /email/outbound/{id}` ile veya `email.sent`, `email.delivered`, `email.bounced`, `email.complained` ve `email.failed` webhook'larıyla alın.

**Gönderici (`from`)**, posta kutularınızdan biri veya **doğrulanmış** alan adlarınızdan birine ait bir adres olmalıdır. **Ücret** sırasıyla paketin aylık kotasından, gönderim paketinden ve son olarak cüzdandan (gönderim başına ödeme etkinse) düşülür; e-posta hiç gönderilmezse iade edilir. Engel listesindeki (geri dönen, şikâyet eden, abonelikten çıkan) alıcılar çıkarılır; tümü çıkarılırsa `422 all_suppressed` hatası alırsınız.

`template` alanıyla `subject/html/text` yerine şablon adını ve değişken değerlerini verebilirsiniz (şablonda `{{name}}`).

**Yanıt alanları:** `id`, `status` (`queued|sent|failed`), `recipients`, `billedVia` (`plan|pack|wallet|mixed`), `cost` ve `duplicate` (aynı `Idempotency-Key` daha önce görülmüşse).

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `from` | body | `string` | Evet | Gönderici adresi (posta kutunuz veya doğrulanmış alan adınız). |
| `fromName` | body | `string` | Hayır | Göndericinin görünen adı. |
| `to` | body | `string \| string[]` | Evet | Alıcı(lar); en fazla paketin izin verdiği sayıda (varsayılan olarak to/cc/bcc toplamında 50). |
| `cc` | body | `string[]` | Hayır | Bilgi (CC). |
| `bcc` | body | `string[]` | Hayır | Gizli kopya (BCC). |
| `replyTo` | body | `string` | Hayır | Yanıt adresi. |
| `subject` | body | `string` | Hayır | Konu (en fazla 500 karakter). |
| `text` | body | `string` | Hayır | Düz metin. |
| `html` | body | `string` | Hayır | HTML metni; `text` yoksa bundan üretilir. |
| `attachments` | body | `object[]` | Hayır | Ekler: `{filename, contentBase64, contentType?, cid?}` (en fazla 20 ek; toplam boyut paket sınırına tabidir). `cid` ile görsel metin içine yerleştirilir. |
| `headers` | body | `object` | Hayır | Özel başlık (en fazla 10), örneğin `List-Unsubscribe`. |
| `tags` | body | `string[]` | Hayır | İstatistik etiketleri (en fazla 10). |
| `scheduledAt` | body | `string (ISO 8601)` | Hayır | İleri tarihte gönderim (en fazla bir yıl sonra). |
| `template` | body | `object` | Hayır | Kayıtlı şablonu kullanmak için `{name, variables}`. |
| `Idempotency-Key` | header | `string` | Hayır | Benzersiz anahtar; isteğin tekrarı ne yeniden gönderir ne de yeniden ücretlendirir. |

**Başlıklar**

```json
{
  "Idempotency-Key": "order-1042"
}
```

**Örnek istek**

```json
{
  "from": "noreply@example.ir",
  "fromName": "فروشگاه نمونه",
  "to": [
    "customer@gmail.com"
  ],
  "subject": "سفارش شما ثبت شد",
  "html": "<p>سلام! سفارش <b>۱۰۴۲</b> ثبت شد.</p>",
  "tags": [
    "order"
  ]
}
```

**Örnek yanıt**

```json
{
  "id": "5012",
  "status": "sent",
  "from": "noreply@example.ir",
  "to": [
    "customer@gmail.com"
  ],
  "subject": "سفارش شما ثبت شد",
  "recipients": 1,
  "billedVia": "plan",
  "cost": "0",
  "error": null,
  "createdAt": "2026-10-21T10:00:00.000Z",
  "sentAt": "2026-10-21T10:00:01.000Z",
  "scheduledAt": null,
  "duplicate": false
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 400 | `bad_recipient` | Alıcı adresi geçerli değil. |
| 402 | `email_no_credit` | Paket kotası, gönderim paketi ve cüzdan bakiyesi bu gönderim için yetersiz. |
| 403 | `sender_not_allowed` | Gönderici size ait değil. |
| 403 | `domain_not_verified` | Gönderici alan adı henüz doğrulanmadı. |
| 403 | `email_sending_blocked` | Yüksek geri dönme/şikâyet oranı nedeniyle hesabın gönderimi engellendi. |
| 422 | `all_suppressed` | Tüm alıcılar engel listesinde. |
| 429 | `daily_limit` | Paketin günlük gönderim sınırı doldu. |
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `feature_disabled` | Anahtarınız/hesabınız için e-posta özelliği (veya gerekli erişim kapsamı) etkin değil. |

</div>
</details>


<a id="get-email-status"></a>
<details>
<summary><code>GET</code> <b>Bir e-postanın durumu ve olayları</b> — <code>/email/outbound/{id}</code></summary>

<div>

`GET /email/outbound/{id}`

Anahtar yetkisi: `email.read` · Sandbox: Hayır

Gönderim durumu ve olay zaman çizelgesi (gönderim, teslim, geri dönme, şikâyet).

`events` alanı, alıcı ve hedef sunucu açıklamasıyla birlikte `sent`, `delivered`, `bounced`, `complained` veya `failed` içerir. Durumlar: `queued`, `sending`, `sent`, `delivered`, `bounced`, `failed`, `complained`, `canceled`.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | `POST /email/send` yanıtından dönen kimlik. |

**Yol parametreleri**

```json
{
  "id": "5012"
}
```

**Örnek yanıt**

```json
{
  "id": "5012",
  "status": "delivered",
  "source": "api",
  "fromAddr": "noreply@example.ir",
  "toAddrs": [
    "customer@gmail.com"
  ],
  "subject": "سفارش شما ثبت شد",
  "recipients": 1,
  "billedVia": "plan",
  "events": [
    {
      "id": "1",
      "type": "sent",
      "recipient": null,
      "detail": null,
      "createdAt": "2026-10-21T10:00:01.000Z"
    },
    {
      "id": "2",
      "type": "delivered",
      "recipient": "customer@gmail.com",
      "detail": null,
      "createdAt": "2026-10-21T10:00:04.000Z"
    }
  ]
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 404 | `not_found` | E-posta bulunamadı. |
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `feature_disabled` | Anahtarınız/hesabınız için e-posta özelliği (veya gerekli erişim kapsamı) etkin değil. |

</div>
</details>


<a id="list-email-outbound"></a>
<details>
<summary><code>GET</code> <b>Gönderilen e-postaların listesi</b> — <code>/email/outbound</code></summary>

<div>

`GET /email/outbound`

Anahtar yetkisi: `email.read` · Sandbox: Hayır

Durum filtresi ve aramayla gönderimleriniz; `before` ile sayfalama.

Yanıt `{items, next}` biçimindedir; `next` değerini `before` olarak gönderin. CSV çıktısı: `GET /email/outbound.csv`.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `status` | query | `string` | Hayır | `queued\|sending\|sent\|delivered\|bounced\|failed\|complained\|canceled` |
| `source` | query | `string` | Hayır | `panel\|api\|smtp\|system` |
| `q` | query | `string` | Hayır | Konu ve göndericide arama. |
| `before` | query | `string` | Hayır | Sonraki sayfa için kimlik. |
| `limit` | query | `number` | Hayır | En fazla 200 (varsayılan 50). |

**Sorgu parametreleri**

```json
{
  "status": "bounced",
  "limit": "20"
}
```

**Örnek yanıt**

```json
{
  "items": [
    {
      "id": "5012",
      "source": "api",
      "fromAddr": "noreply@example.ir",
      "toAddrs": [
        "customer@gmail.com"
      ],
      "subject": "سفارش شما ثبت شد",
      "status": "delivered",
      "recipients": 1,
      "billedVia": "plan",
      "cost": "0"
    }
  ],
  "next": null
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `feature_disabled` | Anahtarınız/hesabınız için e-posta özelliği (veya gerekli erişim kapsamı) etkin değil. |

</div>
</details>


<a id="cancel-email"></a>
<details>
<summary><code>POST</code> <b>Zamanlanmış e-postayı iptal etme</b> — <code>/email/outbound/{id}/cancel</code></summary>

<div>

`POST /email/outbound/{id}/cancel`

Anahtar yetkisi: `email.send` · Sandbox: Hayır

Henüz gönderilmemiş zamanlanmış e-postayı iptal eder ve ücreti iade eder.

Yalnızca gelecekte bir `scheduledAt` değeri olan `queued` e-postalar için; aksi halde `409 cannot_cancel`.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | E-posta kimliği. |

**Yol parametreleri**

```json
{
  "id": "5012"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 409 | `cannot_cancel` | E-posta artık iptal edilemez. |
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `feature_disabled` | Anahtarınız/hesabınız için e-posta özelliği (veya gerekli erişim kapsamı) etkin değil. |

</div>
</details>


<a id="email-otp"></a>
<details>
<summary><code>GET</code> <b>Posta kutusundaki son doğrulama kodları</b> — <code>/email/otp</code></summary>

<div>

`GET /email/otp`

Anahtar yetkisi: `email.read` · Sandbox: Hayır

Gelen e-postalarda tespit edilen OTP kodları (en yeniler önce).

Farsça ve İngilizce kodlar tanınır ve yalnızca son 6 saatin e-postaları için geçerlidir. `since` ile yalnızca o zamandan sonra gelen (sisteme varış zamanı) kodları alın.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `mailboxId` | query | `string` | Hayır | Yalnızca tek bir posta kutusu. |
| `since` | query | `string (ISO 8601)` | Hayır | Bu zamandan sonra gelen kodlar. |
| `sender` | query | `string` | Hayır | Gönderici adının veya adresinin bir parçası (örneğin `github`). |
| `limit` | query | `number` | Hayır | En fazla 100. |

**Sorgu parametreleri**

```json
{
  "mailboxId": "12",
  "limit": "3"
}
```

**Örnek yanıt**

```json
[
  {
    "id": "9001",
    "mailboxId": "12",
    "code": "905566",
    "otpSender": "GitHub",
    "fromAddr": "noreply@github.com",
    "subject": "GitHub launch code",
    "receivedAt": "2026-10-21T10:00:00.000Z",
    "isRead": false,
    "ageSec": 4
  }
]
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `feature_disabled` | Anahtarınız/hesabınız için e-posta özelliği (veya gerekli erişim kapsamı) etkin değil. |

</div>
</details>


<a id="email-otp-wait"></a>
<details>
<summary><code>GET</code> <b>Yeni doğrulama kodunu bekleme</b> — <code>/email/otp/wait</code></summary>

<div>

`GET /email/otp/wait`

Anahtar yetkisi: `email.read` · Sandbox: Hayır

Yeni kod gelene kadar (en fazla 60 saniye) posta kutusunu kontrol eder; otomatik giriş testleri için uygundur.

`since` sonrasında bir kod gelene kadar posta kutusu her 1–2 saniyede eşitlenip aranır. `timeout` süresinde gelmezse `409 otp_timeout` döner.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `mailboxId` | query | `string` | Evet | Kodun geleceği posta kutusu. |
| `since` | query | `string (ISO 8601)` | Hayır | Varsayılan: bir dakika önce. |
| `sender` | query | `string` | Hayır | Gönderici filtresi. |
| `timeout` | query | `number` | Hayır | Saniye, 1 ile 60 arası (varsayılan 30). |

**Sorgu parametreleri**

```json
{
  "mailboxId": "12",
  "sender": "github",
  "timeout": "30"
}
```

**Örnek yanıt**

```json
{
  "id": "9001",
  "mailboxId": "12",
  "code": "905566",
  "otpSender": "GitHub",
  "fromAddr": "noreply@github.com",
  "subject": "GitHub launch code",
  "receivedAt": "2026-10-21T10:00:00.000Z",
  "ageSec": 2
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 409 | `otp_timeout` | Belirlenen sürede kod gelmedi. |
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `feature_disabled` | Anahtarınız/hesabınız için e-posta özelliği (veya gerekli erişim kapsamı) etkin değil. |

</div>
</details>


<a id="list-email-messages"></a>
<details>
<summary><code>GET</code> <b>Gelen e-postaların listesi</b> — <code>/email/messages</code></summary>

<div>

`GET /email/messages`

Anahtar yetkisi: `email.read` · Sandbox: Hayır

Klasör, kategori, arama ve sayfalama ile posta kutusu e-postaları.

`folder`: `inbox|sent|drafts|spam|trash|archive|all`. `category`: `primary|otp|updates|promotions|social`. Yanıt `{items, next}`.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `mailboxId` | query | `string` | Hayır | Tek bir posta kutusu (varsayılan: tüm posta kutuları). |
| `folder` | query | `string` | Hayır | Varsayılan `inbox`. |
| `category` | query | `string` | Hayır | Gelen kutusu kategorisi. |
| `q` | query | `string` | Hayır | Tüm klasörlerde arama. |
| `unread` | query | `boolean` | Hayır | Yalnızca okunmamışlar. |
| `starred` | query | `boolean` | Hayır | Yalnızca yıldızlılar. |
| `hasAttachment` | query | `boolean` | Hayır | Yalnızca ekli olanlar. |
| `before` | query | `string` | Hayır | Sonraki sayfa. |
| `limit` | query | `number` | Hayır | En fazla 100. |

**Sorgu parametreleri**

```json
{
  "mailboxId": "12",
  "category": "otp"
}
```

**Örnek yanıt**

```json
{
  "items": [
    {
      "id": "9001",
      "mailboxId": "12",
      "folder": "inbox",
      "fromName": "GitHub",
      "fromAddr": "noreply@github.com",
      "subject": "GitHub launch code",
      "snippet": "Your GitHub code: 905566",
      "isRead": false,
      "isStarred": false,
      "category": "otp",
      "otpCode": "905566",
      "receivedAt": "2026-10-21T10:00:00.000Z",
      "hasAttachments": false
    }
  ],
  "next": null
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `feature_disabled` | Anahtarınız/hesabınız için e-posta özelliği (veya gerekli erişim kapsamı) etkin değil. |

</div>
</details>


<a id="get-email-message"></a>
<details>
<summary><code>GET</code> <b>Bir e-postayı okuma</b> — <code>/email/messages/{id}</code></summary>

<div>

`GET /email/messages/{id}`

Anahtar yetkisi: `email.read` · Sandbox: Hayır

Güvenli hale getirilmiş HTML ve ek listesiyle e-postanın tam metni.

E-postanın HTML'i betik ve formlardan arındırılır, harici görseller engellenir (`blockedImages` sayısını belirtir; `images=1` ile gösterilir). Okumak e-postayı «okundu» yapar.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | E-posta kimliği. |
| `images` | query | `string` | Hayır | Harici görselleri göstermek için `1`. |

**Yol parametreleri**

```json
{
  "id": "9001"
}
```

**Örnek yanıt**

```json
{
  "id": "9001",
  "subject": "GitHub launch code",
  "fromAddr": "noreply@github.com",
  "bodyText": "Your GitHub code: 905566",
  "html": null,
  "blockedImages": 0,
  "attachments": [],
  "otpCode": "905566"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 404 | `not_found` | E-posta bulunamadı. |
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `feature_disabled` | Anahtarınız/hesabınız için e-posta özelliği (veya gerekli erişim kapsamı) etkin değil. |

</div>
</details>


<a id="email-message-actions"></a>
<details>
<summary><code>POST</code> <b>E-postalar üzerinde işlemler</b> — <code>/email/messages/actions</code></summary>

<div>

`POST /email/messages/actions`

Anahtar yetkisi: `email.manage` · Sandbox: Hayır

Birden fazla e-posta için okundu/yıldız/taşıma/silme/spam/etiket işlemleri.

`action`: `read unread star unstar trash delete spam notspam archive inbox move label unlabel`. `delete`, çöp kutusundayken kalıcı olarak siler, aksi halde çöp kutusuna taşır. Diğer uygulamalar eşit kalsın diye değişiklik posta sunucusuna da uygulanır.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `ids` | body | `string[]` | Evet | En fazla 500 kimlik. |
| `action` | body | `string` | Evet | Yukarıdaki işlemlerden biri. |
| `folder` | body | `string` | Hayır | `move` için. |
| `labelId` | body | `string` | Hayır | `label` ve `unlabel` için. |

**Örnek istek**

```json
{
  "ids": [
    "9001",
    "9002"
  ],
  "action": "archive"
}
```

**Örnek yanıt**

```json
{
  "affected": 2
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `feature_disabled` | Anahtarınız/hesabınız için e-posta özelliği (veya gerekli erişim kapsamı) etkin değil. |

</div>
</details>


<a id="list-email-domains"></a>
<details>
<summary><code>GET</code> <b>Alan adı listesi</b> — <code>/email/domains</code></summary>

<div>

`GET /email/domains`

Anahtar yetkisi: `email.read` · Sandbox: Hayır

Doğrulama durumu ve posta kutusu sayısıyla alan adlarınız.

**Örnek yanıt**

```json
[
  {
    "id": "3",
    "name": "example.ir",
    "status": "verified",
    "dnsState": {
      "txt": true,
      "mx": true,
      "spf": true,
      "dkim": true,
      "dmarc": false
    },
    "_count": {
      "mailboxes": 4,
      "aliases": 1
    }
  }
]
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `feature_disabled` | Anahtarınız/hesabınız için e-posta özelliği (veya gerekli erişim kapsamı) etkin değil. |

</div>
</details>


<a id="add-email-domain"></a>
<details>
<summary><code>POST</code> <b>Alan adı ekleme</b> — <code>/email/domains</code></summary>

<div>

`POST /email/domains`

Anahtar yetkisi: `email.manage` · Sandbox: Hayır

Alan adını kaydeder ve gerekli DNS kayıtlarını döndürür.

`mode`: `hosted` (kurumsal e-posta; alma ve gönderme) veya `sending` (yalnızca gönderme). Kayıtları alan adının DNS'ine ekleyin, ardından `POST /email/domains/{id}/check` çağrısını yapın.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `name` | body | `string` | Evet | Alan adı. |
| `mode` | body | `string` | Hayır | `hosted` (varsayılan) veya `sending`. |

**Örnek istek**

```json
{
  "name": "example.ir",
  "mode": "hosted"
}
```

**Örnek yanıt**

```json
{
  "id": "3",
  "name": "example.ir",
  "status": "pending",
  "records": [
    {
      "type": "TXT",
      "host": "example.ir",
      "value": "irnoti-verify=…",
      "purpose": "verify"
    },
    {
      "type": "MX",
      "host": "example.ir",
      "value": "mail.irnoti.com",
      "priority": 10,
      "purpose": "mx"
    }
  ]
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 402 | `plan_limit` | Paketin alan adı sınırı doldu. |
| 409 | `domain_taken` | Alan adı daha önce kaydedilmiş. |
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `feature_disabled` | Anahtarınız/hesabınız için e-posta özelliği (veya gerekli erişim kapsamı) etkin değil. |

</div>
</details>


<a id="check-email-domain"></a>
<details>
<summary><code>POST</code> <b>DNS kayıtlarını kontrol etme</b> — <code>/email/domains/{id}/check</code></summary>

<div>

`POST /email/domains/{id}/check`

Anahtar yetkisi: `email.manage` · Sandbox: Hayır

DNS'i kontrol eder ve eksiksizse alan adını doğrular.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Alan adı kimliği. |

**Yol parametreleri**

```json
{
  "id": "3"
}
```

**Örnek yanıt**

```json
{
  "status": "verified",
  "ready": true,
  "state": {
    "txt": true,
    "mx": true,
    "spf": true,
    "dkim": true,
    "dmarc": true
  }
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `feature_disabled` | Anahtarınız/hesabınız için e-posta özelliği (veya gerekli erişim kapsamı) etkin değil. |

</div>
</details>


<a id="create-email-mailbox"></a>
<details>
<summary><code>POST</code> <b>Kurumsal posta kutusu oluşturma</b> — <code>/email/mailboxes</code></summary>

<div>

`POST /email/mailboxes`

Anahtar yetkisi: `email.manage` · Sandbox: Hayır

Alan adınız için posta kutusu (ve alt kutu) oluşturun.

`password` vermezseniz parola otomatik üretilir ve yanıtta **yalnızca bu bir kez** döndürülür (sunucuda sadece karması kalır). `parentId`, kutuyu başka bir kutunun alt kutusu yapar. Doğrulanmış kimlik gerektirir.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `domainId` | body | `string` | Evet | Alan adı kimliği. |
| `local` | body | `string` | Evet | @ işaretinden önceki kısım. |
| `displayName` | body | `string` | Hayır | Görünen ad. |
| `password` | body | `string` | Hayır | En az 10 karakter. |
| `quotaMb` | body | `number` | Hayır | Boyut; en fazla paket sınırı. |
| `parentId` | body | `string` | Hayır | Üst posta kutusu. |

**Örnek istek**

```json
{
  "domainId": "3",
  "local": "support",
  "displayName": "پشتیبانی"
}
```

**Örnek yanıt**

```json
{
  "mailbox": {
    "id": "15",
    "address": "support@example.ir",
    "kind": "hosted",
    "status": "active"
  },
  "password": "p9Kx…"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 402 | `plan_limit` | Paketin posta kutusu sınırı doldu. |
| 409 | `address_taken` | Bu adres daha önce kullanılmış. |
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `feature_disabled` | Anahtarınız/hesabınız için e-posta özelliği (veya gerekli erişim kapsamı) etkin değil. |

</div>
</details>


<a id="put-email-template"></a>
<details>
<summary><code>PUT</code> <b>Şablon oluşturma veya güncelleme</b> — <code>/email/templates</code></summary>

<div>

`PUT /email/templates`

Anahtar yetkisi: `email.manage` · Sandbox: Hayır

`{{name}}` değişkenli işlemsel e-posta şablonu.

Değişken değerleri HTML içinde güvenli hale getirilir. Gönderimde: `"template": {"name":"welcome","variables":{"name":"Ali"}}`.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `name` | body | `string` | Evet | Benzersiz İngilizce ad. |
| `subject` | body | `string` | Evet | Konu (değişken içerebilir). |
| `html` | body | `string` | Hayır | HTML. |
| `text` | body | `string` | Hayır | Düz metin. |

**Örnek istek**

```json
{
  "name": "welcome",
  "subject": "خوش آمدید {{name}}",
  "html": "<p>سلام {{name}}!</p>"
}
```

**Örnek yanıt**

```json
{
  "id": "7",
  "name": "welcome"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `feature_disabled` | Anahtarınız/hesabınız için e-posta özelliği (veya gerekli erişim kapsamı) etkin değil. |

</div>
</details>


<a id="add-email-suppression"></a>
<details>
<summary><code>POST</code> <b>Engel listesine ekleme</b> — <code>/email/suppressions</code></summary>

<div>

`POST /email/suppressions`

Anahtar yetkisi: `email.manage` · Sandbox: Hayır

Eklenen adrese artık e-posta gönderilmez.

Kalıcı geri dönmeler ve şikâyetler otomatik kaydedilir. Silme: `DELETE /email/suppressions?address=…`; liste: `GET /email/suppressions`.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `address` | body | `string` | Evet | E-posta adresi. |

**Örnek istek**

```json
{
  "address": "unsubscribed@example.com"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `feature_disabled` | Anahtarınız/hesabınız için e-posta özelliği (veya gerekli erişim kapsamı) etkin değil. |

</div>
</details>


<a id="email-me"></a>
<details>
<summary><code>GET</code> <b>E-posta abonelik ve kullanım durumu</b> — <code>/email/me</code></summary>

<div>

`GET /email/me`

Anahtar yetkisi: `email.read` · Sandbox: Hayır

E-posta için etkin abonelik, sınırlar, aylık kota, gönderim paketi ve cüzdan bakiyesi.

Toplu gönderimden önce veya kendi panelinizde kullanım ve kalan kotayı bu yoldan okuyun. `sends.planLeft` kalan abonelik kotası, `sends.packLeft` gönderim paketlerinin toplamı ve `sends.todaySent` bugünkü gönderimdir (UTC). Hesap kötüye kullanım nedeniyle otomatik engellenmişse sebebi `blocked` içinde gelir.

**Örnek yanıt**

```json
{
  "subscription": {
    "id": "4",
    "planName": "حرفه‌ای",
    "period": "monthly",
    "expiresAt": "2026-11-23T10:00:00.000Z",
    "autoRenew": true
  },
  "sends": {
    "planQuota": 20000,
    "planUsed": 1200,
    "planLeft": 18800,
    "packLeft": 0,
    "todaySent": 35,
    "dailyLimit": 2000
  },
  "blocked": null
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |

</div>
</details>


<a id="email-info"></a>
<details>
<summary><code>GET</code> <b>SMTP adresi ve webhook olayları</b> — <code>/email/info</code></summary>

<div>

`GET /email/info`

Anahtar yetkisi: `email.read` · Sandbox: Hayır

SMTP geçidinin ana bilgisayar ve portu ile abone olunabilecek olayların listesi.

SMTP geçidi açıksa `smtp` alanı `host`, `port` ve `security` içerir, değilse `null`. SMTP kullanıcı adı ve parolasını panelden («E-posta → API ve SMTP») oluşturun; bunlar API anahtarından farklıdır ve API üzerinden oluşturulmaz.

**Örnek yanıt**

```json
{
  "smtp": {
    "host": "smtp.irnoti.ir",
    "port": 587,
    "security": "STARTTLS"
  },
  "webhookEvents": [
    "email.sent",
    "email.delivered",
    "email.bounced",
    "email.complained",
    "email.failed",
    "email.received",
    "email.otp"
  ]
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |

</div>
</details>


<a id="email-report"></a>
<details>
<summary><code>GET</code> <b>Kullanım ve gönderim kalitesi raporu</b> — <code>/email/report</code></summary>

<div>

`GET /email/report`

Anahtar yetkisi: `email.read` · Sandbox: Hayır

Gönderim, teslim, geri dönme, şikâyet ve alım toplamları ile günlük eğilim.

Son `days` günün raporu (varsayılan 30). `rates` oranları toplam gönderimin yüzdesidir; yüksek geri dönme veya şikâyet oranı gönderimi otomatik olarak kısıtlar, bu nedenle raporu düzenli kontrol edin. `problems` son on başarısız e-postayı gösterir.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `days` | query | `number` | Hayır | Geçmiş gün sayısı; varsayılan 30. |

**Sorgu parametreleri**

```json
{
  "days": "7"
}
```

**Örnek yanıt**

```json
{
  "days": 7,
  "totals": {
    "sent": 410,
    "delivered": 402,
    "bounced": 6,
    "complained": 0,
    "received": 88,
    "spam": 12,
    "otp": 9
  },
  "rates": {
    "delivered": 98.0,
    "bounced": 1.5,
    "complained": 0
  },
  "daily": [
    {
      "day": "2026-10-23",
      "sent": 60,
      "delivered": 59,
      "bounced": 1,
      "received": 14,
      "spam": 2,
      "otp": 1
    }
  ]
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |

</div>
</details>


<a id="email-outbound-csv"></a>
<details>
<summary><code>GET</code> <b>Gönderimlerin CSV çıktısı</b> — <code>/email/outbound.csv</code></summary>

<div>

`GET /email/outbound.csv`

Anahtar yetkisi: `email.read` · Sandbox: Hayır

Aynı filtrelerle aynı gönderim listesi, CSV dosyası olarak.

Parametreler `GET /email/outbound` ile aynıdır. Yanıt, `email-outbound.csv` dosya adlı `text/csv` içeriğidir.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `status` | query | `string` | Hayır | Durum: queued, sent, delivered, bounced, complained veya failed. |
| `from` | query | `string (ISO 8601)` | Hayır | Başlangıç tarihi. |
| `to` | query | `string (ISO 8601)` | Hayır | Bitiş tarihi. |

**Sorgu parametreleri**

```json
{
  "status": "bounced",
  "from": "2026-10-01T00:00:00Z"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |

</div>
</details>


<a id="email-counts"></a>
<details>
<summary><code>GET</code> <b>Okunmamış sayısı</b> — <code>/email/counts</code></summary>

<div>

`GET /email/counts`

Anahtar yetkisi: `email.read` · Sandbox: Hayır

Klasör ve kategoriye göre okunmamış e-posta sayısı, yıldızlılar ve taslaklarla birlikte.

Gelen kutusu sayaç rozetini göstermek için. `mailboxId` vermezseniz tüm posta kutularınızın toplamı hesaplanır.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `mailboxId` | query | `string` | Hayır | Yalnızca tek bir posta kutusu. |

**Sorgu parametreleri**

```json
{
  "mailboxId": "12"
}
```

**Örnek yanıt**

```json
{
  "folders": {
    "inbox": 5,
    "spam": 2
  },
  "categories": {
    "primary": 3,
    "updates": 2
  },
  "starred": 4,
  "drafts": 1
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |

</div>
</details>


<a id="email-thread"></a>
<details>
<summary><code>GET</code> <b>Konuşma dizisi</b> — <code>/email/threads/{threadId}</code></summary>

<div>

`GET /email/threads/{threadId}`

Anahtar yetkisi: `email.read` · Sandbox: Hayır

Bir konuşmanın tüm e-postaları, zaman sırasıyla.

`threadId`, listede ve her e-postanın ayrıntısında (`threadId`) yer alır. E-postalar `In-Reply-To` ve `References` başlıklarına göre gruplanır.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `threadId` | path | `string` | Evet | Konuşma kimliği. |

**Yol parametreleri**

```json
{
  "threadId": "a1b2c3d4e5"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Konuşma bulunamadı veya size ait değil. |

</div>
</details>


<a id="email-check"></a>
<details>
<summary><code>POST</code> <b>Gönderim öncesi spam denetimi</b> — <code>/email/check</code></summary>

<div>

`POST /email/check`

Anahtar yetkisi: `email.send` · Sandbox: Hayır

Gönderimden önce e-postanın spam puanını verir.

Yalnızca tavsiye niteliğindedir ve hiçbir şey göndermez. `from` zorunludur ve sizin gönderici adresiniz olmalıdır. `level` değeri `clean`, `suspicious` veya `spam` olur; `checks` ise denetim listesini (gönderici alan adı DNS'i, metin, bağlantılar, ekler ve alıcılar) verir. Sınır: dakikada 120 istek.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `from` | body | `string` | Evet | Gönderici adresi. |
| `to` | body | `array` | Hayır | Alıcılar (en fazla 500). |
| `subject` | body | `string` | Hayır | Konu. |
| `text` | body | `string` | Hayır | Düz metin. |
| `html` | body | `string` | Hayır | HTML metni. |
| `attachmentNames` | body | `array` | Hayır | Ek dosya adları. |
| `listUnsubscribe` | body | `boolean` | Hayır | Abonelikten çıkma başlığı var mı. |

**Örnek istek**

```json
{
  "from": "info@example.com",
  "to": [
    "ali@example.net"
  ],
  "subject": "سلام",
  "text": "متن نامه"
}
```

**Örnek yanıt**

```json
{
  "score": 1,
  "level": "clean",
  "checks": [],
  "domain": "example.com"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 400 | `bad_from` | Gönderici adresi verilmemiş. |
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 429 | `rate_limited` | İstek sayısı sınırı aşıldı; birkaç saniye sonra tekrar deneyin. |

</div>
</details>


<a id="email-check-sender"></a>
<details>
<summary><code>POST</code> <b>Gönderici doğruluğunu kontrol etme</b> — <code>/email/messages/{id}/check-sender</code></summary>

<div>

`POST /email/messages/{id}/check-sender`

Anahtar yetkisi: `email.read` · Sandbox: Hayır

İlgili e-postanın kimlik doğrulama başlığını sunucudan yeniden okur ve neden «mavi tik»i olup olmadığını söyler.

«Kurumun resmi e-postası» mavi tiki yalnızca platformda doğrulanmış göndericiler için ve e-postanın SPF, DKIM ve DMARC sonuçları geçerli olduğunda gösterilir. `state` değeri `ok`, `failed`, `no_header` veya `unreachable` olur. Sınır: dakikada 30 istek.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | E-posta kimliği. |

**Yol parametreleri**

```json
{
  "id": "9812"
}
```

**Örnek yanıt**

```json
{
  "state": "ok",
  "evidence": "dmarc=pass; spf=pass; dkim=pass"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | E-posta bulunamadı veya size ait değil. |
| 429 | `rate_limited` | İstek sayısı sınırı aşıldı; birkaç saniye sonra tekrar deneyin. |

</div>
</details>


<a id="email-save-draft"></a>
<details>
<summary><code>POST</code> <b>Taslak kaydetme</b> — <code>/email/drafts</code></summary>

<div>

`POST /email/drafts`

Anahtar yetkisi: `email.manage` · Sandbox: Hayır

Yeni taslak oluşturur veya `id` ile mevcut taslağı düzenler.

Taslak aynı posta kutusunun `drafts` klasörüne kaydedilir. Göndermek için `POST /email/send` isteğinde `draftId` verin.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | body | `string` | Hayır | Düzenlenecek taslağın kimliği. |
| `mailboxId` | body | `string` | Evet | Kaynak posta kutusu. |
| `to` | body | `string[]` | Hayır | Alıcılar. |
| `cc` | body | `string[]` | Hayır | Bilgi (CC). |
| `bcc` | body | `string[]` | Hayır | Gizli kopya (BCC). |
| `subject` | body | `string` | Hayır | Konu. |
| `text` | body | `string` | Hayır | Düz metin. |
| `html` | body | `string` | Hayır | HTML metni. |

**Örnek istek**

```json
{
  "mailboxId": "12",
  "to": [
    "customer@gmail.com"
  ],
  "subject": "پیشنهاد همکاری",
  "html": "<p>سلام</p>"
}
```

**Örnek yanıt**

```json
{
  "id": "9930"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Posta kutusu bulunamadı veya size ait değil. |
| 400 | `validation_error` | Girdi geçersiz; her alanın hatası `details` içindedir. |

</div>
</details>


<a id="email-empty-folder"></a>
<details>
<summary><code>POST</code> <b>Çöp kutusunu veya spam'i boşaltma</b> — <code>/email/messages/empty</code></summary>

<div>

`POST /email/messages/empty`

Anahtar yetkisi: `email.manage` · Sandbox: Hayır

`trash` veya `spam` klasöründeki tüm e-postaları kalıcı olarak siler.

Bu işlem geri alınamaz. `mailboxId` verilmezse tüm posta kutularınıza uygulanır.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `folder` | body | `string` | Evet | `trash` veya `spam`. |
| `mailboxId` | body | `string` | Hayır | Yalnızca tek bir posta kutusu. |

**Örnek istek**

```json
{
  "folder": "spam"
}
```

**Örnek yanıt**

```json
{
  "removed": 14
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |

</div>
</details>


<a id="email-sync"></a>
<details>
<summary><code>POST</code> <b>Posta kutusunu anında eşitleme</b> — <code>/email/sync</code></summary>

<div>

`POST /email/sync`

Anahtar yetkisi: `email.read` · Sandbox: Hayır

Düzenli eşitlemeyi beklemeden yeni e-postaları hemen sunucudan alır.

`mailboxId` verilmezse tüm posta kutuları eşitlenir. Aynı kutu 3 saniyeden kısa süre önce eşitlendiyse istek yok sayılır. Eşitlemeden sonra `GET /email/otp/wait` veya `GET /email/messages` ile okuyun. Sınır: dakikada 60 istek.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `mailboxId` | body | `string` | Hayır | Yalnızca tek bir posta kutusu. |

**Örnek istek**

```json
{
  "mailboxId": "12"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Posta kutusu bulunamadı veya size ait değil. |
| 429 | `rate_limited` | İstek sayısı sınırı aşıldı; birkaç saniye sonra tekrar deneyin. |

</div>
</details>


<a id="email-list-mailboxes"></a>
<details>
<summary><code>GET</code> <b>Posta kutusu listesi</b> — <code>/email/mailboxes</code></summary>

<div>

`GET /email/mailboxes`

Anahtar yetkisi: `email.read` · Sandbox: Hayır

Kurumsal posta kutularınız, bağladığınız kişisel hesaplar ve size atanmış posta kutuları.

`kind` değeri `hosted` (alan adınızdaki kutu) veya `external` (Gmail, Yahoo, Outlook ve kişisel sunucu) olur. `lastError` son eşitleme hatasını gösterir; örneğin süresi dolmuş uygulama parolası.

**Örnek yanıt**

```json
[
  {
    "id": "12",
    "address": "sales@example.ir",
    "kind": "hosted",
    "displayName": "فروش",
    "status": "active",
    "quotaMb": 2048,
    "usedBytes": 5242880,
    "lastSyncAt": "2026-10-24T08:30:00.000Z",
    "lastError": null
  }
]
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |

</div>
</details>


<a id="email-mailbox-settings"></a>
<details>
<summary><code>GET</code> <b>E-posta istemcisi bağlantı ayarları</b> — <code>/email/mailboxes/{id}/settings</code></summary>

<div>

`GET /email/mailboxes/{id}/settings`

Anahtar yetkisi: `email.read` · Sandbox: Hayır

Outlook, Thunderbird veya mobil cihaz bağlamak için IMAP, POP3 ve SMTP ana bilgisayarı, portu ve güvenlik ayarı.

Kullanıcı adı posta kutusu adresinin kendisidir. Parola, kutu oluşturulurken yalnızca bir kez gösterilir ve sonradan okunamaz; kaybolursa `POST /email/mailboxes/{id}/password` ile yeni parola alın.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Posta kutusu kimliği. |

**Yol parametreleri**

```json
{
  "id": "12"
}
```

**Örnek yanıt**

```json
{
  "username": "sales@example.ir",
  "imap": {
    "host": "mail.example.com",
    "port": 993,
    "security": "SSL/TLS"
  },
  "pop3": {
    "host": "mail.example.com",
    "port": 995,
    "security": "SSL/TLS"
  },
  "smtp": {
    "host": "mail.example.com",
    "port": 587,
    "security": "STARTTLS"
  }
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Posta kutusu bulunamadı veya size ait değil. |

</div>
</details>


<a id="email-update-mailbox"></a>
<details>
<summary><code>PATCH</code> <b>Posta kutusunu düzenleme</b> — <code>/email/mailboxes/{id}</code></summary>

<div>

`PATCH /email/mailboxes/{id}`

Anahtar yetkisi: `email.manage` · Sandbox: Hayır

Görünen adı, imzayı, otomatik yanıtı, iş arkadaşına atamayı ve depolama kotasını değiştirir.

Yalnızca gönderilen alanlar değişir. `null` ile imza veya otomatik yanıt temizlenebilir. Otomatik yanıt bültenlere ve botlara gönderilmez. `quotaMb` paket sınırını aşamaz; daha fazla alan için depolama eklentisi satın alın.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Posta kutusu kimliği. |
| `displayName` | body | `string \| null` | Hayır | Görünen ad. |
| `signature` | body | `string \| null` | Hayır | Otomatik imza (en fazla 5000 karakter). |
| `autoReply` | body | `object \| null` | Hayır | `{enabled, subject, body, until?}`. |
| `assigneeUserId` | body | `string \| null` | Hayır | Posta kutusunun atanacağı iş arkadaşının kimliği. |
| `quotaMb` | body | `number` | Hayır | Depolama kotası (50 ile 1.000.000 MB arası). |
| `portalEnabled` | body | `boolean` | Hayır | Webmail erişimi. |

**Yol parametreleri**

```json
{
  "id": "12"
}
```

**Örnek istek**

```json
{
  "displayName": "تیم فروش",
  "autoReply": {
    "enabled": true,
    "subject": "خارج از دفتر",
    "body": "تا شنبه پاسخ می‌دهیم.",
    "until": "2026-10-31"
  }
}
```

**Örnek yanıt**

```json
{
  "id": "12",
  "address": "sales@example.ir",
  "kind": "hosted",
  "displayName": "فروش",
  "status": "active",
  "quotaMb": 2048,
  "usedBytes": 5242880,
  "lastSyncAt": "2026-10-24T08:30:00.000Z",
  "lastError": null
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Posta kutusu bulunamadı veya size ait değil. |
| 400 | `validation_error` | Girdi geçersiz; her alanın hatası `details` içindedir. |

</div>
</details>


<a id="email-reset-mailbox-password"></a>
<details>
<summary><code>POST</code> <b>Posta kutusu için yeni parola</b> — <code>/email/mailboxes/{id}/password</code></summary>

<div>

`POST /email/mailboxes/{id}/password`

Anahtar yetkisi: `email.manage` · Sandbox: Hayır

Kurumsal posta kutusu için yeni parola üretir (veya istediğiniz parolayı atar) ve o anda bir kez döndürür.

Parola yalnızca posta sunucusunda karma olarak saklanır ve tekrar gösterilemez. Çalışanın e-posta programları yeni parolayla yeniden giriş yapmalıdır. Kendi belirlediğiniz parola en az 10 karakter olmalıdır.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Posta kutusu kimliği. |
| `password` | body | `string` | Hayır | İstenen parola; verilmezse rastgele üretilir. |

**Yol parametreleri**

```json
{
  "id": "12"
}
```

**Örnek yanıt**

```json
{
  "password": "Qx7-mT2pVn9aLc4e"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 403 | `feature_disabled` | Hesabınız için e-posta özelliği (veya `email.hosted` kurumsal e-posta) etkin değil. |
| 404 | `not_found` | Posta kutusu bulunamadı veya size ait değil. |

</div>
</details>


<a id="email-delete-mailbox"></a>
<details>
<summary><code>DELETE</code> <b>Posta kutusunu silme</b> — <code>/email/mailboxes/{id}</code></summary>

<div>

`DELETE /email/mailboxes/{id}`

Anahtar yetkisi: `email.manage` · Sandbox: Hayır

Posta kutusunu ve içindeki tüm e-postaları siler.

Geri alınamaz. Kurumsal kutu posta sunucusundan da silinir; kişisel hesapta yalnızca bağlantı ve IRNoti'de saklanan kopya silinir, asıl posta kutunuz (Gmail vb.) olduğu gibi kalır. Başarılı yanıt gövdesiz `204` olur.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Posta kutusu kimliği. |

**Yol parametreleri**

```json
{
  "id": "12"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Posta kutusu bulunamadı veya size ait değil. |

</div>
</details>


<a id="email-get-domain"></a>
<details>
<summary><code>GET</code> <b>Alan adı ayrıntıları ve DNS kayıtları</b> — <code>/email/domains/{id}</code></summary>

<div>

`GET /email/domains/{id}`

Anahtar yetkisi: `email.read` · Sandbox: Hayır

Alan adının durumu ve oluşturmanız gereken DNS kayıtları (sahiplik doğrulama, MX, SPF, DKIM, DMARC).

Kayıtları alan adının DNS'ine aynen ekleyin, ardından `POST /email/domains/{id}/check` çağrısını yapın. `status` `verified` olmadan gönderme ve alma etkin değildir. DNS yayılımı bazen birkaç saat sürebilir.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Alan adı kimliği. |

**Yol parametreleri**

```json
{
  "id": "3"
}
```

**Örnek yanıt**

```json
{
  "id": "3",
  "name": "example.ir",
  "status": "pending",
  "mode": "hosted",
  "hosted": true,
  "records": [
    {
      "type": "TXT",
      "host": "example.ir",
      "value": "irnoti-verify=abc123",
      "purpose": "verify"
    },
    {
      "type": "MX",
      "host": "example.ir",
      "value": "mail.example.com",
      "priority": 10,
      "purpose": "mx"
    },
    {
      "type": "TXT",
      "host": "example.ir",
      "value": "v=spf1 mx ~all",
      "purpose": "spf"
    },
    {
      "type": "TXT",
      "host": "irnoti._domainkey.example.ir",
      "value": "v=DKIM1; k=rsa; p=MIIB…",
      "purpose": "dkim"
    },
    {
      "type": "TXT",
      "host": "_dmarc.example.ir",
      "value": "v=DMARC1; p=quarantine; rua=mailto:dmarc@example.ir; adkim=r; aspf=r",
      "purpose": "dmarc"
    }
  ]
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 403 | `feature_disabled` | Hesabınız için e-posta özelliği (veya `email.hosted` kurumsal e-posta) etkin değil. |
| 404 | `not_found` | Alan adı bulunamadı veya size ait değil. |

</div>
</details>


<a id="email-set-catch-all"></a>
<details>
<summary><code>PUT</code> <b>Catch-all ayarı</b> — <code>/email/domains/{id}/catch-all</code></summary>

<div>

`PUT /email/domains/{id}/catch-all`

Anahtar yetkisi: `email.manage` · Sandbox: Hayır

Alan adında var olmayan herhangi bir adrese gönderilen e-postayı bir posta kutusuna ulaştırır.

`address`, bu alan adının posta kutularından veya takma adlarından biri olmalıdır. `null` ile Catch-all kapatılır ve var olmayan adrese gelen e-posta reddedilir. Catch-all daha fazla spam alır; spam filtresi ona da uygulanır.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Alan adı kimliği. |
| `address` | body | `string \| null` | Evet | Hedef adres veya null. |

**Yol parametreleri**

```json
{
  "id": "3"
}
```

**Örnek istek**

```json
{
  "address": "info@example.ir"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 403 | `feature_disabled` | Hesabınız için e-posta özelliği (veya `email.hosted` kurumsal e-posta) etkin değil. |
| 404 | `not_found` | Alan adı bulunamadı veya size ait değil. |

</div>
</details>


<a id="email-delete-domain"></a>
<details>
<summary><code>DELETE</code> <b>Alan adını silme</b> — <code>/email/domains/{id}</code></summary>

<div>

`DELETE /email/domains/{id}`

Anahtar yetkisi: `email.manage` · Sandbox: Hayır

Alan adı, tüm posta kutuları, takma adları ve e-postalarıyla birlikte silinir.

Geri alınamaz. Sildikten sonra alan adının DNS kayıtlarını kendi tarafınızdan da temizleyin.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Alan adı kimliği. |

**Yol parametreleri**

```json
{
  "id": "3"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 403 | `feature_disabled` | Hesabınız için e-posta özelliği (veya `email.hosted` kurumsal e-posta) etkin değil. |
| 404 | `not_found` | Alan adı bulunamadı veya size ait değil. |

</div>
</details>


<a id="email-list-aliases"></a>
<details>
<summary><code>GET</code> <b>Takma ad listesi</b> — <code>/email/domains/{id}/aliases</code></summary>

<div>

`GET /email/domains/{id}/aliases`

Anahtar yetkisi: `email.read` · Sandbox: Hayır

Bir alan adının takma adları (yönlendirmeler).

Her takma ad e-postayı bir veya birden fazla posta kutusuna ulaştırır; örneğin `info@` tüm ekip üyelerine.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Alan adı kimliği. |

**Yol parametreleri**

```json
{
  "id": "3"
}
```

**Örnek yanıt**

```json
[
  {
    "id": "7",
    "local": "info",
    "address": "info@example.ir",
    "targets": [
      "sales@example.ir",
      "support@example.ir"
    ]
  }
]
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 403 | `feature_disabled` | Hesabınız için e-posta özelliği (veya `email.hosted` kurumsal e-posta) etkin değil. |
| 404 | `not_found` | Alan adı bulunamadı veya size ait değil. |

</div>
</details>


<a id="email-add-alias"></a>
<details>
<summary><code>POST</code> <b>Takma ad ekleme</b> — <code>/email/domains/{id}/aliases</code></summary>

<div>

`POST /email/domains/{id}/aliases`

Anahtar yetkisi: `email.manage` · Sandbox: Hayır

E-postaları hedef posta kutularına ulaşan yeni bir adres oluşturur.

`local`, `@` işaretinden önceki kısımdır. Takma ad sayısı paket sınırından gelir. Her takma adın en fazla 20 hedefi olur.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Alan adı kimliği. |
| `local` | body | `string` | Evet | Adresin yerel kısmı (en fazla 64 karakter). |
| `targets` | body | `string[]` | Evet | Hedef adresler. |

**Yol parametreleri**

```json
{
  "id": "3"
}
```

**Örnek istek**

```json
{
  "local": "info",
  "targets": [
    "sales@example.ir"
  ]
}
```

**Örnek yanıt**

```json
{
  "id": "7",
  "local": "info",
  "address": "info@example.ir",
  "targets": [
    "sales@example.ir",
    "support@example.ir"
  ]
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 403 | `feature_disabled` | Hesabınız için e-posta özelliği (veya `email.hosted` kurumsal e-posta) etkin değil. |
| 404 | `not_found` | Alan adı bulunamadı veya size ait değil. |
| 400 | `validation_error` | Girdi geçersiz; her alanın hatası `details` içindedir. |

</div>
</details>


<a id="email-update-alias"></a>
<details>
<summary><code>PATCH</code> <b>Takma adın hedeflerini düzenleme</b> — <code>/email/aliases/{id}</code></summary>

<div>

`PATCH /email/aliases/{id}`

Anahtar yetkisi: `email.manage` · Sandbox: Hayır

Bir takma adın hedef listesini değiştirir.

Yeni liste öncekinin yerini tamamen alır.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Takma ad kimliği. |
| `targets` | body | `string[]` | Evet | Hedef adresler. |

**Yol parametreleri**

```json
{
  "id": "7"
}
```

**Örnek istek**

```json
{
  "targets": [
    "support@example.ir"
  ]
}
```

**Örnek yanıt**

```json
{
  "id": "7",
  "local": "info",
  "address": "info@example.ir",
  "targets": [
    "sales@example.ir",
    "support@example.ir"
  ]
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 403 | `feature_disabled` | Hesabınız için e-posta özelliği (veya `email.hosted` kurumsal e-posta) etkin değil. |
| 404 | `not_found` | Takma ad bulunamadı veya size ait değil. |
| 400 | `validation_error` | Girdi geçersiz; her alanın hatası `details` içindedir. |

</div>
</details>


<a id="email-delete-alias"></a>
<details>
<summary><code>DELETE</code> <b>Takma adı silme</b> — <code>/email/aliases/{id}</code></summary>

<div>

`DELETE /email/aliases/{id}`

Anahtar yetkisi: `email.manage` · Sandbox: Hayır

Takma adı siler.

O adrese sonraki e-postalar reddedilir (Catch-all açık değilse).

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Takma ad kimliği. |

**Yol parametreleri**

```json
{
  "id": "7"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 403 | `feature_disabled` | Hesabınız için e-posta özelliği (veya `email.hosted` kurumsal e-posta) etkin değil. |
| 404 | `not_found` | Takma ad bulunamadı veya size ait değil. |

</div>
</details>


<a id="email-list-contacts"></a>
<details>
<summary><code>GET</code> <b>Kişi listesi</b> — <code>/email/contacts</code></summary>

<div>

`GET /email/contacts`

Anahtar yetkisi: `email.read` · Sandbox: Hayır

Arama ve grup filtresiyle e-posta kişileri.

Kişiler e-posta yazarken otomatik tamamlanır; tanınmayan göndericiler de ilk e-postalarından sonra eklenir.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `q` | query | `string` | Hayır | Ad ve adreste arama. |
| `group` | query | `string` | Hayır | Grup adı. |
| `blocked` | query | `boolean` | Hayır | Yalnızca engellenenler. |

**Sorgu parametreleri**

```json
{
  "q": "علی"
}
```

**Örnek yanıt**

```json
[
  {
    "id": "31",
    "email": "ali@example.com",
    "name": "علی رضایی",
    "company": "نمونه",
    "phone": "09120000000",
    "note": null,
    "groups": [
      "مشتری"
    ],
    "isBlocked": false
  }
]
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |

</div>
</details>


<a id="email-add-contact"></a>
<details>
<summary><code>POST</code> <b>Kişi ekleme</b> — <code>/email/contacts</code></summary>

<div>

`POST /email/contacts`

Anahtar yetkisi: `email.manage` · Sandbox: Hayır

Yeni kişi oluşturur.

Yinelenen adres hata verir.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `email` | body | `string` | Evet | E-posta adresi. |
| `name` | body | `string` | Hayır | Ad. |
| `company` | body | `string` | Hayır | Şirket. |
| `phone` | body | `string` | Hayır | Telefon. |
| `note` | body | `string` | Hayır | Not (en fazla 500 karakter). |
| `groups` | body | `string[]` | Hayır | Gruplar (en fazla 10). |
| `isBlocked` | body | `boolean` | Hayır | Engelli; bu göndericinin e-postaları spam'e gider. |

**Örnek istek**

```json
{
  "email": "ali@example.com",
  "name": "علی رضایی",
  "groups": [
    "مشتری"
  ]
}
```

**Örnek yanıt**

```json
{
  "id": "31",
  "email": "ali@example.com",
  "name": "علی رضایی",
  "company": "نمونه",
  "phone": "09120000000",
  "note": null,
  "groups": [
    "مشتری"
  ],
  "isBlocked": false
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 400 | `validation_error` | Girdi geçersiz; her alanın hatası `details` içindedir. |

</div>
</details>


<a id="email-update-contact"></a>
<details>
<summary><code>PATCH</code> <b>Kişiyi düzenleme</b> — <code>/email/contacts/{id}</code></summary>

<div>

`PATCH /email/contacts/{id}`

Anahtar yetkisi: `email.manage` · Sandbox: Hayır

Yalnızca gönderilen alanlar değişir.

Kişiyi engelleme `isBlocked: true` ile yapılır.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Kişi kimliği. |
| `email` | body | `string` | Hayır | E-posta adresi. |
| `name` | body | `string` | Hayır | Ad. |
| `company` | body | `string` | Hayır | Şirket. |
| `phone` | body | `string` | Hayır | Telefon. |
| `note` | body | `string` | Hayır | Not (en fazla 500 karakter). |
| `groups` | body | `string[]` | Hayır | Gruplar (en fazla 10). |
| `isBlocked` | body | `boolean` | Hayır | Engelli; bu göndericinin e-postaları spam'e gider. |

**Yol parametreleri**

```json
{
  "id": "31"
}
```

**Örnek istek**

```json
{
  "isBlocked": true
}
```

**Örnek yanıt**

```json
{
  "id": "31",
  "email": "ali@example.com",
  "name": "علی رضایی",
  "company": "نمونه",
  "phone": "09120000000",
  "note": null,
  "groups": [
    "مشتری"
  ],
  "isBlocked": true
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Kişi bulunamadı veya size ait değil. |
| 400 | `validation_error` | Girdi geçersiz; her alanın hatası `details` içindedir. |

</div>
</details>


<a id="email-delete-contact"></a>
<details>
<summary><code>DELETE</code> <b>Kişiyi silme</b> — <code>/email/contacts/{id}</code></summary>

<div>

`DELETE /email/contacts/{id}`

Anahtar yetkisi: `email.manage` · Sandbox: Hayır

Kişiyi siler.

Önceki e-postalar olduğu gibi kalır.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Kişi kimliği. |

**Yol parametreleri**

```json
{
  "id": "31"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Kişi bulunamadı veya size ait değil. |

</div>
</details>


<a id="email-contacts-csv"></a>
<details>
<summary><code>GET</code> <b>Kişilerin CSV çıktısı</b> — <code>/email/contacts.csv</code></summary>

<div>

`GET /email/contacts.csv`

Anahtar yetkisi: `email.read` · Sandbox: Hayır

Tüm kişiler CSV dosyası olarak.

Yanıt `contacts.csv` adlı `text/csv` içeriğidir ve Farsça Excel'de (UTF-8) doğru açılır.

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |

</div>
</details>


<a id="email-import-contacts-csv"></a>
<details>
<summary><code>POST</code> <b>CSV'den kişi aktarma</b> — <code>/email/contacts/import/csv</code></summary>

<div>

`POST /email/contacts/import/csv`

Anahtar yetkisi: `email.manage` · Sandbox: Hayır

CSV metnini okur ve yeni kişileri ekler.

`email`, `name`, `company`, `phone` ve `groups` sütunları desteklenir; ilk sütun adrestir. Geçersiz veya yinelenen satırlar reddedilir ve yanıtta sayılır. Sınır: dakikada 10 istek.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `text` | body | `string` | Evet | CSV dosyasının içeriği. |

**Örnek istek**

```json
{
  "text": "email,name\nali@example.com,علی\n"
}
```

**Örnek yanıt**

```json
{
  "added": 1,
  "skipped": 0
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 400 | `validation_error` | Girdi geçersiz; her alanın hatası `details` içindedir. |
| 429 | `rate_limited` | İstek sayısı sınırı aşıldı; birkaç saniye sonra tekrar deneyin. |

</div>
</details>


<a id="email-import-contacts-vcard"></a>
<details>
<summary><code>POST</code> <b>vCard'dan kişi aktarma</b> — <code>/email/contacts/import/vcard</code></summary>

<div>

`POST /email/contacts/import/vcard`

Anahtar yetkisi: `email.manage` · Sandbox: Hayır

vCard (.vcf) dosyasını okur ve kişileri ekler.

Telefon ve Gmail kişi dışa aktarımları doğrudan verilebilir. Sınır: dakikada 10 istek.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `text` | body | `string` | Evet | vCard dosyasının içeriği. |

**Örnek istek**

```json
{
  "text": "BEGIN:VCARD\nVERSION:3.0\nFN:علی رضایی\nEMAIL:ali@example.com\nEND:VCARD"
}
```

**Örnek yanıt**

```json
{
  "added": 1,
  "skipped": 0
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 400 | `validation_error` | Girdi geçersiz; her alanın hatası `details` içindedir. |
| 429 | `rate_limited` | İstek sayısı sınırı aşıldı; birkaç saniye sonra tekrar deneyin. |

</div>
</details>


<a id="email-list-labels"></a>
<details>
<summary><code>GET</code> <b>Etiket listesi</b> — <code>/email/labels</code></summary>

<div>

`GET /email/labels`

Anahtar yetkisi: `email.read` · Sandbox: Hayır

Etiketleriniz.

E-postalara `POST /email/messages/actions` ve `action: label` ile uygulanır.

**Örnek yanıt**

```json
[
  {
    "id": "5",
    "name": "مالی",
    "color": "#FF3300"
  }
]
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |

</div>
</details>


<a id="email-add-label"></a>
<details>
<summary><code>POST</code> <b>Etiket oluşturma</b> — <code>/email/labels</code></summary>

<div>

`POST /email/labels`

Anahtar yetkisi: `email.manage` · Sandbox: Hayır

Yeni etiket.

`color`, `#RRGGBB` biçimindedir.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `name` | body | `string` | Evet | Ad (en fazla 60 karakter). |
| `color` | body | `string` | Hayır | `#FF3300` gibi renk. |

**Örnek istek**

```json
{
  "name": "مالی",
  "color": "#FF3300"
}
```

**Örnek yanıt**

```json
{
  "id": "5",
  "name": "مالی",
  "color": "#FF3300"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 400 | `validation_error` | Girdi geçersiz; her alanın hatası `details` içindedir. |

</div>
</details>


<a id="email-update-label"></a>
<details>
<summary><code>PATCH</code> <b>Etiketi düzenleme</b> — <code>/email/labels/{id}</code></summary>

<div>

`PATCH /email/labels/{id}`

Anahtar yetkisi: `email.manage` · Sandbox: Hayır

Etiketin adı veya rengi.

Başarılı yanıt `204` olur.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Etiket kimliği. |
| `name` | body | `string` | Hayır | Ad. |
| `color` | body | `string` | Hayır | Renk. |

**Yol parametreleri**

```json
{
  "id": "5"
}
```

**Örnek istek**

```json
{
  "name": "حسابداری"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Etiket bulunamadı veya size ait değil. |
| 400 | `validation_error` | Girdi geçersiz; her alanın hatası `details` içindedir. |

</div>
</details>


<a id="email-delete-label"></a>
<details>
<summary><code>DELETE</code> <b>Etiketi silme</b> — <code>/email/labels/{id}</code></summary>

<div>

`DELETE /email/labels/{id}`

Anahtar yetkisi: `email.manage` · Sandbox: Hayır

Etiketi tüm e-postalardan kaldırır.

E-postaların kendisi silinmez.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Etiket kimliği. |

**Yol parametreleri**

```json
{
  "id": "5"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Etiket bulunamadı veya size ait değil. |

</div>
</details>


<a id="email-list-rules"></a>
<details>
<summary><code>GET</code> <b>Kural listesi</b> — <code>/email/rules</code></summary>

<div>

`GET /email/rules`

Anahtar yetkisi: `email.read` · Sandbox: Hayır

Gelen e-postayı otomatik işleme kuralları.

Kurallar, `stop` eylemine ulaşılana kadar gelen e-postaya `sort` sırasıyla uygulanır.

**Örnek yanıt**

```json
[
  {
    "id": "2",
    "name": "صورت‌حساب‌ها",
    "mailboxId": null,
    "matchAll": true,
    "conditions": [
      {
        "field": "from",
        "op": "contains",
        "value": "billing@"
      }
    ],
    "actions": [
      {
        "type": "label",
        "labelId": "5"
      },
      {
        "type": "markRead"
      }
    ],
    "sort": 0,
    "enabled": true
  }
]
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |

</div>
</details>


<a id="email-add-rule"></a>
<details>
<summary><code>POST</code> <b>Kural oluşturma</b> — <code>/email/rules</code></summary>

<div>

`POST /email/rules`

Anahtar yetkisi: `email.manage` · Sandbox: Hayır

Gelen e-postalar için yeni kural.

Örnek: göndericisi `billing@` içeren her e-posta «Mali» etiketini alsın ve okundu yapılsın. Otomatik yönlendirme yalnızca geçerli adreslere yapılır.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `name` | body | `string` | Evet | Kural adı. |
| `mailboxId` | body | `string \| null` | Hayır | Yalnızca tek posta kutusu; null ise tümü. |
| `matchAll` | body | `boolean` | Hayır | true tüm koşullar (ve), false herhangi biri (veya) demektir. Varsayılan true. |
| `conditions` | body | `object[]` | Evet | `{field, op, value?}`; field: from, to, subject, body, hasAttachment, category; op: contains, equals, startsWith, endsWith, not_contains, is_true (en fazla 10). |
| `actions` | body | `object[]` | Evet | Şunlardan biri: `{type:"move",folder}`, `{type:"label",labelId}`, `markRead`, `star`, `{type:"forward",to}`, `{type:"category",category}`, `stop` (en fazla 10). |
| `sort` | body | `number` | Hayır | Çalışma sırası; küçük olan önce. |
| `enabled` | body | `boolean` | Hayır | Etkin veya devre dışı. |

**Örnek istek**

```json
{
  "name": "صورت‌حساب‌ها",
  "matchAll": true,
  "conditions": [
    {
      "field": "from",
      "op": "contains",
      "value": "billing@"
    }
  ],
  "actions": [
    {
      "type": "label",
      "labelId": "5"
    },
    {
      "type": "markRead"
    }
  ]
}
```

**Örnek yanıt**

```json
{
  "id": "2",
  "name": "صورت‌حساب‌ها",
  "mailboxId": null,
  "matchAll": true,
  "conditions": [
    {
      "field": "from",
      "op": "contains",
      "value": "billing@"
    }
  ],
  "actions": [
    {
      "type": "label",
      "labelId": "5"
    },
    {
      "type": "markRead"
    }
  ],
  "sort": 0,
  "enabled": true
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 400 | `validation_error` | Girdi geçersiz; her alanın hatası `details` içindedir. |

</div>
</details>


<a id="email-update-rule"></a>
<details>
<summary><code>PATCH</code> <b>Kuralı düzenleme</b> — <code>/email/rules/{id}</code></summary>

<div>

`PATCH /email/rules/{id}`

Anahtar yetkisi: `email.manage` · Sandbox: Hayır

Yalnızca gönderilen alanlar değişir.

Başarılı yanıt `204` olur.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Kural kimliği. |
| `name` | body | `string` | Hayır | Kural adı. |
| `mailboxId` | body | `string \| null` | Hayır | Yalnızca tek posta kutusu; null ise tümü. |
| `matchAll` | body | `boolean` | Hayır | true tüm koşullar (ve), false herhangi biri (veya) demektir. Varsayılan true. |
| `conditions` | body | `object[]` | Hayır | `{field, op, value?}`; field: from, to, subject, body, hasAttachment, category; op: contains, equals, startsWith, endsWith, not_contains, is_true (en fazla 10). |
| `actions` | body | `object[]` | Hayır | Şunlardan biri: `{type:"move",folder}`, `{type:"label",labelId}`, `markRead`, `star`, `{type:"forward",to}`, `{type:"category",category}`, `stop` (en fazla 10). |
| `sort` | body | `number` | Hayır | Çalışma sırası; küçük olan önce. |
| `enabled` | body | `boolean` | Hayır | Etkin veya devre dışı. |

**Yol parametreleri**

```json
{
  "id": "2"
}
```

**Örnek istek**

```json
{
  "enabled": false
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Kural bulunamadı veya size ait değil. |
| 400 | `validation_error` | Girdi geçersiz; her alanın hatası `details` içindedir. |

</div>
</details>


<a id="email-delete-rule"></a>
<details>
<summary><code>DELETE</code> <b>Kuralı silme</b> — <code>/email/rules/{id}</code></summary>

<div>

`DELETE /email/rules/{id}`

Anahtar yetkisi: `email.manage` · Sandbox: Hayır

Kuralı siler.

Daha önce işlenmiş e-postalar değişmez.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Kural kimliği. |

**Yol parametreleri**

```json
{
  "id": "2"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Kural bulunamadı veya size ait değil. |

</div>
</details>


<a id="email-list-templates"></a>
<details>
<summary><code>GET</code> <b>Şablon listesi</b> — <code>/email/templates</code></summary>

<div>

`GET /email/templates`

Anahtar yetkisi: `email.read` · Sandbox: Hayır

Kayıtlı gönderim şablonları.

`POST /email/send` içinde `template: {name, variables}` ile kullanılır.

**Örnek yanıt**

```json
[
  {
    "id": "8",
    "name": "welcome",
    "subject": "خوش آمدید {{name}}",
    "html": "<p>سلام {{name}}</p>",
    "text": null
  }
]
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |

</div>
</details>


<a id="email-delete-template"></a>
<details>
<summary><code>DELETE</code> <b>Şablonu silme</b> — <code>/email/templates/{id}</code></summary>

<div>

`DELETE /email/templates/{id}`

Anahtar yetkisi: `email.manage` · Sandbox: Hayır

Şablonu siler.

Silindikten sonra bu ada başvuran gönderimler `template_not_found` hatası alır.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Şablon kimliği. |

**Yol parametreleri**

```json
{
  "id": "8"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Şablon bulunamadı veya size ait değil. |

</div>
</details>


<a id="email-list-suppressions"></a>
<details>
<summary><code>GET</code> <b>Engel listesi</b> — <code>/email/suppressions</code></summary>

<div>

`GET /email/suppressions`

Anahtar yetkisi: `email.read` · Sandbox: Hayır

Gönderim yapılmayan adresler.

Adresler kalıcı geri dönme (bounce), şikâyet veya abonelikten çıkma sonrasında otomatik eklenir (`reason`); `POST /email/suppressions` ile elle de eklenir (`manual`). Son 500 kayıt döndürülür. Bu adresler gönderim alıcılarından çıkarılır.

**Örnek yanıt**

```json
[
  {
    "id": "40",
    "address": "old@example.com",
    "reason": "bounce",
    "createdAt": "2026-10-02T09:00:00.000Z"
  }
]
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |

</div>
</details>


<a id="email-remove-suppression"></a>
<details>
<summary><code>DELETE</code> <b>Engel listesinden çıkarma</b> — <code>/email/suppressions</code></summary>

<div>

`DELETE /email/suppressions`

Anahtar yetkisi: `email.manage` · Sandbox: Hayır

Bir adrese yeniden izin verir.

Bunu yalnızca adresteki sorunun giderildiğinden eminseniz yapın; geri dönen adrese tekrar tekrar gönderim alan adınızın itibarını düşürür.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `address` | query | `string` | Evet | E-posta adresi. |

**Sorgu parametreleri**

```json
{
  "address": "old@example.com"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |

</div>
</details>


<a id="email-list-otp-relays"></a>
<details>
<summary><code>GET</code> <b>Doğrulama kodu aktarma listesi</b> — <code>/email/otp-relays</code></summary>

<div>

`GET /email/otp-relays`

Anahtar yetkisi: `email.read` · Sandbox: Hayır

E-postaya gelen doğrulama kodunu SMS, Bale veya Telegram'a ileten kurallar.

Kimsenin kodu başkasının numarasına gitmesin diye hedefin bir kodla doğrulanması gerekir (`verified`).

**Örnek yanıt**

```json
[
  {
    "id": "3",
    "channel": "sms",
    "target": "09120000000",
    "mailbox": "login@example.ir",
    "senderContains": "github",
    "label": "کد گیت‌هاب",
    "enabled": true,
    "verified": true,
    "sentTotal": 12,
    "lastSentAt": "2026-10-23T18:00:00.000Z",
    "lastError": null
  }
]
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |

</div>
</details>


<a id="email-add-otp-relay"></a>
<details>
<summary><code>POST</code> <b>Doğrulama kodu aktarması oluşturma</b> — <code>/email/otp-relays</code></summary>

<div>

`POST /email/otp-relays`

Anahtar yetkisi: `email.manage` · Sandbox: Hayır

Posta kutusunda tespit edilen OTP kodunu istenen hedefe otomatik gönderir.

Oluşturduktan sonra hedefe 6 haneli bir kod gönderilir; `POST /email/otp-relays/{id}/verify` ile doğrulayın. `mailbox` ve `senderContains` aktarmanın kapsamını daraltır. `channel` değeri `sms`, `bale` veya `telegram` olur.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `channel` | body | `string` | Evet | Hedef kanal. |
| `target` | body | `string` | Evet | Cep telefonu numarası veya sohbet kimliği. |
| `mailbox` | body | `string` | Hayır | Yalnızca bu posta kutusu. |
| `senderContains` | body | `string` | Hayır | Yalnızca adresi bu metni içeren gönderici. |
| `label` | body | `string` | Hayır | Görünen etiket. |

**Örnek istek**

```json
{
  "channel": "sms",
  "target": "09120000000",
  "senderContains": "github"
}
```

**Örnek yanıt**

```json
{
  "id": "3",
  "channel": "sms",
  "target": "09120000000",
  "mailbox": "login@example.ir",
  "senderContains": "github",
  "label": "کد گیت‌هاب",
  "enabled": false,
  "verified": false,
  "sentTotal": 12,
  "lastSentAt": "2026-10-23T18:00:00.000Z",
  "lastError": null
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 400 | `validation_error` | Girdi geçersiz; her alanın hatası `details` içindedir. |

</div>
</details>


<a id="email-verify-otp-relay"></a>
<details>
<summary><code>POST</code> <b>Aktarma hedefini doğrulama</b> — <code>/email/otp-relays/{id}/verify</code></summary>

<div>

`POST /email/otp-relays/{id}/verify`

Anahtar yetkisi: `email.manage` · Sandbox: Hayır

Hedefe gelen 6 haneli kodu doğrular.

Sınır: dakikada 10 istek. Başarılı yanıt `204` olur.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Aktarma kimliği. |
| `code` | body | `string` | Evet | 6 haneli kod. |

**Yol parametreleri**

```json
{
  "id": "3"
}
```

**Örnek istek**

```json
{
  "code": "482913"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Aktarma bulunamadı veya size ait değil. |
| 400 | `validation_error` | Girdi geçersiz; her alanın hatası `details` içindedir. |
| 429 | `rate_limited` | İstek sayısı sınırı aşıldı; birkaç saniye sonra tekrar deneyin. |

</div>
</details>


<a id="email-resend-otp-relay"></a>
<details>
<summary><code>POST</code> <b>Hedef doğrulama kodunu yeniden gönderme</b> — <code>/email/otp-relays/{id}/resend</code></summary>

<div>

`POST /email/otp-relays/{id}/resend`

Anahtar yetkisi: `email.manage` · Sandbox: Hayır

Hedef doğrulama kodunu yeniden gönderir.

Sınır: dakikada 5 istek. Başarılı yanıt `204` olur.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Aktarma kimliği. |

**Yol parametreleri**

```json
{
  "id": "3"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Aktarma bulunamadı veya size ait değil. |
| 429 | `rate_limited` | İstek sayısı sınırı aşıldı; birkaç saniye sonra tekrar deneyin. |

</div>
</details>


<a id="email-test-otp-relay"></a>
<details>
<summary><code>POST</code> <b>Test gönderimi</b> — <code>/email/otp-relays/{id}/test</code></summary>

<div>

`POST /email/otp-relays/{id}/test`

Anahtar yetkisi: `email.manage` · Sandbox: Hayır

Yolu denemeniz için hedefe örnek bir kod gönderir.

Yalnızca doğrulanmış hedef için. Hedefe gönderim başarısız olursa `ok: false` ve `error` içinde hata metni döner. Sınır: dakikada 5 istek.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Aktarma kimliği. |

**Yol parametreleri**

```json
{
  "id": "3"
}
```

**Örnek yanıt**

```json
{
  "ok": true
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Aktarma bulunamadı veya size ait değil. |
| 429 | `rate_limited` | İstek sayısı sınırı aşıldı; birkaç saniye sonra tekrar deneyin. |

</div>
</details>


<a id="email-toggle-otp-relay"></a>
<details>
<summary><code>PATCH</code> <b>Aktarmayı açma veya kapatma</b> — <code>/email/otp-relays/{id}</code></summary>

<div>

`PATCH /email/otp-relays/{id}`

Anahtar yetkisi: `email.manage` · Sandbox: Hayır

Aktarmayı silmeden etkinleştirir veya devre dışı bırakır.

Başarılı yanıt `204` olur.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Aktarma kimliği. |
| `enabled` | body | `boolean` | Evet | Etkin veya devre dışı. |

**Yol parametreleri**

```json
{
  "id": "3"
}
```

**Örnek istek**

```json
{
  "enabled": false
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Aktarma bulunamadı veya size ait değil. |

</div>
</details>


<a id="email-delete-otp-relay"></a>
<details>
<summary><code>DELETE</code> <b>Aktarmayı silme</b> — <code>/email/otp-relays/{id}</code></summary>

<div>

`DELETE /email/otp-relays/{id}`

Anahtar yetkisi: `email.manage` · Sandbox: Hayır

Aktarmayı siler.

Başarılı yanıt `204` olur.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `id` | path | `string` | Evet | Aktarma kimliği. |

**Yol parametreleri**

```json
{
  "id": "3"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |
| 404 | `not_found` | Aktarma bulunamadı veya size ait değil. |

</div>
</details>


<a id="email-sender-icon"></a>
<details>
<summary><code>GET</code> <b>Gönderici simgesi</b> — <code>/email/sender-icon/{domain}</code></summary>

<div>

`GET /email/sender-icon/{domain}`

Anahtar yetkisi: `email.read` · Sandbox: Hayır

Posta kutusunda gösterilecek gönderici alan adı simge görseli.

Yanıt ikili bir görseldir (JSON değil) ve simgesi olmayan alan adları için varsayılan bir simge döner. Sınır: dakikada 300 istek.

**Parametreler**

| Parametre | Konum | Tür | Zorunlu | Açıklama |
|---|---|---|---|---|
| `domain` | path | `string` | Evet | Alan adı, örneğin `example.com`. |

**Yol parametreleri**

```json
{
  "domain": "example.com"
}
```

**Hatalar**

| HTTP | Kod | Açıklama |
|---|---|---|
| 401 | `unauthorized` | API anahtarı geçersiz veya süresi dolmuş. |
| 403 | `insufficient_scope` | API anahtarında gerekli erişim kapsamı yok. |

</div>
</details>
