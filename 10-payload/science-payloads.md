# Bilimsel ve Teknoloji Gösterim Görev Yükleri (Science & Tech Payloads)

## 1. Amaç
Fotoğraf çekmek dışındaki spesifik uzay bilimi görevlerini yerine getiren veya uzayda ilk kez denenmek (Flight Heritage kazanmak) istenen yeni bir teknolojiyi test eden görev yüklerinin tasarım mantığını belirlemek.

## 2. Bilimsel Görev Yükleri (Science Payloads)
Amacı bilimsel veri toplamak olan sistemlerdir. En büyük farkları, genellikle kameranın aksine yüksek boyutlu veriler üretmemeleri, ancak **sürekli (7/24) veri üretmeleridir**.

Örnekler:
* **Radyasyon Sensörleri (Dosimeters):** Uzaydaki Proton/Elektron miktarını ölçer. Van Allen kuşaklarını haritalamak için kullanılır.
* **Manyetometreler (Science-Grade):** ADCS manyetometresinden çok daha hassastır. Uydudan uzatılan 1-2 metrelik bir çubuğun (Boom) ucuna konarak uydunun kendi manyetik gürültüsünden uzaklaştırılır ve dünyanın (veya uzay havasının) manyetik anormallikleri ölçülür.
* **Spektrometreler:** Güneşin veya atmosferin belirli dalga boylarındaki kimyasal yapısını inceler.

**Veri Yönetimi (OBDH):** Bilimsel görev yüklerinin verileri çok küçüktür (Örn: Saniyede 10 Bayt). Ancak bu veri 1 yıl boyunca hiç kesilmeden biriktirilirse çok kritik bir bilimsel grafik (Trend) oluşturur. Bu yüzden bu veriler çok güvenli (Dual EEPROM veya FRAM) depolanmalı ve sıklıkla yere (Downlink) indirilmelidir.

**Örnek: Geiger-Müller (Radyasyon Sensörü) Kesme (Interrupt) Mantığı:**
Radyasyon sensörleri sürekli veri yollamaz, içinden bir parçacık geçtiğinde mikrosaniyelik bir voltaj zıplaması (Pulse) üretir. Bu pulse, işlemcinin External Interrupt (EXTI) pinine bağlanır ve donanımsal olarak sayılır.
```c
volatile uint32_t radiation_pulse_count = 0;

// Donanım Kesme Rutini (ISR) - Radyasyon partikülü çarptığında çalışır
void HAL_GPIO_EXTI_Callback(uint16_t GPIO_Pin) {
    if (GPIO_Pin == GEIGER_PULSE_PIN) {
        radiation_pulse_count++; // Puls sayısını artır (Hızlı ve bloklamayan kod)
    }
}

// 1 Dakikalık Görev (FreeRTOS Task) - CPM (Counts Per Minute) Hesabı
void Task_SciencePayload(void *argument) {
    while(1) {
        // Her 60 saniyede bir radyasyon sayısını logla
        Log_To_FRAM(radiation_pulse_count); 
        radiation_pulse_count = 0; // Sıfırla
        vTaskDelay(pdMS_TO_TICKS(60000));
    }
}
```

## 3. Teknoloji Gösterim Görev Yükleri (Tech-Demo Payloads)
Uzay sektörü aşırı tutucudur (Muhafazakar). "Daha önce uzayda uçmamış (No Flight Heritage) bir donanımı ben kendi milyon dolarlık uyduma koymam" felsefesi hakimdir.

Bunu kırmak için üniversiteler veya şirketler yeni icatlarını (Yeni bir işlemci, yeni bir güneş paneli tipi, yeni bir pil teknolojisi) 1U bir CubeSat'ın içine **Görev Yükü** olarak koyarlar.
* Uydunun ana işlemcisi eski ve güvenilir donanımdır (Bus).
* Uydunun "Görev Yükü" yeni icat edilen donanımdır.
* Ana işlemci, yeni icat edilen donanıma (Payload) elektrik verir, onu çalıştırır ve "Çalıştı mı? Yandı mı? Ne kadar hızlı çalıştı?" diye test verilerini (Telemetri) yere indirir. 
* Eğer yeni parça uzayda 6 ay bozulmadan çalışırsa, artık o donanım "TRL-9 (Technology Readiness Level - Uçuş Tarihçeli)" damgası alır ve piyasada binlerce dolara satılabilir hale gelir.

## 4. Güvenlik İzolasyonu (İzolasyon)
Teknoloji gösterim projelerindeki 1 numaralı kural **İzolasyondur (Galvanic & Logical Isolation).**
Sizin o harika yeni icadınız (Payload) uzayda kısa devre yaparsa veya çılgına dönüp rastgele veriler üretirse, uydunuzun geri kalanına ZARAR VERMEMELİDİR.
* Payload'un elektrik beslemesine özel "Current Limiter / eFuse" (Akım Sınırlayıcı) konmalıdır. Payload 500mA'dan fazla akım çekerse, EPS onun elektriğini ana uydudan izole etmelidir.
* Payload'un iletişim hatları (Örn: I2C) uydunun kritik sensörlerinin (ADCS vb.) olduğu hatta OLMAMALIDIR (Ayrı bir veriyolunda olmalıdır). Aksi halde payload I2C'yi kilitlerse uydu ölür.
