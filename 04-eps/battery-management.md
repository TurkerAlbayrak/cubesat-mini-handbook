# Batarya Yönetim Sistemi (BMS - Battery Management System)

## 1. Amaç
Bataryanın (özellikle Li-ion) güvenli sınırlar içinde çalışmasını sağlamak, şarj/deşarj döngülerini kontrol etmek ve hücre ömrünü uzatmak.

## 2. Nedir?
Lityum piller, akıllı bir şarj kontrolcüsü olmadan şarj edildiklerinde veya çok fazla deşarj edildiklerinde aşırı ısınıp yanabilen veya kalıcı hasar görebilen tehlikeli bileşenlerdir. BMS, donanımsal (özel entegreler) ve yazılımsal olarak bataryayı sürekli gözlemleyen ve yöneten bir sistemdir.

## 3. BMS'in Temel Fonksiyonları

### A. Şarj Algoritması (CC/CV)
Lityum hücreler rastgele akımla şarj edilmez. Standart **Constant Current / Constant Voltage (CC/CV)** şarj profili kullanılır:
1. **Constant Current (Sabit Akım - CC):** Hücre voltajı maksimum şarj voltajına (Örn: 4.2V) gelene kadar bataryaya sabit bir akım (Örn: 1A) basılır.
2. **Constant Voltage (Sabit Voltaj - CV):** Voltaj 4.2V'a ulaştığında, bu voltaj sabit tutulur. Batarya doldukça çektiği akım giderek düşer.
3. **Cut-off:** Akım belirli bir seviyenin (Örn: C/10, yani 100mA) altına indiğinde şarj kesilir. **Aşırı şarj (Overcharge) pilleri patlatır.**

### B. Balans (Cell Balancing)
Eğer 2S (Seri) veya daha fazla hücre kullanıyorsanız, zamanla hücrelerin voltajları birbirinden farklılaşır.
* Örneğin: Hücre1 4.1V, Hücre2 3.8V oldu. Şarj ettiğinizde Toplam voltaj 8.4V'a ulaşana kadar Hücre1 4.5V'a çıkar ve yanar.
* **Çözüm (Balancing):** BMS, dolan hücrenin üzerinden akımı dirençlerle (Passive balancing) veya dönüştürücülerle (Active balancing) boşaltarak tüm hücrelerin voltajını aynı hizaya getirir.

**C Dilinde Basit Pasif Balans Mantığı:**
```c
#define BALANCE_THRESHOLD 0.05f // 50mV fark
#define MAX_CELL_VOLTAGE 4.20f

void Perform_Cell_Balancing(float cell1_v, float cell2_v) {
    // Sadece şarj sırasında ve yüksek voltajda balans yap (Boşken yapmak enerjiyi çöpe atar)
    if(cell1_v > 3.8f || cell2_v > 3.8f) {
        if((cell1_v - cell2_v) > BALANCE_THRESHOLD) {
            // Hücre 1 daha dolu, onun deşarj FET'ini aç
            HAL_GPIO_WritePin(BAL_FET1_PORT, BAL_FET1_PIN, GPIO_PIN_SET);
            HAL_GPIO_WritePin(BAL_FET2_PORT, BAL_FET2_PIN, GPIO_PIN_RESET);
        } else if ((cell2_v - cell1_v) > BALANCE_THRESHOLD) {
            // Hücre 2 daha dolu, onun deşarj FET'ini aç
            HAL_GPIO_WritePin(BAL_FET2_PORT, BAL_FET2_PIN, GPIO_PIN_SET);
            HAL_GPIO_WritePin(BAL_FET1_PORT, BAL_FET1_PIN, GPIO_PIN_RESET);
        } else {
            // Dengelendi, FET'leri kapat
            HAL_GPIO_WritePin(BAL_FET1_PORT, BAL_FET1_PIN, GPIO_PIN_RESET);
            HAL_GPIO_WritePin(BAL_FET2_PORT, BAL_FET2_PIN, GPIO_PIN_RESET);
        }
    }
}
```

### C. Korumalar (Protections)
BMS'in bataryayı anında hattan koparması (Mosfetleri kapatması) gereken durumlar:
* **Over-Voltage (OVP):** Hücre voltajı güvenli limiti aşarsa (Örn: >4.25V).
* **Under-Voltage (UVP):** Hücre voltajı minimum limiti altına düşerse (Örn: <3.0V). Derin deşarj hücreyi öldürür.
* **Over-Current (OCP):** Kısa devre veya fazla güç çekilmesi durumu.
* **Over-Temperature (OTP):** Şarj veya deşarj sırasında batarya sıcaklığı tehlikeli seviyeye ulaşırsa (Örn: >60°C).
* **Under-Temperature (UTP):** 0°C'nin altında şarjı durdurma (Lityum plating engellemek için).

## 4. Sistem İçindeki Yeri
BMS genellikle doğrudan batarya paketine en yakın yerdedir. I2C veya SMBus üzerinden OBC'ye bağlanır. OBC, BMS'ten okuduğu State of Charge (SOC - Kalan Şarj Yüzdesi) bilgisine göre uyduyu Güvenli Moda (Safe Mode) sokmaya karar verir.

## 5. Sık Yapılan Hatalar
* **Sıcaklık Sensörünü (Thermistor) Unutmak:** BMS'in sıcaklık koruması yapabilmesi için thermistor'ün (NTC) batarya hücresine fiziksel olarak çok iyi temas etmesi gerekir.
* **Balans Akımının Çok Düşük Olması:** LEO yörüngede (90 dakika) pasif balans yapmak için kısıtlı süre vardır. Balans akımı (genellikle dirençle 50mA civarı) hücre farklılıklarını düzeltecek kadar hızlı olmalıdır, ancak çok yüksek olursa kartı ısıtır.
