# Yerleşik Bilgisayar (OBC - On-Board Computer)

## 1. Amaç
Uydunun beyni olan Yerleşik Bilgisayarın (OBC) donanım mimarisini, mikrodenetleyici seçim kriterlerini, hafıza (Memory/Storage) yapılarını ve uzay ortamında donanım seviyesinde hatadan kurtulma mekanizmalarını açıklamak.

## 2. Nedir?
OBC, uydunun tüm alt sistemlerini yöneten ana donanım modülüdür. Yörünge tahminlerini yapar, güneşin nerede olduğunu hesaplayarak ADCS'ye yön komutu verir, görev yükünden (Payload) gelen verileri paketleyip radyoya (COMMS) iletir ve tüm sistemin sağlık durumunu (Telemetri) denetler.

Bu klasör, OBC'nin **Donanım (Hardware)** tarafına odaklanır. Uçuş yazılımının (Flight Software) nasıl yazılacağı [08-flight-software](../08-flight-software/README.md) klasöründe anlatılmıştır.

## 3. Neden önemlidir?
OBC çalışmayı durdurursa uydu ölür. Radyasyon (Single Event Upset) kaynaklı bir hafıza hatası veya voltaj dalgalanması (Brownout) nedeniyle çökebilecek en kritik sistemdir. Bu nedenle uzay tipi bilgisayar tasarımları, ticari bilgisayarlardan çok farklı koruma katmanlarına sahiptir.

## 4. Temel Kavramlar ve İlgili Dokümanlar
* **Donanım Mimarisi:** OBC'nin genel yapısı ve modülleri.
  - [OBC Donanım Mimarisi](architecture.md)
* **İşlemci Seçimi:** Hangi MCU kullanılmalı? (ARM, RISC-V, AVR).
  - [Mikrodenetleyici Seçimi](microcontroller-selection.md)
* **Önyükleme:** İşlemci elektriği aldığında ilk ne yapar?
  - [Boot Süreci (Boot Process)](boot-process.md)
* **Hafıza ve Depolama:** RAM, Flash, EEPROM, MRAM ve SD Kartlar.
  - [Hafıza (Memory)](memory.md) ve [Depolama (Storage)](storage.md)
* **Hata Yönetimi ve Donanımsal Koruma:**
  - [Bekçi Köpeği (Watchdog)](watchdog.md)
  - [Yedeklilik (Redundancy)](redundancy.md)
  - [Hata Yönetimi (Fault Management)](fault-management.md)

## 5. Sistem İçindeki Yeri
OBC, tüm veri iletişim hatlarının (I2C, SPI, CAN, UART) **Master (Yönetici)** tarafıdır. 
* EPS'den (I2C) güç durumunu okur.
* Radyodan (UART veya SPI) telekomut alır.
* ADCS sensörlerini (I2C/SPI) okur ve eyleyicilere komut gönderir.

## 6. Sık Yapılan Hatalar
* "Daha güçlü iyidir" diyerek CubeSat'a Linux koşan, gigahertz hızında çok yüksek güç tüketen ve radyasyona aşırı hassas işlemciler (Örn: Raspberry Pi CM4) koymak. Uyduda sadelik (Simplicity) ve güvenilirlik (Reliability) her zaman performanstan önde gelir.
* Haberleşme hatlarında (I2C, SPI) Pull-up dirençlerini yanlış hesaplamak veya gürültüye (EMI) açık, çok uzun kablolar kullanmak.

## 7. OBC Tasarım Checklist'i
- [ ] İşlemci gücü (MIPS/CoreMark) gereksinimleri (Yazılımın ihtiyacı) hesaplandı.
- [ ] Donanımsal Watchdog eklendi.
- [ ] RTC (Real-Time Clock) için harici batarya veya kapasitör sağlandı.
- [ ] Hafızalar (Flash/SRAM) için radyasyon koruması (EDAC/ECC) planlandı.
- [ ] Tüm veri arayüzleri (SPI, I2C, UART) için doğru voltaj seviyeleri ve pull-up dirençleri (ICD'ye uygun olarak) doğrulandı.

## 8. Kaynaklar
* ECSS-E-ST-50C (Space Engineering - Communications)
