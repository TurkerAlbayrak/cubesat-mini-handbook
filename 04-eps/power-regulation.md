# Güç Regülasyonu (Power Regulation)

## 1. Amaç
Farklı alt sistemlerin (İşlemci, Kamera, Verici vb.) çalışabilmesi için bataryadan ve güneş panellerinden gelen düzensiz DC gerilimini (Voltajı), sabit ve temiz DC gerilim seviyelerine (Örn: 3.3V, 5V, 12V) dönüştürmek.

## 2. Nedir?
Uydudaki hiçbir elektronik kart, doğrudan güneş paneline bağlanarak beslenemez (Voltaj değişkendir). Doğrudan bataryaya bağlanabilen (VBAT) bileşenler olsa da, çoğu MCU 3.3V'a, RF yükselticiler 12V'a, USB/Sensörler 5V'a ihtiyaç duyar. 

Bu voltaj seviyelerini üreten elektronik devrelere **Regülatör** denir.

## 3. Topolojiler (Regülatör Türleri)

EPS tasarımında 3 ana regülatör türü kullanılır:

### A. Buck Converter (Step-Down / Düşürücü)
* **İşlevi:** Yüksek gerilimi, düşük gerilime çevirir (Örn: 8.4V Batarya -> 5.0V Çıkış).
* **Özellikleri:** Anahtarlamalı (Switching) bir dönüştürücüdür. Verimliliği çok yüksektir (%85 - %95). 
* **Avantajı:** Güç kaybı (Isı) azdır.
* **Dezavantajı:** Çıkışında (Ripple - Dalgalanma) veya gürültü (Noise) yaratır. Hassas analog sensörleri etkileyebilir.

### B. Boost Converter (Step-Up / Yükseltici)
* **İşlevi:** Düşük gerilimi, yüksek gerilime çevirir (Örn: 7.4V Batarya -> 12V Transmitter beslemesi).
* **Özellikleri:** Anahtarlamalıdır. Verimliliği Buck'a göre biraz daha düşük olabilir.
* **Dezavantajı:** Yüksek gürültü yaratır. 

### C. LDO (Low Dropout Regulator - Doğrusal Regülatör)
* **İşlevi:** Yüksek gerilimi düşük gerilime çevirir, ancak fazla gücü **ISI** olarak atar.
* **Avantajı:** Çıkışı mükemmel pürüzsüzdür (Low noise). Haberleşme alıcıları (Receiver) veya hassas analog ölçüm (ADC) devreleri LDO ile beslenir.
* **Dezavantajı:** Verimliliği çok düşüktür. (Örn: 5V girişi 3.3V'a çevirirken 1A çekiyorsanız; $(5V - 3.3V) \times 1A = 1.7W$ gücü tamamen ısı olarak atar). Ana EPS hattı (Bus) LDO ile oluşturulmaz, kart içi yerel beslemelerde kullanılır.

## 4. MPPT (Maximum Power Point Tracking)
Güneş panellerinin voltajı ışığa ve sıcaklığa göre sürekli değişir. Panelin en verimli olduğu noktayı (Vmp, Imp) anlık olarak takip edip bulan ve panele "ideal yükmüş gibi" davranan regülatörlere MPPT denir. EPS sistemlerinde güneş panellerinin bağlandığı giriş regülatörleri her zaman MPPT algoritmasına (Örn: Perturb & Observe) sahip Buck veya Boost/Buck-Boost devreleridir.

**Perturb and Observe (Değiştir ve Gözlemle) Algoritması:**
En yaygın MPPT yazılım algoritmasıdır. İşlemci, PWM (Duty Cycle - Görev Döngüsü) oranını minik bir adım değiştirir, gücün artıp artmadığına bakar. Artıyorsa aynı yönde değiştirmeye devam eder, azalıyorsa ters yöne döner. Güç formülü: $P = V_{panel} \times I_{panel}$

**C Dilinde MPPT P&O Döngüsü:**
```c
float MPPT_Perturb_And_Observe(float v_panel, float i_panel) {
    static float prev_v = 0.0f;
    static float prev_p = 0.0f;
    static float duty_cycle = 0.5f; // Başlangıç %50
    float step = 0.01f; // %1 adım
    
    float current_p = v_panel * i_panel;
    
    if (current_p > prev_p) {
        if (v_panel > prev_v) {
            duty_cycle += step; // Güç arttı, V arttı -> Duty'yi artır
        } else {
            duty_cycle -= step; // Güç arttı, V azaldı -> Duty'yi azalt
        }
    } else {
        if (v_panel > prev_v) {
            duty_cycle -= step; // Güç düştü, V arttı -> Yanlış yön, geri dön
        } else {
            duty_cycle += step; // Güç düştü, V azaldı -> Yanlış yön, geri dön
        }
    }
    
    // Güvenlik limitleri (Satürasyon)
    if(duty_cycle > 0.95f) duty_cycle = 0.95f;
    if(duty_cycle < 0.05f) duty_cycle = 0.05f;
    
    prev_v = v_panel;
    prev_p = current_p;
    
    return duty_cycle;
}
```

## 5. Termal Etki (Thermal Considerations)
Anahtarlamalı regülatörler (Buck/Boost) enerjinin %10'unu ısı olarak yayar. Eğer 5V hattından 20W çekiliyorsa, regülatör çipi üzerinde 2W ısı açığa çıkar. Vakum ortamında konveksiyon olmadığı için bu çipin altındaki PCB'ye, oradan da termal yollarla (Thermal Vias) uydunun alüminyum gövdesine temas etmesi zorunludur.

## 6. Sık Yapılan Hatalar
* **Kapasitör Eksikliği:** Regülatör giriş/çıkışlarına Datasheet'te belirtilen değerde ve ESR (Equivalent Series Resistance) özelliğinde kondansatör koymamak. Sonuç: Regülatör osilasyona girer ve yanar.
* **İndüktör (Bobin) Satürasyonu:** Buck/Boost devresindeki bobinin (Inductor) maksimum akım değerini (Saturation Current) yeterli seçmemek. Tepe akım (Peak Current) aşıldığında bobin düz bir kabloya dönüşür, regülatör anında patlar.
