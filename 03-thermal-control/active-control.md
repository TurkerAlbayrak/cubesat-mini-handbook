# Aktif Termal Kontrol (Active Control)

## 1. Amaç
Pasif termal sistemlerin yetersiz kaldığı durumlarda (Özellikle bataryanın çok soğuması durumunda) elektrik enerjisi kullanarak sıcaklıkları zorla (dinamik olarak) referans aralıklara çekmek.

## 2. Nedir?
Uydunun, üzerindeki termistörleri okuyarak bir yazılım (PID veya Thermostat algoritması) aracılığıyla ısıtıcıları açıp kapatmasıdır. CubeSat'larda kısıtlı elektrik bütçesi (Power Budget) nedeniyle Aktif Termal sistemler genellikle SADECE "Isıtma" üzerine kuruludur. Aktif "Soğutma" (Klima gazı pompalamak, kriyojenik dondurucular) devasa uzay teleskoplarında bulunur, mikro uydularda neredeyse hiç yer almaz.

## 3. Aktif Isıtma Bileşenleri (Heaters)

### A. Kapton Isıtıcılar (Kapton/Foil Heaters)
* İki katmanlı sarı Kapton filminin arasına yerleştirilmiş çok ince bir rezistans (direnç) telinden ibarettir. 
* Tıpkı bir etiket (Sticker) gibi doğrudan ısıtılmak istenen parçanın (Örn: Batarya hücresinin yüzeyine veya lens flanşına) üzerine yapıştırılır.
* Çok hafiftir ve az yer kaplar.
* EPS'nin (Güç Sistemi) sağladığı sabit voltajla (Örn: 5V veya 8V) çalışır. Çektiği akım Ohm kanununa (V/R) göre tasarımdan sabittir (Örn: 1 Watt).

### B. PTC (Positive Temperature Coefficient) Isıtıcılar
* Sıcaklığı arttıkça elektrik direnci de artan özel seramik malzemelerdir.
* Kendi kendini regüle eder. Soğukken çok akım çeker (çok ısıtır), ısındıkça direnci artar ve daha az akım çeker. Yazılıma ihtiyaç duymadan güvenli bir ısıtma sağlar.

## 4. Yazılım Tarafında Kontrol (Heater Logic)

Uçuş bilgisayarı (veya bazı uydularda direkt EPS'nin kendisi), periyodik olarak ısıtıcı termistörünü okur. İki temel yöntem vardır:

### A. Bang-Bang (Termostat / Histerezis) Kontrolü
En yaygın ve basit yöntemdir.
* Batarya sıcaklığı `0°C`'ye düştüğünde ısıtıcıyı AÇ (Switch ON).
* Batarya sıcaklığı `+5°C`'ye ulaştığında ısıtıcıyı KAPAT (Switch OFF).
Araya konan bu 5 derecelik farka **Histerezis (Deadband)** denir. Eğer histerezis konmazsa ve sınır `0°C` olursa, sıcaklık `0.0` olduğunda açılır, `0.1` olduğunda kapanır ve saniyede yüzlerce kez röleyi (Load Switch) aç-kapat yaparak donanımı yıpratır.

### B. PID (Proportional-Integral-Derivative) Kontrol
* Eğer ısıttığınız parça hassas bir teleskop lensiyse (Örn: Sıcaklık her zaman 20.0°C ± 0.1°C olmalıysa), Bang-Bang kontrolün yarattığı dalgalanmalar merceği bozar.
* Bu durumda ısıtıcıya doğrudan Aç/Kapat yapılmaz, darbe genişliği (PWM - Pulse Width Modulation) ile ne kadar güç verileceği (Örn: Isıtıcıyı %30 kapasiteyle çalıştır) PID algoritmasıyla hesaplanır.

**C Dilinde (PID Isıtıcı Kontrol Mantığı):**
```c
float Calculate_Heater_PWM(float current_temp, float target_temp) {
    float error = target_temp - current_temp;
    integral += error * dt;
    float derivative = (error - previous_error) / dt;
    
    // PID Denklemi (Kp, Ki, Kd katsayıları TVAC testinde ayarlanır)
    float output = (Kp * error) + (Ki * integral) + (Kd * derivative);
    previous_error = error;
    
    // PWM limitleri (0.0 ile 1.0 arası duty cycle)
    if(output > 1.0f) return 1.0f; // %100 Tam güç ısıt
    if(output < 0.0f) return 0.0f; // %0 Isıtıcıyı kapat
    
    return output;
}
```

## 5. Sık Yapılan Hatalar
* Isıtıcı sensörünü (Termistör) ısıtıcının hemen dibine yapıştırmak. Bu durumda ısıtıcı açılır açılmaz termistör ısınır ve sistem "tamam batarya ısındı" diyerek ısıtıcıyı hemen kapatır (Ama batarya hala buz gibidir). Sensör, termal olarak homojenleşmiş (Isının yayıldığı) makul bir uzağa konmalıdır.
* Safe Mode (Güvenli Mod) yazılımına Batarya Isıtıcı mantığını eklemeyi unutmak. Uydunuz kilitlenip Safe Mode'a düştüğünde eğer bataryayı donmaktan koruyan algoritma çalışmazsa, batarya donar ve uydu sonsuza dek kaybedilir (Death Spiral).
