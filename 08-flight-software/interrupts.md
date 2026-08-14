# Kesmeler (Interrupts)

## 1. Amaç
Donanımdan veya zamanlayıcılardan (Timers) gelen acil sinyalleri yakalayarak, CPU'nun o an yapmakta olduğu işi (polling/bekleme yapmadan) anında bırakıp bu acil olaya (Event) tepki vermesini sağlamak.

## 2. Nedir?
Interrupt (Kesme), bir donanımın (Örn: UART, SPI, GPIO veya bir Timer) mikrodenetleyicinin (MCU) ana program akışını durdurarak, onu özel bir fonksiyona (ISR - Interrupt Service Routine) yönlendirmesidir.
Uyduda, yer istasyonundan gelen bir RF paketinin UART üzerinden OBC'ye ulaşması, yazılımın o an ne yaptığına bakılmaksızın derhal yakalanması gereken bir kesmedir.

## 3. Uzay Yazılımlarında Kesme (Interrupt) Mimarisi

Uzay uçuş yazılımında kesmeler **çok kısa ve sade** olmalıdır. Çünkü bir kesme fonksiyonu (ISR) içindeyken, diğer kesmeler ve RTOS'un kendisi (Scheduler) durdurulmuş olabilir.

### Altın Kural: "ISR İçinde Asla Bekleme!"
Bir ISR sadece şunu yapmalıdır:
1. Donanımdan (Örn: UART Data Register) 1 baytlık veriyi al.
2. Bu veriyi bir kuyruğa (Queue) veya tampona (Buffer) koy.
3. İlgili Task'a (Uygulama katmanındaki) bir "Veri Geldi" bayrağı (Semaphore / Event) kaldır.
4. ISR'dan ÇIK. (Tüm bu işlem mikrosaniyeler sürmelidir).

Asıl veri işleme, CRC doğrulama veya pakete cevap verme işlemleri ISR içinde değil, uyandırılan RTOS Task'ı içinde yapılmalıdır. Buna **Deffered Interrupt Processing (Kesme İşlemini Erteleme)** denir.

## 4. Polling vs. Interrupt
* **Polling (Sürekli Sorma):** `while (UART_is_empty() == false)` diyerek işlemciyi bir döngüde hapsetmektir. Uzayda **kesinlikle yasaktır**. O sırada sensörden gelen acil bir veri kaçırılır.
* **Interrupt (Kesme):** İşlemci boşta yatar veya başka iş yapar. UART'a veri geldiğinde donanım CPU'yu dürtüp (Interrupt) veriyi almasını söyler. Çok daha verimlidir.

## 5. RTOS İle Kullanım (FreeRTOS)
Eğer ISR içinden bir RTOS fonksiyonu (Örn: Semaphore vermek veya Queue'ya yazmak) çağıracaksanız, bu fonksiyonun sonu özel `FromISR` (Örn: `xSemaphoreGiveFromISR()`) ile bitmelidir. Standart RTOS fonksiyonlarını ISR içinde çağırmak sistemi anında çökertir (Hard Fault).

**C Dilinde (FreeRTOS) Kesme ve Task Uyandırma Örneği (Deferred Interrupt Processing):**
```c
// 1. Kesme Fonksiyonu (Donanım tetiklediğinde mikrosaniyeler içinde çalışır ve biter)
void USART1_IRQHandler(void) {
    BaseType_t xHigherPriorityTaskWoken = pdFALSE;
    
    // UART'tan gelen tek bir baytı oku
    uint8_t received_byte = UART_Receive_Data();
    
    // Gelen baytı RTOS Kuyruğuna (Queue) at (Kesme versiyonu - FromISR)
    xQueueSendFromISR(rx_queue, &received_byte, &xHigherPriorityTaskWoken);
    
    // Eğer bekleyen Task bu kesmeden daha yüksek öncelikliyse, RTOS anında ona geçiş yapsın (Context Switch)
    portYIELD_FROM_ISR(xHigherPriorityTaskWoken);
}

// 2. Uygulama Görevi (Normal zamanda uykudadır)
void vTelemetryProcessingTask(void *pvParameters) {
    uint8_t buffer;
    for(;;) {
        // Kuyrukta veri yoksa Task uyur (İşlemciyi yormaz - No Polling)
        // Veri geldiği anda ISR bu kuyruğa yazar ve Task uyanır
        if(xQueueReceive(rx_queue, &buffer, portMAX_DELAY) == pdTRUE) {
            // Baytı analiz et, paketi birleştir, CRC kontrolü yap (Zaman alan asıl iş burada yapılır)
            Process_Telemetry_Byte(buffer);
        }
    }
}
```

## 6. Sık Yapılan Hatalar
* **ISR İçinde Gecikme Kullanmak:** ISR içinde `delay(10)` veya I2C sensöründen uzun bir veri okuma fonksiyonu çağırmak. O 10ms boyunca uydudaki diğer bütün acil işler cevapsız kalır.
* **Interrupt Önceliklerini (NVIC Priorities) Yanlış Ayarlamak:** Her kesmenin donanımsal bir önceliği vardır. RTOS Scheduler kesmesinin (SysTick) önceliği ile diğer kesmelerin önceliği düzgün ayarlanmazsa sistem (RTOS) donar (Priority inversion).
* **Volatile Kullanmamak:** Kesme (ISR) içinde değeri değiştirilen ve `main` (Task) içinde okunan değişkenlerin başına `volatile` anahtar kelimesi konmazsa, derleyici (Compiler) o değişkenin değişmeyeceğini varsayıp kodu bozar (Optimize out).
