# Kontrol Algoritmaları (Control Algorithms)

## 1. Amaç
Sensörlerden gelen "Şu an buradayız" verisi ile yer istasyonundan gelen "Şuraya bakmalıyız" hedefi arasındaki farkı (Hata - Error) hesaplayarak, eyleyicilere ne kadar güç (Tork) verileceğini matematiksel olarak bulmak.

## 2. Nedir?
ADCS'nin beynidir. Bir yazılım (Algoritma) döngüsüdür.
Eğer uydunuz Dünya'ya bakmak istiyor ama şu an 10 derece sola bakıyorsa, Reaction Wheel'e (Tepki Tekerleğine) "10 derece sağa dön" diyemezsiniz. Tekerleğe "Şu kadar amper akım çek ve hızını X devire çıkar" demelisiniz. Bu matematiği yapan sisteme Kontrolcü (Controller) denir.

## 3. Temel Kontrol Döngüsü (Closed-Loop Control)

ADCS yazılımı (genellikle saniyede 10 kez / 10 Hz) şu kapalı döngüyü işletir:
1. **Hedef (Target):** Olmak istediğimiz Duruş (Örn: $q_{target}$ kuaterniyonu).
2. **Ölçüm (Measurement):** Sensör Füzyonu (Kalman Filtresi) ile hesaplanan mevcut Duruş (Örn: $q_{current}$).
3. **Hata Hesaplama (Error):** $q_{error} = q_{target} - q_{current}$ (Aralarındaki fark / açısal uzaklık).
4. **Kontrolcü (Controller):** Hatayı (Error) alıp, ne kadar tork (T_cmd) uygulanacağını bulur (Örn: PID denklemiyle).
5. **Eyleyici (Actuator):** Tork bilgisini alıp motorlara akım olarak (PWM) gönderir.
6. Uydu döner, yeni pozisyon okunur, döngü başa sarar.

## 4. Kullanılan Kontrol Teorileri

### A. PID Kontrolcü (Proportional-Integral-Derivative)
Endüstride ve uydularda en yaygın kullanılan basit ama mükemmel algoritmadır. Tork ($T$) hesabını 3 çarpanla yapar:

**Standart PID Denklemi:**
$$T(t) = K_p e(t) + K_i \int_{0}^{t} e(\tau) d\tau + K_d \frac{de(t)}{dt}$$
* $e(t)$: Hata (Mevcut açı ile hedef açı arasındaki fark)
* $K_p, K_i, K_d$: Kontrolcü kazanç katsayıları

* **P (Oransal):** Hata ne kadar büyükse, tekerleğe o kadar çok güç ver. (Uydu hedeften 90 derece uzaktaysa motorlara tam gaz ver, 10 derece yaklaştıkça gazı yavaşça kes).
* **D (Türevsel - Sönümleyici):** Uydu hedefe doğru dönerken bir "Hızı" vardır. Hız çok yüksekse, hedefe gelindiğinde duramaz ve hedefi geçer (Overshoot). D katsayısı, hedefe yaklaşırken fren yapmayı sağlar (Sönümleme).
* **I (İntegral):** Uyduda kablo dışarı sarkmış olabilir veya güneş radyasyonu uyduyu sürekli minik minik sağa itiyor olabilir (Kalıcı hata - Steady state error). I katsayısı zamanla bu ufak hatayı toplar ve motoru azıcık daha zorlayarak uyduyu tam hedefe (Hata = 0) oturtur.

**C Dilinde Basit PID Döngüsü Örneği:**
```c
float Calculate_PID(float target_angle, float current_angle, float dt) {
    float error = target_angle - current_angle;
    
    // İntegral Hesaplama (ve Wind-up koruması)
    integral_sum += error * dt;
    if(integral_sum > MAX_INTEGRAL) integral_sum = MAX_INTEGRAL;
    if(integral_sum < -MAX_INTEGRAL) integral_sum = -MAX_INTEGRAL;
    
    // Türev Hesaplama (Değişim hızı)
    float derivative = (error - previous_error) / dt;
    previous_error = error;
    
    // Toplam Tork İsteği
    float output_torque = (Kp * error) + (Ki * integral_sum) + (Kd * derivative);
    return output_torque;
}
```

*Zorluk:* PID katsayılarını ($K_p, K_i, K_d$) uzay ortamı için (Uydunun atalet momentine göre) doğru ayarlamak (Tuning) simülasyon (Örn: MATLAB/Simulink) gerektirir.

### B. B-Dot Algoritması (B-Cross)
Yalnızca manyetik tork çubukları (Magnetorquers) kullanılarak **Takla Sönümleme (Detumbling)** yapmak için kullanılan özel, efsanevi bir algoritmadır (Bkz: [Detumbling](detumbling.md)).

### C. Gelişmiş Kontrolcüler (LQR, MPC, Sliding Mode)
Çok hızlı manevra yapması gereken çevik askeri/gözlem uydularında kullanılır. 
* **LQR (Linear Quadratic Regulator):** Uydunun enerjisini (Bataryasını) en optimum şekilde harcayarak hedefe ulaşmayı sağlayan "Maliyet" tabanlı bir algoritmadır.

## 5. Sık Yapılan Hatalar
* **Gecikme (Latency):** Sensörden veriyi okumak, algoritmayı koşturmak ve motora emri iletmek çok hızlı olmalıdır. Eğer ADCS döngünüz 1 saniye (1 Hz) sürüyorsa, motor tepki verene kadar uydu hedefi çoktan geçecektir ve sistem kararsız (Unstable) hale gelip titreyecektir. ADCS döngüleri (Loop) RTOS üzerinde yüksek öncelikli olmalıdır.
* PID algoritmasının I (İntegral) terimine "Wind-up Limit" (Sınır) koymayı unutmak. Uzun manevralarda İntegral terimi şişer ve motoru son hıza kilitler.
