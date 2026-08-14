# Uzay Çevresi ve Isıl Yükler (Space Environment)

## 1. Amaç
Uydunun yörüngede maruz kaldığı dış ısı kaynaklarını (Güneş, Dünya) ve uydunun kendi ürettiği iç ısıyı (Internal Dissipation) tanımlamak.

## 2. Isı Transferinin Temelleri
Dünya'da ısı üç yolla transfer edilir:
1. **İletim (Conduction):** Katı maddeler üzerinden (Örn: Çay kaşığının ısınması).
2. **Taşınım (Convection):** Sıvı veya gaz akışıyla (Örn: Rüzgar, PC fanı).
3. **Işıma (Radiation):** Elektromanyetik dalgalarla (Örn: Güneşin bizi ısıtması).

**Uzay Kuralı:** Uzayda (vakum) hava olmadığı için TAŞINIM (Convection) SIFIRDIR. Bir ısıyı uydunun içinde bir karttan diğerine taşımak için İletimi (Alüminyum şasi üzerinden), ısıyı uydudan tamamen atmak veya almak için sadece Işımayı (Radiation) kullanabilirsiniz.

## 3. Uzaydaki Dış Isı Kaynakları

Uydu yörüngede (Özellikle LEO'da) 3 temel dış kaynaktan ısı alır:

### A. Solar Flux (Güneş Işıması)
* En büyük ısı kaynağıdır. Dünya yörüngesinde (1 AU) birim alana düşen güneş enerjisi sabiti yaklaşık **1361 W/m²**'dir.
* Uydunuzun Güneşe bakan yüzeyi (Sun-pointing) doğrudan bu ısıyı emer ve o yüzey hızla ısınır (100°C'leri geçebilir).

### B. Albedo (Dünya'dan Yansıyan Güneş)
* Güneş ışınları Dünya'ya çarpar ve atmosfer/bulutlar/okyanuslar üzerinden tıpkı bir ayna gibi uyduya geri yansır.
* Bu yansıma değerine Albedo katsayısı denir (Dünya için ortalama **0.30** civarıdır, yani Güneş ışığının %30'u uzaya yansır). 
* Uydunun Dünya'ya (Nadir'e) bakan yüzeylerini ciddi şekilde ısıtır.

### C. Earth IR (Dünyanın Kızılötesi Işıması)
* Dünya, Güneşten aldığı ısıyla ısınır ve kendisi de uzaya Kızılötesi (IR) dalga boyunda (sıcaklık) yayar. Ortalama **230-240 W/m²**'lik bir enerjidir.
* LEO yörüngesindeki uydular (Dünyaya yakın oldukları için) bu ısıyla karanlıkta (Eclipse) bile karşı karşıyadır.

## 4. Tutulma (Eclipse / Gölge)
LEO yörüngesindeki bir uydu (Örn: 400 km) Dünya etrafında turunu ~90 dakikada atar.
* Bu sürenin yaklaşık **60 dakikası** Güneş altındadır (Aşırı ısınma - Hot Case).
* Yaklaşık **30 dakikası** Dünyanın gölgesindedir (Aşırı soğuma - Cold Case). 
* Bu 90 dakikalık (Thermal Cycling) şoklar, malzemelerin sürekli genleşip büzüşmesine neden olur. Termal analiz (Örn: Siemens NX, Thermal Desktop) bu 90 dakikalık döngüyü (Transient Analysis) simüle etmek üzerine kuruludur.

## 5. İç Isı Üretimi (Internal Dissipation)
Dış yüklerin dışında, uydunun içindeki donanımlar da ısı üretir.
* Bir verici (Tx) 5 Watt RF gücü basmak için bataryadan 15 Watt çeker. Geriye kalan 10 Watt doğrudan "Isı"ya (Waste heat) dönüşür.
* Eğer bu 10 Watt işlemcinin (Veya PA - Power Amplifier'ın) üzerinden alüminyum şasiye aktarılmazsa, çip dakikalar içinde 125°C'yi aşar ve yanar. 

**Termal Tasarımın Altın Denklemi (Enerji Dengesi):**
$$Q_{solar} + Q_{albedo} + Q_{IR} + Q_{internal} = Q_{radiated} + mc\frac{dT}{dt}$$
Burada $Q_{radiated}$, uydunun uzaya attığı (soğuduğu) ısıdır ve **Stefan-Boltzmann Yasası** ile hesaplanır:
$$Q_{radiated} = \epsilon \sigma A T^4$$
* $\epsilon$: Yüzeyin emisyon (yayma) katsayısı (0 ile 1 arası).
* $\sigma$: Stefan-Boltzmann sabiti ($5.67 \times 10^{-8} \ W/m^2K^4$).
* $A$: Işıma yapan yüzey alanı ($m^2$).
* $T$: Yüzeyin mutlak sıcaklığı (Kelvin).

Bu denkleme göre, uyduyu soğutmanın tek yolu yüzeyin Emisyon katsayısını ($\epsilon$) artırmak (Örn: Siyah boya) veya Yüzey alanını ($A$) artırmaktır (Örn: Termal radyatör eklemek).
