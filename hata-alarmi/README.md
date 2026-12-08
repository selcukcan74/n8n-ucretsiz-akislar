# Hata alarmı → Telegram (ücretsiz örnek)

**Ne işe yarar:** n8n'deki herhangi bir workflow hata verdiğinde Telegram'a anında mesaj atar: hangi akış, hangi
düğüm, hata mesajı, saat ve çalıştırma kaydının bağlantısı. Müşteriye otomasyon kuran biri için en önemli şey: hatayı
müşteriden önce sen duyarsın. Sessiz hata, otomasyon işinde güveni en hızlı bitiren şeydir.

**Gerekenler:** n8n (bulut ya da kendi sunucun), Telegram hesabı, BotFather'dan alınan bot ve kendi chat ID'n.

**Düğümler:** Error Trigger (Hata olunca) → Code (Mesajı hazırla) → Telegram (sendMessage).

**Kurulum:**
1. Dosyayı içe aktar (Workflows → ⋯ → Import from File).
2. Telegram düğümüne bot credential'ını bağla; chatId alanına kendi chat ID'ni yaz (bota bir mesaj at, sonra
   `getUpdates` ile ya da bir ID botuyla öğrenebilirsin).
3. Kaydet. Bu akışın aktif olması gerekmez; Error Trigger ile başlayan akışlar başka akışlar tarafından çağrılır.
4. İzlemek istediğin her workflow'da: Settings → Error Workflow → "Hata alarmı → Telegram".
5. Test: izlenen bir akışa bilerek hata verecek bir düğüm koy, aktif hâlde çalıştır.

**Sık yapılan hatalar:**
- Error Workflow ayarını yapmadan beklemek: alarm yalnızca bu ayar seçili akışlarda tetiklenir.
- Elle (Execute workflow ile) yapılan denemelerde Error Workflow çalışmaz; test için akışı aktif hâlde, tetikleyiciyle
  çalıştır.
- Hata mesajını kısaltmamak: Telegram mesajı en fazla 4096 karakter; Code düğümü hata metnini 400 karakterle sınırlar.
- Chat ID yerine bot kullanıcı adını yazmak.

**Kontrol:** bot credential bağlı · chat ID doğru · izlenen akışlarda Error Workflow seçili · bir hata testiyle mesaj geldi.
