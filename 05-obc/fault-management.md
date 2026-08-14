# Hata Yönetimi (Fault Management - FDIR)

## 1. Amaç
Uydunun uzayda karşılaştığı beklenmedik arızaları tespit edip, kaynağını izole etmesi ve göreve (sınırlı kapasiteyle bile olsa) devam etmesini sağlamak.

## 2. Nedir?
Fault Management (Hata Yönetimi) veya havacılık/uzay terminolojisindeki adıyla **FDIR (Fault Detection, Isolation, and Recovery)** süreci, uydunun kendi kendini onarma felsefesidir. Uçuş yazılımının ve OBC'nin üzerine binen en ağır yüktür; çünkü "normal" durumdan çok, "anormal" durum senaryoları için kod (veya donanım) tasarlanır.

## 3. FDIR Sürecinin Adımları

### A. Fault Detection (Tespit)
Sistemde bir şeylerin yanlış gittiğinin fark edilmesidir.
* *Örnek (Akım):* I2C sensöründen çekilen akım 10mA olması gerekirken, ADC'den okunan telemetri 500mA gösteriyor.
* *Örnek (Veri):* SPI üzerinden sensöre `WHO_AM_I` register'ı sorulduğunda sensör cevap vermiyor (Timeout).
* *Örnek (Mantık):* Güneş panellerinden "Güneşteyiz" voltajı okunurken, Star Tracker (Yıldız İzler) yıldız gördüğünü (Karanlıktayız) söylüyor. Çelişki var.

### B. Fault Isolation (İzolasyon)
Hataya neden olan parçanın (veya yazılım modülünün) uydunun geri kalanına zarar vermesinin engellenmesidir.
* *Örnek:* 500mA çeken sensörün elektriği, EPS (veya OBC'nin Load Switch kontrolü) üzerinden kesilir (İzolasyon). Böylece uydunun bataryasının bitmesi (veya kabloların erimesi) engellenir.

### C. Fault Recovery (Kurtarma)
İzole edilen parçanın, göreve tekrar döndürülme veya alternatif çözümler üretilme aşamasıdır.
* **Level 1 (Retry):** Habereleşilemeyen sensörün hattı kapatılıp tekrar açılır (Power Cycle) ve yeniden sorgulanır. Düzelirse yola devam edilir.
* **Level 2 (Redundancy Switch):** Eğer 3 kez Power-cycle yapılmasına rağmen sensör cevap vermiyorsa, yazılım kalıcı olarak yedeğine (Redundant Sensor B) geçer.
* **Level 3 (Safe Mode):** Sorun yedekle çözülemiyorsa veya batarya voltajı kritik sınıra indiyse (Brownout), OBC uydunun tüm görev yüklerini, gereksiz donanımlarını kapatır ve Güvenli Moda (Safe Mode) geçer. Anteni güneşe ve dünyaya doğru yönlendirip (Sun-pointing) yardım sinyali (Beacon) gönderir. Yer istasyonu (Mühendisler) müdahale edene kadar bekler.

## 4. Hata Sınıflandırması (Severity)
Her hataya aynı tepki verilmez:
1. **Fatal (Ölümcül):** Ana batarya voltajı düştü. (Tepki: Her şeyi kapat, Safe Mode).
2. **Critical (Kritik):** ADCS tekerleği (Reaction Wheel) yanıt vermiyor. (Tepki: Tekerleği resetle, olmazsa görevi (Payload) durdur).
3. **Minor (Önemsiz):** Sıcaklık sensörü (10 tane sensörden sadece 1'i) yanlış değer okuyor. (Tepki: O sensörden gelen veriyi "NaN" veya "Invalid" olarak işaretle, telemetriye Hata Bayrağı (Error Flag) koy, yola devam et).

## 5. Sık Yapılan Hatalar
* **Reset Döngüsü (Reset Loop):** Sensör arızalanır -> OBC sensörü resetler -> Resetleme işlemi sırasında voltaj düşer -> OBC kendi kendine reset atar -> Baştan başlar. (Sonsuz döngü). Boot döngülerini kırmak için sayaçlar konulmalı ve "Arka arkaya 3 reset atıldıysa Safe Mode'a geç" algoritması yazılmalıdır.
* **Yanlış Alarm (False Positive):** Sensörden anlık gürültülü okunan tek bir pakete bakarak koca ADCS sistemini kapatmak. Hata tespiti daima "Filtreleme" (Örn: Üst üste 5 hatalı paket geldiğinde hata say) gerektirir.
