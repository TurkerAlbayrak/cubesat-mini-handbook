# Termal Kontrol Sistemi (TCS - Thermal Control System)

## 1. Amaç
Uydunun uzaydaki aşırı sıcak (Güneşte +120°C) ve aşırı soğuk (Gölgede -100°C) ortam şartlarında hayatta kalmasını ve tüm donanımların (özellikle batarya ve optik sistemlerin) çalışma sıcaklık aralıklarında tutulmasını sağlamak.

## 2. Nedir?
Dünyada bir bilgisayar ısındığında onu bir fanla soğutursunuz (Konveksiyon / Taşınım). Uzayda hava (vakum) olmadığı için konveksiyon yoktur! Isı sadece "İletim (Conduction)" ile metal üzerinden veya "Işıma (Radiation)" ile elektromanyetik dalga olarak uzaya atılabilir. Termal Kontrol Sistemi (TCS), uydunun ısıl dengesini (Heat Balance) yöneten bir mühendislik disiplinidir.

## 3. Neden Önemlidir?
* **Batarya Ölümü:** Lityum İyon piller 0°C'nin altında şarj edilirse içlerinde lityum kaplaması (Plating) oluşur ve pil kalıcı olarak ölür/patlar. Pillerin 0°C ile +40°C arasında tutulması zorunludur.
* **Optik Bozulma:** Kameranın lensine bağlanan alüminyum gövde soğuktan dolayı büzüşürse (Isıl genleşme), kameranın odak noktası (Focus) kayar ve bulanık fotoğraflar çekersiniz.

## 4. Temel Kavramlar ve İlgili Dokümanlar
* **Uzay Isıl Ortamı:**
  - [Uzay Çevresi ve Isıl Yükler (Space Environment)](space-environment.md)
* **Pasif Sistemler (TCS'nin Temeli):**
  - [Pasif Termal Kontrol (Passive Control)](passive-control.md)
* **Aktif Sistemler (Elektrik Harcayanlar):**
  - [Aktif Termal Kontrol (Active Control)](active-control.md)
* **Test ve Doğrulama:**
  - [Termal Vakum Testi (TVAC)](thermal-testing.md)

## 5. CubeSat'larda Termal Yaklaşım
CubeSat'lar güç fakiri (Power-poor) sistemlerdir. Bu nedenle uydunun içini ısıtmak veya soğutmak için sürekli elektrik harcayan Aktif sistemler (Isıtıcılar) olabildiğince az kullanılır. Sorunun %90'ı boyalar, kaplamalar, termal bantlar ve iletkenlik (Pasif Termal Kontrol) ile çözülmeye çalışılır.

## 6. Sık Yapılan Hatalar
* "İşlemcim zaten ısınıyor, piller de aynı kutuda, onlar da ısınır" deyip işlemci ile batarya arasındaki vakumlu boşluğu (İletim yokluğunu) unutmak. Vakumda yan yana duran iki cisim birbirini ısıtmaz (Işıma haricinde).
* Dünyada yapılan testlerde uydunun ısınmadığını görüp uzayda da ısınmayacağını sanmak. (Dünyadaki havadan dolayı olan doğal soğutma uzayda yoktur).
