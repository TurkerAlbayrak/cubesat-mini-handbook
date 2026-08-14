# Fırlatma ve Erken Yörünge Fazı (LEOP)

## 1. Amaç
Uydunun roketten uzaya bırakıldığı (Deployment) andan itibaren kendi başına (Otonom) hayatta kalması, güç üretmesi, taklayı durdurması ve yer istasyonu ile İLK bağlantıyı kurarak "Ben yaşıyorum" mesajını (Beacon) göndermesi.

## 2. Nedir?
LEOP (Launch and Early Orbit Phase), uzay mühendisliğinin en stresli anıdır. Yıllarca üzerinde çalıştığınız donanım, korkunç bir sarsıntıdan çıkmış ve vakum ortamına bırakılmıştır. Uydu kapalı bir kutudur, hiçbir parçasını açmamıştır ve pili (Bataryası) yavaşça tükenmektedir. Eğer uyanış adımları kusursuz çalışmazsa uydu ölür. Bu süreç tamamen uçuş bilgisayarının (OBC) içine yazılmış olan **Otonom Kod (Sequence)** ile yönetilir.

## 3. Tipik Bir LEOP Senaryosu (Adım Adım)

**LEOP Yazılım Durum Makinesi (State Machine):**
Uydunun otonom uyanış karar mekanizması.
```mermaid
stateDiagram-v2
    [*] --> DEPLOYED : P-POD'dan Çıkış (Kill-Switch ON)
    
    state DEPLOYED {
        [*] --> TIMER_WAIT : 45 Dk Bekleme Başladı
    }
    TIMER_WAIT --> ANTENNA_DEPLOY : 45 Dk Doldu
    
    state ANTENNA_DEPLOY {
        [*] --> BURN_WIRE_1
        BURN_WIRE_1 --> BURN_WIRE_2 : Eğer switch açılmadıysa 2. ateşleme
    }
    ANTENNA_DEPLOY --> DETUMBLING : Antenler Açıldı (Switch Onayı)
    
    DETUMBLING --> FIRST_BEACON : Takla Sönümlendi (Veya Zaman Doldu)
    FIRST_BEACON --> NOMINAL_OPS : Yer İstasyonu Komutu Alındı
    
    FIRST_BEACON --> SAFE_MODE : Düşük Batarya (Low Voltage)
    SAFE_MODE --> FIRST_BEACON : Güneş'ten Şarj Olundu
```

```mermaid
timeline
    title Tipik CubeSat LEOP Zaman Çizelgesi
    T+0 Saniye : Fırlatılma (Deployment)
               : P-POD yayından çıkış
               : Switchler açılır, OBC boot eder
    T+0 -> T+45 Dk : Sessizlik (Timer)
                   : Kural gereği anten AÇILAMAZ
                   : Sadece sensör verisi kaydedilir
    T+45 Dakika : Dağıtım (Deployment) Aktif
                : Isıl tellere elektrik verilir
                : Antenler ve Paneller açılır
    T+46 Dakika : Detumbling
                : ADCS uyanır, B-Dot başlar
                : Takla sönümlenir
    T+60 Dakika : İlk Sinyal (First Beacon)
                : Radyo açılır, Ping gönderilir
                : Dünya uydunun yaşadığını anlar
```

### Adım 1: Deployment (Fırlatılış) - T+0 saniye
* Uydu P-POD tüpünden yay itmesiyle dışarı fırlar.
* Gövdedeki *Separation Switch (Ayrılma Butonları)* serbest kalır. 
* EPS (Güç Kartı) anında donanımsal olarak çalışır ve pilden gelen elektriği OBC'ye aktarır. İşlemci Boot (Açılış) sekansına başlar.

### Adım 2: Bekleme (Timer) - T+0 ila T+45 dakika
* Uluslararası kurallar gereği, roketten atılan uydu **ilk 45 dakika boyunca hiçbir radyo yayını yapamaz ve hiçbir mekanik kapağını (Anten/Panel) açamaz.** (Diğer uydulara veya rokete çarpmamak için).
* OBC sadece sayım yapar, sensörleri okur ve verileri SD Karta kaydeder.

### Adım 3: Anten ve Panel Açılması - T+45 dakika
* Süre dolduğunda, yazılım Burn-Wire (Isıl Tel) direncine güç verir. (İp erir).
* Antenler (VHF/UHF) yay kuvvetiyle açılır.
* Açılabilir güneş panelleri (Varsa) açılır.

### Adım 4: Detumbling (Takla Sönümleme) - T+46 dakika
* Antenlerin açılma sarsıntısı uydunun taklasını daha da artırmış olabilir.
* ADCS modülü uyanır, Manyetometre'yi okur ve B-Dot algoritmasıyla uydunun dönüş hızını yavaşlatmaya başlar (Bu işlem saatler sürebilir).

### Adım 5: İlk Sinyal (First Beacon) - T+60 dakika
* Anteni açılan ve güneşten enerji almaya başlayan uydu, Telsizini (Transceiver) açar.
* Yaklaşık her 30 saniyede bir, çok düşük hızda ve mors/dijital (Örn: CW veya AX.25 GFSK) formatında temel sağlık verilerini (Örn: Batarya %80, Isı 15°C, Takla Hızı 2°/s) dünyaya "Bağırır" (Beacon).
* Dünyadaki yer istasyonu (veya SatNOGS ağı) bu ilk Beacon'ı duyduğu an, uydu **"Hayatta (Alive)"** kabul edilir. LEOP'un en büyük dönüm noktasıdır.

## 4. Sorun Giderme (Contingency) Yönetimi
LEOP sırasında her şey ters gidebilir. Uçuş yazılımı tüm bu olasılıklara karşı **Watchdog ve Safe Mode (Güvenli Mod)** mantığıyla yazılmalıdır:
* "Anteni aç emrini verdim ama antenin açıldığını söyleyen switch 'Açılmadı' diyor. Ne yapmalıyım?" -> *Otonom Karar: Isıl tele 5 dakika sonra bir kez daha güç ver.*
* "Güneş panelleri açılmadı, batarya hızla bitiyor, voltaj 7.0V'nin altına düştü." -> *Otonom Karar: ADCS'i ve Payload'u derhal kapat (Koma / Safe Mode'a gir). Sadece radyoyu 5 dakikada bir açıp yardım isteyerek batarya tasarrufu yap.*

## 5. Sık Yapılan Hatalar
* **Death Spiral (Ölüm Sarmalı):** Uydu uyanır uyanmaz tüm sistemleri (Kameralar, ADCS tekerlekleri, Isıtıcılar vb.) aynı anda açmaya çalışmak. Güneş paneli henüz açılmadığı (veya takla attığı) için pil bunu kaldıramaz, voltaj çöker (Brown-out), işlemci kapanır (Reboot). Uydu tekrar uyanır, tekrar her şeyi açmaya çalışır, tekrar çöker... Bu sarmaldan (Boot-loop) uydu asla çıkamaz. **Kural:** LEOP açılışı "Kademeli ve Sadece En Gerekli Olanlarla" (Minimalistic Boot) yapılmalıdır.
