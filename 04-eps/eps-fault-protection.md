# EPS Hata Koruması (EPS Fault Protection)

## 1. Amaç
Uydunun güç sisteminde oluşabilecek donanımsal arızaların (kısa devre, aşırı akım, radyasyon kilitlenmesi) uyduyu tamamen öldürmesini engellemek için kurulan savunma hatlarını tasarlamak.

## 2. Nedir?
Uzayda bakım ve onarım yoktur. Hata koruması (Fault Protection), sistemin bir arıza anında kendi kendini korumaya alıp, arızayı izole etmesi ve hayatta kalması stratejisidir. Güç sistemindeki korumalar ağırlıklı olarak **donanımsal** olmalıdır; çünkü yazılıma giden güç kesildiğinde yazılım sizi kurtaramaz.

## 3. Temel Koruma Mekanizmaları

### A. Over-Current Protection (OCP - Aşırı Akım Koruması)
* **Senaryo:** Radyasyon (Single Event Latch-up - SEL) sebebiyle veya mekanik bir sarsıntıyla bir alt sistem kısa devre (Short Circuit) yaptı. Bataryadan sonsuz akım çekmek ister.
* **Mekanizma:** EPS'nin güç dağıtım yollarındaki eFuse (Elektronik Sigorta) veya Load Switch'ler, ayarlanan limiti (Örn: 1A) aşan bir akım gördüğünde nanosaniyeler içinde hattı fiziksel olarak keser.

**Yazılımsal OCP Kurtarma / Debounce Mantığı (C Kodu):**
```c
#define OCP_CURRENT_LIMIT 1.5f  // 1.5 Amper
#define DEBOUNCE_MS 10          // 10ms Inrush akımı toleransı

void Check_Payload_Current() {
    float current = Read_ADC_Current(PAYLOAD_CHANNEL);
    static uint32_t over_current_timer = 0;
    
    if (current > OCP_CURRENT_LIMIT) {
        if (over_current_timer == 0) over_current_timer = Get_Ticks();
        
        // Saniyelik sıçrama (Inrush) bittiği halde akım hala yüksekse (Kısa Devre):
        if ((Get_Ticks() - over_current_timer) > DEBOUNCE_MS) {
            // YAZILIMLA YEDEK KESME (Donanım kesmemişse diye)
            Disable_Load_Switch(PAYLOAD_CHANNEL);
            Log_Error("Payload OCP Tripped!");
        }
    } else {
        over_current_timer = 0; // Normale döndü
    }
}
```

* **Kurtarma (Recovery):** Hata giderildiğinde (Veya OBC komutuyla) Load switch yeniden açılır. Kilitlenme (Latch-up) durumuysa, gücün kesilip açılması çipi resetleyerek kurtarabilir.

### B. Latch-up Koruması (SEL Protection)
* **Senaryo:** Uzaydan gelen yüksek enerjili bir proton, entegre içindeki bir transistörü vurur. Entegre kalıcı olarak kısa devre moduna girer (Latch-up) ve aşırı akım çeker.
* **Mekanizma:** Yukarıdaki OCP ile aynıdır, gücün kesilip (Power-cycle) verilmesi tek kurtuluş yoludur.

### C. Over-Voltage Protection (OVP - Aşırı Voltaj Koruması)
* **Senaryo:** Buck regülatör arızalandı ve 8.4V'luk batarya voltajını doğrudan 3.3V hattına (İşlemciye) verdi.
* **Mekanizma:** Hat üzerine konulan bir Crowbar (Kısa devre yapıcı) devresi veya OVP entegresi durumu algılayıp ana beslemeyi keser. Aksi takdirde işlemci anında yanar.

### D. Watchdog (EPS Bekçi Köpeği)
* **Senaryo:** Uçuş bilgisayarı (OBC) tamamen dondu veya yazılımı çöktü. Uyduyu kim yeniden başlatacak?
* **Mekanizma:** EPS'nin üzerinde donanımsal bir zamanlayıcı (Hardware Watchdog) bulunur. OBC, bu zamanlayıcıyı periyodik olarak sıfırlamak zorundadır (Örn: her 10 dakikada bir). Eğer OBC donar ve süre dolarsa, EPS **OBC'nin elektriğini keser ve geri verir (Hard Reset).** Bu, uyduların en büyük hayat kurtarıcısıdır.

## 4. Hata Koruması Tasarım Yaklaşımı
1. **İzolasyon:** Hata yapan alt sistem, ana hattan izole edilmelidir.
2. **Otonom Koruma:** EPS koruma işlemini mili/mikro saniyeler içinde, yazılıma sormadan yapmalıdır. (OBC "Kısa devre mi var, dur kapatayım" diyene kadar batarya patlayabilir).
3. **Telemetri Raporlama:** EPS, koruma yaptığını (hangi switch'in attığını) bir Register'a yazmalı ve OBC uyanıp sorduğunda "Ben şu hattı kısa devreden kestim" bilgisini vermelidir.

## 5. Sık Yapılan Hatalar
* OCP (Over-current) limitini sistemin nominal çektiği güce çok yakın seçmek. Sistem açılırken (Inrush current - ani deşarj akımı) limit aşılır ve uydu asla tam açılamaz.
* EPS Watchdog'unu yazılımla kapatılabilir tasarlamak. Radyasyon kaynaklı bit değişimi (SEU) o ayarı kapatırsa, uydunuz sonsuza dek donuk kalır. Donanımsal, kapatılamayan watchdoglar (Always-ON) tercih edilmelidir.

## 6. İlgili Dokümanlar
* Sistem düzeyindeki diğer hata yönetimleri için: [Fault Management](../08-flight-software/fault-handling.md)
