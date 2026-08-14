# Devreye Alma (Commissioning) ve Operasyon

## 1. Amaç
LEOP (Fırlatma ve Erken Yörünge) fazını başarıyla atlatan, taklasını sönümleyip enerjisini sağlama alan uydunun, diğer tüm alt sistemlerini (Kamera, X-Band radyo, Yıldız İzler) teker teker, yavaş ve güvenli bir şekilde çalıştırarak görev yapmaya hazır (Fully Operational) hale getirilmesi.

## 2. Nedir?
Uydu uzayda uyanmış ve hayatta kalmıştır (Safe Mode). Ancak kamera hala kapalıdır, antenler düşük hızda ping atmaktadır. 
**Commissioning (Devreye Alma)** fazı, yer istasyonu mühendislerinin tıpkı bir uçağın kokpitindeki "Checklist" (Kontrol Listesi) gibi, uydunun tüm yeteneklerini sırayla test ettiği ve onayladığı dönemdir.
Bu süreç, görevin zorluğuna bağlı olarak **1 haftadan 3 aya kadar** sürebilir (Örn: James Webb Teleskobunun commissioning fazı 6 ay sürmüştür).

## 3. Commissioning Adımları

Tipik bir CubeSat için devreye alma sırası şöyledir:

### A. Güç ve İletişim Onayı (Health Check)
* Telsizden (UHF) uydunun tam sağlık logları (Telemetry Archive) indirilir. 
* Güneş panellerinin beklendiği gibi güç üretip üretmediği kontrol edilir. Eğer piller dolmuyorsa sonraki adımlara KESİNLİKLE geçilmez.
* Yüksek Hızlı (S-Band / X-Band) verici kısa süreliğine açılır ve yer istasyonu ile veri linki test edilir.

**Aşamalı Commissioning C Kodu (State Logic):**
Uydunun durumunu hafızada (FRAM) tutarak kademeli açılışını sağlarız.
```c
// commissioning.c
typedef enum {
    COMM_PHASE_0_LEOP_DONE = 0,
    COMM_PHASE_1_POWER_OK = 1,
    COMM_PHASE_2_ADCS_CALIBRATED = 2,
    COMM_PHASE_3_PAYLOAD_READY = 3,
    COMM_PHASE_4_FULLY_OPERATIONAL = 4
} CommissioningPhase_t;

CommissioningPhase_t current_phase = COMM_PHASE_0_LEOP_DONE;

void Check_Commissioning_Status() {
    // Sadece yer istasyonu komutuyla faz atlanabilir
    if (current_phase < COMM_PHASE_2_ADCS_CALIBRATED) {
        Disable_High_Power_Payloads(); // Korumaya devam et
    } else if (current_phase == COMM_PHASE_4_FULLY_OPERATIONAL) {
        Enable_Nominal_Operations();   // Tam kapasite çalış
    }
}
```

### B. ADCS Kalibrasyonu
* Takla atan uydu durmuştur (B-Dot bitti). Şimdi hassas kontrol zamanıdır.
* Güneş sensörleri ve Manyetometre değerleri günlerce yere indirilir. Sensörlerdeki yapısal hatalar (Bias) bulunup, yeni kalibrasyon yazılım yamasıyla (Patch) uyduya atılır.
* Yıldız İzler (Star Tracker) açılır, gökyüzünün fotoğrafını çekip çözebildiği (Attitude Fix) teyit edilir.
* Tepki Tekerlekleri (Reaction Wheels) 100 RPM gibi çok düşük hızlarda döndürülür ve uydunun buna verdiği tepki izlenir.

### C. Görev Yükü (Payload) Testi
* Her şey normalse, asıl yolcuya (Örn: Kamera) elektrik verilir.
* ADCS sistemine "Kamerayı dünyaya döndür" (Nadir Pointing) emri verilir.
* Kameraya "Fotoğraf çek" emri verilir. (Buna **First Light - İlk Işık** denir).
* Çekilen fotoğraf X-Band üzerinden yere indirilir. Fotoğraf netse ve renkler doğruysa, Payload onaylanır.

## 4. Tam Operasyon (Nominal Ops) ve Görev Sonu
Tüm cihazlar çalışıyor onayı aldıktan sonra uydu **"Nominal (Normal) Operasyon"** evresine geçer. Artık her gün sıradan planlarla fotoğraf çekip yere indirir.

**Decommissioning (Görev Sonu):**
Uydunun ömrü bittiğinde (Örn: 2 yıl sonra pilleri öldüğünde veya görevi tamamlandığında), uzay çöpü (Debris) olmaması için kalan son gücüyle "Yörüngeden düşme (De-Orbit)" moduna sokulur (Varsa iticiler ateşlenir veya güneş panelleri aerodinamik fren yapmak için rüzgara dik açılır). Uydu atmosfere girip yanarak kül olur.

## 5. Sık Yapılan Hatalar
* **Acele Etmek (Go-Fever):** Fırlatmanın heyecanıyla, bataryaların tam şarj olduğunu (Termal olarak dengeye oturduğunu) beklemeden kamerayı ve yüksek hızlı radyoyu 2. günde açmaya çalışmak. Bu tür ani akım çekimleri uydunun dengesini bozup çökmelere neden olabilir. Commissioning sabır işidir.
