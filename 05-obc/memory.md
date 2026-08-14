# Hafıza (Memory)

## 1. Amaç
Uçuş yazılımının koştuğu değişken bellek (SRAM) ve işletim sisteminin tutulduğu uçucu olmayan belleklerin (Flash/EEPROM/MRAM) uzay radyasyonuna karşı nasıl seçileceğini ve korunacağını anlamak.

## 2. Hafıza Tipleri ve Radyasyon Etkisi
Uzayda elektronik hafızaların karşılaştığı en büyük sorun **Single Event Upset (SEU - Tekil Olay Etkisi)** adı verilen radyasyon kaynaklı hatalardır. Yüksek enerjili bir parçacık bir hafıza hücresine çarptığında, oradaki lojik "0" bilgisini "1" yapabilir (Bit flip).

### A. SRAM (Static RAM)
* Yazılımın çalışma zamanlı değişkenlerinin ve RTOS yığınlarının (Stack/Heap) tutulduğu yerdir. Genellikle MCU içindedir.
* Radyasyona (SEU) en açık hafıza türüdür. Çok sık bit-flip yaşanır.

### B. Flash Bellek (NOR / NAND)
* İşletim sisteminin ve uçuş kodunun (İmajların) tutulduğu kalıcı belleklerdir (OBC üzerinde harici SPI Flash olarak bulunurlar).
* NAND yapıları yoğun veri depolamak (SD Kart gibi), NOR yapıları ise yazılım koşmak için uygundur (Çünkü bayt bazında okunabilir).
* Flash bellekler radyasyondan etkilenir. Çok şiddetli parçacıklar çipin kontrol devresini kalıcı bozabilir.

### C. EEPROM / FRAM / MRAM
* **EEPROM:** Sensör kalibrasyon verileri, boot sayaçları, uydunun kimlik bilgileri gibi silinmemesi ve sık değişmeyen kritik veriler için kullanılır. Çok güvenilirdir ancak yavaştır.
* **FRAM / MRAM (Manyetik RAM):** Yeni nesil uzay görevlerinde en popüler çözümdür. Mıknatıslanma prensibiyle çalıştığı için radyasyona (SEU'ya) karşı **doğal bir bağışıklığı** vardır. Veri kalıcıdır ve SRAM kadar hızlı yazılabilir. Kritik görev durumu (State) değişkenleri MRAM'de tutulur.

## 3. Donanımsal Hafıza Koruması

### ECC (Error Correction Code)
Gelişmiş mikrodenetleyiciler ve harici hafızalar ECC donanımına sahiptir.
* Veri yazılırken yanına ekstra (Parity/Check) bitleri eklenir.
* Okunurken bu bitler denetlenir.
* **SEC-DED (Single Error Correction - Double Error Detection):** Çip, 1 bitlik hatayı (SEU) **kendi kendine donanımsal olarak düzeltir**. 2 bitlik hata olursa (düzeltemez ama) en azından hata olduğunu MCU'ya bildirir (Exception).

Uzay görevlerinde RAM'inde ECC donanımı olmayan MCU kullanmak intihardır.

## 4. Yazılımsal Hafıza Koruması (Memory Scrubbing - Yıkama)
Eğer RAM'de bir SEU (Bit flip) olduysa, o veri kullanılana kadar orada kalır. Birden fazla parçaçık aynı adrese çarparsa (Multi-bit upset), ECC bunu düzeltemez.
Bunu önlemek için yazılım periyodik olarak tüm hafızayı "okur ve tekrar yazar" (Scrubbing). Okuma esnasında donanımsal ECC tekli hatayı düzeltir ve düzelmiş haliyle RAM'e geri yazar. Böylece hataların birikmesi (Accumulation) engellenir.

## 5. Sık Yapılan Hatalar
* Kritik boot ayarlarını veya antenin açılıp açılmadığı (Deployment State) bilgisini sadece SRAM'de tutmak. Uydu reset yediğinde bu bilgi silinir.
* Harici bir SPI Flash kullanıp, yazılım imajlarını şifrelememek (CRC'siz) veya üçlü yedeklememek (TMR).
