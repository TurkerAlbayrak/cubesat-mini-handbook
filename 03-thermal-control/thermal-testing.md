# Termal Vakum Testi (TVAC - Thermal Vacuum Chamber)

## 1. Amaç
Uydunun dünyadaki havadan (Konveksiyondan) soyutlanmış bir vakum tankı içerisine yerleştirilerek, uzaydaki sıcak ve soğuk çevrimlerinin (Thermal Cycling) simüle edilmesi ve termal modellemenin doğrulanması.

## 2. Nedir?
TVAC (Thermal Vacuum Chamber), içi devasa pompalarla vakumlanarak uzay boşluğu basıncına (Örn: $10^{-6}$ Torr) getirilen ve duvarları (Shroud) sıvı azotla (veya özel kompresörlerle) aşırı soğutulup, güçlü lambalarla güneşi taklit ederek ısıtılan çelik bir kazandır. 
Her uydunun fırlatılmadan önce bu testten geçmesi (Qualification veya Acceptance) bir endüstri standardıdır.

## 3. Testin Temel Amaçları

### A. Bake-Out (Pişirme / Outgassing Temizliği)
* Testin genellikle ilk aşamasıdır. Uydu (veya uydunun parçaları) vakum altında yüksek bir sıcaklıkta (Örn: +60°C) birkaç gün bekletilir.
* **Amaç:** Üretim aşamasında uydunun üzerinde kalan tüm yağların, yapıştırıcı buharlarının ve su buharının buharlaşıp (Outgassing) uydudan uzaklaşmasını sağlamaktır. Bu pislikler temizlenmezse uzayda uçarken kameranızın lensine yapışır (Kirlenme - Contamination).

### B. Thermal Cycling (Isıl Döngü)
* Uydu açıkken ve tüm sistemleri çalışırken (Operasyonel) tankın içi hızlıca maksimum çalışma sıcaklığına (Hot Case - Örn: +50°C) çıkartılır, bir süre beklenir (Dwell), sonra minimum sıcaklığa (Cold Case - Örn: -20°C) indirilir.
* Bu döngü (Cycle) standartlara göre 3, 5 veya 8 kez tekrarlanır. NASA GEVS standardına göre sıcaklık değişim hızı genellikle $1^\circ C \sim 3^\circ C$ / dakika olmalıdır.

**Örnek TVAC Döngü Profili (3 Çevrim):**
```text
Sıcaklık (°C)
 +60 |    Bake-Out (12-24 Saat)
 +50 |       /------\        /------\        /------\
   0 |------/--------\------/--------\------/--------\---
 -20 |                \----/          \----/
     |___________________________________________________ Zaman (Saat)
              Döngü 1         Döngü 2         Döngü 3
```

* **Amaç:** Cıvataların gevşeyip gevşemediğini, elektronik kartlardaki (PCB) lehimlerin termal genleşmeden dolayı (Thermal Stress) çatlayıp çatlamadığını görmektir (Buna Bebek Ölümü - Infant Mortality test denir).

### C. Thermal Balance (Isıl Denge Testi)
* Isıl döngünün aksine sıcaklıklar hızlıca değiştirilmez. Uyduya "Uzaydaki ortalama güneş yükü" verilir ve uydunun içindeki sıcaklıkların sabitlenmesi (Dengeye oturması) saatlerce beklenir.
* **Amaç:** Bilgisayarda (Örn: Thermal Desktop ile) yapılan analizlerin doğrulanmasıdır (Model Correlation). Bilgisayar "İşlemci 45°C olacak" dediyse ve TVAC testinde işlemci 70°C çıkıyorsa, termal modeliniz yanlıştır. Derhal tasarımı değiştirmeniz (Örn: Termal pad eklemeniz) gerekir.

## 4. Test Sırasında Uydu Operasyonu
Uydu tankın içinde kapalıyken onunla sadece dışarıya sızdırmaz konnektörlerle çekilen kablolar üzerinden (Umbilical Cable) iletişim kurulur.
* Uydu içerideyken sanki uzaydaymış gibi çalıştırılmalıdır (Test-Like-You-Fly).
* Kamerasından test görüntüleri indirilir, radyosuna Ping atılır, bataryası şarj ve deşarj edilir. Eğer soğukta (`-20°C`) I2C hattınız kitleniyorsa, bunu ancak TVAC testinde yakalayabilirsiniz.

## 5. Sık Yapılan Hatalar
* TVAC testine kabloları bantla sabitleyip girmek. Bantlardaki sıradan yapıştırıcılar vakum altında anında sökülür ve uydunun içi yapışkan bir gazla dolar. (Mutlaka Kapton bant kullanılmalıdır).
* TVAC testinden çıkar çıkmaz (Uydu henüz çok soğukken) tankın kapağını açıp içeri havayı sokmak. Odadaki nem anında uydunun üzerine yoğunlaşır (Kısa devre). Uydu oda sıcaklığına (veya daha sıcağa) gelmeden KESİNLİKLE vakum bozulmaz.
