# Paket Yapısı (Packet Structure)

## 1. Amaç
Düzensiz akan verilerin, belirli standartlara oturtulmuş, başı sonu belli "Kutulara" (Paketlere) konularak hatasız taşınmasını sağlamak.

## 2. Nedir?
Uzayda veya yer istasyonunda iletişim, bitlerin (0 ve 1) sürekli akmasıyla olur. Eğer paketleme olmasaydı, yer istasyonu gelen bir "0"ın verinin başlangıcı mı, yoksa resmin bir pikseli mi olduğunu anlayamazdı.
Paketleme (Packetization), veriyi mantıksal bir zarfın (Envelope) içine koymaktır. Zarfın üzerinde adres, kimden geldiği ve boyutu yazar. İçinde ise asıl mektup (Payload/Veri) vardır.

## 3. Tipik Uzay Veri Paketi Yapısı

Bir paket genellikle 3 ana kısımdan oluşur:

### A. Header (Başlık)
Paketin meta-verisini (Kimlik kartını) içerir.
* **Sync Word / Preamble (2-4 byte):** Her paketin başında mutlaka bulunur (Örn: `0xDEADBEEF`). Yer istasyonu gürültü içinde bu sihirli kelimeyi gördüğünde "Hah, bir paket başlıyor" der.
* **Packet ID (1-2 byte):** Bu paketin içeriği nedir? (Örn: `ID = 0x01` ise bu EPS telemetrisidir, `ID = 0x02` ise Fotoğraftır).
* **Length (Uzunluk - 2 byte):** Başlıktan sonra kaç bayt veri geleceğini söyler.
* **Sequence Number (Sıra No - 2 byte):** Gönderilen paketlerin sırası. Eğer yerde paketler `10, 11, 13` diye okunursa, `12.` paketin uzayda kaybolduğu (Dropped) anlaşılır.
* **Timestamp (Zaman Etiketi - 4 byte):** Verinin tam olarak saniyenin hangi diliminde oluşturulduğu (UNIX Time).

**C Dilinde Örnek Header Yapısı:**
```c
#pragma pack(push, 1) // Bellekte boşluk bırakmayı (padding) önler
typedef struct {
    uint32_t sync_word;   // 0xDEADBEEF
    uint16_t packet_id;   // 0x01 = EPS_TM
    uint16_t length;      // Payload uzunluğu
    uint16_t seq_num;     // Paket sayacı
    uint32_t timestamp;   // UNIX epoch
} PacketHeader_t;
#pragma pack(pop)
```

### B. Payload (Veri / Yük)
Asıl iletilmek istenen bilgidir.
* Yukarıdaki Packet ID `0x01` (EPS Telemetrisi) ise, Payload kısmı şöyle olabilir: `[Batarya Voltajı (4 byte)] [Güneş Paneli Akımı (4 byte)]`.
* Payload'un uzunluğu değişkendir, ancak maksimum bir limiti (MTU - Maximum Transmission Unit) vardır (Örn: Max 255 byte).

### C. Trailer / Checksum (Kuyruk / Hata Kontrol)
* **CRC (Cyclic Redundancy Check - 2 veya 4 byte):** Paketin yolda radyasyondan veya RF gürültüsünden bozulup bozulmadığını kontrol eden matematiksel bir özettir. Yer istasyonu paketi aldığında CRC'yi baştan hesaplar; gelen CRC ile uyuşmuyorsa, paketi "Çöpe atar".

## 4. CCSDS (Space Packet Protocol)
Eğer uydunuz ticari veya öğrenci uydusu değil de resmi bir görevse, paket yapınızın dünya standardı olan **CCSDS 133.0-B-1 (Space Packet Protocol)** formatına birebir uyması istenir.
CCSDS, 6 byte'lık bir Primary Header kullanır (Version No, Spacecraft ID, Sequence Flag vb. içerir).

## 5. Sık Yapılan Hatalar
* **Uzun Paketler:** Paketin Payload kısmını 10 Kilobayt (10.000 byte) yapmak. RF iletişiminde gürültü kesindir. Eğer paketiniz 10 KB ise ve sadece 1 tane biti yolda bozulursa, CRC uyuşmaz ve 10 KB verinin TAMAMI çöpe gider. Paketler genellikle küçük (Örn: 128 - 256 byte) tutulur. Böylece bozulan küçük paketler hızlıca tekrar istenebilir (ARQ).
* **Sync Word Seçimi:** Sync Word olarak `0x0000` veya `0xFFFF` (Hepsi sıfır veya hepsi bir) gibi rastgele oluşan gürültüyle karışabilecek sayılar seçmek.
