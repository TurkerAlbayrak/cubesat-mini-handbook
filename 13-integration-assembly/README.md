# Entegrasyon ve Montaj (Integration & Assembly)

## 1. Amaç
Ayrı ayrı test edilmiş ve onaylanmış uçuş donanımlarını (Flight Model - FM), aşırı temiz bir ortamda bir araya getirerek tek, sağlam ve uzaya gitmeye hazır bir uydu (Spacecraft) formuna sokmak.

## 2. Nedir?
Entegrasyon aşaması, projede geri dönüşü olmayan yola (Point of No Return) girildiği yerdir. Aylardır laboratuvarda, FlatSat masasında kabloları sökülüp takılan uydu parçaları, bu aşamada kalıcı olarak vidalanır, yapıştırılır ve uydunun kapağı kapanır (Buttoned-up). Bu aşamadan sonra uydunun içine müdahale etmek, donanım değiştirmek veya bir vidayı gevşetmek yasaktır.

## 3. Neden Önemlidir?
* Mükemmel tasarlanmış bir uydu, montaj sırasında bir teknisyenin parmağındaki yağın kamera lensine değmesiyle kör olabilir.
* Bir cıvatanın yeterince sıkılmaması (Torklanmaması) titreşim testinde uydunun parçalanmasına yol açar.
* Bir kablonun yanlış bantlanması fırlatıcı (P-POD) içinde sıkışmaya sebep olur.
Entegrasyon, mühendislikten ziyade bir **Disiplin ve Prosedür** yönetimidir.

## 4. Temel Kavramlar ve İlgili Dokümanlar
* **Ortam Şartları:**
  - [Temiz Oda Kuralları (Clean Room)](clean-room.md)
* **Montaj Adımları:**
  - [Montaj Sırası ve Prosedürler (Assembly Sequence)](assembly-sequence.md)
* **Son Kontroller:**
  - [Fonksiyonel Testler (Functional Testing)](functional-testing.md)

## 5. Uçuş Donanımı Felsefesi (Flight Model - FM)
Uzaya gidecek olan donanıma (Uçuş Modeli) saygı gösterilmelidir.
* **Asla Çıplak Elle Dokunulmaz:** Eldiven zorunludur.
* **Gereksiz Yere Çalıştırılmaz:** Elektronik parçaların bir ömrü (Burn-in süresi) vardır. FlatSat için üretilen Mühendislik Modeli (EM) masada aylar boyunca yıpratılabilir, ancak Uçuş Modeli (FM) sadece temiz odada, test için gerektiği kadar açılır, sonra gücü kesilir.
* **Barkod ve İzlenebilirlik:** Uydunun içine giren her vida, her pul, her kablo uydunun "As-Built (Üretildiği Hali)" kütüğüne yazılmalıdır. Bir donanımda hata çıkarsa, o parçanın hangi parti numarasıyla (Batch) ne zaman alındığı bilinmelidir.

## 6. Sık Yapılan Hatalar
* "Montajı yaparken fotoğraf çekmeyi unutmak." Uydu kapatıldıktan (Buttoned-up) 1 ay sonra bir mühendis çıkıp "Acaba bataryanın eksi kablosunu şasiye lehimlemiş miydim?" diye sorarsa ve elinizde fotoğraf yoksa, uydunun kapağını kırıp açmak ve tüm testleri baştan yapmak (Regression) zorunda kalırsınız. Montajın her saniyesi fotoğraflanmalıdır.
* Uçuş modelini (FM) entegre ederken masada kahve içmek veya maket bıçağı kullanmak. Uçuş donanımının yanına toz üreten (Kağıt, kurşun kalem, silgi) veya statik elektrik üreten (Normal naylon, kazak) hiçbir şey yaklaştırılamaz.
