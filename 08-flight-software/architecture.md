# Yazılım Mimarisi (Software Architecture)

## 1. Amaç
Uçuş yazılımının karmaşıklığını (Complexity) azaltmak, kodun tekrar kullanılabilirliğini sağlamak ve donanım bağımlılığını en aza indirmek için uygulanan Katmanlı (Layered) mimariyi tanımlamak.

## 2. Neden önemlidir?
Eğer sensörden (Örn: I2C üzerinden İvmeölçer) veri okuyan kod ile bu veriyi işleyen ve karar alan kod aynı fonksiyonun içine yazılırsa, bu koda "Spagetti Kod" denir. 
Aylar sonra ivmeölçer sensörü donanımsal olarak değiştiğinde, sadece I2C kodunu değil, bütün uydunun karar alma mekanizmasını baştan yazmanız ve test etmeniz gerekir. Mimarinin amacı bunu engellemektir.

## 3. Katmanlı FSW Mimarisi (Layered Architecture)

Klasik bir uçuş yazılımı (FSW) şu katmanlardan oluşur (Aşağıdan yukarıya doğru):

```mermaid
graph TD
    A[Uygulama Katmanı / Mission Layer] --> B[Middleware / FreeRTOS / Dosya Sistemi]
    B --> C[BSP / Cihaz Sürücüleri - Drivers]
    C --> D[HAL - Hardware Abstraction Layer]
    D --> E[Fiziksel Donanım - MCU & Sensörler]
    
    style A fill:#4CAF50,stroke:#388E3C,stroke-width:2px,color:white
    style B fill:#2196F3,stroke:#1976D2,stroke-width:2px,color:white
    style C fill:#FFC107,stroke:#FFA000,stroke-width:2px,color:black
    style D fill:#FF9800,stroke:#F57C00,stroke-width:2px,color:black
    style E fill:#9E9E9E,stroke:#616161,stroke-width:2px,color:white
```

### Katman 1: Donanım (Hardware)
İşlemcinin (MCU) kendisi ve PCB üzerindeki sensörler, hafızalar, telsizler. (Burası yazılım değildir, fiziksel kısımdır).

### Katman 2: HAL (Hardware Abstraction Layer - Donanım Soyutlama Katmanı)
Yazılımın donanımla konuştuğu **en alt** seviyedir.
* Sadece MCU'nun `Register`'larına veri yazar veya okur.
* `I2C_Write()`, `SPI_Read()`, `GPIO_SetPin()` gibi fonksiyonları içerir.
* **Kural:** Üst katmanlar (Örn: Uygulama katmanı) donanımın nasıl çalıştığını bilmez, sadece bu fonksiyonları çağırır. İşlemciyi STM32'den PIC'e geçirirseniz, SADECE bu katmanı değiştirirsiniz, üstteki kodların hiçbiri değişmez.

### Katman 3: BSP (Board Support Package) veya Sürücüler (Drivers)
Belirli sensörleri veya modülleri kontrol eden katmandır.
* Örneğin: `MPU6050_ReadAccel()` fonksiyonu bu katmandadır.
* Bu fonksiyon, ivmeölçer ile konuşmak için Katman 2'deki `I2C_Write()` fonksiyonunu çağırır. (Asla doğrudan donanım registerına yazmaz).

### Katman 4: Middleware (Ara Katman) / RTOS
İşletim sistemi (FreeRTOS), Dosya Sistemi (LittleFS) veya Ağ protokollerinin (CSP - CubeSat Space Protocol) bulunduğu yerdir. Görevlerin (Tasks) sırasını ve zamanlamasını yönetir.

### Katman 5: Uygulama Katmanı (Application / Mission Layer)
Uydunun asıl zekasının bulunduğu yerdir. 
* "Eğer batarya voltajı %20'nin altındaysa, kamerayı kapat." kararı burada alınır.
* Bu katman "Kameranın elektriğini I2C üzerinden nasıl keserim?" ile ilgilenmez, sadece `Camera_TurnOff()` (Katman 3 fonksiyonu) çağırır.

## 4. Uygulama Katmanı Görevleri (Tasks)
RTOS üzerinde koşan standart CubeSat uygulama görevleri (Tasks):
1. **Health Task (Telemetri):** Periyodik olarak (Örn: Her saniye) sensör verilerini ve EPS voltajlarını okur.
2. **FDIR Task (Hata Yönetimi):** Health Task'ten gelen verilere göre anormallik arar ve gerekirse sistemi Resetler.
3. **COMMS Task (Haberleşme):** Sürekli radyoyu dinler. Yerden gelen Telekomut (TC) paketlerini çözer. Telemetri (TM) paketlerini radyoya basar.
4. **ADCS Task:** Yönelim algoritmalarını (B-dot, PID) koşturur. Çok yüksek öncelikli ve deterministik (Zamanı kesin) olmalıdır.

## 5. Sık Yapılan Hatalar
* Uygulama katmanının içine `HAL_I2C_Mem_Write(...)` kodları yazmak (Donanım soyutlamasının ihlali).
* Bütün kodları `main.c` içine yığmak. (Modular programming eksikliği).
