# Yapısal Mimari (Structure)

## 1. Amaç
Uydunun PCB'lerini (Elektronik kartları), bataryasını, görev yükünü ve güneş panellerini fırlatma esnasında güvenle tutacak optimum "Şasi" tasarımını belirlemek.

## 2. Nedir?
Uydunun yapısı (Structure), evimizin taşıyıcı kolonları gibidir. Tüm yükler bu yapı üzerinden rokete (Deployer'a) aktarılır. Küp uydularda genellikle PCB'lerin üst üste dizildiği (Stacking) ve dışarıdan metal bir kafesle (Frame) sarıldığı mimariler kullanılır.

## 3. CubeSat Yapısal Tasarım Yaklaşımları

### A. Monoblok (Tek Parça) Gövde
* Tek bir alüminyum kütüğün CNC tezgahında içinin oyulmasıyla üretilir.
* **Avantajı:** Ek yeri (Vida/Cıvata) olmadığı için yapısal dayanımı mükemmeldir. Rezonans frekansı çok yüksektir.
* **Dezavantajı:** Üretimi çok zordur (Pahalı CNC işçiliği) ve içindeki kartlara montaj sırasında erişmek zordur (Ulaşılabilirlik - Accessibility düşüktür).

### B. Modüler (Parçalı) Şasi
* 4 adet köşe rayı ve bunları birbirine bağlayan alt/üst/yan plakalardan (Panellerden) oluşur (IKEA mobilyası gibi cıvatalarla toplanır).
* **Avantajı:** Üretimi çok kolay ve ucuzdur (Lazer kesim veya basit freze). Entegrasyon (Birleştirme) aşamasında mühendislere büyük rahatlık sağlar.
* **Dezavantajı:** Çok fazla cıvata kullanılır. Titreşim anında her bir cıvata bir "Zayıf nokta"dır ve gevşeme ihtimali vardır (Bkz: Loctite kullanımı).

## 4. Sonlu Elemanlar Analizi (FEA) ve Stres
Şasinin fırlatma esnasında roketin titreşimlerine dayanıp dayanamayacağı CAD ortamında FEA (Finite Element Analysis) ile simüle edilir. 
* **Von Mises Gerilimi (Stress):** Bir malzemenin kopup kopmayacağını belirleyen eşdeğer gerilimdir.
  $$\sigma_{v} = \sqrt{\frac{(\sigma_{xx} - \sigma_{yy})^2 + (\sigma_{yy} - \sigma_{zz})^2 + (\sigma_{zz} - \sigma_{xx})^2 + 6(\tau_{xy}^2 + \tau_{yz}^2 + \tau_{zx}^2)}{2}}$$
  Hesaplanan Von Mises stresi, seçtiğiniz alüminyumun (Örn: 7075-T6 için 503 MPa) akma (Yield) sınırını geçmemelidir. Emniyet katsayısı (Factor of Safety - FoS) genellikle $1.25$ ile $1.50$ arasında alınır.

## 5. PCB Dizilimi (Stack-up)
CubeSat içi genellikle PC/104 formatına benzer şekilde tasarlanır (Ortada 4 adet saplama (Standoff) ile üst üste binen kare kartlar).
* **Ağır Bileşenler:** Batarya ve Tepki Tekerlekleri (Reaction Wheels) uydunun geometrik merkezine mümkün olduğunca yakın yerleştirilmelidir. (Ağırlık merkezini dengelemek ve atalet momentini minimize etmek için).
* **Kablolama Boşluğu:** Şasi tasarlanırken, PCB'ler arasındaki Header (Pin) bağlantıları dışında, kenarlardan dolaşacak koaksiyel RF kabloları ve Güneş Paneli kabloları için mutlaka kanallar (Routing Space) bırakılmalıdır (Mekanikçilerin en sık unuttuğu şeydir).

## 6. Cıvata ve Bağlantı Elemanları (Fasteners)
Uzayda cıvatalar kendi kendine gevşer! Neden mi? Titreşim ve sıcak-soğuk genleşmeleri (Thermal Cycling) cıvata dişlerini zamanla gevşetir.
**Çözümler:**
1. **Helicoil Kullanımı:** Alüminyum gibi yumuşak metallere açılan vida yuvaları (Diş) kolay yalama olur. Bu yüzden alüminyum gövdeye mutlaka çelik Helicoil yaylar takılmalı, cıvatalar bu yaya sıkılmalıdır.
2. **Loctite (Threadlocker):** Tüm dış yapısal cıvatalara uçuş öncesi kırmızı/mavi Loctite (veya 3M Scotch-Weld epoksi) sürülmelidir (Outgassing onayı olan uzay tipi yapıştırıcılar kullanılmalıdır).
3. **Nord-Lock veya Yaylı Rondela:** Gevşemeyi önleyen fiziksel pullar kullanılmalıdır.

## 6. Sık Yapılan Hatalar
* "Şasiyi olabildiğince hafif yapalım" diyerek et kalınlığını 1mm'nin altına düşürmek ve titreşim testinde şasinin kağıt gibi bükülmesine neden olmak.
* İç montajı bitirdikten sonra bir cıvatayı unutmak ve onu takmak için bütün uyduyu baştan aşağı sökmek zorunda kalacak kadar kötü bir montaj (DFA - Design for Assembly) sırası planlamak.
