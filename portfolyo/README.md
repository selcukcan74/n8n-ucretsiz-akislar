# Workflow'larından canlı portfolyo sayfası (ücretsiz örnek)

**Ne işe yarar:** Müşteri adayı "daha önce ne yaptın, bir örnek görebilir miyim?" diye sorduğunda gönderecek bir şeyin
olmaması, otomasyon işinde en çok kaybettiren anlardan biri. Ekran görüntüsü atmak dağınık durur, workflow dosyası
göndermek hem anlaşılmaz hem de müşteri bilgisi sızdırabilir. Bu akış n8n'deki workflow'larından tek bağlantılık, düzenli
bir portfolyo sayfası üretir: her otomasyonun adı, ne işe yaradığı, neyle başladığı, kaç adım olduğu, canlıda çalışıp
çalışmadığı ve kullandığı araçlar (Google Sheets, Telegram, HubSpot, OpenAI…).

Sayfa her açıldığında n8n'den güncel hâli okunur: yeni bir otomasyon kurup etiketlediğin an portfolyonda görünür.
Hangi akışın görüneceğine sen karar verirsin; yalnızca `portfolyo` etiketli olanlar sayfaya girer.

**Ne GÖRÜNMEZ:** credential'lar, API anahtarları, workflow ID'leri, webhook adresleri, düğüm ayarları, müşteri verisi ve
etiketlenmemiş akışlar. Sayfaya yalnızca ad, senin yazdığın açıklama, tetikleyici türü, adım sayısı ve araç adları çıkar.

**Gerekenler:** n8n (bulut ya da kendi sunucun) ve n8n API anahtarı (Settings → n8n API → Create API key).

**Düğümler:** Webhook (Sayfa açıldı, GET) → n8n (Workflow'ları al) → Code (Sayfayı yaz: etiket filtresi, araç adları,
HTML) → Respond to Webhook (Sayfayı göster).

**Kurulum:**
1. Dosyayı içe aktar (Workflows → ⋯ → Import from File).
2. n8n'de Settings → n8n API'den bir API anahtarı oluştur, "Workflow'ları al" düğümüne n8n API credential'ı olarak bağla.
3. "Sayfayı yaz" düğümünde en üstteki üç satırı doldur: adın, unvanın (ör. "Klinikler için randevu ve mesaj
   otomasyonları") ve iletişim bilgin.
4. Portfolyoda görünmesini istediğin her workflow'u aç, sağ üstten `portfolyo` etiketini ekle.
5. Her birine bir Sticky Note koy ve `Portfolyo:` ile başlayan tek cümlelik açıklama yaz. Ör: "Portfolyo: Ertesi günün
   randevularını tablodan okuyup müşteriye hatırlatma gönderir." Açıklamayı müşterinin diliyle yaz: ne kazandırıyor?
6. Akışı aktif et. Webhook düğümündeki Production URL senin portfolyo adresin; tarayıcıda açıp kontrol et, sonra
   müşteriye gönder.

**İyi bir portfolyo için:** 3-6 akış yeter; hepsini değil, en anlaşılır olanları etiketle. Akış adlarını teknik değil iş
diliyle koy ("Webhook → Sheets v2" değil, "Form gelen müşteri adayını tabloya yazar"). Müşteri için kurduğun bir akışı
gösterirken adında ve açıklamasında müşterinin adı geçmesin; sektörü söylemek yeter ("bir diş kliniği için").

**Sık yapılan hatalar:**
- Etiket adını farklı yazmak ("Portfolyo", "portfolio"): akış yalnızca küçük harfle `portfolyo` etiketini arar.
- Not `Portfolyo:` ile başlamazsa açıklama görünmez; kart yine çıkar ama yalnızca adla.
- n8n API credential'ı bağlamadan denemek: "Workflow'ları al" hata verir.
- Test URL'ini göndermek: test adresi yalnızca editör açıkken çalışır; müşteriye Production URL gider.
- Akış adına müşteri adı yazmak: sayfa adları olduğu gibi gösterir.

**Kontrol:** n8n API credential bağlı · adın ve iletişim bilgin yazıldı · en az 3 akış etiketli ve `Portfolyo:` notlu ·
akış aktif · Production URL tarayıcıda açıldı · etiketsiz bir akışın görünmediğini kontrol ettin.
