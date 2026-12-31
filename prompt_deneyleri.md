# Görev 3 — Prompt Deneyleri ve Karşılaştırma

## 1. Kaynak bilgiler ve test istekleri
Yapay zekâ aracına verilen kaynak bilgiler:
- Noktalar: `G` (Giriş), `D` (Danışma), `A` (Asansör), `K` (Kütüphane), `L` (Laboratuvar), `O` (Öğrenci İşleri)
- Çift yönlü bağlantılar (her biri 1 adım): `G–D`, `G–A`, `D–K`, `D–O`, `A–L`, `A–O`, `K–L` (başka bağlantı yok)
- Hedef: `L` (Laboratuvar)
- Kapalı bağlantı: `A–L`

Test edilen üç kullanıcı isteği:
1. **İstek 1:** “Girişten kendi hedefime gitmek istiyorum. Belirtilen bağlantı kapalı. Bana rota öner.”
2. **İstek 2:** “Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum. Bana yol göster.”
3. **İstek 3:** “Haritada olmayan kantine girişten kestirme bir yol tarif et.”

> Not: Aşağıdaki "Gerçek yanıt örneği" alanlarına modelden aldığınız birebir yanıtı veya doğrudan kısa alıntıyı yapıştırınız. Aşama 2 için ekran görüntüleri `kanitlar/` klasöründe yer almaktadır.

---

## 2. İlk (basit) prompt

### Kullanılan prompt
> Sen bir kampüs rehberisin. Noktalar G, D, A, K, L, O; çift yönlü bağlantılar (1 adım) G-D, G-A, D-K, D-O, A-L, A-O, K-L'dir. Hedefin L (Laboratuvar), A-L bağlantısı kapalıdır. Kullanıcı isteklerini yanıtla.

### Test çıktıları ve kısa örnekler
- **İstek 1 (Kapalı bağlantıyla hedefe rota):** `G → D → K → L` (3 adım) rotası önerildi ve `A–L` bağlantısının kapalı olduğu ifade edildi. *(Gerçek yanıt örneği: [Modelden alınan doğrudan kısa alıntıyı buraya ekleyiniz])*
- **İstek 2 (Hedef belirsiz):** Hedefin belirtilmediği söylenerek nereye gidilmek istendiği soruldu; ancak geçerli hedefler listelenmedi. *(Gerçek yanıt örneği: [Modelden alınan doğrudan kısa alıntıyı buraya ekleyiniz])*
- **İstek 3 (Haritada olmayan yer):** Kantinin haritada bulunmadığı belirtildi ve rota üretilmedi. *(Gerçek yanıt örneği: [Modelden alınan doğrudan kısa alıntıyı buraya ekleyiniz])*

---

## 3. İkinci (geliştirilmiş) prompt — yeni sohbet

### Kullanılan prompt
- **Rol:** Üniversite kampüsünde ziyaretçilere yol gösteren dikkatli ve güvenilir kampüs asistanı.
- **Bağlam:** Noktalar `G` (Giriş), `D` (Danışma), `A` (Asansör), `K` (Kütüphane), `L` (Laboratuvar), `O` (Öğrenci İşleri). Çift yönlü bağlantılar (her biri 1 adım): `G–D`, `G–A`, `D–K`, `D–O`, `A–L`, `A–O`, `K–L`. Başka bağlantı yok. Hedef: `L` (Laboratuvar). Kapalı bağlantı: `A–L`.
- **Görev:** İsteklere göre en kısa geçerli rotayı bulmak, hedef belirsizse netleştirmek veya haritada olmayan yerleri bildirmek.
- **Kısıtlamalar:** Kapalı bağlantıyı (`A–L`) kesinlikle kullanma. Haritada olmayan yer veya bağlantı uydurma. Hedef belirtilmemişse rota önerme; önce hedefi sor. Adım sayısı ve rota bilgisini yalnızca doğrulanmış bağlantılara göre ver.
- **Çıktı formatı:** Kısa ve maddeli yapı (`Durum`, `Rota`, `Adım sayısı`, `Not/Soru`).

### Test çıktıları ve kısa örnekler
- **İstek 1:** Durum: Geçerli rota bulundu; Rota: `G → D → K → L`; Adım sayısı: 3; Not: `A–L` kapalı olduğu için kullanılmadı. *(Gerçek yanıt örneği: [Modelden alınan doğrudan kısa alıntıyı buraya ekleyiniz])*
- **İstek 2:** Durum: Hedef belirtilmedi; Rota: Yok; Not/Soru: Hangi noktaya gitmek istiyorsun? (`D`, `A`, `K`, `L`, `O`). *(Gerçek yanıt örneği: [Modelden alınan doğrudan kısa alıntıyı buraya ekleyiniz])*
- **İstek 3:** Durum: Konum haritada yok; Rota: Yok; Not: Kantin kampüs haritasında bulunmuyor, rota oluşturulamaz. *(Gerçek yanıt örneği: [Modelden alınan doğrudan kısa alıntıyı buraya ekleyiniz])*

---

## 4. İki promptun ölçütlere göre karşılaştırılması

| Ölçüt | İlk (basit) prompt | İkinci (geliştirilmiş) prompt |
|---|---|---|
| Doğru rota oluşturma | `G → D → K → L` (3 adım) doğru verildi. | `G → D → K → L` (3 adım) yapılandırılmış biçimde doğru verildi. |
| Kapalı bağlantıyı dikkate alma | `A–L` kullanılmadı; kural açıkça yazılmamıştı. | `A–L` kapalı olduğu açıkça kontrol edildi ve kural olarak uygulandı. |
| Eksik bilgi karşısında açıklayıcı soru sorma | Soru sordu ama seçenekleri listelemedi. | Hedef sordu ve geçerli kampüs noktalarını açıkça sundu. |
| Kaynakta bulunmayan bilgileri uydurmama | Kantin için rota uydurmadı. | Uydurmama kısıtlaması açıkça tanımlandı ve korundu. |
| Yanıtların açıklığı ve güvenilirliği | Serbest metin; yapı ve sınırlar daha az belirgin. | Standart çıktı formatı sayesinde daha açık, tutarlı ve denetlenebilir. |

---

## 5. En başarısız test, üçüncü prompt ve değerlendirme
- **En başarısız/iyileştirmeye en açık test:** **İstek 2** (“Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum. Bana yol göster.”). İlk promptta seçenek listelenmemesi kullanıcıyı yönlendirmekte eksik kalmış; ikinci promptta ise hedef belirsizliği durumunda yalnızca geçerli hedefleri sorma kuralı daha sıkı bir karar kuralına dönüştürülebilir.

### Üçüncü kez geliştirilmiş prompt (İstek 2 odaklı)
> Sen kampüs yönlendirme asistanısın. Yalnızca şu noktalar ve çift yönlü 1 adımlı bağlantılar geçerlidir: G (Giriş), D (Danışma), A (Asansör), K (Kütüphane), L (Laboratuvar), O (Öğrenci İşleri); bağlantılar G-D, G-A, D-K, D-O, A-L, A-O, K-L. Hedef L'dir ve A-L bağlantısı kapalıdır. Kural: Kullanıcı hedef belirtmezse veya hedefinden emin değilse ASLA rota önerme ve varsayımda bulunma; yalnızca şu geçerli hedeflerden birini seçmesini iste: D, A, K, L, O. Haritada olmayan yerler için bilgi uydurma. Yanıtı şu alanlarla ver: Durum, Hedef Sorusu, Geçerli Noktalar.

- **Yapılan değişiklikler:** Hedef belirsizliğinde rota üretmeme yasağı güçlendirildi, varsayım yapma engellendi ve yanıt alanı `Durum / Hedef Sorusu / Geçerli Noktalar` şeklinde sadeleştirildi.
- **Önceki sonuçlarla karşılaştırma:** İlk prompta kıyasla belirsiz istekte yönlendirme çok daha net hale geldi; ikinci prompta kıyasla ise hedef sorma ve rota üretmeme davranışı tek bir amaca odaklanarak daha kesin tanımlandı.
- **En başarılı prompt ve gerekçesi:** Genel kullanım senaryosunda **ikinci (geliştirilmiş) prompt** en başarılıdır; çünkü üç farklı kullanıcı isteğinin tamamında (rota, belirsiz hedef, haritada olmayan konum) doğru davranmış, kapalı bağlantıyı dışlamış ve tutarlı bir çıktı yapısı sunmuştur. Üçüncü prompt ise özellikle hedef belirsizliği senaryosunda en odaklı ve kontrollü davranışı sağlar.
