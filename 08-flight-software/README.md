# Uçuş Yazılımı (Flight Software - FSW)

## 1. Amaç
Uydunun yerleşik bilgisayarında (OBC) koşan, uydunun tüm operasyonel zekasını (Sensör okuma, motor sürme, Dünya ile haberleşme, hata çözme) barındıran Gömülü Yazılım (Embedded Software) mimarisini ve kodlama standartlarını belirlemek.

## 2. Nedir?
Flight Software (FSW), uydunun can suyudur. Donanım ne kadar kusursuz olursa olsun, FSW'deki bir mantık hatası veya sonsuz döngü (Infinite Loop) uyduyu kaybetmeye yeter. 
FSW, genellikle C veya C++ dillerinde yazılır ve bir Gerçek Zamanlı İşletim Sistemi (RTOS) veya çıplak metal (Bare-metal) üzerinde çalışır.

## 3. Neden önemlidir?
Uzaydaki radyasyon, sıcaklık değişimleri veya sensör hataları doğrudan yazılımın çalışma akışını etkiler. 
* Eğer yazılım, bir sensörün "Timeout" (Zaman aşımı) vermesini hesaba katmamışsa ve cevap beklerken kilitlenirse (Blocking Delay), uydunun diğer tüm görevleri (örneğin yönünü güneşe dönmesi) durur.
* Bu klasör, "Hata tolere edebilen" (Fault-Tolerant) kodun nasıl yazılacağını anlatır.

## 4. Temel Kavramlar ve İlgili Dokümanlar
* **Kodlama Dili ve Standartlar:** Neden C/C++ kullanıyoruz? MISRA nedir?
  - [Embedded C ve Standartlar](embedded-c.md)
* **Yazılım Mimarisi:** Katmanlı yapı.
  - [Yazılım Mimarisi (Architecture)](architecture.md)
* **Gerçek Zamanlı İşletim Sistemi:** Neden RTOS (Örn: FreeRTOS) kullanmalıyız?
  - [RTOS (Real-Time Operating System)](rtos.md)
  - [Görev Planlama (Scheduling)](scheduling.md)
  - [Süreçler Arası İletişim (IPC)](inter-process-communication.md)
* **Donanım ile Etkileşim:**
  - [Sürücüler (Drivers - HAL/BSP)](drivers.md)
  - [Kesmeler (Interrupts)](interrupts.md)
  - [DMA (Direct Memory Access)](dma.md)
* **Uydu Mantığı:**
  - [Durum Makinesi (State Machine)](state-machine.md)
  - [Hata Yönetimi (Fault Handling)](fault-handling.md)
  - [Kayıt Alma (Logging)](logging.md)
* **Doğrulama:**
  - [Yazılım Test Süreçleri (Software Testing)](software-testing.md)

## 5. Sistem İçindeki Yeri
FSW;
* ADCS algoritmalarını koşturur,
* EPS telemetrisini denetler,
* Haberleşme (COMMS) üzerinden gelen Telekomutları (TC) çözer ve uygular,
* Görev Yükü (Payload) verilerini (Telemetri - TM) paketler.
Kısacası uydunun "Aklıdır".

## 6. Sık Yapılan Hatalar
* **Blocking (Bloklayıcı) Fonksiyonlar Kullanmak:** `HAL_Delay(1000)` gibi bir komut, işlemciyi 1 saniye boyunca felç eder. O 1 saniyede telsizden gelen acil bir komut kaçırılabilir. FSW'de hiçbir görev diğerini bloklamamalıdır (Non-blocking / Asynchronous design).
* **Dinamik Hafıza (Dynamic Memory - malloc/free) Kullanmak:** Uzay uçuş yazılımında `malloc()` kesinlikle **yasaktır**. Hafıza sızıntısı (Memory Leak) veya parçalanma (Fragmentation) uyduyu er ya da geç çökertecektir. Her şey statik (Static allocation) tahsis edilmelidir.

## 7. Yazılım Geliştirme Checklist'i
- [ ] Gecikmeler (Delay) non-blocking olarak tasarlandı mı?
- [ ] Heap kullanımı sıfırlandı veya güvenli statik havuzlarla değiştirildi mi?
- [ ] Interrupt içinde çok uzun işlemlerden (I2C okuma gibi) kaçınıldı mı?
- [ ] Tüm haberleşme (I2C/SPI) timeout'ları ayarlandı mı?
- [ ] State Machine (Durum Makinesi) her durumdan güvenli bir çıkışa sahip mi?

## 8. Kaynaklar
* NASA Software Engineering Requirements (NPR 7150.2)
* MISRA C:2012 Guidelines
