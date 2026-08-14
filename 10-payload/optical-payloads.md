# Optik Görev Yükleri (Optical Payloads)

## 1. Amaç
Dünyanın veya uzaydaki başka nesnelerin görüntülerini yakalamak için kullanılan Kamera (İmager) ve Sensör (Teleskop) sistemlerinin uzay ortamındaki tasarım kriterlerini belirlemek.

## 2. Optik Parametreler (Neyi, ne kadar iyi göreceğiz?)

Yeryüzünü fotoğraflayan bir uydu kamerasının en önemli parametreleri şunlardır:

### A. GSD (Ground Sample Distance - Yer Örnekleme Mesafesi)
Kameranın çektiği fotoğraftaki 1 pikselin yeryüzünde kaç metreye (veya santimetreye) denk geldiğini gösterir.
* *Örnek:* GSD = 5 metre ise, bir piksel 5x5 metrelik bir alanı kapsar. 5 metreden küçük bir arabayı bu fotoğrafta "Görüntü" olarak seçemezsiniz.

**GSD Hesaplama Formülü:**
$$ GSD = \frac{p \times H}{f} $$
* $p$: Piksel Boyutu (Sensör üzerindeki bir pikselin genişliği, Örn: $5.5\ \mu m$)
* $H$: Uydunun Yüksekliği / Orbit Altitude (Örn: $500\ km = 500,000\ m$)
* $f$: Odak Uzaklığı / Focal Length (Örn: $90\ mm = 0.09\ m$)
*(Not: Tüm birimler metre cinsinden denkleme konmalıdır.)*

* CubeSat'larda GSD genellikle 3 metre ile 30 metre arasında değişir. GSD'yi küçültmek (çözünürlüğü artırmak) için odak uzaklığını ($f$) çok artırmak gerekir, bu da lensi devasa yapar ve 1U CubeSat'a sığmaz.

### B. Swath Width (Tarama Genişliği)
Uydunun bir fotoğraf çektiğinde yeryüzünde ne kadarlık bir alanı (Genişliği) fotoğrafladığıdır. (Örn: 50 km x 50 km'lik bir kare).

### C. SNR (Signal-to-Noise Ratio)
Özellikle düşük ışıkta (Alacakaranlıkta veya gece) sensörün ne kadar net fotoğraf çektiğini gösterir. Sensörün piksel boyutu ne kadar büyükse o kadar çok foton toplar, SNR o kadar iyi olur.

## 3. Uzay Kamerasının Bileşenleri

1. **Optik (Lens / Teleskop Sistemi):**
   * Cam mercekler radyasyona (Özellikle Gamma ışınlarına) maruz kaldığında zamanla kararır (Browning). Bu yüzden uzay kameralarında özel "Radiation-hardened" (Radyasyona dayanıklı, Seryum katkılı) camlar veya tamamen Aynalı Teleskop sistemleri (Cassegrain) kullanılır.
   * Lens sistemindeki metal yatak (Housing) ısıl olarak çok kararlı (Örn: Titanyum veya Invar) olmalıdır ki, lensler soğukta kayıp odağı (Focus) bozmasın.

2. **Görüntü Sensörü (CMOS / CCD):**
   * Işığı elektriğe çeviren çiptir. Uzayda CMOS sensörler, düşük güç tüketimleri nedeniyle daha yaygındır.

3. **Veri İşleme (ISP - Image Signal Processor):**
   * Sensörden gelen ham veriyi (RAW) alıp, renkleri düzeltip, JPEG veya özel formata (Örn: JPEG2000, CCSDS-122.0) sıkıştıran donanımdır. 

## 4. Görüntüleme Teknikleri
* **Frame (Kare Görüntüleme):** Standart fotoğraf makinesi gibi "Şipşak" tek bir kare çeker.
* **Push-Broom (Süpürge):** Sensör kare değil, tek satırlık (1x4000 piksel) ince bir çubuk gibidir. Uydu yörüngede saniyede 7.5 km hızla uçarken, yeryüzünü tarayıcı (Scanner) gibi satır satır süpürerek (birleştirerek) devasa fotoğraflar oluşturur. Ticari gözlem uydularının fiili standardıdır. ADCS sisteminin "Sıfır Titreşim" ile mükemmel düz uçmasını gerektirir.

## 5. Sık Yapılan Hatalar
* "Piyasadan ucuz bir DSLR lensi alıp uydunun içine koyalım." Lensi birleştiren yapıştırıcılar uzay vakumunda buharlaşıp (Outgassing) kendi camını buğulandırır. İçindeki hareketli (Auto-focus) mekanizmaların gresi donar.
* Kameranın veri hızını hafife almak. Saniyede 30 kare (FPS) 4K görüntü çeken bir sensör, saniyede yüzlerce Megabayt veri üretir. OBC'nizin veri yolu (Örn: SPI 10 MHz) bu veriyi alacak kadar hızlı değilse, kamera kullanılamaz hale gelir.
