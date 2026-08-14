# Kütle Bütçesi (Mass Budget)

## 1. Amaç
Uydunun toplam kütlesini, roket şirketi (Launch Provider) tarafından konulan katı limitlerin altında tutmak ve ağırlık merkezini (Center of Gravity - CG) fırlatıcı standartlarına uygun hale getirmek.

## 2. Nedir?
Uyduda her bir gramın maliyeti (Uzaya fırlatma ücreti) on binlerce dolardır. Ayrıca fırlatıcı tüplerin (Deployer) yay mekanizmaları belirli bir kütleyi itmek üzere tasarlandığı için standartların aşılmasına kesinlikle izin verilmez.
Mekanik tasarımcı, sistem mühendisi ile birlikte "Mass Budget (Kütle Bütçesi)" tablosunu tutar ve her alt sistemin (Payload, ADCS, EPS) bir gramaj limiti vardır.

## 3. Kütle Limitleri (CubeSat Standartları)
Cal Poly CDS'ye göre standart (maksimum) kütleler şunlardır:
* **1U CubeSat:** Maksimum **1.33 kg**
* **3U CubeSat:** Maksimum **4.00 kg** (Bazen Heavy Deployer'lar ile 6 kg'a kadar izin verilebilir).
* **6U CubeSat:** Maksimum **12.00 kg**

Eğer uydunuz limitleri 1 gram bile aşarsa (Waiver alınamadığı sürece) rokete BİNDİRİLMEZ.

## 4. Bütçe Tablosunun Yönetimi (Margin - Pay Bırakma)
Tasarımın en başındaki (Kağıt üzerindeki) kütle ile, üretilip birleştirilen (Cıvatalar, kablolar eklenmiş) uydunun kütlesi ASLA aynı olmaz. Kablolar ve epoksiler hep beklenenden ağır çıkar.
Bu yüzden sistem mühendisliğinde [Marj (Margin)](../01-systems-engineering/budgets.md) kuralı kütle bütçesine katı şekilde uygulanır:

1. **Öngörülen Kütle (Estimated Mass):** CAD çiziminde (SolidWorks vb.) hesaplanan kütledir. (Örn: 900 gram).
2. **Kütle Marjı (Margin):** Erken tasarım aşamasında (PDR) en az **%20** ekstra kütle marjı eklenmelidir. (900 x 1.20 = 1080 gram).
3. **Maksimum İzin Verilen (Max Allowed):** Fırlatıcı standart (1330 gram). Sizin limitiniz 1080 gram olduğu için rahatsınız.

## 5. Ağırlık Merkezi (Center of Gravity - CG)
Roket fırlatması (Titreşim) sırasında uydunun fırlatıcı tüp içinde takla atmaya çalışmaması ve fırlatıldığında düzgün bir yörüngeye oturması için ağırlık merkezi çok önemlidir.
* **Ağırlık Merkezi Formülü:**
  Her bir alt bileşenin kütlesi ($m_i$) ve merkeze olan uzaklığı ($x_i, y_i, z_i$) çarpılarak toplam kütleye ($M_{toplam}$) bölünür:
  $$CG_x = \frac{\sum (m_i \cdot x_i)}{\sum m_i} \quad , \quad CG_y = \frac{\sum (m_i \cdot y_i)}{\sum m_i} \quad , \quad CG_z = \frac{\sum (m_i \cdot z_i)}{\sum m_i}$$
* **Kural:** Bir CubeSat'ın Ağırlık Merkezi (CG), geometrik merkezden her bir eksende (X,Y,Z) en fazla **2 cm** (Standart 1U/3U için) kaymış olabilir.
* Bunu sağlamak için ağır bileşenler (Örn: Reaction Wheels, Batarya Paketleri) tasarım aşamasında uydunun tam ortasına yerleştirilir. Uç kısımlara antenler ve hafif sensörler konur.

## 6. Sık Yapılan Hatalar
* Kütle bütçesini CAD (Bilgisayar) üzerinden hesaplarken cıvata, somun, kablo (Harness) ve yapıştırıcı kütlelerini hesaba katmamak. (Sadece kablo bağları ve cıvatalar bir 3U CubeSat'ta 150-200 gram tutabilir).
* Tolerans yığınını (Tolerance stack-up) unutmak. Alüminyum plakanın kalınlığı 2.0 mm olarak çizilir ancak imalattan 2.1 mm gelirse, kütle de artar. Her zaman tartılarak (Measurement) tablo güncellenmelidir.
