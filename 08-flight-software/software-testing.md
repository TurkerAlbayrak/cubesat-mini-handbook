# Yazılım Test Süreçleri (Software Testing)

## 1. Amaç
Uçuş yazılımının (FSW) her bir fonksiyonunun, modülünün ve bütününün, fırlatmadan önce (ve hatta donanım üretilmeden önce) beklenen tepkileri verdiğini matematiksel olarak kanıtlamak.

## 2. Neden Önemlidir?
Uydularda yazılım "çalışana kadar kodu düzelt, derle, tekrar yükle" (Trial and error) mantığıyla yazılamaz. Çünkü donanım laboratuvarda çalışsa da uzayda farklı tepkiler verebilir. Testler, kodun tüm senaryolarda (Özellikle uç durumlarda - Edge Cases) çökmediğini ispatlamak için yazılır.

## 3. Test Seviyeleri (V-Model Yaklaşımı)

### A. Birim Testi (Unit Testing)
* En alt seviye testtir. Donanıma (MCU'ya) veya RTOS'a ihtiyaç duymadan, kodun sadece mantıksal (Math/Logic) kısımları PC üzerinde (Örn: x86 mimarisinde GCC ile) test edilir.
* **Nasıl Yapılır:** C/C++ için Ceedling, Unity veya GoogleTest gibi Framework'ler kullanılır. Donanıma bağlı fonksiyonlar "Sahte (Mock)" fonksiyonlarla değiştirilir (Mocking).

**C Dilinde Unit Test (Mocking) Örneği (Unity Framework):**
```c
// Asıl Fonksiyon (Test edilecek)
void Check_Battery_Temp(void) {
    // Read_ADC_Temp() donanımsal bir fonksiyondur, PC'de çalışmaz.
    // Bu yüzden test framework'ünde Mock (Sahte) fonksiyon yazılır.
    float temp = Read_ADC_Temp(); 
    if(temp > 60.0f) {
        Trigger_Safe_Mode();
    }
}

// Test Kodu (PC'de çalışır)
void test_Battery_OverTemp_Should_Trigger_SafeMode(void) {
    // Mock'a "Sana sorulduğunda 65.0 döndür" diyoruz
    Read_ADC_Temp_ExpectAndReturn(65.0f); 
    // Trigger_Safe_Mode'un çağrılmasını bekliyoruz
    Trigger_Safe_Mode_Expect(); 
    
    // Testi çalıştır
    Check_Battery_Temp(); 
}
```

* Tüm matematiksel ve ADCS algoritmaları bu şekilde %100 kapsanmalıdır (Test Coverage).

### B. Entegrasyon Testi (Integration Testing)
* Birden fazla yazılım modülünün (Örn: I2C Sürücüsü + İvmeölçer Sensör Kodu + Hata Yönetim Modülü) birlikte test edilmesidir.
* Burada donanım devreye girebilir (Hardware-in-the-Loop) veya donanımın ürettiği sinyaller yazılımla "Taklit" (Mocking/Stubbing) edilebilir.
* *Örnek:* Sensörden bilerek 0xFF verisi simüle edilir, yazılımın bunu "Hata" olarak algılayıp Safe Mode'a geçiş yapıp yapmadığı test edilir.

### C. Donanım Döngüde (Hardware-in-the-Loop - HIL)
* Kod, asıl uçuş işlemcisine (OBC STM32/ARM) yüklenir.
* OBC'nin I/O pinleri (UART, SPI, ADC) gerçek sensörlere değil, bir **Simülatör Bilgisayarına** bağlanır.
* Simülatör, sanki uydu uzaydaymış gibi OBC'ye sahte (Fake) GPS lokasyonları, sahte Güneş sensörü voltajları yollar. OBC'nin buna verdiği tepkiler (Magnetorquer pinlerini nasıl sürdüğü) simülatör tarafından okunur ve uydunun sanal uzayda nasıl döndüğü görülür.
* FSW ekibi için en güvenilir ve en son doğrulama aşamasıdır.

## 4. Test Kuralları ve İyi Pratikler
* **Test What You Fly (Uçuracağını Test Et):** Test senaryonuz (Oluşturduğunuz Mock veriler), uzay ortamındaki gürültüyü, gecikmeleri (Latency) barındırmalıdır. Mükemmel verilerle test yapmak kendinizi kandırmaktır.
* **Otomasyon (CI/CD):** Yazılımcı koda her ekleme yapıp (Commit) Github'a gönderdiğinde, Birim Testler otomatik olarak arka planda çalışmalı (Continuous Integration) ve kodu bozup bozmadığı raporlanmalıdır. (Örn: GitHub Actions).

## 5. Sık Yapılan Hatalar
* "Zaten laboratuvarda FlatSat (gerçek kartlar) üzerinde çalıştırıp deneyeceğiz, kod yazarak Unit Test yapmaya gerek yok" demek. FlatSat üzerinde yazılımın bütün if-else dallarına girmesini sağlayamazsınız. Donanımsal hata taklidini fiziksel kartta yapmak zordur.
