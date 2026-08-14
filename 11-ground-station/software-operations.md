# Yer İstasyonu Yazılımı ve Operasyonlar (Software & Operations)

## 1. Amaç
Uydunun yörüngedeki konumunu matematiksel olarak tahmin edip donanımları (Anten Motoru ve Telsiz) yönetmek ve alınan dijital verileri (Telemetri) anlamlı grafiklere / tablolara dönüştürmek (Mission Control Client).

## 2. TLE (Two-Line Element Set) ve Yörünge Tahmini
Uydunuz uzaya fırlatıldığında, ABD Uzay Kuvvetleri (USSPACECOM) veya sivil radar ağları (NORAD) uydunuzu radarla tespit eder ve uydunuzun yörünge parametrelerini içeren 2 satırlık bir metin dosyası yayınlar. Buna **TLE** denir.

* *Örnek TLE:*
  ```text
  1 25544U 98067A   21274.54418657  .00001099  00000-0  28172-4 0  9997
  2 25544  51.6433 133.5670 0004121 213.9181 212.0163 15.48834457305141
  ```
* Bu metnin içinde uydunun yörünge eğimi (Inclination), periyodu ve o anki konumu gizlidir. 
* Yer istasyonu yazılımı bu dosyayı internetten çeker ve **SGP4 Modeli** adı verilen matematiksel bir algoritma ile uydunun 10 dakika sonra tam olarak gökyüzünde nerede olacağını hesaplar.

**Skyfield ile TLE Çözümleme ve AOS Hesabı (Python):**
Yörünge analizi için yer istasyonunda sıklıkla `skyfield` kütüphanesi kullanılır.
```python
from skyfield.api import load, EarthSatellite

# 1. TLE verisi ve Zaman yüklenir
ts = load.timescale()
t = ts.now()
line1 = '1 25544U 98067A   21274.54418657  .00001099  00000-0  28172-4 0  9997'
line2 = '2 25544  51.6433 133.5670 0004121 213.9181 212.0163 15.48834457305141'
satellite = EarthSatellite(line1, line2, 'ISS (ZARYA)', ts)

# 2. Yer İstasyonunun konumu belirlenir (Örn: Ankara)
ground_station = load.wgs84.latlon(39.92, 32.85)

# 3. Uydunun şu anki yönelimi (Azimut, Yükseklik) hesaplanır
difference = satellite - ground_station
topocentric = difference.at(t)
alt, az, distance = topocentric.altaz()

print(f"Uydu Yüksekliği (Elevation): {alt.degrees:.2f}°")
print(f"Uydu Açısı (Azimuth): {az.degrees:.2f}°")
```

## 3. Mission Control Software (MCS) - Görev Kontrol Yazılımı
Anten uyduya döndü, SDR Telsiz sinyali aldı, Demodülatör (Örn: GNU Radio) sinyali "1 ve 0"lara (Bitstream) çevirdi. Şimdi bu 1 ve 0'ların ekranda bir anlam ifade etmesi gerekir.

MCS yazılımının (Örn: OpenMCT, Yamcs veya özel yazılımınız) görevleri:
1. **Veri Ayrıştırma (Parsing):** Gelen 1 ve 0'ları CCSDS paket yapısına veya kendi ICD (Arayüz) tanımınıza göre parçalara ayırır.
2. **Kalıbrasyon (Engineering Values):** Paketten çıkan `0xFA` (250) raw sensör değerini, polinom denklemiyle gerçek mühendislik birimine (Örn: `25.4 °C` Batarya Sıcaklığı) çevirir.
3. **Görselleştirme:** Grafikler (Plots), uyarı ışıkları ve 3D uydu modeliyle operatörün önüne sunar.
4. **Veritabanı (Storage):** Gelen her baytı, zaman etiketiyle (Timestamp) birlikte InfluxDB veya PostgreSQL gibi bir veritabanına kaydeder (Aylar sonra analizi için).

## 4. Pass (Geçiş) Operasyonları
Uydu yer istasyonunun üzerinden geçerken (Pass süresi 10 dakika), operatörün KESİNLİKLE uydunun Telemetrisini izleyip "Acaba şu komutu mu atsam?" diye düşünme vakti YOKTUR.
* Her geçişten saatler önce bir **Pass Planı (Script/Makro)** hazırlanır.
* Örn: Saniye 0 (Uydu belirdi): Anten kilitlen, Ping at. Saniye 30: Telemetriyi indir. Saniye 90: Batarya sağlamsa Görev Yükü kamerasını aç komutunu yolla. Saniye 180: Fotoğrafı indirmeye başla...
* Bu işlemler manuel değil, Python veya bash scriptleri ile tam otomatik olarak yapılır. İnsan operatör (Flight Director) sadece kırmızı alarmları (Örn: Batarya düşük) izler ve gerekirse iptal (Abort) komutu atar.

**Örnek Python Otomasyon Betiği (Pass Script):**
```python
import time
from ground_station_api import Radio, Antenna, Telecommand

def execute_pass_plan():
    print("Pass Başlıyor (AOS - Acquisition of Signal)")
    
    # Anteni uyduya yönlendir ve radyoyu aç
    Antenna.track_satellite("CUBESAT-1")
    Radio.start_doppler_tracking()
    
    # 30 saniye bekle, sinyal otursun
    time.sleep(30)
    
    # Uyduya ping at ve Telemetriyi iste
    Telecommand.send_ping()
    hk_data = Telecommand.request_housekeeping()
    
    # Uydunun sağlığını kontrol et
    if hk_data.battery_voltage < 7.0:
        print("KRİTİK: Batarya Düşük! Uyduyu Safe Mode'a alıyorum.")
        Telecommand.send_cmd("SET_SAFE_MODE")
    else:
        print("Uydu Sağlıklı. Görev Yükü verisi indiriliyor...")
        Telecommand.send_cmd("DUMP_PAYLOAD_DATA")
        
    # Ufuktan kaybolana kadar bekle (LOS - Loss of Signal)
    wait_for_los()
    
    print("Pass Bitti. Anten park ediliyor.")
    Antenna.park()
```

## 5. Sık Yapılan Hatalar
* **Güncel Olmayan TLE Kullanmak:** Yörünge her gün (Atmosferik sürtünme nedeniyle) ufak ufak değişir. Yer istasyonu yazılımının TLE verisini en az 2 günde bir (ideal olarak her gün) internetten otomatik çekip güncellememesi, antenin tamamen boş uzaya bakmasına (Uyduyu kaçırmasına) neden olur.
* **Saati Senkronize Etmemek:** Uçuş bilgisayarı (OBC) ile Yer istasyonu bilgisayarı (NTP üzerinden) milisaniye seviyesinde senkron (Eşzamanlı) değilse, uydudan gelen "Saat 15:30'da şu hatayı aldım" paketi yer istasyonu veritabanında "Saat 15:35'te alındı" olarak kaydedilir. Sorun çözerken (Debugging) zaman çizelgeleri uyuşmadığı için mühendisler çıldırır.
