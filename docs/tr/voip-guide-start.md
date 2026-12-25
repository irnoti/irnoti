# VoIP eğitimi: Başlangıç

[← Tüm kategoriler](README.md) · [فارسی](../fa/voip-guide-start.md) · [English](../en/voip-guide-start.md) · [العربية](../ar/voip-guide-start.md) · **Türkçe** · [Русский](../ru/voip-guide-start.md)

<div>

Açmak için bir öğeye tıklayın.

</div>

<a id="voip-guide-start"></a>
<details>
<summary>📘 <b>Yol haritası: numara satın almadan ilk aramaya</b></summary>

<div>

Aşağıdaki adımlar basit bir çağrı merkezi kurmanın en kısa yoludur. Her adım bu sayfanın sonraki bölümlerinde anlatılmıştır.

## Adımlar

1. “VoIP numarası” bölümünden bir numara satın alın ve cüzdana para yükleyin.
2. “Dahililer” bölümünde her ekip üyesi için bir dahili oluşturun.
3. “Ekipler ve gruplar” bölümünde birlikte çalması gereken kişileri gruplayın.
4. “Zaman koşulları” bölümünde mesai saatlerini ve tatilleri tanımlayın.
5. Gerekirse “Sesli menü” bölümünde “satış için 1…” menüsünü oluşturun.
6. “Numaralarım” bölümünde her numaranın hedefini seçin ve akışın ön izlemesini görün.
7. Bir test araması yapın ve “Arama raporları” bölümünde sonucu inceleyin.

## İpuçları

- Parçalar sondan başa doğru oluşturulur: önce son hedefler (dahili, ekip), sonra menü ve zaman koşulu, en son numara yönlendirmesi.
- Her parçayı bir kez oluşturur ve birkaç akışta kullanırsınız.

</div>
</details>


<a id="voip-guide-projects"></a>
<details>
<summary>📘 <b>VoIP projesi: dört kullanım modu</b></summary>

<div>

Önce VoIP'i nasıl istediğinizi belirlersiniz; her projenin bir modu vardır ve farklı modlarda birden fazla proje oluşturabilirsiniz.

**Paneldeki yol:** “VoIP projeleri” (`/panel/voip/projects`)

## Adımlar

1. Hat satın alıyorum, barındırma sizde: numarayı satın alın, projeye ekleyin ve gelen arama akışını belirleyin; her şey bizim sunucularımızdadır.
2. Hat satın alıyorum, barındırma bende: numarayı projeye ekleyin ve “bizim tarafımızdan trunk” oluşturun; kullanıcı adı, parola ve adresi kendi santralinize kayıtlı (register) SIP trunk olarak girin.
3. Hat satın almıyorum, kendi santralimi yönetin: santralde Agent kurulum komutunu çalıştırın, kendi operatörünüzün trunk'ını tanımlayın ve numaralarınızı kaydedin; menü, ekip ve softphone bu panelden sizin santralinizde oluşturulur.
4. Yalnızca genel hizmet: hiçbir şey gerekmez; sesli OTP, telefonla doğrulama, kampanya ve softphone için ortak hatları kullanın.
5. Santralin birden fazla IP'si veya alan adı varsa bunları “Adresler ve yedek adresler” bölümüne girin; böylece ana adres kesildiğinde uygulama ve softphone otomatik olarak sıradaki adrese geçer.

## İpuçları

- Her trunk'ın durumunu (bağlı, kopuk, hata) “sağlık denetimi” ile görün; “eşitle” trunk'ı sunucuya yeniden yazar.
- Kendi santraliniz modunda görüşme ücreti kendi operatörünüzledir; biz yalnızca fiyat planına göre yönetim ücreti alırız.

</div>
</details>


<a id="voip-guide-outbound"></a>
<details>
<summary>📘 <b>Giden arama (iki yönlü)</b></summary>

<div>

Önce kendi telefonunuz çalar; yanıtladığınızda hedefe bağlanırsınız. Karşı tarafa gösterilen numara sizin VoIP numaranızdır.

**Paneldeki yol:** “Giden arama” (`/panel/voip`)

## Adımlar

1. Kendi cep/sabit telefon numaranızı “Kimden”, hedefi “Kime” alanına yazın.
2. Gerekirse gösterilecek numara olarak VoIP numaranızı seçin.
3. Kayıt için kayıt seçeneğini açın ve onayı işaretleyin (her iki tarafa da bilgi verilir).
4. “Aramayı başlat”a basın ve telefonunuzu yanıtlayın.

## İpuçları

- Arama süresi otomatik olarak cüzdan bakiyesiyle sınırlanır; hesap asla eksiye düşmez.
- Ücret, başlanan dakika üzerinden ve arama bittikten sonra düşülür.
- Uluslararası arama yalnızca yönetici etkinleştirdiğinde çalışır.

## API

```
curl -X POST https://api.irnoti.com/api/v1/voip/calls \
  -H "Authorization: Bearer $API_KEY" -H "Content-Type: application/json" \
  -d '{"from":"09121234567","to":"02122334455","record":false}'
```

</div>
</details>
