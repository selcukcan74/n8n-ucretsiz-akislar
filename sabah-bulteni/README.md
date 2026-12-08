# Takip ettiğin sitelerden sabah bülteni → Telegram (ücretsiz örnek)

**Ne işe yarar:** Her sabah 08:00'de takip ettiğin blogların, haber sitelerinin ve YouTube kanallarının RSS akışlarını
okur, son 24 saatte çıkanları (en fazla 15) başlık + bağlantı olarak tek bir Telegram mesajında gönderir. On siteyi
tek tek gezmek yerine sabah tek mesaja bakarsın. Yeni bir şey yoksa mesaj gelmez.

**Gerekenler:** n8n, Telegram botu ve chat ID'n, takip etmek istediğin sitelerin RSS adresleri. YouTube kanalının RSS
adresi: `https://www.youtube.com/feeds/videos.xml?channel_id=KANAL_ID`.

**Düğümler:** Schedule Trigger (Her sabah 08:00) → Code (Kaynaklar: RSS adres listesi) → RSS Read (her adres için) →
Code (Son 24 saat: filtreler, mesajı yazar) → Telegram.

**Kurulum:**
1. Dosyayı içe aktar.
2. "Kaynaklar" düğümündeki listeye kendi RSS adreslerini yaz (her satır bir adres).
3. Telegram düğümüne bot credential'ını bağla, chat ID'ni yaz.
4. Elle çalıştır; son 24 saatte içerik varsa mesaj gelir. Sonra aktifleştir.

**Sık yapılan hatalar:**
- Bir RSS adresi bozuksa tüm akışın durması: "RSS oku" düğümü hata olunca devam edecek şekilde gelir; bozuk adres atlanır.
- Sunucu saat dilimini ayarlamamak: 08:00, n8n'in saat dilimine göredir (Settings → Timezone, ör. Europe/Istanbul).
- Çok fazla kaynak eklemek: mesaj 4000 karakterde kesilir, en fazla 15 başlık gider.
- Sayfa önizlemelerinin mesajı şişirmesi: önizleme kapalı gelir.

**Kontrol:** adresler doğru · Telegram bağlı · saat dilimi doğru · elle çalıştırmada mesaj geldi · akış aktif.
