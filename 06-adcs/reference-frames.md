# Referans Sistemleri (Reference Frames) ve Matematik

## 1. Amaç
Uydunun yönünü (Attitude) tanımlarken, uzayda "Aşağısı neresi? Sağa dönmek ne demek?" gibi görece kavramları, üzerinde uzlaşılmış kesin matematiksel koordinat sistemlerine (X, Y, Z eksenleri) oturtmak.

## 2. Neden Koordinat Sistemlerine İhtiyaç Var?
Uzayda "Kuzey", "Aşağı" veya "İleri" yoktur. 
Eğer uydunuzdaki yazılım "Kamerayı 10 derece sağa döndür" derse, "Neye göre sağa?" sorusu ortaya çıkar. Uydunun kamerası (X ekseni) zaten Dünya'ya bakıyor olabilir veya Güneşe bakıyor olabilir. Yönelim belirlemek, uydunun kendi koordinat sisteminin, dünyanın (veya evrenin) sabit bir koordinat sistemine göre aralarındaki **Dönüşüm Matrisini (Rotation Matrix / Quaternion)** bulma sanatıdır.

## 3. Temel Referans Sistemleri

### A. Body Frame (Gövde Referans Sistemi)
Uydunun "Kendisine" yapışık olan koordinat sistemidir. Uydu takla atsa bile bu eksenler uyduyla beraber döner.
* Genellikle uydunun geometrik merkezi (Center of Gravity) Orijin (0,0,0) kabul edilir.
* **X ekseni:** Genellikle uydunun ana kamerasının (Payload) baktığı yöndür (Roll ekseni).
* **Y ekseni:** Genellikle Güneş panellerinin bağlandığı yöndür (Pitch ekseni).
* **Z ekseni:** Üçüncü eksendir (Yaw ekseni).
Sensörler (Jiroskop) uydunun ne kadar hızlı döndüğünü her zaman bu "Body Frame" cinsinden ölçer (Örn: $W_x, W_y, W_z$).

### B. ECI (Earth-Centered Inertial) - Sabit Referans
* Orijin noktasında Dünya'nın merkezi vardır. Ancak **Dünya ile birlikte dönmez!**
* Eksenleri uzaydaki uzak yıldızlara (Vernal Equinox) kilitlenmiştir (Evrene göre sabittir).
* Yörünge fiziği (Kepler yasaları), uydu hareketleri ve Güneşin/Yıldızların konumları **daima ECI** sisteminde hesaplanır. (Newton yasaları sadece eylemsiz - Inertial sistemlerde çalışır).

### C. ECEF (Earth-Centered, Earth-Fixed) - Dönen Referans
* Orijin noktasında Dünya'nın merkezi vardır ama **Dünya ile birlikte (Kendi etrafında) döner**.
* X ekseni her zaman Ekvator ile Greenwich Meridyeni'nin kesişimine bakar. Z ekseni her zaman Kuzey Kutbundadır.
* Yeryüzündeki bir yer istasyonunun yerini (Enlem, Boylam) veya uydunun tam altında kalan şehri hesaplamak için kullanılır.

### D. LVLH / Nadir-Pointing (Local Vertical Local Horizontal)
* Orijin uydunun ağırlık merkezindedir ama uydunun gövdesine yapışık değildir (Uydu içinde serbestçe dönebilir).
* **Z ekseni:** Her zaman tam olarak Dünya'nın merkezine bakar (Nadir / Aşağı).
* **X ekseni:** Uydunun yörüngedeki gidiş yönüne bakar (Velocity vector).
* Eğer uydunuz "Ben her zaman dünyaya bakmak istiyorum" diyorsa, ADCS'nin amacı Uydunun Body Frame'ini, LVLH frame'i ile tam olarak **üst üste çakıştırmaktır** (Hata açısı = 0).

## 4. Yönelim (Attitude) Gösterimi
Body frame ile ECI frame (veya LVLH) arasındaki açısal farkı (Uydunun nasıl durduğunu) matematikte ifade etmenin yolları:

1. **Euler Açıları (Roll, Pitch, Yaw):** İnsan beyninin en kolay anladığı sistemdir (Uçağın burnunu 10 derece kaldır). Ancak matematikte **Gimbal Lock (Kilitlenme)** adı verilen ölümcül bir sorunu vardır (Pitch 90 derece olduğunda denklemler çöker ve sonsuza gider - Singularity). Uçuş yazılımının merkezinde ASLA kullanılmaz.
2. **Yön Kosinüs Matrisi (DCM - 3x3 Matrix):** Matris çarpımları ile çok hızlı vektör dönüşümleri sağlar. Bir $V_{ECI}$ vektörünü, uydunun kendi eksenine ($V_{Body}$) dönüştürmek için $C_b^i$ matrisi ile çarpılır:
   $$V_{Body} = C_b^i \cdot V_{ECI}$$
   DCM'nin dezavantajı 9 farklı değişkeni hafızada tutma zorunluluğudur.
3. **Kuaterniyonlar (Quaternions - 4 Boyutlu Vektör):** $q = [q_0, q_1, q_2, q_3]$. Bütün modern uydu uçuş yazılımları (ve 3D oyun motorları) uydunun uzaydaki duruşunu Kuaterniyon matematiği ile ifade eder. Gimbal Lock sorunu yoktur, çok hızlı (Trigonometrik hesap içermeden) hesaplanır. Anlaması zordur ama hatasızdır.

## 5. Sık Yapılan Hatalar
* "Sensör datasheette +X eksenini burası vermiş, o yüzden uydunun X ekseni burasıdır" deyip, tüm yazılımı sensöre göre yazmak. (Farklı sensörlerin eksenleri farklıdır, önce hepsi bir matrisle uydunun ana Body Frame'ine (Orthogonalization) hizalanmalıdır).
* Matematik denklemlerinde ECI (Sabit) hızlar ile ECEF (Dönen) hızları birbirine karıştırmak. (Bu hata yüzünden Mars görevleri kaybedilmiştir).
