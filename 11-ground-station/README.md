# Yer İstasyonu (Ground Station)

## 1. Amaç
Dünya yörüngesinde hızla hareket eden uyduyu yeryüzünden takip etmek, ondan gelen zayıf RF sinyallerini yakalayıp dijital veriye (Telemetri) çevirmek ve uyduya güvenli komutlar (Telekomut) göndermek.

## 2. Nedir?
Yer istasyonu, uzay görevinin dünyadaki kontrol merkezidir. En az bir bilgisayar, bir telsiz (SDR veya Analog), bir güçlendirici (LNA/PA) ve gökyüzünü tarayabilen yönlendirilebilir (Motorlu - Rotator) bir antenden oluşur.
Uydu mühendisliğinde çok ünlü bir söz vardır: **"Yer istasyonun kadar konuşursun."** Uydunuz ne kadar mükemmel olursa olsun, yerdeki anteniniz bozuksa uydunuz uzay çöplüğünden farksızdır.

## 3. Neden Önemlidir?
LEO (Alçak Dünya Yörüngesi) uyduları gökyüzünde sabit durmazlar. Ufuktan (Horizon) doğarlar, tam tepeye (Zenith) çıkarlar ve diğer ufuktan batarlar. Bu geçiş (Pass) süresi ortalama **sadece 10-15 dakika** sürer.
Günde en fazla 3-4 kez (o da iyi ihtimalle) üstünüzden geçerler. Toplamda uydunuzla iletişim kurabileceğiniz süre günde sadece 45 dakikadır. Bu kısa sürede antenin uydunun hızına mükemmel yetişmesi ve veriyi indirmesi gerekir.

## 4. Temel Kavramlar ve İlgili Dokümanlar
* **Donanım ve Takip:**
  - [Antenler ve Uydu Takibi (Antennas & Tracking)](antennas-tracking.md)
* **Yazılım ve Operasyon:**
  - [Yer İstasyonu Yazılımı ve Operasyonlar (Software & Operations)](software-operations.md)

## 5. SatNOGS (Küresel Yer İstasyonu Ağı)
Sadece kendi üniversitenizin / şirketinizin çatısındaki antene güvenirseniz, uydu günde sadece 45 dakika sizinledir. Dünyanın diğer tarafındayken körsünüzdür.
**SatNOGS** (Satellite Networked Open Ground Station), tüm dünyadaki amatör radyocuların ve üniversitelerin yer istasyonlarını internet üzerinden birleştiren açık kaynaklı bir ağdır. Eğer uydunuzun frekansları SatNOGS'a eklenirse, uydunuz Japonya'dan geçerken bir Japon öğrencinin anteni uydunuzu dinler ve veriyi internet üzerinden size yollar. (Amatör uydular için mükemmel bir cankurtarandır).

## 6. Sık Yapılan Hatalar
* "Uyduyu fırlatalım, yörüngeye oturana kadar geçen 1 ay içinde yer istasyonunu kurarız" demek. Yer istasyonu, uydu daha laboratuvardayken (FlatSat) KESİNLİKLE bitmiş olmalı ve aylar boyunca test (End-to-End Test) edilmiş olmalıdır.
* Yer istasyonunu çok karlı/rüzgarlı bir bölgeye kurup, antenin motorlarına (Rotator) bakım yapmamak (Gres yağının donması sonucu antenin kilitlenmesi ve uyduyu takip edememesi).
