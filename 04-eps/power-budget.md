# Güç Bütçesi (Power Budget)

## 1. Amaç
Uydunun yörüngedeki çeşitli çalışma modlarında (Safe, Nominal, Comms, Payload) ne kadar enerji harcadığını ve güneş panellerinin bu ihtiyacı karşılamaya yetecek enerjiyi üretip üretemeyeceğini (Power Positive olup olmadığını) matematiksel olarak kanıtlamak.

## 2. Nedir?
Güç bütçesi, bir uydunun tasarımındaki en kritik belgedir. Bütün alt sistem tasarımcıları, güç bütçesindeki limitlere göre donanım seçmek zorundadır. Uydu yörüngede bir tam tur (Orbit) attığında, güneşli tarafta ürettiği toplam enerji, o tur boyunca harcadığı enerjiden fazla olmalıdır.

## 3. Güç Tüketimi (Power Consumption) Hesabı

Her modül için farklı operasyonel modlarda çekilen güç listelenir.
* **Safe Mode:** Uydu arızalandığında sadece hayati sistemlerin (OBC, Receiver) açık olduğu mod. Güç tüketimi minimumdur.
* **Nominal Mode:** Uydunun rutin çalıştığı, telemetri aldığı mod.
* **Payload Mode:** Görev yükünün (Kamera vs.) aktif olduğu, çok güç çeken mod.
* **Comms Mode:** Vericinin (Transmitter) açık olup veri indirdiği, en yüksek (Peak) gücün çekildiği mod.

**Örnek Basit Tüketim Tablosu:**

| Alt Sistem | Nominal Mod (W) | Payload Modu (W) | Comms Modu (W) |
| :--- | :---: | :---: | :---: |
| OBC | 0.5 | 0.5 | 0.5 |
| EPS | 0.2 | 0.2 | 0.2 |
| ADCS (RWs) | 1.0 | 2.5 | 1.0 |
| COM (Rx) | 0.3 | 0.3 | 0.3 |
| COM (Tx) | 0.0 | 0.0 | **8.0** |
| Payload | 0.0 | **5.0** | 0.0 |
| **Toplam Tüketim** | **2.0 W** | **8.5 W** | **10.0 W** |

## 4. Güç Üretimi (Power Generation) Hesabı

Güneş panellerinin ne kadar enerji ürettiği hesaplanmalıdır.

### İlgili Formüller

Güneş Sabiti (Solar Constant), Dünya yörüngesinde ortalama $S = 1367 \, W/m^2$ dir.

Bir güneş panelinden alınabilecek güç:
$$ P_{gen} = S \times A \times \eta \times \cos(\theta) $$

* $A$: Güneş hücrelerinin aktif alanı ($m^2$)
* $\eta$: Güneş hücresinin verimliliği (Efficiency) (Örn: %30 = 0.30)
* $\theta$: Güneş ışınlarının panele geliş açısı. Panel tam güneşe bakıyorsa $\cos(0^\circ) = 1$. (Worst-case analizinde bu açı uydunun dönüşüne göre ortalamaya vurulur).

**Güç Üretimi (Watt-Saat) Formülü:**
Yörüngede geçen güneşli süre ($T_{daylight}$) saat cinsinden olmak üzere:
$$ E_{generated\_Wh} = P_{gen} \times T_{daylight} $$

## 5. Yörünge Enerji Dengesi (Orbital Energy Balance)

Uydunun LEO (Alçak Dünya Yörüngesi) yörünge periyodu (T) yaklaşık 90 dakikadır. Bunun 60 dakikası güneşte (Daylight), 30 dakikası gölgede (Eclipse) geçer.

> **Kritik Kural:** Güneşli bölgede üretilen enerji (Wh), hem uydunun güneşli bölgedeki ihtiyacını karşılamalı hem de gölge bölgede harcanacak enerjiyi karşılamak üzere **bataryayı tam şarj etmelidir**.

$$ E_{generated} > E_{consumed\_daylight} + E_{consumed\_eclipse} + E_{losses} $$

Burada $E_{losses}$, EPS regülatörlerindeki (%80-%90 verim) ısı kayıplarıdır.

## 6. Sık Yapılan Hatalar
* **Margin (Güvenlik Payı) Bırakmamak:** Tasarımın başında güç bütçesine en az %20 Margin eklenmelidir. Son dakika donanım değişiklikleri için bu pay hayat kurtarır.
* **Dönüşüm Kayıplarını (Efficiency Losses) Unutmak:** 3.3V çeken bir sensör 1 Watt harcıyorsa, bataryadan tam 1 Watt çekmez. Buck regülatörün verimi %85 ise, bataryadan yaklaşık 1.17 Watt (1 / 0.85) çekilir. Bu kayıplar bütçeye eklenmelidir.
* **Degradation (Hücre Yaşlanması) Hesaba Katmamak:** Güneş panelleri uzay radyasyonu yüzünden her yıl verim kaybeder (Örn: Yılda %2). Güç bütçesi EOL (End of Life - Görev Sonu) değerlerine göre yapılmalıdır.

## 7. Kaynaklar
* Spacecraft Systems Engineering (Fortescue, Stark, Swinerd) - Chapter: Electrical Power Systems
