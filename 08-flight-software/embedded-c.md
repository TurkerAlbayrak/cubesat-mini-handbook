# Embedded C ve Standartlar

## 1. Amaç
Uçuş yazılımının neden C/C++ ile yazıldığını ve kodlarken uyulması gereken hayati kuralları (Coding Standards) belirlemek.

## 2. Neden C veya C++?
Modern diller (Python, Rust, Go) popülerleşse de, uçuş yazılımlarının (Flight Software) %95'i hala C veya gömülü cihazlar için kısıtlanmış (Embedded) C++ ile yazılır. Sebepleri:
1. **Donanım Seviyesi Kontrol:** C dili, doğrudan hafıza adreslerine (Pointers) müdahale etmeye olanak tanır. Register konfigürasyonu için şarttır.
2. **Determinizm:** C'de (dinamik hafıza kullanmazsanız) bir kodun ne kadar sürede çalışacağı ve ne kadar hafıza kaplayacağı kesindir (Garbage collector yoktur).
3. **Flight Heritage:** NASA (Core Flight System - cFS) dahil tüm uzay endüstrisi, 40 yıllık test edilmiş C kod tabanlarına güvenir.

## 3. MISRA-C Standartları
Uzay, havacılık ve otomotiv sektörlerinde (kısacası insan veya yüksek maddi kayıp riski olan projelerde) standart C yazılmaz. **MISRA (Motor Industry Software Reliability Association)** kuralları uygulanır. Takımımız da kendi kod tabanında temel MISRA kurallarını benimsemelidir.

### Temel Kurallar (Mandatory Rules):
1. **Dinamik Hafıza Tahsisi Yasaktır:** `malloc()`, `calloc()`, `free()`, `realloc()` KULLANILAMAZ. Neden? Hafıza sızıntısı (Memory Leak) veya parçalanması (Fragmentation) uydunun aylar sonra RAM'inin dolup çökmesine neden olur. Her şey statik (`static`) tahsis edilmelidir.
   
   **C Dilinde (MISRA'ya Uygun Statik Tahsis):**
   ```c
   // KÖTÜ (YASAK):
   // uint8_t *buffer = (uint8_t*)malloc(1024);
   
   // İYİ (MISRA Uyumlu):
   #define MAX_BUFFER_SIZE 1024
   static uint8_t rx_buffer[MAX_BUFFER_SIZE];
   ```

2. **Özyineleme (Recursion) Yasaktır:** Bir fonksiyon kendi kendini çağıramaz (Örn: Faktöriyel hesaplamaları gibi). Stack (Yığın) taşmasına neden olur.
3. **Standart Veri Tipleri (stdint.h) Kullanılmalıdır:** `int` veya `long` kullanmak yasaktır. Çünkü `int`, 16-bit bir işlemcide 2 byte, 32-bit işlemcide 4 byte'tır. Taşınabilirlik için daima `uint8_t`, `uint16_t`, `int32_t` kullanılmalıdır.
4. **Sonsuz Döngüler Sınırlandırılmalıdır:** `while(1)` sadece ana RTOS task'larında olabilir. Sensör cevabı beklerken `while(sensor_ready == 0);` yazmak intihardır (Timeout mekanizması eklenmelidir).

## 4. Pointer ve Memory Safety
* **Null Pointer Kontrolü:** Bir pointer kullanılmadan önce daima `if (ptr != NULL)` ile kontrol edilmelidir. Aksi halde donanımsal Hata Kapanması (Hard Fault) tetiklenir.
* **Buffer Overflow (Tampon Taşması):** Dizilere (Array) sınırların dışında yazmak. C dili sınır kontrolü (Bounds checking) yapmaz. Tüm dizi döngüleri sıkı denetlenmelidir.

## 5. Uçuş Yazılımında İyi Pratikler (Best Practices)
* **Magic Numbers (Sihirli Sayılar):** Kodun içinde rastgele sayılar bırakmayın. `if (temp > 50)` yerine, `if (temp > MAX_OPERATING_TEMP)` kullanın. (MACRO veya `const` tanımlayın).
* **Statik Analiz (Static Analysis):** Kodu derlemeden (Compile) önce, Cppcheck, SonarQube veya PVS-Studio gibi toollarla MISRA kural ihlallerini denetleyin (Bu süreç CI/CD pipeline'ında otomatik olmalıdır).

## 6. Sık Yapılan Hatalar
* "Bilgisayarda Python'da 5 satırda yazdığım kodu C'de 50 satırda yazıyorum, Python kullanalım." (Python, MCU üzerinde koşan MicroPython versiyonu bile olsa, milisaniye hassasiyetli (Real-Time) görevler için uygun değildir ve radyasyon altında yorumlayıcısı (Interpreter) çökmeye çok müsaittir).
* Global değişkenleri gereksiz yere kullanmak (Global değişkenler fonksiyonlar arası yan etkiye - Side Effect - sebep olur. Değişkenin nerede değiştiğini bulamazsınız).
