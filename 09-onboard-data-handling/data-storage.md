# Veri Depolama Stratejisi (Data Storage Strategy)

## 1. Amaç
Uydunun ürettiği farklı tiplerdeki (Farklı boyut ve önceliklerdeki) verilerin, uygun hafıza birimlerine (RAM, Flash, SD Kart) doğru stratejilerle dağıtılmasını sağlamak.

## 2. Nedir?
Uyduda üretilen her veri eşit önemde değildir. Örneğin:
* **Uydunun State'i (Safe/Nominal):** O an bilinmesi gereken, saniyede bir okunan ancak uydu resetlendiğinde asla unutulmaması gereken 1 baytlık çok kritik bir veridir.
* **Kamera Görüntüsü (Payload):** 5 Megabayt boyutundadır. Kaybedilirse (Bozulursa) sadece görev (para) kaybedilir, uydu kaybedilmez (Kritiklik düşüktür).

Bu verileri aynı yere kaydetmek (ikisini de SD Karta veya ikisini de EEPROM'a yazmak) mühendislik hatasıdır.

## 3. Depolama Katmanları (Storage Tiers)

OBDH mimarisinde veri depoları üçe ayrılır:

### Tier 1 (Kritik ve Hızlı)
* **Donanım:** SRAM (Dahili) ve FRAM / MRAM
* **Özellikler:** Elektrik kesilince (SRAM'de) silinir veya MRAM'de kalır. Sınırsız yazma ömrü vardır. Boyutu çok küçüktür (Kilobaytlar seviyesi).
* **Neler Saklanır?** RTOS Task yığınları (Stacks), Değişkenler, Sensörlerin anlık okunan değerleri, State Machine durumu, Boot sayaçları. 

### Tier 2 (Orta Hacimli, Kalıcı ve Dayanıklı)
* **Donanım:** SPI NOR Flash (Örn: 16 MB - 64 MB)
* **Özellikler:** Radyasyona ve titreşime karşı son derece dayanıklıdır. Dosya sistemi (LittleFS) kurulabilir. Ancak yazma ömrü (100.000 cycle) sınırlıdır ve yazması görece yavaştır.
* **Neler Saklanır?** Uçuş Yazılımı İmajları (Golden, Image 1, Image 2), Konfigürasyon Dosyaları (ICD Parametreleri), Housekeeping (HK) Telemetri logları, Hata Logları (Error Logs).

**Örnek 16MB NOR Flash Hafıza Haritası (Memory Map):**
```text
| Start Addr | End Addr   | Size  | Content                    |
|------------|------------|-------|----------------------------|
| 0x00000000 | 0x0001FFFF | 128KB | Bootloader (Read-Only)     |
| 0x00020000 | 0x0021FFFF | 2MB   | Golden Image (FSW Backup)  |
| 0x00220000 | 0x0041FFFF | 2MB   | FSW App 1 (Active)         |
| 0x00420000 | 0x0061FFFF | 2MB   | FSW App 2 (Update Slot)    |
| 0x00620000 | 0x00FFFFFF | 9.8MB | LittleFS (Logs & Configs)  |
```

### Tier 3 (Yüksek Hacimli, Görev Yükü Verisi)
* **Donanım:** eMMC veya SD Kart (Gigabaytlar seviyesinde)
* **Özellikler:** Uzay şartlarında (Titreşim, Radyasyon) bozulmaya/kilitlenmeye (Latch-up) çok müsaittir. Mutlaka yedekli (Dual) kullanılmalıdır.
* **Neler Saklanır?** Kamera görüntüleri, Radar verileri, Çok yüksek frekanslı (10 Hz) ADCS sensör dump'ları. (Yani, bozulduğunda uyduyu düşürmeyecek ama görevi oluşturan büyük veriler).

## 4. Yazma Ömrü (Wear Leveling) Yönetimi
Flash (EEPROM/NOR) tabanlı hafızalara her saniye aynı adrese veri yazarsanız, o adres birkaç gün içinde fiziksel olarak ölür (Bad block). 
Uyduda telemetri verisini (Her saniye değişen bir veri) doğrudan EEPROM'a yazamazsınız. 
**Çözüm:** Veri SRAM'de biriktirilir (Buffer). Ancak buffer dolduğunda (Örn: 1 saatte bir) Toplu (Chunk) olarak Flash'a (Dosya sistemine) yazılır. (Eğer 1 saat dolmadan uydu reset atarsa, son 1 saatlik log kaybedilir, bu kabul edilebilir bir risktir).

## 5. İlgili Dokümanlar
* Yazılım katmanında bu birimlerin nasıl kontrol edildiği: [OBC Hafıza](../05-obc/memory.md) ve [OBC Depolama](../05-obc/storage.md)
* Dosyaların bozulmadan nasıl tutulacağı: [Filesystem](filesystem.md)
