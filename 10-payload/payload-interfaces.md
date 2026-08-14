# Platform ve Görev Yükü Arayüzleri (Payload Interfaces)

## 1. Amaç
Uydunun Ana Platformu (Bus - OBC/EPS) ile Görev Yükü (Payload) arasındaki Mekanik, Elektriksel, Veri (Data) ve Yazılım bağlantı kurallarını (Interface Control Document - ICD) tanımlamak.

## 2. Nedir?
Uydunun Platformunu bir şirket, Payload kamerasını başka bir şirket üretiyor olabilir. Bu iki donanım ilk kez laboratuvarda yan yana getirildiğinde (Entegrasyon) eğer kablolar uyuşmazsa veya voltajlar tutmazsa milyar dolarlık projeler yanabilir.
Bunu önlemek için **Arayüz Kontrol Dokümanı (ICD)** adı verilen çok katı, yasal bir anlaşma metni gibi hazırlanan dokümanlar üzerinden arayüzler tanımlanır.

## 3. Arayüz Katmanları (Interface Layers)

### A. Mekanik Arayüzler (Mechanical)
* Payload'un boyutları (Volume Envelope) maksimum ne kadar olabilir?
* Uydunun gövdesine kaç adet vidayla, hangi tork değerinde sıkılarak monte edilecek?
* Ağırlık merkezi (CG) ve maksimum kütlesi (Örn: Max 300 gram) nedir?
* Isıl Arayüz (Thermal Interface): Payload'un ürettiği ısı uydunun şasisine mi aktarılacak, yoksa termal izolasyon contalarıyla yalıtılacak mı?

### B. Elektriksel Arayüzler (Power)
* Payload hangi voltajı istiyor? (Örn: 3.3V, 5V, 12V).
* İzin verilen maksimum dalgalanma (Ripple) nedir?
* Payload uyandığında (Inrush) maksimum kaç Amper anlık akım çekecek?
* **En Önemlisi:** Payload'un topraklaması (GND) uydunun şasisine mi bağlı olacak (Chassis Ground), yoksa EPS üzerinden mi geçecek? (Ground Loop'ları önlemek için).

### C. Veri Arayüzleri (Data / Comms)
* Payload düşük hızda bir sensörse: **I2C, UART, CAN Bus veya RS-422** üzerinden uydunun OBC'sine bağlanır.
* Payload yüksek hızda bir kameraysa: Yüksek hızlı diferansiyel sinyalleşme (High-speed differential) gerektirir.

**Görev Yükü Yüksek Hızlı Veri Yolu Karşılaştırması:**
| Arayüz (Interface) | Max Hız | Kablo Sayısı | Radyasyon Toleransı | CubeSat Kullanımı |
| :--- | :--- | :--- | :--- | :--- |
| **LVDS** (SPI üzerinden) | ~50 Mbps | 4 Pin (Rx±, Tx±) | Çipe Bağlı | Çok Yaygın (Ucuz, Kamera) |
| **SpaceWire (SpW)** | ~200 Mbps | 8 Pin (D±, S±) | Mükemmel (Standard) | Nadir (Pahalı, Ağır) |
| **Gigabit Ethernet** | 1000 Mbps | 8 Pin (RJ45 / PHY)| Kötü (Ekranlama şart)| Yeni Sistemler (SDR) |

* Hangi pinden hangi kablonun geçeceği (Pinout diagram) çizilmelidir. Sinyal hatları (Data/Clock) elektriksel gürültüden korunmak için her zaman "Twisted-Pair" (Birbirine dolanmış) diferansiyel kablo olmalıdır.

### D. Yazılım Arayüzleri (Software / Protocol)
Kablolar bağlandı, peki içinden hangi dilde (hangi protokolde) veri akacak?
* Payload'u açmak için yollanacak komutun formatı nedir? (Örn: `[0xAA] [0x01] [0x05]`).
* Payload hata verirse hangi Hata Kodunu (Error Code) döndürecek? (Örn: `0xFF` = Aşırı ısınma).
* Her komutun zaman aşımı (Timeout) süresi ne kadardır?

## 4. İzolasyon Felsefesi
Görev yükü (Payload) ne kadar "Zeki" (Kendi işlemcisine sahip) olursa, Platformun (OBC'nin) işi o kadar kolaylaşır.
Eğer bir sensör saniyede 1 milyon örnek üretiyorsa, bu veriyi filtrelemeden (Ham - RAW) olarak OBC'ye yollarsa OBC kilitlenir. Mükemmel arayüz tasarımında Payload kendi içinde veriyi işler, sıkıştırır (Örn: Ortalama değerini alır) ve OBC'ye sadece küçük paketler (Telemetri) yollar.

## 5. Sık Yapılan Hatalar
* "Payload nasıl olsa 5V ile çalışıyor, EPS'deki herhangi bir 5V pininden elektrik alalım" demek. Payload'un kendi Load Switch'i (OBC tarafından açılıp kapatılabilen, akım korumalı, sigortalı devresi) OLMALIDIR. Uydu Safe Mode'a girdiğinde, OBC anında Payload'un elektriğini donanımsal olarak kesebilmelidir.
* Veri arayüzünde (Örn: I2C) Pull-up dirençlerini hem OBC'de hem de Payload tarafında donanımsal olarak takmak (Double pull-up). Bu durumda direnç değeri yarıya düşer, hat çok fazla akım çeker veya sinyaller bozulur. ICD dokümanında direncin KİMİN tarafında olacağı kesin bir dille yazılmalıdır.
