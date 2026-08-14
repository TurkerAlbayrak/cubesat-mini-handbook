# Güneş Panelleri (Solar Panels)

## 1. Amaç
Uydunun uzaydaki tek enerji kaynağı olan güneş panellerinin nasıl seçileceğini, dizileceğini ve verimliliklerini etkileyen faktörleri açıklamak.

## 2. Nedir?
Güneş panelleri, güneşten gelen fotonları fotovoltaik etki (Photovoltaic Effect) ile doğru akıma (DC) dönüştüren bileşenlerdir. Uydularda tüketici elektroniğinde (ev çatıları vs.) kullanılan silikon hücreler yerine çok daha yüksek verimli olan **Multi-junction (Çok Eklemli)** GaAs (Galyum Arsenit) hücreler kullanılır.

## 3. Uzay Tipi Güneş Hücreleri (Space-grade Solar Cells)
CubeSat'larda standart olarak AzurSpace veya Spectrolab gibi üreticilerin %28 ila %32 verimliliğe sahip 3J (Triple-Junction) GaAs hücreleri kullanılır.

### Özellikleri
* **Yüksek Verim:** Sınırlı alandan maksimum güç (yaklaşık 1 Watt / hücre).
* **Radyasyon Dayanımı (Radiation Hardness):** Uzay radyasyonuna karşı daha dirençlidirler. Üzerlerinde radyasyonu engellemek için ince bir cam katman (Coverglass) bulunur.
* **Kırılganlık:** Çok kırılgandırlar, montaj ve titreşim testleri sırasında dikkat gerektirirler.

## 4. Dizilim ve Hücre Bağlantıları (Strings)
Bir güneş hücresi tipik olarak ~2.3V - 2.4V (Vmp) gerilim üretir.
CubeSat EPS sistemleri (bataryaları şarj edebilmek için) genellikle 5V ile 8.4V arası girişe ihtiyaç duyar. Bu nedenle güneş hücreleri **Seri (Series)** bağlanır.

Örneğin, 3U bir CubeSat'ın uzun yüzeyine 7 adet hücre sığar.
* Eğer 2 hücre seri bağlanırsa (1 String): $2.4V \times 2 = 4.8V$. (Batarya voltajı yüksekse bu gerilimi regülatörle "Boost" yapmak gerekir).
* Bu "String"ler daha sonra akımı artırmak için kendi aralarında **Paralel (Parallel)** bağlanabilir.

**Dolgulanma Faktörü (Fill Factor - FF) Formülü:**
Güneş hücresinin kalitesini gösteren temel metriktir. Kısa devre akımı ($I_{sc}$) ve Açık devre voltajı ($V_{oc}$) ile maksimum güç noktası değerleri ($I_{mp}, V_{mp}$) arasındaki orandır:
$$ FF = \frac{I_{mp} \times V_{mp}}{I_{sc} \times V_{oc}} $$
Uzay tipi GaAs hücrelerde bu oran %80-85 ($0.85$) civarındadır. Hücre bozuldukça veya ısındıkça FF değeri düşer.

## 5. Çevresel Etkiler ve Degradation (Performans Kaybı)
Güneş panellerinin gücü zamanla düşer:
* **Sıcaklık Etkisi:** Hücreler ısındıkça verimlilikleri (özellikle voltajları) **düşer**. ($-2 mV/^\circ C$). Panel 80°C'ye çıktığında beklediğiniz gücü alamazsınız.
* **Radyasyon Degradasyonu:** EOL (End of Life) hesabında panelin her yıl radyasyondan ötürü ortalama %2-3 verim kaybedeceği hesaba katılmalıdır.
* **Albedo:** Uydunun Dünya'dan yansıyan ışıktan (Albedo) kazandığı ek güç. Bazen faydalıdır, bazen termal olarak paneli gereksiz ısıtır.

## 6. Sık Yapılan Hatalar
* **Gölgeleme (Shadowing):** Eğer anten uydunun paneli üzerine gölge düşürüyorsa, seri bağlı o hücrenin akımı sıfıra düşer ve **tüm string (dizi)** kapanır. Bypass diyotları (Bypass diodes) unutulursa gölge tüm yüzeyin gücünü keser.
* **Coverglass Kırılması:** Montaj sırasında hücrelerin üzerine eldivensiz dokunmak veya esnek olmayan yapıştırıcı kullanıp termal döngü (Thermal Cycling) sırasında hücreyi çatlatmak.

## 7. Kaynaklar
* AzurSpace 3G30A Datasheet
* Spacecraft Systems Engineering (Fortescue)
