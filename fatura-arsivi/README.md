# Gelen faturaları Drive + Sheets'e arşivle (ücretsiz örnek)

**Ne işe yarar:** Gmail'e eki olan ve konusunda/metninde "fatura", "invoice" ya da "e-arşiv" geçen e-posta geldiğinde
ekleri (PDF, XML, ZIP, görsel) Google Drive'daki bir klasöre tarihle adlandırarak kaydeder ve Google Sheets'teki bir
tabloya satır ekler: tarih, gönderen, konu, dosyanın Drive bağlantısı. Ay sonunda muhasebeciye tek klasör ve tek tablo
gönderirsin, e-posta kutusunda fatura aramazsın.

**Gerekenler:** n8n, Google hesabı (Gmail, Drive, Sheets; aynı Google OAuth credential'ı üçünde de kullanılabilir),
Drive'da bir klasör, Sheets'te "Faturalar" adlı sayfası olan bir tablo (başlıklar: Tarih, Gönderen, Konu, Dosya).

**Düğümler:** Gmail Trigger (her saat yoklar, ekleri indirir, arama: `has:attachment (fatura OR invoice OR e-arşiv)`)
→ Code (Ekleri ayır: her eki ayrı öğe yapar, yalnızca pdf/xml/zip/görsel) → Google Drive (yükle) → Google Sheets (satır ekle).

**Kurulum:**
1. Dosyayı içe aktar.
2. Gmail, Drive ve Sheets düğümlerine Google credential'ını bağla.
3. Drive düğümünde klasör ID'sini yaz (klasörün adresindeki `folders/` sonrası kısım).
4. Sheets düğümünde tablo ID'sini yaz (tablo adresindeki `/d/` ile `/edit` arası).
5. Kendine ekli ve konusu "fatura" olan bir e-posta at, akışı elle çalıştır; Drive'da dosya ve tabloda satır oluşmalı.
6. Akışı aktifleştir.

**Sık yapılan hatalar:**
- Gmail Trigger'da "Download Attachments" kapalı kalırsa ek gelmez ve hiçbir şey kaydedilmez.
- Arama ifadesini çok geniş tutmak (ör. yalnızca `has:attachment`): her ekli e-posta arşive girer.
- Sheets başlıklarını tablodakinden farklı yazmak: sütunlar eşleşmez, satır boş görünür.
- Aynı e-postayı iki kez işlemek: Gmail Trigger yeni gelenleri alır; elle testleri tekrar tekrar çalıştırırsan aynı fatura
  birden fazla kaydedilir.

**Kontrol:** üç Google düğümü bağlı · klasör ve tablo ID'si doğru · test faturası klasörde ve tabloda · akış aktif.
