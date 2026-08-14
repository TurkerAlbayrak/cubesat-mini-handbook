# Yönelim Belirleme ve Kontrol Sistemi (ADCS - Attitude Determination and Control System)

## 1. Amaç
Uydunun uzaydaki "Duruşunu / Yönünü" (Attitude) hassas bir şekilde ölçmek (Determination) ve istenen yeni bir yöne doğru (Örn: Kamerayı Dünya'ya, Anteni Yer İstasyonuna, Panelleri Güneş'e) döndürerek orada sabit kalmasını (Control) sağlamak.

## 2. Nedir?
Uzayda sürtünme olmadığı için (çok az olduğu için), roketten ayrılan bir uydu (veya uydunun içindeki ufak bir motorun titreşimi bile) uydunun yavaşça dönmesine (Tumble) neden olur. ADCS uydunun hem iç kulağıdır (dengesini anlar) hem de kas sistemidir (Dengeler). 

## 3. Neden Önemlidir?
* **Güç:** Eğer uydunun güneş panelleri Güneş'e dönük değilse, batarya şarj olmaz, uydu ölür (Sun Pointing).
* **Görev:** Eğer kameranız Dünya yerine karanlık uzaya (veya Güneşe) bakıyorsa, uydunuzun ana görevi (Payload) başarısız olur. ADCS, hedefe (Target) kilitlenmeyi sağlar (Nadir Pointing).
* **Haberleşme:** Yüksek kazançlı (Yönlü) antenler tam olarak yer istasyonunu (Ground Station) hedeflemelidir, aksi takdirde sinyal alınamaz.

## 4. Temel Kavramlar ve İlgili Dokümanlar
* **Matematik ve Uzay Geometrisi:**
  - [Referans Sistemleri ve Uzay Matematiği (Reference Frames)](reference-frames.md)
* **Yönelim Belirleme (Sensörler - Gözler):**
  - [Sensörler (Sensors)](sensors.md)
* **Yönelim Kontrol (Eyleyiciler - Kaslar):**
  - [Eyleyiciler (Actuators)](actuators.md)
* **Algoritmalar (Beyin):**
  - [Kontrol Algoritmaları (Control Algorithms)](control-algorithms.md)
* **İlk Uyanış:**
  - [Takla Sönümleme (Detumbling)](detumbling.md)

## 5. CubeSat'larda ADCS Mimarisi
Eski uydularda ADCS sadece ana uçu bilgisayarının (OBC) bir fonksiyonu iken, günümüzde CubeSat'larda ADCS **kendi işlemcisi (MCU'su), kendi sensörleri ve kendi algoritması olan bağımsız bir Modül (Sub-System)** olarak satın alınmakta veya tasarlanmaktadır. 
OBC sadece "Beni güneşe döndür" diye komut atar, ADCS işi kendisi yapar.

## 6. Sık Yapılan Hatalar
* **Kablolama Hatası (Polarity):** Tork bobinlerinin (Magnetorquer) + ve - kablolarını ters bağlamak. Yazılım uyduyu sağa döndürmek için komut atar, donanım sola döner, yazılım hatayı düzeltmek için daha çok güç verir, uydu sonunda hızla dönerek (Spin) kendini parçalayacak hıza ulaşır. (Polarite testleri laboratuvarda Helmholtz Kafesi'nde mutlaka yapılmalıdır).
* Sensör verilerini filtrelemeden (Örn: Kalman Filtresi kullanmadan) doğrudan PID kontrolcüye vermek. Sensördeki anlık bir gürültü uydunun şiddetli bir sarsıntı yapmasına neden olur.
