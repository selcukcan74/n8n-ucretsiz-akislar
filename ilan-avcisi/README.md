# Freelance otomasyon ilanlarını yakala → Telegram (ücretsiz örnek)

**Ne işe yarar:** n8n, Zapier, Make, "automation", "AI agent", "chatbot" geçen yeni iş ilanlarını her 30 dakikada bir
tarar ve Telegram'a atar. Freelance işte ilk saatte teklif veren öne geçer; ilan 2 gün sonra gördüğünde altında 40 teklif
vardır. Bu akış ilanı sen sitelere bakmadan önüne getirir.

Filtre iki iş yapar:
- **Hizmet satanları atar:** "[For Hire]" ve "offering" paylaşımları iş değil, rakip. Gelmez.
- **Sohbeti atar:** r/n8n ve r/automation'da yalnızca iş arayan paylaşımlar gelir ("hiring", "looking for", "need",
  "budget", "paid"). "Workflow'um bozuldu" gibi soru paylaşımları elenir.

Aynı ilan iki kez gelmez; akış gördüğü son 500 ilanı hatırlar.

**Gerekenler:** n8n (bulut ya da kendi sunucun), Telegram hesabı, BotFather'dan alınan bot ve chat ID'n. İstersen Google
hesabı (Google Alerts için).

**Düğümler:** Schedule Trigger (her 30 dakikada) → Code (Kaynaklar: RSS adresleri) → RSS Read → Code (Yeni ve uygun
ilanlar: kelime filtresi + tekrar engeli) → Telegram.

**Kaynaklar:** Hazır gelenler: r/forhire, r/n8n, r/automation ve We Work Remotely. En güçlü kaynak senin ekleyeceğin
**Google Alerts** beslemesi: google.com/alerts → "n8n freelance" ya da "otomasyon uzmanı aranıyor" yaz → Seçenekleri göster
→ Teslim şekli: **RSS feed** → Uyarı oluştur → RSS simgesindeki adresi "Kaynaklar" düğümüne ekle. Türkçe ilanlar için
"n8n uzmanı", "otomasyon freelancer", "zapier uzmanı" gibi ayrı uyarılar aç.

**Kurulum:**
1. Dosyayı içe aktar (Workflows → ⋯ → Import from File).
2. Telegram düğümüne bot credential'ını bağla, chatId alanına kendi chat ID'ni yaz.
3. "Kaynaklar" düğümüne Google Alerts adreslerini ekle; ilgilenmediğin kaynağı sil.
4. İstersen "Yeni ve uygun ilanlar" düğümündeki ARA listesine kendi alanını ekle ("whatsapp bot", "crm", "hubspot").
5. Akışı **aktif et**. İlk çalışmada son ilanlar topluca gelir (en fazla 10), sonra yalnızca yeniler.

**İlan gelince ne yaparsın:** İlk 1 saat içinde teklif ver. Teklifin ilk iki satırı müşterinin derdini kendi
kelimeleriyle tekrar etsin, sonra benzer bir işi nasıl çözdüğünü tek cümleyle yaz. Uzun özgeçmiş değil, çözüm sat.

**Sık yapılan hatalar:**
- Akışı elle çalıştırıp tekrar engelini beklemek: "görülen ilanlar" hafızası yalnızca aktif akışta saklanır, elle
  denemede her seferinde aynı ilanlar gelir.
- Çalışma aralığını 5 dakikaya indirmek: Reddit sık istekte bir süre engeller (429). 30 dakika güvenli.
- Bir kaynak hata verince akışın durduğunu sanmak: RSS düğümü hatada devam eder, diğer kaynaklar çalışır.
- Upwork RSS adresi eklemeye çalışmak: Upwork RSS beslemelerini kapattı, çalışmaz.
- Telegram mesajı uzun diye kesilmesinden korkmak: ilan özeti 500 karakterle sınırlı.

**Kontrol:** Telegram bağlı · chat ID doğru · en az bir Google Alerts beslemesi eklendi · akış aktif · ilk ilanlar geldi
· bir sonraki turda aynı ilanlar tekrar gelmedi.
