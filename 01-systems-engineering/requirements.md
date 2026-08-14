# Gereksinim Mühendisliği (Requirements Engineering)

## 1. Amaç
Sistemin ne yapması gerektiğini açık, net, test edilebilir ve izlenebilir ifadelerle tanımlama sürecini anlatmak.

## 2. Nedir?
Gereksinim (Requirement), bir sistemin sağlaması gereken fonksiyonel (ne yapacak?) veya performans (ne kadar iyi yapacak?) özelliğini belirten, zorunluluk ifade eden ("shall" / "olmalıdır") bir cümledir.

Gereksinimler sistem hiyerarşisine göre yukarıdan aşağıya (Top-Down) akar:
1. Paydaş/Müşteri Gereksinimleri (Stakeholder Needs)
2. Görev Gereksinimleri (Mission Requirements)
3. Sistem Gereksinimleri (System Requirements)
4. Alt Sistem Gereksinimleri (Subsystem Requirements)
5. Bileşen/Birim Gereksinimleri (Component Requirements)

## 3. Neden önemlidir?
* **"Ne" vs "Nasıl":** İyi bir gereksinim sistemin **ne** yapması gerektiğini söyler, **nasıl** yapacağını (tasarımı) söylemez. Tasarım mühendisin işidir.
* Eğer bir özellik gereksinim olarak yazılmamışsa, o özellik o uyduda olmak zorunda değildir.
* Testler gereksinimlere göre yazılır. "Bu gereksinimi karşılıyor muyuz?" sorusuna test raporuyla "Evet" denir (Verification).

## 4. İyi Bir Gereksinim Nasıl Yazılır?

Her gereksinim şu özelliklere sahip olmalıdır:
* **Açık (Clear):** Yoruma açık olmamalıdır.
* **Ölçülebilir/Test Edilebilir (Verifiable):** Kanıtlanabilmelidir.
* **Zorunlu (Shall):** Uydu standartlarında "shall" (yapmalıdır/etmelidir) zorunluluğu, "should" (yapması tavsiye edilir) hedefi, "will" (gelecekte olacak) bir durumu belirtir. Daima **"shall"** ("-malıdır") kullanılır.

| Kelime | Anlamı (Uzay Standardı) | Örnek |
| :--- | :--- | :--- |
| **Shall** | Kesin Zorunluluk (Requirement) | Uydu, kütlesi 1.33 kg'ı geçmemelidir (shall not exceed). |
| **Should** | Tavsiye / Hedef (Goal) | Güç tüketimi 5W altında tutulmalıdır (should be kept). |
| **Will** | Gelecek / Durum Bildirimi | Roket, uyduyu 400 km yörüngeye bırakacaktır (will deploy). |
| **May** | İzin / Opsiyon | SD kart yerine eMMC kullanılabilir (may be used). |

* **Tek (Singular):** Bir cümlede "ve", "veya" ile bağlanan iki farklı gereksinim olmamalıdır.

### ❌ Kötü Gereksinim Örneği
> "Uydu çok hızlı bir şekilde Dünya'nın fotoğrafını çekmeli ve bilgisayara kaydetmelidir."
*Neden kötü?* "Çok hızlı" ölçülemez. İki eylem (çekmek ve kaydetmek) tek cümlede. "Bilgisayar" tasarım detayına iniyor.

### ✅ İyi Gereksinim Örneği
> **SYS-REQ-001:** Uydu, yörüngeden saniyede en az 5 kare fotoğraf çekebilmelidir.
> **SYS-REQ-002:** Uydu, çektiği fotoğrafları dahili hafızasında depolamalıdır.

## 5. Gereksinim Tipleri
1. **Functional (Fonksiyonel):** Sistemin yapması gereken bir eylem. (Örn: "Uydu, antenini açmalıdır.")
2. **Performance (Performans):** Eylemin kalitesi. (Örn: "Uydu, antenini 3 saniye içinde açmalıdır.")
3. **Constraint (Kısıt):** Dışarıdan dayatılan limit. (Örn: "Uydu kütlesi 1.33 kg'ı geçmemelidir." veya "Yazılım C dilinde yazılmalıdır.")
4. **Environmental (Çevresel):** (Örn: "Sistem, -20C ile +60C arasında operasyonel olmalıdır.")

## 6. Sık Yapılan Hatalar
* **Over-constraining (Aşırı Kısıtlama):** Tasarımı gereksinimin içine yazmak. (Örn: "Batarya lityum iyon olmalıdır" yerine "Batarya X kapasite sağlamalıdır" yazın. Belki mühendis NiCd seçecek?)
* **Test edilemeyen kelimeler kullanmak:** "Hızlı, yeterli, güzel, sağlam, dayanıklı" gibi kelimelerin mühendislikte yeri yoktur. Değer ve tolerans verin.
