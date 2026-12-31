# Görev 1 — Rota Planlama ve Karar Kuralları

## 1. Amaç
Bu bölümde kampüs noktaları bir grafik (graph) olarak modellenmiş, başlangıç noktası G (Kampüs Girişi) kabul edilerek Laboratuvar (L) hedefine ulaşan en kısa rota incelenmiştir. Önce bütün bağlantılar açıkken, ardından A–L bağlantısı kapalıyken rota hesaplanmıştır.

## 2. Kampüs grafı

### Noktalar
| Kod | Açıklama |
|---|---|
| G | Kampüs Girişi |
| D | Danışma |
| A | Asansör |
| K | Kütüphane |
| L | Laboratuvar |
| O | Öğrenci İşleri |

### Çift yönlü bağlantılar
Her bağlantının maliyeti 1 adımdır. Bağlantılar iki yönde de kullanılabilir.

| Bağlantı | Maliyet |
|---|---:|
| G–D | 1 |
| G–A | 1 |
| D–K | 1 |
| D–O | 1 |
| A–L | 1 |
| A–O | 1 |
| K–L | 1 |

Bu listenin dışında bağlantı bulunmamaktadır.

### Komşuluk listesi (bütün bağlantılar açıkken)
- G: D, A
- D: G, K, O
- A: G, L, O
- K: D, L
- L: A, K
- O: D, A

## 3. Senaryo
- Başlangıç noktası: G (Kampüs Girişi)
- Hedef nokta: L (Laboratuvar)
- Kapalı bağlantı: A–L

## 4. Bütün bağlantılar açıkken en kısa rota
Bu grafikte bütün kenar maliyetleri eşit (1) olduğu için en az kenar sayısını bulmak amacıyla BFS (Breadth-First Search / Genişlik Öncelikli Arama) uygundur.

G noktasından BFS seviyeleri:
- Seviye 0: G
- Seviye 1: D, A
- Seviye 2: D üzerinden K ve O; A üzerinden L ve O

L noktasına iki kenarla ulaşılabilir.

**En kısa rota:** G → A → L  
**Toplam adım:** 2

## 5. A–L bağlantısı kapatıldığında alternatif en kısa rota
Kapalı bağlantı kullanılabilir kenarlar arasından çıkarılır. Güncellenmiş komşuluk listesi:
- G: D, A
- D: G, K, O
- A: G, O
- K: D, L
- L: K
- O: D, A

G noktasından BFS seviyeleri:
- Seviye 0: G
- Seviye 1: D, A
- Seviye 2: K, O
- Seviye 3: L (K üzerinden)

**Alternatif en kısa rota:** G → D → K → L  
**Toplam adım:** 3

## 6. Rota karşılaştırması
| Durum | Rota | Adım sayısı |
|---|---|---:|
| Bütün bağlantılar açık | G → A → L | 2 |
| A–L bağlantısı kapalı | G → D → K → L | 3 |

A–L bağlantısının kapatılması, en kısa rotayı 2 adımdan 3 adıma çıkarmıştır. Alternatif rota, kapalı bağlantıyı kullanmadan hedefe ulaşır.

## 7. BFS ve DFS karşılaştırması
| Ölçüt | BFS | DFS |
|---|---|---|
| Arama biçimi | Önce başlangıca yakın düğümleri, seviye seviye gezer. | Bir dalda derine iner, sonra geri döner. |
| Veri yapısı | Kuyruk (queue) | Yığın (stack) veya özyineleme |
| Ağırlıksız grafikte en kısa yol | Evet, kenar sayısı bakımından garanti eder. | Garanti etmez. |
| Bu görev için uygunluk | En az adım hedeflendiği için uygundur. | Bir yol bulabilir; fakat en kısa yolu garanti etmez. |

**Sonuç:** Tüm bağlantıların maliyeti eşit olduğundan en kısa rota için BFS tercih edilmelidir. Kenar maliyetleri farklı olsaydı, yalnızca BFS kullanmak her durumda en düşük toplam maliyetli rotayı garanti etmezdi.

## 8. IF–THEN karar kuralları

**Kural 1 — Kapalı bağlantı**

IF seçilen rotadaki bir bağlantı kapalıysa  
THEN bu bağlantı grafın kullanılabilir kenarlarından çıkarılır ve açık bağlantılarla en kısa rota yeniden hesaplanır.

**Kural 2 — Hedefin belirtilmemesi**

IF kullanıcı hedef noktasını belirtmediyse  
THEN sistem rota üretmeden önce kullanıcıya hangi noktaya gitmek istediğini sorar.

## 9. Kuralların senaryoya uygulanması

**Kural 1 örneği:** Kullanıcı G noktasından Laboratuvar'a gitmek istediğinde A–L bağlantısının kapalı olduğu kontrol edilir. Bu bağlantı kullanılmaz ve G → D → K → L rotası, 3 adım olarak önerilir.

**Kural 2 örneği:** Kullanıcı yalnızca “Kampüste yol tarif et.” derse hedef belli değildir. Sistem rastgele bir hedef seçmez; Danışma, Asansör, Kütüphane, Laboratuvar veya Öğrenci İşleri noktalarından hangisine gitmek istediğini sorar.

## 10. Genel sonuç
Grafın açık durumunda en kısa rota G → A → L (2 adım), A–L bağlantısı kapalıyken en kısa geçerli rota G → D → K → L (3 adım) olarak bulunmuştur. Bu örnek, rota hesaplamasında güncel bağlantı durumunun kontrol edilmesi ve kullanıcı hedefinin netleştirilmesinin önemini göstermektedir.
