# Link Bütçesi (Link Budget)

## 1. Amaç
Uydudan çıkan RF sinyalinin yer istasyonuna ulaşana kadar maruz kalacağı tüm kazanç ve kayıpları hesaplayarak, sinyalin alıcıda çözülüp çözülemeyeceğini (SNR ve Margin değerlerini) matematiksel olarak kanıtlamak.

## 2. Nedir?
Tıpkı güç bütçesi (Power Budget) gibi, Link Bütçesi de haberleşme sisteminin "Muhasebe Defteridir". Sinyal vericiden (Transmitter) çıkar, kablolardan geçer, antene ulaşır, uzay boşluğuna yayılır, atmosferden geçer, yer istasyonu antenine çarpar ve yerdeki alıcıya girer. Tüm bu yoldaki (+) Kazançlar ve (-) Kayıplar toplanır. Sonuç, alıcının "Duyma Sınırından (Sensitivity)" yüksekse iletişim kurulabilir.

## 3. Temel Link Denklemi

Tüm hesaplamalar **dB (Desibel)** cinsinden yapılır, çünkü desibeller logaritmik olduğu için doğrudan toplanıp çıkarılabilir.

**Friis İletim Denklemi (Friis Transmission Equation):**
Sinyalin boşlukta yayılırken gücünün nasıl değiştiğini açıklar. İdeal bir senaryoda alınan güç:
$$ P_r = P_t + G_t + G_r - L_s - L_a - L_r $$

* **Pt (Transmitter Power):** Uydunun verici çıkış gücü. (Örn: 2 Watt = 33 dBm).
* **Gt (Transmitter Antenna Gain):** Uydu anteninin sinyali yönlendirme kazancı. (Örn: Basit Dipol anten için ~2 dBi).
* **Ls (Free Space Path Loss - FSPL):** Uzay boşluğundaki yayılma kaybı. En büyük düşmandır. Mesafe iki katına çıkarsa sinyal gücü dört kat azalır.
  > **FSPL Formülü:**
  > $$FSPL (dB) = 20 \log_{10}(d) + 20 \log_{10}(f) + 32.44$$
  > $d$: Mesafe (km), $f$: Frekans (MHz). 
  > (LEO yörünge için 400 MHz'de genellikle -140 dB civarındadır).
* **La (Atmospheric Losses):** Atmosferdeki yağmur, oksijen emilimi ve iyonosfer kayıpları. (UHF için 1-2 dB, S/X-Band için çok yüksektir).
* **Gr (Receiver Antenna Gain):** Yer istasyonundaki dev çanak antenin kazancı. (Örn: 3 metrelik çanak için +30 dBi).
* **Lr (Receiver System Losses):** Yer istasyonu kablolarındaki zayıflamalar.

## 4. Kritik Metrikler

### A. Eb/No (Energy per bit to Noise power spectral density ratio)
Sinyalin gücünün, uzaydaki termal gürültüye (Noise) oranıdır. Eğer sinyaliniz gürültünün altındaysa (Eb/No çok düşükse), yer istasyonu sadece "Cızırtı" duyar, veriyi çözemez.
Her modülasyon tipinin (Örn: BPSK, QPSK) çalışabilmesi için minimum bir Eb/No eşiği vardır (Örn: BPSK için ~10 dB).

### B. Link Margin (Bağlantı Payı)
Link bütçesi hesabının en son satırıdır.
* **Link Margin = Hesaplanan Eb/No - Gerekli Minimum Eb/No**
* Eğer Margin **negatif (-) çıkarsa**, o uydu yer istasyonuyla KESİNLİKLE iletişim kuramaz.
* Tasarım kuralı olarak, yörünge şartlarındaki beklenmedik hava olayları ve gürültüler için daima **+3 dB ile +6 dB arasında** bir Link Margin hedeflenmelidir.

## 5. Sık Yapılan Hatalar
* Uydunun ufukta (Horizon) belirdiği andaki mesafesi ile tam tepeden (Zenith) geçtiği andaki mesafesini aynı sanmak. Bir LEO uydusu tepeden geçerken 500 km, ufuktayken 1500 km uzaktadır. Link bütçesi her zaman **En Kötü Durum (Worst-Case - Ufuk mesafesi)** için hesaplanmalıdır.
* Uydunun kendi içindeki kablo ve konnektör kayıplarını (Insertion loss) Link bütçesine dahil etmeyi unutmak. RF kabloları kısacık bile olsa sinyali 1-2 dB zayıflatabilir.
