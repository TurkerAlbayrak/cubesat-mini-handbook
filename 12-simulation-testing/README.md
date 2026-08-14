# Simülasyon ve Sistem Testleri (Simulation & Testing)

## 1. Amaç
Uydunun uzaya gitmeden önce dünyada (laboratuvar ortamında) "Sanki uzaydaymış gibi" çalıştırılarak, donanım ve yazılım hatalarının (Bug) bulunması, görev senaryolarının baştan sona kanıtlanması.

## 2. Nedir?
Uzay endüstrisinde en korkulan şey, roket fırlatıldıktan sonra yazılımdaki basit bir "if-else" hatası yüzünden (veya ters bağlanmış bir kablo yüzünden) milyonlarca dolarlık projenin çöpe gitmesidir. Uzayda tamirci çağıramazsınız (Hubble hariç).
Bu nedenle uydu projelerinin süresinin **en az yarısı (%50)** tasarıma değil, Test ve Doğrulamaya (Verification & Validation - V&V) ayrılır. "Test what you fly, fly what you test" (Ne uçuracaksan onu test et, neyi test ettiysen onu uçur) endüstrinin altın kuralıdır.

## 3. Neden Önemlidir?
* **Beklenmeyen Durumlar (Corner Cases):** Batarya voltajı tam kameranın fotoğraf çektiği an kritik seviyeye düşerse yazılım ne yapacak? Çökecek mi, yoksa düzgünce kamerayı kapatıp Safe Mode'a mı geçecek? Bunlar ancak simülasyonla görülebilir.
* **Yazılım Onayı (Software Qualification):** Bir uydunun yazılımı laboratuvarda günlerce aralıksız çalışıp "Çökmediğini" kanıtlamadan uçağa bindirilemez.

## 4. Temel Kavramlar ve İlgili Dokümanlar
* **Donanım Dağıtık Testi:**
  - [FlatSat (Masaüstü Uydu)](flatsat.md)
* **Döngüde Donanım / Yazılım Testleri:**
  - [HIL ve SIL Testleri (Hardware/Software-in-the-Loop)](hil-sil-testing.md)
* **Görev Kanıtlama Testi:**
  - [Day-in-the-Life (DITL) Testi](day-in-the-life.md)

## 5. Test Felsefesi (V-Model)
Sistem Mühendisliği [V-Modelinde](../01-systems-engineering/v-model.md) tanımlandığı gibi, testler en küçük parçadan başlar, en büyüğe doğru birleşir:
1. **Birim Testleri (Unit Test):** Yazılımdaki tek bir fonksiyonun (Örn: CRC hesaplama) doğruluğu test edilir.
2. **Fonksiyonel Testler:** Tek bir kartın (Örn: Sadece EPS kartının) masaüstünde güç verilerek ölçümleri yapması test edilir.
3. **Entegrasyon Testleri:** İki kartın (OBC ve EPS) birbirine bağlanıp I2C üzerinden düzgün haberleşip haberleşmediği test edilir.
4. **Sistem Testleri (FlatSat / DITL):** Uydunun tamamının bir orkestra gibi birlikte çalışması test edilir.

## 6. Sık Yapılan Hatalar
* "Zamanımız kalmadı, bu özelliği test etmeyelim nasıl olsa kod doğru görünüyor" demek. Uzay tarihinde kaybedilen uyduların büyük çoğunluğu, "test edilmesine gerek duyulmayan" o ufak değişiklikler yüzünden kaybedilmiştir. (Örn: Ariane 5 roketinin çöküşü).
* Test sırasında hata çıktığında, "kapatıp açalım düzeldi" deyip hatanın (Root Cause) kök nedenini araştırmamak. O hata uzayda kesinlikle tekrar karşınıza çıkacaktır.
