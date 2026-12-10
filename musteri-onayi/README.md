# Müşteri onayı ve revizyon takibi (ücretsiz örnek)

**Kimin için:** Tasarımcı, sosyal medya yöneticisi, web'ci, yazılımcı: müşteriye iş teslim edip "onaylıyor musunuz?"
diye WhatsApp'ta peşinden koşan her freelancer.

**Ne işe yarar:** İşi bir forma girersin: müşteri adı, e-postası, iş ("Logo, 2. tur") ve dosyanın bağlantısı. Müşteriye
düğmeli bir e-posta gider. Müşteri açılan sayfada **Onaylıyorum** ya da **Değişiklik istiyorum** der; istiyorsa notunu
yazar. Cevap Google Sheets'e tarihiyle yazılır, sana Telegram'dan anında haber gelir:

> ✏️ Ayşe Hanım · Logo, 2. tur: Revizyon istendi
> Not: Yazı biraz daha kalın olsun.

Kazancın iki tane:
1. **Kendi işinde:** "Ben onay vermedim" tartışması biter. Kim neyi, ne zaman onayladı tabloda yazar. Revizyon turlarını
   sayarsın; anlaştığın tur sayısı dolunca ek ücret konuşmak kolaylaşır.
2. **Yeni hizmet:** Bunu kurmayı öğrendiğinde aynı şeyi müşterine de satabilirsin. Ajanslar, matbaalar, mimarlar her
   gün onay bekler.

**Güvenlik:** Her işe tahmin edilemeyen bir bağlantı üretilir. Sayfayı açmak hiçbir şeyi değiştirmez. Bazı e-posta
programları bağlantıları kendiliğinden açar, bu yüzden karar yalnızca düğmeye basılınca kaydedilir. Bir iş için ikinci
cevap kabul edilmez; müşteri fikrini değiştirirse sana yazar. Sayfadaki metinler kaçışlanır, `javascript:` bağlantısı
gösterilmez.

**Gerekenler:** n8n (müşteri sayfayı açabilsin diye internetten erişilebilir olmalı: n8n bulut ya da yayında bir
sunucu), Gmail, Google Sheets, Telegram botu.

**Düğümler:** Üç parça.
- *Gönderme:* Form Trigger (Onaya gönder) → Code (Kaydı hazırla: bağlantı ve e-posta) → Sheets (Tabloya ekle) → Gmail
  (Müşteriye e-posta).
- *Sayfa:* Webhook GET `/onay` (Onay sayfası açıldı) → Sheets (Kaydı bul) → Code (Sayfayı yaz) → Respond to Webhook.
- *Karar:* Webhook POST `/onay-karar` (Karar geldi) → Sheets (Kaydı bul) → Code (Kararı kontrol et) → IF (Geçerli mi?)
  → Sheets (Tabloyu güncelle) → Telegram (Bana haber ver) → Respond (Teşekkür); geçersizse Respond (Geçersiz).

**Kurulum:**
1. Dosyayı içe aktar (Workflows → ⋯ → Import from File).
2. Sheets'te yeni tablo, sayfa adı `Onaylar`. İlk satır: Token, Gönderildi, Müşteri, E-posta, İş, Bağlantı, Durum, Not,
   Cevap tarihi.
3. Dört Sheets düğümüne credential ve tablo ID'si; Gmail ve Telegram credential'ları; Telegram'da chat ID.
4. Akışı kaydet ve **aktif et**. "Onay sayfası açıldı" ve "Karar geldi" düğümlerini açıp Production URL'leri kopyala.
5. "Kaydı hazırla"da `ONAY_SAYFASI` ve adını yaz; "Sayfayı yaz"da `KARAR_URL` yaz. Kaydet.
6. Formun Production URL'ini aç, müşteri e-postası olarak kendi adresini yazıp bir deneme gönder. E-postadaki düğmeye
   bas, "Değişiklik istiyorum" de: tabloda Durum "Revizyon istendi" olmalı ve Telegram'a mesaj gelmeli.

**Sık yapılan hatalar:**
- Test URL'ini kullanmak: test URL'i yalnızca editörde "dinlerken" çalışır. Müşteriye Production URL gider.
- Adresleri yazmadan aktif etmek: e-postadaki düğme `BURAYA_ONAY_SAYFASI_URL`'e gider.
- Başlıkları farklı yazmak: Sheets düğümleri sütunu başlık adıyla bulur; "Token" sütunu şart.
- n8n'i yalnızca kendi bilgisayarında çalıştırmak: müşteri sayfayı açamaz. Bulut ya da yayında bir sunucu gerekir.

**Kontrol:** `Onaylar` sayfası hazır · iki Production URL yazıldı · kendine gönderdiğin denemede e-posta geldi ·
"Değişiklik istiyorum" tabloya ve Telegram'a düştü · aynı bağlantıdan ikinci cevap "kaydedilmedi" dedi.
