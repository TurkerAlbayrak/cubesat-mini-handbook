# Mekanik Tasarım (Mechanical Design)

## 1. Amaç
Uydunun tüm elektronik ve optik bileşenlerini bir arada tutan, roket fırlatması sırasındaki devasa sarsıntılara ve uzaydaki aşırı sıcaklık değişimlerine karşı koruyan "Şasi (Chassis)" veya iskelet yapısının tasarım felsefesini belirlemek.

## 2. Nedir?
Mekanik tasarım, uydunun donanımsal gövdesidir. Uydunun kütle bütçesini, ağırlık merkezini (Center of Gravity), atalet momentini (Moment of Inertia) ve titreşim altındaki dayanımını belirler.
Özellikle CubeSat standardında, dış boyutlar milimetrik toleranslara tabidir; çünkü uydu rokete bir fırlatıcı tüp (Deployer - Örn: P-POD) içerisinde yerleştirilir.

## 3. Neden Önemlidir?
* **Fırlatma Şiddeti:** Roket kalkarken (Liftoff) ve atmosferden çıkarken 15-20 G'ye varan ivmelenmeler ve devasa akustik titreşimler üretir. Mekanik yapınız zayıfsa, uydunuz roketin içinde parçalanır.
* **Sıkışma Riski:** Eğer uydunuzun dış vidaları P-POD fırlatıcıya sürter ve sıkışırsa, uydunuz uzaya asla fırlatılamaz (Kayıp Görev).

## 4. Temel Kavramlar ve İlgili Dokümanlar
* **Yapı ve Mimari:**
  - [Yapısal Mimari (Structure)](structure.md)
* **Malzeme Bilimi:**
  - [Malzeme Seçimi ve Yüzey İşlemleri (Materials)](materials.md)
* **Fırlatma Çevresi:**
  - [Titreşim ve Şok (Vibration & Shock)](vibration-shock.md)
* **Hareketli Parçalar:**
  - [Açılabilir Mekanizmalar (Deployables)](deployables.md)
* **Sistem Analizi:**
  - [Kütle Bütçesi (Mass Budget)](mass-budget.md)

## 5. CubeSat Mekanik Standartları (CDS - CubeSat Design Specification)
Cal Poly tarafından yayınlanan standartlara kesinlikle uyulmalıdır:
* **Boyutlar:** 1U CubeSat dıştan dışa tam olarak `100.0 x 100.0 x 113.5 mm` olmalıdır. (Tolerans: `±0.1 mm`).
* **Raylar (Rails):** Uydunun 4 köşesinde, fırlatıcı tüp içinde kaymasını sağlayan raylar bulunmalıdır. Rayların yüzey pürüzlülüğü çok düşük olmalı ve sert eloksal (Hard Anodized) kaplanmalıdır (Soğuk kaynaklanmayı - Cold welding - önlemek için).

## 6. Sık Yapılan Hatalar
* "Mekanik yapıya olabildiğince delik açalım, ağırlık azalsın" mantığıyla, yapısal dayanımı (Doğal frekansı - Eigenfrequency) roketin tehlikeli titreşim frekanslarına düşürmek (Rezonans tehlikesi).
* Farklı metalleri (Örn: Alüminyum ve Paslanmaz Çelik) uzay boşluğunda yan yana yalıtımsız kullanıp Galvanik Korozyona (Galvanic Corrosion) veya sıcaklık farkından dolayı genleşme uyumsuzluklarına sebep olmak.

## 7. Referanslar
* CubeSat Design Specification (CDS) - Cal Poly
* NASA-STD-5020 (Requirements for Threaded Fastening Systems in Spaceflight Hardware)
