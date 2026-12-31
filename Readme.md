# Akıllı Kampüs Rehberi — YZP105

## Proje hakkında
Bu çalışma, verilen kampüs haritasında en kısa rotanın bulunmasını, örnek bir tabela sınıflandırma modelinin sonuçlarının değerlendirilmesini ve farklı promptların davranışlarının karşılaştırılmasını kapsar.

Çalışma bireysel olarak hazırlanmıştır. Bu depoda program kodu veya eğitilmiş bir model bulunması amaçlanmamıştır; görevler verilen senaryolar ve deney sonuçları üzerinden raporlanmıştır.

## Öğrenci / senaryo bilgileri
- Ders: YZP105
- Çalışma türü: Bireysel
- Öğrenci grubu: Tek
- Hedef nokta: Laboratuvar (L)
- Kapalı bağlantı: A–L
- Kullanılan yapay zekâ aracı: ChatGPT

> Not: Hedef ve kapalı bağlantı, depodaki mevcut senaryo bilgisine göre yazılmıştır. Öğretim elemanının öğrenci numarasının son hanesine göre farklı bir senaryo ataması varsa bu iki bilgi ve ilgili hesaplamalar teslimden önce güncellenmelidir.

## Kampüs noktaları ve bağlantıları
Noktalar: G (Kampüs Girişi), D (Danışma), A (Asansör), K (Kütüphane), L (Laboratuvar), O (Öğrenci İşleri).

Çift yönlü bağlantılar: G–D, G–A, D–K, D–O, A–L, A–O, K–L. Her bağlantının maliyeti 1'dir. Listede olmayan bağlantılar mevcut kabul edilmez.

## Görevler
1. **Rota planlama:** Kampüs grafı, açık/kapalı bağlantı senaryosu, BFS–DFS karşılaştırması ve IF–THEN kuralları.
2. **Model analizi:** Altı sınıflandırma örneğinin doğruluk, Accuracy, L sınıfı Precision ve güven skoru eşiği bakımından değerlendirilmesi.
3. **Prompt deneyleri:** Basit, geliştirilmiş ve üçüncü kez iyileştirilmiş promptların aynı test ölçütleriyle karşılaştırılması.
4. **Bireysel değerlendirme:** Makine öğrenmesi, CNN, transfer learning, ELIZA, güvenilirlik, gizlilik ve insan denetimi soruları.

## Depo dosyaları
| Dosya | İçerik |
|---|---|
| `rota_ve_kurallar.md` | Görev 1 — graf, en kısa yollar, BFS/DFS ve karar kuralları |
| `model_analizi.md` | Görev 2 — sınıflandırma sonuçları ve metrikler |
| `prompt_deneyleri.md` | Görev 3 — üç aşamalı prompt deneyleri |
| `bireysel_degerlendirme.md` | Görev 4 — sekiz değerlendirme sorusu |
| `kanitlar/README.md` | Deney ekran görüntülerinin açıklaması |

## Önemli doğruluk notu
Prompt deneylerinde yalnızca gerçekten elde edilmiş yanıtlar deney çıktısı olarak değerlendirilmelidir. Aşama 2 için yeni sohbetten alınan ekran görüntüleri `kanitlar/` klasörüne eklenmiştir. Aşama 1 ve Aşama 3 için ekran görüntüsü bulunmuyorsa bunlar ekran görüntüsü kanıtı olarak sunulmamalıdır.

## Teslim öncesi kontrol
- [ ] Depo adı `YZP105-Akilli-Kampus-Rehberi` olarak korunmuştur.
- [ ] Dört ana Markdown dosyası doğru adlarla depoda bulunmaktadır.
- [ ] Aşama 2 ekran görüntüleri `kanitlar/` klasöründedir.
- [ ] Öğrenci numarasına göre hedef/kapalı bağlantı senaryosu doğrulanmıştır.
- [ ] GitHub deposu öğretim elemanının erişimine açıktır.
- [ ] GitHub depo bağlantısı Classroom üzerinden gönderilmiştir.
