# Sürücüler ve Donanım Etkileşimi (Drivers / HAL / BSP)

## 1. Amaç
Uçuş yazılımının, fiziksel dünyayla (sensörler, radyolar, hafızalar) iletişim kurmasını sağlayan kod parçalarının (Driver) standartlara uygun ve donanımdan bağımsız (Port edilebilir) olarak nasıl yazılacağını anlatmak.

## 2. Terminoloji
* **HAL (Hardware Abstraction Layer):** İşlemcinin (MCU) içindeki çevre birimlerini (I2C, SPI, UART, Timer) kontrol eden en alt katmandır. Piyasada genellikle işlemci üreticisi tarafından sağlanır (Örn: STM32 HAL).
* **BSP (Board Support Package):** MCU'nun bulunduğu PCB üzerindeki diğer çipleri ve bileşenleri (Örn: İvmeölçer çipi, Sıcaklık sensörü, SD Kart okuyucu) kontrol eden sürücüler bütünüdür. 

*Not: Bizim yazdığımız sürücüler genellikle BSP katmanındadır.*

## 3. Uzay Tipi Sürücü Tasarım Kuralları

Ticari dünyada bir sıcaklık sensöründen veri okumak için kütüphaneyi Github'dan (Örn: Adafruit kütüphanesi) indirip projeye eklersiniz. Uzay sistemlerinde bunu yapamazsınız, çünkü o kütüphaneler **Blocking (Bloklayıcı)** ve **Hata Tolere Etmeyen** kodlardır.

### Kural 1: Non-Blocking (Bloklamayan) Haberleşme
* **Kötü Tasarım:** Sensöre SPI'dan komut gönder. Sensörün dönmesini `while` döngüsünde bekle. (Sensör arızalanırsa veya radyasyon yerse, `while` hiç bitmez, işlemci kilitlenir).
* **İyi Tasarım:** Sensöre DMA veya Interrupt (Kesme) kullanarak asenkron veri isteği gönder. Görevi (Task) beklemeye (Block) al, CPU başka işler yapsın. Sensörden Interrupt geldiğinde, okumayı yap ve devam et.

### Kural 2: Timeout (Zaman Aşımı) Mekanizması
* Her donanım çağrısının kesinlikle bir zaman aşımı süresi olmalıdır.
* `if (HAL_I2C_Read(..., TIMEOUT_10MS) != OK) { Return ERROR; }`

### Kural 3: Hata Geri Dönüşü (Error Code Propagation)
* Bir sürücü ASLA `void` (Değer döndürmeyen) bir fonksiyon olmamalıdır.
* Her sürücü fonksiyonu mutlaka bir durum kodu (`enum Status {OK, ERROR, TIMEOUT, BUSY}`) döndürmelidir. Üst katmanlar (Uygulama), sensörün `OK` dönüp dönmediğine bakarak FDIR (Hata Yönetimi) çalıştırır.

### Kural 4: Kendi Kendini İyileştirme (Self-Healing)
* İyi bir BSP sürücüsü, bir I2C veya SPI veriyolunun kilitlendiğini (Stuck bus) algıladığında, MCU pinlerini kullanarak veriyoluna yazılımsal reset atabilmelidir (Bus Clear Sequence - I2C'de saat pinine 9 kez toggle yapmak gibi).
* Eğer bu da işe yaramazsa, donanım katmanındaki Load Switch'in kapatılıp açılmasını talep edebilmelidir.

## 5. C++ ile Nesne Yönelimli Donanım Soyutlama (OOP)
Günümüzde modern FSW tasarımlarında C++'ın soyutlama (Virtual Interfaces) özellikleri kullanılır.

Örneğin, uydunuzda iki tip sıcaklık sensörü var (Biri TMP1075, diğeri TMP112). Uygulama katmanınız bu isimleri bilmek zorunda değildir.
* Bir `ITemperatureSensor` Arayüzü (Interface) yaratılır. (İçinde `getTemperature()` metodu vardır).
* Her iki çipin de Sürücüsü (Driver) bu arayüzden kalıtım alır.
* Uygulama katmanınız, HANGİ sensörden geldiğini bilmeden, sadece `getTemperature()` çağırır. Donanım değişirse, üst kod tek satır değişmez. (Dependency Inversion).

## 6. Sık Yapılan Hatalar
* "Sensör datasheette en fazla 2 ms'de cevap verir diyor, o yüzden 2 ms bekliyorum" diyerek `delay(2)` koymak. (RTOS'u kilitler).
* Üreticinin verdiği ve içinde `malloc()` bulunan ticari kütüphaneleri doğrudan uçuş koduna eklemek.
* Başarısız okumaları görmezden gelip (Error code'u check etmemek), sensörün hatalı veri üretmesine (0 veya 255 gibi) rağmen bu veriyi ADCS sistemine sürmek (Uyduyu döndürür ve yakar).
