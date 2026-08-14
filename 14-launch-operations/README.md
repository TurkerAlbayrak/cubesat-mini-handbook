# Fırlatma ve Operasyonlar (Launch & Operations)

## 1. Amaç
Uydunun fırlatıcı rokete entegre edilmesi (Launch), uzaya bırakılması, ilk uyanış anındaki kriz yönetiminin (LEOP) yapılması ve görev yüklerinin sırayla test edilerek "Tam Operasyonel" (Commissioning) duruma geçirilmesi.

## 2. Nedir?
Bu aşama, yıllar süren tasarım, üretim ve test süreçlerinin "Gerçek Sınavıdır". Uydu fırlatma rampasındadır. Geri sayım (T-Minus) bittiğinde artık fiziksel olarak uyduya dokunma şansınız yoktur. Sadece anteninizden gelecek bir radyo pingini (Beacon) duymak için beklersiniz. Eğer duyarsanız görev başlar. Duyamazsanız (DOA - Dead on Arrival), görev orada biter.

## 3. Neden Önemlidir?
Uzay endüstrisinde en çok uydunun kaybedildiği iki an vardır:
1. **Fırlatma Anı:** Roketin patlaması veya şiddetli sarsıntının uyduyu parçalaması. (Buna karşı hiçbir şey yapamazsınız, sadece roket şirketine güvenirsiniz).
2. **LEOP (Launch and Early Orbit Phase):** Uydu roketten fırlar, güç sistemleri açılır ama anten açılmaz veya yazılım takla sönümlemeyi (Detumbling) başaramaz. Piller boşalır ve uydu birkaç gün içinde ölür. Bu aşama mühendisliğin uç noktasıdır.

## 4. Temel Kavramlar ve İlgili Dokümanlar
* **Fırlatma Süreci:**
  - [Roketler ve Dağıtıcılar (Launch Vehicles & Deployers)](launch-vehicles.md)
* **İlk Uyanış:**
  - [LEOP Süreci (Launch and Early Orbit Phase)](leop.md)
* **Sistemi Devreye Alma:**
  - [Devreye Alma ve Kabul (Commissioning)](commissioning.md)

## 5. Operasyon Felsefesi (Mission Ops)
Yer istasyonu operatörleri, uydudaki bir sorunu çözerken (Anomaly Resolution) asla "Acaba şu komutu atsam düzelir mi?" diye deneme-yanılma yapmazlar.
* Uzayda deneme-yanılma (Trial & Error) YASAKTIR.
* Bir sorun varsa (Örn: Batarya ısınıyor), önce dünyadaki FlatSat (veya İkiz Uydu - Digital Twin) üzerinde bu hata simüle edilir. Çözüm kodu dünyada test edilir ve onaylanırsa uçağa (Uzaya) yollanır.

## 6. Sık Yapılan Hatalar
* "Uydu fırlatılacak, şampanyaları patlatalım." Fırlatma anı kutlama anı değildir, asıl mesainin (7/24 uykusuz geçecek olan LEOP vardiyalarının) başladığı andır. Kutlama ancak "Commissioning (Devreye Alma)" süreci başarıyla bittiğinde yapılır.
