# Takla Sönümleme (Detumbling)

## 1. Amaç
Uydunun fırlatıcıdan (Roketten) yay ile uzaya fırlatıldığı anda kendi etrafında sahip olduğu rastgele ve yüksek hızlı (Örn: Saniyede 10 derece) "Takla atma" (Tumbling) hareketini, güvenli bir şekilde yavaşlatarak (Neredeyse 0'a indirerek) uydunun yönelimini sabit (Stable) hale getirmek.

## 2. Neden İlk İş Detumbling'dir?
Uydu roketten fırladığında uzayda vahşice döner (Tumble).
* Eğer uydu çok hızlı dönüyorsa, güneş panelleri sadece anlık olarak güneşi görür ve bataryalar şarj olamaz (Güç hızla tükenir).
* Hızlı dönen bir uyduda Yıldız İzler (Star Tracker) fotoğrafları bulanık çeker ve uydunun nerede olduğunu bulamaz.
* Tepki Tekerleklerini (Reaction Wheels) takla atarken açarsanız, motorlar doygunluğa (Saturation) saniyeler içinde ulaşır ve yanabilirler.

Bu yüzden uydunun hayatındaki İLK ADCS GÖREVİ taklayı durdurmaktır.

## 3. B-Dot (B-Cross) Algoritması
Detumbling işlemi için endüstri standardı algoritmadır. İşin güzelliği şundadır: Uydunun "nereye" baktığını (Yönelimini) bilmesine GEREK YOKTUR. Sadece manyetik alanı ölçerek dönüş hızını keser.

### B-Dot Nasıl Çalışır?
* **Sensör:** Sadece Manyetometre (Dünyanın manyetik alanını ölçer) kullanılır.
* **Eyleyici:** Sadece Manyetik Tork Çubukları (Magnetorquers) kullanılır. (Tepki tekerlekleri kapalı tutulur).

**B-Dot Denklemi (Matematiksel Mantık):**
Uygulanacak manyetik moment (Dipol Moment - $\vec{m}$) şudur:
$$\vec{m} = -k \cdot \dot{\vec{B}}$$
* $k$: Pozitif bir kontrol kazancı (Tuning parametresi).
* $\dot{\vec{B}}$ (B-Dot): Manyetik alan vektörünün zamana göre türevi (değişimi). 
Bunu kesikli zamanda (Yazılımda) şöyle hesaplarız:
$$\dot{\vec{B}} \approx \frac{\vec{B}_{current} - \vec{B}_{previous}}{\Delta t}$$

Yazılım, Manyetik Tork Çubuklarına bu hesaplanan $\vec{m}$ yönünde ve büyüklüğünde akım basar. Uydunun yarattığı bu manyetik alan, Dünyanın manyetik alanına "sürtünerek" (Tıpkı bir fren balatası gibi) uyduyu yavaşlatır.

Manyetik alanın zamana göre değişimi sıfıra yaklaştığında ($\dot{\vec{B}} \approx 0$), uydunun Dünya'ya göre dönüş hızı büyük oranda sıfıra yaklaşmış demektir. Uydu yörüngede süzülür duruma gelir (Stabilized).

## 4. Detumbling Süreci
* Roketten atıldıktan sonra yasal 45 dakikalık sessizlik (Timer) süresi dolana kadar ADCS kapalıdır.
* Süre dolduğunda ADCS uyanır ve hemen B-Dot moduna girer.
* Yörüngeye ve uydunun ağırlığına bağlı olarak, Tork çubukları ile uydunun durdurulması **birkaç saatten 1-2 güne kadar** sürebilir (Tork çubukları çok zayıftır).
* Detumbling bittiğinde (Dönüş hızı saniyede < 0.5 derece), yazılım Sensör Füzyonunu (Güneş sensörü vs.) açar, Tepki Tekerleklerini (RW) devreye sokar ve Normal Operasyon moduna geçer.

## 5. Sık Yapılan Hatalar
* B-Dot çalışırken Tork çubukları elektrik (manyetik alan) yayar. Bu alan aynı anda çalışan Manyetometreyi kör eder (Kendi yarattığı alanı okur). **Kural:** B-Dot yaparken "Ölç-Hesapla-Ateşle" (Measure-Compute-Actuate) sıralaması zaman paylaşımlı (Time-Multiplexed) olmalıdır. Tork çubuğu açıkken manyetometre KESİNLİKLE OKUNMAZ. Tork kapatılır, manyetik alanın sönmesi (decay) için 1-2 ms beklenir, okuma yapılır, sonra tork geri açılır.
