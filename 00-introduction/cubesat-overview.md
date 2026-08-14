# CubeSat Nedir? (CubeSat Overview)

## 1. Amaç
CubeSat (Küp Uydu) standardının ne olduğunu, neden ortaya çıktığını ve tasarımcıya hangi avantajları/kısıtlamaları getirdiğini anlamak.

## 2. Nedir?
CubeSat, uzay araştırmalarını üniversiteler ve küçük organizasyonlar için daha erişilebilir hale getirmek amacıyla 1999 yılında Cal Poly ve Stanford Üniversitesi tarafından geliştirilen bir "Pico/Nano-Satellite" standardıdır.

Temel birimi **1U (One Unit)** olarak adlandırılır.
* **1U Boyutları:** Yaklaşık 10 cm x 10 cm x 10 cm (Kesin boyutlar standartla belirlenmiştir, mekanik toleranslar çok kritiktir).
* **1U Kütlesi:** Genellikle maksimum 1.33 kg ile 2.0 kg arasında (Fırlatıcıya göre değişir).

CubeSat'lar ihtiyaç duyulan hacme göre birleştirilebilir: 1U, 2U, 3U, 6U, 12U vb.

## 3. Neden önemlidir? (Neden kullanıyoruz?)
* **Standardizasyon:** Fırlatıcı (Launch Vehicle) ile uydu arasındaki arayüz standarttır (P-POD - Poly Picosatellite Orbital Deployer). Bu sayede uydu, herhangi bir roketin boş kalan köşesine uygun maliyetle "ikincil yük" (piggyback) olarak eklenebilir.
* **Maliyet:** Geleneksel uydular yüz milyonlarca dolara mal olurken, CubeSat'lar COTS (Commercial Off-The-Shelf - Ticari Hazır) bileşenler kullanarak yüz binlerce dolara üretilebilir.
* **Geliştirme Hızı:** Geliştirme süresi 1-2 yıl gibi çok daha kısadır.

## 4. CubeSat Tasarım Kısıtlamaları (Design Constraints)

CubeSat tasarlamak demek, çok kısıtlı bir hacme ve kütleye tüm uzay aracını sığdırmak demektir. Bu durum mühendislere şu zorlukları getirir:

1. **Power (Güç) Kısıtlaması:** Yüzey alanı küçüktür, dolayısıyla takılabilecek güneş paneli (Solar Panel) sayısı azdır. Güç bütçesi (Power Budget) genellikle birkaç Watt ile sınırlıdır (Deployable/açılabilir paneller yoksa).
2. **Thermal (Isıl) Hacim:** Çok küçük bir hacimde ısınan elektronik bileşenlerin (özellikle verici / Transmitter) soğutulması zordur.
3. **Mekanik Toleranslar:** Uydunun deployer'a (fırlatıcı tüpe) sıkışmaması için dış boyut toleransları milimetrenin onda biri hassasiyetindedir. Dış yüzeyde raylar (rails) bulunur.

## 5. Sistem İçindeki Yeri
Tüm takımın uyması gereken *fiziksel ve operasyonel çerçeve* CubeSat standardıdır (Cal Poly CubeSat Design Specification - CDS). Tüm gereksinimler bu standarda uygun olmalıdır.

## 6. Sık Yapılan Hatalar
* **Dış boyut ihlali:** Vida başlarının (fastener heads) veya panellerin izin verilen dış zarfı (Envelope) aşması. Bu, uydunun deployer'a girmemesine neden olur.
* **Ağırlık limitini aşmak:** Alt sistemlerin ağırlık marjlarını (Margin) düzgün yönetememesi sonucu limitin aşılması.
* **Deploy switch tasarımı:** Fırlatma sırasında uydunun tamamen kapalı olmasını sağlayan switch'lerin yanlış mekanik tasarımı.

## 7. Kaynaklar
* [Cal Poly CubeSat Design Specification (CDS)](https://www.cubesat.org/) (Güncel versiyonu kontrol ediniz)
