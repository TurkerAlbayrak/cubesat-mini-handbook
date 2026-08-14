# Uydu Geliştirme El Kitabı (Satellite Development Handbook)

Bu repository, uydu takımımızın geçmişten bugüne ve gelecekteki tüm projelerinde kullanabileceği **Kapsamlı Uydu Geliştirme El Kitabı**dır. 
Amacımız, takım üyelerine sistem mühendisliği yaklaşımından, detaylı alt sistem tasarımlarına, yazılım mimarilerinden, test ve operasyon prosedürlerine kadar her konuda **mühendislik seviyesinde** bir rehber sunmaktır.

## 1. Bu El Kitabının Amacı

* **Kurumsal Hafıza:** Geçmiş projelerde öğrenilen derslerin ve tasarım kararlarının kalıcı hale getirilmesi.
* **Onboarding (Eğitim):** Takıma yeni katılan bir üyenin "Uydu nedir?", "Nasıl tasarlanır?" sorularına en doğru ve teknik cevapları bulabilmesi.
* **Referans Kaynağı:** Deneyimli mühendislerin, formüller, test prosedürleri ve mühendislik checklist'leri için hızlıca başvurabileceği bir bilgi bankası olması.
* **Standartlaştırma:** Tüm alt sistemlerin belirli bir tasarım, geliştirme ve test standardına oturtulması.

## 2. Kimler Kullanmalı?

* 💡 **Yeni Başlayanlar:** Sistem mühendisliği konseptlerini öğrenmek, uydunun genel çalışma prensibini anlamak için.
* ⚙️ **Alt Sistem Mühendisleri:** (Donanım, Yazılım, Mekanik, RF, Termal, ADCS) Kendi alanlarındaki detaylı tasarım yaklaşımlarını, interface tanımlarını ve hesaplamaları görmek için.
* 🚀 **Sistem Mühendisleri ve Yöneticiler:** Bütçeler (Power, Mass, Data, Link), gereksinim izlenebilirliği (Requirements Traceability) ve entegrasyon prosedürlerini yönetmek için.

## 3. Hangi Sırayla Okunmalı?

Bu repository birbiriyle bağlantılı Markdown dosyalarından oluşur (bir "Knowledge Graph" gibi).

1. **Yeni Katılanlar İçin:** Lütfen ilk olarak [Öğrenme Yolu (Learning Path)](learning-path.md) dokümanını okuyun.
2. **Genel Başlangıç:** [00-introduction/README.md](00-introduction/README.md) ve ardından [01-systems-engineering/README.md](01-systems-engineering/README.md) ile başlayın.
3. **Alt Sistem Uzmanlaşması:** İlgili alt sistemin klasörüne (örneğin [04-eps/README.md](04-eps/README.md) veya [08-flight-software/README.md](08-flight-software/README.md)) gidin.

## 4. Systems Engineering Yaklaşımı

Bu repository'deki her doküman, **Sistem Mühendisliği (Systems Engineering)** felsefesiyle yazılmıştır. Hiçbir bileşen diğerlerinden bağımsız tasarlanamaz. Bir değişiklik yapıldığında sistemin tüm bütçeleri ve diğer alt sistemler (Interface'ler) üzerindeki etkisi her zaman göz önünde bulundurulmalıdır.

Tüm tasarım süreci V-Model (veya benzeri iteratif modeller) ve misyon yaşam döngüsü etrafında şekillenir.

## 5. Dokümantasyon Kuralları

Bu handbook'a katkıda bulunurken aşağıdaki kurallara **kesinlikle uyulmalıdır**:

1. **Format:** Tüm belgeler Markdown (`.md`) formatında yazılmalıdır.
2. **Yapı:** Her teknik README şu ana başlıkları (gerekli olanları) içermelidir:
   * Amaç, Nedir?, Neden önemlidir?
   * Temel kavramlar ve Sistem içindeki yeri
   * Tasarım yaklaşımı ve Mühendislik hesapları (Formüller, birimler, açıklamalar)
   * Tasarım örneği (Şematik veya blok diyagram açıklamaları)
   * Donanım / yazılım açısından dikkat edilmesi gerekenler ve Interface'ler
   * Failure Modes (Hata Modları) ve Sık yapılan hatalar
   * Test ve doğrulama
   * Tasarım checklist'i ve Kaynaklar
3. **Dil:** Ana dil **Türkçe**'dir, ancak tüm mühendislik terimlerinin İngilizce karşılıkları parantez içinde (veya doğrudan sektörel standart olarak) verilmelidir (örn. *Gereksinim İzlenebilirliği (Requirements Traceability)*).
4. **Linkleme:** İlgili tüm konular, klasörler arasında Markdown linkleriyle bağlanmalıdır. Bilgiyi kopyalamayın, kaynağa referans verin.
5. **Seviye İşaretleri:**
   * `> 💡 Beginner Note`: Yeni başlayanlara özel kavramsal açıklamalar.
   * `> ⚙️ Engineering Note`: Tasarım/hesaplama ipuçları.
   * `> ⚠️ Critical`: Çok önemli uyarılar, yaygın hatalar.
   * `> 🚀 Advanced`: İleri seviye trade-off ve algoritmalar.

## 6. Dosya İsimlendirme Kuralları

* Tüm klasör ve dosya isimleri küçük harflerle (kebab-case) yazılmalıdır (örn. `power-budget.md`).
* Ana klasörler her zaman numara ile başlamalıdır (örn. `04-eps`, `15-testing`), böylece repository sıralı ve okunabilir kalır.
* Şablonlar `templates/` klasörü altında bulunmalıdır.

## 7. Git/GitHub Kullanım Kuralları ve Güncellemeler

* Handbook üzerindeki değişiklikler için yeni bir `branch` açılmalı ve `Pull Request (PR)` oluşturulmalıdır.
* PR'lar, konunun uzmanı (veya takım lideri) tarafından incelenmeden (Review) `main` branch'ine birleştirilmemelidir.
* Güncellemeler yapılırken eski bilgiler tarihçede kalır, ancak ana metin her zaman **en güncel standartları ve tecrübeleri** yansıtmalıdır.

> ⚠️ **UYARI:** Bu el kitabındaki dokümanlar **proje spesifik resmi gereksinim belgeleri değildir**. Bunlar birer rehber, standart ve metodolojidir. Belirli bir uydu projesinin spesifik kararları, o projenin kendi sistem gereksinim dokümanlarında (SysRS, vb.) tutulmalıdır. Handbook ile proje spesifik kararları birbirine karıştırmayın.

## 8. Kaynakların Gösterilmesi

Her teknik dokümanın sonunda bir "Kaynaklar" bölümü bulunmalıdır. ECSS, NASA, CCSDS standartları, akademik makaleler ve üretici datasheet'leri referans verilirken URL, doküman numarası ve versiyon (varsa) mutlaka belirtilmelidir. Kaynaklar uydurulmamalı, doğrulanmış bilgiler kullanılmalıdır.

---

> **"Bu bilgiyi gerçek bir uydu geliştirirken nerede kullanacağım?"**
> Handbook içindeki her cümle, pratik bir mühendislik problemini çözmeye yönelik olmalıdır. Teori her zaman pratik uygulama, test ve hata analizleriyle desteklenir.
