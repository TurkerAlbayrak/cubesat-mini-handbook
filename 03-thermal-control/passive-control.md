# Pasif Termal Kontrol (Passive Control)

## 1. Amaç
Uydunun hiçbir elektrik (güç) harcamadan, sadece fiziksel kaplamalar, boyalar ve yapısal iletkenlik kullanılarak doğru çalışma sıcaklıklarında tutulmasını sağlamak.

## 2. Nedir?
Pasif Termal Kontrol (PTC), uydunun "Kıyafeti" gibidir. Kışın kalın, yazın ince giyinmeniz veya terlediğinizde ısıyı dışarı atmanız gibi, uydunun dış yüzeylerindeki kaplamalar uzaya ısıyı ne kadar emeceğine veya ne kadarını uzaya yansıtacağına karar verir. Küp uyduların (CubeSat) neredeyse tamamı pasif olarak soğutulur.

## 3. Optik Termal Özellikler (Alpha ve Epsilon)
Uzayda bir yüzeyin ısı dengesini iki parametre belirler:
* **Yuturuculuk (Absorptivity - $\alpha$):** Yüzeyin güneşten (görünür ışıktan) ne kadar ısı emdiğini gösterir. (Siyah renk güneşi emer, beyaz yansıtır).
* **Yayıcılık (Emissivity - $\varepsilon$):** Yüzeyin kendi sıcaklığını Kızılötesi (IR) ışıma yoluyla uzaya ne kadar iyi atabildiğini gösterir. (Çıplak parlak metaller ısıyı atamaz, siyah kaplamalar çok iyi atar).

**Örnekler:**
* Parlak Alüminyum Gövde: $\alpha = 0.20$ (Güneşi az emer) / $\varepsilon = 0.05$ (Isısını hiç atamaz). Güneşte hızla ısınır, içindeki ısıyı uzaya atamadığı için uydu kavrulur (Çıplak alüminyum bu yüzden uzayda bırakılmaz).
* Siyah Eloksal (Anodized): $\alpha = 0.85$ (Güneşi çok emer) / $\varepsilon = 0.85$ (Isısını çok iyi atar). Uydunun güneşi görmeyen, ısıyı uzaya kusmak (Radiator) istediğimiz yüzeylerine uygulanır.
* Beyaz Boya: $\alpha = 0.20$ (Güneşi iter) / $\varepsilon = 0.85$ (Isısını iyi atar). Mükemmel bir radyatördür (Uzay mekikleri bu yüzden beyazdır).

## 4. Temel Pasif Bileşenler

### A. Termal Arayüz Malzemeleri (TIM - Thermal Interface Material)
İki metal parça (Örn: İşlemci ve Alüminyum Şasi) birbirine vidalandığında mikroskobik düzeyde tam temas etmezler. Arada kalan boşluk uzayda (hava olmadığı için) mükemmel bir yalıtkan (Vakum) yaratır. İşlemcinin ısısı şasiye geçemez ve işlemci yanar.
Bunu önlemek için araya "Thermal Pad" veya termal macun (Uzay sınıfı outgassing onaylı) konur.

### B. Isı Yalıtımı (Termal İzolasyon - Washers)
Eğer uydunuzun çok soğuk olmasını istediğiniz bir optik modülü varsa ve bunu sıcak gövdeye vidalıyorsanız, ısı transferini KESMEK istersiniz.
Bu durumda vidaların altına FR4, Peek veya G10 (Cam elyaf) rondelalar (Washer / Standoff) konarak iletim (Conduction) yolu kesilir.

### C. Çok Katmanlı Yalıtım (MLI - Multi-Layer Insulation)
Uydu fotoğraflarında gördüğünüz o "Altın sarısı" veya "Gümüş" renkli folyo battaniyedir (Dışı Kapton veya Aluminized Mylar).
* **Amacı:** İçeri ısı girmesini ve içeriden ısı çıkmasını (Işıma yoluyla) %95 oranında engellemektir. Uydunun içini devasa bir termosa dönüştürür. Uydu güneşin altındayken kavrulmaz, gölgeye (Eclipse) girdiğinde de pillerdeki ısı hemen uzaya kaçmaz.
* **Matematiksel Karşılığı (Etkin Emisyon - $\varepsilon^*$):**
  İki yüzey arasına $N$ adet yansıtıcı katman konulduğunda, battaniyenin ısı transfer katsayısı dramatik olarak düşer. Basitleştirilmiş formülü şöyledir:
  $$\varepsilon^* = \frac{1}{\frac{1}{\varepsilon_1} + \frac{1}{\varepsilon_2} - 1 + N \left( \frac{2}{\varepsilon_s} - 1 \right)}$$
  $\varepsilon_s$: Aradaki katmanların (Shield) emisyon katsayısı. $N$ sayısı 10-20 katmana ulaştığında, uydunun dışarıdan emeceği veya uzaya atacağı ısı neredeyse sıfırlanır ($\varepsilon^* \approx 0.01$).
* CubeSat'larda hacim kısıtı yüzünden çok kalın MLI'lar yerine genellikle termal bantlar (Örn: Tek kat Kapton tape) kullanılır.

## 5. Radyatör (Radiator) Tasarımı
Isı üreten bileşenler (Örn: Telsiz modülü) kalın bir termal yolla (Thermal Strap) uydunun dış yüzeyindeki bir alüminyum plakaya bağlanır. Bu plakanın dışı Yüksek Yayıcılığa (Yüksek Epsilon - Örn: Beyaz boya veya Siyah Eloksal) sahip bir şekilde kaplanır ve güneşi mümkün olduğunca az gören yöne bakacak şekilde tasarlanır. İçerideki ısı uzaya bu "Pencereden" atılır.
