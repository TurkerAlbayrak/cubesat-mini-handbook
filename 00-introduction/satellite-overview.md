# Uydulara Genel Bakış (Satellite Overview)

## 1. Amaç
Bir uzay aracının (Spacecraft) ve özelinde yörüngedeki bir uydunun (Satellite) temel yapı taşlarını ve uzay çevresinin uydu üzerindeki etkilerini anlamak.

## 2. Nedir?
Uydu, Dünya'nın veya başka bir gök cisminin yörüngesine yerleştirilmiş ve belirli bir misyonu (gözlem, haberleşme, navigasyon vb.) yerine getirmek üzere tasarlanmış kompleks bir elektromekanik sistemdir.

Uydu temel olarak iki ana kısımdan oluşur:
1. **Bus (Otobüs/Gövde):** Uydunun yaşamasını sağlayan tüm temel alt sistemler (Güç, Bilgisayar, Yönelim, Haberleşme, Mekanik, Termal).
2. **Payload (Görev Yükü):** Uydunun asıl varlık amacı olan kısım (Kamera, SAR radarı, özel bir haberleşme transponder'ı vb.)

## 3. Uzay Çevresi (Space Environment)
Bir uydu tasarlarken mühendislerin dikkate alması gereken en önemli faktör uzay ortamıdır.

* **Vakum (Vacuum):** Havanın olmaması, ısı transferinde "Konveksiyon" (Convection) etkisini sıfırlar. Sadece iletim (Conduction) ve ışıma (Radiation) vardır. Bu nedenle ısınan bileşenleri soğutmak çok daha zordur. Ayrıca bazı malzemeler vakumda gaz çıkarabilir (Outgassing).
* **Radyasyon (Radiation):** Güneş rüzgarları ve kozmik ışınlar. Elektronik parçaların bozulmasına (Total Ionizing Dose - TID) veya bitlerin yer değiştirmesine (Single Event Upset - SEU) sebep olur.
* **Termal Çevre (Thermal Environment):** Uydunun güneşi gören tarafı +100°C'lere çıkarken, gölgede kalan tarafı -100°C'lere düşebilir. Hızlı ısıl döngüler yorulmaya sebep olur.
* **Atomik Oksijen (Atomic Oxygen - LEO):** Alçak Dünya Yörüngesinde (LEO) yüzey malzemelerini aşındırabilir.
* **Mikrometeoritler ve Uzay Çöpleri:** Mekanik hasara neden olabilir.

## 4. Alt Sistemlere Hızlı Bakış

Her alt sistemin görevi ve birbiriyle ilişkisi:

| Kısaltma | Açılımı | Ne Yapar? |
| :--- | :--- | :--- |
| **EPS** | Electrical Power System | Güneşten enerji üretir, bataryalarda depolar, voltajı ayarlar ve güvenli bir şekilde diğer sistemlere dağıtır. |
| **OBC** | On-Board Computer | Uydunun beynidir. Tüm sistemleri yönetir, verileri işler, kararlar alır. |
| **ADCS** | Attitude Determination and Control System | Uydunun uzayda nereye baktığını anlar (Sensörler) ve istenilen yöne çevirir (Aktüatörler). |
| **COMMS/RF** | Communications System | Dünya (Ground Station) ile uydu arasında telemetri (sağlık verisi) ve telekomut iletişimini kurar. |
| **STR/MECH** | Structural / Mechanical | Fırlatma anındaki korkunç titreşimlere dayanıklı bir iskelet sağlar ve parçaları bir arada tutar. |
| **TCS** | Thermal Control System | Uydunun iç sıcaklığını elektroniklerin çalışabileceği güvenli aralıklarda tutar. |
| **OBDH** | On-Board Data Handling | Veri paketleme, depolama ve dosya sistemi yönetimi. |

## 5. İlgili Diğer Dokümanlar
* Sistem mühendisliğinin bu sistemleri nasıl bir araya getirdiğini anlamak için: [Sistem Mühendisliğine Giriş](../01-systems-engineering/README.md)
* Kendi alt sisteminize odaklanmak için ilgili klasöre (örn. `04-eps`, `08-flight-software`) geçin.
