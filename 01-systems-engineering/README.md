# Sistem Mühendisliği (Systems Engineering)

## 1. Amaç
Uydu projelerinin birbiriyle uyumsuz parçaların bir araya getirilmiş yığını olmaktan çıkarılıp, baştan sona planlanmış, yönetilebilir, izlenebilir ve test edilebilir bir **sistem** olarak nasıl tasarlanacağını açıklamak.

## 2. Nedir?
Sistem mühendisliği, karmaşık sistemlerin tasarımı ve entegrasyonu için disiplinler arası bir yaklaşımdır. Uydu sistem mühendisliği; müşteri (veya misyon) ihtiyaçlarının sistemin tüm yaşam döngüsü (V-Modeli) boyunca karşılanmasını sağlar. Donanım, yazılım, mekanik, termal ve operasyon süreçleri sistem mühendisliğinin şemsiyesi altında birleşir.

## 3. Neden önemlidir?
Sistem mühendisliği yapılmadan başlanan projelerde genellikle şu sorunlar ortaya çıkar:
* Sensörün çektiği güç hesaba katılmaz, batarya uydunun misyonunu tamamlamasına yetmez.
* Yazılımcının beklediği veri formatı ile donanımın ürettiği uyuşmaz.
* Son dakikada "Bu kart bu şasiye sığmıyor" fark edilir.
Sistem mühendisliği bu hataları donanım üretilmeden aylar önce "Kâğıt üzerinde" çözer.

## 4. Temel Kavramlar ve İlgili Dokümanlar
Bu klasörde yer alan belgeler bir uydu projesinin nasıl yönetileceğinin omurgasıdır:

1. **Gereksinimler (Requirements):** 
   - [Gereksinim Mühendisliğine Giriş](requirements.md)
   - [Görev Gereksinimleri (Mission Requirements)](mission-requirements.md)
   - [Sistem ve Alt Sistem Gereksinimleri](system-requirements.md)
   - [Gereksinim İzlenebilirliği (Requirements Traceability)](requirements-traceability.md)
2. **Arayüz Yönetimi:**
   - [Arayüzler (Interfaces)](interfaces.md)
3. **Mühendislik Bütçeleri:**
   - [Sistem Bütçeleri (Budgets)](budgets.md) (Mass, Power, Link, vb.)
4. **Karar Alma:**
   - [Ticaret Çalışması (Trade Study)](trade-study.md)
5. **Doğrulama ve Geçerli Kılma (V&V):**
   - [Verification and Validation](verification-validation.md)

## 5. Sistem İçi Yaşam Döngüsü (V-Model)
Tüm uydu projelerinde aşağıdaki V-Model izlenir:
1. **Sol Taraf (Aşağı Doğru İniş):** Parçalama ve Tasarım (Mission -> System -> Subsystem -> Component)
2. **Sağ Taraf (Yukarı Doğru Çıkış):** Entegrasyon ve Test (Component Test -> Subsystem Integration -> System V&V -> Operations)

## 6. Sık Yapılan Hatalar
* "Zamanımız yok, doküman yazmadan direkt koda/çizime başlayalım." (Aylar sürecek entegrasyon cehennemine yol açar).
* Gereksinimlerin ölçülemez (test edilemez) şekilde yazılması. (Örn: "Uydu hızlı olmalıdır" yerine "Uydu yönelimini saniyede 5 derece değiştirebilmelidir" yazılmalıdır).
* Marj (Margin) bırakmamak. Bütçelerde her zaman %20-%30 pay bırakılmalıdır.

## 7. Kaynaklar
* INCOSE Systems Engineering Handbook
* ECSS-E-ST-10C System Engineering General Requirements
* NASA Systems Engineering Handbook (SP-2016-6105)
