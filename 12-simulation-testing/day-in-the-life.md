# Day-in-the-Life (DITL) Testi

## 1. Amaç
Uydunun uzaydaki "Sıradan bir gününü" (veya tüm yaşam döngüsünü), fırlatmadan başlayıp görev sonuna kadar laboratuvar ortamında kesintisiz (End-to-End) olarak simüle etmek.

## 2. Nedir?
Uydunun tekil kartları test edildi, yazılımı HIL ile onaylandı, FlatSat masasında her şey tıkır tıkır çalışıyor. Peki hepsi birleşip ardışık bir senaryoda çalışacak mı?
Day-in-the-Life (Hayatından Bir Gün) testi, sistem mühendisliğinin Final Sınavıdır. Tüm ekip laboratuvarda toplanır ve senaryo başlatılır.

## 3. Örnek bir DITL Senaryosu
Test, genellikle gerçek zamanlı (1:1) işletilir (Yani 24 saatlik uzay simülasyonu dünyada 24 saat sürer).

**Standart Bir LEO Yörünge Döngüsü (Sequence Diagram):**
```mermaid
sequenceDiagram
    participant Sun as Güneş (Simülatör)
    participant EPS as Elektrik Güç Sistemi
    participant OBC as Ana İşlemci
    participant GS as Yer İstasyonu

    Sun->>EPS: Güneş Işığı Başlar (AOS)
    EPS->>OBC: Piller Şarj Oluyor (Batarya %90)
    OBC->>OBC: Görev Yükü Kamerası Isıtıcılarını Aç
    GS->>OBC: Telemetri İsteği (Ping)
    OBC-->>GS: HK Paketi Gönderildi
    GS->>OBC: Fotoğraf Çek Komutu
    OBC->>OBC: Fotoğraf Çekiliyor ve Kaydediliyor...
    Sun-->>EPS: Ufkun Altına İniş (Gölge - Eclipse)
    EPS->>OBC: Pillerden Deşarj Başladı
    OBC->>OBC: Yüksek Güç Tüketen Modülleri Kapat (Power Save)
```

* **T+0 (Launch):** Uydu kapalıdır. Bataryalardan güç kesiktir. (P-POD switchleri basılı).
* **T+45 Dk (Deployment):** Switchler açılır. OBC uyanır. Güneş paneli açılma komutları gönderilir.
* **T+60 Dk (Detumbling):** ADCS devreye girer, B-Dot algoritması (Simülasyon üzerinden) çalıştırılır.
* **T+120 Dk (First Pass):** Yer istasyonu (RF zayıflatıcılar kablolar üzerinden uydunun radyosuna bağlanmıştır) uyduya ping atar. İlk telemetri indirilir. (Mühendisler kutlar!).
* **T+10 Saat (Payload Ops):** Uyduya "Kamerayı aç ve fotoğraf çek" komutu yollanır. Simülatör kameraya sahte bir fotoğraf besler. Uydu bunu depolar.
* **T+12 Saat (Eclipse):** Güç kaynakları (SAS) kapatılır (Uydu gölgeye girmiş gibi). Sistemin bataryadan düzgün beslenip beslenmediği, ısıtıcıların (Heaters) termostat mantığıyla devreye girip girmediği gözlenir.
* **T+18 Saat (Fault Injection):** Sisteme kasten hata enjekte edilir (Örn: I2C hattı kısa devre yaptırılır). Beklenti, FDIR (Hata Yönetim) sisteminin bu hatayı yakalayıp uydunun Safe Mode'a geçmesi ve yer istasyonundan kurtarma (Recovery) beklemesidir.

## 4. DITL Test Kuralları
* **Eller Havaya (Hands-off):** Test başladıktan sonra, uydunun donanımına KESİNLİKLE fiziksel olarak müdahale edilemez, kablo çekilip takılamaz, kod yeniden derlenip yüklenemez (Flash atılamaz). Bir şey bozulursa, "Sanki uydu 600 km yukarıdaymış gibi" sadece yer istasyonu telsizi (Telekomut) üzerinden müdahale edilebilir. Eğer uydu telsizden cevap vermiyorsa, test BAŞARISIZ (Failed) sayılır ve baştan başlanır.
* **Gerçekçilik:** Yer istasyonu simülasyonunda, uydu eğer ufkun altındaysa (Pass bitmişse) mühendislerin komut atması fiziksel olarak (yazılımla) engellenmelidir. Uydunun kendi kendine hayatta kalması (Autonomy) test edilmelidir.

## 5. Sık Yapılan Hatalar
* "Süremiz daraldı, 24 saatlik testi 2 saatte hızlandırılmış (Fast-forward) yapalım." Hızlandırılmış testlerde pillerin ısınma eğrileri (Thermal mass), bellek dolum hızları ve güneş/gölge geçişlerindeki yavaş bozulmalar (Drift) GÖRÜLEMEZ. Uzayda hızlandırılmış zaman yoktur.
* DITL testinden başarıyla geçtikten sonra "Şu ufak kod hatasını da düzeltelim" deyip yazılımı güncellemek. Herhangi bir satır kod değiştirilirse, DITL testinin tamamen BAŞTAN (Regression Test) yapılması zorunludur.
