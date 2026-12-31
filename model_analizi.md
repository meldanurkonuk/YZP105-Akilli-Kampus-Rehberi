# Görev 2 — Yön Tabelası Tanıma Modeli Analizi

## 1. Doğru ve yanlış tahminler
Verilen 6 test örneği ve sonuçları aşağıdadır:

| Örnek | Gerçek sınıf | Tahmin edilen sınıf | Güven skoru | Durum |
|---:|---|---|---:|---|
| 1 | `K` | `K` | %93 | Doğru |
| 2 | `L` | `K` | %84 | Yanlış |
| 3 | `O` | `O` | %92 | Doğru |
| 4 | `K` | `L` | %55 | Yanlış |
| 5 | `L` | `L` | %95 | Doğru |
| 6 | `O` | `K` | %52 | Yanlış |

- **Doğru tahminler:** Örnek 1, Örnek 3, Örnek 5 (toplam **3** örnek)
- **Yanlış tahminler:** Örnek 2, Örnek 4, Örnek 6 (toplam **3** örnek)

## 2. Doğruluk oranı (Accuracy) hesabı
$$\text{Accuracy} = \frac{\text{Doğru Tahmin Sayısı}}{\text{Toplam Örnek Sayısı}}$$

$$\text{Accuracy} = \frac{3}{6} = 0{,}50 = \mathbf{\%50}$$

## 3. Hedef sınıf (`L`) için Precision hesabı
Öğrenci grubu **Tek** olduğu için hedef sınıf **Laboratuvar (`L`)** olarak alınmıştır. `L` sınıfı için bire-karşı-diğerleri (one-vs-rest) değerlendirmesinde:
- **TP (True Positive):** Gerçek sınıf `L`, tahmin `L` $\rightarrow$ **Örnek 5** ($\text{TP} = 1$)
- **FP (False Positive):** Gerçek sınıf `L` değil, tahmin `L` $\rightarrow$ **Örnek 4** ($\text{FP} = 1$)
- **FN (False Negative):** Gerçek sınıf `L`, tahmin `L` değil $\rightarrow$ **Örnek 2** ($\text{FN} = 1$)
- **TN (True Negative):** Gerçek sınıf `L` değil, tahmin `L` değil $\rightarrow$ **Örnek 1, 3, 6** ($\text{TN} = 3$)

**Adımlar:**
1. Modelin `L` tahmin ettiği örnekler: Örnek 4 ve Örnek 5 ($\text{TP} + \text{FP} = 1 + 1 = 2$).
2. Bunların içinde gerçekten `L` olan örnek: Örnek 5 ($\text{TP} = 1$).
3. Formüle yerleştirme:
$$\text{Precision}_L = \frac{\text{TP}}{\text{TP} + \text{FP}} = \frac{1}{1 + 1} = \frac{1}{2} = 0{,}50 = \mathbf{\%50}$$

## 4. İnsan kontrolüne gönderilecek örnekler (%80 ve üzeri eşik)
Güven skoru **%80 ve üzerinde** olan tahminler otomatik kabul edilir; **%80'in altında** kalan tahminler insan kontrolüne gönderilir:
- **Otomatik kabul edilenler (%80 ve üzeri):** Örnek 1 (%93), Örnek 2 (%84), Örnek 3 (%92), Örnek 5 (%95).
- **İnsan kontrolüne gönderilenler (%80 altı):** **Örnek 4 (%55)** ve **Örnek 6 (%52)**.

## 5. Yüksek güven skoruna rağmen yanlış tahmin yapan örnek
- **Örnek 2:** Gerçek sınıf `L` olmasına rağmen model `K` tahminini **%84** güven skoruyla vermiştir. %80 ve üzeri eşiğe göre otomatik kabul sınırında yer aldığı için tek başına güven eşiğine dayanan bir sistemde bu hatanın gözden kaçma riski vardır.

## 6. Yüksek güven skoru neden her zaman doğru sonuç anlamına gelmez?
Güven skoru, modelin kendi öğrenilmiş ağırlıklarına göre verdiği olasılık/güven değeridir; gerçek dünya doğruluğunun garantisi değildir. Yetersiz veya dengesiz eğitim verisi, tabela tasarımlarının birbirine benzemesi, ışık/parlama/açı farkları, bulanıklık veya test verisinin eğitim dağılımından sapması gibi nedenlerle model yanlış bir sınıfa yüksek güvenle bağlanabilir. Bu yüzden güven skoru tek başına yeterli sayılmamalı, etiketli doğrulama verisi ve gerektiğinde insan kontrolü ile desteklenmelidir.
