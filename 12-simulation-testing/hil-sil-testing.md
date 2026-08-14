# HIL ve SIL Testleri (Döngüde Donanım/Yazılım)

## 1. Amaç
Uydunun uzaydaki çevresel şartlarını (Yörünge mekaniği, Güneş açıları, Manyetik alan) matematiksel olarak simüle ederek, uçuş yazılımını veya fiziksel donanımı bu "Sanal Uzay" içerisinde sınamak.

## 2. SIL (Software-in-the-Loop) - Döngüde Yazılım
Henüz ortada fiziksel bir donanım (OBC veya ADCS kartı) yokken yapılan testtir.
* **Nasıl Çalışır:** Uydunuzun C/C++ ile yazılmış uçuş yazılımı (Flight Software), bir Linux veya Windows bilgisayarda (Sanki uzay bilgisayarıymış gibi) derlenip çalıştırılır.
* Karşısında da bir Simülatör Yazılımı (Örn: MATLAB/Simulink veya Basilisk) çalışır.
* Simülatör yazılıma sanal sensör verileri yollar (Örn: "Şu an Güneş sensörü 45 derece görüyor"). Uçuş yazılımı bu veriyi işler, "Tepki tekerleğini 1000 RPM döndür" komutunu verir. Simülatör bu komutu alıp sanal uydunun yönelimini değiştirir ve yeni sensör verisini yollar.

**SIL (Yazılım) Testi İçin Sensör Okuma Kodu (Mocking):**
Aşağıdaki örnekte, yazılım uzayda donanımdan (I2C) okuma yaparken, SIL modunda derlendiğinde simülatörün paylaşımlı belleğinden veya UDP soketinden okuma yapar.
```c
// sensor.c
float Read_Sun_Sensor(void) {
#ifdef TARGET_HARDWARE  // Gerçek uçuş donanımı için derlenmişse
    uint8_t buffer[2];
    I2C_Read(0x20, buffer, 2); 
    return Calculate_Angle(buffer);
#else                   // SIL Testi için PC'de (Linux/Windows) derlenmişse
    // TCP/UDP Soket üzerinden MATLAB simülatöründen gelen sanal açıyı oku
    return Socket_Receive_Virtual_Sensor_Angle();
#endif
}
```

* **Kullanımı:** Algoritmaların, State-Machine (Durum Makinesi) mantığının ve kontrol denklemlerinin (PID) çok hızlı, ucuz ve güvenli bir şekilde doğrulanmasını sağlar.

## 3. HIL (Hardware-in-the-Loop) - Döngüde Donanım
Uçuş kodunuz SIL'de mükemmel çalışsa da, gerçek fiziksel işlemcinin içine girdiğinde (Örn: ARM Cortex-M4) bellek sınırlarına takılabilir, I2C yolları tıkanabilir veya işlemci hızı yetmeyebilir. Bunu test etmek için HIL yapılır.
* **Nasıl Çalışır:** Gerçek uçuş bilgisayarı (OBC) masanın üzerindedir. Kod onun içindedir.
* Dev bir Simülasyon Bilgisayarı (Örn: dSPACE veya Speedgoat), uzay simülasyonunu çalıştırır. Ancak verileri Ethernet üzerinden değil, doğrudan kablolarla (UART, SPI, I2C veya Analog sinyaller olarak) OBC'nin fizikel pinlerine basar.
* OBC "Gerçekten uzayda olduğunu" sanır. Donanım hızında, fiziksel veriyollarındaki elektriksel gürültülerle birlikte tüm sistemi yönetmeye çalışır.

### ADCS için HIL Örneği (Air Bearing Table)
En gelişmiş HIL testlerinden biri Hava Yataklı Masa (Air Bearing) testidir.
* Uydunun gerçek donanımları, sürtünmesi sıfıra yakın (havayla havada duran) bir platformun üzerine konur.
* Odanın etrafına Güneşi taklit eden dev spot ışıkları ve Dünyanın manyetik alanını taklit eden Helmholtz Kafesleri yerleştirilir.
* ADCS sistemi tamamen gerçek fizik (Newton yasaları) ile sensörlerini okur, gerçek motorlarını çalıştırarak kendini havada çevirmeye (Dengelemeye) çalışır. ADCS tasarımının nihai kanıtıdır.

## 4. Sık Yapılan Hatalar
* **Zaman Senkronizasyonu (Real-Time Constraint):** Simülatör bilgisayarınızın çok yavaş çalışması ve OBC'ye saniyede 1 kez sensör verisi atması gerekirken, Windows'un arkaplan işlemleri yüzünden bu sürenin 1.2 saniyeye sarkması. HIL simülatörleri mutlaka Gerçek Zamanlı İşletim Sistemi (RTOS - Örn: QNX veya Linux Preempt-RT) üzerinde koşmalı ve zamanı (Tick) KESİN olarak tutturmalıdır.
* HIL simülasyonuna sensör gürültülerini (White Noise) ve uzay radyasyonundan kaynaklı Bit Tersinmelerini (SEU - Single Event Upset) eklemeyi unutmak. Kusursuz veriyle test edilen yazılım, uzaydaki gürültülü sensörlerle karşılaşınca çöker.
