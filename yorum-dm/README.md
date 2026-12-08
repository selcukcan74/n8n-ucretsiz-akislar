# Instagram yorumunda kelime → otomatik DM (ücretsiz örnek)

**Ne işe yarar:** Instagram gönderine biri belirlediğin kelimeyi (ör. REHBER) yorum olarak yazınca ona otomatik DM
gönderir (yoruma özel cevap, "private reply") ve yorumun altına "DM kutunu kontrol et" diye cevap yazar. "Yorumlara
kelime yaz, DM'den göndereyim" videolarının arkasındaki sistem budur; bu hesabın kullandığı yöntemin sade hâli.
Büyük/küçük harf ve Türkçe karakter farkı önemsizdir (rehber = REHBER), kendi cevapların tetiklemez.

**Gerekenler:** Instagram profesyonel (işletme veya içerik üreticisi) hesap, Meta geliştirici hesabında bir uygulama
(Instagram API, Instagram Login ile), `instagram_business_manage_comments` ve `instagram_business_manage_messages`
izinleri, uzun süreli erişim anahtarı, dışarıdan erişilebilen bir n8n adresi (bulut n8n ya da HTTPS'li kendi sunucun).

**Düğümler:** iki Webhook aynı yolda: GET (Meta doğrulama) → Respond to Webhook (hub.challenge döner); POST (Yorum
geldi) → Code (Kelimeyi bul) → HTTP Request (DM gönder: `POST graph.instagram.com/<hesap>/messages`, alıcı
`comment_id`) → HTTP Request (Yoruma cevap yaz: `POST /<yorum>/replies`).

**Kurulum:**
1. Dosyayı içe aktar.
2. "Challenge döndür" düğümünde `BURAYA_DOGRULAMA_KELIMESI` yerine kendi belirlediğin gizli bir kelime yaz.
3. "Kelimeyi bul" düğümünde KELIMELER listesine kelime → mesaj çiftlerini yaz (birden fazla olabilir).
4. Header Auth credential'ı oluştur: ad `Authorization`, değer `Bearer <erişim anahtarın>`; iki HTTP düğümüne bağla.
5. Akışı aktifleştir, Production URL'i kopyala.
6. Meta uygulamasında Webhooks: Callback URL = Production URL, Verify Token = 2. adımdaki kelime, `comments` alanına abone ol.
7. Başka bir hesaptan gönderine kelimeyi yaz; DM ve yorum cevabı gelmeli.

**Sık yapılan hatalar:**
- Test URL'ini Meta'ya vermek: Test URL yalnızca editör açıkken dinler; Production URL ver ve akışı aktif et.
- Uygulama geliştirme modundayken başka hesaplarla denemek: geliştirme modunda yalnızca uygulamaya eklenmiş test
  kullanıcıları için olay gelir.
- Aynı yoruma ikinci kez özel cevap göndermeye çalışmak: Instagram bir yoruma tek özel cevap izin verir ve yalnızca
  yorumdan sonraki 7 gün içinde.
- Kendi cevabını tekrar işlemek: akış yorumu yazan kendi hesabınsa atlar.

**Kontrol:** doğrulama kelimesi aynı · Production URL Meta'da kayıtlı · comments aboneliği açık · iki HTTP düğümünde
credential · ikinci hesaptan test başarılı.
