# Bekçi Köpeği (Watchdog Timer - WDT)

## 1. Amaç
Yazılımın donması (Infinite Loop), radyasyon kaynaklı bit değişimi (SEU) sonucu işlemcinin kitlenmesi veya elektriksel gürültü sebebiyle uydunun kontrol edilemez hale gelmesi durumunda donanımı otomatik olarak yeniden başlatmak (Reset).

## 2. Nedir?
Watchdog Timer (WDT), temelde geri sayım yapan basit bir sayaçtır. 
Yazılımın temel görevi, bu sayaç sıfıra ulaşmadan önce ona bir sinyal gönderip "Ben hayattayım, sayacı başa sar" (Pet the Dog / Kick the Dog) demektir. 
Eğer yazılım çökerse ve bu sinyali gönderemezse, sayaç sıfıra ulaşır ve Watchdog donanımı MCU'nun "Reset" pinini yere (GND) çekerek sistemi zorla baştan başlatır.

## 3. Watchdog Türleri

### A. Internal Watchdog (Dahili - IWDG / WWDG)
* Mikrodenetleyicinin (MCU) içinde yerleşik olarak bulunur.
* **Dezavantajı:** İşlemcinin iç çekirdeği (Core) şiddetli radyasyona maruz kaldığında veya voltaj anormalliklerinde (Brownout) bazen Internal Watchdog da işlemciyle beraber kilitlenir. Uzay görevleri için **tek başına yeterli değildir.**

### B. External Hardware Watchdog (Harici)
* OBC kartı üzerinde işlemciden tamamen bağımsız, ayrı bir fiziksel çiptir (Örn: Texas Instruments TPS3823).
* İşlemci, GPIO pinlerinden biri üzerinden bu çipe belirli periyotlarla sinyal (Toggle) gönderir.
* Gönderemezse, harici entegre doğrudan işlemcinin `RESET` bacağına sinyal uygular.
* Uzay sistemlerinde **Zorunlu (Mandatory)** bir bileşendir.

### C. EPS Watchdog (Sistem Seviyesi)
* Daha geniş çaplı korumadır. Uçuş bilgisayarı (OBC) tamamen yansa dahi, Güç Sistemi (EPS) OBC'ye yanıt veremediğini fark edip, OBC'nin elektriğini tamamen kesip (Power Cycle) geri verir.

## 4. Yazılım Tarafında (Flight Software) Watchdog Kullanımı
* Watchdog'u beslemek, RTOS (İşletim Sistemi) içindeki en düşük öncelikli görev (Idle Task) veya sistem sağlığını denetleyen (Health Monitor Task) özel bir görev tarafından yapılmalıdır.
* **Asla Yapılmaması Gereken:** Watchdog besleme kodunu bir Timer Kesmesinin (Interrupt) içine koymak. Ana yazılım çökse (While loop) bile kesmeler çalışmaya devam edeceği için, uydu çöktüğü halde Watchdog beslenmeye devam eder ve sistem hiçbir zaman resetlenmez.

**C Dilinde (FreeRTOS) Watchdog Besleme Örneği:**
```c
void vHealthMonitorTask(void *pvParameters) {
    for(;;) {
        // Sistemdeki diğer görevlerin sağlıklı çalıştığını kontrol et
        if (Check_All_Tasks_Health() == SYSTEM_OK) {
            
            // Eğer her şey yolundaysa, donanımsal watchdog GPIO pinini tetikle (Toggle)
            HAL_GPIO_TogglePin(GPIOA, WDT_KICK_PIN);
            
            // Logla
            Log_Info("Watchdog kicked.");
        } else {
            // Kritik bir hata varsa watchdog'u KASTEN besleme!
            // Sistem birkaç saniye içinde donanımsal reset yiyecektir.
            Log_Error("System failed! Waiting for hardware WDT reset...");
            while(1); // Sonsuz döngüye girip ölmeyi bekle
        }
        
        // 1 saniye bekle
        vTaskDelay(pdMS_TO_TICKS(1000));
    }
}
```

## 5. Windowed Watchdog (Pencereli Bekçi Köpeği)
Gelişmiş bir korumadır. "Sayacı sadece 0'a inmeden besle" demek yerine, "Sayacı örneğin 10. saniye ile 15. saniye arasındaki pencerede besle" der.
Eğer yazılım kontrolden çıkıp (Run-away code) saniyede yüzlerce kez Watchdog beslerse, bu da bir hata olarak algılanır ve sistem resetlenir.

## 6. Sık Yapılan Hatalar
* Harici Watchdog entegresinin `ENABLE/DISABLE` pinini işlemciye bağlamak ve işlemcinin bunu yanlışlıkla kapatmasına izin vermek. Harici watchdog her zaman devrede (Always-ON) kalacak şekilde tasarlanmalıdır.
* Geliştirme (Debug) aşamasında watchdog'un sürekli sistemi resetlemesi sinir bozucu olduğu için kapatılması, uçuşa giderken de (Flight) açılmasının **unutulması.** (Bunu önlemek için JTAG/SWD bağlıyken watchdog'u donduran (Freeze) donanımsal çözümler eklenir).
