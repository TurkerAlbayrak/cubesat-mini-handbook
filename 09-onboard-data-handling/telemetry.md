# Telemetri (Telemetry - TM)

## 1. Amaç
Uydunun uzaydaki "Sağlık", "Durum" ve "Görev Yükü" verilerini yer istasyonuna güvenilir bir formatta iletmek.

## 2. Nedir?
Telemetri, uydudan dünyaya akan tüm (Downlink) verilerin genel adıdır. "Uzaktan ölçüm" anlamına gelir. Uyduya bir şey sormasanız bile (Beacon modundayken) kendi kendine periyodik olarak bazı hayati verileri yayınlar. Mühendisler, uydunun donup donmadığını, pillerinin şarj olup olmadığını veya çok ısınıp ısınmadığını sadece Telemetriye bakarak anlarlar.

## 3. Telemetri Türleri

### A. Housekeeping (HK) Telemetrisi (Sağlık Verisi)
Sistemin hayatta olup olmadığını gösteren en temel metriklerdir. Düşük bant genişliği (Low Bandwidth) harcar.
* **İçerik:** Batarya voltajı, Güneş paneli akımları, İşlemci sıcaklıkları, Uydunun o anki State'i (Safe/Nominal), En son reset atılma nedeni (Reset Cause), Uptime (Kaç saniyedir açık olduğu).
* **Frekans:** Genellikle yörüngede her saniye (1 Hz) veya 10 saniyede bir örneklenir. Sadece çok ufak (Örn: 64 Byte) bir pakettir.
* **Beacon:** Uydu eğer kimseyle konuşmuyorsa, bu HK paketini belirli aralıklarla (Örn: 30 saniyede bir) körleme yayınlar. (Tüm amatör radyocular bu mors veya FSK sinyalini duyabilir).

### B. Payload (Görev Yükü) Telemetrisi
Asıl görev verisidir. Yüksek bant genişliği gerektirir.
* **İçerik:** Çekilen bir fotoğraf, bilimsel bir ölçüm sonucu (Radyasyon sayacı), veya radar verisi.
* **Frekans:** Sürekli yayınlanmaz. Uydunun SD kartında birikir. Sadece uydu yer istasyonunun üzerinden geçerken (Pass Time), yüksek hızlı bir verici (Örn: S-Band veya X-Band) açılarak topluca yere boşaltılır (Dump).

### C. ADCS (Yönelim) Telemetrisi
* İvmeölçer, jiroskop, güneş sensörü ve tekerlek hızlarının kaydedildiği, çok yüksek frekanslı (Örn: 10 Hz) loglardır. Yere anlık değil, genellikle yığın halinde indirilir.

## 4. Housekeeping (HK) Paketi Tasarım Örneği
Her bayt çok değerlidir. HK paketi tasarlanırken C dilinde bir `struct` kullanılır.

```c
typedef struct __attribute__((packed)) {
    uint32_t timestamp;      // Zaman etiketi (4 byte)
    uint16_t vbatt_mv;       // Batarya voltajı (mV cinsinden, 2 byte)
    int16_t  temp_cpu_c;     // İşlemci sıcaklığı (Santigrat, 2 byte)
    uint8_t  current_state;  // Uydunun State'i (1 byte)
    uint8_t  reset_count;    // Kaç kere reset yedi? (1 byte)
} HK_Telemetry_t; // Toplam: 10 Byte

// Fixed-Point (Sabit Nokta) ile Paketi Doldurma
void Build_HK_Telemetry(HK_Telemetry_t* pkt) {
    pkt->timestamp = Get_Uptime();
    
    // Float'ı (8.42V) Integer'a (8420 mV) çevirerek bant genişliği kurtarılır
    float voltage = Read_Battery_Voltage(); 
    pkt->vbatt_mv = (uint16_t)(voltage * 1000.0f);
    
    // Float'ı (25.5C) Integer'a (255) çevir (Ondalık hassasiyet için x10)
    float temp = Read_CPU_Temp();
    pkt->temp_cpu_c = (int16_t)(temp * 10.0f);
    
    pkt->current_state = SYS_NOMINAL;
}
```

## 5. Sık Yapılan Hatalar
* Verileri String (Yazı) formatında göndermek. (Örn: `Temp: 25.5C` yazısı 10 byte yer tutar. Oysa yukarıdaki `int16_t` formatında `255` (10 ile çarpılmış hali) olarak gönderilirse sadece 2 byte tutar. Yer istasyonu yazılımı bu 2 baytı okur ve 10'a bölerek ekranda 25.5C yazar).
* Tüm değişkenleri Float (4 byte veya 8 byte) olarak yollamak. Bant genişliği israfıdır. Telemetri her zaman Fixed-Point (Sabit noktalı tamsayı) olarak ölçeklenip gönderilmelidir.
