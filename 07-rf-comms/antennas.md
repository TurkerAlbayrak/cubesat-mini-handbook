# Antenler (Antennas)

## 1. Amaç
Telsiz modülünden (Transceiver) gelen elektriksel RF sinyallerini uzay boşluğuna elektromanyetik dalgalar olarak yaymak ve yer istasyonundan gelen dalgaları toplayarak elektrik sinyaline dönüştürmek.

## 2. Anten Türleri ve Kullanım Alanları

Uydu sistemlerinde (Özellikle CubeSat) görev tanımına ve kullanılan frekansa göre antenler ikiye ayrılır:

### A. Yönsüz (Omnidirectional) Antenler
* **Özellikleri:** Sinyali uzaya küresel bir şekilde (veya simit/donut şeklinde) her yöne yayarlar.
* **Kullanım:** VHF ve UHF bantlarında (Telemetri ve Telekomut) kullanılırlar.
* **Avantajı:** Uydunun yönelimi (Pointing) bozulsa, uydu takla atsa bile yer istasyonuyla iletişim KOPMAZ. Çünkü her yöne yayın yapmaktadır (ADCS'den bağımsızdır). 
* **Tasarım:** CubeSat'larda genellikle açılabilir "Monopol", "Dipol" veya "Turnstile (Çapraz Dipol)" anten yapıları kullanılır. (Bkz: [Açılabilir Mekanizmalar](../02-mechanical-design/deployables.md)).

**Yarım Dalga Dipol (Half-Wave Dipole) Boyu Hesabı:**
Bir monopol veya dipol antenin rezonansa girmesi için boyunun iletilen sinyalin dalga boyuyla orantılı olması gerekir.
$$ L = \frac{142.5}{f} $$
* $L$: Anten elemanının boyu (Metre)
* $f$: İletim frekansı (MHz)
Örneğin 437 MHz UHF bandında iletişim kuracak bir uydunun dipol kol uzunluğu yaklaşık $142.5 / 437 \approx 0.32$ metre (32 cm) olmalıdır.

### B. Yönlü (Directional / High Gain) Antenler
* **Özellikleri:** Sinyali bir el feneri (ışın - beam) gibi tek bir noktaya çok güçlü bir şekilde odaklarlar (Gain/Kazanç çok yüksektir).
* **Kullanım:** S-Band ve X-Band gibi yüksek hız (Megabit/s) gerektiren Görev Yükü (Kamera) veri indirmelerinde kullanılırlar.
* **Dezavantajı:** ADCS sistemine doğrudan bağımlıdır. Uydunun kamerası (veya anten yüzeyi) tam olarak yer istasyonunu (Nadir Pointing) hedeflemelidir. Eğer uydu 5-10 derece saparsa (Pointing Error), yer istasyonundaki sinyal tamamen kaybolur (Sinyal konisi - Beamwidth dışına çıkılır).
* **Tasarım:** Patch (Yama) antenler veya boynuz (Horn) antenler şeklindedir. Gövdenin yüzeyine yapışıktır, açılmalarına gerek yoktur (Yüksek frekans, küçük boyut demektir).

## 3. Kutuplaşma (Polarization)
Bir antenin yaydığı elektromanyetik dalganın salınım yönüdür.
* **Doğrusal (Linear):** Dikey veya Yatay. Uzayda genellikle tercih edilmez çünkü uydu döndükçe kutuplaşma değişir, yer istasyonuyla aralarında "Polarizasyon Kaybı (Polarization Mismatch Loss)" oluşur ve sinyal uçar.
* **Dairesel (Circular - RHCP / LHCP):** Uydu haberleşmesi için fiili standarttır (Right-Hand veya Left-Hand Circular Polarization). Dalga uzayda bir tirbuşon gibi döne döne ilerler. Uydunun nasıl döndüğünden veya takla attığından bağımsız olarak yer istasyonu anteni sinyali her zaman yakalar.

## 4. Anten Uyumlandırma (Impedance Matching)
Antenin tasarımı, telsiz modülünün empedansına (Genellikle 50 Ohm) tam olarak uymalıdır.
Eğer uymazsa, telsizden gelen sinyal antene girmez, "Geri yansır" (VSWR - Voltage Standing Wave Ratio). Bu yansıma hem sinyal gücünü (Link Bütçesini) düşürür, hem de geri dönen yüksek güç telsizin amplifikatörünü (PA) ısıtarak yakabilir.

## 5. Sık Yapılan Hatalar
* Anten tasarımını bilgisayarda (Örn: CST/HFSS) "Boş uzayda tek başına" yapmak. Anten, CubeSat gövdesine (Alüminyum) monte edildiğinde, o gövde antenin bir parçası (Ground Plane) gibi davranır ve antenin frekansını (Rezonans noktasını) tamamen kaydırır. Anten tasarımı **her zaman uydu gövdesiyle birlikte** simüle edilmelidir.
* Yüksek güçlü bir X-Band patch antenin hemen yanına GPS anteni koymak. X-Band yayına başladığı an GPS antenini sağır eder (Desense) ve uydunun konum bilgisini kaybetmesine yol açar (Antenler birbirinden uzağa yerleştirilmelidir).
