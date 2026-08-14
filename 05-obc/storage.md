# Veri Depolama (Data Storage)

## 1. Amaç
Görev yüklerinden (Kamera, Sensör) ve uydunun kendi telemetrisinden kaynaklanan yüksek hacimli verilerin nerede ve nasıl depolanacağını açıklamak.

## 2. Nedir?
Uçuş bilgisayarının üzerindeki SRAM veya NOR Flash'lar megabayt (MB) boyutlarındadır ve işletim sistemi/çalışma anı değişkenleri için kullanılırlar. Ancak bir kamera günde gigabaytlarca (GB) veri üretebilir. Bu verileri yer istasyonuna indirene kadar güvenle depolamak için ayrı donanımlar kullanılır (Mass Storage).

## 3. Depolama Teknolojileri

### A. SD Kartlar / MicroSD
* **Kullanımı:** CubeSat'larda en yaygın, en ucuz ve en kolay entegre edilen çözümdür. OBC üzerinde genellikle SPI veya SDIO veri yoluyla okunurlar.
* **Uzay Uyumu:** Ticari SD kartlar uzayda genellikle çalışır ancak içlerindeki entegre (Controller) radyasyondan kilitlenmeye çok müsaittir.
* **Donanımsal Koruma:** SD kartın besleme hattına (3.3V) mutlaka bir **eFuse / Load Switch** (Akım korumalı anahtar) konmalıdır. Radyasyondan dolayı kart kilitlenirse (Stuck), OBC onun gücünü kesip açarak donanımsal reset atabilmelidir.

### B. eMMC (Embedded Multi-Media Controller)
* Bir SD kartın PCB'ye doğrudan lehimlenen entegre halidir.
* **Avantajı:** SD kartlar titreşim testinde (Vibration) yuvalarından fırlayabilir. eMMC lehimli olduğu için mekanik olarak çok daha güvenilirdir.
* CubeSat'larda artık SD kart yerine eMMC kullanımı best-practice (en iyi pratik) haline gelmiştir.

### C. NAND Flash Çipleri
* Çok yüksek hızlı ve güvenilirdir, ancak yazılım tarafında bad-block management (Bozuk blok yönetimi) yapmak gerektiği için yazılım karmaşıklığı getirir. (SD Kartlarda bu işlem kartın içindeki kontrolcü tarafından yapılır).
* **Wear Leveling (Aşınma Dengeleme):** Flash belleklerin her hücresinin bir yazma/silme ömrü vardır (Örn: 100.000 kez). Logları hep aynı adrese (0x0000) yazarsanız o sektör kısa sürede yanar ve bozulur. Dosya sistemi (LittleFS gibi) verileri fiziksel olarak sürekli farklı sektörlere dağıtarak (Wear Leveling) çipin ömrünü uzatır.

**Basit Wear Leveling Mantığı (C Kodu):**
```c
uint32_t current_write_address = 0x0000;
#define FLASH_SECTOR_SIZE 4096
#define MAX_FLASH_ADDRESS 0x1000000 // 16MB

void Write_Telemetry_Log(uint8_t* data) {
    // Veriyi şu anki sektöre yaz
    Flash_Write(current_write_address, data);
    
    // Bir sonraki log için adresi kaydır (Aynı yeri yıpratma)
    current_write_address += FLASH_SECTOR_SIZE;
    
    // Sona ulaşıldığında başa dön (Circular / Wear Leveling tabanlı)
    if(current_write_address >= MAX_FLASH_ADDRESS) {
        current_write_address = 0x0000;
        // Not: Gerçek bir FSW'de LittleFS kullanıldığı için bu işlemi manuel yapmazsınız.
    }
}
```

## 4. Dosya Sistemi Seçimi (Filesystem)
Depolanan veriler sektörlere doğrudan ham (RAW) yazılmak yerine genellikle bir dosya sistemiyle (`.jpg`, `.txt`) tutulur.

* **FATFS (FAT32):** Ticari dünyada standarttır ama uzay için **çok tehlikelidir**. Neden? Çünkü dosya sisteminin beyni olan FAT Tablosu (File Allocation Table) yazım sırasında güç kesilirse (veya reset yenirse) çöker (Corrupt olur). Tüm verinizi kaybedersiniz.
* **LittleFS / SPIFFS:** Güç kesintilerine karşı bağışıklığı olan (Power-fail safe / Fail-safe), gömülü sistemler için tasarlanmış dosya sistemleridir. CubeSat'larda mutlaka bunlar kullanılmalıdır.

## 5. Sık Yapılan Hatalar
* **Tek SD Karta Güvenmek:** SD kartlar ticari ürünlerdir ve arıza oranları çok yüksektir. Uyduda veri depolama birimleri daima yedekli (Dual SD Card veya Dual eMMC) donanımla yapılmalıdır (RAID-1 gibi, aynı veri iki karta da yazılır).
* **Mekanik Sabitleme:** SD kart soketi (Slot) kullanılıyorsa, kartın üzerine Kapton bant çekmek yeterli değildir. Titreşim testinde pinler arası anlık temassızlıklar bile dosya sistemini bozabilir. Mutlaka epoksi vb. ile sabitlenmeli veya direkt eMMC kullanılmalıdır.
