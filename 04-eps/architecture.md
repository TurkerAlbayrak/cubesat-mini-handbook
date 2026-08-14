# EPS Mimarileri (DET vs PPT)

## 1. Amaç
Güneş panellerinden gelen gücün bataryaya ve sisteme nasıl aktarılacağına dair iki temel mimari olan Doğrudan Enerji Aktarımı (DET) ve Tepe Güç Takibi (PPT) mimarilerini karşılaştırmak.

## 2. EPS Mimari Şeması

```mermaid
graph TD
    A[Güneş Panelleri] --> B[Giriş Regülatörü / MPPT]
    B --> C[Ana Güç Hattı - Bus]
    C <--> D[Batarya Yönetim Sistemi - BMS]
    D <--> E[Batarya Paketi]
    C --> F[Çıkış Regülatörleri - LDO/Buck]
    F --> G[OBC, Telsiz, Payload]
    
    style A fill:#FFC107,stroke:#FFA000,stroke-width:2px,color:black
    style C fill:#2196F3,stroke:#1976D2,stroke-width:2px,color:white
    style E fill:#4CAF50,stroke:#388E3C,stroke-width:2px,color:white
```

## 3. Direct Energy Transfer (DET) - Doğrudan Enerji Aktarımı
* **Mantığı:** Güneş panelleri doğrudan bataryaya bağlanır. Panelin voltajı, bataryanın o anki voltajına zorlanır (Clamp edilir). 
* **Avantajı:** Çok basittir, devresi hafiftir. Güneş paneli voltajı doğrudan bataryayı şarj eder.
* **Dezavantajı:** Eğer batarya voltajı düşükse (Örn: 7.0V) ve panel normalde 9V üretebiliyorsa, panel 7.0V'a zorlandığı için aradaki potansiyel güç çöpe gider. Verimliliği düşüktür.

## 4. Peak Power Tracking (PPT / MPPT) - Tepe Güç Takibi
* **Mantığı:** Güneş paneli ile batarya arasına akıllı bir DC-DC çevirici (Buck/Boost) konur. Bu çevirici, paneli her zaman en yüksek güç üreteceği Vmp (Maksimum Güç Voltajı) noktasında tutar ve oradan çektiği gücü bataryanın voltajına dönüştürerek basar.
* **Avantajı:** Her sıcaklık ve aydınlanma koşulunda (Özellikle batarya çok boşken) panelden çekilebilecek maksimum enerjiyi %15 - %30'a varan oranda daha fazla çeker.
* **Dezavantajı:** Karmaşıktır, DC-DC çeviriciler üzerinde enerji kaybı (Isı) yaşanır.

## 5. CubeSat'larda Hangisi Kullanılır?
Günümüzde neredeyse tüm ticari ve akademik CubeSat EPS modülleri (Örn: GomSpace, Clyde Space) **MPPT / PPT** mimarisini kullanmaktadır. Güç alanı çok kısıtlı olduğu için panelden %1 fazla enerji çekmek bile hayat kurtarır.
