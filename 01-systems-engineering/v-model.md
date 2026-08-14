# V-Modeli (V-Model for Systems Engineering)

## 1. Amaç
Uydu projelerinin baştan uca nasıl geliştirildiğini, test edildiğini ve doğrulandığını sistemli bir şekilde görselleştirmek.

## 2. V-Model Nedir?
Uzay endüstrisinde yazılım ve donanım geliştirmek için standart kabul edilen süreç modelidir.
Sol taraf (Aşağı iniş) tasarımı ve gereksinimleri temsil ederken, sağ taraf (Yukarı çıkış) entegrasyonu ve testleri temsil eder. V'nin solundaki her bir tasarım adımı, sağındaki bir test adımıyla eşleşir (Doğrulanır).

## 3. V-Model Akış Diyagramı (Mermaid)

```mermaid
graph TD
    %% Sol Taraf: Tasarım (Design)
    A[Phase A: Görev İsterleri / Mission Req] --> B[Phase B: Sistem Gereksinimleri / SRR]
    B --> C[Phase C: Alt Sistem Tasarımı / PDR-CDR]
    C --> D[Phase D: Bileşen Tasarımı ve Üretim]
    
    %% Orta: Üretim
    D --> E((Entegrasyon Başlangıcı / FlatSat))
    
    %% Sağ Taraf: Test (Verification)
    E --> F[Birim Testleri / Unit Tests]
    F --> G[Alt Sistem Testleri / HIL-SIL]
    G --> H[Sistem Testleri / TVAC-Vibration]
    H --> I[Phase E: Uçuş ve Operasyon / Fırlatma]
    
    %% Doğrulama Bağlantıları (Verification Links)
    A -. Doğrular .-> I
    B -. Doğrular .-> H
    C -. Doğrular .-> G
    D -. Doğrular .-> F
    
    style E fill:#ff9800,stroke:#f57c00,stroke-width:2px,color:white
```

## 4. Uygulama Prensipleri
Bir alt sistemin (Örn: EPS) test prosedürünü (Sağ taraf) yazarken, daima tasarım gereksinimine (Sol taraf) bakmalısınız. Test, bir tasarım gereksinimine cevap vermiyorsa gereksizdir. Tasarım gereksinimi test edilemiyorsa yanlıştır.
