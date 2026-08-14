# Serileştirme (Serialization)

## 1. Amaç
C/C++ içindeki karmaşık veri yapılarını (Structs, Floats, Integers) donanım bağımsız bir şekilde 0 ve 1'lerden oluşan düz bir Diziye (Byte Array / Byte Stream) dönüştürmek (ve geri çevirmek).

## 2. Nedir?
İşlemci hafızasındaki bir `struct` (Örn: Telemetri paketi), doğrudan radyodan gönderilemez. Çünkü yer istasyonundaki bilgisayar ile uydudaki bilgisayarın mimarileri farklı olabilir. 
Serileştirme (Serialization veya Packing), veriyi RF linki veya I2C/SPI veriyolu üzerinden göndermek için tek sıra bir katar (Array) haline getirme işlemidir.

## 3. Endianness (Bayt Sıralaması) Problemi
Serileştirmenin en büyük varlık sebebi **Endianness** uyumsuzluğudur.

Diyelim ki 32-bit (4 byte) boyutunda bir değişkeniniz var: `uint32_t freq = 0x11223344;`
* **Little-Endian (Küçük Uçlu):** Uydudaki ARM işlemciniz (ve Windows bilgisayarlarınız) bunu hafızada ters tutar: `[0x44, 0x33, 0x22, 0x11]`.
* **Big-Endian (Büyük Uçlu):** İnternet protokolleri ve bazı uzay standartları veriyi düz tutar: `[0x11, 0x22, 0x33, 0x44]`.

Eğer uydudan doğrudan hafızayı kopyalayıp (memcpy) radyodan yollarsanız, yer istasyonu (Big-Endian bekliyorsa) frekansı `0x11223344` değil, `0x44332211` olarak anlar (Değer tamamen değişir).

**Çözüm:** Network Byte Order (Her zaman Big-Endian) kuralına uymak. 
Paket hazırlarken her 16-bit veya 32-bit değişken `htonl()` (Host-to-Network-Long) veya özel serileştirme fonksiyonlarıyla çevrilmelidir.

**C Dilinde (Manuel Endianness Çevirisi):**
```c
uint32_t freq = 433000000; // 433 MHz
uint8_t tx_buffer[4];

// Big-Endian formatında buffer'a yazma (Manuel Shift)
tx_buffer[0] = (freq >> 24) & 0xFF; // En anlamlı bayt (MSB)
tx_buffer[1] = (freq >> 16) & 0xFF;
tx_buffer[2] = (freq >> 8)  & 0xFF;
tx_buffer[3] = (freq & 0xFF);       // En anlamsız bayt (LSB)
```

## 4. Struct Padding (Hizalama Boşlukları)
C derleyicileri (GCC), işlemcinin veriye daha hızlı ulaşması için (Hafıza hizalaması - Memory Alignment) struct'ların arasına "Görünmez boşluklar (Padding bytes)" koyar.

```c
struct {
    uint8_t id;      // 1 byte
    uint32_t value;  // 4 byte
} MyPacket;
// İnsan hesabı: 1 + 4 = 5 byte.
// Derleyici hesabı: 1 byte (id) + 3 byte (Boşluk) + 4 byte (value) = 8 byte!
```
Eğer siz `sizeof(MyPacket)` kadar veriyi radyoya basarsanız, uzaya 3 byte gereksiz "çöp" (Padding) veri göndermiş olursunuz.
**Çözüm:** Derleyiciye "Bu struct'ı sıkıştır, araya boşluk koyma" demek için GCC'de `__attribute__((packed))` komutu kullanılır.

## 5. Modern Serileştirme Araçları
Uydularda struct'ları elle bayt bayt paketlemek yerine (hata yapmaya çok müsaittir) genellikle şu araçlar kullanılır:
* **Protocol Buffers (Protobuf - Nanopb):** Google tarafından geliştirilen, veriyi inanılmaz küçük boyutlara sıkıştıran ve dil bağımsız (C, Python, Java) serileştirme aracıdır. Uzayda kullanımı giderek artmaktadır.
* **CBOR (Concise Binary Object Representation):** JSON'un ikili (Binary) ve çok küçültülmüş halidir.

## 6. Sık Yapılan Hatalar
* Veriyi doğrudan `memcpy(&buffer, &myStruct, sizeof(myStruct))` ile kopyalayıp yollamak. (Eğer `packed` kullanılmadıysa ve Endianness düzeltilmediyse veri yerde yanlış çözülür - Parsing Error).
* Kayan noktalı (Float/Double) değişkenleri doğrudan yollamak. Float'ın (IEEE 754) mimariler arası taşınması risklidir. Tavsiye edilen, Float'ı 100 veya 1000 ile çarpıp `Integer` olarak (Fixed-point) serileştirmektir.
