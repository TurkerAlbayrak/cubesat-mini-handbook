# Temiz Oda Kuralları (Clean Room)

## 1. Amaç
Uçuş donanımlarının montajı sırasında donanımlar üzerine toz, saç, cilt yağı veya mikro-partiküllerin yapışmasını (Contamination) engellemek.

## 2. Neden Temiz Oda?
Dünyada bir bilgisayarın üzerine toz düşmesi sadece fanı tıkar. Ancak uzayda kamera lensine düşen gözle görülmez bir toz zerreciği (veya uydunun içine düşen bir kıl), uydunun görevi boyunca orada kalır. Dahası, eğer toz iletken bir metalse, sıfır yerçekiminde (Microgravity) havada süzülerek anakartın üzerindeki iki pini kısa devre yapıp uyduyu anında öldürebilir.

## 3. Temiz Oda Sınıfları (ISO Class)
Temiz odalar havada asılı duran partikül miktarına göre sınıflandırılır. CubeSat montajı için genellikle **ISO Class 8 (Eski adıyla Class 100,000)** yeterlidir. Ancak Optik (Kamera) montajı yapılıyorsa Laminar Akışlı Kabin (Laminar Flow Hood) altında **ISO Class 5 (Class 100)** seviyesinde temizlik aranır.

**ISO Temiz Oda Standartları Karşılaştırması ($1\ m^3$ Havadaki Partikül Sınırı):**
| Sınıf (ISO/FED) | $0.5\ \mu m$ Partikül Sınırı | Gerekli Kıyafet | Kullanım Alanı (Uzay) |
| :--- | :--- | :--- | :--- |
| **ISO 8** (Class 100k)| Max 3,520,000 | Tulum, Bone, Eldiven | Standart PCB, Şasi Montajı |
| **ISO 7** (Class 10k) | Max 352,000 | + Maske, Özel Galoş | Lityum Batarya, RF Entegrasyon |
| **ISO 5** (Class 100) | Max 3,520 | Tam Yüz Kalkanı | Kamera Lensi, Lazer Yükü |

## 4. Temiz Odada Çalışma Prensipleri (Kılık Kıyafet)
Uçuş donanımının olduğu bir temiz odaya asla günlük kıyafetle girilmez.
* **Tulum (Bunny Suit):** Tüm vücudu kaplayan, lif dökmeyen özel antistatik tulumlar giyilir.
* **Saç Bonesi ve Sakal Maskesi:** İnsan vücudu saniyede binlerce deri döküntüsü ve kıl döker. Yüz ve saç tamamen kapatılmalıdır.
* **Galos / Özel Ayakkabı:** Dışarının çamuru ve tozu içeri sokulmaz. Yapışkan paspaslara (Sticky mats) basılarak girilir.
* **Eldiven:** Nitril (Pudrasız - Powder-Free) eldiven takılması ZORUNLUDUR. İnsan derisindeki yağ (Sebum), alüminyum parçalara yapıştığında uzayda buharlaşıp optikleri kör eder.
* **ESD Bileklik:** Temiz odalardaki hava çok kuru olduğu için statik elektrik (ESD) çok hızlı birikir. Masaya oturulduğunda topraklama bilekliği takılmazsa, elinizden OBC işlemcisine atlayacak 3000 Voltluk görünmez bir statik kıvılcım (Arc) çipi anında yakar.

## 5. İzin Verilen ve Verilmeyen Malzemeler
* **YASAKLAR:** Kurşun kalem (grafit tozu saçar), normal A4 kağıt (lif saçar), silgi, tükenmez kalem (bazıları), ahşap, karton kutular, normal koli bandı, yiyecek, içecek, parfüm (Uçucu organikler - VOC).
* **İzin Verilenler:** Temiz oda kağıdı (Mylar kaplı), temiz oda kalemi, Kapton bant, izopropil alkol (IPA - %99 saflıkta), ESD güvenli poşetler.

## 6. Sık Yapılan Hatalar
* Eldiven takıp uydunun anakartını tutmak, sonra aynı eldivenle yere düşen bir tornavidayı alıp tekrar anakarta dokunmak (Cross-contamination). Eldiven kirlendiği (veya kirlenmiş olabileceği) anda saniyeler içinde çöpe atılıp yenisi giyilmelidir.
* Temiz odaya sokulacak dizüstü bilgisayarı veya alet çantasını İzopropil Alkol (IPA) ile silmeden (Wipe-down) içeri almak.
