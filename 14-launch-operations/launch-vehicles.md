# Roketler ve Dağıtıcılar (Launch Vehicles & Deployers)

## 1. Amaç
Uydunun yerçekimini yenerek yörünge hızına (Yaklaşık saniyede 7.5 km) ulaşmasını sağlayan roketin ve uydunun roketin içinden uzaya fırlatılmasını sağlayan mekanizmaların (Deployer) çalışma mantığını anlamak.

## 2. Launch Vehicle (Roket / Fırlatıcı) Türleri
CubeSat'lar çok küçük ve hafif oldukları için neredeyse hiçbir zaman kendilerine özel bir roket kiralamazlar (Dedicated Launch). Genellikle büyük bir uydunun yanına "Otostopçu (Rideshare / Piggyback)" olarak binerler.
* **Ana Roketler (Örn: Falcon 9, Electron, PSLV):** Sizi istediğiniz irtifaya (Örn: 500 km SSO) çıkarırlar.
* **ISS Dağıtımı (Uluslararası Uzay İstasyonu):** Uydunuz bir kargo aracıyla (Örn: Cygnus veya Dragon) istasyona astronotlara götürülür. Daha sonra astronotlar uydunuzu istasyonun robotik kolundaki bir fırlatıcıya takar ve istasyondan (Yaklaşık 400 km irtifadan) uzaya atılırsınız. En popüler (ve nispeten daha ucuz) yöntemlerden biridir.

## 3. P-POD / Deployer (Fırlatıcı Tüp) Mekanizması
Roket (Veya Uzay İstasyonu) sizin 1U veya 3U uydunuzu çıplak haliyle uzaya fırlatamaz. Uydular, rokete entegre edilmeden önce alüminyumdan yapılmış dikdörtgen bir kutunun (Deployer - Örn: P-POD veya ISIPOD) içine yerleştirilir.

### Deployer'ın Çalışma Mantığı:
1. Uydunuz kapağı açık Deployer tüpünün içine kızaklı raylarından kaydırılarak sokulur. 
2. Tüpün dibinde devasa ve güçlü bir **İtici Yay (Pusher Spring)** vardır. Uydunuz bu yayı eze eze içeri girer.
3. Tüpün kapağı kapanır ve mühürlenir. Uydu içerde sıkışmıştır.
4. **Roket uzaya çıktığında:** Roket bilgisayarı, Deployer kapağını tutan patlayıcı cıvataya (veya ısıl tele) elektrik verir.
5. Kapak açılır açılmaz, içeride sıkışmış olan dev yay büyük bir kuvvetle serbest kalır ve uydunuzu saniyede 1-2 metre hızla rokettin dışına (uzay boşluğuna) "Tükürür" (Deployment).

**Standart CubeSat Kütle ve Boyut Limitleri (Deployer İsterleri):**
Tüpe sıkışmamak için uydunuzun dış ölçüleri mikrometre hassasiyetinde olmalıdır.
| Format | Boyutlar (X, Y, Z) | Maksimum Kütle | Yay İtme Alanı Çapı |
| :--- | :--- | :--- | :--- |
| **1U** | 100 x 100 x 113.5 mm | ~1.33 kg | Min. 6.5 cm |
| **3U** | 100 x 100 x 340.5 mm | ~4.00 kg | Min. 6.5 cm |
| **6U** | 226 x 100 x 340.5 mm | ~12.00 kg | Modele Göre Değişir|

## 4. Separation Switch (Ayrılma Anahtarları / Kill Switch)
CubeSat standartlarının EN KATI kuralıdır (Kural: 2.1.6).
* Uydunun rayları (Rails) üzerinde en az 1 adet (Genellikle 2-3 adet) mekanik buton (Microswitch) bulunmak zorundadır.
* Uydu Deployer tüpünün içine sokulduğunda, tüpün duvarları bu butonlara basılı tutar.
* **Kural:** Bu butonlara basılıyken uydunun bataryası sistemden DONANIMSAL OLARAK (Yazılımla değil, aradaki röle kesilerek) tamamen koparılmış olmalıdır. Uydu tüpün içindeyken "Ölü" olmalıdır. Aksi takdirde roketin içinde uyanıp radyosunu çalıştırırsa roketin sistemlerini bozabilir (Faciaya neden olur).
* Uydu tüpten fırlayıp uzaya çıktığında butonlar serbest kalır, batarya devreye girer ve uydu UYANIR.

## 5. Sık Yapılan Hatalar
* **Deployment (Fırlatılma) Yönünü Karıştırmak:** Uydunuz tüpün içine hangi yüzüyle girecek? Eğer P-POD tüpünün kapağına (Uzaya fırlayacak yöne) bakan yüzünüzde açılır bir anten varsa ve yay onu hızla dışarı fırlatırken anten kapağa veya P-POD'un kenarlarına takılırsa uydu sıkışır. Antenler ve hassas yüzeyler genellikle tüpün DİBİNE (Pusher plakaya doğru) yerleştirilir.
* **Separation Switch'in Ezilmesi:** Anahtarları raylardan 1 mm bile dışarıda bırakırsanız, tüpe sokarken sürtünmeden dolayı kırılırlar. Gövdeye mükemmel sıfırlanmış olmalıdırlar.
