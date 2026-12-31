# Görev 1 — Rota Planlama ve Karar Kuralları

## 1. Senaryo ve kampüs grafı
Öğrenci grubu **Tek** olduğu için başlangıç noktası **Giriş (`G`)**, hedef nokta **Laboratuvar (`L`)** ve kapalı bağlantı **A–L** olarak ele alınmıştır. Her bağlantının maliyeti **1 adımdır** ve bağlantılar çift yönlüdür. Listede yer almayan bağlantı yoktur.

| Kod | Nokta adı | Açık bağlantılar (tüm bağlantılar açıkken) | Açık bağlantılar (`A–L` kapalıyken) |
|---|---|---|---|
| `G` | Giriş | `D`, `A` | `D`, `A` |
| `D` | Danışma | `G`, `K`, `O` | `G`, `K`, `O` |
| `A` | Asansör | `G`, `L`, `O` | `G`, `O` |
| `K` | Kütüphane | `D`, `L` | `D`, `L` |
| `L` | Laboratuvar | `A`, `K` | `K` |
| `O` | Öğrenci İşleri | `D`, `A` | `D`, `A` |

## 2. En kısa rotalar ve adım sayıları

### Tüm bağlantılar açıkken en kısa rota
Başlangıç `G` noktasından itibaren adım sayısına göre ilerlenirse:
- 1. adım: `G → A` (maliyet: 1)
- 2. adım: `A → L` (maliyet: 1)

- **En kısa rota:** `G → A → L`
- **Toplam adım sayısı:** **2**

### `A–L` bağlantısı kapalıyken alternatif en kısa rota
`A–L` bağlantısı kullanılamadığı için `A` üzerinden doğrudan `L`'ye geçilemez. Alternatif en kısa yol:
- 1. adım: `G → D` (maliyet: 1)
- 2. adım: `D → K` (maliyet: 1)
- 3. adım: `K → L` (maliyet: 1)

- **Alternatif en kısa rota:** `G → D → K → L`
- **Toplam adım sayısı:** **3**

### Rota özeti
| Durum | En kısa rota | Adım sayısı |
|---|---|---:|
| Tüm bağlantılar açık | `G → A → L` | 2 |
| `A–L` bağlantısı kapalı | `G → D → K → L` | 3 |

## 3. BFS ve DFS karşılaştırması
| Karşılaştırma ölçütü | BFS (Genişlik Öncelikli Arama) | DFS (Derinlik Öncelikli Arama) |
|---|---|---|
| Gezinme yaklaşımı | Başlangıç düğümünden başlayarak komşuları katman/seviye sırasıyla gezer. | Bir dal boyunca gidebildiği kadar derine iner, tıkanınca geri döner. |
| Kullanılan temel yapı | Kuyruk (`Queue`) | Yığın (`Stack`) veya özyineleme (`Recursion`) |
| Eşit maliyetli grafikte en kısa yol | Evet, en az adım/kenar sayısına sahip yolu bulmayı garanti eder. | Hayır, bulduğu ilk yol en kısa olmayabilir. |
| Bu problemdeki uygunluğu | **Uygun** — her adım maliyeti 1 olduğundan en kısa rotayı garantili bulur. | **Daha az uygun** — geçerli bir yol bulsa da en kısa rotayı garanti etmez. |

**Gerekçe:** Kampüs grafında her bağlantının maliyeti eşit (1 adım) olduğu için en kısa rotayı bulmak en az adım sayısını bulmak anlamına gelir. Bu nedenle bu problem için **BFS** daha uygundur.

## 4. IF–THEN karar kuralları

### Kural 1: Bağlantının kapalı olması
- **Kural:** `IF` rotadaki bir bağlantı kapalıysa `THEN` bu bağlantıyı devre dışı bırak, kalan açık bağlantılarla en kısa geçerli rotayı yeniden hesapla (geçerli rota yoksa bunu açıkça bildir).
- **Senaryoda çalışması:** Kullanıcı `G`'den `L`'ye gitmek istediğinde `G → A → L` rotasındaki `A–L` bağlantısının kapalı olduğu görülür. Bu bağlantı dışlanır ve sistem `G → D → K → L` (3 adım) rotasını üretir.

### Kural 2: Kullanıcının hedef bilgisini belirtmemesi
- **Kural:** `IF` kullanıcı hedef noktasını belirtmediyse `THEN` rota hesaplama ve kullanıcıdan geçerli kampüs noktalarından (`D`, `A`, `K`, `L`, `O`) birini hedef olarak seçmesini iste.
- **Senaryoda çalışması:** Kullanıcı hedef belirtmeden yol tarifi istediğinde sistem varsayılan bir hedef seçmez; hedefi netleştirmek için geçerli noktaları sorar.
