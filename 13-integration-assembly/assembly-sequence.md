# Montaj Sırası ve Prosedürleri (Assembly Sequence)

## 1. Amaç
Uydunun yüzlerce parçasını, mekanik bir çakışma (Sıkışma), kablo ezilmesi veya ulaşılamama sorunu yaşamadan, önceden planlanmış, provası yapılmış ve test edilmiş mükemmel bir sırayla birleştirmek.

## 2. Prosedür Kültürü (Traveler / As-Built Document)
Uzay projelerinde hafızaya (akıldan yapmaya) yer yoktur. Montajın her bir vidası için önceden yazılmış PDF/Excel dokümanları (Montaj Prosedürleri) vardır.
Mühendis bu dokümanı açar, maddeyi okur, vidayı sıkar ve "Yaptım" (Done) kutucuğuna imza (Sign-off) atar. Kalite Kontrolcü (QA) de yanından onaylar. Bu sürece **Traveler (Gezgin Doküman)** denir. Eğer bir vidanın tork değeri boş bırakılmışsa, o uydu uzaya uçamaz.

## 3. CubeSat Klasik Montaj Sırası

Bir CubeSat (Örn: 1U/3U) genellikle şu sırayla toplanır:

1. **Ön Hazırlık (Prep):** Tüm cıvatalar, somunlar IPA (İzopropil Alkol) ile ultrasonik banyoda yıkanıp yağdan arındırılır.
2. **Kablolama (Harnessing):** PCB'lerin (Örn: Güneş paneli kabloları) uzun kabloları önceden şasi kenarlarına Kapton bant ve uzay sınıfı epoksi (Örn: 3M Scotch-Weld) ile sabitlenir. Uçları havada sallanmaz.
3. **Kart Dizilimi (Stacking):** İşlem genellikle en alt karttan başlar. (EPS, sonra Batarya, OBC, ADCS, COMMS...). Her kart, aralarına 4 adet saplama (Standoff) konularak üst üste oturtulur.
4. **Header Eşleşmesi:** Kartlar PC/104 tarzı pinlerle birbirine geçiyorsa, pinlerin eğilmediği (Bent pin) büyüteçle teyit edilerek kart sıkılır.
5. **Şasi Entegrasyonu:** Kart yığını (Stack), alüminyum gövdenin (Şasinin) içine kaydırılarak yerleştirilir ve ana gövde cıvataları sıkılır.
6. **Güneş Panelleri (Solar Panels):** Gövdenin dışına güneş panelleri vidalanır. Burn-wire (Isıl tel) mekanizmaları bağlanır.
7. **Button-up (Kapatma):** Son panel takılmadan önce, uyduya Uçuş Öncesi Pini (Remove Before Flight - RBF) takılıdır (Batarya kesiktir). Son kontroller yapılır ve uydu mühürlenir.

## 4. Tork Değerleri ve Kilitleme (Staking)
* **Tork Anahtarı:** Uyduda hiçbir vida tornavidayla "Göz kararı" sıkılmaz. Her vidanın boyutuna (M2, M3) ve malzemesine göre bir tork değeri (Örn: 0.25 Nm) vardır. Mutlaka Tork Tornavidası (Torque Wrench) kullanılır. (Gevşek kalırsa titreşimde uçar, çok sıkılırsa vida uzayda ısıl genleşmeyle çatlar).

**Standart Havacılık/Uzay Vida Tork Değerleri (A2 Paslanmaz Çelik):**
| Vida Boyutu | Önerilen Tork (Nm) | Kullanım Yeri (CubeSat) | Kilitleme (Staking) Yöntemi |
| :--- | :--- | :--- | :--- |
| **M2** | 0.15 - 0.20 Nm | PCB Montajı (Standoff) | Loctite 222 (Mor) / Epoksi Damla |
| **M2.5** | 0.35 - 0.40 Nm | Güneş Paneli Montajı | Loctite 242 (Mavi) |
| **M3** | 0.60 - 0.70 Nm | Ana Şasi (Gövde) Birleştirme| Loctite 242 (Mavi) / Emniyet Teli |

* **Staking (Yapıştırma):** Cıvata torklandıktan sonra, vidanın kafası ile anakartın/şasinin tam kesiştiği noktaya ufak bir damla Uzay Epoksisi (Outgassing yapmayan) sürülür. Bu "Mühür", cıvatanın titreşimle gevşemesini fiziksel olarak engeller.

## 5. Sık Yapılan Hatalar
* "Aaa, şu kabloyu altından geçirmeyi unutmuşuz" deyip, Loctite (Yapıştırıcı) ile mühürlenmiş uydunun yarısını tekrar sökmeye çalışmak. Sökülen her mühür, sıyırılan her vida dişi uydunun dayanımını azaltır.
* RBF (Remove Before Flight) pinini unutmak. Uydunun kapağını kapattınız, rokete taktınız, P-POD'un içine sürdünüz ama dışarıdan sarkan RBF pinini çekmeyi (Arming) unuttunuz! Uydu uzaya fırlar ama bataryası fiziksel olarak kesik olduğu için uyanamaz. (Milyon dolarlık ölü bir demir yığını).
