# Takım İçin Öğrenme Yolu (Learning Path)

Uydu sistemleri geliştirmek oldukça disiplinler arası bir faaliyettir. Takımımıza yeni katılan üyelerin hangi sırayla neleri öğrenmesi gerektiği bu dokümanda seviye seviye belirtilmiştir. 

Lütfen kendi mevcut bilginize ve takım içindeki rolünüze göre ilgili seviyeden başlayarak dokümanları inceleyin.

## Seviye 1 – Temel (Tüm Takım Üyeleri İçin Zorunlu)

Uydunun hangi alt sisteminde çalışacak olursanız olun (Yazılım, Mekanik, RF vb.), bir uydunun nasıl çalıştığını ve mühendislik yaklaşımımızı anlamalısınız.

1. **Uyduya Giriş:** 
   - [Uydulara Genel Bakış (Satellite Overview)](00-introduction/satellite-overview.md)
   - [CubeSat Nedir? (CubeSat Overview)](00-introduction/cubesat-overview.md)
   - [Mühendislik Zihniyeti (Engineering Mindset)](00-introduction/engineering-mindset.md)

2. **Temel Konseptler:**
   - Elektronik ve devre temelleri
   - Temel programlama (C/C++ veya Python)
   - [Yörünge Mekaniği Temelleri (Orbital Mechanics Basics)](02-mission-design/orbit-basics.md)
   - [RF ve Haberleşme Temelleri (RF Basics)](07-communications/rf-basics.md)

## Seviye 2 – Alt Sistem Temelleri (İlgili Rol İçin)

Kendi sorumluluk alanınıza göre ilgili alt sistemin temellerini öğrenin. Bu seviye, alt sisteminizin "Nasıl çalışır?" sorusuna cevap verir.

* **Elektrik Güç Sistemi (EPS):**
  - [EPS'ye Giriş](04-eps/README.md)
  - [Güç Bütçesi (Power Budget)](04-eps/power-budget.md)
* **Yerleşik Bilgisayar (OBC):**
  - [OBC Mimarisi](05-obc/architecture.md)
  - [Mikrodenetleyici Seçimi](05-obc/microcontroller-selection.md)
* **Yönelim Belirleme ve Kontrol (ADCS):**
  - [ADCS'ye Giriş](06-adcs/README.md)
  - [Koordinat Sistemleri](06-adcs/coordinate-systems.md)
* **Haberleşme (Communications):**
  - [Modülasyon ve Frekans Seçimi](07-communications/modulation.md)
  - [Link Bütçesi (Link Budget)](07-communications/link-budget.md)
* **Mekanik ve Termal:**
  - [Yapısal Tasarım](10-mechanical/structural-design.md)
  - [Termal Çevre ve Isı Transferi](11-thermal/thermal-environment.md)

## Seviye 3 – Sistem Seviyesi (Sistem Mühendisleri ve Liderler)

Alt sistemlerin birbiriyle nasıl konuştuğunu, entegrasyonu ve bütçeleri kapsar.

1. **Sistem Mühendisliği (Systems Engineering):**
   - [Gereksinimler (Requirements)](01-systems-engineering/requirements.md)
   - [Arayüzler (Interfaces)](01-systems-engineering/interfaces.md)
   - [Sistem Bütçeleri (Budgets)](01-systems-engineering/budgets.md)
2. **Simülasyon ve Doğrulama:**
   - [Sistem Simülasyonu](14-simulation/system-simulation.md)
3. **Entegrasyon ve Test (AIT):**
   - [Test Stratejisi](15-testing/test-strategy.md)
   - [Alt Sistem Entegrasyonu](16-integration/subsystem-integration.md)

## Seviye 4 – Uzmanlık (Advanced Engineering)

Mühendislik kariyerinizde derinleşmek ve karmaşık problemleri çözmek için bu seviyedeki dokümanları okuyun.

* **ADCS:** [Kalman Filtresi (EKF)](06-adcs/kalman-filter.md), [Quaternion Kontrol](06-adcs/pointing-control.md)
* **RF/Telekomünikasyon:** [Gelişmiş Kodlama (FEC/CRC)](07-communications/coding.md), [Anten Tasarımı](07-communications/antennas.md)
* **Uçuş Yazılımı (Flight Software):** [RTOS ve Görev Yönetimi](08-flight-software/rtos.md), [Hata Yönetimi (Fault Handling)](08-flight-software/fault-handling.md)
* **Güvenilirlik ve Operasyon:** [Anomali Müdahalesi (Anomaly Response)](18-operations/anomaly-response.md), [Güvenli Mod (Safe Mode)](18-operations/safe-mode.md)

---
> 💡 **İpucu:** Öğrenme yolculuğunuzda anlamadığınız bir terim veya standartla karşılaşırsanız, [Standartlar ve Referanslar](20-standards-and-references/README.md) bölümüne başvurabilirsiniz.
