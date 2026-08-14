# Elektrik Güç Sistemi (EPS - Electrical Power System)

## 1. Amaç
Uydunun "kalbi" olan Elektrik Güç Sisteminin (EPS) nasıl enerji ürettiğini, depoladığını, dönüştürdüğünü ve güvenli bir şekilde diğer alt sistemlere nasıl dağıttığını açıklamak.

## 2. Nedir?
EPS, uydunun uzaydaki tüm elektriksel ihtiyaçlarını karşılayan donanım sistemidir. Güneşten gelen fotonları elektrik enerjisine çevirir, uydunun karanlık bölgede (Eclipse) olduğu zamanlar için bu enerjiyi bataryalara depolar ve farklı alt sistemlerin ihtiyaç duyduğu voltaj seviyelerine (örneğin 3.3V, 5V, 12V) dönüştürerek dağıtımını sağlar.

## 3. Neden önemlidir?
Güç yoksa uydu bir metal yığınından ibarettir. EPS'nin tamamen çökmesi veya uydunun harcadığı gücün ürettiği gücü geçmesi (Power Negative) durumunda uydu sonsuza dek kaybedilir. Uzay görevlerindeki hataların büyük bir kısmı EPS kaynaklıdır.

## 4. Temel Kavramlar ve İlgili Dokümanlar
EPS tasarımı temel olarak şu yapı taşlarından oluşur:

1. **Güç Bütçesi:** Sistemin harcayacağı ve üreteceği gücün hesaplanması.
   - [Güç Bütçesi (Power Budget)](power-budget.md)
2. **Enerji Üretimi:** Güneş panelleri ve hücre seçimi.
   - [Güneş Panelleri (Solar Panels)](solar-panels.md)
3. **Enerji Depolama:** Batarya teknolojileri.
   - [Batarya (Battery)](battery.md)
   - [Batarya Yönetim Sistemi (BMS)](battery-management.md)
4. **Güç Dönüşümü:** Voltaj regülatörleri (Buck, Boost, LDO).
   - [Güç Regülasyonu (Power Regulation)](power-regulation.md)
5. **Güç Dağıtımı ve Koruma:** Enerjinin diğer kartlara güvenle iletilmesi.
   - [Güç Dağıtımı (Power Distribution)](power-distribution.md)
   - [EPS Hata Koruması (Fault Protection)](eps-fault-protection.md)

## 5. Sistem İçindeki Yeri
EPS, tüm alt sistemlere donanımsal (kablo/pin) olarak bağlıdır.
* **Mekanik:** EPS kartı uydunun gövdesine oturur, ağırlık ve hacim limitlerine uymak zorundadır.
* **Termal:** Güç dönüştürücüler (regülatörler) yüksek ısı yayar, uydunun içindeki en sıcak noktalardan biri EPS olabilir.
* **OBC & FSW:** OBC, EPS'nin sağlığını (telemetri) I2C veya SPI üzerinden sürekli okur ve gerekirse batarya seviyesine göre uyduyu Güvenli Moda (Safe Mode) sokar.

## 6. Tasarım Yaklaşımı
EPS tasarlanırken her zaman **Worst-Case (En Kötü Durum)** senaryosu düşünülür:
* Uydu fırlatıcıdan çıktığında batarya tamamen boş olabilir mi? (Deploy switch tasarımı).
* Uzun süreli güneş tutulmaları (Eclipse) sırasında sistem dayanacak mı?
* Güneş panellerinin bir kısmı açılmazsa ne olur?

## 7. EPS Design Checklist
- [ ] Güç bütçesi (Power Budget) oluşturuldu ve doğrulandı.
- [ ] Worst-case power (En kötü durum güç) analizi yapıldı.
- [ ] Güneş paneli üretimi ve Eclipse süreleri yörüngeye göre hesaplandı.
- [ ] Batarya kapasitesi (sizing) uçuş profiline göre belirlendi.
- [ ] OVP (Over-Voltage), UVP (Under-Voltage) ve OCP (Over-Current) korumaları tasarlandı.
- [ ] Deployment (ayrılma) switchleri (Kill-switches) donanıma eklendi.
- [ ] FlatSat entegrasyonu için EPS test planı oluşturuldu.

## 8. Kaynaklar
* ECSS-E-ST-20C (Space Engineering - Electrical and electronic)
* NASA Systems Engineering Handbook
