# Akıllı Kampüs Rehberi — YZP105

## Proje hakkında
Bu çalışma, bir üniversite kampüsünde ziyaretçilere yol gösteren, yön tabelalarını tanıyan ve kullanıcıların sorularını yanıtlayan yapay zekâ asistanının karar verme süreçlerini incelemek amacıyla hazırlanmıştır. Görevler kapsamında en kısa rota planlaması, tabela sınıflandırma modelinin performans analizi, farklı promptların karşılaştırılması ve sistem güvenilirliğine ilişkin değerlendirmeler yer almaktadır.

Çalışma bireysel olarak hazırlanmıştır. Yönerge gereği bu depoda kod yazma, model eğitme veya arayüz geliştirme zorunluluğu bulunmamaktadır; tüm bulgular verilen senaryolar ve deney sonuçları üzerinden raporlanmıştır.

## Öğrenci ve senaryo bilgileri
- **Ders:** YZP105
- **Çalışma türü:** Bireysel
- **Öğrenci grubu:** Tek (Hedef: Laboratuvar `L`, Kapalı bağlantı: `A–L`)
- **Kullanılan yapay zekâ aracı:** ChatGPT

## Kampüs noktaları ve bağlantıları
- **Noktalar:** `G` (Giriş), `D` (Danışma), `A` (Asansör), `K` (Kütüphane), `L` (Laboratuvar), `O` (Öğrenci İşleri)
- **Çift yönlü bağlantılar (maliyet = 1 adım):** `G–D`, `G–A`, `D–K`, `D–O`, `A–L`, `A–O`, `K–L`
- Listede bulunmayan bağlantılar mevcut değildir.

## Depo yapısı
- `README.md` — Çalışmanın amacı, öğrenci grubu (tek/çift) ve kullanılan yapay zekâ aracı.
- `rota_ve_kurallar.md` — Görev 1: En kısa rotalar, adım sayıları, BFS/DFS karşılaştırması ve `IF–THEN` karar kuralları.
- `model_analizi.md` — Görev 2: Doğru/yanlış tahminler, Accuracy, `L` sınıfı Precision, `%80` ve üzeri eşik analizi ve yüksek güvenli yanlış tahmin değerlendirmesi.
- `prompt_deneyleri.md` — Görev 3: Basit, geliştirilmiş ve üçüncü kez iyileştirilmiş promptlar, test çıktıları ve ölçüt bazlı karşılaştırmalar.
- `bireysel_degerlendirme.md` — Görev 4: Sekiz değerlendirme sorusunun yanıtları ve genel kişisel değerlendirme.
- `kanitlar/` — İsteğe bağlı ekran görüntüleri (mevcut kayıtlara göre Aşama 2 ekran görüntüleri bu klasördedir).

## Kayıt ve teslim notları
- Yapay zekâdan alınan gerçek çıktılar değiştirilmeden kaydedilmeli; kişisel yorum ve değerlendirmeler ayrıca belirtilmelidir.
- Ekran görüntüsü bulunmayan aşamalar için ekran görüntüsü varmış gibi kayıt düşülmemelidir.
- Depo adı `YZP105-Akilli-Kampus-Rehberi` olmalı, erişime açık tutulmalı ve bağlantısı Google Classroom üzerinden teslim edilmelidir.
