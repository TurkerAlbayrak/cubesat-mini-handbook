# Risk Yönetimi (Risk Management)

## 1. Amaç
Uydu projesindeki potansiyel teknik ve operasyonel hataları önceden tespit edip (FMEA) sınıflandırmak ve bu hatalar gerçekleşmeden önce hafifletici önlemler (Mitigation) almayı sağlamak.

## 2. Risk Matrisi (Risk Matrix)
Riskler, "Gerçekleşme Olasılığı" (Likelihood) ve "Göreve Etkisi" (Impact) olmak üzere 1'den 5'e kadar puanlanır. İkisinin çarpımı (Örn: $3 \times 4 = 12$) Risk Skorunu verir.

| Olasılık \ Etki | 1. İhmal Edilebilir | 2. Marjinal | 3. Kritik | 4. Felaket (Görev Kaybı) |
| :--- | :--- | :--- | :--- | :--- |
| **5. Neredeyse Kesin** | Düşük (5) | Orta (10) | Yüksek (15) | Aşırı (20) |
| **4. Yüksek İhtimal** | Düşük (4) | Orta (8) | Yüksek (12) | Aşırı (16) |
| **3. Mümkün** | Düşük (3) | Orta (6) | Yüksek (9) | Yüksek (12) |
| **2. Düşük İhtimal** | Düşük (2) | Düşük (4) | Orta (6) | Orta (8) |
| **1. İhtimal Dışı** | Düşük (1) | Düşük (2) | Düşük (3) | Düşük (4) |

*Uzay projelerinde "Aşırı" veya "Yüksek" çıkan tüm riskler için zorunlu olarak bir B planı (Mitigation Strategy) geliştirilmek zorundadır.*

## 3. FMEA (Failure Modes and Effects Analysis)
Hata Türleri ve Etkileri Analizi, bir tasarımın neresinden kırılabileceğinin tablosudur. Her donanım parçası için yapılır.

**Örnek FMEA Tablosu:**
* **Bileşen:** EPS Ana Regülatörü (Buck Converter)
* **Hata Türü (Failure Mode):** Kısa devre olması (Short circuit)
* **Etki (Effect):** Anakartın gücü kesilir, uydu kapanır. (Impact: 4)
* **Nedeni:** Kozmik radyasyon (SEU) veya lehim atması. (Likelihood: 3)
* **Risk Skoru:** 12 (Yüksek)
* **Önlem (Mitigation):** Devrenin girişine Aşırı Akım Koruması (OCP / Load Switch) eklendi, TMR kullanıldı. Yeni Olasılık: 1. Yeni Skor: 4 (Düşük).
