# Gerçek Zamanlı İşletim Sistemi (RTOS)

## 1. Amaç
Uçuş bilgisayarının yüzlerce görevi (sensör okuma, motor sürme, radyo dinleme) aynı anda (eşzamanlı) yapıyormuş gibi görünmesini sağlayan ve kritik görevlerin zamanında çalışmasını garanti eden altyapıyı anlamak.

## 2. Nedir? (RTOS vs. Bare-Metal vs. Linux)
* **Bare-Metal (Çıplak Metal):** İşletim sistemi olmayan, kodu sadece bir `while(1)` (Super-loop) döngüsü içinde koşturan sistemdir. Basit işler için (EPS alt kontrolcüsü) iyidir ama ana bilgisayar için yetersizdir.
* **GPOS (General Purpose OS - Örn: Linux/Windows):** Çok yeteneklidir ancak "Deterministik" değildir. Sisteme bir işlem geldiğinde bunu ne zaman bitireceğini garanti edemez (Arka planda güncelleme yapıyor olabilir). Uzayda ADCS döngüsünü 5 ms geciktirmeniz uyduyu takla attırabilir.
* **RTOS (Real-Time Operating System - Örn: FreeRTOS, Zephyr, RTEMS):** Temel amacı hızlı çalışmak değil, **zamanında (Deterministik)** çalışmaktır. Gecikme (Latency) tahmin edilebilirdir. Uydularda fiili standarttır.

## 3. RTOS Temelleri

### A. Görevler (Tasks / Threads)
Yazılımınızın yapması gereken işler (Örn: ADCS Task, Comms Task, Health Task) ayrı birer program parçacığı olarak yazılır. RTOS'un Kalbi (Scheduler) bu görevler arasında çok hızlı (Örn: Saniyede 1000 kez, 1ms Ticks) geçiş yapar (Context Switching). Böylece hepsi aynı anda çalışıyor gibi görünür.

### B. Önceliklendirme (Priority)
Her görevin bir önceliği vardır. RTOS'un en büyük kuralı: **Her zaman çalışmaya hazır olan, en yüksek öncelikli görev çalışır.**
* **Örnek Öncelik Dağılımı:**
  1. Hata Yönetimi (FDIR) -> Çok Yüksek
  2. Haberleşme (COMMS - Yerden komut duyma) -> Yüksek
  3. ADCS (Yönelim Kontrolü) -> Yüksek
  4. Sağlık (Health / Sensör Okuma) -> Orta
  5. Görev Yükü (Payload Veri Paketleme) -> Düşük
  6. Boş İşlem (Idle Task / Watchdog Besleme) -> En Düşük

Eğer Düşük öncelikli Payload görevi 1 MB veri sıkıştırırken, Yüksek öncelikli COMMS'dan veri gelirse, RTOS derhal Payload'u durdurur, COMMS'u çalıştırır (Preemption), işi bitince Payload'a geri döner. (Bare-metal'de bunu yapamazsınız, 1 MB sıkıştırma bitene kadar uydu kimseyi duymaz).

## 4. Kaynak Paylaşımı (Mutex ve Semaphores)
Eğer iki Task aynı donanımı (Örn: I2C hattını veya Hafıza kartını) aynı anda kullanmaya çalışırsa sistem çöker.
Bunu önlemek için **Mutex (Mutual Exclusion)** kullanılır.
* Task-A I2C'yi kullanmak için anahtarı (Mutex) alır. 
* Task-B I2C'yi kullanmak ister ama anahtar yoktur, beklemeye (Block) geçer.
* Task-A işini bitirip anahtarı bırakınca RTOS, Task-B'yi uyandırır.

**FreeRTOS C Kodu Örneği (Mutex Kullanımı):**
```c
SemaphoreHandle_t xI2CMutex;

void vSensorTask( void * pvParameters ) {
    for( ;; ) {
        // I2C Mutex'i almayı bekle (Maksimum 100 ms bekle)
        if( xSemaphoreTake( xI2CMutex, ( TickType_t ) 100 ) == pdTRUE ) {
            
            // Mutex alındı, I2C donanımı bizim! Veriyi güvenle oku.
            I2C_ReadSensorData();
            
            // İşin bittiğinde Mutex'i mutlaka geri bırak!
            xSemaphoreGive( xI2CMutex );
        }
        
        // Görevi 1 saniye uyut (Diğer görevlere sıra ver)
        vTaskDelay( pdMS_TO_TICKS( 1000 ) ); 
    }
}
```

## 5. Sık Yapılan Hatalar
* **Priority Inversion (Öncelik Terslenmesi):** Düşük öncelikli bir Task'ın Mutex'i alıp bırakmaması ve yüksek öncelikli Task'ı kilitlemesi durumu. (Mars Pathfinder aracını çökerten ünlü hatadır).
* **Task Starvation (Görev Açlığı):** Yüksek öncelikli bir görevin `while(1)` içinde hiç bekleme (Delay) yapmadan sürekli çalışması. RTOS kuralları gereği, eğer bu task hiç durmazsa, altındakilere (ADCS, Health vs.) asla sıra gelmez. Uydu kilitlenir. Her Task bir noktada "Block" duruma (Delay, Semaphore bekleme) geçmelidir.
* **Stack Overflow:** Her Task'a ayrılan RAM (Stack) miktarını küçük seçmek. O task içinde büyük bir fonksiyon (Örn: printf) çağrıldığında stack taşar, RTOS çöker (Hard Fault).
