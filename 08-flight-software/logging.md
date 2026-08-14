# Kayıt Alma (Logging)

## 1. Amaç
Uydunun yörüngede (bizden uzakta) yaşadığı olayların, aldığı kararların ve hataların izini (Trace) sürebilmek için kalıcı bellekte güvenilir bir veri tabanı (veya metin) tabanlı kayıt sistemi oluşturmak.

## 2. Nedir?
Dünyada bir yazılım geliştirirken debug yapmak için ekranınıza `printf("Sensör Hatası\n");` yazdırırsınız. Uydu yörüngedeyken bu ekranı göremezsiniz. 
Uydu, sisteminde olan biten tüm önemli olayları bir SD karta veya Flash belleğe (Log Files) yazar. Yer istasyonu uydunun yanından geçerken (Pass), sadece uydunun anlık sağlığını değil, uydunun geçmiş saatlerde (Dünyanın diğer tarafındayken) ne yaşadığını anlamak için bu "Log" dosyalarını aşağı indirir (Download).

## 3. Log Seviyeleri (Log Levels)
Bütün sistem değişkenlerini saniyede yüzlerce kez kaydetmeye çalışmak, uydunun hafızasını hızla doldurur ve Flash belleğin ömrünü (Write cycles) tüketir. Loglar önem derecesine göre sınıflandırılır:

1. **DEBUG:** Sadece laboratuvarda yerde (FlatSat) test edilirken kullanılan, çok detaylı akış loglarıdır. Uzayda genellikle kapatılır (veya derlenmez).
2. **INFO:** Sistemin normal işleyişindeki önemli kilometre taşları. (Örn: `[INFO] Antenna Deployed Successfully`, `[INFO] Payload task started`).
3. **WARNING (Uyarı):** Sistem bir hata yakaladı ama kendisi toparladı (Recovered). (Örn: `[WARN] I2C Sensor Timeout, Retrying...`).
4. **ERROR (Hata):** Sistem toparlayamadı, bir fonksiyonelliği kaybetti. (Örn: `[ERROR] Failed to init camera`).
5. **FATAL / CRITICAL:** Uyduyu Safe Mode'a sokan veya donanımı kapatan büyük hatalar. (Örn: `[FATAL] Battery Voltage Critical, Entering Safe Mode`).

## 4. Log Formatı
Uzayda boş alan (Storage ve Downlink Bandwidth) değerlidir. Loglar genellikle uzun İngilizce cümleler (`ASCII String`) olarak DEĞİL, kısa İkili (Binary) formatlarda veya ID'ler ile kaydedilir.

* **Kötü Log:** `2026-08-14 15:00 - ERROR - I2C Sensor 1 did not respond.` (Çok uzun, indirmesi uzun sürer).
* **İyi Log:** `[Timestamp(4 byte)] [Level_ID(1 byte)] [Event_ID(2 byte)] [Param(4 byte)]` (Toplam 11 byte). Yer istasyonundaki yazılım bu ID'leri okur ve insan diline (İngilizceye) çevirir.

## 5. Depolama Mimarisi (Circular Log)
Eğer uydunun Flash hafızası dolarsa ve yeni gelen loglar yazılamazsa, asıl önemli hataları kaçırabilirsiniz. Log dosyaları her zaman **Dairesel (Circular / Ring Buffer)** mantığıyla tasarlanmalıdır. Yani dosya belirli bir boyuta (Örn: 50 MB) ulaştığında, sistem yeni logları eski logların (en baştaki) üzerine yazmaya başlar (Overwrite).

**C Dilinde (Dairesel Tampon/Log Yazma Mantığı):**
```c
#define MAX_LOG_ENTRIES 10000
typedef struct {
    uint32_t timestamp;
    uint8_t  level_id;
    uint16_t event_id;
    uint32_t param;
} LogEntry;

LogEntry log_buffer[MAX_LOG_ENTRIES];
uint32_t head = 0; // Yeni yazılacak index

void Write_To_Log(uint8_t lvl, uint16_t event, uint32_t prm) {
    log_buffer[head].timestamp = Get_System_Time();
    log_buffer[head].level_id  = lvl;
    log_buffer[head].event_id  = event;
    log_buffer[head].param     = prm;
    
    head++;
    if(head >= MAX_LOG_ENTRIES) {
        head = 0; // Başa dön (Eski logların üzerine yazmaya başla)
    }
    
    // Not: Bu buffer daha sonra bir arka plan göreviyle (DMA ile) Flash'a yazılır.
}
```

## 6. Uçuş Öncesi Kurallar
* Uçuş kodunda hiçbir yerde standard `printf()` bırakmayın. Bunlar ya UART'a (Gereksiz CPU yükü) gider ya da hiçbir yere gitmez (Null). `LOG_INFO()`, `LOG_ERROR()` gibi kendi MACRO'larınızı yazın ve bunları doğrudan Flash depolama Task'ına yönlendirin.
