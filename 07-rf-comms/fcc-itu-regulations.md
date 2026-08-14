# Frekans Tahsisi ve Yasal İzinler (ITU / IARU / FCC / BTK)

## 1. Amaç
Uydunun havaya (ve uzaya) yayacağı elektromanyetik dalgaların yasal bir zemine (lisansa) oturtulmasını ve diğer uyduları / dünya sistemlerini sağır etmesini (Enterferans - Interference) engellemek.

## 2. Neden İzin Almalıyız?
Eğer uydunuz uzaya çıkar, antenlerini açar ve rastgele bir frekansta "Ben buradayım!" diye yüksek güçle (Örn: 2 Watt) yayın yapmaya başlarsa, o frekansı kullanan Uluslararası Uzay İstasyonu'nun (ISS), polis telsizlerinin veya havacılık radarlarının iletişimini kesebilirsiniz (Jamming).
Radyo frekans spektrumu dünyadaki en değerli doğal kaynaktır ve uluslararası kanunlarla korunur. İzni (Lisansı) olmayan uyduların rokete binmesine **KESİNLİKLE** izin verilmez.

## 3. İzin Süreçleri ve Kurumlar

Bir CubeSat uçurmadan yaklaşık 1.5 - 2 YIL önce bu süreç başlatılmalıdır (Bürokrasi çok yavaştır). Süreç genellikle 3 ayakta yürütülür:

### A. IARU (International Amateur Radio Union) Koordinasyonu
* CubeSat'ların çoğu, "Deneysel" veya "Eğitim" amaçlı olduğu için Amatör Telsiz Bantlarını (144-146 MHz VHF veya 435-438 MHz UHF) kullanır.
* Amatör bantta uçabilmek için görevinizin **ticari (para kazandıran)** olmaması gerekir ve telemetri formatınızın (Decoding algoritmanızın) herkese açık (Open Source) olması şarttır. Tüm amatör radyocular uydunuzu dinleyebilmelidir.
* IARU'ya başvurulur, onlar size "Pekala, senin uydun 437.250 MHz'de, maksimum 1 Watt güçle ve 9600 bps hızla çalışabilir" diyerek bir "Frekans Koordinasyon Belgesi" verirler.

**Sık Kullanılan Amatör (Eğitim/Üniversite) CubeSat Frekans Bantları:**
| Bant (Band) | Frekans Aralığı | CubeSat Kullanım Amacı | Anten Tipi | Link Kapasitesi |
| :--- | :--- | :--- | :--- | :--- |
| **VHF (2 Metre)** | 144 - 146 MHz | Telekomut (Uplink), Düşük Hız (1200 bps) | Dipol / Monopol (Uzun) | Çok Düşük |
| **UHF (70 cm)** | 435 - 438 MHz | Telemetri (Downlink), Beacon (9600 bps) | Dipol / Monopol (Orta) | Düşük |
| **S-Band (13 cm)**| 2400 - 2450 MHz| Yüksek Hızlı Veri İndirme (Payload - Mbps) | Patch (Yama) Anten | Yüksek (Yönlü) |

### B. Ulusal Otorite (BTK / FCC vb.)
* Uydunun fırlatılacağı ülkeye veya yer istasyonunun bulunduğu ülkeye göre ulusal otoriteden (Türkiye'de Bilgi Teknolojileri ve İletişim Kurumu - BTK, ABD'de FCC) "Deneysel Uzay Radyo Lisansı" alınması gerekir.
* Bu kurumlar IARU belgenize bakar ve size resmi yayın izni verir.

### C. ITU (International Telecommunication Union)
* Uyduların uzaydaki ana düzenleyicisidir. Dünyadaki tüm uydular (Ticari, askeri, sivil) ITU'ya kaydedilir (API - Advance Publication Information).
* ITU'nun amacı, sizin uydunuzun sinyalinin komşu ülkenin uydusuyla çakışmamasını (Enterferans) garanti etmektir.
* Bu işlemi genellikle sizin adınıza ulusal otoriteniz (Örn: BTK) Cenevre'ye bildirir.

## 4. De-Orbit (Yörüngeden Düşürme) ve Uzay Çöpü Taahhütnamesi
Lisans başvurusunda sizden sadece telsiz bilgileri istenmez. 
Uluslararası Uzay Hukuku (Space Debris Mitigation Guidelines) gereğince, LEO yörüngesindeki uydunuzun **görevi bittikten sonraki 25 YIL İÇİNDE** atmosfere girip tamamen yanacağına dair bir analiz (Örn: NASA DAS yazılımı ile yapılmış analiz) sunmanız zorunludur. Eğer uydunuz 50 yıl yörüngede kalacak (Uzay çöpü olacak) yüksek bir yörüngeye (Örn: 800 km) atılacaksa, ona bir "Sürüklenme Yelkeni (Drag Sail)" veya motor eklemek zorundasınız.

## 5. Sık Yapılan Hatalar
* "Uyduyu üretelim, son 3 ay kala frekans iznini alırız." demek. Bu süreçler en iyi ihtimalle 9 ay, genelde 1.5 yıl sürer. İzin alamadığınız için uydunuz üretilmiş olsa bile rafta bekler.
* Ticari (Görüntü satma vb.) bir CubeSat yapıp IARU'ya başvurmak. IARU uydunuzu ticari olarak fişlerse frekans vermez, milyon dolarlar ödeyip ticari frekans bantlarını (Örn: Ku-Band) ITU'dan kiralamanız gerekir.
