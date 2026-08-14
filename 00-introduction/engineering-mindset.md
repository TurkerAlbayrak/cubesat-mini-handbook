# Uzay Mühendisliği Zihniyeti (Engineering Mindset)

## 1. Amaç
Takım üyelerinin, geleneksel tüketici elektroniği veya yazılım geliştirme süreçlerinden farklı olarak, uzay projelerinde sahip olmaları gereken **hata tolere etmeyen (fault-intolerant) veya hatadan kurtulabilen (fault-tolerant)** düşünce yapısını benimsemesi.

## 2. Neden Önemlidir?
Uyduyu yörüngeye fırlattıktan sonra yanına gidip "reset tuşuna" basamazsınız, bozulan bir entegreyi havya ile değiştiremezsiniz veya bir kabloyu tak-çıkar yapamazsınız. Bir hata, milyonlarca liralık projenin ve yıllarca süren emeğin uzay çöpüne dönüşmesine neden olabilir.

## 3. Uzay Mühendisliği Prensipleri

### A. Test What You Fly, Fly What You Test
(Uçuracağını test et, test ettiğini uçur)
* **Anlamı:** Yörüngeye gidecek cihazın (Flight Model) aynısını veya uçuşa eşdeğer modelini (Engineering Model) yer yüzünde tüm zorlu koşullar altında test etmelisiniz. Test senaryosu ile uçuş senaryosu birebir aynı olmalıdır.
* **Hata Örneği:** Yazılımın son versiyonunu uydunun içerisine yükleyip "zaten bir önceki versiyonda test etmiştik, sadece küçük bir bug düzelttim" diyerek fırlatmaya göndermek.

### B. Single Point of Failure (Tek Nokta Hatası)
* **Anlamı:** Sistemin çökmesine neden olabilecek ve yedeği (redundancy) olmayan her bir bileşen "Single Point of Failure (SPOF)" olarak adlandırılır. Mümkün olduğunca SPOF'ları ortadan kaldırmak hedeflenir.
* **Örnek:** Eğer uyduda tek bir batarya varsa ve o bataryanın hücresi bozulursa, uydu ölür. Bu bir SPOF'tur. Mühendis bunu önlemek için kritik sistemleri yedeklemelidir (Redundancy).

### C. Margin (Güvenlik Payı)
* **Anlamı:** Mühendislik hesaplarında her zaman beklenmeyen durumlar için pay bırakılmalıdır. 
* **Örnek:** Uydunun harcayacağı güç 10 Watt hesaplandıysa, güneş panellerini tam 10 Watt üretecek şekilde seçemezsiniz. %20 - %30 Margin (pay) bırakarak 13 Watt üretecek bir sistem tasarlamalısınız.

### D. Interface Control (Arayüz Kontrolü)
* **Anlamı:** Takım içindeki problemlerin %90'ı alt sistemlerin birbiriyle konuştuğu "arayüzlerde" çıkar. Donanımcı pin'i 3.3V bekler, diğeri 5V gönderir; yazılımcı Big-Endian veri bekler, sensör Little-Endian gönderir. 
* **Çözüm:** Her bir arayüz, ICD (Interface Control Document) adı verilen belgelerle kayıt altına alınmalı ve her iki taraf bu belgeye sadık kalmalıdır.

### E. Traceability (İzlenebilirlik)
* **Anlamı:** Tasarımdaki her bir kablonun, her bir satır kodun, her bir vidanın "Neden orada olduğu" bir gereksinime (Requirement) bağlanabilmelidir. "Ben bunu böyle daha iyi olur diye koydum" uzay mühendisliğinde geçerli bir sebep değildir.

### F. Worst-Case Analysis (En Kötü Durum Analizi)
* **Anlamı:** Sistem "nominal" koşullarda çalışabilir, ama uzay nominal değildir. 
* Güneş tutulması (Eclipse) maksimum sürdüğünde batarya dayanacak mı?
* Güneşte en uzun süre kalındığında işlemci sıcaklıktan kapanacak mı?
* Sensörlerin tamamı gürültülü veri gönderdiğinde yazılım çökecek mi?
Tasarım "En Kötü Duruma" göre yapılır.

## 4. Takım Olarak Nasıl Çalışmalıyız?
* **"Varsaymayın, Doğrulayın":** Bir modülün çalışacağını varsaymayın, datasheete bakın ve sonra fiziksel olarak test edin.
* **Dokümantasyon yapın:** Hafızanıza güvenmeyin. Kararlarınızı bu repository'e yazın.
* **Review (Gözden Geçirme) Kültürü:** Yaptığınız tasarımı veya kodu mutlaka bir takım arkadaşınıza inceletin (Peer Review). Kimse mükemmel değildir. 
