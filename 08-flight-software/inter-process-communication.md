# Süreçler Arası İletişim (IPC - Inter-Process Communication)

## 1. Amaç
Aynı bilgisayar içinde koşan farklı Görevlerin (Task'ların) birbirleriyle veri alışverişinde bulunurken (veya senkronize olurken) verilerin birbirine girmesini (Data Corruption) önlemek.

## 2. Nedir?
RTOS üzerinde koşan her Görev (Task) kendi dünyasında (Kendi RAM alanı - Stack'i içinde) çalışır.
Eğer ADCS görevi jiroskoptan okuduğu açıyı Telemetri görevine göndermek isterse, bunu nasıl yapacaktır?
Eğer düz bir global değişken (Örn: `float current_angle = 12.5;`) kullanırlarsa ve Telemetri okuma yaparken, tam ortasında RTOS ADCS'ye geçer ve bu sayıyı değiştirirse (Race Condition), veri bozulur.

Bunu çözmek için RTOS'un sağladığı **IPC (Inter-Process Communication)** mekanizmaları kullanılır.

## 3. Temel IPC Yöntemleri (FreeRTOS Örneği)

### A. Queue (Kuyruk)
* Görevler arasında "Veri" taşımak için kullanılır. 
* FIFO (İlk Giren İlk Çıkar) mantığıyla çalışır.
* *Örnek:* COMMS Task radyodan komutları okur ve bir "Komut Kuyruğuna" (`CommandQueue`) atar. Yönelim (ADCS) Task'ı bu kuyruğu dinler, kuyrukta paket varsa alır işler, yoksa uyur (Block).
* **Kural:** Kuyruğa veri yazmak (ve okumak) hafıza kopyalaması (memcpy) gerektirdiği için büyük verilerde (Örn: Kameredan gelen 1 MB resim) kuyruklar KULLANILMAZ (Sistem yavaşlar).

### B. Semaphore (Semafor)
* Görevler arasında "Sinyal" taşımak için kullanılır. Veri taşımaz, sadece "Bir olay oldu" der.
* **Binary Semaphore (İkili Semafor):** ISR'den (Kesme) Görevi uyandırmak için mükemmeldir. UART'tan byte gelir, Interrupt çalışır, Semaphore verir. Görev uyanır.
* **Counting Semaphore (Sayan Semafor):** Havuzdaki kaynak sayısını (Örn: Elimizde boşta 3 tane I2C kanalı var) takip eder.

### C. Mutex (Mutual Exclusion)
* Kaynak paylaşımını yönetir. (Detayları [RTOS](rtos.md) bölümünde anlatılmıştır). 
* "Ben I2C'yi kullanıyorum, sen bekle."

### D. Event Groups (Olay Grupları)
* Bir görevin çalışmak için birden fazla olayın gerçekleşmesini beklemesi durumudur.
* *Örnek:* Payload (Kamera) Task'ı fotoğraf çekmek için şunları bekler: "ADCS durdu mu (Bit 0)" VE "Güneş açısı uygun mu (Bit 1)" VE "SD Kart hazır mı (Bit 2)". Olay grubu hepsini tek bir bayrakta (Flag) birleştirir.

**C Dilinde (FreeRTOS Olay Grubu Kullanımı):**
```c
#define ADCS_READY_BIT  (1 << 0)
#define SUN_GOOD_BIT    (1 << 1)
#define SD_READY_BIT    (1 << 2)

void vPayloadTask(void *pvParameters) {
    for(;;) {
        // 3 şartın da aynı anda gerçekleşmesini bekle (Block state)
        EventBits_t uxBits = xEventGroupWaitBits(
            xSystemEvents,   // Olay grubu nesnesi
            ADCS_READY_BIT | SUN_GOOD_BIT | SD_READY_BIT, // Beklenen bitler
            pdTRUE,          // Uyanınca bitleri temizle
            pdTRUE,          // AND mantığı (Hepsi 1 olmalı)
            portMAX_DELAY    // Sonsuza kadar bekle
        );
        
        // Buraya gelindiyse tüm şartlar sağlanmıştır, fotoğraf çekilebilir.
        Take_Picture();
    }
}
```

## 4. Gelişmiş IPC: Mesaj Veriyolu (Message Bus / Pub-Sub)
Çok karmaşık uydularda her Görevin diğer tüm Görevlerle kuyruk (Queue) üzerinden konuşması imkansız hale gelir (N adet task için N² bağ gerekir).
Bu durullarda modern uzay yazılımları (NASA cFS veya NASA F Prime gibi) **Publish-Subscribe (Yayınla-Abone Ol)** mimarisi kullanır.
* ADCS Task sıcaklık verisini "SensorBus" adındaki sanal bir kanala **Yayınlar (Publish)**.
* Telemetri Task ve Hata Yönetimi Task'ı bu kanala **Abone olur (Subscribe)**.
* Veri otomatik olarak abone olanlara kopyalanır. Birbirlerine bağımlılıkları yoktur (Decoupled).

## 5. Sık Yapılan Hatalar
* **Global Değişken Kullanımı:** RTOS kullanılan bir uyduda verileri global değişkenlerle paylaşmak (Mutex kullanmadan) saatli bombadır. Ne zaman çökeceğini (Race Condition'ın ne zaman gerçekleşeceğini) asla bilemezsiniz, laboratuvarda testte çalışır, uzayda çöker.
* Büyük boyutlu dizileri (Arrays) Queue (Kuyruk) üzerinden göndermeye çalışmak. (Doğrusu: Diziyi statik veya heap belleğe koyup, Queue üzerinden sadece o dizinin hafızadaki *Pointer* adresini yollamaktır).
