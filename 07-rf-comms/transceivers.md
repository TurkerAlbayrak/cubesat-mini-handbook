# Alıcı/Vericiler (Transceivers - Telsizler)

## 1. Amaç
Uçuş bilgisayarından gelen dijital verileri antenin yayabileceği güçlü RF (Radyo Frekansı) sinyallerine çevirmek (Tx) ve antenden gelen aşırı zayıf RF sinyallerini yükselterek tekrar dijital verilere döndürmek (Rx).

## 2. Nedir?
Transceiver (Transmitter + Receiver), uydunun radyosudur. Genellikle bir FPGA veya özelleşmiş RFIC çiplerinden oluşur. CubeSat'larda genellikle ayrı bir PCB (Örn: GomSpace NanoCom AX100 veya EnduroSat S-Band) modülü olarak uydunun donanım yığınına (Stack) eklenirler.

## 3. Temel Donanımsal Bileşenleri

Bir telsiz modülünün içinde (Antenden İşlemciye doğru) şu ana katmanlar bulunur:

1. **LNA (Low Noise Amplifier - Düşük Gürültülü Yükselteç):**
   * Antenden gelen sinyal, uzayda kilometrelerce yol aldığı için mikrowattların bile altına (Örn: -100 dBm) düşmüştür.
   * LNA, bu "Fısıltı" şeklindeki sinyali, *kendi iç gürültüsünü (Noise Figure) eklemeden* yükseltmek zorundadır. Alıcı kalitesini (Sensitivity) belirleyen en kritik elemandır.
2. **PA (Power Amplifier - Güç Yükselteci):**
   * Veri yollanırken, modülatörün ürettiği zayıf sinyali (Örn: 10 mW) uzaya basılacak güce (Örn: 2 Watt veya 5 Watt = 37 dBm) yükseltir.
   * PA'lar çok fazla ısı üretir. Uyduda termal yönetim [Aktif/Pasif Soğutma](../03-thermal-control/README.md) gerektiren en sıcak donanımlardır.
3. **Filtreler (SAW / Cavity Filters):**
   * Dünyadaki TV kuleleri, diğer uydular ve uzaydaki elektromanyetik gürültü uydunun antenine girer. Filtreler, *sadece bizim iletişim frekansımızın* telsize girmesine izin verir, diğer her şeyi reddeder (Out-of-band rejection).
4. **SDR (Software Defined Radio - Yazılım Tanımlı Radyo):**
   * Modern telsizlerde modülasyon (BPSK, GFSK vb.) donanımsal çiplerle değil, içindeki bir FPGA veya DSP üzerinde yazılımla yapılır. Böylece uydu uzaydayken "Bugünden itibaren AX.25 değil, CSP protokolü kullan" diye yazılım güncellemesi (Firmware Update) atılabilir.

**AX.25 Uzay Paket Yapısı (Örnek Telemetri Çerçevesi):**
Amatör uydu telsizlerinin gönderdiği standart veri formatı:

| Flag (Bayrak) | Dest. Çağrı Kodu | Kaynak Çağrı Kodu | Kontrol & PID | Payload (Veri) | FCS (Hata Kontrolü) | Flag |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `0x7E` | `TA1X...` (7 Byte) | `TA2Y...` (7 Byte) | 2 Byte | 1 - 256 Byte | 2 Byte (CRC-16) | `0x7E` |

*Telsiz, OBC'den sadece Payload (Veri) kısmını alır, etrafındaki Header ve CRC'yi kendisi ekleyip uzaya (RF'e) basar.*

## 4. Half-Duplex ve Full-Duplex
* **Half-Duplex (Yarı-Çift Yönlü):** Telsiz aynı anda ya gönderir (Tx) ya dinler (Rx). Walkie-Talkie (Bas-Konuş) gibidir. CubeSat UHF/VHF radyoları genellikle Half-Duplex'tir. Tx çalışırken Rx kördür.
* **Full-Duplex (Tam-Çift Yönlü):** Telefon görüşmesi gibidir. Aynı anda hem telemetri indirip hem komut alınabilir. Frekansları çok farklı (Örn: Rx 437 MHz, Tx 2 GHz) olduğunda mümkündür.

## 5. Sık Yapılan Hatalar
* **Antensiz PA Çalıştırmak:** Laboratuvarda test yaparken telsizi anten (veya 50 Ohm Yük / Dummy Load) bağlamadan çalıştırmak (Tx basmak). Güç, antenden uzaya yayılamadığı için gerisin geri PA çipine döner (SWR yansıması) ve PA saniyeler içinde YANAR. Telsizler KESİNLİKLE ucunda anten olmadan çalıştırılamaz.
* **Doppler Kaymasını (Doppler Shift) Dikkate Almamak:** LEO uydusu saniyede 7.5 km hızla uçtuğu için (Fizikteki ambulans sireni gibi), frekansı yer istasyonuna yaklaşırken artar, uzaklaşırken azalır (Örn: 437 MHz sinyal $\pm 10$ kHz kayar). Eğer Telsizinizin alıcısı bu kaymayı takip edemiyorsa (Doppler Tracking yeteneği veya yeterli bant genişliği yoksa), sinyali duyamazsınız.
