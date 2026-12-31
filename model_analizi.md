# Görev 2 — Yapay Zekâ Modeli Performans Analizi

## 1. Verilen test sonuçları
Bu bölümde verilen altı sınıflandırma örneği değerlendirilmiştir. Sınıflar: K (Kütüphane), L (Laboratuvar), O (Öğrenci İşleri).

| Örnek | Gerçek sınıf | Model tahmini | Güven skoru | Sonuç |
|---:|---|---|---:|---|
| 1 | K | K | %93 | Doğru |
| 2 | L | K | %84 | Yanlış |
| 3 | O | O | %92 | Doğru |
| 4 | K | L | %55 | Yanlış |
| 5 | L | L | %95 | Doğru |
| 6 | O | K | %52 | Yanlış |

- Doğru tahminler: 1, 3 ve 5.
- Yanlış tahminler: 2, 4 ve 6.
- Toplam örnek sayısı: 6.

## 2. TP, FP, FN ve TN kavramları
Hedef sınıf Laboratuvar (L) kabul edilerek, L sınıfı için bire-karşı-diğerleri (one-vs-rest) yaklaşımı kullanılır.

- **TP (True Positive / Doğru Pozitif):** Gerçek sınıf L ve tahmin de L.
- **FP (False Positive / Yanlış Pozitif):** Gerçek sınıf L değilken tahmin L.
- **FN (False Negative / Yanlış Negatif):** Gerçek sınıf L iken model L dışında bir sınıf tahmin eder.
- **TN (True Negative / Doğru Negatif):** Gerçek sınıf L değil ve model de L tahmin etmez.

Bu veri kümesinde:
- TP = 1 (Örnek 5)
- FP = 1 (Örnek 4)
- FN = 1 (Örnek 2)
- TN = 3 (Örnek 1, 3 ve 6)

## 3. Accuracy (doğruluk) hesabı
Accuracy, modelin bütün örnekler içindeki doğru tahmin oranıdır.

**Formül:** Accuracy = Doğru tahmin sayısı / Toplam tahmin sayısı

**Hesap:** 3 / 6 = 0,50 = **%50**

Model altı örneğin üçünü doğru sınıflandırmıştır.

## 4. Laboratuvar (L) sınıfı için Precision hesabı
Precision, modelin L olarak tahmin ettiği örneklerin ne kadarının gerçekten L olduğunu gösterir.

**Formül:** Precision = TP / (TP + FP)

**Hesap:** 1 / (1 + 1) = 0,50 = **%50**

Model iki örneği L olarak tahmin etmiştir: Örnek 4 ve 5. Bunlardan yalnızca Örnek 5 gerçekten L sınıfıdır.

## 5. %80 güven eşiğine göre değerlendirme
Görevde belirtilen karar kuralı: güven skoru %80'in altındaysa insan kontrolü gerekir.

| Örnek | Güven | Eşik kararı | Gerçek sonuç |
|---:|---:|---|---|
| 1 | %93 | Otomatik kabul eşiğinin üstünde | Doğru |
| 2 | %84 | Otomatik kabul eşiğinin üstünde | Yanlış |
| 3 | %92 | Otomatik kabul eşiğinin üstünde | Doğru |
| 4 | %55 | İnsan kontrolüne gönder | Yanlış |
| 5 | %95 | Otomatik kabul eşiğinin üstünde | Doğru |
| 6 | %52 | İnsan kontrolüne gönder | Yanlış |

İnsan kontrolüne yönlendirilmesi gereken örnekler **4 ve 6**'dır. Ancak bu eşik tek başına yeterli değildir: Örnek 2'de güven %84 olmasına rağmen model yanlış tahmin yapmıştır.

## 6. Yüksek güvenle yapılan yanlış tahmin
**Örnek 2:** Gerçek sınıf L olmasına rağmen model K tahminini %84 güvenle vermiştir. Bu değer %80 eşiğinin üzerindedir; dolayısıyla yalnızca eşik kontrolü yapan bir sistem bu yanlış tahmini otomatik olarak kabul edebilir.

Bu örnek, güven skorunun modelin tahminine ilişkin bir ölçü olduğunu, gerçek doğruluğun garantisi olmadığını gösterir.

## 7. Güven skoru neden tek başına yeterli değildir?
Modelin yüksek güven göstermesi, tahminin mutlaka doğru olduğu anlamına gelmez. Eğitim verisinin yetersizliği, görüntü kalitesi, ışık, açı, tabelaların birbirine benzemesi veya veri dağılımındaki farklılıklar yanlış tahmine yol açabilir. Bu nedenle model performansı etiketli test verisiyle ölçülmeli ve kritik kararlar yalnızca güven skoruna bırakılmamalıdır.

## 8. Genel sonuç
Verilen örneklerde modelin Accuracy değeri %50, Laboratuvar sınıfı için Precision değeri %50'dir. Bu sonuçlar modelin bu küçük test kümesinde tek başına güvenilir yönlendirme yapmak için yeterli olmadığını gösterir. %80 altındaki tahminler insan kontrolüne gönderilmeli; ayrıca Örnek 2 gibi yüksek güvenli yanlış tahminler nedeniyle dönemsel insan denetimi ve daha kapsamlı testler de yapılmalıdır.

> Not: Altı örnek, modelin genel başarısını kesin olarak temsil etmek için küçüktür. Sonuçlar yalnızca verilen test örnekleri için yorumlanmıştır.
