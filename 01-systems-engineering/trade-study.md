# Ticaret Çalışması (Trade Study)

## 1. Amaç
Mühendislik tasarım sürecinde, birbirine alternatif olan birden fazla çözüm arasından en optimal olanını rastgele veya duygusal değil, analitik ve objektif bir yöntemle seçmek.

## 2. Nedir?
Trade Study (Ticaret Çalışması), mühendislikte farklı seçeneklerin, önceden belirlenmiş kriterlere (kütle, güç, maliyet, risk, yazılım karmaşıklığı vb.) göre puanlanarak karşılaştırılması işlemidir.

"Şu işlemciyi kullanalım çünkü ben onu biliyorum" demek mühendislik değildir. İki farklı işlemcinin sistemin bütçelerine (Budgets) ve gereksinimlerine (Requirements) olan etkisini karşılaştırmak zorunludur.

## 3. Trade Study Nasıl Yapılır?

Basit bir karar matrisi (Decision Matrix) üzerinden yapılır:

1. **Seçenekleri Belirleyin:** Karşılaştırılacak alternatifleri listeyin. (Örn: A İşlemcisi, B İşlemcisi, C İşlemcisi).
2. **Kriterleri Belirleyin:** Sizin sisteminiz için en önemli metrikler neler? (Örn: Güç Tüketimi, Hız/Performans, Kütle, Maliyet, Uzay Tarihçesi/Flight Heritage).
3. **Ağırlık (Weight) Verin:** Her kriterin projenizdeki önemine 1'den 5'e (veya %100 üzerinden) puan verin. (Örn: Güç çok kısıtlıysa Güç Tüketimi ağırlığı = 5, Maliyet çok önemli değilse ağırlığı = 2).
4. **Puanlayın:** Her seçeneğe kriterlere göre 1-5 arası puan verin.
5. **Hesaplayın:** Puan x Ağırlık hesabı yaparak toplam skoru bulun.

## 4. Örnek: Uçuş İşlemcisi Seçimi (OBC MCU)

| Kriter | Ağırlık (W) | Seçenek A (STM32) Puan (P) | Seçenek A (W x P) | Seçenek B (PIC) Puan (P) | Seçenek B (W x P) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Düşük Güç Tüketimi | **5** | 4 | **20** | 2 | **10** |
| İşlem Gücü (MIPS) | **4** | 5 | **20** | 3 | **12** |
| Maliyet | **2** | 3 | **6** | 5 | **10** |
| Yazılım Desteği | **4** | 4 | **16** | 2 | **8** |
| Uzay Tarihçesi | **3** | 3 | **9** | 4 | **12** |
| **TOPLAM SKOR** | | | **71** | | **52** |

*Sonuç:* Analitik olarak Seçenek A (STM32), sistemin hedeflerine daha uygundur. Dokümante edilir ve karar kesinleşir.

## 5. Neden Yapılmalıdır?
Birkaç ay sonra proje tasarım gözden geçirmesine (Design Review) girdiğinde, sistem mühendisleri veya jüri "Neden bu parçayı kullandınız?" diye sorduğunda elinizde göstereceğiniz matematiksel kanıt Trade Study belgesidir.

## 6. Sık Yapılan Hatalar
* Puanların istenilen sonucu (Zaten baştan A seçeneğini istiyordunuz) çıkaracak şekilde manipüle edilmesi.
* Kriter ağırlıklarının Görev Gereksinimleriyle (Mission Requirements) uyuşmaması (Göreviniz yüksek çözünürlüklü görüntü almaksa, "İşlem Gücü" kriterine 1 veremezsiniz).
