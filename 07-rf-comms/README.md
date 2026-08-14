# RF ve Haberleşme Sistemi (COMMS - Communications)

## 1. Amaç
Uydunun uzaydan (yüzlerce kilometre yukarıdan) Dünya üzerindeki yer istasyonlarıyla güvenilir, kesintisiz ve yüksek hızlı veri alışverişi (Telemetri İndirme ve Telekomut Alma) yapabilmesini sağlamak.

## 2. Nedir?
COMMS sistemi, uydunun Dünya ile olan tek fiziksel (daha doğrusu elektromanyetik) bağıdır. Eğer yönelim sisteminiz bozulursa görev yarım kalır, ancak haberleşme sisteminiz bozulursa uyduyu tamamen kaybedersiniz (Çünkü kurtarma komutu bile yollayamazsınız).
Haberleşme sistemi; vericiler (Transmitters), alıcılar (Receivers), antenler ve bu sinyallerin çözüldüğü modülatörlerden oluşur.

## 3. Neden Önemlidir?
Uzayda sinyal gücü mesafenin karesiyle ters orantılı olarak azalır (Free Space Path Loss). Uydunuzun radyosu sadece birkaç Watt (Örn: 2W) güç çıkışına sahiptir. Bu zayıf sinyalin, 600 km ötedeki atmosferik gürültüleri, yağmuru ve iyonosferi aşıp yer istasyonundaki antene "anlaşılabilir" bir şekilde ulaşması mucizevi bir mühendislik hesabına dayanır.

## 4. Temel Kavramlar ve İlgili Dokümanlar
* **Fiziksel İletişim Hesabı:**
  - [Link Bütçesi (Link Budget)](link-budget.md)
* **Donanım:**
  - [Antenler (Antennas)](antennas.md)
  - [Telsizler (Transceivers - Alıcı/Verici)](transceivers.md)
* **Sinyal İşleme:**
  - [Modülasyon ve Kodlama (Modulation & Encoding)](modulation-encoding.md)
* **Yasal İzinler:**
  - [Frekans Tahsisi (FCC / ITU Regulations)](fcc-itu-regulations.md)

## 5. CubeSat Haberleşme Bantları (Bands)
Uydular verilerinin boyutuna göre farklı frekans bantlarını kullanır:
* **VHF/UHF (144 MHz - 430 MHz):** Amatör telsiz bantlarıdır. Telemetri (Sağlık verisi) ve komut için kullanılır. Hız çok düşüktür (Örn: 9.6 kbps), antenleri uzundur ama her türlü hava şartında (Yağmur/Bulut) çalışır. Yönelim (Pointing) gerektirmez.
* **S-Band (2 GHz) / X-Band (8 GHz):** Yüksek hacimli görev yükü (Kamera vb.) verilerini indirmek için kullanılır. Hızları yüksektir (1 Mbps - 100 Mbps). Ancak yönlü antenler (Patch / Horn antenna) gerektirir ve yağmurdan çok etkilenir (Rain Fade). Uydunun tam olarak yer istasyonuna bakması (Nadir Pointing) zorunludur.

## 6. Sık Yapılan Hatalar
* "Link bütçesini sınırda (0 dB margin) tasarlayalım, nasıl olsa çalışır." demek. Uzayda Güneş patlamaları (Solar Flare) veya yer istasyonunun üzerindeki bulutlar sinyal gürültü oranını (SNR) anında düşürür. Link bütçesinde daima ekstra pay (Margin) bırakılmalıdır.
* Uydunun içerisindeki yüksek hızlı dijital sinyallerin (Örn: İşlemcinin 100 MHz saat frekansının) antenin duyduğu RF frekanslarıyla karışıp telsizi sağır etmesi (EMI/EMC sorunu). RF kabloları mutlaka koaksiyel ve ekranlı (Shielded) olmalıdır.
