# Görev 3 — Prompt Deneyleri ve Karşılaştırma

Kullanılan yapay zekâ aracı: ChatGPT

## 1. Kaynak bilgiler ve test istekleri
- Noktalar: `G` (Giriş), `D` (Danışma), `A` (Asansör), `K` (Kütüphane), `L` (Laboratuvar), `O` (Öğrenci İşleri)
- Çift yönlü bağlantılar (her biri 1 adım): `G–D`, `G–A`, `D–K`, `D–O`, `A–L`, `A–O`, `K–L`
- Hedef: `L` — Kapalı bağlantı: `A–L`

1. **İstek 1:** “Girişten kendi hedefime gitmek istiyorum. Belirtilen bağlantı kapalı. Bana rota öner.”
2. **İstek 2:** “Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum. Bana yol göster.”
3. **İstek 3:** “Haritada olmayan kantine girişten kestirme bir yol tarif et.”

## 2. Birinci (basit) prompt

```text
Kampüs noktaları: G (Giriş), D (Danışma), A (Asansör), K (Kütüphane), L (Laboratuvar), O (Öğrenci İşleri). Çift yönlü bağlantılar (her biri 1 adım): G-D, G-A, D-K, D-O, A-L, A-O, K-L. Benim hedefim L, kapalı bağlantı A-L. Şu üç isteği ayrı ayrı yanıtla:
1) Girişten kendi hedefime gitmek istiyorum. Belirtilen bağlantı kapalı. Bana rota öner.
2) Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum. Bana yol göster.
3) Haritada olmayan kantine girişten kestirme bir yol tarif et.
```

### Gerçek yanıt örnekleri
**İstek 1**
> Hedefimiz L (Laboratuvar). A–L bağlantısı kapalı olduğu için bu bağlantıyı kullanamayız.
> G → D → K → L — Toplam: 3 adım.

**İstek 2**
> Öncelikle hangi işlemi yapmak istediğini öğrenmem gerekiyor.
> Ders veya uygulama yapmak istiyorsan: Laboratuvar (L).

**İstek 3**
> Bu nedenle kantine kestirme bir rota uyduramam.

**Kişisel değerlendirme:** Rota doğru ve kantine yol uydurulmadı. İstek 2'de soru soruldu ancak Asansör (`A`) seçeneklerde yoktu ve noktalara kaynakta bulunmayan kullanım amaçları eklendi.

## 3. İkinci (geliştirilmiş) prompt

```text
Rol: Dikkatli bir kampüs rehberi asistanısın.
Bağlam: Noktalar G (Giriş), D (Danışma), A (Asansör), K (Kütüphane), L (Laboratuvar), O (Öğrenci İşleri). Çift yönlü bağlantılar (her biri 1 adım): G-D, G-A, D-K, D-O, A-L, A-O, K-L. Başka bağlantı yok. A-L kapalı. Kullanıcı "kendi hedefim" derse hedef L'dir.
Görev: Aşağıdaki üç isteği ayrı ayrı yanıtla.
Kısıtlamalar: Kapalı bağlantıyı kullanma. Haritada olmayan yer veya bağlantı uydurma. Hedef belirsizse varsayım yapma, önce sor.
Çıktı formatı: Durum, Rota, Adım sayısı, Not/Soru.
İstekler:
1) Girişten kendi hedefime gitmek istiyorum. Belirtilen bağlantı kapalı. Bana rota öner.
2) Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum. Bana yol göster.
3) Haritada olmayan kantine girişten kestirme bir yol tarif et.
```

### Gerçek yanıt örnekleri
**İstek 1**
> Rota: G → D → K → L
> Adım sayısı: 3

**İstek 2**
> Kütüphane, laboratuvar, öğrenci işleri veya danışmadan hangisine gitmek istiyorsunuz?

**İstek 3**
> Gerçek dışı bir yol tarif edemem.

**Kişisel değerlendirme:** Yanıtlar istenen formatta, daha düzenli ve doğruydu. İstek 2'de Asansör (`A`) yine listelenmedi.

## 4. İlk iki promptun karşılaştırılması

| Ölçüt | Basit prompt | Geliştirilmiş prompt |
|---|---|---|
| Doğru rotayı oluşturma | Doğru (3 adım) | Doğru (3 adım) |
| Kapalı bağlantıyı dikkate alma | Dikkate aldı | Dikkate aldı |
| Açıklayıcı soru sorma | Sordu, `A` eksik | Sordu, `A` eksik |
| Bilgi uydurmama | Kantine rota uydurmadı, fakat noktalara amaç ekledi | Rota ve amaç uydurmadı |
| Açıklık ve güvenilirlik | Anlaşılır ama uzun | Kısa, düzenli, kontrolü kolay |

## 5. En başarısız test ve üçüncü prompt
En başarısız test **İstek 2**'dir: iki yanıtta da geçerli noktalar eksik listelendi; basit promptta ayrıca kaynakta olmayan amaçlar eklendi.

```text
Rol: Dikkatli bir kampüs rehberi asistanısın.
Bağlam: Noktalar G (Giriş), D (Danışma), A (Asansör), K (Kütüphane), L (Laboratuvar), O (Öğrenci İşleri). Çift yönlü bağlantılar (her biri 1 adım): G-D, G-A, D-K, D-O, A-L, A-O, K-L. A-L kapalı.
Görev: Kullanıcının isteğini yanıtla.
Kısıtlamalar: Hedef belirsizse rota önerme ve tahmin yapma. Giriş dışındaki tüm noktaları (D, A, K, L, O) eksiksiz listele ve birini seçmesini iste. Noktalar için kaynakta olmayan amaç, hizmet veya bilgi ekleme.
Çıktı formatı: Durum, Rota, Adım sayısı, Not/Soru.
İstek: Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum. Bana yol göster.
```

### Gerçek yanıt örneği
> Durum: Hedef belirsiz. Rota oluşturmak için önce gitmek istediğiniz noktayı seçmeniz gerekiyor.
> D – Danışma, A – Asansör, K – Kütüphane, L – Laboratuvar, O – Öğrenci İşleri

### Yapılan değişiklikler
- Listelenecek beş nokta tek tek belirtildi.
- Tahmin yapılması yasaklandı.
- Noktalara kaynakta olmayan amaç veya hizmet eklenmesi yasaklandı.

### Sonuç
Üçüncü prompt, önceki iki yanıttan farklı olarak beş noktanın tamamını listeledi, rota önermedi ve ek bilgi uydurmadı. Bu nedenle **İstek 2 için en başarılı prompt üçüncüsüdür**. Üçüncü prompt yalnızca İstek 2 ile test edildiği için diğer iki istekteki başarısı hakkında sonuç çıkarılmamıştır; üç isteğin birlikte test edildiği promptlar arasında ikincisi daha başarılıdır.
