# Boot Süreci (Boot Process)

## 1. Amaç
Uydunun uzaya fırlatıldığı (Deployment) andan veya bir hata sonucu yeniden başladığı (Reset) andan itibaren, uydunun tekrar sağlıklı ve iletişim kurabilir hale gelme adımlarını (Boot Sequence) güvenli bir şekilde tasarlamak.

## 2. Nedir?
Uçuş bilgisayarı (OBC) enerjilendiğinde doğrudan ana işletim sistemine ve görevlerine başlamaz. Öncesinde donanımı test ettiği, hangi yazılım imajını yükleyeceğine karar verdiği ve kritik arızaları denetlediği bir **Bootloader (Önyükleyici)** süreci çalışır.

## 3. Uzay Tipi Bootloader Mimarisi

Ticari sistemlerin aksine uzay sistemlerinde Bootloader çok daha kritiktir (Çünkü hata durumunda müdahale edecek insan yoktur). Tipik süreç:

1. **Power-On Reset (POR):** EPS, OBC'ye enerji verir.
2. **First Stage Bootloader (ROM):** İşlemcinin içindeki, silinemeyen donanımsal bootloader çalışır. Görevi, hemen sonraki Bootloader kodunu Flash bellekten RAM'e çekmektir.
3. **Second Stage Bootloader (SSB):** Uçuş yazılımı ekibinin yazdığı asıl kod. Görevleri şunlardır:
   * **Donanım Doğrulaması:** RAM düzgün çalışıyor mu? Harici hafızalar yerinde mi?
   * **İmaj Seçimi:** Harici Flash'ta birden fazla Uçuş Yazılımı İmajı (Flight Software Image) bulunur (Örn: `GOLDEN_IMAGE`, `IMAGE_1`, `IMAGE_2`). Bootloader, hangisinin sağlam olduğunu CRC kontrolü yaparak tespit eder.
   *Eğer `IMAGE_2` yüklenirken uydu kilitlenip reset atıldıysa, Bootloader bir önceki kararlı sürüme (`IMAGE_1`) veya fabrikadan çıkan, asgari özellikleri içeren `GOLDEN_IMAGE`'a döner (Fallback mechanism).*
4. **Application Jump:** Sağlam uçuş yazılımı imajı RAM'e yüklenir ve program o adrese atlar (Jump). Uydu "uyanmış" olur.

```mermaid
graph TD
    A[Power On Reset] --> B[First Stage Bootloader]
    B --> C[Second Stage Bootloader]
    C --> D{IMAGE_2 CRC<br/>Geçerli mi?}
    D -- Evet --> E[IMAGE_2'yi Yükle]
    D -- Hayır --> F{IMAGE_1 CRC<br/>Geçerli mi?}
    F -- Evet --> G[IMAGE_1'i Yükle]
    F -- Hayır --> H[Kritik Hata! GOLDEN_IMAGE Yükle]
    E --> I[Application Jump<br/>Flight Software Başlıyor]
    G --> I
    H --> I
    
    style H fill:#f44336,stroke:#b71c1c,color:white
```

## 4. Boot Süresindeki Zaman Kısıtları (Timers)

Fırlatıcı standartlarına göre, uydu roketi terk ettikten sonra (Deployment Switch'ler kapandıktan sonra):
* **İlk 30 veya 45 Dakika Sessizlik Kuralı:** Uydunun ana işlemcisi boot edebilir, ancak uydunun **hiçbir anten açma (Deployment) işlemi yapmaması ve radyodan hiçbir RF sinyali yaymaması** KESİN kuraldır. Roketle çarpışmayı engellemek içindir.
* Yazılım boot eder, sayacı başlatır, 45 dakika sadece dinler ve bekler. 45. dakika dolunca Anten açma (Burn wire) komutunu tetikler ve "Ben buradayım" (Beacon) sinyalini yaymaya başlar.

## 5. Sık Yapılan Hatalar
* **Golden Image Bırakmamak:** Havadan Güncelleme (OTA - Over The Air Update) yaparken yeni gönderilen yazılım çökerse ve Bootloader eski güvenli bir sürüme (Golden) dönemezse, uyduyu (Brick) tuğlaya çevirmiş olursunuz.
* **Sessizlik Kuralını (Timer) RAM'de Tutmak:** Uydu 40. dakikadayken radyasyondan dolayı reset yerse ve süre bilgisi RAM'de tutulduğu için silinirse, uydu tekrar baştan 45 dakika saymaya başlar. Sürekli reset yiyen bir uydu, antenini asla açamaz. Bu tür kritik sayaçlar kalıcı belleklerde (EEPROM, MRAM) güncellenerek tutulmalıdır.
