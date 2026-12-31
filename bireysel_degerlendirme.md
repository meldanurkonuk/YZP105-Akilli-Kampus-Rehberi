# Görev 4 — Bireysel Değerlendirme

## 1. Tabela tanıma işlemi için hangi makine öğrenmesi türü kullanılabilir?
Tabela tanıma işlemi için **gözetimli öğrenme (supervised learning)** kullanılabilir. Model, önceden doğru etiketlerle (“Giriş”, “Danışma”, “Asansör”, “Kütüphane”, “Laboratuvar”, “Öğrenci İşleri” vb.) işaretlenmiş tabela görselleriyle eğitilir ve yeni gelen görüntülerdeki sınıfı tahmin etmeyi öğrenir.

## 2. CNN ve aktarımlı öğrenme bu sistemde nasıl kullanılabilir?
**CNN (Evrişimsel Sinir Ağları)**, görüntülerdeki kenar, köşe, doku ve şekil gibi hiyerarşik görsel özellikleri çıkararak tabela sınıflandırmasında temel mimari olarak kullanılabilir. **Aktarımlı öğrenme (transfer learning)** ise büyük görüntü veri kümelerinde önceden eğitilmiş bir modelin temel görsel özellik çıkarıcılarını alıp son katmanlarını kampüs tabelalarına göre ince ayar (fine-tuning) ile eğitmek için kullanılır. Bu sayede az sayıda kampüs görseliyle daha hızlı ve kararlı bir başlangıç sağlanır; ancak sonuçlar yine veri kalitesine ve çeşitliliğine bağlıdır.

## 3. 1966 yılında geliştirilen ELIZA ile günümüzdeki büyük dil modelleri arasındaki temel fark nedir?
ELIZA, girdi metnindeki anahtar kelimeleri ve kalıpları eşleştirerek önceden yazılmış şablon/kural yanıtları üreten erken dönem bir sistemdir; bağlamı derinlemesine anlama veya yeni bilgi üretme yeteneği sınırlıdır. Günümüzdeki büyük dil modelleri (LLM) ise geniş metin korpuslarından istatistiksel dil ve bağlam örüntüleri öğrenerek esnek, bağlama duyarlı yanıtlar üretebilir. Kampüs rehberinde LLM farklı ifadeleri daha iyi anlasa da harita ve bağlantı durumu gibi kesin bilgilerde tek başına kaynağa bırakılmamalıdır.

## 4. Kampüs rehberinde hangi durumlarda kural tabanlı sistemler tercih edilebilir?
Deterministik, denetlenebilir ve hata payı düşük olması gereken kararlarda kural tabanlı sistemler tercih edilmelidir:
- Kapalı bağlantıların (`A–L`) rota hesabından çıkarılması,
- Hedef belirtilmediğinde rota üretmeden hedef sorulması,
- Haritada bulunmayan konum veya bağlantılar için rota oluşturulmaması,
- Geçerli rota bulunamadığında açık uyarı verilmesi.

## 5. Yapay zekânın yanlış yönlendirme yapması nasıl önlenebilir?
- Rota üretimi doğrulanan kampüs grafı ve güncel açık/kapalı bağlantı listesine bağlanmalıdır.
- Haritada yer almayan konum ve bağlantılar için uydurma/varsayım yapmayı engelleyen açık kısıtlamalar ve doğrulama adımları kullanılmalıdır.
- Hedef eksik veya belirsiz olduğunda sistem rota uydurmak yerine kullanıcıdan net hedef istemelidir.
- Düşük güvenli veya belirsiz tabela tahminleri insan kontrolüne yönlendirilmelidir.

## 6. Kullanıcıların kişisel verilerini korumak için hangi önlemler alınmalıdır?
- Yalnızca hizmet için zorunlu olan veriler toplanmalı (veri minimizasyonu).
- Konum, rota ve sorgu kayıtları gerektiğinde anonimleştirilmeli ve saklama süreleri sınırlandırılmalıdır.
- Verilere erişim yetkilendirme ile kısıtlanmalı, aktarım ve depolamada güvenlik önlemleri uygulanmalı ve kullanıcılar veri işleme amaçları konusunda açıkça bilgilendirilmelidir.

## 7. Gerçekleştirilen deneylerde karşılaşılan en önemli hata nedir?
Deneylerde öne çıkan en kritik durum, modelin **yüksek güven skoruyla (%84) yanlış tahmin (Örnek 2: gerçek `L`, tahmin `K`) yapabilmesidir**. Güven skoru yüksek göründüğünde yalnızca eşiğe güvenmek hatalı yönlendirmeye yol açabilir. Ayrıca ilk basit promptta hedef belirtilmediğinde geçerli hedef seçeneklerinin listelenmemesi, kullanıcı deneyimini zayıflatan bir diğer eksikliktir.

## 8. Sistem hangi durumlarda insan kontrolüne ihtiyaç duyar?
- Tabela tanıma güven skoru belirlenen eşik değerinin (`%80`) altında kaldığında,
- Güven skoru yüksek olsa bile kritik yönlendirme riski veya tutarsızlık şüphesi bulunduğunda,
- Görüntü bulanık, karanlık, yansımalı veya tabelanın bir kısmı kapalı olduğunda,
- Haritada olmayan bir yer istendiğinde, bağlantı durumu güncel doğrulanamadığında veya geçerli rota bulunamadığında.

## Genel kişisel değerlendirme
Bu çalışma, bir yapay zekâ asistanının yalnızca akıcı ve ikna edici cümleler kurmasının yeterli olmadığını göstermiştir. Güvenilir bir kampüs rehberi için doğrulanmış harita verisi, açık karar kuralları, sayısal model değerlendirmesi ve insan denetimi mekanizmaları birlikte çalışmalıdır.
