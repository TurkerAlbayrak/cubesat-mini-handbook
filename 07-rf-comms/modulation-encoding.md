# Modülasyon ve Kodlama (Modulation & Encoding)

## 1. Amaç
Uçuş bilgisayarından gelen dijital (1 ve 0'lardan oluşan) veri akışını, uzay boşluğunda analog radyo dalgaları (RF) üzerinden taşınabilecek formata dönüştürmek ve hatalara karşı matematiksel olarak güçlendirmek.

## 2. Nedir?
Bilgisayarınız 10101100 gibi dijital verilerle çalışır. Anteniniz ise sadece analog (Sinüs dalgası) sinyaller yayabilir.
**Modülasyon**, bu dijital "1" ve "0" ları bir Taşıyıcı Frekansın (Carrier Frequency - Örn: 437 MHz) genliğini, frekansını veya fazını değiştirerek analog dalgaya bindirme (Taşıma) işlemidir.
**Kodlama (Encoding/FEC)** ise, verinin uzayda gürültüden bozulma ihtimaline karşı içine "yedek" bitler (Redundancy) ekleyerek, bozulduğunda veriyi çöpe atmak yerine **kendi kendini tamir etmesini** sağlayan matematiksel büyüdür.

## 3. Uzayda Modülasyon Teknikleri

Uydu haberleşmesinde modülasyon seçimi, veri hızı (Bandwidth) ve gürültüye dayanıklılık (SNR) arasında bir takastır (Trade-off).

### A. FSK / GFSK (Frequency Shift Keying)
* "0" göndermek için 437.0 MHz, "1" göndermek için 437.1 MHz kullanılır (Frekans kaydırma).
* **Kullanımı:** Amatör bant (VHF/UHF) telemetrilerinde ve AX.25 protokolünde çok yaygındır (Örn: 9.6 kbps).
* **Avantajı:** Telsiz donanımı çok ucuz ve basittir. Yüksek güçlü amplifikatörlerde (PA) sinyal bozulmaz.

### B. BPSK / QPSK (Phase Shift Keying)
* Frekans sabittir, ancak sinyalin "Fazı" (Dalganın başlama açısı) kaydırılır. 
* QPSK (Quadrature PSK), her sembolde 2 bit (00, 01, 10, 11) gönderdiği için FSK'ya göre aynı bant genişliğinde 2 kat daha fazla hız sağlar.
* **Kullanımı:** Ticari görevlerde (S-Band ve X-Band) hız istenen yerlerde (1 Mbps ve üzeri) standarttır.

**Shannon-Hartley Kapasite Teoremi:**
Kusursuz (hata olmayan) bir haberleşme için teorik olarak ulaşılabilecek maksimum veri hızını (Kapasite) tanımlar:
$$ C = B \times \log_2(1 + SNR) $$
* $C$: Kanal Kapasitesi (bps)
* $B$: Kanalın Bant Genişliği (Hz)
* $SNR$: Sinyal-Gürültü Oranı (Lineer)
Uzayda SNR genellikle düşük olduğundan (Gürültü yüksek), daha fazla hız elde etmenin tek yolu Bant Genişliğini ($B$) artırmaktır (Örn: S-Band).

## 4. İleri Hata Düzeltme (FEC - Forward Error Correction)

Sadece [CRC (Hata Kontrolü)](../09-onboard-data-handling/crc.md) kullanırsanız, veride 1 bit bile bozulsa paket reddedilir (Drop). LEO'daki bir uydudan aynı paketi tekrar istemek (ARQ) çok zordur (Uydunun ufuktan kaybolmasına az bir zaman kalmış olabilir).
Bu yüzden **FEC** kullanılır. FEC, veriyi göndirmeden önce o kadar akıllıca matematiksel kalıplara (Viterbi, Reed-Solomon, LDPC) sokar ki, veri yer istasyonuna %10'u bozuk (Bit Error Rate - BER) gelse bile, algoritma orijinal veriyi KUSURSUZ şekilde geri oluşturur.

* **Dezavantaj:** FEC kullanmak veriyi şişirir (Overhead). 10 MB fotoğrafı indirmek, eklenen FEC bitleriyle 15 MB boyutuna çıkabilir. Ancak FEC kullanmamak, 10 MB'ı defalarca yeniden istemeye neden olacağı için toplamda daha büyük bir israftır.
* **CCSDS Standardı:** Convolutional (Viterbi) + Reed-Solomon birleşimi veya modern uzay görevlerinde LDPC (Low Density Parity Check) zorunlu tutulmaktadır.

## 5. Sık Yapılan Hatalar
* FEC algoritmalarını (Viterbi vb.) OBC'nin ana işlemcisinde (Yazılımda) yapmaya çalışmak. İşlemciniz çok güçlü değilse, saniyede Megabitlerce (Mbps) veriyi matris işlemlerine sokmak işlemciyi kilitler. FEC işlemleri, ya donanımsal radyoların (Transceiver) içindeki FPGA'lerde ya da özel donanım hızlandırıcılarında (Hardware Encoders) yapılmalıdır.
