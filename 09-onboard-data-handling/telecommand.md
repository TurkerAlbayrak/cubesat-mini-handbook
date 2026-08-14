# Telekomut (Telecommand - TC)

## 1. Amaç
Yer istasyonundan (Dünyadan) uyduya gönderilen komutların nasıl güvenli bir şekilde alınacağını, şifrelemesinin çözüleceğini, yetkilendirileceğini ve işletileceğini belirlemek.

## 2. Nedir?
Telekomut (Uplink), uydunun çalışmasını değiştiren, ona yeni hedefler veren veya bir hatadan kurtaran dış müdahaledir. Uydunun beynine yazma (Write) yetkisine sahiptir. Bu nedenle Telemetriden (Okuma - Read) çok daha kritiktir.

## 3. Telekomut Güvenliği (Security & Authentication)
Eğer uydunuz herhangi bir şifreleme veya doğrulama olmadan komut kabul ediyorsa, Dünya üzerindeki güçlü bir telsize sahip herkes uydunuzu kontrol edebilir ve bataryasını kapatıp uyduyu "Öldürebilir".

Bunu engellemek için iki yöntem uygulanır:
1. **Şifreleme (Encryption):** Yerdeki komut AES-128 veya AES-256 ile şifrelenir. Uydudaki FSW, pilden veya radyasyondan kaynaklı hiçbir dış etkiyle silinmeyen özel bir anahtarla (Key) bu paketi çözer.
2. **Kimlik Doğrulama (Authentication/HMAC):** Komut şifrelenmese bile (şifre çözmek işlemciyi yorar), komutun sonuna özel bir "İmza" (MAC - Message Authentication Code) eklenir. Uydu, "Bu komutu okuyabiliyorum ama gerçekten bizim mühendislerden mi geldi?" sorusunu bu imza ile doğrular.

## 4. TC İşleme Akışı (TC Execution Flow)

Yer istasyonundan bir komut geldiğinde OBDH şu sırayla çalışır:

1. **RF Alım:** Radyo, paketi alır ve OBC'ye (SPI/UART üzerinden) DMA ile gönderir.
2. **Doğrulama (Validation):** 
   * CRC doğru mu? (Paket yolda bozulmuş mu?)
   * Uzunluk doğru mu?
   * İmza (HMAC) bizim yer istasyonumuza mı ait?
   (Bunlardan biri yanlışsa paket sessizce reddedilir - Drop).
3. **Komut Çözme (Decoding):** Paketin içindeki `Command_ID` okunur (Örn: `ID = 0x55` -> Anteni Aç Komutu).
4. **Kabul / Ret:** Sistem o an bu komutu işletmeye uygun mu? (Örn: Uydu `SAFE_MODE`daysa ve Kamera Aç komutu geldiyse, yazılım komutu reddetmelidir).
5. **İşletme (Execution):** İlgili fonksiyon çağrılır.
6. **Onay (Acknowledge - ACK):** Uydu, yer istasyonuna "Komutu aldım ve çalıştırdım (veya şu sebepten reddettim)" diye bir Telemetri (ACK Paketi) gönderir.

**C Dilinde Basit Telekomut İşleyici (TC Handler) Örneği:**
```c
void Process_Telecommand(uint8_t* rx_buffer, uint16_t length) {
    TC_Packet_t* tc = (TC_Packet_t*)rx_buffer;
    
    // 1. HMAC (İmza) Doğrulaması
    if(Verify_HMAC(tc->payload, tc->hmac_signature) != true) {
        Send_ACK(tc->seq_num, ACK_ERR_AUTH_FAILED);
        return; // Sahte komut, işlemi iptal et!
    }
    
    // 2. Komutu Çöz ve İşlet
    switch(tc->command_id) {
        case CMD_DEPLOY_ANTENNA:
            if(CurrentState == STATE_DEPLOY) {
                Deploy_Antenna();
                Send_ACK(tc->seq_num, ACK_SUCCESS);
            } else {
                Send_ACK(tc->seq_num, ACK_ERR_WRONG_STATE);
            }
            break;
            
        case CMD_RESET_SYSTEM:
            System_Reboot();
            break;
            
        default:
            Send_ACK(tc->seq_num, ACK_ERR_UNKNOWN_CMD);
            break;
    }
}
```

## 5. Komut Türleri
* **Real-Time Commands (Gerçek Zamanlı Komutlar):** Geldiği anda hemen işletilen komutlar (Örn: Ping, Reset At, Kamereyı Aç).
* **Time-Tagged Commands (Zaman Etiketli Komutlar):** "Bu komutu şimdi al ama yarın saat 15:00'da çalıştır" dediğimiz komutlardır. Çünkü uydu, görevi yapacağı okyanusun üzerindeyken bizimle iletişim kuramıyor (Görüş alanımızda - LOS - dışında) olabilir. Bu komutlar uydunun bir kuyruğunda (Schedule Queue) saklanır ve saati gelince çalışır.

## 6. Sık Yapılan Hatalar
* Komutları String olarak yollamak (Örn: `TURN_ON_CAMERA`). String karşılaştırması (strcmp) çok işlem gücü harcar ve güvensizdir. Komutlar her zaman `Enum` (1 byte ID) olarak yollanmalıdır.
* Kötü (Corrupt) komutların sisteme girmesine izin vererek (Header uzunluğu kontrolü yapmayarak) Buffer Overflow zafiyeti yaratmak. (Kötü niyetli biri uydunuza uzun bir paket yollayıp uçuş yazılımını çökertebilir).
