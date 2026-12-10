# Google yorumlarından iş fırsatı listesi (ücretsiz örnek)

**Kimin için:** Kendi işini kurmak isteyen ama "neyi satacağım?" sorusunda takılan herkes. Otomasyon bilmen gerekmez;
kurulum adım adım.

**Ne işe yarar:** İşletmelerin neye ihtiyacı olduğunu tahmin etmek yerine müşterilerine sorarsın. Bir forma "veteriner
Bornova" gibi sektör + semt yazarsın. Akış Google Haritalar'da o aramadaki işletmeleri bulur. Düşük puanlı yorumlarını
okur ve yapay zekâyla **tekrar eden şikâyetleri** çıkarır. Sonra her şikâyetin yanına onu azaltabilecek bir otomasyon fikri
yazar ve hepsini Google Sheets'e döker:

| Şikâyet | Kaç yorumda | Örnek yorum | Otomasyon fikri |
|---|---|---|---|
| Telefona bakılmıyor | 6 | "üç gün aradım, açan olmadı" | Gelen mesaja otomatik ilk cevap + geri arama listesi |
| Randevu karışıyor | 4 | "saatimi unutmuşlar" | Randevudan bir gün önce hatırlatma mesajı |
| Fiyatlar yüksek | 3 | "muayene ücreti çok pahalı" | otomasyonla çözülmez |

Müşterilerin aynı şeyden üç işletmede birden şikâyet ediyorsa bu bir **pazar**. Satacağın iş, o derdi azaltan
otomasyondur. Liste sana ne satacağını, kime satacağını (o sektördeki işletmeler) ve ilk görüşmede ne konuşacağını
(müşterilerinin kendi cümleleri) verir.

**Dürüst sınırlar:**
- Google her işletme için en çok 5 yorum verir; 20 işletmeye bakan bir aramada 100'e kadar yorum okunur. Bu bir fikir
  listesidir, kapsamlı pazar araştırması değil. Birkaç semtte ve sektörde dene, tekrar eden temaya güven.
- Her şikâyet otomasyonla çözülmez; akış bunları "otomasyonla çözülmez" diye işaretler, onlara para isteme.
- Yapay zekâ temaları özetler; örnek yorumlara bakıp doğru okuduğunu kendin kontrol et.

**Gerekenler:**
- n8n (bulut ya da kendi bilgisayarın)
- Google Cloud hesabı ve Places API (New) anahtarı. Faturalandırma hesabı ister. Yorum alanı Places'in üst fiyat
  grubundadır; aylık ücretsiz kota birkaç arama için yeter. Güncel kotayı Google Maps Platform fiyat sayfasından kontrol
  et, Cloud Console'da bütçe uyarısı kur.
- Gemini API anahtarı (Google AI Studio). Ücretsiz katmanı var; ücretsiz katmanda Google gönderilen metni ürünlerini
  geliştirmek için kullanabilir. Burada gönderilen yalnızca herkese açık yorumlar.
- Google Sheets

**Düğümler:** Form Trigger (Hangi sektör?) → HTTP Request (Maps'te ara, Places API Text Search, yorumlarla) → Code
(İstemi hazırla: 1-3 yıldızlı yorumları toplar, az çıkarsa 4 yıldızlıları da katar) → HTTP Request (Yapay zekâya sor,
Gemini) → Code (Listeyi yaz: en çok geçen şikâyet en üstte) → Google Sheets (Tabloya yaz).

**Kurulum:**
1. Dosyayı içe aktar (Workflows → ⋯ → Import from File).
2. Google Cloud Console → yeni proje → "Places API (New)" etkinleştir → Credentials → API key oluştur. Anahtarı
   yalnızca Places API (New) ile sınırla.
3. n8n'de Header Auth credential: Name `X-Goog-Api-Key`, Value Places anahtarın. "Maps'te ara" düğümüne bağla.
4. aistudio.google.com → Get API key. n8n'de ikinci bir Header Auth credential: Name `x-goog-api-key`, Value Gemini
   anahtarın. "Yapay zekâya sor" düğümüne bağla.
5. Model adı "İstemi hazırla" düğümünün ilk satırında (`gemini-2.5-flash`). Google modeli emekliye ayırırsa AI
   Studio'daki güncel "flash" modelinin adını yaz.
6. Google Sheets'te yeni tablo aç, sayfanın adını `Firsatlar` yap. İlk satıra başlıklar: Tarih, Arama, Şikâyet, Kaç
   yorumda, Örnek yorum, Otomasyon fikri, Bakılan işletme.
7. "Tabloya yaz" düğümüne Sheets credential'ını bağla, tablo ID'sini yaz (adres çubuğunda `/d/` ile `/edit` arası).
8. Akışı aktif et, formun Production URL'ini aç, "diş kliniği Kadıköy" gibi bir arama yap.

**Listeyi nasıl kullanırsın:**
1. 3-4 sektörde ara. Hangi sektörde "otomasyonla çözülür" şikâyet en sık tekrar ediyor, ona odaklan.
2. O şikâyetin otomasyonunu öğren ve kendi bilgisayarında bir örneğini kur.
3. Aynı sektördeki işletmelere yaz. İlk cümlen onların müşterilerinin cümlesi olsun: "Yorumlarınızda telefona
   ulaşılamadığı yazıyor; bunu azaltan küçük bir sistem kuruyorum."

**Sık yapılan hatalar:**
- Eski "Places API"yi açmak: bu akış **Places API (New)** ister; adres `places.googleapis.com`.
- İki anahtarı karıştırmak: Places anahtarı `X-Goog-Api-Key` credential'ına, Gemini anahtarı `x-goog-api-key`
  credential'ına.
- Çok geniş arama ("restoran Türkiye"): sonuçlar dağınık gelir. Sektör + semt ne kadar dar olursa şikâyetler o kadar
  net çıkar.
- Tek aramaya güvenmek: bir semtte çıkan tema, başka iki semtte de çıkıyorsa gerçektir.
- Anahtarları sınırlamamak ve bütçe uyarısı kurmamak.

**Not:** Tablo bir çalışma listesidir. Google Maps Platform şartları yorum metninin kalıcı saklanmasını sınırlar; fikri
çıkardıktan sonra eski satırları sil.

**Kontrol:** Places API (New) açık · iki Header Auth bağlı · `Firsatlar` sayfası ve başlıklar hazır · bir aramada
satırlar geldi · "otomasyonla çözülmez" işaretli satırlar ayrıldı.
