# ADCS Sensörleri (Yönelim Belirleme)

## 1. Amaç
Uydunun uzaydaki "Duruşunu" (Attitude) ve "Dönüş Hızını" (Angular Rate) hesaplayabilmek için dış dünyadan (Güneş, Yıldızlar, Dünyanın manyetik alanı) alınan fiziksel verileri kullanmak.

## 2. Nedir?
Sensörler ADCS'nin gözleridir. Uydunun nerede ve hangi yöne baktığını bilmeden (Determination), onu istediğiniz yöne çeviremezsiniz (Control). İyi bir ADCS tasarımı, birden fazla sensörün verisini birleştirerek (Sensor Fusion) gerçeğe en yakın duruşu hesaplamaktır.

## 3. Temel ADCS Sensörleri

### A. Güneş Sensörleri (Sun Sensors)
* **Görevi:** Güneşin uydunun hangi yüzeyinde olduğunu ve kaç derecelik açıyla geldiğini bulmak.
* **Coarse (Kaba) Güneş Sensörü:** Basit fotodiyotlardır. Işığın şiddetine (Güneşin geliş açısına) orantılı olarak akım ($I$) üretirler.
  > **Formül (Kosinüs Yasası):**
  > $$I(\theta) = I_{max} \cdot \cos(\theta)$$
  > $\theta$: Güneş ışınının sensör yüzeyine geliş açısı. 
  > Uydunun 6 yüzeyine yerleştirilen fotodiyotların akım değerleri birleştirilerek Güneş Vektörü ($\vec{S}$) hesaplanır. Uydunun bataryası bitmek üzereyse (Safe Mode), hemen panelleri güneşe dönmek için bu ucuz sensörler kullanılır.
* **Fine (Hassas) Güneş Sensörü:** Üzerinde ufak bir pencere ve arkasında pikseller (CMOS) olan karmaşık bir cihazdır. Güneşin uydunun neresinde olduğunu çok yüksek hassasiyetle (0.1 derece) bulur.

### B. Manyetometre (Magnetometer)
* **Görevi:** Dünyanın manyetik alan vektörünün yönünü (ve şiddetini) ölçmek. Cep telefonunuzdaki pusula ile aynı mantıkta çalışır (Ancak Kuzeyi değil, 3 boyutlu uzayda dünyanın manyetik akısını gösterir).
* **Kullanımı:** Uydu yörüngede nerede olduğunu (GPS veya TLE ile) biliyorsa, yerdeki bilgisayarların ürettiği IGRF (Dünya Manyetik Alan Modeli) haritası ile elindeki Manyetometre okumasını karşılaştırarak yönünü bulabilir.
* **Zafiyet:** Uydunun içindeki mıknatıslardan, akım geçen kablolardan ve tork bobinlerinden çok etkilenir. Gürültülü bir sensördür. Hassasiyeti ortalama 1-2 derecedir.

### C. Jiroskop (Gyroscope - MEMS)
* **Görevi:** Uydunun kendi etrafındaki dönüş hızını (Açısal hız - Derece/Saniye - $W_x, W_y, W_z$) ölçer. 
* **Önemi:** Güneş sensörü uydunun "Nereye" baktığını söyler, Jiroskop uydunun oraya doğru "Ne kadar hızlı döndüğünü" (Takla atıp atmadığını) söyler. Detumbling (Takla sönümleme) için hayati sensördür.
* **Zafiyet:** Bias (Sapma). Sensör hiçbir şey yapmadan dursa bile zamanla içinde ufak hatalar biriktirir ve dönüş yönünüzü yanlış hesaplamaya başlar. Başka sensörlerle sürekli kalibre edilmesi gerekir.

### D. Yıldız İzler (Star Tracker)
* **Görevi:** Bir kamerayla uzayın fotoğrafını çeker, fotoğraftaki yıldız dizilimlerini (Constellations) içindeki yıldız haritası veritabanıyla (Star Catalog) eşleştirir ve uydunun uzaydaki duruşunu MÜKEMMEL bir hassasiyetle (0.01 derece veya Arcsecond) hesaplar.
* **Önemi:** Optik (Kamera) görevleri yapan ve hassas hedefleme (Pointing) gereken tüm uydularda bulunması zorunludur.
* **Zafiyet:** Çok pahalıdır. Ayrıca güneşe veya yansıtıcı bir cisme bakarsa "Kör" olur ve çalışmayı durdurur.

## 4. Sensör Füzyonu (Sensor Fusion)
Hiçbir sensör tek başına mükemmel değildir. Güneş sensörü uydunuz gölgedeyken (Eclipse) çalışmaz. Manyetometre gürültülüdür. Jiroskop zamanla sapar. 
* Yazılım (ADCS Algoritması) tüm bu sensörlerden gelen verileri **Kalman Filtresi (EKF)** gibi algoritmalarla harmanlar.
* Jiroskopun anlık hız ölçümü ile Güneş/Manyetometre/Yıldız izlerin vektör ölçümlerini birleştirip (Güvenilirlik oranlarına göre ağırlıklandırıp) "Uydunun Gerçek Duruşunu (True Attitude Quaternion)" tek bir sonuç olarak hesaplar.

## 5. Sık Yapılan Hatalar
* Manyetometreyi uydunun tam içine, çok yüksek akım çeken (Manyetik alan yaratan) EPS kartının yanına yerleştirmek. (Pusulanın yanına mıknatıs koymak gibidir, sensör çöp olur). Manyetometreler genelde güneş panellerinin uç kısımlarına (veya uzatılan bir Boom çubuğuna) konur.
* Güneş sensörlerinin önüne (Görüş alanına - FOV) anten veya açılır panelin denk gelmesi (Gölgeleme/Körleşme).
