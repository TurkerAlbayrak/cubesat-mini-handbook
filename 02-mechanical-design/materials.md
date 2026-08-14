# Malzeme Seçimi ve Yüzey İşlemleri (Materials)

## 1. Amaç
Uzay boşluğunun vakum ortamında, yüksek radyasyon ve devasa sıcaklık farkları altında fiziksel özelliklerini kaybetmeyecek (Buharlaşmayacak, erimeyecek, çatlamayacak) doğru metalleri ve plastikleri seçmek.

## 2. Neden Uzayda Her Malzeme Kullanılmaz?
Dünyada harika çalışan bir plastik, uzay vakumuna çıktığında içindeki kimyasalları gaz olarak dışarı salar (Buna **Outgassing - Gaz Salınımı** denir). Bu gaz uydunun etrafında bir bulut oluşturur ve yavaşça kameranızın lensine veya güneş panellerinizin üzerine yapışarak kör olmanıza neden olur. Ayrıca ısıl genleşme farklılıkları mekanik parçaları çatlatabilir.

## 3. Uzay Uyumlu Malzemeler

### A. Metaller (Ana Gövde)
* **Alüminyum 7075-T6:** Uçak ve uzay sanayisinin altın standardıdır. Çelik kadar güçlü ama çok daha hafiftir. CubeSat şasilerinde (Gövdelerinde) genellikle bu kullanılır. İşlemesi (Talaşlı imalat) biraz zordur.
* **Alüminyum 6061-T6:** 7075'e göre biraz daha zayıftır ancak üretimi/işlemesi çok daha kolay ve ucuzdur. İç plakalarda ve destek elemanlarında sıkça kullanılır.

| Özellik (T6 Isıl İşlem) | Alüminyum 6061 | Alüminyum 7075 | Titanyum (Ti-6Al-4V) |
| :--- | :--- | :--- | :--- |
| **Akma Dayanımı (Yield)** | ~276 MPa | ~503 MPa | ~880 MPa |
| **Kopma Dayanımı (Ultimate)** | ~310 MPa | ~572 MPa | ~950 MPa |
| **İşlenebilirlik** | Çok İyi | Orta | Çok Zor |
| **CubeSat Kullanımı** | İç Raflar, Braketler | Ana Şasi (Rail) | Lens Flanşları |

* **Titanyum (Ti-6Al-4V):** Mükemmel bir dayanım/ağırlık oranına sahiptir ve termal genleşmesi çok düşüktür. Genellikle ısıl stresin çok olduğu yerlerde (Örn: Lense bağlanan özel flanşlarda) kullanılır. Pahalıdır ve CNC'de işlemesi çok zordur.
* **Paslanmaz Çelik (SS 316/304):** Ağırdır. Sadece cıvata, somun ve özel mil/yay (Spring) yapımlarında kullanılır. Şasi yapmak için uygun değildir.

### B. Polimerler ve Plastikler
Piyasada satılan 3D yazıcı filamentlerinin (PLA, ABS, PETG) hiçbiri uzayda KULLANILAMAZ (Outgassing testinden geçemezler).
* **PEEK (Polyether ether ketone):** Uzayın mucize plastiğidir. Metale yakın dayanımı vardır, radyasyona çok dirençlidir ve gaz salınımı sıfıra yakındır. Pahalıdır.
* **Teflon (PTFE):** Mükemmel bir yalıtkandır ve sürtünmesi çok düşüktür. Kablo dış kılıflarında (Teflon kablo) mutlaka bu aranmalıdır (PVC kablolar uzayda erir veya gaz salar).
* **Kapton (Polyimide):** Sarı/Kahverengi renkli uzay bandıdır. Isıl yalıtım, elektrik yalıtımı ve kablo sabitlemek için uydunun her yerinde kullanılır.

## 4. Yüzey İşlemleri (Surface Treatments)
Metaller oksijenin olmadığı uzayda oksitlenmez (Paslanmaz) ama radyasyondan, sıcaklıktan ve diğer parçalarla sürtünmekten korunmak için kaplanırlar.

* **Sert Eloksal (Hard Anodization - MIL-A-8625 Type III):** CubeSat rayları (Rails) KESİNLİKLE bu işlemden geçmelidir. Fırlatıcı tüpün (Deployer) de alüminyum olduğu düşünülürse, iki çıplak alüminyum vakum ortamında birbirine temas ederse atomları kaynaşır (Soğuk Kaynak - Cold Welding). Uydunuz tüpten çıkamaz.
* **Alodin (Chem Film / Iridite):** Gövdenin elektriksel olarak iletken kalmasını istediğiniz yerlerine (Topraklama - Grounding yapmak için) uygulanır. (Eloksal yalıtkandır, elektriği iletmez!).
* **Siyah Eloksal:** Optik sistemlerin (Kamera lens tüpü) iç kısımlarına ışık yansımalarını (Stray light) emmek için ve termal radyasyonu (Emissivity) artırmak için uygulanır.

## 5. Sık Yapılan Hatalar
* **Galvanik Korozyon:** Titanyum bir cıvatayı, kaplamasız Alüminyum bir deliğe sıkmak. İki farklı metal temas ettiğinde pil etkisi (Korozyon) oluşur ve parça zamanla çürür. Araya uygun kaplama veya izolasyon konmalıdır.
* **Yanlış Bant/Yapıştırıcı Kullanımı:** Elektronik mağazalarından alınan standart elektrik bandı (PVC) veya Japon yapıştırıcısını (Cyanoacrylate) kullanmak. Uzayda outgassing ile tüm optiklerinizi (ve yanınızdaki diğer milyon dolarlık uyduları) mahvedersiniz. (NASA Outgassing Veritabanı - outgassing.nasa.gov adresinden CVCM ve TML değerleri kontrol edilmelidir).
