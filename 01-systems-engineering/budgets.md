# Sistem Bütçeleri (System Budgets)

## 1. Amaç
Uydunun kısıtlı kaynaklarını (kütle, güç, veri, haberleşme gücü) alt sistemlere dağıtmak ve tüm projenin limitler dahilinde başarıyla gerçekleşeceğini matematiksel olarak güvence altına almak.

## 2. Nedir?
Tıpkı finansal bir bütçe gibi, uydunun da sahip olduğu limitli kaynaklar vardır. Sistem Mühendisi (veya System Engineer) bu kaynakları Excel (veya benzeri bir araç) üzerinde listeler, alt sistemlere hedefler atar ve sürekli takip eder.

Eğer toplam bütçe aşılırsa, uydu ya uçamaz (kütle aşımı), ya çalışamaz (güç aşımı) ya da iletişim kuramaz (link aşımı).

## 3. Temel Uydu Bütçeleri

### A. Kütle Bütçesi (Mass Budget)
* **Kaynak:** Fırlatıcı (Roket) ve Deployer standardı (Örn: 3U CubeSat için max 4.0 kg).
* **Nasıl Yönetilir:** Her alt sistemin kütlesi miligram cinsinden ölçülür. (OBC: 120g, EPS: 150g, Batarya: 600g vb.).
* **Margin (Pay):** Projenin başında kütle tahminidir. Bu yüzden başlangıçta %20 Margin (Güvenlik payı) bırakılır. Kartlar üretilip tartıldıkça Margin %5'e kadar düşürülür.

### B. Güç Bütçesi (Power Budget)
* **Kaynak:** Güneş panellerinin yörüngede üretebildiği elektrik enerjisi.
* **Nasıl Yönetilir:** Uydunun modları (Safe, Nominal, Payload, Comms) baz alınarak, o modda hangi alt sistemin kaç Watt çektiği toplanır.
* Uydunun güneşli tarafta ürettiği enerji, gölgede (eclipse) ve güneşte harcadığı enerjiden **fazla olmalıdır**. Aksi takdirde batarya her yörüngede (Orbit) biraz daha boşalır ve uydu ölür (Power Negative).
* **Detay için bakınız:** [Power Budget](../04-eps/power-budget.md)

### C. Veri Bütçesi (Data/Storage Budget)
* **Kaynak:** Yerleşik hafıza kapasitesi (Flash, SD Card) ve aşağı yönde iletişim kapasitesi (Downlink).
* **Nasıl Yönetilir:** Sensörlerin ne sıklıkla (Sampling rate) veri ürettiği hesaplanır (Örn: Kamera 10 MB fotoğraf çekiyor, günde 10 kez = 100 MB veri/gün).
* Yer istasyonuyla görüşme süresi (Pass time) ve hız (Baudrate) çarpılarak "Günde kaç MB indirebiliriz?" sorusu yanıtlanır. Eğer üretilen veri, indirilebilen veriden fazlaysa uydu veri dolup taşar (Data Overflow).

### D. Link Bütçesi (Link Budget)
* **Kaynak:** RF vericisinin gücü (Tx Power), Anten Kazancı (Gain) ve mesafe (Path Loss).
* **Nasıl Yönetilir:** Sinyalin uzaydan Dünya'ya gelene kadar ne kadar zayıfladığı formüllerle (Friis Equation) hesaplanır. Yer istasyonundaki alıcının gürültü seviyesi (Noise) hesaba katılır.
* Hedef, sinyalin gürültünün en az 3-5 dB üzerinde (SNR Margin) kalmasıdır.
* **Detay için bakınız:** [Link Budget](../07-communications/link-budget.md)

### E. Diğer Bütçeler
* **Thermal Budget:** Üretilen ısının yayılma kapasitesi.
* **Pointing Budget:** ADCS sisteminin ne kadar hassas yönlenebileceğinin açısal bütçesi.
* **CPU / Memory Budget:** Uçuş yazılımının mikrodenetleyicinin işlem gücünü (CPU Load) and RAM'ini % kaç oranında kullandığı.

## 4. Margin (Güvenlik Payı) Felsefesi
Hiçbir zaman elinizdeki 100 birim kaynağın 100'ünü de alt sistemlere dağıtmayın. Sistem Mühendisi, beklenmeyen sorunlar için kaynağın (kütle, güç vb.) her zaman **%15 ile %25'ini cebinde tutmalıdır**. Projenin sonuna (CDR - Critical Design Review) gelindiğinde bu margin kullanılabilir.

**Toplam Kütle Marjı (Total Mass Margin) Denklemi:**
$$M_{margin} = M_{limit} - \sum_{i=1}^{n} (m_i \times (1 + C_i))$$
* $M_{limit}$: Fırlatıcı kütle limiti (Örn: 4.0 kg)
* $m_i$: Alt sistemin baz kütlesi
* $C_i$: Alt sistemin olgunluk (Maturity) katsayısı (Hazır COTS parça için %5, Yeni tasarım için %20)

## 5. Sık Yapılan Hatalar
* **Kabloları Unutmak:** Kütle bütçesi yapılırken kartlar ve şasi hesaplanır, ancak uydunun içini saran kabloların kütlesi unutulur (Kablolar genellikle sandığınızdan çok daha ağırdır).
* **Peak vs Average (Anlık vs Ortalama):** Güç bütçesinde bir bileşenin anlık çektiği tepe gücü ile ortalama gücü karıştırmak.
* **"Data Budget" İhmali:** Uydunun belleği büyüktür ancak anten hızı yavaştır. Çekilen devasa boyuttaki fotoğrafların yere inmesinin aylar süreceğinin fırlatıldıktan sonra fark edilmesi.
