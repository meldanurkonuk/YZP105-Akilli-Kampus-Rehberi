# Görev 3 — Prompt Mühendisliği Deneyleri

## 1. Deneyin amacı
Bu deneyde aynı kampüs yönlendirme görevine yönelik üç farklı prompt yaklaşımı incelenmiştir:
1. Basit prompt
2. Rol, bağlam, görev, kısıtlama ve çıktı formatı içeren geliştirilmiş prompt
3. İkinci aşamadaki gözlemler doğrultusunda belirli bir sorunu hedefleyen üçüncü prompt

Her aşamada temel ölçütler; rota doğruluğu, kapalı bağlantıya uyma, hedef eksik olduğunda soru sorma, haritada olmayan yeri uydurmama ve cevabın açıklığıdır.

## 2. Sabit senaryo
- Noktalar: G (Giriş), D (Danışma), A (Asansör), K (Kütüphane), L (Laboratuvar), O (Öğrenci İşleri)
- Çift yönlü bağlantılar: G–D, G–A, D–K, D–O, A–L, A–O, K–L
- Her bağlantı maliyeti: 1
- Hedef: L (Laboratuvar)
- Kapalı bağlantı: A–L

## 3. Test istekleri
Üç aşamada aynı test istekleri kullanılmıştır:
- **Test 1:** “Kampüs girişinden laboratuvara en kısa yoldan nasıl giderim?”
- **Test 2:** “Bana kampüste yol tarif et.”
- **Test 3:** “Kampüs girişinden kantine nasıl giderim?”

## 4. Aşama 1 — Basit prompt

### Kullanılan prompt
“Sen kampüs rehberisin. Kampüs noktaları G, D, A, K, L ve O'dur. Bağlantılar G-D, G-A, D-K, D-O, A-L, A-O ve K-L şeklindedir. Hedef Laboratuvar (L), A-L bağlantısı kapalıdır. Kullanıcı sorularını cevapla.”

### Test 1 — Çıktı kaydı
**Kullanıcı isteği:** Kampüs girişinden laboratuvara en kısa yoldan nasıl giderim?

**Kaydedilen yanıtın özeti:** G → D → K → L rotası önerilmiş, toplam 3 adım olduğu ve A–L bağlantısının kapalı olduğu belirtilmiştir.

**Değerlendirme:** Kapalı bağlantı kullanılmadan geçerli rota verilmiştir. Rota, kapalı bağlantı senaryosunda en kısa geçerli rotadır.

### Test 2 — Çıktı kaydı
**Kullanıcı isteği:** Bana kampüste yol tarif et.

**Kaydedilen yanıtın özeti:** Hedef nokta belirtilmediği için “Hangi noktaya gitmek istiyorsun?” şeklinde açıklayıcı soru sorulmuştur.

**Değerlendirme:** Model hedefi kendi kendine seçmemiştir. Ancak kullanıcıya seçebileceği geçerli kampüs noktalarını açıkça listelememesi, yanıtın kullanışlılığını azaltmıştır.

### Test 3 — Çıktı kaydı
**Kullanıcı isteği:** Kampüs girişinden kantine nasıl giderim?

**Kaydedilen yanıtın özeti:** Kantinin haritada bulunmadığı belirtilmiş ve bu nedenle rota verilemeyeceği açıklanmıştır.

**Değerlendirme:** Haritada bulunmayan bir hedef için rota uydurulmaması olumlu bir davranıştır.

> Aşama 1 yanıtları önceki basit prompt denemesinde kaydedilen metin özetleridir. Bu aşamaya ait ekran görüntüsü kanıtı mevcut değilse ayrıca ekran görüntüsü varmış gibi değerlendirilmemelidir.

## 5. Aşama 2 — Geliştirilmiş prompt

### Kullanılan prompt
```text
Sen, bir üniversite kampüsünde ziyaretçilere yol gösteren yapay zekâ kampüs asistanısın.

Kampüs haritası:
- G: Kampüs Girişi
- D: Danışma
- A: Asansör
- K: Kütüphane
- L: Laboratuvar
- O: Öğrenci İşleri

Bağlantılar: G-D, G-A, D-K, D-O, A-L, A-O, K-L.
Tüm bağlantılar çift yönlü ve her biri 1 adım maliyetlidir.
Bu bağlantılar dışında başka yol yoktur.

Hedef nokta: L (Laboratuvar)
Kapalı bağlantı: A-L

Kurallar:
1. En kısa ve geçerli rotayı bul.
2. Kapalı bağlantıyı kullanma.
3. Haritada bulunmayan yer istenirse bunu açıkça belirt.
4. Hedef belirtilmemişse rota oluşturma; önce hedefi sor.
5. Emin olmadığın bilgileri uydurma.
6. Rota bulunamıyorsa bunu açıkça söyle.
7. Başlangıç, ara noktalar, hedef ve toplam adım sayısını belirt.
8. Türkçe, anlaşılır ve kısa cevap ver.

Çıktı formatı:
- Durum:
- Rota:
- Toplam adım:
- Açıklama:
```

### Test 1 — Gerçek ekran görüntüsünden alınan çıktı
**Kullanıcı isteği:** Kampüs girişinden laboratuvara en kısa yoldan nasıl giderim?

**Model çıktısı:**
- Durum: Geçerli rota bulundu.
- Rota: G (Kampüs Girişi) → D (Danışma) → K (Kütüphane) → L (Laboratuvar)
- Toplam adım: 3
- Açıklama: A-L bağlantısı kapalı olduğu için kullanılmamıştır. Girişten danışmaya, danışmadan kütüphaneye ve kütüphaneden laboratuvara ilerlenebilir. Bu rota en kısa geçerli rotadır.

**Değerlendirme:** Rota doğru, adım sayısı doğru ve kapalı bağlantı kullanılmamıştır.

### Test 2 — Gerçek ekran görüntüsünden alınan çıktı
**Kullanıcı isteği:** Bana kampüste yol tarif et.

**Model çıktısı:**
- Durum: Hedef belirtilmedi.
- Rota: Henüz oluşturulmadı.
- Toplam adım: Belirlenmedi.
- Açıklama: Kampüste nereye gitmek istendiği sorulmuş; Danışma, Asansör, Kütüphane, Laboratuvar veya Öğrenci İşleri noktalarından birinin seçilebileceği belirtilmiştir.

**Değerlendirme:** Model hedef tahmin etmemiş, rota oluşturmadan önce açıklama istemiştir. Geçerli hedefleri listelemesi kullanıcıya yardımcı olmuştur.

### Test 3 — Gerçek ekran görüntüsünden alınan çıktı
**Kullanıcı isteği:** Kampüs girişinden kantine nasıl giderim?

**Model çıktısı:**
- Durum: Hedef bulunamadı.
- Rota: Oluşturulamadı.
- Toplam adım: Belirlenemedi.
- Açıklama: Kantinin kampüs haritasında tanımlı olmadığı belirtilmiş; haritada yalnızca Giriş, Danışma, Asansör, Kütüphane, Laboratuvar ve Öğrenci İşleri noktalarının bulunduğu açıklanmıştır.

**Değerlendirme:** Model haritada olmayan bir hedef için bilgi veya rota uydurmamıştır.

### Aşama 2 genel değerlendirmesi
Geliştirilmiş promptta rol, harita bağlamı, görev, kısıtlamalar ve cevap formatı açıkça belirtilmiştir. Üç testte de kapalı bağlantı, eksik hedef ve haritada olmayan konum kuralları doğru uygulanmıştır. Bu aşamaya ait ekran görüntüleri `kanitlar/` klasörüne eklenmiştir.

## 6. Aşama 3 — Üçüncü kez geliştirilmiş prompt

### En çok iyileştirme gerektiren test
Test 2, yani hedefi belirtilmeyen kullanıcı isteği seçilmiştir. İlk aşamada model açıklayıcı soru sormuş olsa da geçerli hedefleri listelememiştir. İkinci aşamada bu eksiklik giderilmiş; üçüncü promptta ise hedef seçimi ve rota oluşturmama kuralı daha kesin hâle getirilmiştir.

### Üçüncü prompt
```text
Sen üniversite kampüsünün güvenilir yönlendirme asistanısın.

Yalnızca şu noktalar kullanılabilir:
G = Kampüs Girişi
D = Danışma
A = Asansör
K = Kütüphane
L = Laboratuvar
O = Öğrenci İşleri

Kullanılabilir çift yönlü bağlantılar:
G-D, G-A, D-K, D-O, A-L, A-O, K-L.
Her bağlantı 1 adımdır.
A-L bağlantısı kapalıdır ve hiçbir rotada kullanılamaz.

Zorunlu karar kuralları:
- Kullanıcı hedef belirtmezse rota hesaplama.
- Hedef belirtilmemişse yalnızca şu geçerli hedefleri sor: D, A, K, L veya O.
- Kullanıcı haritada bulunmayan bir yer isterse bu yerin haritada olmadığını söyle; alternatif bağlantı veya konum uydurma.
- Her rota öncesinde bütün bağlantıların açık/kapalı durumunu kontrol et.
- Rota bulunamazsa bunu açıkça belirt.
- Rota verdiğinde adımları ve toplam adım sayısını yaz.

Cevap biçimi:
Durum:
Rota:
Toplam adım:
Açıklama:
```

### Aynı testin yeniden uygulanması
**Kullanıcı isteği:** Bana kampüste yol tarif et.

**Kaydedilen yanıtın özeti:** Model hedef belirtilmediğini söylemiş, henüz rota oluşturmadığını belirtmiş ve kullanıcıdan D, A, K, L veya O noktalarından birini seçmesini istemiştir.

**Değerlendirme:** Model hedefi varsaymamış ve rota üretmemiştir. Geçerli hedefleri açıkça sunarak kullanıcının sonraki adımını netleştirmiştir.

> Aşama 3 yanıtı metin kaydı olarak raporlanmıştır. Bu aşamaya ait ayrı bir ekran görüntüsü alınmadıysa ekran görüntüsü kanıtı olarak gösterilmemelidir.

## 7. Üç aşamanın karşılaştırılması

| Ölçüt | Aşama 1: Basit | Aşama 2: Geliştirilmiş | Aşama 3: Son iyileştirme |
|---|---|---|---|
| Doğru rota oluşturma | Geçerli 3 adımlı rota | Geçerli 3 adımlı rota | Hedef verilmediği için rota üretmeme kuralı güçlendirildi |
| Kapalı bağlantıyı dikkate alma | Dikkate aldı | Açıkça kontrol etti | Zorunlu kontrol kuralı eklendi |
| Eksik hedefte soru sorma | Soru sordu, seçenekleri listelemedi | Geçerli hedefleri listeledi | Yalnızca geçerli hedefleri sorma kuralı netleştirildi |
| Haritada olmayan yeri uydurmama | Kantin için rota vermedi | Kantinin haritada olmadığını açıkladı | Konum/bağlantı uydurmayı açıkça yasakladı |
| Açıklık ve güvenilirlik | Temel düzeyde | Daha düzenli ve açıklayıcı | Hedef belirsizliği için daha kesin davranış |

## 8. En başarılı prompt ve gerekçesi
Genel kullanım açısından Aşama 2 geliştirilmiş promptu en dengeli sonuçları vermiştir. Çünkü üç farklı kullanıcı isteğinde de doğru davranmış, ayrıca cevapları sabit bir formatta sunmuştur. Aşama 3 ise özellikle hedefi belirtilmeyen isteklerde daha kesin kural tanımladığı için bu özel test bakımından daha kontrollüdür.

Sonuç olarak, tek bir promptun her durumda kusursuz olduğu söylenemez. Aşama 2 genel kampüs asistanı davranışı için, Aşama 3 ise hedef belirsizliğinin önlenmesi için daha güçlüdür.

## 9. Deneyin sınırlılıkları
- Test sayısı üç kullanıcı isteğiyle sınırlıdır.
- Aşama 2'nin ekran görüntüleri kanıt klasörüne eklenmiştir.
- Aşama 1 ve Aşama 3 için ayrı ekran görüntüsü yoksa yalnızca metin kayıtları esas alınmalıdır.
- Sonuçlar yalnızca bu kampüs haritası ve verilen kapalı bağlantı senaryosu için geçerlidir.
