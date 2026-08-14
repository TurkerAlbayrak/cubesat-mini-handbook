# Araç İçi Veri Yönetimi (OBDH - On-Board Data Handling)

## 1. Amaç
Uydunun ürettiği gigabaytlarca ham verinin ve yer istasyonundan gelen komutların nasıl anlamlı paketlere dönüştürüleceğini, hatasız bir şekilde nasıl saklanacağını ve nasıl iletileceğini açıklamak.

## 2. Nedir?
OBDH (On-Board Data Handling), donanımdan (OBC) ziyade sistem düzeyinde bir "Veri Mimarisi" kavramıdır. 
Uzay ve Dünya arasındaki iletişim hattı (RF Link) çok dar, gürültülü ve kesintilidir (Low Bandwidth, High Noise). Bu kısıtlı hattan en fazla veriyi en güvenilir şekilde geçirmek, veriyi uçaklardaki kara kutular gibi paketlemek (Packetization) OBDH'nin görevidir.

## 3. Neden Önemlidir?
* Yere "0x4A" verisini yolladığınızda, yer istasyonu bunun batarya sıcaklığı mı, işlemci hatası mı, yoksa kameranın bir pikseli mi olduğunu nasıl bilecek? Veriler **standart bir pakete** girmeden anlamsızdır.
* Sensör verilerini (`float` 4 byte) doğrudan bir `.txt` (ASCII) dosyasına yazarsanız çok yer kaplar. OBDH verileri sıkıştırır (Serialization) ve Binary (İkili) formatta yazar.

## 4. Temel Kavramlar ve İlgili Dokümanlar
* **Veri Paketleme:**
  - [Paket Yapısı (Packet Structure)](packet-structure.md)
  - [Telemetri (Telemetry - TM)](telemetry.md)
  - [Telekomut (Telecommand - TC)](telecommand.md)
* **Veri Çevirimi (Data Translation):**
  - [Serileştirme (Serialization)](serialization.md)
* **Hata Kontrolü:**
  - [CRC (Döngüsel Artıklık Denetimi)](crc.md)
* **Dosya Yönetimi:**
  - [Dosya Sistemi (Filesystem)](filesystem.md)
  - [Veri Depolama (Data Storage)](data-storage.md)

## 5. Standartlar (CCSDS)
Tüm dünyada Uzay ajansları (NASA, ESA, JAXA vb.) uzay araçlarının verilerini paketlemek için **CCSDS (Consultative Committee for Space Data Systems)** standartlarını kullanır. 
CubeSat dünyasında ise CSP (CubeSat Space Protocol) veya AX.25 protokolleri etrafına sarılmış özel OBDH mantıkları çok yaygındır.

## 6. Sık Yapılan Hatalar
* Verileri JSON veya XML gibi "İnsan tarafından okunabilir" (Human-readable) formatlarda radyodan aşağı göndermeye çalışmak. JSON'un içindeki süslü parantezler, boşluklar, tırnak işaretleri RF bant genişliğini korkunç israf eder. OBDH verileri **sadece makine dilinde (Binary Structure)** paketler.
* Paketlere "Zaman Etiketi" (Timestamp) koymayı unutmak. Yer istasyonu bu verinin az önce mi, yoksa 3 gün önce mi kaydedildiğini bilemez.
