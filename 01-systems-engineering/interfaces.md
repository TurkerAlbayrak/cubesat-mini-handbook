# Arayüzler (Interfaces)

## 1. Amaç
Alt sistemlerin (OBC, EPS, ADCS vb.) birbirleriyle olan fiziksel, elektriksel ve yazılımsal bağlantılarını hata payı bırakmadan, sözleşme niteliğinde tanımlamak.

## 2. Nedir?
Uydu gibi karmaşık sistemlerde, hataların çok büyük bir kısmı alt sistemlerin kendi içinde değil, alt sistemlerin **birbirine bağlandığı noktalarda (Arayüz / Interface)** meydana gelir.

Arayüzleri yönetmek için **ICD (Interface Control Document - Arayüz Kontrol Dokümanı)** kullanılır. ICD, iki alt sistem arasındaki "sözleşmedir".

## 3. Arayüz Tipleri

Bir uydu projesinde temelde 4 tip arayüz bulunur:

### A. Mechanical Interfaces (Mekanik Arayüzler)
Kartların veya modüllerin fiziksel olarak birbirine nasıl bağlandığıdır.
* Vida tipi ve boyutu (Örn: M2.5, M3)
* Pano (PCB) boyutları ve delik koordinatları (Örn: PC-104 standardı)
* Konektörlerin fiziksel yerleşimi ve yüksekliği
* Kütle merkezi (Center of Mass) kısıtlamaları

### B. Electrical Interfaces (Elektriksel Arayüzler)
Kablolama, konektör pinleri ve güç/sinyal aktarımı.
* **Pinout (Pin Dizilimi):** Hangi pinden hangi sinyal veya voltaj geçiyor?
* **Voltaj Seviyeleri:** 3.3V, 5V, Battery Voltage (VBAT).
* **Akım Limitleri:** Bir pinden maksimum kaç mA çekilebilir?
* **Grounding (Topraklama):** Sinyal toprağı ile güç toprağı nasıl birleşiyor (Örn: Star grounding).

### C. Data / Logical Interfaces (Veri Arayüzleri)
Yazılımların veya MCU'ların (Mikrodenetleyicilerin) birbirleriyle nasıl konuştuğu.
* **Protokol:** I2C, SPI, UART, CAN Bus, RS-422.
* **Baud Rate / Clock Speed:** Haberleşme hızı (Örn: 115200 bps, 1 MHz SPI).
* **Sinyal Seviyesi:** UART 3.3V mu yoksa 5V mu? (Uyumsuzluk çip yakar).

**I2C Pull-Up Direnç Kontrolü (C Kodu / Logic):**
I2C veri yolu (SDA/SCL) "Open-Drain" çalışır. Hatta mutlaka Pull-Up direnç (Örn: 4.7k) olmalıdır. Takım içi en büyük hata, hem OBC'nin hem sensörün pull-up takması ve eşdeğer direncin çok düşmesidir.
```c
// OBC I2C Init (Pull-up donanımsal olarak dışarıda takılıysa MCU içindekiler KAPATILIR)
void I2C_Init(void) {
    GPIO_InitTypeDef GPIO_InitStruct = {0};
    
    // SDA ve SCL pinleri (Harici 4.7k direnç var kabul ediliyor)
    GPIO_InitStruct.Pin = GPIO_PIN_8 | GPIO_PIN_9;
    GPIO_InitStruct.Mode = GPIO_MODE_AF_OD; // Open Drain (Şart)
    GPIO_InitStruct.Pull = GPIO_NOPULL;     // İÇ PULL-UP'LARI KAPAT
    GPIO_InitStruct.Speed = GPIO_SPEED_FREQ_VERY_HIGH;
    HAL_GPIO_Init(GPIOB, &GPIO_InitStruct);
}
```

### D. Software / Packet Interfaces (Yazılım Arayüzleri)
Verinin içeriği ve formatı.
* **Paket Yapısı:** Header (Başlık), Payload (Veri), CRC (Hata kontrolü) uzunlukları.
* **Endianness:** MSB (Most Significant Byte) mi önde gidecek, LSB mi?
* **Veri Tipleri:** Float32 mi, uint16_t mi? Birimler neler? (Örn: Sıcaklık Kelvin mi, Celsius mu?)

## 4. Sistem İçindeki Yeri
Sistem Mühendisi, N2 Diagramı (N-Squared Diagram) adı verilen bir matris kullanarak tüm alt sistemlerin birbirlerine olan arayüzlerini listeler ve eksik bir ICD olup olmadığını kontrol eder.

## 5. ICD Örneği (Elektriksel)
**OBC ve EPS Arası ICD (Konektör J1):**
| Pin No | Sinyal Adı | Yön | Voltaj Seviyesi | Max Akım | Açıklama |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | 5V_BUS | EPS -> OBC | 5.0V ± %5 | 2.0 A | OBC ana gücü |
| 2 | GND | İki Yönlü | 0V | - | Güç Toprağı |
| 3 | I2C_SDA | İki Yönlü | 3.3V (Pull-up var) | 10 mA | Telemetri veri hattı |

## 6. Sık Yapılan Hatalar
* **Sözlü anlaşmalar:** "Ben oradan sana 5V veririm, sen de 115200 baudrate ile okursun" deyip ICD yazmamak. Aylar sonra donanım üretildiğinde baudrate'in 9600 olduğu veya 3.3V bağlandığı ortaya çıkar.
* **ICD Güncelleme Uyumsuzluğu:** EPS takımı ICD'yi günceller (Pin 3 ile 4'ün yerini değiştirir), ancak OBC takımına haber vermez. Entegrasyon sırasında iki kart birbirine takıldığında kısa devre oluşur.
* **"Floating" (Yüzen) Pinler:** Arayüzde kullanılmayan pinlerin ne yapılacağının (Toprağa mı çekilecek, boş mu bırakılacak?) belirtilmemesi.
