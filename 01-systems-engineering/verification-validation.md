# Doğrulama ve Geçerli Kılma (Verification & Validation - V&V)

## 1. Amaç
Tasarımın kağıt üzerindeki gereksinimleri sağlayıp sağlamadığını ve daha da önemlisi, müşterinin/misyonun gerçek ihtiyacını çözüp çözmediğini kanıtlamak.

## 2. Kavramsal Fark: Verification vs. Validation

İkisi genelde birbiriyle karıştırılır ancak sistem mühendisliğinde çok farklı iki kavramdır:

### Verification (Doğrulama)
> **Soru:** "Sistemi doğru mu inşa ettik?" (Did we build the system right?)
* Mühendisin yazdığı **Gereksinimlere (Requirements)** uygunluk kontrolüdür.
* RTM'deki (Requirements Traceability Matrix) tüm gereksinimlerin test veya analiz ile kanıtlanmasıdır.
* *Örnek:* "Gereksinim SYS-01: Uydu 5 kg'dan hafif olmalıdır." Uyduyu tartıya koyarsınız, 4.8 kg gelir. -> **Verified.**

### Validation (Geçerli Kılma)
> **Soru:** "Doğru sistemi mi inşa ettik?" (Did we build the right system?)
* **Müşterinin / Misyonun amacına** uygunluk kontrolüdür.
* İstediğiniz kadar gereksinimleri sağlayın, eğer sonuçta ortaya çıkan araç müşterinin asıl derdini çözmüyorsa (veya yörüngede bir işe yaramıyorsa) Validation fail olmuştur.
* *Örnek:* Uydu 4.8 kg'dır (Gereksinim sağlandı), kamerası 10m çözünürlük veriyordur (Gereksinim sağlandı), ama müşteri tarım alanlarını gece incelemek istiyordur ve siz optik kamera koymuşsunuzdur (SAR radarı yerine). Uydu doğru üretilmiştir ama **yanlış uydudur**. -> **Validation Failed.**

## 3. Doğrulama (Verification) Yöntemleri
Bir alt sistemi veya sistemi doğrulamak için 4 temel standart yöntem vardır:

1. **Test (T):** Sistemi fiziksel olarak çalıştırıp ölçüm aletleriyle (Osiloskop, titreşim masası vb.) performansını ölçmek. (En güvenilir yöntem).
2. **Analysis (A):** Testin mümkün veya ucuz olmadığı durumlarda simülasyon (MATLAB, STK, ANSYS) veya matematiksel modelleme ile kanıtlamak.
3. **Inspection (I):** Görsel veya fiziksel gözlem. (Örn: "Kartın üzerinde conformal coating (kaplama) olmalıdır." -> Bakılır, varsa geçer).
4. **Review of Design (R):** Tasarım belgelerinin (Kod, Şematik, CAD vb.) incelenerek doğrulanması.

## 4. Test Seviyeleri (V-Model'in Sağ Tarafı)
V&V süreci en küçük parçadan başlar, bütüne doğru ilerler:
1. **Component / Unit Test:** Sadece işlemciyi veya sadece bir sensörü test etmek.
2. **Subsystem Test:** Birleştirilmiş OBC kartını veya EPS kartını kendi başına test etmek.
3. **Integration Test:** OBC ile EPS'yi kabloyla birbirine bağlayıp iletişim kurup kurmadıklarını test etmek (Bkz: FlatSat).
4. **System Level Test:** Tüm uydunun (Gövde + Paneller + Tüm Alt Sistemler) montajı bittikten sonra yapılan çevresel (Termal Vakum, Titreşim) testler.

## 5. Sık Yapılan Hatalar
* "Test etmeye gerek yok, yazılımı bir kere çalıştırdım hata vermedi."
* Test senaryosunu (Test Procedure) uçuş şartlarından farklı kurgulamak ("Test What You Fly" kuralının ihlali).
* Gereksinimleri baştan "Test edilemez" (örn. "Çok hızlı çalışmalı") yazdığı için Verification aşamasında kalmak.

## 6. İlgili Diğer Dokümanlar
* Detaylı test süreçleri için: [Test Stratejisi](../15-testing/test-strategy.md)
