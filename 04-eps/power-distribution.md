# Güç Dağıtımı (Power Distribution)

## 1. Amaç
Regüle edilmiş voltajların (3.3V, 5V, 12V vb.) alt sistemlere güvenli, kontrollü ve gerektiğinde yazılımsal olarak kapatılabilir bir şekilde aktarılmasını sağlamak.

## 2. Nedir?
EPS kartının çıkışında oluşan güç, bir ana hat (Bus) üzerinden veya doğrudan kablolarla diğer modüllere (OBC, ADCS, Haberleşme) iletilir. Güç dağıtım ünitesi (PDU - Power Distribution Unit), EPS'nin ayrılmaz bir parçasıdır. Her bir karta giden elektriğin açılıp kapanmasını kontrol eden "elektronik anahtarlara" sahiptir.

## 3. Power Switches (Yük Anahtarları)
Uydu, uzaydayken "hata veren" veya "kilitlenen" bir modülü baştan başlatabilmelidir (Power Cycle). 
Bunu sağlamak için EPS, çıkış yollarına **Load Switch** (Yük Anahtarı / eFuse) veya Mosfet'ler yerleştirir.

* OBC (Uçuş Bilgisayarı), I2C veya SPI üzerinden EPS'ye komut gönderir: "Kamera modülünün (Payload) enerjisini aç."
* EPS, o hatta bağlı Load Switch'i aktif eder ve akım geçmeye başlar.

## 4. Star vs. Bus Dağıtım Mimarisi

İki farklı dağıtım yaklaşımı vardır:

### A. Bus Dağıtımı (Ortak Hat)
* Bütün kartlar ortak bir 5V ve 3.3V hattına (PC-104 konnektörü gibi) paralel bağlıdır.
* **Dezavantaj:** Eğer bir kartta kısa devre (Short Circuit) olursa, ana hat çöker ve uydudaki tüm kartlar kapanır (Single Point of Failure).

### B. Star Dağıtımı (Yıldız Mimari)
* EPS'nin merkezde olduğu, her karta ayrı ayrı kablonun (veya hattın) gittiği mimaridir.
* **Avantaj:** Her hattın başında ayrı bir Load Switch ve akım koruması vardır. Bir kart kısa devre yapsa bile sadece kendi anahtarı atar, uydu yaşamaya devam eder. CubeSat'larda şiddetle tavsiye edilen (Best Practice) dağıtım şeklidir.

```mermaid
graph TD
    subgraph Star Mimari
    EPS[EPS (Güç Sistemi)]
    EPS -- 3.3V (Load Switch 1) --> OBC[OBC]
    EPS -- 5.0V (Load Switch 2) --> ADCS[ADCS]
    EPS -- 12V (Load Switch 3) --> COM[TX Telsiz]
    end
    
    style EPS fill:#4CAF50,stroke:#388E3C,color:white
```

## 5. Deployment Switches (Ayrılma Anahtarları)
Uydunun fırlatıcı (Deployer/P-POD) içindeyken "ölü" (Tamamen kapalı) olması roket üreticilerinin zorunlu tuttuğu bir kuraldır (Titreşimle yanlışlıkla açılıp roketin içine sinyal yaymasını veya anten açmasını engellemek için).

Bu kural **Kill Switches (veya Deployment Switches)** ile sağlanır:
* Uydunun köşelerinde mekanik butonlar bulunur.
* Uydu tüpün içindeyken bu butonlar basılı (Basınç altında) kalır.
* Bu butonlar, bataryadan EPS'ye giden ANA HATTI donanımsal olarak keser. (Yazılımsal değil, fiziksel kesme).
* Uydu uzaya fırlatıldığında butonlar serbest kalır, elektrik devreye girer ve uydu "Boot" (Uyanma) sürecine başlar.

## 6. Sık Yapılan Hatalar
* "Deployment Switch"leri OBC pini ile yazılımsal okumak. Bu kural dışıdır, ana gücü fiziksel olarak kesmek zorundadır.
* Yüklerin ne kadar akım çekeceğini bilmeden Load Switch koruma değerlerini çok düşük ayarlamak. Modül uyanırken (Inrush current) çektiği anlık akım anahtarı attırabilir.

## 7. İlgili Dokümanlar
* Koruma mekanizmalarının detayı için: [EPS Hata Koruması](eps-fault-protection.md)
