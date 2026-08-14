# Görev Planlama (Scheduling)

## 1. Amaç
Uçuş yazılımının aynı anda (Eşzamanlı - Concurrent) yürüttüğü farklı işlerin (Telemetri okuma, radyoyu dinleme, Yönelim hesabı) donanım kaynaklarını adil ve zamanında kullanmasını (Zamanlama) sağlamak.

## 2. Nedir?
Gerçek Zamanlı İşletim Sistemlerinde (RTOS) "Scheduler" (Zamanlayıcı), o an hangi görevin (Task) CPU'yu kullanacağına karar veren beyindir. Scheduling (Görev planlaması), sistemin "Gerçek Zamanlı" (Real-Time) olabilmesinin temel taşıdır.
Uydu yazılımlarında genellikle **Preemptive (Öncelik Tabanlı Kesicili)** scheduling yöntemi kullanılır.

## 3. Preemptive Scheduling Nasıl Çalışır?
* Her Task'ın (Görevin) bir önceliği (Priority) vardır.
* Scheduler, her zaman "Çalışmaya hazır durumda olan, en yüksek öncelikli" Task'a CPU'yu verir.
* Eğer Düşük öncelikli bir Task çalışırken, Yüksek öncelikli bir Task uyanırsa (Örneğin radyodan komut geldiğinde bir Interrupt tetiklenirse), Scheduler Düşük öncelikli Task'ı ACIMASIZCA durdurur (Preempt), CPU'yu alır ve Yüksek öncelikli Task'a verir. İş bitince eski Task kaldığı yerden devam eder.

## 4. Görev Periyotları (Task Periods)
CubeSat yazılımları genellikle periyodik işlerden oluşur. 
* **ADCS Task:** Yüksek önceliklidir. Kesinlikle her 100 milisaniyede (10 Hz) bir çalışıp tekerlek hızlarını (Reaction wheel) güncellemelidir.
* **Health Task (Sağlık):** Orta önceliklidir. Her 1 saniyede (1 Hz) sıcaklıkları okusa yeterlidir.
* **Payload Task (Görev Yükü):** Düşük önceliklidir. Resim sıkıştırması arka planda sürekli (Sürekli çalışan - Continuous) devam edebilir.

**Önemi Kural:** Bir periyodik task, kendi işini bitirdikten sonra uykuya yatmalıdır (`vTaskDelayUntil()` gibi fonksiyonlarla). Uykuya yatmazsa, ondan daha düşük öncelikli tasklara asla sıra gelmez (Starvation).

## 5. Rate Monotonic Scheduling (RMS)
Uzay ve havacılık endüstrisinde görev önceliklerini belirlemek için kullanılan matematiksel bir algoritmadır:
> **"Bir görevin ne sıklıkla (periyot) çalışması gerekiyorsa, önceliği o kadar yüksek olmalıdır."**

| Görev (Task) | Periyot (T) | Frekans | RMS Önceliği (Priority) |
| :--- | :--- | :--- | :--- |
| **Donanım Hata Koruması** | 5 ms | 200 Hz | Çok Yüksek (4) |
| **ADCS (Yönelim Kontrol)** | 100 ms | 10 Hz | Yüksek (3) |
| **Telemetri (Veri Toplama)** | 1000 ms | 1 Hz | Orta (2) |
| **Payload (Resim İşleme vb.)**| Arka Plan | Sürekli | Düşük (1) |

* Bu kurala uyulursa, sistemin kilitlenmeden (Deadline miss yapmadan) çalışabileceği matematiksel olarak kanıtlanabilir.

## 6. Sık Yapılan Hatalar
* **Gereksiz Yüksek Öncelik:** "Bu veri çok önemli" diyerek (Örneğin sensör verisini Flash'a kaydetme işlemine) çok yüksek öncelik vermek. (Kaydetme yavaştır, bu yüzden diğer sistemleri bloke eder. Öncelik, verinin önemine göre değil, **zaman kısıtlamasına (Deadline)** göre verilmelidir).
* **`vTaskDelay` Kullanımı:** `vTaskDelay(100)` fonksiyonu size tam 100ms'lik bir döngü garantisi vermez (İçerideki kodun çalışma süresi buna eklenir). Gerçek periyodik işler (ADCS gibi) için `vTaskDelayUntil()` veya Hardware Timer'lar kullanılmalıdır.
