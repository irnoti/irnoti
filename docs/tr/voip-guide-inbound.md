# VoIP eğitimi: Gelen arama

[← Tüm kategoriler](README.md) · [فارسی](../fa/voip-guide-inbound.md) · [English](../en/voip-guide-inbound.md) · [العربية](../ar/voip-guide-inbound.md) · **Türkçe** · [Русский](../ru/voip-guide-inbound.md)

<div>

Açmak için bir öğeye tıklayın.

</div>

<a id="voip-guide-inbound"></a>
<details>
<summary>📘 <b>Her numaranın gelen arama akışı</b></summary>

<div>

Her VoIP numarası için gelen aramanın nereye gideceğini belirlersiniz. Hedef bir numara, dahili, ekip, sesli menü, zaman koşulu, telesekreter veya aramayı sonlandırma olabilir.

**Paneldeki yol:** “Numaralarım” (`/panel/voip/inbound`)

## Adımlar

1. “Numaralarım” bölümünde numarayı açın.
2. Hedef türünü seçin ve oluşturduğunuz parçayı listeden alın.
3. “Yanıtlanmadı” durumu için yedek hedef (örneğin telesekreter) belirleyin.
4. “Akış ön izlemesi” ile hedef zincirini görün ve kaydedin.

## İpuçları

- Zincir en fazla 40 adım olabilir; döngüler (örneğin birbirine dönen iki zaman koşulu) kayıt sırasında reddedilir.
- Bir numara için akış oluşturmazsanız arama, santralin varsayılan ayarlarına göre davranır.

</div>
</details>


<a id="voip-guide-time"></a>
<details>
<summary>📘 <b>Zaman koşulu: mesai saatleri ve tatiller</b></summary>

<div>

Bir “mesai saatleri” koşulu oluşturur, saat içinde kimin yanıtlayacağını ve saat dışında (veya tatillerde) ne olacağını belirtirsiniz. Tüm saatler Tahran saatine göredir.

**Paneldeki yol:** “Zaman koşulları” (`/panel/voip/inbound/time`)

## Adımlar

1. Koşulun adını yazın (örneğin “mesai saatleri”).
2. Haftanın günlerini ve saat aralığını (09:00 – 17:00 gibi) belirtin; bir günde birden fazla aralık da mümkündür.
3. Tatil tarihlerini ekleyin.
4. “Saat içi” ve “saat dışı” hedefini seçin.

## İpuçları

- Bir koşul birkaç numarada kullanılabilir.
- Bir zaman koşulu, döngü oluşturmamak şartıyla başka bir zaman koşuluna gidebilir (örneğin öğle arası).

</div>
</details>


<a id="voip-guide-teams"></a>
<details>
<summary>📘 <b>Ekipler ve gruplar</b></summary>

<div>

Birkaç kişiyi bir ekibe koyun ve aramanın aralarında nasıl çalacağını belirtin.

**Paneldeki yol:** “Ekipler ve gruplar” (`/panel/voip/inbound/teams`)

## Adımlar

1. Üyeleri (numara veya dahili ile) ekleyin.
2. Çaldırma yöntemini seçin: hepsi birlikte, sıralı veya dönüşümlü.
3. Çalma süresini (saniye) ve kimse yanıtlamazsa kullanılacak yedek hedefi belirleyin.

## İpuçları

- Satış ekibi için “hepsi birlikte” en hızlı yanıtı verir; destek için “dönüşümlü” yükü adil dağıtır.

</div>
</details>


<a id="voip-guide-ivr"></a>
<details>
<summary>📘 <b>Sesli menü (IVR)</b></summary>

<div>

“Satış için 1, destek için 2 tuşlayın” gibi bir menü. Her rakam bir hedefe bağlanır.

**Paneldeki yol:** “Sesli menü” (`/panel/voip/inbound/menus`)

## Adımlar

1. Karşılama mesajının metnini yazın (konuşmaya dönüştürülür).
2. 0'dan 9'a kadar her rakam için hedef seçin.
3. Arayan hiçbir şey tuşlamazsa veya geçersiz bir rakam tuşlarsa mesajın kaç kez tekrarlanacağını ve sonrasında ne olacağını belirtin.
4. Menüyü “Numaralarım” bölümünde bir numaraya bağlayın.

## İpuçları

- Bir menü başka bir menüye bağlanabilir (alt menü).
- Mesajları kısa tutun; arayan 4'ten fazla seçeneği aklında tutamaz.

</div>
</details>


<a id="voip-guide-extensions"></a>
<details>
<summary>📘 <b>Dahililer</b></summary>

<div>

Her kişi için bir dahili numara (101 gibi) oluşturur ve aramanın o kişinin softphone'unda ve/veya hangi dış numarada çalacağını belirtirsiniz.

**Paneldeki yol:** “Dahililer” (`/panel/voip/inbound/extensions`)

## Adımlar

1. Dahili numarasını ve adı girin.
2. Aramanın softphone'da, cep numarasında veya her ikisinde çalacağını belirtin.
3. Dahiliyi bir ekipte veya numara yönlendirmesinde kullanın.

</div>
</details>


<a id="voip-guide-blocklist"></a>
<details>
<summary>📘 <b>Engelleme listesi</b></summary>

<div>

Rahatsız edici numaraları engelleyin. Aramaları çalmadan sonlandırılır ve ücreti yoktur.

**Paneldeki yol:** “Engelleme listesi” (`/panel/voip/inbound/blocklist`)

## Adımlar

1. Tam numarayı veya ön eki girin.
2. (İsteğe bağlı) nedeni yazın ve kaydedin.
3. Engeli kaldırmak için satırı silin.

</div>
</details>
