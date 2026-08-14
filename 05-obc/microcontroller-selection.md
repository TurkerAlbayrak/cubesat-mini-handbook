# Mikrodenetleyici (MCU) Seçimi

## 1. Amaç
Uydunun beyni olacak donanımı (işlemciyi) sistem gereksinimlerine, güç bütçesine, radyasyon toleransına ve takımın yazılım tecrübesine dayanarak (Trade Study yaparak) analitik bir şekilde seçmek.

## 2. Nedir?
Uydularda genellikle kişisel bilgisayarlardaki gibi bir "Mikroişlemci" (Microprocessor - MPU) yerine, hafızası, çevresel birimleri (UART, SPI, ADC) ve işlemci çekirdeği aynı çip üzerinde olan "Mikrodenetleyiciler" (Microcontroller - MCU) kullanılır. Çünkü MCU'lar çok daha az güç tüketir, çok daha hızlı uyanır (Boot) ve daha kararlıdır.

## 3. Seçim Kriterleri

OBC için MCU seçilirken aşağıdaki metrikler değerlendirilir:

### A. Güç Tüketimi (Power Consumption)
* CubeSat'larda güç bütçesi (Power Budget) kısıtlıdır. MCU'nun çalışırken ne kadar akım çektiği (Active Mode - Örn: mA/MHz) ve uyurken ne kadar güç çektiği (Sleep/Standby) kritik öneme sahiptir.
* **Kural:** Daha yüksek çalışma frekansı (MHz), daha yüksek güç tüketimi demektir. 480 MHz'lik bir çipe ihtiyacınız yoksa 100 MHz'lik bir çip kullanın.

### B. Radyasyon Dayanımı (Radiation Tolerance)
* Ticari, otomotiv veya uzay tipi (Space-grade) olmak üzere 3 farklı sınıf vardır.
* **COTS (Ticari - Commercial Off-The-Shelf):** LEO'da 1-2 yıllık görevler için yeterli olabilir. (Örn: Standart STM32, TI MSP430). Hataları yazılım ve ek donanım korumalarıyla çözmek zorundasınız.
* **Rad-Tolerant / Rad-Hard:** Radyasyona karşı donanımsal korumaya sahip pahalı ve devasa işlemcilerdir (Örn: Vorago, Cobham). Küp uydularda nadiren kullanılır (Çok pahalı ve yüksek güç tüketimi).
* **Uzay Tarihçesi (Flight Heritage):** Bir işlemcinin daha önce uzaya çıkmış ve başarılı olmuş olması, datasheette yazan değerlerden çok daha önemlidir.

### C. İşlem Gücü ve Mimarisi
* **ARM Cortex-M Serisi:** (Özellikle M4 ve M7), FPU (Floating Point Unit - Kayan Nokta Birimi) içerdikleri için yörünge ve ADCS hesaplamalarında çok başarılıdır. CubeSat'ların %80'inde kullanılır.
* **RISC-V:** Gelecek vaat eden açık kaynaklı bir mimaridir.
* **AVR / 8-bit:** Günümüzde bir uydunun ana bilgisayarı olmak için çok yavaştır, ancak EPS veya diğer modüllerin alt kontrolcüleri olarak kullanılabilirler.

**Örnek MCU Seçim Karşılaştırma Matrisi (Trade Study):**

| MCU Ailesi | Radyasyon Dayanımı | Güç Tüketimi (Aktif) | İşlem Gücü / FPU | CubeSat OBC Kullanımı |
| :--- | :--- | :--- | :--- | :--- |
| **STM32F4/F7 (Cortex-M4/M7)** | Düşük (COTS) - Latch-up riski | Düşük (Tipik: ~50-100mA) | Çok Yüksek / Var | En Yaygın (Watchdog ile korunur) |
| **TI MSP430** | Orta (Uzay tarihçesi iyi) | Çok Düşük (Tipik: ~5mA) | Düşük / Yok | EPS ve Alt Sistem Kontrolcüleri |
| **Vorago VA10820 (Cortex-M0)** | Çok Yüksek (Rad-Hard) | Düşük / Orta | Düşük / Yok | Derin Uzay veya Yüksek İrtifa (MEO/GEO) |
| **Xilinx Zynq (ARM + FPGA)** | Düşük/Orta | Çok Yüksek (Tipik: >500mA)| Aşırı Yüksek / Var | Sadece Yüksek Veri İşleme (Payload/SDR) |

### D. Çevresel Birimler (Peripherals)
* "Kaç tane UART, SPI, I2C, CAN portuna ihtiyacımız var?" (Interface Control Document - ICD'ye bakılır). Seçilen MCU bu I/O sayısını rahatça karşılamalıdır.
* DMA (Direct Memory Access) donanımı mutlaka olmalıdır (İşlemciyi yormadan veriyi radyoya veya hafızaya aktarmak için).

## 4. COTS Yaklaşımı (Ticari Çip Kullanımı)
Milyon dolarlık Rad-Hard çipler yerine, 5 dolarlık otomotiv/endüstriyel kalite bir çip (Örn: STM32 veya Atmel SAM serisi) seçilip etrafına sıkı bir **Hata Koruması (Fault Protection)** mimarisi kurmak, günümüz Yeni Uzay (New Space) anlayışının temelidir.
Yani; "İşlemcim radyasyondan etkilenecek ve kilitlenecek. Ben bunu kabul ediyorum, kilitlendiğinde onu sıfırlayıp 1 saniye içinde geri getirecek bir Watchdog sistemi tasarlayacağım." felsefesidir.

## 5. Sık Yapılan Hatalar
* FPGA'ler ile MCU'ları karıştırmak. FPGA (Field Programmable Gate Array) görüntü işleme gibi spesifik donanımsal işlemlerde mükemmeldir, ancak tek başına uydunun işletim sistemini koşmak (Scheduling) için çok karmaşık, yüksek güç tüketen ve programlaması zor bir cihazdır.
* Sadece takım lideri Arduino'ya aşina olduğu için (veya kütüphanesi bol diye) uyduya hobi seviyesi MCU koymak.
