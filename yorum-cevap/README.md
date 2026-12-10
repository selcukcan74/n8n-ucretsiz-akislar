# Google yorumlarına yapay zekâyla cevap taslağı (ücretsiz örnek)

**Kimin için:** ChatGPT, Claude ya da Gemini kullanabilen ve "bunu paraya nasıl çeviririm?" diye soran herkes.

**Ne işe yarar:** Çoğu yerel işletme Google yorumlarına cevap vermez. Vermek ister ama vakti yoktur ya da ne yazacağını
bilmez. Bu akışta forma bir işletmenin adını ve semtini yazarsın. Akış işletmenin son yorumlarını bulur, yapay zekâyla
her birine işletmenin ağzından bir cevap taslağı yazar ve Google Sheets'e döker:

| Puan | Ne zaman | Yorum | Taslak cevap |
|---|---|---|---|
| 2 | 2 hafta önce | "Randevuya rağmen 40 dakika bekledik…" | "Beklettiğimiz için özür dileriz. O gün acil vakalar nedeniyle randevular kaydı; …" |
| 5 | 1 ay önce | "Kedimize çok ilgili davrandılar…" | "Güzel sözleriniz için çok teşekkür ederiz, …" |

**Bunu nasıl satarsın:** İşletmeye "yorumlarınıza cevap verelim mi?" diye sorma. Hazır taslakları göster: "Son
yorumlarınıza cevapları hazırladım, bakın." Somut bir şey gören işletme sahibi "her hafta bunu yapar mısın?" diye
sorar. Satılan hizmet budur: haftalık yorum takibi ve cevap taslakları.

**Dürüst sınırlar:**
- Taslaklar **yayınlanmaz**. İşletme sahibi okur, düzeltir ve Google İşletme Profili'nden kendisi yapıştırır (ya da
  sana profilde yönetici yetkisi verir). Google'ın cevap yayınlama API'si ayrı başvuru ister, bu akışta yok.
- Google işletme başına en çok 5 yorum verir (en alakalı olanlar). Daha eskileri için işletme profiline erişim gerekir.
- Yapay zekâ telefon, adres, indirim uydurmasın diye talimat aldı; yine de her taslağı yayından önce bir insan okur.

**Gerekenler:**
- n8n
- Google Cloud hesabı ve Places API (New) anahtarı. Faturalandırma hesabı ister. Yorum alanı Places'in üst fiyat
  grubundadır; aylık ücretsiz kota bu iş için yeter. Güncel kotayı Google Maps Platform fiyat sayfasından kontrol et,
  bütçe uyarısı kur.
- Gemini API anahtarı (Google AI Studio). Ücretsiz katmanı var; ücretsiz katmanda Google gönderilen metni ürünlerini
  geliştirmek için kullanabilir. Burada gönderilen yalnızca herkese açık yorumlar.
- Google Sheets

**Düğümler:** Form Trigger (Hangi işletme?: işletme, ton, imza) → HTTP Request (İşletmeyi bul, Places API) → Code
(İstemi hazırla: cevap kuralları, yorum yazanların adı gönderilmez) → HTTP Request (Yapay zekâya sor, Gemini) → Code
(Taslakları yaz) → Google Sheets (Tabloya yaz).

**Kurulum:**
1. Dosyayı içe aktar (Workflows → ⋯ → Import from File).
2. Google Cloud Console → "Places API (New)" etkinleştir → API key oluştur, yalnızca Places API (New) ile sınırla.
3. n8n'de Header Auth credential: Name `X-Goog-Api-Key`, Value Places anahtarın → "İşletmeyi bul".
4. aistudio.google.com → Get API key. İkinci Header Auth: Name `x-goog-api-key`, Value Gemini anahtarın → "Yapay
   zekâya sor".
5. Model adı "İstemi hazırla" düğümünün ilk satırında (`gemini-2.5-flash`). Emekliye ayrılırsa güncel "flash" modelini
   yaz. Cevap kurallarını (ton, uzunluk, yasaklar) aynı düğümdeki istemden değiştirebilirsin.
6. Sheets'te `Cevaplar` sayfası; ilk satır: Tarih, İşletme, Puan, Ne zaman, Yorum, Taslak cevap, Durum.
7. "Tabloya yaz"a Sheets credential'ını ve tablo ID'sini bağla.
8. Aktif et, formu aç, işletmenin adını Haritalar'daki gibi semtiyle yaz ("Pati Veteriner Kliniği Bornova").

**Sık yapılan hatalar:**
- İşletme adını semtsiz yazmak: aynı adlı başka bir işletme gelebilir. Tablodaki "İşletme" sütununa bak.
- Taslağı okumadan yayınlatmak: yapay zekâ yanlış anlayabilir; özellikle olumsuz yorumlarda işletme sahibi son sözü
  söyler.
- İki anahtarı karıştırmak (Places → `X-Goog-Api-Key`, Gemini → `x-goog-api-key`).
- Cevaplarda indirim ya da hediye vaat etmek: Google'ın yorum kurallarına aykırı olabilir; istem bunu yasaklıyor,
  istemi değiştirirken bu kuralı silme.

**Not:** Tablo bir çalışma listesidir. Google Maps Platform şartları yorum metninin kalıcı saklanmasını sınırlar;
cevaplar yayınlanınca satırları sil.

**Kontrol:** iki Header Auth bağlı · `Cevaplar` sayfası hazır · bir işletmede taslaklar geldi · olumsuz yorumun
taslağında uydurma telefon ya da indirim yok.
