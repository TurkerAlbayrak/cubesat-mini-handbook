# Açılabilir Mekanizmalar (Deployables)

## 1. Amaç
Fırlatma sırasında uydunun içine (veya yüzeyine) katlanarak sığdırılan Güneş Panelleri, Antenler veya Boom (Uzantı) kollarının, uzaya çıkıldığında sorunsuz bir şekilde açılmasını sağlamak.

## 2. Neden Açılabilir Mekanizmalara İhtiyaç Duyulur?
CubeSat'lar (ve diğer tüm uydular) roketin (veya fırlatıcı tüpün) içine sığmak zorundadır (Örn: 1U için 10x10x10 cm). Ancak yüksek güç (Watt) elde etmek için büyük güneş panellerine, veya haberleşme sağlamak için uzun VHF/UHF antenlerine (Örn: 50 cm) ihtiyacınız vardır. Bu donanımlar fırlatma esnasında katlanır (Stowed state), uzayda komutla açılır (Deployed state).

## 3. Yaygın Açılma (Deployment) Mekanizmaları

### A. Isıl Tel (Burn Wire / Thermal Knife)
En yaygın, en hafif ve uzayda en güvenilir (Sürtünme içermeyen) yöntemdir.
1. Panel veya anten, yaylı bir menteşe ile gövdeye bağlanır (Açılmaya çalışır).
2. Panel kapatılır ve naylon (veya Dyneema/Vectran) bir ip ile gövdeye sıkıca bağlanır. (Yay sıkışır).
3. Bu ip, gövdede üzerinde NiChrome (Nikel-Krom) veya basit bir SMD direnç bulunan küçük bir devrenin üzerinden geçer.
4. Açılma zamanı geldiğinde OBC bu dirence elektrik verir. Direnç 200°C'ye ısınır, ipi eritir (yakarak keser) ve yaylar serbest kalarak paneli açar.
   > **Isı Formülü (Joule Heating):**
   > $$Q = I^2 \cdot R \cdot t$$
   > Direnç telinde üretilen ısı ($Q$), çekilen akımın karesi ($I^2$), direnç değeri ($R$) ve sürenin ($t$) çarpımıdır. Tasarımda akım yeterli değilse (Örn: $I=0.5A, R=10\Omega$), tel yeterince ısınmaz ve uydu antenlerini açamaz. Limit switch'leri kontrol edilerek zaman kısıtları optimize edilmelidir.

### B. Pin-Puller / Shape Memory Alloy (SMA)
* SMA (Şekil Hafızalı Alaşım - Örn: Nitinol) tellerine elektrik verildiğinde (ısındığında) tel büzüşür (kısalır).
* Bu büzüşme hareketi fiziksel bir pini (Kilidi) çeker ve paneli serbest bırakır. İp kullanmaktan daha profesyoneldir (Tekrar tekrar test edilebilir, ip bağlama derdi yoktur), ancak pahalıdır.

### C. Motorlu Açma (Motorized Roll-out)
Çok büyük yapıları (Örn: İnce film güneş panellerini veya devasa radyo antenlerini) uzayda yavaşça açmak için step motorlar veya DC motorlar kullanılır. CubeSat'larda nadir görülür (Ağırlık ve hacim nedeniyle).

## 4. Açılma (Deployment) Sürecinin Kontrolü
Roket kapağı açıldığında uydunuz fırlatıcıdan (P-POD) uzaya yay itmesiyle atılır.
* **Kural:** Antenler ve paneller roketten çıkar çıkmaz **AÇILAMAZ**.
* Roket standartları gereği (Diğer uydulara veya roketin kendisine çarpmamak için), sistem en az 30 veya 45 dakika boyunca hiçbir fiziksel parçasını açmamalıdır (Timer kuralı).
* Süre dolduğunda, yazılım (FSW) Burn Wire devresine enerji verir.
* Açılmanın başarıyla gerçekleştiği, menteşe (Hinge) bölgesindeki bir Limit Switch (Microswitch) okunarak Telemetriye (Deployed: TRUE) yazılır.

## 5. Sık Yapılan Hatalar
* **Cold Welding (Soğuk Kaynak):** Açılabilir mekanizmanın menteşesinde (Hinge) aynı tür iki metali (Örn: İki alüminyum) kullanmak. Uzay vakumunda bunlar birbirine kaynar ve panel asla açılmaz. Menteşe pimleri mutlaka paslanmaz çelikten veya teflon yataklı seçilmelidir.
* **Gölgeleme:** Açılan güneş panellerinin tasarım aşamasında yanlış açılandırılıp kendi üzerine veya kamera lensinin önüne gölge düşürmesi.
* **Titreşimde İp Kesilmesi:** Burn Wire (Isıl tel) sisteminde ipi çok keskin metal köşelerden dolandırmak. Roket titreşimi sırasında o keskin köşe ipi keser ve panel fırlatıcı tüp (P-POD) içindeyken açılmaya çalışır. Sonuç: Uydu tüpte sıkışır.
