# Görev Yükü (Payload)

## 1. Amaç
Uydunun uzaya gönderilme amacını (Görevini) gerçekleştiren asıl donanımların ve yazılımların uydunun geri kalanıyla (Bus) nasıl entegre edileceğini açıklamak.

## 2. Nedir?
Uydu mühendisliğinde uydu ikiye ayrılır:
1. **Bus (Otobüs / Platform):** EPS, OBC, ADCS, COMMS ve Mekanik yapıdan oluşur. Tek amacı, içindeki yolcuyu (Payload) hayatta tutmak ve hedefe götürmektir.
2. **Payload (Görev Yükü / Yolcu):** Uydunun varlık sebebidir. Bir kamera, bir radyasyon sayacı, ticari bir iletişim aktarıcısı (Transponder) veya biyolojik bir deney seti olabilir. 

Mühendislik açısından Payload bir "Kara Kutu" (Black Box) olarak görülür. Bus (Platform) Payload'a sadece Güç verir, Veri alır ve Soğutur/Isıtır. Gerisi Payload'un kendi iç meselesidir.

## 3. Neden Önemlidir?
Eğer uydunuzun Platformu (Bus) mükemmel çalışıyorsa ama Payload kameranızın kapağı açılmıyorsa (veya yazılımı çöktüyse), yörüngede mükemmel takla atan ama dünyaya hiçbir faydası olmayan 1 milyon dolarlık bir çöpünüz var demektir. Görev başarısız (Mission Failed) sayılır.

## 4. Temel Kavramlar ve İlgili Dokümanlar
* **Kamera ve Görüntüleme:**
  - [Optik Görev Yükleri (Optical Payloads)](optical-payloads.md)
* **Bilim ve Teknoloji Gösterimi:**
  - [Bilimsel Görev Yükleri (Science Payloads)](science-payloads.md)
* **Entegrasyon:**
  - [Platform ve Görev Yükü Arayüzleri (Payload Interfaces)](payload-interfaces.md)

## 5. Görev Sınıflandırması (Mission Types)
CubeSat'lar genellikle şu Payload kategorilerine girer:
* **Earth Observation (Yer Gözlem):** Kameralar (Görünür Bölge, Kızılötesi, Hiperspektral) veya SAR (Sentetik Açıklı Radar).
* **Communications (Haberleşme):** Nesnelerin İnterneti (IoT) veri toplayıcıları veya Amatör radyo röleleri (Digipeater).
* **Space Science (Uzay Bilimi):** Güneş patlamalarını izleyen, dünyanın manyetik alanını haritalayan veya uzaydaki radyasyonu sayan sensörler.
* **Technology Demonstration (Teknoloji Gösterimi):** Dünyada yeni geliştirilmiş bir işlemcinin, yeni bir pilin veya yeni bir itici motorun "Uzayda çalışıp çalışmadığını" (Flight Heritage) kanıtlamak için yapılan görevler.

## 6. Sık Yapılan Hatalar
* **Görev Yükünü Platformun Efendisi Yapmak:** Payload çok akım çekerse veya veriyoluna (Örn: I2C) saçma veriler yollayıp kilitlerse, uydunun uçuş bilgisayarı (OBC) çöker. Payload asla ana bilgisayarı kilitleyecek mimaride tasarlanmamalıdır (İzolasyon). OBC her zaman Payload'un "Fişini çekebilecek" (Power Cycle) yetenekte olmalıdır.
* Kamerayı doğrudan güneş ışığına (veya derin uzaya) maruz bırakacak yönelim (ADCS) manevraları yapmak. Optik sensörler kalıcı olarak yanabilir.
