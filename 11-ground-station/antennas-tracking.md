# Antenler ve Uydu Takibi (Antennas & Tracking)

## 1. Amaç
Gökyüzünde saniyede 7.5 km hızla hareket eden uyduyu mekanik olarak takip etmek ve uzaydan gelen mikrowatt seviyesindeki sinyalleri yakalayarak telsize iletmek.

## 2. Yer İstasyonu Anten Tipleri

Yer istasyonlarında genellikle yüksek kazançlı (Yönlü - Directional) antenler kullanılır. Çünkü uydunun sinyali dünyaya ulaştığında çok zayıftır. Yönlü anten, bir huni gibi sadece baktığı noktadaki sinyali toplar ve arkasındaki (Şehirdeki) gürültüleri duymaz.

### A. Yagi-Uda Antenler
* VHF ve UHF bantları için (Amatör ve üniversite CubeSat'larında) endüstri standardıdır.
* Eski ev çatılarındaki TV antenlerine benzerler. Çubuklar ne kadar çoksa, antenin kazancı (Gain) o kadar yüksek, ancak sinyal konisi (Beamwidth) o kadar dardır.
* CubeSat yer istasyonlarında genellikle aynı direk üzerinde yan yana bir VHF Yagi (Komut için) ve bir UHF Yagi (Telemetri için) bulunur.

### B. Parabolik Çanak Antenler (Dish)
* S-Band, X-Band ve üzeri yüksek frekanslar (Mikrodalga) için kullanılır.
* Çapları 3 metreden (Üniversite istasyonları) 30 metreye (NASA DSN) kadar çıkabilir. 
* Hedeflemeleri (Pointing) Yagi antenlere göre çok daha zor ve hassastır (Milisaniyelik hata bile sinyali kopartır).

## 3. Uydu Takibi (Tracking / Rotator) Sistemi

Uydular gökyüzünde bir yay çizer. Antenin bu yayı takip etmesi için iki eksenli bir motora (Rotator) ihtiyacı vardır:
1. **Azimuth (Azimut / Yatay Dönüş):** Antenin yere paralel olarak Kuzey (0°), Doğu (90°), Güney (180°) ve Batı (270°) ekseninde dönmesini sağlar.
2. **Elevation (Yükseklik / Dikey Kalkış):** Antenin burnunu Ufuk (0°) ile Tam Tepe (Zenith - 90°) arasında kaldırmasını sağlar.

Yazılım (Örn: Gpredict), uydunun konumunu hesaplar ve bu motorlara (Rotator Controller - Örn: Yaesu G-5500) RS-232 veya USB üzerinden saniyede bir kez "Azimut 145, Elevation 35 yap" şeklinde komut gönderir.

## 4. LNA (Düşük Gürültülü Yükselteç) Kullanımı
Yer istasyonlarında en kritik kural şudur: **LNA her zaman Antenin DİBİNDE (Direğin tepesinde) olmalıdır.**
Eğer uzaydan gelen zayıf sinyali antenle toplayıp, çatından aşağı bilgisayarınıza 15 metre kabloyla taşırsanız, sinyal kabloda (Cable Loss) tamamen yok olur. 
Sinyal antene değdiği saniye (kabloya girmeden önce) LNA çipiyle güçlü bir şekilde (Örn: +20 dB) yükseltilmeli, aşağıya (Bilgisayara) o şekilde indirilmelidir.

## 5. Doppler Etkisi ve Takibi (Doppler Shift Tracking)
Hareket halindeki bir ambülansın sireni size yaklaşırken ince (tiz), uzaklaşırken kalın (pes) duyulur. Buna Doppler Kayması denir. LEO uydusu o kadar hızlı hareket eder ki, RF sinyalleri de buna maruz kalır.

**Doppler Kayması Formülü:**
$$ f_d = f_0 \times \left(\frac{v}{c}\right) $$
* $f_d$: Frekans kayması (Doppler Shift)
* $f_0$: Uydunun nominal iletim frekansı
* $v$: Uydunun yer istasyonuna göre bağıl hızı (Radial Velocity)
* $c$: Işık hızı ($3 \times 10^8$ m/s)

* Uydu ufuktan size **yaklaşırken**, 437.000 MHz sinyali anteninize **437.010 MHz** (Yüksek) olarak çarpar.
* Uydu tam tepenizdeyken tam 437.000 MHz'dir.
* Uydu **uzaklaşırken** sinyal **436.990 MHz**'e düşer.

**Çözüm:** Yer istasyonu yazılımı, telsizinizin (SDR'ın) dinleme frekansını saniyede bir kez (Otomatik olarak) değiştirerek bu kaymayı kompanze etmelidir. Buna Doppler Tracking denir.

## 6. Sık Yapılan Hatalar
* **Rotator Kablo Dolanması (Cable Wrap):** Rotator eksenlerinde Limit (Sınır) switchleri yoksa veya yazılımda kablo sarma limiti ayarlanmamışsa, anten kendi etrafında döne döne tüm koaksiyel kabloları kopartır.
* **Sağırlaşma (Desensitization):** Yer istasyonunun hemen yanına/çevresine baz istasyonu (LTE) veya yüksek güçlü FM radyo vericisi kurulması. Bu güçlü yayınlar, LNA'nızın alıcı katını "Kör/Sağır" eder ve uzaydaki zayıf sinyali duyamazsınız. (Çözüm: Dar bantlı Band-Pass Filter (BPF) kullanımı).
