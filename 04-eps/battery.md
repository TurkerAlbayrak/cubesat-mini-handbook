# Batarya (Battery)

## 1. Amaç
Uydunun gölgede (Eclipse) veya güneş panellerinin ürettiğinden daha fazla güç gerektiren durumlarda (Comms, Payload) ihtiyaç duyduğu enerjiyi sağlamak.

## 2. Nedir?
CubeSat'larda genellikle şarj edilebilir (Secondary) **Lityum İyon (Li-ion)** veya **Lityum Polimer (Li-Po)** batarya hücreleri kullanılır. 18650 form faktöründeki (silindirik) Li-ion hücreler uzay tarihçesi (Flight Heritage) çok yüksek olduğu için en yaygın seçimdir.

## 3. Batarya Terminolojisi ve Formüller
* **Kapasite (Capacity):** Bataryanın depolayabildiği yük miktarı. Genellikle mAh (Miliamper-saat) veya Wh (Watt-saat) cinsinden ölçülür. 
  > **Formül:** $Enerji (Wh) = Kapasite (Ah) \times Nominal \ Voltaj (V)$
* **DOD (Depth of Discharge - Deşarj Derinliği):** Bataryanın kapasitesinin yüzde kaçının kullanıldığı. LEO yörüngesinde günde 15 kez şarj/deşarj (Cycling) olur. Eğer her yörüngede bataryanın %80'ini kullanırsanız (DOD %80), batarya birkaç ay içinde ölür. LEO uydularında DOD genellikle **%20 - %30** civarında tutulur.
  > **Örnek Hesap:** Gölge süresi boyunca uydu $10 \ W$ harcıyorsa ve gölge süresi $35 \ dakika$ ($0.58 \ saat$) ise:
  > $Gereken \ Enerji = 10 \ W \times 0.58 \ h = 5.8 \ Wh$
  > %20 DOD kuralına göre uydudaki toplam batarya kapasitesi en az: $5.8 \ Wh / 0.20 = 29 \ Wh$ olmalıdır.
* **C-Rate:** Şarj veya deşarj akımının kapasiteye oranı. (Örn: 2000 mAh bataryadan 1000 mA çekiyorsanız C-Rate = 0.5C'dir). Uzay pilleri yüksek C-Rate'lerde deşarj edilmek istenmez.
* **EOL (End of Life):** Bataryanın kimyasal ömrünün bittiği (kapasitesinin %80'in altına düştüğü) nokta. Hesaplamalar her zaman EOL değerine göre (Worst-case) yapılır.

## 4. Konfigürasyon (Series / Parallel)
Batarya hücreleri ihtiyaç duyulan voltaj ve kapasiteye göre dizilir:
* **Series (Seri - S):** Voltajı artırır. (Örn: 2 hücre seri (2S) -> $3.7V + 3.7V = 7.4V$ Nominal).
* **Parallel (Paralel - P):** Kapasiteyi (ve maksimum akımı) artırır. (Örn: 2 hücre paralel (2P) -> $2000mAh + 2000mAh = 4000mAh$).
* **2S2P Yapısı:** 4 adet hücrenin kullanıldığı çok standart bir CubeSat batarya konfigürasyonudur (7.4V, ~5000mAh civarı kapasite sağlar).

## 5. Çevresel Toleranslar ve Kısıtlar
Lityum iyon piller uzay ortamına karşı çok hassastır:
* **Vakum:** Sıvı elektrolit içeren piller (Li-Po gibi) vakumda şişebilir veya sızdırabilir (Outgassing). Hermetik olarak mühürlenmiş (Hermetically sealed) 18650 hücreler bu nedenle tercih edilir.
* **Sıcaklık:** Lityum piller **ASLA 0°C'nin altında şarj edilmemelidir**. Lityum kaplama (Lithium plating) oluşur ve pil kısa devre yapıp patlayabilir. Deşarj ise -20°C'ye kadar mümkündür. 0°C altına düştüğünde EPS, pillerin etrafına sarılı ısıtıcıları (Heaters) açmak zorundadır.

## 6. Sık Yapılan Hatalar
* Pilleri vakum odasında (TVAC) test etmeden uydunun içine yerleştirmek.
* Batarya kapasitesini seçerken DOD değerini hesaba katmamak (Örn: Bize 10Wh lazım deyip tam 10Wh pil koymak. DOD %20 ise aslında 50Wh'lik pil dizilimine ihtiyacınız vardır).
* Bataryaları lehimlerken (Spot welding yerine lehim teliyle) aşırı ısıtıp iç kimyasını bozmak.

## 7. İlgili Dokümanlar
* Bataryanın nasıl güvenle şarj edileceğini öğrenmek için: [Batarya Yönetim Sistemi (BMS)](battery-management.md)
