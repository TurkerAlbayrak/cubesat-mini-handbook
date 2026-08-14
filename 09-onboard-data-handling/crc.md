# Hata Kontrolü: CRC (Cyclic Redundancy Check)

## 1. Amaç
Radyo dalgalarıyla veya uydunun içindeki uzun kablolarla taşınan verinin, hedefe vardığında (yolda bozulmadan) birebir aynı kalıp kalmadığını matematiksel olarak doğrulamak.

## 2. Nedir?
Uzayda veya atmosferde ilerleyen RF (Radyo Frekans) sinyalleri güneş patlamalarından, termal gürültüden veya araya giren başka sinyallerden etkilenir. Bir paketin içindeki "0" biti "1"e dönüşebilir. 

Eğer uydunuza `Kamerayı Kapat` komutu atarsanız, yolda 1 biti değiştiği için uydunuz bunu `Güneş Panelini Kapat` olarak anlayabilir. Bunu engellemek için paketin sonuna CRC (Döngüsel Artıklık Denetimi) adı verilen, o pakete özel bir "Parmak İzi" eklenir.

## 3. CRC Nasıl Çalışır?
1. **Gönderici (Tx):** Veriyi göndermeden önce (Örn: 100 baytlık paket), içindeki tüm baytları belirli bir Polinom (Polynomial) algoritmasından geçirerek bölme işlemi yapar. Kalan (Remainder) değer CRC'dir. (Örn: 2 baytlık CRC değeri `0x4F2A` çıktı).
2. Gönderici, paketin en sonuna bu `0x4F2A`'yı ekleyip öyle fırlatır (Paket 102 bayt olur).
3. **Alıcı (Rx):** Paketi alır. Kendisi de gelen ilk 100 bayt için aynı polinomu çalıştırır.
4. **Karşılaştırma:** Alıcı kendi bulduğu sonuç ile, paketin sonunda gelen `0x4F2A`'yı karşılaştırır. Eşleşiyorsa paket %99.999 sağlamdır. Eşleşmiyorsa, veri yolda bozulmuştur (Drop / Discard edilir).

## 4. CRC Tipleri
CRC'nin koruma gücü, ayırdığınız bayt (bit) sayısına göre artar:
* **Checksum (Basit Toplama):** Sadece baytları toplayıp sonucunu yazar. Ancak iki baytın yeri kendi aralarında değişirse (Örn: 10, 2 yerine 2, 10 gelirse) toplam değişmeyeceği için Checksum hatayı bulamaz. Uzayda **kullanılmaz**.
* **CRC-16 (16-bit / 2 Byte):** En yaygın CubeSat (Örn: AX.25, CSP) CRC standardıdır. Genellikle CCITT polinomu (`0x1021`) kullanılır. Kısa telemetri paketleri için mükemmeldir.
* **CRC-32 (32-bit / 4 Byte):** Yüksek hacimli (Payload) verilerinde veya dosya transferlerinde (Örn: 1 MB'lık parçalar) çarpışma (Collision) ihtimalini milyarda bire düşürmek için kullanılır.

## 5. Uygulama: Donanım mı, Yazılım mı?
CRC algoritması (Sürekli XOR işlemi yaptığı için) CPU'yu çok yoran bir işlemdir. 
STM32 ve diğer modern ARM işlemcilerin içerisinde **Hardware CRC (Donanımsal CRC)** hesaplama motoru bulunur. FSW (Yazılım) ekibi, paketi bu donanıma verip sonucunu mikrosaniyeler içinde (CPU'yu hiç yormadan) alabilir. Eğer donanımda yoksa, yazılımda "Look-up Table" (Önceden hesaplanmış matrisler) kullanılarak hızlandırılır.

**C Dilinde Look-up Table ile CRC-16 Hesaplama Örneği:**
```c
// Önceden hesaplanmış polinom tablosu (Örn: 0x1021 CCITT)
static const uint16_t crc16_table[256] = {
    0x0000, 0x1021, 0x2042, 0x3063, 0x4084, /* ... Toplam 256 eleman ... */
};

uint16_t Calculate_CRC16(uint8_t *data, uint16_t length) {
    uint16_t crc = 0xFFFF; // Başlangıç (Initial) değeri
    
    for (uint16_t i = 0; i < length; i++) {
        // Gelen bayt ile crc'nin üst baytını XOR'layarak tablodan yeni değeri çek
        uint8_t table_index = ((crc >> 8) ^ data[i]) & 0xFF;
        crc = (crc << 8) ^ crc16_table[table_index];
    }
    
    return crc;
}
```

## 6. Sık Yapılan Hatalar
* "Paket yolda zaten bozulmaz, CRC'ye gerek yok" demek (Uzayda kesinlikle bozulur).
* Hem göndericide hem alıcıda CRC ayarlarının (Polynomial, Initial Value, Final XOR) aynı olmaması. Bu durumda sağlam paketler bile yanlış hesaplanıp reddedilir.
* CRC'yi uçuş işlemcisinde (Yazılım) "Bit-bang" yöntemiyle (Döngü (for) içinde her biti kaydırarak - Shift) hesaplamak (OBC'yi 1 saniye boyunca felç edebilirsiniz).
