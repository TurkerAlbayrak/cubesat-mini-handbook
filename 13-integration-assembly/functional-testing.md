# Fonksiyonel ve Kapsamlı Testler (Functional Testing - CPT / FPT)

## 1. Amaç
Uydunun tüm parçaları birleştirilip "Uçuşa Hazır (Flight Ready)" kapalı bir kutu haline getirildikten sonra (Button-up), yazılımın ve donanımın gerçekten beklenen temel işlevleri (Örn: Kameraların çalışması, bataryanın dolması) sağlayıp sağlamadığını doğrulamak.

## 2. Test Sınıflandırması
Entegrasyon bittikten sonra iki tür ana test koşulur:
1. **CPT (Comprehensive Performance Test - Kapsamlı Performans Testi):** Uydunun her hücresi, her sensörü, her hafıza birimi sonuna kadar zorlanarak test edilir. Genellikle uydu TVAC (Termal Vakum) veya Titreşim testine GİRMEDEN ÖNCE yapılır. Bu, uydunun "Sağlıklı" olduğunun referans noktasıdır (Baseline).
2. **FPT (Functional Performance Test - Fonksiyonel Performans Testi):** CPT'nin çok daha kısa ve hızlı versiyonudur (Al-Bypass). Uydu Shaker'da (Titreşim Masası) sarsıldıktan HEMEN SONRA yapılır. Amaç uydunun sarsıntıdan dolayı bozulup bozulmadığını anlamaktır (Sadece ana fonksiyonlara bakılır).

## 3. Test İçerikleri (Alınacak Ölçümler)

Uydu kapalı bir kutu olduğu için, içerideki duruma sadece gövdedeki Test Portları (Umbilical) veya Kablosuz Telemetri (RF) üzerinden bakılabilir.

### A. Aliveness (Canlılık) Testi
* RBF pini çıkarılır (Veya Umbilical üzerinden güç verilir).
* Uydu uyanır uyanmaz radyosundan bir "Ping" veya "Beacon" atıyor mu? Eğer atıyorsa uydu hayattadır.

### B. Sensör Sağlık Testi
* Sensör füzyonu verileri okunur. Kapalı odada duran uydu, Güneş sensöründen `0` değerini, sıcaklık sensörlerinden `~22°C` (Oda sıcaklığı) okumalıdır. Eğer içeriden `150°C` geliyorsa, sensör titreşimde kopmuştur (Açık devre).

### C. EPS ve Batarya Testi
* Güneş panellerine stüdyo spot ışıkları (Solar Simulator) tutulur. Pillerin şarj olduğu (Amper artışı) telemetriden gözlenir.
* Bütün güç tüketen aletler (Kamera, Radyo, Isıtıcılar) aynı anda açılır (Stress Test). Batarya voltajının aniden çöküp çökmediği kontrol edilir.

### D. Fit-Check (Mekanik Sığma Testi)
* Uydunun gövdesindeki son cıvatalar da torklanıp mühürlendikten sonra, fiziksel bir P-POD'un (Fırlatıcı tüp) "Sahte / Dummy" bir modelinin içine (Test-POD) elle kaydırılır. 
* Eğer uydu Test-POD'un içinde sıkışırsa veya kapak kapanmazsa, fırlatıcı şirketin standartlarından geçemez (Geri dönüp vidaları tıraşlamak veya yapıyı düzeltmek gerekir).

**CPT Geçti/Kaldı (Pass/Fail) Kriterleri Örnek Matrisi:**
| Test Edilen Alt Sistem | Uygulanan Durum | Başarı Kriteri (Pass) | Hata Kriteri (Fail) |
| :--- | :--- | :--- | :--- |
| **OBC / İletişim** | Ping Komutu Atılır | Ping'e < 1 sn içinde ACK dönülmesi | Zaman Aşımı (Timeout), Bozuk CRC |
| **EPS / Güç** | 2A Payload Açılır | Voltaj dalgalanması < %5 olmalı | OCP tetiklenip gücün kesilmesi |
| **ADCS / Sensör** | Karanlık ortam | Güneş sensörü değeri: 0 LUX | Okunan değerin > 10 LUX olması |
| **Mekanik (Fit)** | Test-POD içine itme | Serbestçe kayıp kapak kapanmalı | Sıkışma, takılma, yayın gerilmemesi|

## 4. Sık Yapılan Hatalar
* Titreşim veya TVAC testinden sonra FPT (Fonksiyonel Test) yaparken "Nasıl olsa çalışıyor" deyip bazı adımları atlamak (Skipping steps). Bazen kopan bir I2C kablosu normalde belli olmaz, sadece belirli bir kamerayı açmaya çalıştığınızda sistemi kilitler. Tüm fonksiyonlar %100 test edilmelidir.
* Test Portunu (Umbilical) uçuşta uydunun üstünde bırakmak. Eğer RBF pini veya test kabloları fırlatmadan önce (Pre-launch) çıkarılmazsa görev başarısız olur.
