# Workflow'ları her gece GitHub'a yedekle (ücretsiz örnek)

**Ne işe yarar:** Her gece 03:00'te n8n'deki bütün workflow'ları alır, her birini ayrı bir JSON dosyası olarak özel bir
GitHub reposuna yazar. Dosya varsa günceller (GitHub geçmişi her değişikliği saklar), yoksa oluşturur. Sunucu çökse,
biri yanlışlıkla bir düğümü silse ya da bir akışı bozsa dünkü hâline dönebilirsin.

**Gerekenler:** n8n, n8n API anahtarı (Settings → n8n API → Create an API key), GitHub hesabı ve özel bir repo
(ör. `n8n-yedek`), GitHub kişisel erişim anahtarı (repo yazma izinli).

**Düğümler:** Schedule Trigger (Her gece 03:00) → n8n (Workflow'ları al) → Code (Dosyayı hazırla: dosya adı ve
base64 içerik) → HTTP Request (Var mı bak: GitHub contents API, dosya varsa sha'sını öğrenir) → Code (sha ekle) →
HTTP Request (GitHub'a yaz: PUT, varsa sha ile günceller).

**Kurulum:**
1. Dosyayı içe aktar.
2. "Dosyayı hazırla" düğümünde `sahip` = GitHub kullanıcı adın, `repo` = yedek reposunun adı.
3. "Workflow'ları al" düğümüne n8n API credential'ını bağla (API anahtarı + n8n adresin).
4. İki HTTP Request düğümüne GitHub credential'ını bağla (aynı credential).
5. Bir kez elle çalıştır; repoda `workflows/` klasörü ve dosyalar oluşmalı. Sonra akışı aktifleştir.

**Sık yapılan hatalar:**
- Repoyu herkese açık açmak: workflow dosyalarında webhook adresleri ve iş mantığın var. Repo özel olmalı.
- Güncellemede sha göndermemek: GitHub var olan dosyayı sha olmadan güncellemez (422 hatası). Akış bunu "Var mı bak"
  adımıyla çözer.
- "Var mı bak" düğümünde hata yakalamayı kapatmak: ilk yedekte dosya yoktur ve GitHub 404 döner; düğüm bu yüzden
  "Never Error" ayarıyla gelir.
- Credential'ların yedeğe girdiğini sanmak: n8n API workflow'ları credential gizli bilgileri olmadan verir; credential'ları
  ayrıca not al.

**Kontrol:** repo özel · API anahtarı ve GitHub anahtarı bağlı · elle çalıştırmada dosyalar oluştu · ikinci
çalıştırmada dosyalar güncellendi (hata yok) · akış aktif.
