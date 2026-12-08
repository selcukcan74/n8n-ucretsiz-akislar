# Aday listesine kişisel ilk mesaj + tek tıkla WhatsApp (ücretsiz örnek)

**Ne işe yarar:** Müşteri adayı listen var ama "ne yazacağım?" diye kimseye yazamıyorsan bu akış o işi çözer. Google
Sheets'teki aday listesini okur, her işletmeye durumuna göre seçilmiş kısa ve kişisel bir ilk mesaj yazar. Cep telefonu
olan işletmeler için bir de WhatsApp bağlantısı üretir: bağlantıya tıklarsın, WhatsApp mesaj yazılmış hâlde açılır,
göndermek sana kalır. Mesajı sen gönderdiğin için spam olmaz, hesabın riske girmez.

"Google Maps → müşteri adayı listesi" akışıyla birlikte çalışır: o liste doldurur, bu yazar.

**Mesajlar nasıl seçilir:** Maps akışının yazdığı nota göre 4 şablon var:
- **Web sitesi yok:** yorum sayısıyla açar ("müşteriniz belli ki az değil"), müşterinin size telefon ve mesajla
  ulaştığını hatırlatır, en çok vakit alan işi sorar.
- **Yoğun işletme (100+ yorum):** yoğunluğun getirdiği yükü söyler (aynı sorular, randevu ayarlamak), "bu işleri şu
  an kim yapıyor?" diye sorar.
- **Puanı düşük:** memnun müşteriden otomatik yorum istemenin puanı nasıl yükselttiğini söyler, 2 dakikalık video
  teklif eder.
- **Diğerleri:** ne yaptığını tek cümleyle söyler, tekrar eden bir işi ücretsiz incelemeyi teklif eder.

**İyi bir ilk mesajın 5 kuralı** (şablonlar bunlara göre yazıldı, kendi şablonunu yazarken de uy):
1. İlk cümle onlarla ilgili: işletmenin adı ve gerçekten gördüğün bir şey (yorum sayısı, puan, web sitesinin olmaması).
2. Kendini değil, derdi anlat. "Ben otomasyon uzmanıyım" yerine "aynı soruları cevaplamak çok vakit alıyor".
3. Tek soru ile bitir; cevabı kolay olsun ("en çok vakit alan iş hangisi?"). Soru sohbeti başlatır, teklif kapatır.
4. İlk mesajda fiyat, bağlantı, PDF yok. Amaç satış değil, cevap almak.
5. Kısa tut: telefonda tek ekrana sığsın. 3 gün cevap gelmezse bir kez, daha kısa yaz; sonra bırak.

**Gerekenler:** n8n, Google Sheets ve "Google Maps → müşteri adayı listesi" akışının doldurduğu `Adaylar` sayfası
(başlıklarda Mesaj ve WhatsApp sütunları olmalı).

**Düğümler:** Manual Trigger (Mesajları hazırla) → Google Sheets (Adayları al) → Code (Mesajı yaz: şablonu seçer,
WhatsApp bağlantısını üretir, mesajı yazılmış satırları atlar) → Google Sheets (Tabloya yaz, ID'ye göre günceller).

**Kurulum:**
1. Dosyayı içe aktar (Workflows → ⋯ → Import from File).
2. İki Google Sheets düğümüne credential'ını bağla, aday tablosunun ID'sini yaz; sayfa adı `Adaylar`.
3. Tabloda "Mesaj" ve "WhatsApp" sütunları yoksa ekle.
4. "Mesajı yaz" düğümünde en üstteki iki satırı değiştir: adın ve ne yaptığın (tek cümle, müşterinin diliyle).
5. "Execute workflow" ile çalıştır. Mesajı boş olan her satıra mesaj yazılır, Durum "Mesaj hazır" olur.
6. Tabloda WhatsApp bağlantısına tıkla, mesajı oku, gerekirse bir kelimesini değiştir, gönder. Durum'u "Yazıldı" yap.

**Sık yapılan hatalar:**
- Mesajı okumadan göndermek: şablon iyi bir başlangıç, ama işletmeye bakıp tek bir kişisel kelime eklemek cevap
  oranını en çok artıran şey.
- Sabit hatta WhatsApp bağlantısı beklemek: bağlantı yalnızca 05 ile başlayan cep numaraları için üretilir; sabit hatlı
  işletmelere Instagram DM'den ya da telefonla ulaş.
- Mesajları toplu, otomatik göndermeye çalışmak: tanımadığın kişilere toplu WhatsApp mesajı numaranın kapanmasına yol
  açabilir. Bu akış bilerek yalnızca hazırlar, gönderen sensin.
- Aynı işletmeye iki kez yazmak: mesajı yazılmış satırlar atlanır; Mesaj hücresini silmediğin sürece tekrar yazılmaz.
- Başlık adını farklı yazmak ("Whatsapp"): Sheets düğümü sütunları birebir adla eşler.

**Kontrol:** Sheets credential bağlı · tablo ID ve `Adaylar` sayfası doğru · Mesaj ve WhatsApp sütunları var · adın ve
cümlen yazıldı · bir çalıştırmada mesajlar geldi · bir bağlantı WhatsApp'ta mesajla açıldı.
