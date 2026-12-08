# Google Maps → müşteri adayı listesi (ücretsiz örnek)

**Ne işe yarar:** "Kime satacağım?" sorusunu 2 dakikada cevaplar. Bir forma "diş kliniği Kadıköy" gibi sektör + semt
yazarsın; akış Google Maps'teki işletmeleri bulur ve Google Sheets'e yazar: ad, telefon, web sitesi, puan, yorum sayısı,
adres, harita bağlantısı. Her satıra bir de not düşer:
- **Web sitesi yok** → dijitalde geride, ilk görüşmede konuşacak çok şey var.
- **Yoğun işletme (100+ yorum)** → mesaj, randevu, soru trafiği fazla; otomasyonun en çok işe yaradığı yer.
- **Puanı düşük** → yorum ve müşteri iletişimi derdi olabilir.

Otomasyon kurmayı biliyorsun ama müşteri bulamıyorsan sorun çoğu zaman beceri değil, liste. Kime yazacağını bilmeyen
kimseye yazmaz. Bu akış sana her gün dolu bir liste verir; aynı işletme ikinci kez eklenmez, var olan satır güncellenir.

**Gerekenler:** n8n (bulut ya da kendi sunucun), Google Cloud hesabı ve Places API (New) anahtarı (faturalandırma hesabı
ister; Google'ın aylık ücretsiz kotası küçük bir liste için yeter, güncel kotayı Google Maps Platform fiyat sayfasından
kontrol et), Google Sheets.

**Düğümler:** Form Trigger (Ne arıyorsun?) → HTTP Request (Maps'te ara, Places API Text Search) → Code (Adayları ayıkla:
kapalı işletmeleri atar, notu yazar) → Google Sheets (Tabloya yaz, ID'ye göre ekle ya da güncelle).

**Kurulum:**
1. Dosyayı içe aktar (Workflows → ⋯ → Import from File).
2. Google Cloud Console → yeni proje → "Places API (New)" etkinleştir → Credentials → API key oluştur. Anahtarı yalnızca
   Places API (New) ile sınırla.
3. n8n'de Header Auth credential oluştur: Name `X-Goog-Api-Key`, Value anahtarın. "Maps'te ara" düğümüne bağla.
4. Google Sheets'te yeni tablo aç, sayfanın adını `Adaylar` yap. İlk satıra başlıkları yaz: ID, İşletme, Telefon, Web,
   Puan, Yorum, Adres, Harita, Not, Arama, Durum, Mesaj, WhatsApp (son ikisini "İlk mesaj" akışı doldurur).
5. "Tabloya yaz" düğümüne Google Sheets credential'ını bağla, tablo ID'sini yaz (adres çubuğunda `/d/` ile `/edit`
   arasındaki kısım).
6. Akışı aktif et, Form Trigger'daki Production URL'i aç, "kuaför Beşiktaş" gibi bir arama yap. Bir aramada en fazla 20
   işletme gelir; daha fazlası için semti değiştir ("kuaför Ortaköy", "kuaför Levent").

**Listeyi nasıl kullanırsın:** Önce notu dolu satırlardan başla. Durum sütununu kendin doldur: Yazıldı → Cevap verdi →
Görüşme → Müşteri. Akış aynı işletmeyi tekrar bulursa yalnızca Maps bilgilerini günceller; Durum, Mesaj ve WhatsApp
sütunlarına dokunmaz. Günde 10 işletmeye kişisel mesaj, dolu bir listeyle 20 dakikalık iştir.

**Sık yapılan hatalar:**
- Eski "Places API"yi açmak: bu akış **Places API (New)** ister; adres `places.googleapis.com`.
- X-Goog-FieldMask başlığını silmek: Places API (New) alan listesi olmadan cevap vermez.
- Sayfa adını ya da başlıkları farklı yazmak: Sheets düğümü sütunları başlık adıyla eşler, "ID" sütunu şart.
- Çok geniş arama yapmak ("restoran İstanbul"): sonuç 20 ile sınırlı, semt ve sektör ne kadar dar olursa liste o kadar
  işe yarar.
- API anahtarını sınırlamamak: anahtar sızarsa fatura sana gelir.

**Kontrol:** Places API (New) açık · Header Auth bağlı · `Adaylar` sayfası ve başlıklar hazır · bir aramada satırlar
geldi · aynı aramayı tekrar yapınca satır çoğalmadı.
