# Gereksinim İzlenebilirliği (Requirements Traceability)

## 1. Amaç
Hiçbir gereksinimin havada (kaynaksız) kalmadığından (Orphan) ve hiçbir üst seviye gereksinimin atlanmadığından emin olmak.

## 2. Nedir?
Gereksinim izlenebilirliği, bir gereksinimin kökenini (nereden geldiğini) ve sonucunu (nasıl test edileceğini) gösteren mantıksal bir haritadır. Genellikle **Requirements Traceability Matrix (RTM)** adı verilen bir tablo veya veri tabanı ile takip edilir.

Traceability çift yönlüdür (Bi-directional):
* **Forward Traceability (İleriye Dönük):** Bir Mission Requirement'ın hangi System Requirement'lara bölündüğünü ve nihayetinde hangi test (Test Case) ile doğrulandığını gösterir. "Bu ihtiyacı karşıladığımızı nasıl kanıtlıyoruz?" sorusunu yanıtlar.
* **Backward Traceability (Geriye Dönük):** Tasarımdaki bir özelliğin veya kodun (SubREQ), hangi System Requirement'a, oradan da hangi Mission Requirement'a hizmet ettiğini gösterir. "Bu parçayı buraya neden koyduk?" sorusunu yanıtlar.

## 3. RTM (Requirements Traceability Matrix) Örneği

| ID | Gereksinim Metni | Parent ID (Nereden Türetildi?) | Doğrulama Yöntemi | Test ID |
| :--- | :--- | :--- | :--- | :--- |
| **MIS-01** | Uydu görüntü indirebilmelidir. | (Müşteri İhtiyacı) | N/A | N/A |
| **SYS-103** | Sistem S-Band üzerinden 1 Mbps downlink sağlamalıdır. | MIS-01 | Test | SYS-TEST-05 |
| **COM-010** | S-Band verici 1 Mbps hızında modülasyon yapmalıdır. | SYS-103 | Test / Analiz | COM-TEST-02 |
| **FSW-040** | Yazılım verileri SPI üzerinden COM modülüne 2 MHz ile basmalıdır. | COM-010 | Test (HIL) | FSW-TEST-12 |

## 4. "Orphan" (Yetim) ve "Gold Plating" (Altın Kaplama)
Eğer geriye dönük izlenebilirlikte, bir **FSW-050** gereksinimi hiçbir sisteme veya görev gereksinimine bağlanamıyorsa, buna **Orphan Requirement** denir. Bu genellikle mühendisin "kendi inisiyatifiyle" sisteme eklediği "hoş ama gereksiz" bir özelliktir (Buna **Gold Plating** denir). 

Uzay mühendisliğinde Gold Plating yasaktır, çünkü ekstra karmaşıklık, ağırlık ve arıza riski (Failure point) getirir. İhtiyaç yoksa sisteme eklenmez.

## 5. Doğrulama Yöntemleri (Verification Methods)
Her gereksinim RTM üzerinde nasıl doğrulanacağı (Verify) ile işaretlenir:
1. **Test:** Fiziksel ölçüm (örn. multimetre ile voltaj okumak, titreşim masasına koymak).
2. **Analysis (Analiz):** Fiziksel test mümkün değilse (örn. yörünge ömrünü test edemezsiniz), matematiksel simülasyon veya STK/MATLAB ile hesaplama yapmak.
3. **Inspection (Gözlem):** Gözle kontrol (örn. "PCB üzerinde konektörler kilitli tip olmalıdır" -> Bakarsın, kilitliyse geçer).
4. **Review of Design (Tasarım İncelemesi):** Doküman/şema kontrolü (örn. "Yazılım C'de yazılmalıdır").

## 6. Sık Yapılan Hatalar
* "Zaten hepimiz ne yapacağımızı biliyoruz, RTM tutmaya gerek yok" demek. Aylar sonra kodlama veya üretim aşamasında "Şu pini neden UART yapmıştık?" sorusunun cevabı bulunamaz.
* Bir gereksinimi RTM'ye yazıp, karşısındaki "Test ID" sütununu boş bırakmak. Bu, o gereksinimin asla doğrulanmayacağı anlamına gelir.
