# Yazılımsal Hata Yönetimi (Fault Handling)

## 1. Amaç
Uçuş yazılımının, donanımdan veya mantıksal operasyonlardan kaynaklanan hatalara (Sensör okunamaması, hafıza dolması, yanlış komut gelmesi) nasıl güvenle tepki vereceğini ve sistemin çalışmasını nasıl sürdüreceğini belirlemek.

## 2. Nedir?
Uydunun donanımsal hata korumaları (EPS Load switch'leri vb.) son savunma hattıdır. İlk savunma hattı uçuş yazılımıdır (FSW). İyi bir uçuş yazılımı çökmez, hataları yakalar ve onları zararsız hale getirir.

## 3. Savunmacı Programlama (Defensive Programming)

FSW yazarken "Her şeyin yolunda gideceğini" varsaymak yasaktır. Her fonksiyon, en kötü ihtimali (Worst-case) hesaba katarak yazılmalıdır.

### A. Girdi Doğrulama (Input Validation)
Yer istasyonundan veya sensörlerden gelen her veri **kirli** kabul edilmelidir.
* Yerden uydunun dönüş hızını ayarlamak için bir komut geldi (Örn: SetSpeed).
* Komutta değer "10.000 RPM" olarak geldi (Oysa motor max 5000 RPM destekliyor).
* Yazılım bu komutu doğrudan motora **yollamamalıdır**. Değerin mantıklı limitler (Sanity check) içinde olup olmadığını kontrol etmeli, hatalıysa reddetmeli ve yere bir Hata Kodu (Error Telemetry) dönmelidir.

### B. Zaman Aşımı (Timeout) Her Yerde!
Her donanım çağrısının bir bekleme süresi sınırı olmalıdır. 
* Sensör kilitlenirse yazılım sonsuza dek onu beklemez, hata döner ve yoluna devam eder.

### C. Geri Dönüş Kodları (Return Codes) ve Zaman Aşımı Örneği
Yazılımdaki (özellikle HAL ve BSP katmanındaki) her fonksiyon başarılı mı yoksa başarısız mı olduğunu belirten bir sonuç (`enum`) döndürmelidir.

**FreeRTOS C Kodu Örneği (Hata Yakalama):**
```c
typedef enum {
    SYS_OK = 0,
    SYS_ERR_TIMEOUT,
    SYS_ERR_I2C_BUS,
    SYS_ERR_INVALID_PARAM
} SysStatus_t;

SysStatus_t ReadPayloadTemperature(float* outTemp) {
    // 1. Girdi Doğrulama (Sanity Check)
    if(outTemp == NULL) {
        return SYS_ERR_INVALID_PARAM;
    }
    
    // 2. Zaman Aşımlı (Timeout) Donanım Çağrısı
    if (HAL_I2C_Master_Receive(&hi2c1, PAYLOAD_ADDR, rawData, 2, 100) != HAL_OK) {
        // Hata yakalandı, sistemi sonsuza dek kilitleme, hatayı geri dön!
        return SYS_ERR_TIMEOUT; 
    }
    
    *outTemp = CalculateTemp(rawData);
    return SYS_OK;
}
```

## 4. Hata Sayaçları (Error Counters) ve Filtreleme
Uzayda sensörler radyasyon nedeniyle ara sıra "saçma" (Gürültülü) veriler üretebilir.

* Eğer bir sensör 1 kez okuma hatası verdiyse (Timeout), sensörü hemen kapatmak (veya sistemi Safe Mode'a sokmak) çok agresif bir davranıştır (False Positive).
* Doğru yöntem, hataları saymaktır (Error Counter).
* "Eğer İvmeölçer **üst üste 5 kez** okuma hatası verirse, o zaman onun I2C veriyolunu donanımsal olarak resetle."

## 5. Güvenli Mod (Safe Mode) Tetikleyicileri
FSW, belirli durumları gözlemlediğinde tüm uydunun selametini düşünerek Ana Durum Makinesini (Main State Machine) [Güvenli Moda (Safe Mode)](state-machine.md) geçirir. Tipik tetikleyiciler:
* Batarya voltajının Kritik Düşük (Critical Low) sınırını aşması.
* ADCS sisteminin yönelimi tamamen kaybetmesi (Tumble - Takla atma durumundan uzun süre çıkılamaması).
* Çok sık aralıklarla reset yaşanması (Örn: Son 1 saatte 10 reset atıldıysa, bir şeyler çok yanlıştır, uyduyu yormayıp Safe Mode'da yerden komut beklenir).

## 6. Sık Yapılan Hatalar
* **Hataları Yutmak (Swallowing Errors):** Fonksiyondan dönen hatayı (`if(error != OK)`) yakalayıp, if'in içini boş bırakmak. Kod çökmese de, hata gizlendiği için uydunun neden yanlış çalıştığı asla anlaşılamaz. Yakalanan her hata mutlaka **Kayıt (Log)** altına alınmalı ve yere (Telemetriyle) indirilmelidir.
