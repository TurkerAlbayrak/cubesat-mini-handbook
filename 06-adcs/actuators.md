# ADCS Eyleyicileri (Actuators - Yönelim Kontrol)

## 1. Amaç
Sensörler ve kontrol algoritmaları tarafından hesaplanan "Dönüş Miktarını" (Torku), fiziksel donanımlar aracılığıyla uzay boşluğunda uydunun gövdesine uygulamak.

## 2. Nedir?
Uzayda hava olmadığı için uçaklardaki gibi kanatçıklarla manevra yapamazsınız. Bir roketi (veya uyduyu) döndürmek için ya kütle fırlatmalısınız (İtici gaz) ya da eylemsizlik/manyetik alan yasalarından faydalanmalısınız. Eyleyiciler, uydunun "Kaslarıdır".

## 3. Temel Aktif Eyleyiciler (Actuators)

### A. Manyetik Tork Çubukları (Magnetorquers)
* **Nasıl Çalışır:** Üzerinden akım geçen bir tel bobinidir. Akım verildiğinde bir elektromıknatıs gibi davranır ve uydunun içinde yapay bir manyetik alan (Dipol Moment) oluşturur. Uydunun bu manyetik alanı, Dünyanın devasa manyetik alanı ile etkileşime girerek bir döndürme kuvveti (Tork) oluşturur. (Tıpkı iki mıknatısın birbirini itip çekmesi gibi).
* **Kullanımı:** CubeSat'larda X, Y, Z eksenlerine (genellikle güneş panellerinin içine kazınmış bobinler olarak) konur. Roketten çıkıldığındaki o deli gibi dönme hareketini (Tumble) yavaşlatmak (Detumbling) için ve uydunun yavaş manevralarında kullanılır.
* **Avantaj/Dezavantaj:** Çok hafif ve ucuzdur, aşınan parçası yoktur. Ancak sadece Dünyanın manyetik alanına dik eksenlerde tork üretebilir. Ve çok YAVAŞTIR (Uyduyu 90 derece döndürmek dakikalar alabilir).

### B. Tepki Tekerlekleri (Reaction Wheels - RW)
* **Nasıl Çalışır:** Momentumun Korunumu Yasası (Newton'un 3. Etki-Tepki yasası). Uydunun içinde elektrik motoruna bağlı ağır bir disk (volan) vardır. Motor diski aniden sağa doğru hızlandırdığında, uydu da tepki olarak sola doğru döner.
* **Kullanımı:** X, Y, Z eksenlerinde konumlandırılmış (Bazen yedekli olması için piramit şeklinde 4 adet) tekerlek setidir. Hassas hedefleme (Örn: Kamerayı Dünya'ya sabitlemek - Nadir Pointing) ve hızlı manevra yapmak (Slew) için ZORUNLUDUR.
* **Avantaj/Dezavantaj:** Çok hızlı ve hassastır. Ancak mekanik (sürtünen) parça içerdiği için ömrü sınırlıdır, titreşim yaratır (Kamerayı bozabilir) ve pahalıdır.

#### Tekerlek Doygunluğu (Wheel Saturation & Desaturation)
Tepki tekerleği sürekli aynı yöne çevrilerek uydudaki dış bozucuları (Örn: Güneş radyasyon basıncı, aerodinamik sürtünme) dengeliyorsa, tekerleğin hızı giderek artar (Örn: 5000 RPM, 6000 RPM...). Motorun maksimum hızına ulaştığında tekerlek "Doygunluğa (Saturation)" ulaşır ve artık uydunuzu kontrol edemezsiniz.
**Çözüm (Desaturation):** ADCS yazılımı, tekerleği yavaşlatmak için ters yönde döner, bu sırada uydu yanlış yöne sapmasın diye Manyetik Tork çubuklarını çalıştırarak (Manyetik alanı kullanarak) o kuvveti dengeler (Momentum Dumping).

### C. İticiler (Thrusters - İtme Sistemleri)
* **Nasıl Çalışır:** Basınçlı gaz (Soğuk Gaz) veya kimyasal/elektrikli iticiler uzaya kütle fırlatarak tepki (Tork) üretir.
* **Kullanımı:** Yörünge değiştirmek (Delta-V) ve çok hızlı manevralar yapmak için kullanılır. CubeSat'larda regülasyonlar (Patlama riski) ve hacim kısıtından dolayı nadiren kullanılır.

## 4. Pasif Eyleyiciler
Elektrik kullanmadan uyduyu dengeleyen sistemlerdir (CubeSat'larda genellikle aktif olanlar tercih edilse de düşük bütçeli görevlerde kullanılır).
* **Gravity Gradient Boom:** Uydudan dışarıya metrelerce uzunlukta bir çubuk (Ucunda ağırlıkla) uzatılır. Dünyanın yerçekimi, yere yakın olan uca daha fazla çekim uyguladığı için uydu her zaman çubuk aşağı (veya yukarı) bakacak şekilde dik durmaya zorlanır. (Çok eski ve ucuz bir yöntemdir).
* **Permanent Magnets (Kalıcı Mıknatıs):** Uydunun içine pusula gibi güçlü bir mıknatıs konur. Uydu her zaman Dünyanın manyetik kutuplarına doğru hizalanır.

## 5. Sık Yapılan Hatalar
* **Reaction Wheel Titreşimi (Jitter):** Motorların dönmesinden kaynaklanan yüksek frekanslı mikro-titreşimlerin kameranın fotoğrafını bulanıklaştırması. (Çözüm: Tekerlekleri mekanik titreşim sönümleyici yataklara monte etmek).
* Uydunun atalet momentini (Moment of Inertia) mekanikçilerden yanlış almak ve kontrolcüye o değeri girmek. Uydu çok daha ağır dönüyorsa, motorlar verilen hedefe asla ulaşamaz.
