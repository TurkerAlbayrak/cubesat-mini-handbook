# Doğrudan Bellek Erişimi (DMA - Direct Memory Access)

## 1. Amaç
İşlemciyi (CPU), çevre birimlerinden (Sensörler, Telsizler, Kamera) gelen verileri kopyalama ameleliğinden kurtararak asıl işi olan "matematik ve karar alma" işlemlerine odaklamasını sağlamak.

## 2. Nedir?
DMA (Direct Memory Access), mikrodenetleyicinin (MCU) içinde bulunan, CPU'dan tamamen bağımsız, donanımsal bir "kargo" birimidir. CPU'ya ihtiyaç duymadan, bir adresten (Örneğin UART'ın veri geldiği donanım Register'ından) başka bir adrese (Örneğin RAM'deki bir Diziye/Buffer'a) baytları çok yüksek hızda kopyalar.

## 3. Neden önemlidir?
Bir kameranın (Payload) 1 Megabaytlık (1048576 Bayt) bir fotoğrafı SPI üzerinden OBC'ye gönderdiğini düşünelim.
* **DMA Olmazsa (Interrupt ile):** CPU, her 1 bayt geldiğinde bir Interrupt ile uyanır, o baytı RAM'e kopyalar. Bu işlem tam 1 milyon kez yapılır. CPU bu süre boyunca başka hiçbir şey yapamaz, uydu felç olur.
* **DMA İle:** CPU, DMA birimine "SPI'dan 1 Megabayt veri geldiğinde bunu doğrudan RAM'deki şu adrese at, bitince bana haber ver" der. DMA arka planda verileri taşırken, CPU ADCS hesaplamalarını yapmaya veya pilleri şarj etmeye devam eder. 1 Megabaytlık işlem bitince DMA, CPU'yu sadece 1 kez (İşlem Bitti - Transfer Complete Interrupt) böler.

Bu nedenle uzay (CubeSat) uçuş bilgisayarı tasarımlarında DMA kullanımı bir "Lüks" değil, **Zorunluluktur**.

## 4. Kullanım Senaryoları (Use Cases)

CubeSat'larda DMA şu alanlarda hayat kurtarır:
1. **Sensör (I2C/SPI) Okumaları:** İvmeölçer, Jiroskop (ADCS verileri) periyodik olarak arka planda DMA ile okunur.
2. **Haberleşme (UART/SPI):** Radyo modülünden gelen veya giden AX.25 / CSP paketleri.
3. **Bellek Yazımı (SPI Flash / SD Kart):** Telemetri paketleri birikince, DMA ile Flash hafızaya yazılır.

**C Dilinde (STM32 HAL) UART DMA Kullanım Örneği:**
```c
uint8_t rx_buffer[256]; // RAM'de ayırdığımız bölge

// CPU, DMA'ya emir verir: "UART'tan 256 bayt geldiğinde arka planda rx_buffer'a yaz."
// İşlemci bu satırdan sonra ASLA beklemez, hemen alt satırdan işine devam eder.
HAL_UART_Receive_DMA(&huart1, rx_buffer, 256);

// ... İşlemci (CPU) burada ADCS hesabını yapıyor, vakit geçiriyor ...

// DMA arka planda 256 baytı doldurduğunda donanım bu kesmeyi (Interrupt) tetikler:
void HAL_UART_RxCpltCallback(UART_HandleTypeDef *huart) {
    if (huart->Instance == USART1) {
        // İşlemci uyanır, 256 baytlık paketin geldiğini anlar.
        // Paketi işleyecek RTOS Task'ına bir Event gönderir.
        BaseType_t xTaskWoken = pdFALSE;
        xSemaphoreGiveFromISR(xPacketReadySemaphore, &xTaskWoken);
        portYIELD_FROM_ISR(xTaskWoken);
    }
}
```

## 5. Sık Yapılan Hatalar
* **Buffer Overwrite (Tampon Üzerine Yazma):** DMA veriyi bir Buffer'a doldurur ve bittiğinde CPU'ya haber verir. Eğer CPU bu Buffer'daki veriyi alıp işlemezse ve DMA tekrar yeni veri taşımaya başlarsa, eski veri işlenmeden silinmiş (Overwrite) olur. Çözüm: **Double Buffering (Çift Tamponlama)** veya **Circular Buffer (Dairesel Tampon)** kullanmaktır.
* **Cache Tutarsızlığı (Cache Coherency):** (Cortex-M7 gibi gelişmiş işlemcilerde görülür). DMA veriyi doğrudan fiziksel RAM'e yazar, ancak CPU o RAM bölgesini L1-Cache'inde tutuyorsa, CPU eski veriyi okumaya devam eder. Veri DMA tarafından taşınmadan önce o bölgenin Cache'i (D-Cache) temizlenmelidir (Invalidate).
