# Dosya Sistemi (Filesystem)

## 1. Amaç
Fiziksel depolama birimlerindeki (Flash, SD Kart) verileri "Sektör ve Adres" gibi donanımsal yapılar yerine, insanların ve yazılımların anlayabileceği (Örn: `telemetry_2026.bin`) "Dosya ve Klasör" (File/Directory) yapısında yönetmek.

## 2. Neden Dosya Sistemi Gereklidir?
Bir SD kartın veya SPI Flash çipinin kendi içinde "Dosya" kavramı yoktur. Onlar sadece yan yana dizilmiş milyonlarca baytlık odacıklardır. Eğer siz 10 MB'lık bir fotoğrafı doğrudan 0x000000 adresine yazarsanız, bir sonraki verinin nereye yazılacağını sizin aklınızda tutmanız (Memory Map tutmanız) gerekir.

Dosya sistemi, bu yönetimi işletim sistemine devreder. Siz sadece `fopen("foto1.jpg", "w")` dersiniz, dosya sistemi boş yeri kendisi bulur, yazar ve dosya tablosuna kaydeder.

## 3. Uzay İçin Hangi Dosya Sistemi Seçilmeli?

### ❌ Neden FAT (FAT16 / FAT32) Kullanılmaz?
Ticari SD kartların hepsi fabrikadan FAT32 dosya sistemi ile çıkar. Ancak FAT mimarisi "Fail-Safe" (Hata-Korumalı) DEĞİLDİR.
FAT sisteminde, diskin en başında tüm dosyaların nerede olduğunu gösteren bir tablo (File Allocation Table) bulunur. Siz bir dosyayı SD karta yazarken (yazma işlemi sürerken) uydunun gücü kesilir veya reset yerseniz, dosyanın kendisi karts yazılsa bile, FAT tablosu güncellenemediği için çöker (Corrupt olur). Tüm diski kaybedersiniz, format atmanız gerekir (Uzayda SD karta format atmak tüm görev geçmişinizi siler).

### ✅ Neden LittleFS / SPIFFS Kullanılır?
Uzay uçuş bilgisayarlarında standart haline gelen dosya sistemleri **Power-fail Safe (Güç kesintisine dayanıklı)** olanlardır. (Özellikle ARM tarafından desteklenen **LittleFS**).
* **Copy-on-Write (CoW):** Veriyi güncellerken doğrudan eskisinin üzerine yazmaz. Önce boş bir yere yenisini yazar, işlem hatasız biterse, ok'u yeni yere çevirir. Elektrik aniden kesilirse, sistem eski bozulmamış veriye dönmeye (Roll-back) devam eder. Disk ASLA bozulmaz.
* **Wear Leveling (Aşınma Dengeleme):** Flash hafızaların aynı bölgesine sürekli veri yazıp silerseniz (Örn: Log dosyası) o bölge 10.000 yazmadan sonra ölür. LittleFS, yazılan veriyi diskin her tarafına eşit dağıtarak çipin ömrünü yıllarca uzatır.

## 4. Dosya Boyutu Limitleri (File Chunking)
Uzayda çok büyük dosyalarla çalışmak zordur. Örneğin 10 MB'lık tek bir log dosyanız varsa, bu dosyayı yer istasyonuna indirmek (Downlink) için defalarca parçalara ayırmanız gerekir. Eğer dosyanın tamamını RAM'e çekmeye çalışırsanız uydunuz çöker.

**Best Practice (İyi Pratik):** Dosyaları boyuta veya zamana göre parçalamaktır.
`log.txt` yerine -> `log_2026_01.bin`, `log_2026_02.bin` gibi (Örn: Max 1 MB). Böylece yeri geldikçe bir dosyayı komple indirip silebilirsiniz.

**C Dilinde (LittleFS Hata Yakalama Mantığı):**
```c
// Dosya açarken HATA kodlarını kesinlikle kontrol edin!
lfs_file_t file;
int err = lfs_file_open(&lfs, &file, "log_data.bin", LFS_O_RDWR | LFS_O_CREAT);

if (err < 0) {
    if (err == LFS_ERR_CORRUPT) {
        LOG_FATAL("Filesystem Corrupted! Formatting SD Card...");
        lfs_format(&lfs, &cfg); 
        lfs_mount(&lfs, &cfg);
    } else if (err == LFS_ERR_NOSPC) {
        LOG_WARN("Disk Full. Deleting oldest log file.");
        Delete_Oldest_Log();
    }
} else {
    lfs_file_write(&lfs, &file, buffer, size);
    lfs_file_close(&lfs, &file);
}
```

## 5. İlgili Donanımlar
Bu dosya sistemlerinin üzerinde koşacağı donanımlar için [Veri Depolama (Data Storage)](data-storage.md) ve donanımsal arayüzler için [OBC Hafıza](../05-obc/memory.md) dokümanlarına bakınız.
