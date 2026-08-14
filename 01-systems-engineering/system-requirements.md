# Sistem ve Alt Sistem Gereksinimleri

## 1. Amaç
Görev gereksinimlerini (Mission Requirements) alıp, uydunun donanımsal ve yazılımsal olarak nasıl şekilleneceğini tanımlayan, test edilebilir sistem düzeyindeki kurallara dönüştürmek.

## 2. Nedir?
Sistem gereksinimleri (SysREQ), görevin uydunun bütünü tarafından nasıl yerine getirileceğini belirtir. Alt sistem gereksinimleri (SubREQ) ise bu sistemin parçalarının (EPS, OBC, ADCS vb.) bu hedef için neleri yapması gerektiğini detaylandırır.

## 3. Sistem Gereksinimleri Örnekleri
Diyelim ki Görev Gereksinimi: *MIS-REQ-002: Çekilen görüntülerin yerdeki çözünürlüğü en az 10 metre olmalıdır.*

Bu hedefe ulaşmak için yörünge 500 km olarak seçilmiş olsun (Mission Analysis). Bu durumda Sistem Gereksinimleri (SysREQ) şunlar olabilir:
* **SYS-REQ-101:** Sistem, 500 km yörünge irtifasında çalışabilmelidir.
* **SYS-REQ-102:** Sistem kütlesi 3U CubeSat standardına uygun olarak maksimum 4.0 kg olmalıdır.
* **SYS-REQ-103:** Sistem, saniyede en az 1 Mbps veri indirme hızı (downlink) sağlamalıdır.

## 4. Alt Sistem Gereksinimleri (SubREQ)
SYS-REQ-103 (1 Mbps downlink) gereksinimini ele alalım. Sistem bunu tek başına yapamaz; haberleşme (COMMS), güç (EPS) ve bilgisayar (OBC) alt sistemlerine iş düşer:

* **COMMS-REQ-010:** Haberleşme sistemi, S-Band frekansında çalışarak 1 Mbps RF veri aktarım hızını desteklemelidir.
* **EPS-REQ-025:** Güç sistemi, haberleşme sistemine veri aktarımı sırasında 15 Watt anlık (peak) güç sağlayabilmelidir.
* **OBC-REQ-040:** Uçuş yazılımı, payload verilerini haberleşme modülüne SPI arayüzü üzerinden aktarabilmelidir.

Görüldüğü gibi, bir Görev Gereksinimi parçalanarak (Decomposition) alt sistemlerin yapması gereken elektronik ve yazılım fonksiyonlarına dönüştürülmüştür.

## 5. Kısıtlamalar (Constraints)
Alt sistemlerin uyması gereken kısıtlamalar da gereksinim olarak yazılır:
* **MECH-REQ-015:** EPS kartının kalınlığı 1.6 mm FR4 olmalıdır.
* **FSW-REQ-005:** Uçuş yazılımı (Flight Software) FreeRTOS işletim sistemi üzerinde çalışmalıdır.

## 6. Sık Yapılan Hatalar
* **Alt sistemlerin kendi başına karar alması:** Örneğin EPS tasarımcısının "Ben bataryayı 10Wh yapayım" demesi. Batarya kapasitesi, Güç Bütçesi (Power Budget) analizi sonucunda sistem mühendisi tarafından **EPS-REQ-XXX** olarak EPS tasarımcısına atanmalıdır.
* Gereksinimlerin çelişmesi (Örn: MECH kütleyi 1 kg ile kısıtlarken, EPS tek başına 800 gr batarya talep ediyorsa, sistem mühendisi Trade Study (Ticaret Çalışması) yapmalıdır).
