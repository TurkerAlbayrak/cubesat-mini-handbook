# OBC Donanım Mimarisi (Architecture)

## 1. Amaç
Uçuş bilgisayarının donanımsal yapı taşlarını ve bu taşların birbiriyle nasıl haberleştiğini tanımlamak.

## 2. Nedir?
OBC donanım mimarisi; mikrodenetleyici (MCU), hafıza birimleri (Memory), zamanlayıcılar (RTC), bekçi köpekleri (Watchdog) ve dış dünyayla iletişim kuran arayüzlerin (Transceivers) aynı PCB üzerinde nasıl bir araya geldiğini gösteren tasarım bütünüdür.

## 3. Temel Blok Diyagram Bileşenleri

Tipik bir CubeSat OBC donanımında şu temel bloklar bulunur:

1. **MCU (Microcontroller Unit):** Sistemin beyni (Örn: ARM Cortex-M4 / M7).
2. **Voltaj Regülasyonu (Power):** EPS'den gelen 5V veya 3.3V'u alıp, MCU'nun iç çekirdek voltajlarına (Örn: 1.8V, 1.2V) çeviren yerel (on-board) LDO'lar.
3. **Zamanlama (Clock & RTC):** 
   * **HSE (High-Speed External):** MCU'nun ana çalışma frekansı için kristal osilatör (Örn: 8 MHz, 16 MHz).
   * **RTC (Real-Time Clock):** Uydunun zamanı tuttuğu, uykuda bile (veya ana güç kesilse bile bir super-capacitor ile) çalışan düşük hızlı (32.768 kHz) kristal osilatör.
4. **Hafıza (Memory & Storage):**
   * **SRAM / MRAM:** Yazılımın koştuğu hızlı hafıza.
   * **NOR / NAND Flash:** İşletim sisteminin ve kodun kalıcı tutulduğu bellek.
   * **SD Kart / eMMC:** Yüksek hacimli görev yükü (Kamera) verilerinin tutulduğu alan.
5. **Hata Yönetim Donanımı:**
   * **External Hardware Watchdog:** MCU'yu dışarıdan resetleyen donanım (Örn: TI TPS382x).
   * **Latch-up Koruması:** Sensörlere veya hafızaya giden akımı kesebilen Load Switch'ler.
6. **Arayüz (Interface) Çipleri:**
   * CAN alıcı-vericileri (Transceiver).
   * RS-485 / RS-422 hat sürücüleri.

## 4. Donanımsal Haberleşme Yolları (Buses)
OBC, diğer sistemlerle konuşmak için işlemcinin çevre birimlerini (Peripherals) kullanır:

* **I2C:** Genellikle düşük hızlı EPS telemetrisi veya basit ısı sensörleri için. (Çoklu Master (Multi-Master) yapılabilir ama kilitlenmeye çok müsaittir, dikkatli yazılmalıdır).
* **SPI:** Radyo modülü, SD Kart veya Flash hafızalar gibi yüksek hızlı veri aktarımı gerektiren donanımlar için. (Güvenilirdir, Master-Slave mimarisidir).
* **UART:** Seri haberleşme, debug ekranı, GPS verisi okumak veya basit payload'lar için. Uzun kablolarda (Örn: RS-422'ye çevrilerek) gürültü bağışıklığı yüksektir.
* **CAN Bus:** Özellikle otomotivden uzaya geçen, çoklu-nokta (Multi-node) haberleşme için harika bir standarttır (CSP - CubeSat Space Protocol genellikle CAN üzerinden koşar).

## 5. Sık Yapılan Hatalar
* **I2C Kilitlenmesi:** Uzay ortamında I2C veri yolu (SDA/SCL) kilitlenmeye (Stuck) çok yatkındır. OBC, bu hatların elektriğini (Load switch ile) kesip yeniden başlatabilecek donanımsal yeteneğe sahip değilse, o hattan bir daha veri alınamaz.
* **Kristal Seçimi:** Kristaller (Crystals) mekanik bileşenlerdir. Titreşim (Vibration) testlerinde kırılabilirler. Uzay için yüksek şok (Shock) dayanımlı, küçük kılıflı kristaller (veya TCXO/MEMS osilatörler) seçilmelidir.
