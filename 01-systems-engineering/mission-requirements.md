# Görev Gereksinimleri (Mission Requirements)

## 1. Amaç
Uydunun uzayda bulunma amacını, en üst düzey (Top-Level) ihtiyaçları ve projenin başarılı sayılabilmesi için sağlanması gereken temel şartları tanımlamak.

## 2. Nedir?
Mission Requirements (Görev Gereksinimleri), müşterinin (veya projenin asıl sahibinin) isteklerinin mühendislik diline dökülmüş en üst versiyonudur. Henüz uydunun nasıl yapılacağı (örneğin CubeSat mı olacağı, hangi kamerayı kullanacağı) belli değildir, sadece "ne başarmak istediği" bellidir.

Genellikle **Concept of Operations (CONOPS)** yani Harekat Konsepti ile birlikte şekillenir.

## 3. Mission Requirements Örnekleri

Bir "Tarım Gözlem Uydusu" misyonu için örnek görev gereksinimleri:

* **MIS-REQ-001:** Sistem, Türkiye üzerindeki tarım alanlarının görüntülerini çekebilmelidir.
* **MIS-REQ-002:** Çekilen görüntülerin yerdeki çözünürlüğü (GSD - Ground Sample Distance) en az 10 metre olmalıdır.
* **MIS-REQ-003:** Sistem, aynı tarım alanının üzerinden en geç 3 günde bir (Revisit time) tekrar geçebilmelidir.
* **MIS-REQ-004:** Uydunun operasyonel ömrü yörüngede en az 2 yıl olmalıdır.
* **MIS-REQ-005:** Sistem, görev yükü verilerini günde en az 1 kez yer istasyonuna indirebilmelidir.

## 4. Sistem İçindeki Yeri
Tüm alt sistem ve sistem gereksinimleri bu görev gereksinimlerinden **türetilir (derived)**. Eğer bir donanım veya yazılım modülü doğrudan veya dolaylı olarak bu görev gereksinimlerinden birine hizmet etmiyorsa, o modül uyduda gereksizdir (gereksiz kütle, güç ve risk yaratır).

**Gereksinim İzlenebilirlik Matrisi (Requirements Traceability Matrix - RTM):**
Gereksinimlerin birbirine nasıl bağlandığını gösteren tablodur.

| Görev Gereksinimi (Mission) | Türetilen Sistem Gereksinimi (System) | Alt Sistem Gereksinimi (Subsystem) | Doğrulama Testi |
| :--- | :--- | :--- | :--- |
| **MIS-REQ-002** (10m GSD) | **SYS-REQ-010:** Kamera odak uzaklığı min. 90mm olmalıdır. | **PAY-REQ-005:** Lens titreşim testine dayanmalı. | TVAC ve Titreşim |
| **MIS-REQ-004** (2 yıl ömür)| **SYS-REQ-045:** Toplam doz (TID) dayanımı > 10 kRad olmalı. | **EPS-REQ-022:** Güneş paneli %20 Margin'e sahip olmalı. | Analiz / Simülasyon |
| **MIS-REQ-005** (Günlük DL)| **SYS-REQ-080:** Radyo S-Band olmalı (2 Mbps). | **COM-REQ-012:** S-Band anten kazancı min 6 dBi olmalı. | RF Odası (Anechoic) |

## 5. CONOPS (Harekat Konsepti)
Görev gereksinimlerini belirlerken CONOPS çizilir. CONOPS şunları anlatır:
* Uydu fırlatıcıdan nasıl çıkacak? (Launch Phase)
* İlk sinyal nasıl alınacak? (LEOP - Launch and Early Orbit Phase)
* Nominal görev (fotoğraf çekme ve yere indirme) nasıl yapılacak?
* Hata durumunda (Safe Mode) ne olacak?
* Görev sonu (End of Life - EOL) uydu nasıl de-orbit (yörüngeden düşürme) edilecek?

## 6. Sık Yapılan Hatalar
* Müşterinin "Ben 1 metre çözünürlük istiyorum" demesi üzerine, bu hedefin yörünge mekaniği ve optik fizik kurallarına (ve projenin bütçesine) uyup uymadığının Mission Analizi (Mission Analysis) yapılmadan kabul edilmesi. 
* Görev ömrünün hesaba katılmaması (Radyasyon toleransı ve yakıt hesabı).
