# Görev 4 — Bireysel Değerlendirme

## 1. Tabela tanıma işlemi için hangi makine öğrenmesi türü kullanılabilir?
Tabela tanıma işlemi için **gözetimli öğrenme (supervised learning)** kullanılabilir. Çünkü model, önceden doğru sınıf etiketi verilmiş tabela fotoğraflarıyla eğitilir. Örneğin fotoğraflar “Kütüphane”, “Laboratuvar” veya “Öğrenci İşleri” olarak etiketlenir. Model daha sonra yeni bir görüntü geldiğinde bu görüntünün hangi sınıfa ait olduğunu tahmin eder.

## 2. CNN ve aktarımlı öğrenme bu sistemde nasıl kullanılabilir?
**CNN (Evrişimsel Sinir Ağı)** görüntülerdeki kenar, şekil, desen ve görsel özellikleri öğrenebilir. Bu nedenle kampüs tabelalarını tanıma görevinde kullanılabilir.

**Aktarımlı öğrenme (transfer learning)**, daha önce büyük bir görüntü veri kümesinde eğitilmiş bir modelin kampüs tabelalarına uyarlanmasıdır. Modelin son katmanları kampüs tabelalarının sınıflarına göre yeniden eğitilebilir. Böylece sıfırdan model eğitmeye göre daha az etiketli görüntüyle başlangıç yapmak mümkün olabilir. Yine de performans, kullanılan görüntülerin kalitesine ve çeşitliliğine bağlıdır.

## 3. 1966 yılında geliştirilen ELIZA ile günümüzdeki büyük dil modelleri arasındaki temel fark nedir?
ELIZA, belirli kelimeleri ve dil kalıplarını tanıyıp önceden tanımlanmış kurallara göre cevap veren erken dönem bir sohbet programıdır. Günümüzdeki büyük dil modelleri ise çok büyük metin veri kümelerinden dil örüntülerini öğrenir ve konuşmanın bağlamına göre yeni yanıtlar oluşturabilir.

Kampüs örneğinde ELIZA benzeri bir sistem belirli soru kalıplarına göre cevap verebilir. Büyük dil modeli ise aynı isteğin farklı kelimelerle ifade edilmesini daha esnek biçimde ele alabilir. Bununla birlikte büyük dil modelleri de yanlış veya uydurma bilgi üretebildiği için harita ve rota gibi kesin bilgiler doğrulanmış verilerle kontrol edilmelidir.

## 4. Kampüs rehberinde hangi durumlarda kural tabanlı sistemler tercih edilebilir?
Kesin kuralların bulunduğu işlemlerde kural tabanlı sistemler tercih edilebilir. Örneğin:
- Bir bağlantı kapalıysa rota hesabında kullanılmaması,
- Hedef belirtilmemişse kullanıcıdan hedefin sorulması,
- Haritada olmayan bir konum için rota oluşturulmaması,
- Rota bulunamadığında bunun açıkça bildirilmesi.

Bu işlemlerde kararların tutarlı ve denetlenebilir olması önemlidir. Görüntüden tabela tanıma gibi örüntü öğrenilmesi gereken işlerde ise makine öğrenmesi modelleri kullanılabilir.

## 5. Yapay zekânın yanlış yönlendirme yapması nasıl önlenebilir?
- Rota hesaplamasında yalnızca doğrulanmış kampüs haritası kullanılmalıdır.
- Kapalı veya geçici olarak kullanılamayan bağlantılar güncel tutulmalıdır.
- Modelin önerdiği rota, graf üzerindeki bağlantılarla tekrar kontrol edilmelidir.
- Kullanıcı hedef belirtmediyse sistem tahmin yürütmek yerine soru sormalıdır.
- Haritada bulunmayan yerler için bilgi uydurulmamalıdır.
- Düşük güvenli tabela tahminleri insan kontrolüne gönderilmelidir.
- Sistem farklı ışık, açı ve görüntü koşullarında düzenli olarak test edilmelidir.

## 6. Kullanıcıların kişisel verilerini korumak için hangi önlemler alınmalıdır?
Kullanıcıdan yalnızca hizmet için gerekli bilgiler alınmalıdır. Konum ve sorgu kayıtları gereğinden uzun süre saklanmamalı; saklanmaları gerekiyorsa güvenli biçimde korunmalıdır. Verilere yalnızca yetkili kişiler erişebilmeli, kullanıcıya hangi verilerin hangi amaçla işlendiği açıklanmalıdır. Mümkün olan durumlarda veriler anonimleştirilmeli ve izinsiz üçüncü taraf paylaşımı yapılmamalıdır.

## 7. Gerçekleştirilen deneylerde karşılaşılan en önemli hata nedir?
Bana göre en önemli bulgu, modelin yüksek güven skoruyla yanlış tahmin yapabilmesidir. Görev 2'deki 2. örnekte gerçek sınıf Laboratuvar (L) olmasına rağmen model Kütüphane (K) tahminini %84 güvenle vermiştir. Bu sonuç, yalnızca güven skoruna bakarak otomatik karar vermenin riskli olabileceğini göstermiştir.

Prompt deneylerinde ise hedef belirtilmeyen istekte sistemin geçerli hedef seçeneklerini kullanıcıya sunmasının önemli olduğunu gözlemledim. Böylece kullanıcı yanlış yönlendirilmeden isteğini netleştirebilir.

## 8. Sistem hangi durumlarda insan kontrolüne ihtiyaç duyar?
- Tabela tanıma güven skoru belirlenen eşikten düşük olduğunda,
- Güven skoru yüksek olsa bile kritik bir karar söz konusu olduğunda veya modelin hatalı olabileceğine dair işaret bulunduğunda,
- Görüntü bulanık, karanlık veya tabelanın bir kısmı kapalı olduğunda,
- Haritada bulunmayan bir yer istendiğinde,
- Bağlantıların güncel durumu doğrulanamadığında,
- Sistem geçerli bir rota bulamadığında.

İnsan kontrolü, özellikle ziyaretçinin yanlış yönlendirilmesinin sorun yaratabileceği durumlarda önemlidir. Yapay zekâ asistanı yardımcı olmalı; doğrulanamayan durumlarda danışma personeline yönlendirme yapmalıdır.

## Genel kişisel değerlendirme
Bu çalışma bana rota bulma, sınıflandırma sonuçlarını sayısal olarak değerlendirme ve promptların model davranışını nasıl etkilediğini inceleme fırsatı verdi. En önemli çıkarımım, yapay zekânın yalnızca akıcı cevap vermesinin yeterli olmadığıdır. Verilen bilginin haritayla uyumlu olması, belirsizlikte soru sorması ve gerektiğinde insan denetimine başvurması gerekir.
