# Titreşim ve Şok (Vibration & Shock)

## 1. Amaç
Uydunun, fırlatıcı (Roket) motorlarının ateşlenmesi, ses duvarının aşılması (Max-Q) ve kademe ayrılmaları sırasında maruz kalacağı mekanik zorlanmalara karşı dayanıklı olmasını sağlamak.

## 2. Nedir?
Uzay uçuşunun en şiddetli kısmı fırlatmanın ilk 10 dakikasıdır. Uydunuz hiçbir zaman roketin içindeki bu devasa enerjiden yalıtılamaz. Mekanik tasarım, bu titreşimleri uydunun içindeki hassas elektronik ve optik sistemlere en az hasarla iletecek (Sönümleyecek - Damping) şekilde yapılmalıdır.

## 3. Fırlatma Çevresi Yükleri (Launch Environment)

Uydular temel olarak üç tip mekanik yüke maruz kalır:

### A. Statik (Quasi-Static) Yükler
Roket ivmelenirken uydunun üzerine binen sabit "G" kuvvetidir (Örn: 8-10 G). Uydunun ağırlığı anlık olarak 10 katına çıkar. Bu, genellikle uydunun yapısını (Şasi) bükmeye veya vidaları kesmeye çalışan yüktür.

### B. Sinüzoidal ve Rastgele Titreşim (Sine & Random Vibration)
* **Sine Vibration:** Motorun dönüşünden ve roketin yapısından kaynaklanan, belirli düşük frekanslı sarsıntılardır.
* **Random Vibration:** Motorun egzoz gazının havayı yırtmasıyla oluşan devasa akustik (ses) enerjisidir. Bütün frekanslarda (20 Hz - 2000 Hz) aynı anda uydunuza çarpan korkunç bir gürültüdür (Uçağın yanındayken göğsünüzün titremesinin bin katı). PCB'ler (Kartlar) en çok Random Vibration sırasında kırılır veya lehimleri atar.

**Matematiksel Hesaplama: Miles Denklemi**
Random Vibration'ın (Rastgele Titreşim) bir karta binen maksimum statik eşdeğer yükünü ($G_{rms}$) kabaca tahmin etmek için Miles Denklemi kullanılır:
$$G_{rms} \approx \sqrt{\frac{\pi}{2} \cdot f_n \cdot Q \cdot PSD}$$
* $f_n$: Parçanın (Örn: PCB'nin) doğal rezonans frekansı (Hz)
* $Q$: Sönümleme kalitesi (Genellikle PCB'ler için 10-20 arası alınır)
* $PSD$: O frekanstaki titreşim enerjisi ($g^2/Hz$ cinsinden, rokete aittir)
Eğer uydunuzun PCB'si çok esnekse ($f_n$ düşük) ancak titreşim genliği yüksekse, üzerine devasa "G" kuvvetleri biner. $G_{rms}$'in $3\sigma$ (3 Sigma) değeri alınarak o parçanın kopup kopmayacağı FEA programında hesaplanır.

### C. Şok (Shock) Yükleri
Roketin katı yakıt iticileri (Booster) ayrılırken veya roketin kafası (Fairing) patlayıcı cıvatalarla açılırken oluşan milisaniyelik ama devasa (1000 - 3000 G) çekiç darbeleridir. Seramik işlemcileri, kamera lenslerini ve kristal osilatörleri çatlatan ana unsurdur.

## 4. Mekanik Tasarımda Rezonans (Doğal Frekans)
Her cismin titreşmeyi "Sevdiği" bir Doğal Frekansı (Eigenfrequency / Natural Frequency) vardır.
Eğer roket uydunuzu sallarken, roketin titreşim frekansı ile uydunuzun (veya içindeki bir PCB'nin) doğal frekansı aynı hizaya gelirse **Rezonans** oluşur. Titreşim genliği saniyeler içinde 10-20 katına çıkar ve o parça patlar.

* **Fırlatıcı Kuralı:** Roket şirketleri, uydunuzun **ilk doğal frekansının genellikle 90 Hz veya 100 Hz'in üzerinde** olmasını şart koşar. Yani uydunuz (ve PCB'leriniz) oldukça "Rijit" (Sert/Esnemez) olmalıdır.

## 5. Test Doğrulaması (Shaker Testing)
Mekanik tasarımcı önce bilgisayarda (ANSYS, Nastran vb.) Sonlu Elemanlar Analizi (FEA) yapar. Ancak bu yetmez. Uydu üretildikten sonra (veya sadece şasisi üretilip içi sahte ağırlıklarla - Dummy Mass - doldurularak) devasa bir sarsıcı masaya (Shaker) bağlanır.
Fırlatıcının (Örn: SpaceX Falcon 9) sağladığı titreşim profili (PSD - Power Spectral Density) tabloya yüklenir ve uydu her eksende (X, Y, Z) ortalama 2-3 dakika sarsılır. Testten sonra uydunun açılıp çalışması şarttır.

## 6. Sık Yapılan Hatalar
* İnce ve uzun (örn: 3U CubeSat) tasarımlarda, PCB'leri ortadan desteklememek (Sadece köşelerden 4 vidayla tutturmak). Bu durumda PCB, Random Vibration sırasında trampolin gibi zıplar (Rezonansa girer) ve ortasındaki ağır işlemcinin lehim topları (BGA) kırılır.
* Kabloları (Harness) serbest bırakmak. Havada sallanan bir kablo, titreşimle birlikte konnektöre asılır ve konnektörü PCB'den söker (Kablolar mutlaka şasiye veya PCB'ye uygun noktalardan bağlanmalı/ziplenmelidir).
