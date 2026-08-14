# FlatSat (Masaüstü Uydu)

## 1. Amaç
Uydunun tüm elektronik kartlarını ve görev yüklerini, fiziksel bir şasi (Kutu) içine sıkıştırmadan, geniş bir masanın üzerine sererek birbirine bağlamak ve uçuş yazılımının/donanımının tüm sistemle entegre testlerini yapabilmek.

## 2. Nedir?
FlatSat (Düz Uydu), uydunuzun "İç organlarının" masaya yayılmış halidir. 
CubeSat'ın içi o kadar küçüktür ki, kartları üst üste taktığınızda (Stack), en alttaki kartın üzerindeki bir pine osiloskop probu değdiremezsiniz. Bir lehim koptuğunda veya voltaj ölçmek istediğinizde tüm uyduyu sökmeniz gerekir.
Bu yüzden mühendisler, uçuş modelinden (Flight Model) tamamen farksız çalışan, ancak donanımları uzun şerit kablolarla veya özel genişletici kartlarla (Extender Boards) bir masaya yayılmış bir "Test Uydusu (FlatSat)" kurarlar.

## 3. FlatSat'ın Mimari Şeması (HIL Entegrasyonu)

```mermaid
graph TD
    subgraph Simülasyon_Bilgisayarı [HIL Simülatör (Örn: MATLAB)]
        Orb[Yörünge Mekaniği]
        Mag[Manyetik Alan Modeli]
        Sun[Güneş Açısı Modeli]
    end

    subgraph FlatSat_Masası [Fiziksel Donanımlar (FlatSat)]
        OBC[OBC (Gerçek Uçuş Bilgisayarı)]
        EPS[EPS Kartı]
        ADCS[ADCS Kartı]
        Radio[S-Band Telsiz]
    end

    Orb -->|I2C Mock Sensör Verisi| ADCS
    Mag -->|Manyetometre Verisi| ADCS
    Sun -->|Programlanabilir Güç Kaynağı| EPS
    ADCS -->|Manyetotorquer Sürme PWM| Orb
    OBC <-->|SPI/I2C Veriyolu| ADCS
    OBC <-->|UART| Radio
```

## 4. FlatSat'ın Faydaları
* **Yazılım Geliştirme:** Uçuş yazılımı (Flight Software) ekibi kodlarını yazar yazmaz doğrudan FlatSat'a yükler. Yazılım, sanki uzaydaymış gibi EPS'yi, ADCS'i ve Kamerayı yönetmeye çalışır.
* **Hata Ayıklama (Debugging):** Uydunun herhangi bir yerinde sorun çıktığında, mantık analizörleri (Logic Analyzer) ve osiloskoplar kartların her pinine kolayca bağlanabilir.
* **Test Like You Fly:** FlatSat, uydunun klonudur. Uzaya atılacak uydu temiz odada paketlendiğinde (Artık dokunulamaz olduğunda), eğer yazılıma son dakika güncellemesi (Patch) atılacaksa, o yama **ÖNCE FlatSat'a** yüklenir. Eğer FlatSat çökerse, yama uzaya ASLA gönderilmez.

## 4. FlatSat Kurulum Prensipleri
* **Gerçek Donanım, Sahte Çevre:** EPS kartınız gerçektir, ancak güneş paneli yerine masada duran programlanabilir Güç Kaynakları (Power Supply) güneş ışığını taklit eder (SAS - Solar Array Simulator). ADCS gerçektir, ama sensörlerine veri basan bir simülasyon bilgisayarı (Bkz: [HIL Testi](hil-sil-testing.md)) vardır.
* **Statik Elektrik Koruması (ESD):** FlatSat açıkta duran hassas kartlardan oluştuğu için, mutlaka ESD korumalı (Antistatik) özel masalarda kurulmalı ve çalışan mühendisler bileklik (ESD Wrist Strap) takmalıdır. Aksi halde kazara dokunulan bir çip statik elektrikle yanabilir.
* **Kesintisiz Çalışma:** İyi bir FlatSat, aylar boyunca (7/24) elektrikte kalır. Uzun süreli bellek sızıntıları (Memory Leak) veya zaman aşımı (Overflow) hataları bu sayede yakalanır.

## 5. Sık Yapılan Hatalar
* **Kablo Direnci Yanılgısı:** FlatSat masasında kartları birbirine bağlamak için uzun (Örn: 30 cm) şerit kablolar (Jumper) kullanmak. Gerçek uyduda bu mesafe 2 cm'dir. Uzun kablolarda I2C veya SPI sinyalleri kapasitif yükten dolayı bozulur ve FlatSat sürekli hata verir (Gerçek uyduda hata olmasa bile). Kablolar mümkün olan en kısa boyda tutulmalıdır.
* Uzaya gidecek asıl uçuş modelini (Flight Model) FlatSat olarak masada aylarca yıpratmak. FlatSat için her zaman "Mühendislik Modeli (Engineering Model - EM)" adı verilen aynı tasarıma sahip ayrı bir donanım seti ayrılmalıdır.
