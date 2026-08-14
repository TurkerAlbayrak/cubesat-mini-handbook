# Durum Makinesi (State Machine)

## 1. Amaç
Uydunun, yörüngedeki hayatı boyunca (fırlatmadan, operasyona, oradan hata duruma kadar) hangi evrelerden geçeceğini ve bir evreden diğerine hangi "şartlar" sağlandığında geçebileceğini kesin (deterministik) kurallarla tanımlamak.

## 2. Nedir?
Uçuş yazılımının (FSW) kalbinde genellikle bir **Finite State Machine (FSM - Sonlu Durum Makinesi)** bulunur. Uydu, her an belirli bir "Durum" (State) içerisindedir. Sistemin davranışları, hangi sensörleri okuyacağı veya hangi donanımları açık tutacağı tamamen içinde bulunduğu "Duruma" göre değişir.

*Örneğin: Uydu `SAFE_MODE` durumundaysa kamerayı açamaz. Kamerayı açması için önce `NOMINAL_MODE`'a, oradan da `PAYLOAD_MODE`'a geçmesi gerekir.*

## 3. Tipik Uydu Durumları (Satellite States)

Bir CubeSat genellikle şu ana durumlara sahiptir:

1. **`STATE_BOOT` (Başlangıç):**
   * Uydunun roketten yeni ayrıldığı veya resetlendiği durumdur.
   * Sensörler test edilir. Antenler açılmaz.
   * Belli bir zaman (Timer) dolduğunda -> `STATE_DEPLOY`'a geçer.

2. **`STATE_DEPLOY` (Ayrılma/Açılma):**
   * Güneş panelleri ve antenlerin ısıl tellerle (Burn wire) kesilip açıldığı durumdur.
   * İşlem başarılı olduğunda -> `STATE_NOMINAL`'e geçer.

3. **`STATE_NOMINAL` (Normal Operasyon):**
   * Uydunun sağlıklı çalıştığı, bataryanın şarj edildiği, yer istasyonuyla haberleştiği varsayılan durumdur.
   * Yerden komut gelirse -> `STATE_PAYLOAD`'a geçebilir.
   * Kritik bir arıza (Voltaj düşmesi vb.) olursa -> `STATE_SAFE`'e düşer.

4. **`STATE_PAYLOAD` (Görev Yükü Operasyonu):**
   * Yüksek güç tüketen kameranın (veya deney setinin) açık olduğu durumdur.
   * İş bitince veya süre dolunca tekrar -> `STATE_NOMINAL`'e döner.

5. **`STATE_SAFE` (Güvenli Mod - Kritik!):**
   * Yaşam destek ünitesidir. Tüm gereksiz sistemler (Kamera, ekstra sensörler) kapatılır. 
   * Uydunun yörüngede hayatta kalabilmesi için sadece işlemci, alıcı (Receiver) ve ADCS (Güneşe dönmek için) çalışır.
   * Yalnızca mühendislerin yerden göndereceği (Ground Command) özel komutla veya batarya tamamen dolduğunda çıkılabilir.

### Durum Makinesi Akış Diyagramı (Mermaid)

```mermaid
stateDiagram-v2
    [*] --> STATE_BOOT : Roketten Ayrılma
    STATE_BOOT --> STATE_DEPLOY : 45 Dk Timer Doldu
    STATE_DEPLOY --> STATE_NOMINAL : Antenler Açıldı
    
    STATE_NOMINAL --> STATE_PAYLOAD : Yerden Komut Geldi
    STATE_PAYLOAD --> STATE_NOMINAL : Görev Bitti
    
    STATE_NOMINAL --> STATE_SAFE : Düşük Batarya / Kritik Hata
    STATE_PAYLOAD --> STATE_SAFE : Düşük Batarya / Kritik Hata
    
    STATE_SAFE --> STATE_NOMINAL : Şarj Doldu / Yerden Komut
```

## 4. Yazılım Tasarımında State Machine
FSM genellikle `switch-case` yapıları veya fonksiyon pointer dizileri ile tasarlanır.

```c
switch(current_state) {
    case STATE_BOOT:
        RunBootSequence();
        if (Timer >= 45_MINS) {
            TransitionTo(STATE_DEPLOY);
        }
        break;

    case STATE_NOMINAL:
        RunNominalOperations();
        if (BatteryVoltage < 7.2V) {
            TransitionTo(STATE_SAFE);
        }
        break;
        
    // ...
}
```

## 5. Sık Yapılan Hatalar
* **Ölü Kilitlenme (Deadlock/Trap State):** State Machine tasarlarken bir durumdan çıkış kuralını (Transition condition) asla sağlanamayacak şekilde yazmak (Örn: Hatalı okunan bir sensörün onayını beklemek). Uydu o duruma girer ve bir daha asla çıkamaz.
* State (Durum) değişkenini RAM'de (SRAM) tutmak. Uydu yörüngede (Nominal durumda) reset attığında, RAM sıfırlanacağı için uydu kendini roketten yeni çıkmış sanıp tekrar antenleri açmaya çalışabilir (State_Boot). **Uydunun State bilgisi daima MRAM veya EEPROM'a kaydedilmelidir.**
