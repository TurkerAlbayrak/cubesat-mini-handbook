# Yedeklilik (Redundancy)

## 1. Amaç
Sistemde herhangi bir donanım veya yazılım modülünün kalıcı olarak bozulması (Single Point of Failure - SPOF) durumunda, görevlerin kesintiye uğramadan devam etmesini sağlayacak donanım veya sinyal yedekliliğini tasarlamak.

## 2. Nedir?
Redundancy, kritik sistemlerin birden fazla kopyasının uyduda bulundurulması stratejisidir. Bütün alt sistemlerin yedeğini (Double) uydunun içine sığdırmak (Mass/Power Budget) kısıtlamaları yüzünden çoğu zaman imkansızdır. Bu yüzden sistem mühendisi Trade Study (Ticaret Çalışması) yaparak nelerin yedekleneceğine karar verir.

## 3. Redundancy (Yedeklilik) Türleri

### A. Cold Redundancy (Soğuk Yedek)
* İki aynı sistem (Örn: OBC-A ve OBC-B) uyduda bulunur.
* OBC-A ana bilgisayardır ve çalışır. OBC-B ise enerjisi tamamen kesilmiş (Kapalı) şekilde durur.
* Eğer EPS, OBC-A'nın Watchdog sinyalini alamaz veya bozulduğunu anlarsa, OBC-A'nın elektriğini kalıcı olarak keser ve OBC-B'ye enerji verir.
* **Avantajı:** Güç tasarrufu sağlar.
* **Dezavantajı:** Geçiş anında sistem kapanıp açılır (Downtime).

### B. Hot Redundancy (Sıcak Yedek)
* Her iki bilgisayar da (OBC-A ve OBC-B) aynı anda çalışır.
* Aynı verileri hesaplarlar. Ana makine aniden bozulduğunda, yedek makine mikrosaniye seviyesinde görevi devralır.
* **Avantajı:** Hata kesintisiz atlatılır.
* **Dezavantajı:** İki kat fazla güç tüketimi ve karmaşık karar mekanizması (Hangi bilgisayar doğru söylüyor?) gerektirir.

### C. Triple Modular Redundancy (TMR - Üçlü Modüler Yedeklilik)
* Aynı işlem 3 farklı donanım (Veya işlemcinin içindeki 3 farklı çekirdek/veri yolu) tarafından yapılır.
* Çıkan sonuçlar bir "Voter" (Oy toplayıcı) devresine gider.
* Eğer iki işlemci "2", bir işlemci "5" sonucunu bulduysa, Voter çoğunluğa (2) güvenir ve sonucu 2 olarak kabul eder. Hata yapan işlemcinin radyasyondan (SEU) etkilendiği varsayılır. Rad-Hard (Uzay tipi) işlemcilerin temel mimarisidir.

**C Dilinde Basit TMR Oylama (Voting) Algoritması:**
```c
uint32_t TMR_Voter(uint32_t val_A, uint32_t val_B, uint32_t val_C) {
    if (val_A == val_B) {
        return val_A; // A ve B aynıysa sonuç A'dır. C hatalı veya umrumuzda değil.
    } 
    else if (val_B == val_C) {
        return val_B; // B ve C aynıysa A hatalıdır.
    } 
    else if (val_A == val_C) {
        return val_A; // A ve C aynıysa B hatalıdır.
    } 
    else {
        // Üçü de birbirinden farklı! Çok kritik bir donanım arızası veya ağır SEU fırtınası.
        // Bu durumda genellikle Safe Mode'a geçilir veya sistem yeniden başlatılır.
        Trigger_System_Fault(FAULT_TMR_MISMATCH);
        return 0; // Hata kodu döndür
    }
}
```

### D. Fonksiyonel Yedeklilik (Functional Redundancy)
* Aynı parçayı iki kez koymak yerine, farklı bir donanımın benzer işi yapabilme yeteneğidir.
* *Örnek:* ADCS sisteminde Güneş Sensörü (Sun Sensor) bozulursa, güneşin konumu yaklaşık da olsa Güneş Panellerinden okunan voltaj seviyelerine bakılarak hesaplanabilir. (Donanım yedeklenmedi, fonksiyon yedeklendi).

## 4. CubeSat'larda Yedeklilik Yaklaşımı
CubeSat felsefesi düşük maliyet ve kısıtlı alana dayandığı için "Her şeyi çiftle" kuralı işlemez. Genellikle sadece en hayati organlar yedeklenir:
1. **OBC (Uçuş Bilgisayarı):** Görece ucuz ve hafif olduğu için (OBC-A ve OBC-B şeklinde) çift PCB tasarlanabilir veya bir PCB'ye iki ayrı MCU konabilir.
2. **Radyo (Alıcı - Receiver):** Yerden gelen Reset veya Kurtarma (Safe Mode) komutlarının duyulabilmesi için Receiver devresi bazen yedeklenebilir.
3. **Depolama:** SD kartlar veya eMMC'ler her zaman çift konulmalıdır.

## 5. Sık Yapılan Hatalar
* **Sahte Yedeklilik (Common Mode Failure):** OBC'yi (İşlemciyi) iki adet koyup (A ve B), ikisini de tek bir güç regülatörü üzerinden beslemek. O regülatör bozulduğunda iki işlemciniz de ölür. (Gerçek yedeklilik, güç yollarının, sensör hatlarının da yedeklenmesini gerektirir).
